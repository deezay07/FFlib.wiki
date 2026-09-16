

## Overview

Selectors can expose data retrieval through two primary patterns: named methods (e.g., `selectById`, `selectByName`) or a generic search method with a `SearchParameters` class. Understanding when to use each pattern is crucial for maintainability and usability.

---

## Named Methods (`selectByX`)

**What are named methods?**

Named methods are specific, purpose-built query methods that accept explicit parameters for filtering.

### Example

```apex
public List<Account> selectById(Set<Id> ids, Set<Object> selectorOptions) {
    QueryBuilder qb = newQueryBuilder(selectorOptions)
        .addConditions()
        .add(new QueryBuilder.SimpleCondition('Id IN :ids'))
        .endConditions();
    return Database.query(qb.build());
}

public List<Account> selectByName(Set<String> names, Set<Object> selectorOptions) {
    QueryBuilder qb = newQueryBuilder(selectorOptions)
        .addConditions()
        .add(new QueryBuilder.SimpleCondition('Name IN :names'))
        .endConditions();
    return Database.query(qb.build());
}
```

### Advantages

- **Explicit and self-documenting**: Method name clearly indicates what criteria are used
- **Type-safe**: Parameters are strongly typed, reducing errors
- **Simple for common queries**: Easy to use for straightforward, frequently-used query patterns
- **Clear intent**: Calling code is immediately readable: `selectById(accountIds, options)`

### Disadvantages

- **Method explosion**: Multiple filter combinations lead to many methods (`selectByNameAndStatus`, `selectByNameAndCreatedDate`, etc.)
- **Inflexible**: Adding new filter criteria requires new methods
- **Parameter overload**: Methods with many parameters become unwieldy
- **Limited composability**: Difficult to support optional or dynamic filtering

### When to Use

- For the most common query patterns (e.g., `selectById` is virtually always present)
- When the query criteria are fixed and well-defined
- For simple, single-criterion or two-criterion queries
- When type safety and explicitness are paramount

---

## Search Method with SearchParameters

**What is a search method?**

A search method accepts a `SearchParameters` inner class that encapsulates all possible filter criteria. The method dynamically builds the query based on which parameters are populated.

### Example

```apex
public class SearchParameters {
    public Set<String> names;
    public Set<String> industries;
    public Datetime createdAfter;
    public Datetime createdBefore;
    public Set<Id> ownerIds;
    public Boolean isActive;
}

public List<Account> search(SearchParameters params, Boolean matchAll) {
    return search(params, new Set<Object>(), matchAll);
}

public List<Account> search(SearchParameters params, Set<Object> selectorOptions, Boolean matchAll) {
    return (List<Account>) Database.query(getSearchSoql(searchParams, selectorOptions, matchAll));
}

public List<Account> getSearchSoql(SearchParameters params, Set<Object> selectorOptions, Boolean matchAll) {
    QueryBuilder builder = newQueryBuilder(selectorOptions);
    QueryBuilder.ConditionsManager conditions = builder.addConditions();
    Integer conditionCount = 0;

    if (params.names != null) {
        conditions.add(new QueryBuilder.SimpleCondition(Account.Name + ' in :params.names'));
        conditionCount++;
    }
    if (params.industries != null) {
        conditions.add(new QueryBuilder.SimpleCondition(Account.Industry + ' in :params.industries'));
        conditionCount++;
    }
    if (params.createdAfter != null) {
        conditions.add(new QueryBuilder.SimpleCondition(Account.CreatedDate + ' >= :params.createdAfter'));
        conditionCount++;
    }
    if (params.createdBefore != null) {
        conditionCount++;
        conditions.add(new QueryBuilder.SimpleCondition(Account.CreatedDate + ' <= :params.createdBefore'));
        conditionCount++;
    }
    if (params.ownerIds != null) {
        conditions.add(new QueryBuilder.SimpleCondition(Account.OwnerId + ' in :params.ownerIds'));
        conditionCount++;
    }
    if (params.isActive != null) {
        conditions.add(new QueryBuilder.SimpleCondition(Account.IsActive__c + ' = :params.isActive'));
        conditionCount++;
    }

    // build our condition string which would end up being something like the following:
    // 1 AND 2 AND 3
    // 1 OR 2 OR 3
    String conditionOrder = '';
    for (Integer i = 0; i < conditionCount; i++) {
        conditionOrder += (!String.isEmpty(conditionOrder) ? (matchAll ? ' AND ' : ' OR ') : '') + ' ' + (i + 1);
    }
    conditions.setConditionOrder(conditionOrder);

    return conditions.endConditions().toSoqlString();
}
```

### Advantages

- **Scalable**: Single method handles unlimited filter combinations
- **Flexible**: Easy to add new filter criteria without changing method signatures
- **Composable**: Supports optional, dynamic filtering based on runtime conditions
- **Reduces method count**: Eliminates the need for many specific `selectByX` methods
- **Readable parameter object**: All search criteria are grouped in a single, typed class

### Disadvantages

- **Less explicit**: Calling code must instantiate and populate `SearchParameters`
- **More verbose**: Requires more lines of code to set up parameters
- **Potential for misuse**: Callers may not populate required fields, leading to overly broad queries
- **Requires discipline**: Must validate parameter combinations and guard against non-selective queries

### When to Use

- For complex or multi-criteria queries
- When filter combinations are dynamic or user-driven (e.g., list views, search screens)
- When you anticipate frequent addition of new filter criteria
- For selectors that support rich querying capabilities

---

## Tradeoffs and Decision Matrix

| Consideration | Named Methods | Search Method |
|---|---|---|
| Common, fixed queries | Preferred | Overkill |
| Dynamic, multi-criteria queries | Not scalable | Preferred |
| Readability at call site | Excellent | Good (requires parameter setup) |
| Maintainability (adding filters) | Low (new methods) | High (add to SearchParameters) |
| Type safety | Excellent | Good (parameters are typed) |
| Risk of method explosion | High | None |
| Risk of non-selective queries | Low | Moderate (must validate) |

It is common practice for selectors to expose **both** named methods and a search method.

---

## Search Parameter Design Guidelines

- **Use meaningful property names**: `names` not `nameFilter`
- **Bulkify parameters as a general rule**: `Set<String> names` not `String name`
- **Support range queries clearly**: `createdAfter`, `createdBefore` (not `createdDateRange`)
- **Document required vs. optional parameters**: Use inline comments or class-level documentation
- **Guard against empty queries**: Require at least one filter criterion to prevent full table scans
- **Validate parameter combinations**: Throw exceptions if mutually exclusive parameters are provided *(optional, but recommended)*

### Search Method Validation Example

```apex
public List<Account> search(SearchParameters params, Set<Object> selectorOptions, Boolean matchAll) {
    // Optional, but recommended
    // Validate: at least one filter must be provided
    if (params.names == null && params.industries == null && params.createdAfter == null) {
        throw new SearchParameterException('At least one search criterion must be provided');
    }

    // Build query dynamically
    QueryBuilder qb = newQueryBuilder(selectorOptions);
    // ... add conditions based on params
    return Database.query(qb.build());
}
```

### `matchAll` Parameter

The `matchAll` boolean parameter controls whether multiple criteria are combined with `AND` (match all) or `OR` (match any):

- `matchAll = true` → All conditions must be satisfied (AND logic)
- `matchAll = false` → Any condition can be satisfied (OR logic)

This is typically implemented by conditionally wrapping conditions in `OR()` blocks in the `QueryBuilder`.
