

## Overview

Selector options are a powerful mechanism for dynamically modifying or enriching the results of a query without changing method signatures or duplicating logic. This section is split for clarity and navigation.

---

## What Are Selector Options?

Selector options are enum values that act as flags or instructions for the selector, indicating that additional fields, related objects, or subqueries should be included in the query results.

They allow the calling code to request richer or more specific data sets without requiring multiple method overloads or custom query logic for each scenario.

---

## How Do Selector Options Work?

- The selector method (e.g., `selectById`, `search`) accepts a `Set<Object>` parameter representing the desired options.
- Inside `newQueryBuilder(Set<Object> selectorOptions)`, the selector inspects the set and conditionally modifies the query using the `QueryBuilder` utility.
- Options can trigger the inclusion of related fields, subqueries, or even recursive relationships (e.g., parent/child hierarchies).

### Example: Using Selector Options

Suppose you want to include the Account's Owner and RecordType in your query results only when requested:

```apex
public enum Options {
    WITH_OWNER,
    WITH_RECORDTYPE
}

public virtual override QueryBuilder newQueryBuilder(Set<Object> selectorOptions) {
    QueryBuilder builder = super.newQueryBuilder(selectorOptions);
    if (selectorOptions.contains(Options.WITH_OWNER)) {
        builder.addRelatedFields(OwnersSelector.newInstance(0, fieldOverrides).newQueryBuilder(selectorOptions), 'Owner');
    }
    if (selectorOptions.contains(Options.WITH_RECORDTYPE)) {
        builder.addRelatedFields(RecordTypesSelector.newInstance(0, fieldOverrides).newQueryBuilder(selectorOptions), 'RecordType');
    }
    return builder;
}
```

**Usage:**

```apex
List<Account> accounts = AccountsSelector.newInstance(0, fieldOverrides).selectById(
    new Set<Id>{'001...'},
    new Set<Object>{AccountsSelector.Options.WITH_OWNER, AccountsSelector.Options.WITH_RECORDTYPE}
);
```

This will return Account records with both the Owner and RecordType fields populated.

---

## Advanced Usage

Selector options can be used to:

- Add subqueries for related lists (e.g., Memberships, Billing Accounts)
- Recursively include parent or grandparent relationships by cloning and modifying the options set
- Filter related records (e.g., only active memberships)
- Prevent recursion or circular references by carefully managing which options are passed to related selectors

### Example: Adding a Filtered Subquery

```apex
if (selectorOptions.contains(Options.WITH_ACTIVE_MEMBERSHIPS)) {
    builder.addSubQuery(
        MembershipsSelector.newInstance(0, fieldOverrides).newQueryBuilder(new Set<Object>{
            MembershipsSelector.Options.FILTER_ACTIVE_STATUS
        }),
        'Memberships__r'
    );
}
```

---

## Cross-Selector Option Passing

A powerful feature of the selector options pattern is that options from other selectors can be included in the `selectorOptions` Set passed to a selector method. When the selector propagates these options to related selectors, those downstream selectors will recognize and process their own options, enriching the output across multiple selector boundaries.

This allows calling code to control the enrichment of deeply nested or related data without requiring each intermediate selector to have explicit knowledge of what downstream selectors need.

### Example: Passing Options for Related Selectors

```apex
// Calling code wants Accounts with Owner details AND the Owner's related Contact information
Set<Object> options = new Set<Object>{
    AccountsSelector.Options.WITH_OWNER,           // AccountsSelector option
    UsersSelector.Options.WITH_CONTACT,            // UsersSelector option (for Owner)
    ContactsSelector.Options.WITH_ACCOUNT          // ContactsSelector option (for Contact)
};

// This single call enriches Account → Owner → Contact → Account recursively
List<Account> accounts = AccountsSelector.newInstance(0, fieldOverrides).selectById(accountIds, options);
```

**How it works internally:**

1. `AccountsSelector.selectById()` receives all three options
2. When it sees `WITH_OWNER`, it calls `UsersSelector.newInstance(0, fieldOverrides).newQueryBuilder(selectorOptions)`, passing the full `selectorOptions` Set
3. `UsersSelector` recognizes `WITH_CONTACT` and calls `ContactsSelector.newInstance(0, fieldOverrides).newQueryBuilder(selectorOptions)`
4. `ContactsSelector` recognizes `WITH_ACCOUNT` and processes it accordingly

Each selector only processes the options it recognizes and ignores others, allowing the option set to carry instructions for the entire selector chain.

**Benefits:**

- **Simplified calling code** — No need to know the internal structure of selector relationships
- **Declarative enrichment** — Specify what data you need, not how to retrieve it
- **Composable options** — Mix options from multiple selectors in a single Set
- **Future-proof** — Adding new selector relationships doesn't require changes to calling code

**Important Considerations:**

- Downstream selectors will only process options they recognize (other options are ignored)
- Be mindful of circular references when passing options deeply (use option cloning/modification to prevent infinite loops)
- Document which downstream selector options are supported by your selector's options

---

