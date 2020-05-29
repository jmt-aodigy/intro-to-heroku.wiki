Architecting Apex

1. Introduction

“A class should have only one reason to change.” - Robert C. Martin


This document outlines how to truly think in Apex - to embrace limits, bulk patterns, and separation of concerns. We will describe a layered way of architecting our Apex code to achieve reuse, maintainability, and flexibility when applying it across different areas of the platform.

2. Separation of Concerns

There are a number of places Apex code is invoked by various platform features. Each execution context has its own requirements for our code, such as implementing system interfaces, annotations, or controller bindings. Within this code are further coding requirements relating to how we engineer our application code, which lead to a set of common architecture layers of concern, such as loading records, applying validations, and executing business logic.

Understanding these layers allows us to discover a different way to write the application code than simply writing all our code in a single Apex class, which becomes tightly coupled to the execution context and thus less flexible in the future.
[Image: Org Architecture.png]

2.1 EXECUTION CONTEXT LOGIC VS APPLICATION LOGIC CONCERNS

There is separation of concerns between code invoked directly through an execution context and the application business logic code within an application. This knowledge is important to ensure we can effectively reuse application logic with minimal effort. It is the developer’s responsibility to maintain this separation of concerns.

To manage the different layers of concern in the code, we should create separate classes - those that are bound to the specific execution context (such as Batch Apex, Scheduler, Apex REST, and Inbound Messaging) and those that contain the application business logic that implements the actual task for the user.

