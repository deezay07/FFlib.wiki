# Application Framework Architecture

## Diagram

*(Diagram: image-20260602-043859.png)*

Only the key components are documented in detail below.

---

## Entry Points Layer

### Controllers

**Description**

Lightning Web Component (LWC) and Visualforce controllers that expose server-side methods to the UI using `@AuraEnabled` annotations. Controllers serve as the entry point for user interactions, orchestrating calls to Service Classes, Selectors, and other business logic components while managing UI-specific concerns like data transformation and error handling. Business logic in controllers is always kept to a minimum and business logic is preferred in Service classes.

**Relationships**

| Component | Relationship Type | Description |
|---|---|---|
| Service Classes | Uses | Controllers invoke service class methods to execute business logic |
| ApplicationSelector | Uses | Controllers call selectors to retrieve data for display |
| ApplicationUnitOfWork | Uses | Controllers may instantiate UOW for complex multi-object operations |
| Utility Classes | Uses | Controllers leverage utilities for formatting, validation, and helper functions |
| ApplicationDatabase | Uses | Controllers may use database directly for simple DML operations |

### Actions

**Description**

Actions expose invocable automation capabilities to Agentforce and Salesforce Flows using `@InvocableMethod` annotations. Actions serve as the entry point for declarative and agent-driven interactions, orchestrating calls to Service Classes, Selectors, and other business logic components while managing action-specific concerns like input/output data contracts, validation, and error handling. Business logic in actions is always kept to a minimum and is preferred in Service classes.

**Relationships**

| Component | Relationship Type | Description |
|---|---|---|
| Service Classes | Uses | Actions invoke service class methods to execute business logic |
| ApplicationSelector | Uses | Actions call selectors to retrieve data for display |
| ApplicationUnitOfWork | Uses | Actions may instantiate UOW for complex multi-object operations |
| Utility Classes | Uses | Actions leverage utilities for formatting, validation, and helper functions |
| ApplicationDatabase | Uses | Actions may use database directly for simple DML operations |

---

## Automation Layer

### ApplicationTriggerHandler (Trigger Handlers)

**Description**

Abstract base class that provides the foundation for all SObject trigger handlers in the framework. Trigger handlers manage trigger execution flow, register and execute trigger modules, maintain a shared Unit of Work across all modules, and provide record filtering capabilities to optimize module performance by pre-filtering records before module execution.

**Runtime Relationships**

| Component | Relationship Type | Description |
|---|---|---|
| ApplicationModule | Orchestrates | Handler instantiates and invokes registered modules based on trigger events |
| ApplicationUnitOfWork | Creates | Handler creates a single UOW instance shared across all modules in trigger execution |
| ApplicationRecursion | Uses | Handler works with recursion control to manage trigger re-entry scenarios |
| Utility Classes | Uses | Handler may leverage utilities for record filtering and data transformation |

### ApplicationModule (Trigger Modules)

**Description**

Abstract base class for implementing modular, event-specific business logic within triggers. Modules are registered with trigger handlers and execute in a defined sequence, receiving trigger context (records, old records) and a shared Unit of Work for registering DML operations, enabling clean separation of concerns and maintainable trigger logic.

**Runtime Relationships**

| Component | Relationship Type | Description |
|---|---|---|
| ApplicationTriggerHandler | Orchestrated By | Modules are instantiated and invoked by trigger handlers |
| ApplicationUnitOfWork | Uses | Modules register DML operations and async work on the shared UOW |
| Service Classes | Uses | Modules delegate complex business logic to service classes |
| ApplicationSelector | Uses | Modules query data using selectors for decision-making and enrichment |
| Utility Classes | Uses | Modules use utilities for calculations, validations, and transformations |
| ApplicationDatabase | Does not use | Modules typically do not use database directly unless specifically required |
| AsyncWorker | Registers | Modules can register async workers on the UOW for deferred processing |
| MockUtility | Mocked By | MockUtility provides stubbed implementations for testing |

---

## Business Logic Layer

### Service Classes

**Description**

Service classes encapsulate complex business logic and orchestrate operations across multiple SObjects and systems. They are typically accessed via the `getInstance()` pattern using `Application.Utilities`, provide a clear API for business operations, and handle cross-cutting concerns like security context (with/without sharing), external integrations, and complex validation rules.