## Handling Recursion and Option Management

When passing `selectorOptions` to downstream selectors, be mindful of potential recursion or circular references. Some options may need to be removed or replaced before passing them on, especially in recursive relationships (e.g., parent/child hierarchies).

### Example: Removing a Recursive Option Before Passing Downstream

```apex
if (selectorOptions.contains(Options.WITH_PARENT_2LEVELS)) {
    Set<Object> clonedOptions = selectorOptions.clone();
    clonedOptions.remove(Options.WITH_PARENT_2LEVELS);
    clonedOptions.add(Options.WITH_PARENT);
    builder.addRelatedFields(
        AccountsSelector.newInstance(0, fieldOverrides).newQueryBuilder(clonedOptions),
        'Parent'
    );
}
```

---

## Visual Flow: Selector Option Propagation

Cross-selector option passing:

```
Caller passes: {SelectorA.Options.WITH_B, SelectorB.Options.WITH_C}
  |
  |---> SelectorA.selectById(ids, selectorOptions)
            |
            |---> Recognizes SelectorA.Options.WITH_B
            |---> SelectorA.newQueryBuilder(selectorOptions)
                    |
                    |---> Passes all selectorOptions to SelectorB
                    |---> SelectorB.newInstance(0, fieldOverrides).newQueryBuilder(selectorOptions)
                            |
                            |---> Recognizes SelectorB.Options.WITH_C
                            |---> SelectorB enriches its output accordingly
```

---

## Best Practices Checklist

- ✅ Always pass `selectorOptions` to downstream selectors, unless you have a specific reason to modify them (e.g., to prevent recursion).
- ✅ Clone and modify `selectorOptions` as needed before passing them to avoid infinite loops or unwanted data inclusion.
- ✅ Document any option manipulation so future maintainers understand why certain options are added or removed.
- ✅ Keep options context-specific: Only define options that make sense for the selector's domain.
- ✅ Document each option: Make it clear what each option does and what related data it will include.
- ✅ Avoid excessive options: Too many options can make the selector hard to use and maintain. Group related options where possible.
- ✅ Use enums, not strings: Always use enums for options to ensure type safety and avoid typos.
- ✅ Default to minimal data: Only include additional fields or relationships when explicitly requested via options.

---

## Standard Selector Class Structure

Every Selector class follows a consistent structure, implementing required methods and properties that define its contract. Below is a skeleton example of a Selector class, demonstrating the essential components:

```apex
public virtual inherited sharing class ExampleSObjectSelector extends ApplicationSelector {

    // Options are used to enrich, mutate or apply static filters to returned data
    // See Selector Options
    public enum Options {
        // Define selector options here
    }

    // Inner class for typed search parameters (passed to search method)
    public class SearchParameters {
        // Define search parameter fields here
    }

    // Static factory methods for instantiation (used for dependency injection)
    public static ExampleSObjectSelector newInstance() {
        return (ExampleSObjectSelector) Application.Selector.newInstance(ExampleSObjectSelector.class);
    }

    public static ExampleSObjectSelector newInstance(Integer recordLimit) {
        return (ExampleSObjectSelector) Application.Selector.newInstance(ExampleSObjectSelector.class).setLimit(recordLimit);
    }

    public static ExampleSObjectSelector newInstance(Integer recordLimit, Set<SObjectField> fieldOverrides) {
        return (ExampleSObjectSelector) Application.Selectors.newInstance(ExampleSObjectSelector.class).setLimit(recordLimit).setFieldOverrides(fieldOverrides);
    }

    public static ExampleSObjectSelector newInstance(Integer recordLimit, Map<SObjectType, Set<SObjectField>> fieldOverrides) {
        return (ExampleSObjectSelector) Application.Selectors.newInstance(ExampleSObjectSelector.class).setLimit(recordLimit).setFieldOverrides(fieldOverrides);
    }

    // Specific configuration for overriding
    public override SObjectType getSObjectType() {
        return ExampleObject__c.SObjectType;
    }

    // See Field Management
    public override Set<SObjectField> getSObjectFieldList() { ... }

    public override List<QueryBuilder.Order> getOrderBy() { ... }

    // Override and define how Options are applied to the generated SOQL
    public override QueryBuilder newQueryBuilder() { ... }

    public override QueryBuilder newQueryBuilder(Set<Object> selectorOptions) { ... }

    // Example select method
    public virtual List<ExampleSObject__c> selectById(Set<Id> ids) {
        return selectById(ids, new Set<Object>());
    }

    public virtual List<ExampleSObject__c> selectById(Set<Id> ids, Set<Object> selectorOptions) { ... }

    // Recommended: Search method for dynamic queries
    public List<ExampleSObject__c> search(SearchParameters searchParams, Boolean matchAll) { ... }

    public List<ExampleSObject__c> search(SearchParameters searchParams, Set<Object> selectorOptions, Boolean matchAll) { ... }

    @TestVisible
    private String getSearchSoql(SearchParameters searchParams, Set<Object> selectorOptions, Boolean matchAll) { ... }
}
```