Below are a few questions (https://andyinthecloud.com/2012/11/16/apex-enterprise-patterns-separation-of-concerns/) which can help us gauge whether execution layer concerns and underlying business logic have been effectively decoupled in our codebase:

1. If you had to replace or add another UI to your app (e.g. Mobile) how much of that code would you be rewriting / porting that is effectively nothing to do with the UI’s responsibility? But more to do with inserting, updating, validating and calculating in your app.
2. If you wanted to provide a public facing API (such as REST) to your logic how would you do this? What parts of your existing code base would you call to implement the API? Action methods in your VF controllers, passing in bits of view state?!?!
3. If you got asked to scale your application logic via Batch Apex as well continue to provide an interactive experience (for smaller volumes) via your existing UI (VF controllers). How would you share logic between the two to ensure the user gets consistent results regardless?
4. Visualforce provides a means for you to partition your code via MVC (a form of SOC for client development), but simply using Visualforce and Controllers does not guarantee you have implemented it. For example how complex are your action methods in your controllers? Do you have any code does more than just deal with handling content to and from the user?
5. How easily can new developers find their way around your code base? How much time would they need to learn where to put new code and where to find existing behaviour?

2.1.1 Execution layer

The execution layer is the first point of entry when a request is made to the Salesforce server. The following is a non-exhaustive list of types of Apex execution layer code:

* Batch Apex
* Trigger
* Visualforce Controller
* Aura Component Controller
* Apex REST Webservice
* Apex SOAP Webservice
* Invocable Apex
* Inbound Email Service

Although test classes also form the topmost layer of interaction between the Apex engine and ‘the outside world’, they are excluded from this discussion as test classes are surrounded by different design considerations which merit their own separate discussion.

In general, all execution layer classes share the same main responsibilities. For example, all execution layer classes are responsible for error handling, following the general coding best practice of throwing errors early and catching them late. However, it is unavoidable that certain responsibilities will be more pronounced for some execution logic types and less pronounced for others.

This is mainly because of two reasons. Firstly, each type of execution layer code differs in how inherently coupled it is to the presentation layer of the Salesforce interface, whether the presentation layer is understood as being accessed by a human user directly or accessed by an external client system. So for example, we might expect a Visualforce Controller or Aura Component Controller to act as a data-processing intermediary between supporting backend services and the frontend page so that the latter receives pre-formatted data for easy rendering. On the other hand, we might not want the GET method of a general-purpose Apex Webservice to return data in a format tied to the specific needs of a particular client, even if our current implementation only calls for integration with this one external system. On the furthest end of the spectrum, we might not expect a Batch Apex class to concern itself with the responsibility of returning conveniently formatted data to callers at all.

Secondly, the platform runtime simply places different demands in terms of the boilerplate necessary for legal code execution in the various execution contexts. So for example, if a developer had wanted to implement an Apex Legacy Action, he would have to understand and conform to the relatively awkward syntactic and semantic requirements of the Process.Plugin interface. Whereas something like an Aura Component Controller for example is arguably a more lightweight construct which simply requires proper usage of the @AuraEnabled annotation. This not only places less cognitive load on a developer implementing the controller but also means that the responsibilities of handling platform bindings for Aura Component Controllers are subjectively less onerous than those for Apex Legacy Actions. We can extrapolate from this that each type of execution layer code fulfils among a complexity spectrum of preconditions imposed by the platform runtime in a non-uniform manner.

_1. Error handling_

_2. Platform bindings_

_3. Security_

_4. Data formatting_

_Triggers_

A full discussion of triggers is beyond the scope of this paper. In the author’s view, these are the hallmarks of a good trigger framework:

* Ability to switch on/off from Custom Metadata
* Ability to control for recursion (at an advanced level, we would have the flexibility to detect recursion and perform differentiated logic rather than the framework blocking recursive execution completely)
* Hooks to bypass particular triggers and their handlers in code
* Promote general clean coding practices and maintainable architecture
* Modular, so as to be compatible with DX packaging in addition to the other benefits of code modularity

For a sample implementation which, though imperfect, is unusual in the level of control it allows developers over trigger routing and its class modularity, see here: https://github.com/Aodigy/APEX_TriggerFramework

For a sample implementation making use of dependency injection so that trigger handlers can be registered from separate DX packages, see here: https://github.com/takahitomiyamoto/di-sample-apex-trigger

_Lightning Web Components_

The introduction of Lightning Web Components brought a significant advance towards the DX-inspired goal of achieving loose coupling between the artifacts in an org. It did this by removing the requirement for a Lightning Component to be bound to one Apex controller for all its backend needs, and allowing the flexible imports and usages of any @AuraEnabled method of any Apex class instead. Of course, the (cacheable=true) setting has created its own set of inconveniences to do with mutability, but those are faced in the realm of the frontend JavaScript controller and beyond the scope of this discussion.

Despite this allowance for greater decoupling between frontend and backend technologies, it is the author’s view that it is more maintainable overall to preserve the practice of creating separate backend controllers for specific frontend interfaces. This is because the backend requirements of each frontend can evolve and diverge significantly over time. In addition, separate development teams may be required to work on each frontend, causing shared backends to quickly become bottlenecks in the development process. By having a dedicated controller for each major frontend interface, we thus avoid single point of congestions and achieve looser overall code coupling albeit at the slight cost of some code duplication among the different controllers.
[Image: Backend For Frontend.png]Below is a simplified example of a Lightning Web Component controller:

public without sharing class QuotationConfiguratorController {
    
    @TestVisible
    class QuotationData {
        @AuraEnabled public Quotation__c quotation;
        @AuraEnabled public Product__c powerSystemItem;
        @AuraEnabled public Quotation_Settings__mdt quoteSettings;

        QuotationData(Quotation__c quotation) {
            this.quotation = quotation;
            List<Product__c> powerSystemItems = getPowerSystemItem(quotation);
            if(QuotationConstants.isPowerQuotation(quotation.RecordType.DeveloperName)) {
                if(powerSystemItems.size() != 1) {
                    throw ExceptionUtility.getAuraHandledException('Power System Item could not be retrieved for the Quotation. Please contact your system administrator for assistance.');
                }
                this.powerSystemItem = powerSystemItems[0];
            }
            
            List<Quotation_Settings__mdt> defaultQuoteSettings = [Select Max_GP__c, Min_GP__c From Quotation_Settings__mdt Where DeveloperName = 'Default'];
            if(defaultQuoteSettings.isEmpty()) {
                throw ExceptionUtility.getAuraHandledException(
                    'Quotation Settings appear to be misconfigured. Please contact your system administrator for assistance.'
                );
            }
            this.quoteSettings = defaultQuoteSettings[0];
        }
        
        List<Product__c> getPowerSystemItem(Quotation__c quotation) {
            return QuotationConstants.isVariationQuotation(quotation)
                ? [Select Id, UOM__c From Product__c Where Material__c = 'POWERSYSTEMVO']
                : [Select Id, UOM__c From Product__c Where Material__c = 'POWERSYSTEMPROJECT'];
        } 
    }

    @AuraEnabled(cacheable=true)
    public static QuotationData getQuotationData(Id quotationId) {
        Set<String> defaultZeroFields = new Set<String>{
            'Grand_Discount__c', 'Grand_Total_Cost__c', 'Grand_Total_Price_After_Discount__c','Grand_Total_Price_Before_Discount__c'
        };
        Quotation__c quotation = [Select Id, CurrencyIsoCode, Customer_Pricing_Procedure__c,
                                  Grand_Discount__c, Grand_Total_Cost__c,
                                  Grand_Total_Price_After_Discount__c, Grand_Total_Price_Before_Discount__c,
                                  Header_Remarks__c, RecordType.DeveloperName, Status__c,
                                 (Select Id, Discount__c, Final_Price__c, Material__c,
                                  Subtotal_Cost__c, Subtotal_Price__c, Unit_Cost__c, Unit_Price__c
                                  From Quotation_Line_Items__r)
                                  From Quotation__c Where Id = :quotationId];
        
        for(String fld : defaultZeroFields) {
            if(quotation.get(fld) == null) {
                quotation.put(fld, 0);
            }
        }
        return new QuotationData(quotation);
    }
    
    @AuraEnabled(cacheable=true)
    public static List<BuildLineItemService.QuotationLineItemData> buildBOMLineItems(Quotation__c quotation, Product__c product) {
        BuildLineItemService service = BuildLineItemServiceFactory.getService(quotation, product);
        
        return service.buildBOMLineItems();
    }
    
    @AuraEnabled(cacheable=true)
    public static BuildLineItemService.QuotationLineItemData buildSingleLineItem(Quotation__c quotation, Product__c product) {
        BuildLineItemService service = BuildLineItemServiceFactory.getService(quotation, product);
        
        return service.buildSingleLineItem();
    }
    
    @AuraEnabled
    public static void saveQuotation(Quotation__c quotation, List<Quotation_Line_Item__c> items, Boolean setReview) {
        // Concurrency check to ensure user cannot save quotation if it was locked between the time page loaded and save button hit
        Quotation__c latestQuotation = [Select Id, RecordType.DeveloperName, Opportunity__r.StageName,
                                        Opportunity__r.Synced_Quotation__c, Status__c
                                        From Quotation__c Where Id = :quotation.Id];
        if( QuotationConstants.isLockedQuotation(latestQuotation) ) {
            throw ExceptionUtility.getAuraHandledException(
                'Quotation has been locked. Please refresh the page.'
            );
        }
        
        Set<Id> newQuoteLineItemIds = new Set<Id>();
        for(Quotation_Line_Item__c item : items) {
            newQuoteLineItemIds.add(item.Id);
        }
        
        List<Quotation_Line_Item__c> currentQuoteLineItems = [Select Id From Quotation_Line_Item__c
                                                              Where Quotation__c = :quotation.Id];
        List<Quotation_Line_Item__c> quoteLineItemsToDelete = new List<Quotation_Line_Item__c>();
        
        for(Quotation_Line_Item__c item : currentQuoteLineItems) {
            if(!newQuoteLineItemIds.contains(item.Id)) {
                quoteLineItemsToDelete.add(item);
            }
        }
        
        new SAPCreditCheckService(quotation).callout();

        Savepoint sp = Database.setSavepoint();
        try {
            delete quoteLineItemsToDelete;
            upsert items;
            update quotation;
        } catch(Exception e) {
            Database.rollback(sp);
            throw ExceptionUtility.getCleanAuraHandledException( e.getMessage() );         
        }
    }
}

Reading the code from top to bottom, we can derive these instructional properties of this execution layer class:

* Through the with sharing keyword, the class assumes responsibility for enforcing data access security
* The QuotationData inner class wraps backend data in a structure easily consumed by the UI layer
* The class calls into the domain constants layer for conditional operations based on sObject data
* Where applicable, the class calls into the utility layer to generate an Exception and throws it to the UI
* The class calls into the service layer when applying core non-trivial business logic
* In the saveQuotation method, the class is responsible for concurrency checks to handle any drift which might have emerged between the latest sObject database record and its prior copy stored on the UI
* In the same method, the class knows how UI logic can affect issues of database consistency and consequently applies the necessary controls

For a deeper explanation of the backend-for-frontend philosophy and its benefits, see here: https://nordicapis.com/building-a-backend-for-frontend-shim-for-your-microservices/

2.1.2 Service layer

_Genericization_

_Design Patterns_

Factory, Fluent Builder, Template

2.2 CONSOLIDATING UTILITY LOGIC

The utility layer consists of a group of utility classes, each encapsulating a particular type of utility logic. These logics are relatively small, self-contained, reusable methods which are not tied to the particular configurations of any org; conceivably any Salesforce developer working in any org will invoke them in the same way when the need arises. For those cross-cutting concerns which are too complex to be reasonably contained within the boundaries of a single method invocation, we should encapsulate their handling through the use of frameworks and libraries, as described in Section 2.4, instead.

Typically, utility logic is invoked in a procedural rather than an object-oriented manner. As such, the methods in utility classes are mostly, if not all, static methods. In some cases, static variables can also be used to cache results from calls to expensive methods such as those contained by the Schema class.

More than anywhere else, it is at this layer of the architecture where classes can seem to be split along somewhat arbitrary lines. The author has generally identified four separate and independent types of utility logic to be executed on the Force.com platform below.

2.2.1 Platform utilities

In a sense, this is the broadest category of the four types. There are several operations which a Salesforce developer would commonly repeat in any org, such as getting a set of picklist values for a field and sending emails. Instead of duplicating these pieces of boilerplate code across class files, methods of the PlatformUtility class conveniently wrap them and provide a central usage point for platform code concerns.

https://github.com/Aodigy/APEX_Utilities/blob/master/src/classes/PlatformUtility.cls

2.2.2 Apex utilities

The lowest level of utility concerns relates to the features of the Apex language itself. The operations at this level are mostly related to the technical nitty-gritty of manipulating data types in Apex. For example, we might want a method to check whether a String value is convertible to an Integer value before performing such a type casting.

https://github.com/Aodigy/APEX_Utilities/blob/master/src/classes/ApexUtility.cls

2.2.3 Integration utilities

Whenever integrating with external systems, there are some general-purpose operations which are repeatedly performed, such as traversing a JSON response to obtain a value keyed by some property. These operations can be encapsulated within the methods of the IntegrationUtility class.

https://github.com/Aodigy/APEX_Utilities/blob/master/src/classes/IntegrationUtility.cls

2.2.4 Exception utilities


https://github.com/Aodigy/APEX_Utilities/blob/master/src/classes/ExceptionUtility.cls

2.3 CONSOLIDATING SOBJECT DOMAIN LOGIC

While the utility layer consists of generic logic which can potentially be reused across different projects, there is another set of low-level concerns which is domain-specific and tied to the sObject configurations existing within a particular org. By separating this set of concerns into a layer of its own, we achieve the overriding benefits of reducing code duplication and having a single point of change when required.

The simplest example deals with the removal of magic strings and numbers from the codebase. Imagine a simple SOQL statement which is repeated throughout the codebase:

List<Opportunity> opps = [Select Id From Opportunity Where StageName = 'Under Verification'];

Now assume that our client wants to rename the stage from ‘Under Verification’ to ‘Pending Review’. In this scenario, a substantial amount of work will need to be done to perform the impact analysis and incorporate the changes. If this information about the correct naming of a certain opportunity stage had been encapsulated as a class variable however, only one line of code in one class will need to be changed and all dependent classes will automatically be using the correct value in their code.

2.3.1 Domain constants layer

When designing the domain constants layer, the toughest decision to make is which type of logic properly belongs in the service layer instead. While there is no hard and fast rule for making this decision, an indicator that one is dealing with low-level logic which properly belongs in the domain constants layer is when the same logical check of sObject-specific information is being performed across multiple classes in the upper levels of the architecture.

Below is an example of a domain constants class:

public inherited sharing class QuotationConstants {

    public static final String RT_LOCKED_POWER_MY = 'Locked_Quotation_Power_MY';
    public static final String RT_LOCKED_POWER_SG = 'Locked_Quotation_Power_SG';
    public static final String RT_POWER_MY = 'Power_MY';
    public static final String RT_POWER_SG = 'Power_SG';
    public static final String RT_LCS = 'LCS';
    public static final String RT_LOCKED_LCS = 'Locked_Quotation_LCS';   
    
    private static Map<String, Id> unlockedRtIdByDeveloperNameOfOtherRt = new Map<String, Id>();
    private static Map<String, Id> lockedRtIdByDeveloperNameOfOtherRt = new Map<String, Id>();
    
    public static Id unlockedRecordTypeId(String recordType) {
        if(unlockedRtIdByDeveloperNameOfOtherRt.containsKey(recordType)) {
            return unlockedRtIdByDeveloperNameOfOtherRt.get(recordType);
        }
        
        Id unlockedRtId;
        if(isPowerMYQuotation(recordType)) {
            unlockedRtId = Schema.SObjectType.Quotation__c.getRecordTypeInfosByDeveloperName().get(RT_POWER_MY).getRecordTypeId(); 
        } else if(isPowerSGQuotation(recordType)) {
            unlockedRtId = Schema.SObjectType.Quotation__c.getRecordTypeInfosByDeveloperName().get(RT_POWER_SG).getRecordTypeId();             
        } else if(isLCSQuotation(recordType)) {
            unlockedRtId = Schema.SObjectType.Quotation__c.getRecordTypeInfosByDeveloperName().get(RT_LCS).getRecordTypeId(); 
        } else {
            throw new CustomException('Unsupported record type value encountered');
        }
        
        unlockedRtIdByDeveloperNameOfOtherRt.put(recordType, unlockedRtId);
        return unlockedRtId;        
    }    
    
    public static Id lockedRecordTypeId(String recordType) {
        if(lockedRtIdByDeveloperNameOfOtherRt.containsKey(recordType)) {
            return lockedRtIdByDeveloperNameOfOtherRt.get(recordType);
        }
        
        Id lockedRtId;
        if(isPowerMYQuotation(recordType)) {
            lockedRtId = Schema.SObjectType.Quotation__c.getRecordTypeInfosByDeveloperName().get(RT_LOCKED_POWER_MY).getRecordTypeId(); 
        } else if(isPowerSGQuotation(recordType)) {
            lockedRtId = Schema.SObjectType.Quotation__c.getRecordTypeInfosByDeveloperName().get(RT_LOCKED_POWER_SG).getRecordTypeId();             
        } else if(isLCSQuotation(recordType)) {
            lockedRtId = Schema.SObjectType.Quotation__c.getRecordTypeInfosByDeveloperName().get(RT_LOCKED_LCS).getRecordTypeId(); 
        } else {
            throw new CustomException('Unsupported record type value encountered');
        }
        
        lockedRtIdByDeveloperNameOfOtherRt.put(recordType, lockedRtId);
        return lockedRtId;               
    }
    
    public static Boolean isNonZPSOQuotation(Quotation__c quotation) {
        if(isPowerQuotation(quotation.RecordType.DeveloperName) &&
           ((quotation.Sales_Org__c == '200' && quotation.Distribution_Channel__c == '22') ||
            (quotation.Sales_Org__c == '210' && quotation.Distribution_Channel__c == '25')))
        {
            return true;
        } else {
            return false;
        }
    }
    
    public static Boolean isPowerQuotation(String recordType) {
        return isPowerMYQuotation(recordType) || isPowerSGQuotation(recordType);
    }
    
    public static Boolean isPowerMYQuotation(String recordType) {
        return recordType == RT_LOCKED_POWER_MY || recordType == RT_POWER_MY;
    }    
    
    public static Boolean isPowerSGQuotation(String recordType) {
        return recordType == RT_LOCKED_POWER_SG || recordType == RT_POWER_SG;
    }
    
    public static Boolean isLCSQuotation(String recordType) {
        return recordType == RT_LCS || recordType == RT_LOCKED_LCS;
    }
    
    public static Boolean isLockedQuotation(Quotation__c quotation) {
        String recordType = quotation.RecordType.DeveloperName;
        
        return recordType == RT_LOCKED_POWER_MY || recordType == RT_LOCKED_POWER_SG || recordType == RT_LOCKED_LCS ||
            (quotation.Opportunity__r.StageName == 'In Review' && quotation.Opportunity__r.Synced_Quotation__c == quotation.Id);
    }

}

There are certain noteworthy characteristics of the domain constants layer:

_One class per sObject_

Fundamentally, a Force.com Standard or Custom Object is the most basic building block we use when modelling business domain data and behaviour on the platform. As such, the declarative schema of Salesforce Objects in the org provides a natural abstraction to guide our organization of domain constants classes in Apex. That is to say, each class should be responsible for encapsulating the domain information of a single sObject, thus ensuring independent maintainability, deployability, and testability of each sObject-specific domain logic.

_Encapsulates low-level sObject-specific details_

Among the requirements of a domain constants class, this is the hardest to achieve. This is because all domain data, however narrowly defined, exists to serve the larger business processes of which they are a part. It is not always easy to identify the line where domain logic ends and service logic begins - the line may even be shifting as the project progresses and the codebase evolves in light of new understanding. Nevertheless, as alluded to above, this line does exist, and it is the task of the developer to ensure proper separation of concerns between lower-level domain code and higher-level service layer code.

_Static members_

Like in the utility layer, the code in the domain constants layer is typically invoked in a procedural manner. As such, its variables and methods are mostly if not all static.

_Stateless logic_

Code in the domain constants layer is often static, and never stateful. Unlike in the service layer, domain code is not permitted to alter the state of either in-memory objects or database records. The purpose of domain code is to facilitate read-only operations involving constant sObject domain values. It does this by (1) exposing frequently-evaluated sObject domain values as primitive public variables to be centrally accessed, and (2) encapsulating a set of value-returning methods for more complicated checks beyond those involving single primitive values.

_Caching with static variables_

Like in the utility layer, static variables are typically used to cache the results of expensive method calls so that every subsequent access in the same execution context is made a lot more performant.

_Final variables_

Barring highly extraordinary circumstances, a sObject’s domain values are always determined at build-time, not at runtime. For example, we typically do not expect the API name of a Record Type to be built or change dynamically from the time an execution context begins to the time it completes.

Since most, if not all, public variables in the domain constants classes are essentially wrappers around references to a sObject’s domain values, they should be marked final accordingly. The final keyword not only conveys helpful metadata to developers reading the codebase that these are constant values which should not be modified, but also ensures a runtime exception is thrown should they illegally attempt to do so.

2.4 FRAMEWORKS AND LIBRARIES

There are several cross-cutting concerns in Apex which can be simplified through the adoption of various frameworks and libraries. These concerns do not form a separate layer of their own, but are shared features of the codebase which affect the core operations performed in both the execution and the service layer.

When the cross-cutting concern is implemented via a method call to external code, this means we are using a library solution:

uow.commitWork();

Conversely when we are required to edit the code being called, this means we are operating in the position of a framework developer:

public inherited sharing class AsyncDispatcher implements Queueable, Database.AllowsCallouts {

    public void execute(QueueableContext context) {
        // Setup code...
        
        switch on currentRequest.Async_Type__c {
            when 'Attach Contract' {
                Set<Id> oppIds = new Set<Id>();
                for(Id oppId : currentRequest.Params__c.split(',')) {
                    oppIds.add(oppId);
                }
                    ContractService.generateContracts(oppIds);
                }
            }
            // Adding more scenarios requires adding more framework code
        }
    }
}