**Runtime Relationships**

| Component | Relationship Type | Description |
|---|---|---|
| Controllers | Used By | Controllers invoke service methods for business operations |
| ApplicationModule | Used By | Modules delegate business logic to service classes |
| ApplicationSelector | Uses | Services query data using selectors |
| ApplicationUnitOfWork | Uses | Services use UOW to register multi-object DML operations |
| ApplicationDatabase | Uses | Services may use database for immediate DML operations |
| Utility Classes | Uses | Services leverage utilities for supporting operations |
| AsyncWorker | Registers/Uses | Services may register async workers for deferred processing |
| MockUtility | Mocked By | MockUtility provides stubbed implementations for testing |

### Utility Classes

**Description**

Stateless helper classes that provide reusable, focused functionality across the application such as data formatting, cryptography, date calculations, and collection manipulation. Utilities are typically accessed via `Application.Utilities.getInstance()` for singleton instances or direct static method calls, and should not maintain state or perform DML operations directly.

**Runtime Relationships**

| Component | Relationship Type | Description |
|---|---|---|
| Controllers | Used By | Controllers use utilities for formatting and validation |
| Service Classes | Used By | Services leverage utilities for supporting operations |
| ApplicationModule | Used By | Modules use utilities for calculations and transformations |
| ApplicationSelector | Used By | Selectors may use utilities for query building and filtering |
| ApplicationTriggerHandler | Used By | Trigger handlers use utilities for record filtering |
| ApplicationTestDataFactory | Used By | Test factories use utilities to generate realistic test data |
| AsyncWorker | Used By | Async workers leverage utilities for data processing |
| MockUtility | Mocked By | MockUtility provides stubbed implementations for testing |

---

## Database Orchestration Layer

### ApplicationUnitOfWork (Unit of Work Orchestration)

**Description**

Orchestrates DML operations across multiple SObject types within a single transaction, ensuring consistent governor limit management and transactional integrity. UOW provides async work registration via AsyncWorker, manages DML ordering to respect lookup relationships, and offers platform event-based async execution with retry logic and depth control for async stack management.

**Runtime Relationships**

| Component | Relationship Type | Description |
|---|---|---|
| ApplicationModule | Used By | Modules register DML and async work on shared UOW instance |
| ApplicationTriggerHandler | Created By | Trigger handlers instantiate UOW for each trigger execution |
| Service Classes | Used By | Services use UOW to coordinate multi-object operations |
| Controllers | Used By | Controllers may use UOW for complex transactional operations |
| ApplicationDatabase | Uses | UOW delegates actual DML execution to ApplicationDatabase |
| AsyncWorker | Registers | UOW registers AsyncWorker instances for deferred execution |
| ApplicationEmailService | Uses | UOW uses ApplicationEmailService to trigger flow-based email notifications |

### ApplicationDatabase (DML Integration)

**Description**

Provides a mockable abstraction layer over Salesforce Database methods (insert, update, delete, upsert) enabling comprehensive test isolation without requiring actual DML operations. ApplicationDatabase is accessed via `Application.Utilities.getInstance()` and wraps platform Database methods while maintaining identical signatures for seamless stubbing in tests.

**Runtime Relationships**

| Component | Relationship Type | Description |
|---|---|---|
| ApplicationUnitOfWork | Used By | UOW delegates all actual DML execution to ApplicationDatabase |
| Service Classes | Used By | Services use ApplicationDatabase for immediate DML operations |
| ApplicationModule | Used By | Modules may use ApplicationDatabase for specialized DML scenarios |
| Controllers | Used By | Controllers use ApplicationDatabase for simple DML operations |
| MockUtility | Mocked By | MockUtility provides stubbed implementations for testing |
| ApplicationTestDataFactory | Uses | Test factories use ApplicationDatabase to insert test data |

---

## Supporting Framework Class Layer

### ApplicationRecursion (Recursion Control)

**Description**

Manages trigger recursion by tracking which records have been processed and determining if field values have changed since the last iteration. ApplicationRecursion captures the initial state of records before any processing occurs, preventing unnecessary re-execution when automation (workflows, process builders) triggers additional update operations on the same records during a transaction.