2.4.1 Diagnostics

Unlike other applications, Force.com lacks a robust diagnostics mechanism. There are several reasons why it is good practice to invest in diagnostic infrastructure from the beginning:

* Because debug log monitoring is time limited, we cannot count on it to track down an intermittent exception in production
* Because the development system is never 100% identical to the production system, even the best unit tests can’t reproduce every error scenario, especially in organizations with large amounts of users and/or data
* Investment in diagnostic infrastructure will pay for itself many times over in reduced support costs

For an implementation of a custom object based logging framework, see here (https://github.com/Aodigy/APEX_ApplicationLogger-deprecated-).

For an implementation of a platform events based logging framework, see here (https://github.com/Aodigy/APEX_ApplicationLogger).

2.4.2 Queueable



2.4.3 Others

Uow,
CalloutBuilder

3. Encapsulation

As a program evolves and acquires more features, it becomes complicated, with subtle dependencies between its components. Over time, complexity accumulates, and it becomes harder and harder for programmers to keep all of the relevant factors in their minds as they modify the system. Complexity increases inevitably over the life of any program.

To protect our fellow developers from being exposed to all of a system’s complexity at once, we need to reduce the dependency relationships in the system by encapsulating as much of our code as possible.

3.1 ACCESS MODIFIERS

The best practice is to always use the most restrictive access level possible for any given member while preserving functionality. The access level can always be elevated down the road where necessary.

3.1.1 Classes

When given the choice between creating a public or a global class,  we should keep it public since we are not ISV developers:

public inherited sharing class Example implements Database.Batchable<sObject> {
    // rest of logic
}

3.1.2 Fields

Fields in the outer class should be marked explicitly as private unless needed by callers:

public inherited sharing class Example {

    private String variable;
}

4.1.3 Methods

Methods in the outer class should be marked explicitly as private unless needed by callers:

public inherited sharing class Example {

    private static void exampleMethod() {
    }
}

4.1.4 Inner classes

There is actually a wide range of accessibility options when it come to inner classes. The most restrictive option which still fulfils the needs of callers should be chosen. Below is an example of this range in increasing order of accessibility:

_Private class, private property_

class InnerClass {
    String prop;
}

_Public class, private property_

public class InnerClass {
    String prop;
}

_Public class, public property with public getter and private setter_

public class InnerClass {
    public String prop { get; private set; }
}

_Public class, public property_

public class InnerClass {
    public String prop;
}

4.1.5 Test classes

All test classes should be private, and because it is a given that all members of private classes are necessarily private, it is unnecessary to further specify their access modifier.

The obvious exception to this rule is when a class annotated @isTest has been created for test utility purposes; for example a TestDataFactory class which contains public methods and is itself marked as public.

4.1.6 @TestVisible members

The @TestVisible annotation may be used to allow our test classes to gain elevated access into our normal classes. For example, we might need to test a method which posts to Chatter:

public inherited sharing class NotifySalesUsersService {
    
    @TestVisible private static String chatterGroupName = 'Sales Users';
    
    public static void postToChatter(Id recordId) {
        List<CollaborationGroup> groups = [Select Id, Name From CollaborationGroup
                                           Where Name = :chatterGroupName];
        if(groups.isEmpty()) {
            throw new CustomException('Could not find Sales Users Chatter Group');
        }
        
        String baseUrl = URL.getSalesforceBaseUrl().toExternalForm();
        FeedItem fi = new FeedItem(LinkUrl = baseUrl + '/' + recordId, 
                                   ParentId = groups[0].Id, 
                                   Title = 'Post to Chatter', 
                                   Type = 'LinkPost');
        insert fi;                                
    }
    
    class CustomException extends Exception {}
}

The problem is that although SeeAllData is false, the test class still sees the Chatter group to some degree (just enough to make it break, you can try this out yourself). In this case, without resorting to the (SeeAllData=true) annotation, we can still achieve what we need by shifting the data dependency to the chatterGroupName variable:

@isTest
private class NotifySalesUsersServiceTest {
    
    @isTest
    static void postToChatterTest() { 
        Account acc = TestDataFactory.createAccounts(1)[0];
        try {
            NotifySalesUsersService.postToChatter(acc.Id);
        } catch(Exception e) {
            System.assertEquals('CustomException', e.getTypeName());
        } finally {
            insert new CollaborationGroup(Name = 'Test', CollaborationType = 'Private');
            NotifySalesUsersService.chatterGroupName = 'Test';
            NotifySalesUsersService.postToChatter(acc.Id);
            System.assertEquals(1, [Select Id From FeedItem].size());
        }
    }
}

Because it does not make sense for chatterGroupName to be a public variable whose value can be manipulated by other classes outside of Apex tests, the correct access modifier in this case is private annotated by @TestVisible.

5. Limits

Apex governor limits fall into several categories:

* Limits that apply to a single execution context, regardless of packaging
* Limits that apply to a single execution context, where each package has its own set of limits
* Limits that apply to a 24-hour period for an organization

5.1 BULK PATTERNS

Bulk patterns and single object patterns are very different. Most of our Apex code should be designed to handle bulk operations. If we use bulk patterns everywhere, we will maintain a higher level of code consistency and improve the maintainability of the code.

5.1.1 Service layer methods

When designing methods in service layer classes, our default posture should be to use collection parameters. This encourages development of bulkified code within the method and avoids the caller having to call the method in a loop.

The following is an example of non-bulkified code:

AttachmentService.copyAllAttachmentsAcrossRecords(Id sourceId, Id targetId)

The following is an example of bulkified code:

AttachmentService.copyAllAttachmentsAcrossRecords(Map<Id, Id> sourceIdByTargetId)

Sometimes, implementing bulkified versions of service methods are more costly and complex than what the callers will realistically require, so this should not be seen as a fixed guideline, but should at least always be considered. In situations where the single-record pattern is currently applicable, one reasonable compromise could be to expose the non-bulkified method but have it call a bulkified implementation internally:

public inherited sharing class AttachmentService {

    public static void copyAllAttachmentsAcrossRecords(Id sourceId, Id targetId) {
        copyAllAttachmentsAcrossRecords(new Map<Id, Id>{targetId => sourceId});
    }
    
    private static void copyAllAttachmentsAcrossRecords(Map<Id, Id> sourceIdByTargetId) {
        // rest of logic
    }
}

This way, the bulkified logic is already written, and could be exposed as a public method in future if needed.

5.1.2 DML and callouts

One of the most subtle errors a beginning Apex programmer can make follows the pattern below:

public inherited sharing class ClassA {

    public static void method(Id accIds) {
        List<Contact> contacts = [Select Id From Contact
                                  Where AccountId In :accIds];
        
        for(Contact con : contacts) {
            ClassB.method(con);
        }
    }
}

public inherited sharing class ClassB {

    public static void method(Contact con) {
        con.LastName = 'test';
        update con;
    }
}

As we can see, the programmer has violated one of the most basic principles of never performing DML in a loop, but the mistake has been indirectly hidden by the method call to another class.

There is another more complicated variation of this mistake below:

public inherited sharing class ClassA {

    public static void method(Id accIds) {
        List<Contact> contacts = [Select Id From Contact
                                  Where AccountId In :accIds];
        
        for(Contact con : contacts) {
            ClassB.method(con);
        }
    }
}

public inherited sharing class ClassB {

    public static void method(Contact con) {
        // Code to do callout and get result from external system
        // ...

        con.LastName = result;
        update con;
    }
}

Whereas in the earlier example the code will fail only after more than 150 Contacts have been processed, in this example the code will fail for processing of 2 or more Contacts, as the system detects the attempt to perform a callout after DML:
[Image: Callout before DML in a loop.png]
To resolve both of these issues, the solution is to adopt the default posture of bulkification of all methods involving SOQL, DML and/or callouts in their implementation.

5.1.3 Future methods

Because no more than ten @future methods can be invoked within a single Apex transaction, it is important to make sure that @future methods are invoked in an efficient manner and that the code in the methods is efficient.

In the following example, a @future method is invoked in a loop:

List<Account> accounts = [Select Id From Account];
for(Account acc : accounts) {
    Example.futureMethod(acc.Id);
}

Here is the class that contains the method:

public inherited sharing class Example {

    public static void futureMethod(Id accId) {
        List<Contact> contacts = [Select Id, FirstName, LastName, Salutation From Contact
                                  Where AccountId = :accId];
        
        for(Contact con : contacts) {
            con.Description = con.Salutation + ' ' + con.FirstName + ' ' + con.LastName;
        }
        update contacts;     
    }
}

Since the @future method is invoked within the loop, it will be called N-times depending on the number of accounts being processed. So if there are more than ten accounts, this code will throw an exception for exceeding a governor limit of only ten @future invocations per Apex transaction. (For the particular purposes of this example, we will ignore the other violation of indirectly performing DML in a loop.)

Instead, the @future method should be invoked with a batch of records so that it is only invoked once for all records it needs to process:

Map<Id, Account> accounts = new Map<Id, Account>([Select Id From Account]);
Example.futureMethod(accounts.keySet());

And now the @future method is designed to receive a Set of Ids:

public inherited sharing class Example {

    public static void futureMethod(Id accIds) {
        List<Contact> contacts = [Select Id, FirstName, LastName, Salutation From Contact
                                  Where AccountId In :accIds];
        
        for(Contact con : contacts) {
            con.Description = con.Salutation + ' ' + con.FirstName + ' ' + con.LastName;
        }
        update contacts;     
    }
}

6. Testing

The most important reason to write tests is not to meet the 75% code coverage requirement, but to validate functionality. Do not fall into the trap of obsessing over 100% code coverage - the closer we get to the 100% mark, the more expensive tests become to write vis-à-vis the utility they provide. Furthermore, code coverage only measures that code was executed and has nothing to do with quality or even correctness.

6.1 CENTRALIZE OBJECT INITIALIZATION



6.2 ORGANIZING TESTS INTO CLASSES

One of the dilemmas we will inevitably face is deciding how many test methods to include in a test class.

The nice thing about including multiple test methods in a class is that it helps organize test methods and makes it easier for them to share common code. However, this is not a strong guiding principle for organizing our test classes. We can always place common code into a public test class. Hence, the suggestion is to combine tests in ways which make logical sense in our application. Place the tests which are related to each other in the same class.

For example, if we have a class named AuditFinancialsService, we would have another test class for it named AuditFinancialsServiceTest. If this class is part of a larger subsystem which performs a quarterly financial analysis that is made up of multiple classes, we might have test classes for each of the functional classes, and another higher-level test named QuarterlyFinancialsTest which validates the overall functionality but is not related to a specific class.

6.3 PREFER FUNCTIONAL TESTS OVER UNIT TESTS

In most software development, the focus of testing is on true unit tests - a unit test being a set of tests that validate a particular unit of code. For example, each class or module would have its own set of tests. The idea behind unit tests is to ensure that developers do not change the behaviour of individual software components. In theory, if the behaviour of individual components is unchanged, the behaviour of the entire system will remain consistent as well. So good unit tests, along with some integration tests (higher level tests that validate the behaviour of the system), are an effective strategy. The integration tests can even be manual if the unit tests are good enough.

Attempting to apply this approach to Salesforce is a mistake. The reason is simple. Where on other platforms the greatest risk to software stability are changes to code by other developers, on Salesforce the greatest risk to software stability are changes to organization metadata that are made outside of the software development process. In other words - an administrator breaking your application through some declarative change.

Unit tests (we can recognize these by their heavy use of mocks and stubs) are generally not effective at catching those kinds of changes. Only integration tests - tests that validate overall application functionality, are able to do this. So on Salesforce, our functional and integration tests come first. And if we only have time to build out one type of test, those are the tests we should build.

6.4 BULK TESTING

The reason for doing bulk testing is the same reason we do all testing in Salesforce - to validate the functionality of our program. This is especially important for trigger handler code, where too often we encounter success scenarios when we:

* Do smoke testing on UI
* Write successful tests against a single record operation
* Do not run into any issues during UAT

The project goes live, and suddenly a Dataloader job or a batch of records inserted externally through the Salesforce API throws errors or, worse still, corrupts data in production. Hence, the following bulk testing patterns are recommended:

* When testing Trigger handler code, simulate record operations of 200 (the default Apex batch size) at a go 
* For Apex code invoked from the UI, for e.g. VisualForce controllers or @AuraEnabled methods, test against the maximum number of records which might be affected by a single method invocation
* For Apex REST resources,  test against the maximum number of records which might be affected by a single method invocation

6.5 TESTING EXCEPTION HANDLERS

Good programming practice calls for generous use of exception handlers in our code, even for cases where we believe an exception is unlikely. One of the unintended consequences of the 75% code coverage requirement is that it tends to discourage the use of exception handlers because they are difficult to test, and the lack of those tests counts against the code coverage requirements.

The secret to testing exception handlers is actually quite simple: use Test.isRunningTest() and/or static variable(s) to generate a fake exception. For example, we might want to test this Batch Apex class:

public without sharing class DeleteAccountsBatch implements Database.Batchable<sObject>, Database.Stateful {
    
    @TestVisible private List<Exception> errors = new List<Exception>();
    
    public Database.QueryLocator start(Database.BatchableContext BC) {
        return Database.getQueryLocator('Select Id From Account');
    }
    
    public void execute(Database.BatchableContext BC, List<SObject> scope) {
        try {
            delete scope;
        } catch(Exception e) {
            errors.add(e);
        }
    }    
    
    public void finish(Database.BatchableContext BC) {
        if(!errors.isEmpty()) {
            Messaging.SingleEmailMessage mail = new Messaging.SingleEmailMessage();
            mail.setSubject('Errors occurred during batch process.');
            mail.setTargetObjectId(UserInfo.getUserId());
            mail.setSaveAsActivity(false);
            mail.setPlainTextBody(String.valueOf(errors));
            Messaging.sendEmail(new Messaging.Email[] { mail });
        }  
    }    
}

The errors variable serves as a toggle for simulating exceptions in test classes, as below:

@isTest
private class DeleteAccountsBatchTest {
    
    @isTest
    static void Test_deleteAccounts_error() {
        DeleteAccountsBatch b = new DeleteAccountsBatch();
        b.errors = new List<Exception>{new BatchApexException()};
        
        Test.startTest();
        Database.executeBatch(b);
        Test.stopTest();
    }  
    
    class BatchApexException extends Exception {}
}

6.6 RESOLVE RUNNING USER DEPENDENCIES

There are typically many places in the codebase which have a dependency on the attributes of the logged in user. For example:

public inherited sharing class ExampleClass {

    @AuraEnabled
    public static void exampleMethod() {
        if([Select Name From Profile Where Id = :UserInfo.getProfileId()].Name != 'System Administrator') {
            throw new AuraHandledException('Only System Admins allowed to use this functionality');
        }

        // Do rest of stuff here...
    }
    
}

When testing the exampleMethod, we might be tempted to assume that the test will always be run by a user with the System Administrator profile and thus ignore the guard clause. However, it is not inconceivable that the org might have differentiated System Administrator profiles either at present or in the future. Hence, in parts of the codebase where there are dependencies on the attributes of the logged in user, we should carefully mock these out using System.runAs functionality for a more future-proof solution.

7. Dealing with Legacy Code