**Runtime Relationships**

| Component | Relationship Type | Description |
|---|---|---|
| ApplicationTriggerHandler | Used By | Trigger handlers use recursion control to set initial state and manage re-entry |
| ApplicationModule | Used By | Modules call recursion control to filter records that have actually changed |
| Service Classes | Used By | Services may use recursion control to prevent redundant processing |
| Application Factories | Instantiated By | Accessed via `Application.Utilities.getInstance()` |

### ApplicationLogger (Logging)

**Description**

Provides centralized logging capabilities for exceptions, DML failures, and informational messages with configurable severity levels (ERROR, INFO, ALL). ApplicationLogger creates `ExceptionLog__c` records with detailed context including application name, class name, method name, and stack traces, supporting comprehensive error monitoring and debugging across the application.

**Runtime Relationships**

| Component | Relationship Type | Description |
|---|---|---|
| ApplicationUnitOfWork | Used By | UOW logs async framework execution issues and DML failures |
| AsyncWorker | Used By | Async workers log execution errors and retry attempts |
| Service Classes | Used By | Services log business logic exceptions and integration failures |
| Controllers | Used By | Controllers log user-facing errors and UI exceptions |
| ApplicationModule | Used By | Modules log trigger-based processing errors |
| ApplicationDatabase | Used By | Database wrapper logs DML operation failures |
| Application Factories | Instantiated By | Accessed via `Application.Utilities.getInstance()` |

---

## Testing Layer

### MockUtility (Testing Code using Stubs)

**Description**

Provides comprehensive mocking and stubbing capabilities for isolated unit testing using the fflib_ApexMocks framework. MockUtility offers helper methods to mock Selectors, Services, Utilities, Modules, and Database operations, automatically configures stub behaviors for chained method calls, and captures DML operations for verification in test assertions.

**Runtime Relationships**

| Component | Relationship Type | Description |
|---|---|---|
| ApplicationSelector | Mocks | Creates stubbed selector instances via Application.Selectors factory |
| Service Classes | Mocks | Creates stubbed service instances via Application.Utilities factory |
| Utility Classes | Mocks | Creates stubbed utility instances via Application.Utilities factory |
| ApplicationModule | Mocks | Creates stubbed module instances via Application.Modules factory |
| ApplicationDatabase | Mocks | Creates stubbed database instances for DML verification |
| ApplicationUnitOfWork | Mocks | Creates stubbed UOW instances for interaction verification |
| ApplicationTestDataFactory | Used By | Test factories use `MockUtility.disableTriggerExecution()` |

### ApplicationTestDataFactory (Test Data Factories)

**Description**

Provides centralized, standardized methods for creating test data across all test classes, ensuring consistency in test record structure and reducing code duplication. Test data factories support bulk record creation with sequential field values, optional ID generation for relationship setup, and domain-specific factories (e.g., ApplicationTestDataFactoryCase) for specialized test scenarios.

---

## Asynchronous Layer

### AsyncWorker (Async Framework)

**Description**

Abstract base class for implementing asynchronous business logic executed via platform events and queueable Apex. AsyncWorker provides configurable retry logic on lock failures, SObject grouping to reduce lock contention, depth control to prevent runaway async chains, and serializable parameter passing with custom deserialization support for complex data structures.

**Runtime Relationships**

| Component | Relationship Type | Description |
|---|---|---|
| ApplicationUnitOfWork | Registered On | Workers are registered on UOW for deferred execution |
| ApplicationModule | Created By | Modules create and register async workers during trigger execution |
| Service Classes | Created By | Services create async workers for long-running operations |
| Controllers | Created By | Controllers may create workers for user-initiated async processes |
| ApplicationSelector | Uses | Workers use selectors to query data during execution |
| Utility Classes | Uses | Workers leverage utilities for data processing |
| ApplicationDatabase | Uses | Workers use database for DML operations if UOW is not available during execution |
| ApplicationUnitOfWork | Uses | Workers use UOW for complex DML orchestration and proper async error handling |

---

## Factory Layer

### Application Factories

**Description**

The Application class provides centralized factory instances (`Application.Utilities`, `Application.Selectors`, `Application.Modules`) that manage instantiation and dependency injection across the framework. Factories enable singleton pattern for utilities and services, support stub injection for unit testing isolation, and provide consistent object creation patterns throughout the codebase.

**Runtime Relationships**

| Component | Relationship Type | Description |
|---|---|---|
| ApplicationSelector | Instantiates | Application.Selectors factory creates selector instances |
| Service Classes | Instantiates | Application.Utilities factory creates service instances |
| Utility Classes | Instantiates | Application.Utilities factory creates utility instances |
| ApplicationModule | Instantiates | Application.Modules factory creates module instances |
| MockUtility | Configures | MockUtility injects stubs into factory instances |
| Controllers | Uses | Controllers access factories to obtain service/selector instances |
| ApplicationTriggerHandler | Uses | Trigger handlers access factories for module instantiation |

---

## Data Access Layer

### ApplicationSelector (Selectors)

**Description**

Abstract base class providing the data access layer for SOQL queries with standardized field selection, consistent query patterns, and built-in support for dynamic filtering. Selectors ensure inherited sharing context, implement the QueryBuilder pattern for dynamic SOQL construction, support field overrides for performance optimization, and provide limit/offset capabilities for pagination and governor limit management.

**Runtime Relationships**

| Component | Relationship Type | Description |
|---|---|---|
| Controllers | Used By | Controllers call selectors to retrieve data for UI display |
| Service Classes | Used By | Services use selectors to query data for business logic |
| ApplicationModule | Used By | Modules use selectors for trigger-based data queries |
| AsyncWorker | Used By | Async workers use selectors to query data during execution |
| @Test classes | Used By | Tests use selectors to verify data creation |
| @Test classes | Mocks | Test classes mock selectors to inject specific data for test verification |
| QueryBuilder | Uses | Selectors use QueryBuilder for dynamic SOQL construction |
| Application Factories | Instantiated By | Application.Selectors factory creates selector instances |

### QueryBuilder (Dynamic SOQL)

**Description**

Provides a fluent API for building dynamic SOQL queries programmatically with support for complex conditions, field selection, ordering, grouping, and aggregate functions. QueryBuilder ensures proper SOQL syntax, supports relationship queries (parent and child), and integrates with ApplicationSelector to enable flexible, maintainable data access patterns without string concatenation.

**Runtime Relationships**

| Component | Relationship Type | Description |
|---|---|---|
| ApplicationSelector | Used By | Selectors use QueryBuilder to construct dynamic SOQL queries |
| Service Classes | Does not use | Services do not typically use QueryBuilder directly |
| Utility Classes | Does not use | Utilities do not typically use QueryBuilder directly |
| Controllers | Does not use | Controllers do not typically use QueryBuilder directly |

---

## Example — Pattern Walkthrough: SSSW Case Articles

*(Reference: Pattern Example - SSSW Case Articles - Page 1.png)*

1. A **Case** is inserted and `CaseCommonTrigger` is fired.
2. `CaseCommonTrigger` invokes the `CaseAutomationTriggerHandler`, which is responsible for executing all of the modules registered for the Case object.
3. `CaseAutomationTriggerHandler` invokes `MyCustomerCaseArticleModule`, which is responsible for linking an article stored in the database to the case via a lookup field. This is only possible if the article already exists in the database.
4. A call to the `ArticlesSelector` is made to confirm whether an article exists locally or not.
5. In this scenario, the article does not already exist in the database, so further processing is required in an async context — the module queues an async job. *(This signifies the conclusion of the first transaction.)*
6. The Queueable interface passes execution to `MyCustomerArticleService`. This service class is responsible for coordinating subsequent actions.
7. The Selector class is invoked from the Service class as needed.
8. The Selector class is invoked from the Service class as needed.
9. The Service class invokes `TIBCOArticleService` *(to be refactored)* to call out to the integration layer and retrieve the article, storing it in the database (possibly should store this in a Unit of Work).
10. `MyCustomerArticleService` performs DML operations via UoW capability.
11. UoW subsequently invokes `CaseCommonTrigger` again, as a Case record may have been updated.
12. Execution is passed back to `CaseAutomationTriggerHandler` to coordinate additional processing as needed.
13. Finally, the UoW is committed to the database and execution is over.
