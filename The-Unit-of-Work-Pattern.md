<html>
<body>
<!--StartFragment--><html><head></head><body><h1>The Unit of Work Pattern — Comprehensive Notes</h1>
<p><em>Episode 5 of the Separation of Concerns &amp; Apex Common Library series (Coding with the Force), combined with the companion GitHub wiki article.</em></p>
<p>Source video: <a href="https://youtu.be/ugr7OCZ3ZOM">The Unit of Work Pattern</a>
Source article: <a href="https://github.com/Coding-With-The-Force/Salesforce-Separation-Of-Concerns-And-The-Apex-Common-Library/wiki/05">05) The Unit of Work Pattern — GitHub Wiki</a>-The-Unit-of-Work-Pattern)</p>
<hr>
<h2>What Is the Unit of Work Pattern (UOW)?</h2>
<p>A <strong>Unit of Work</strong> "maintains a list of objects affected by a business transaction and coordinates the writing out of changes and the resolution of concurrency problems" <em>(Martin Fowler's definition)</em>.</p>
<p>In practical terms: the pattern's purpose is to <strong>encapsulate all your DML operations (database transactions) into one unit</strong>, and execute them all together, at the exact same moment — rather than scattering individual <code>insert</code>/<code>update</code>/<code>delete</code> statements throughout your codebase.</p>
<p>Key implications:</p>
<ul>
<li>The goal is to <strong>simplify DML</strong> and only commit changes to the database when it's truly time to commit — not sprinkled ad hoc throughout your logic.</li>
<li>Given Salesforce's strict <strong>governor limits around DML</strong>, this pattern is important to employ in some form in any serious org.</li>
<li>Because a UOW "maintains a list of objects affected by a business transaction," this pattern is most prevalent in the <strong>service layer</strong> (where business logic lives).</li>
<li>The UOW pattern helps <strong>prevent data inconsistencies</strong>: it only commits work once <em>all</em> DML operations in the transaction succeed, and rolls the whole transaction back if any operation fails.</li>
</ul>
<hr>
<h2>Why Use the Unit of Work Pattern?</h2>
<h3>1. Doing DML in a Single, Coordinated Transaction</h3>
<p>Instead of executing separate DML statements scattered across your code, you <strong>register</strong> the records you want to insert/update/delete as you go, and then commit them <strong>all at once</strong>. This:</p>
<ul>
<li>Minimizes the number of actual DML transactions performed (important given Salesforce's DML limits).</li>
<li>Naturally encourages <strong>bulkification</strong> — finishing 100% of your record creation/modification <em>before</em> actually committing to the database, rather than doing multiple partial commits.</li>
</ul>
<h3>2. Consistency Across the Codebase</h3>
<p>Without a UOW pattern, DML handling tends to become wildly inconsistent across a growing codebase:</p>
<ul>
<li>Some places wrap inserts in <code>try/catch</code> with error logging; others don't.</li>
<li>Some updates use <code>Database.update(..., false)</code> (allow partial failure); others don't handle failure at all.</li>
<li>Some places set <strong>savepoints</strong> for rollback; others don't.</li>
</ul>
<p>As an org matures (the video cites a real example of a <strong>12-year-old org with 8,000+ lines of code</strong> dedicated purely to inserting records, with a different variation of transaction handling per developer), this inconsistency compounds and becomes extremely difficult to maintain — a change to error handling or transaction logic might require updating hundreds of scattered locations.</p>
<p>A UOW class centralizes all of this: transaction management, error handling, and rollback logic all live in <strong>one place</strong> that you maintain over time — potentially saving hundreds or thousands of lines of duplicated/inconsistent code.</p>
<h3>3. Transactional Safety / Rollback Handling</h3>
<p>Example scenario from the video: inserting Contacts for Cases, then updating those Cases to link them together.</p>
<ul>
<li>Without a UOW: if the Contact insert succeeds but the Case update fails, there's nothing in place to roll back the successful insert — leaving orphaned Contacts with no linked Case.</li>
<li>With a UOW: all operations are registered together and committed as a single transaction. If any part fails, the whole set can be rolled back to the pre-transaction state using a <strong>savepoint</strong> (<code>Database.rollback(savepoint)</code>), preventing inconsistent/orphaned data.</li>
</ul>
<h3>4. DML Mocking for Unit Tests</h3>
<p>Having a dedicated layer that handles all your DML transactions makes it possible to <strong>mock that layer in unit tests</strong> — creating a fake, controlled version of the DML-handling class rather than hitting real DML during a test. This is foundational for proper unit testing (versus integration testing) and is covered in much greater depth later in the wiki series (see: <em>Unit Tests vs. Integration Tests</em> and <em>Mocking with Apex Mocks</em>).</p>
<hr>
<h2>Benefits Summary (Per the Wiki)</h2>

Benefit | Description
-- | --
Massive code reduction | Centralizes DML logic instead of duplicating it across the codebase.
Consistency | Every DML transaction is handled the same way — same error handling, same transaction management.
Bulkification | Encourages finishing all record changes before committing, minimizing DML statement counts.
DML Mocking | Enables mocking the DML layer for true unit testing.


<hr>
<h2>Code Example: Without a Unit of Work</h2>
<p>The video shows a simple class with two methods — one to insert Cases, one to update Cases — with <strong>inconsistent handling</strong>:</p>
<pre><code class="language-apex">public void insertCases(List&lt;Case&gt; cases) {
    try {
        insert cases;
    } catch (Exception e) {
        // log error / throw exception
    }
}

public void updateCases(List&lt;Case&gt; cases) {
    // No try/catch at all
    // Using allOrNothing = false, accepting that some records may silently fail
    Database.update(cases, false);
}
</code></pre>
<p><strong>Problems illustrated:</strong></p>
<ul>
<li>Two different DML handling approaches within the <em>same class</em> (one uses <code>try/catch</code>, the other silently allows partial failure).</li>
<li>No savepoint or rollback logic — if a dependent operation (e.g., inserting related Contacts) partially succeeds while a later operation fails, there is nothing to undo the partial success.</li>
<li>As more classes are added over time (e.g., one that inserts Opportunities with yet another error-handling style), inconsistency compounds across the org.</li>
</ul>
<hr>
<h2>Code Example: With a Unit of Work (Apex Common Library)</h2>
<p>Using the <code>fflib_SObjectUnitOfWork</code> class from the Apex Common Library:</p>
<pre><code class="language-apex">public class TaskServiceImpl {

    public void createTasks(Set&lt;Id&gt; recordIds) {
        // Instantiate the Unit of Work
        fflib_ISObjectUnitOfWork uow = Application.UnitOfWork.newInstance();

        // Pass the Unit of Work down into the domain layer,
        // where the actual record changes get registered against it
        someDomainClass.createTasks(recordIds, uow);

        // Commit everything registered on the Unit of Work in one transaction
        uow.commitWork();
    }
}
</code></pre>
<p>Inside the domain class, instead of calling <code>insert</code>/<code>update</code> directly, records are <strong>registered</strong> onto the shared Unit of Work (e.g., <code>uow.registerNew(...)</code>, <code>uow.registerDirty(...)</code>), and the actual DML doesn't happen until <code>commitWork()</code> is called back in the service layer.</p>
<h3>What Happens Inside <code>commitWork()</code></h3>
<p>Per the video's walkthrough of the <code>fflib_SObjectUnitOfWork</code> internals:</p>
<ol>
<li>A <strong>savepoint</strong> is set before any DML begins.</li>
<li><code>doCommitWork()</code> is called, which iterates through the full list of registered objects and performs all the necessary inserts/updates/deletes as part of one coordinated transaction.</li>
<li>If <code>doCommitWork()</code> fails for any reason, the exception is caught and <code>Database.rollback(savepoint)</code> is called — reverting the database to its state <em>before</em> any of the transaction's DML began.</li>
</ol>
<p>This ensures that partial failures (e.g., Contacts inserted successfully but the linked Case update fails) can't leave the org in an inconsistent state — the whole transaction rolls back together.</p>
<p><strong>Note:</strong> the Apex Common Library's implementation isn't the only option — other Unit of Work libraries/frameworks exist for Apex. The core value is in the <em>pattern</em> itself, not being tied to one specific library.</p>
<hr>
<h2>Key Takeaways</h2>
<ul>
<li>The Unit of Work pattern <strong>encapsulates all DML operations for a business transaction into a single, coordinated commit</strong>.</li>
<li>It significantly <strong>reduces code volume</strong> by centralizing DML/error handling/transaction logic instead of duplicating it everywhere.</li>
<li>It <strong>enforces consistency</strong> — every part of your org handles inserts, updates, deletes, error handling, and rollbacks the same way.</li>
<li>It naturally supports <strong>bulkification</strong>, keeping DML statement counts low and within governor limits.</li>
<li>It's foundational for <strong>DML mocking in unit tests</strong> — a topic explored in depth later in the series.</li>
<li>It's most relevant to your <strong>service layer</strong>, since that's where business transactions and their associated record changes are coordinated.</li>
</ul>
<hr>
<h2>What's Next</h2>
<p>Next episode in the series: a deeper dive into the <strong><code>fflib_SObjectUnitOfWork</code></strong> class itself — its internal methods and how to actually leverage it as your Unit of Work implementation.</p>
<p><a href="https://github.com/Coding-With-The-Force/Salesforce-Separation-Of-Concerns-And-The-Apex-Common-Library/wiki/06">Part 6: The fflib_SObjectUnitOfWork Class →</a>-The-fflib_SObjectUnitOfWork-Class)</p></body></html><!--EndFragment-->
</body>
</html># The Unit of Work Pattern — Comprehensive Notes

*Episode 5 of the Separation of Concerns & Apex Common Library series (Coding with the Force), combined with the companion GitHub wiki article.*

Source video: [[The Unit of Work Pattern](https://youtu.be/ugr7OCZ3ZOM)](https://youtu.be/ugr7OCZ3ZOM)
Source article: [[05) The Unit of Work Pattern — GitHub Wiki](https://github.com/Coding-With-The-Force/Salesforce-Separation-Of-Concerns-And-The-Apex-Common-Library/wiki/05)](https://github.com/Coding-With-The-Force/Salesforce-Separation-Of-Concerns-And-The-Apex-Common-Library/wiki/05)-The-Unit-of-Work-Pattern)

---

## What Is the Unit of Work Pattern (UOW)?

A **Unit of Work** "maintains a list of objects affected by a business transaction and coordinates the writing out of changes and the resolution of concurrency problems" *(Martin Fowler's definition)*.

In practical terms: the pattern's purpose is to **encapsulate all your DML operations (database transactions) into one unit**, and execute them all together, at the exact same moment — rather than scattering individual `insert`/`update`/`delete` statements throughout your codebase.

Key implications:

- The goal is to **simplify DML** and only commit changes to the database when it's truly time to commit — not sprinkled ad hoc throughout your logic.
- Given Salesforce's strict **governor limits around DML**, this pattern is important to employ in some form in any serious org.
- Because a UOW "maintains a list of objects affected by a business transaction," this pattern is most prevalent in the **service layer** (where business logic lives).
- The UOW pattern helps **prevent data inconsistencies**: it only commits work once *all* DML operations in the transaction succeed, and rolls the whole transaction back if any operation fails.

---

## Why Use the Unit of Work Pattern?

### 1. Doing DML in a Single, Coordinated Transaction
Instead of executing separate DML statements scattered across your code, you **register** the records you want to insert/update/delete as you go, and then commit them **all at once**. This:
- Minimizes the number of actual DML transactions performed (important given Salesforce's DML limits).
- Naturally encourages **bulkification** — finishing 100% of your record creation/modification *before* actually committing to the database, rather than doing multiple partial commits.

### 2. Consistency Across the Codebase
Without a UOW pattern, DML handling tends to become wildly inconsistent across a growing codebase:
- Some places wrap inserts in `try/catch` with error logging; others don't.
- Some updates use `Database.update(..., false)` (allow partial failure); others don't handle failure at all.
- Some places set **savepoints** for rollback; others don't.

As an org matures (the video cites a real example of a **12-year-old org with 8,000+ lines of code** dedicated purely to inserting records, with a different variation of transaction handling per developer), this inconsistency compounds and becomes extremely difficult to maintain — a change to error handling or transaction logic might require updating hundreds of scattered locations.

A UOW class centralizes all of this: transaction management, error handling, and rollback logic all live in **one place** that you maintain over time — potentially saving hundreds or thousands of lines of duplicated/inconsistent code.

### 3. Transactional Safety / Rollback Handling
Example scenario from the video: inserting Contacts for Cases, then updating those Cases to link them together.
- Without a UOW: if the Contact insert succeeds but the Case update fails, there's nothing in place to roll back the successful insert — leaving orphaned Contacts with no linked Case.
- With a UOW: all operations are registered together and committed as a single transaction. If any part fails, the whole set can be rolled back to the pre-transaction state using a **savepoint** (`Database.rollback(savepoint)`), preventing inconsistent/orphaned data.

### 4. DML Mocking for Unit Tests
Having a dedicated layer that handles all your DML transactions makes it possible to **mock that layer in unit tests** — creating a fake, controlled version of the DML-handling class rather than hitting real DML during a test. This is foundational for proper unit testing (versus integration testing) and is covered in much greater depth later in the wiki series (see: *Unit Tests vs. Integration Tests* and *Mocking with Apex Mocks*).

---

## Benefits Summary (Per the Wiki)

| Benefit | Description |
|---|---|
| **Massive code reduction** | Centralizes DML logic instead of duplicating it across the codebase. |
| **Consistency** | Every DML transaction is handled the same way — same error handling, same transaction management. |
| **Bulkification** | Encourages finishing all record changes before committing, minimizing DML statement counts. |
| **DML Mocking** | Enables mocking the DML layer for true unit testing. |

---

## Code Example: Without a Unit of Work

The video shows a simple class with two methods — one to insert Cases, one to update Cases — with **inconsistent handling**:

```apex
public void insertCases(List<Case> cases) {
    try {
        insert cases;
    } catch (Exception e) {
        // log error / throw exception
    }
}

public void updateCases(List<Case> cases) {
    // No try/catch at all
    // Using allOrNothing = false, accepting that some records may silently fail
    Database.update(cases, false);
}
```

**Problems illustrated:**
- Two different DML handling approaches within the *same class* (one uses `try/catch`, the other silently allows partial failure).
- No savepoint or rollback logic — if a dependent operation (e.g., inserting related Contacts) partially succeeds while a later operation fails, there is nothing to undo the partial success.
- As more classes are added over time (e.g., one that inserts Opportunities with yet another error-handling style), inconsistency compounds across the org.

---

## Code Example: With a Unit of Work (Apex Common Library)

Using the `fflib_SObjectUnitOfWork` class from the Apex Common Library:

```apex
public class TaskServiceImpl {

    public void createTasks(Set<Id> recordIds) {
        // Instantiate the Unit of Work
        fflib_ISObjectUnitOfWork uow = Application.UnitOfWork.newInstance();

        // Pass the Unit of Work down into the domain layer,
        // where the actual record changes get registered against it
        someDomainClass.createTasks(recordIds, uow);

        // Commit everything registered on the Unit of Work in one transaction
        uow.commitWork();
    }
}
```

Inside the domain class, instead of calling `insert`/`update` directly, records are **registered** onto the shared Unit of Work (e.g., `uow.registerNew(...)`, `uow.registerDirty(...)`), and the actual DML doesn't happen until `commitWork()` is called back in the service layer.

### What Happens Inside `commitWork()`
Per the video's walkthrough of the `fflib_SObjectUnitOfWork` internals:

1. A **savepoint** is set before any DML begins.
2. `doCommitWork()` is called, which iterates through the full list of registered objects and performs all the necessary inserts/updates/deletes as part of one coordinated transaction.
3. If `doCommitWork()` fails for any reason, the exception is caught and `Database.rollback(savepoint)` is called — reverting the database to its state *before* any of the transaction's DML began.

This ensures that partial failures (e.g., Contacts inserted successfully but the linked Case update fails) can't leave the org in an inconsistent state — the whole transaction rolls back together.

**Note:** the Apex Common Library's implementation isn't the only option — other Unit of Work libraries/frameworks exist for Apex. The core value is in the *pattern* itself, not being tied to one specific library.

---

## Key Takeaways

- The Unit of Work pattern **encapsulates all DML operations for a business transaction into a single, coordinated commit**.
- It significantly **reduces code volume** by centralizing DML/error handling/transaction logic instead of duplicating it everywhere.
- It **enforces consistency** — every part of your org handles inserts, updates, deletes, error handling, and rollbacks the same way.
- It naturally supports **bulkification**, keeping DML statement counts low and within governor limits.
- It's foundational for **DML mocking in unit tests** — a topic explored in depth later in the series.
- It's most relevant to your **service layer**, since that's where business transactions and their associated record changes are coordinated.

---

## What's Next
Next episode in the series: a deeper dive into the **`fflib_SObjectUnitOfWork`** class itself — its internal methods and how to actually leverage it as your Unit of Work implementation.

[[Part 6: The fflib_SObjectUnitOfWork Class →](https://github.com/Coding-With-The-Force/Salesforce-Separation-Of-Concerns-And-The-Apex-Common-Library/wiki/06)](https://github.com/Coding-With-The-Force/Salesforce-Separation-Of-Concerns-And-The-Apex-Common-Library/wiki/06)-The-fflib_SObjectUnitOfWork-Class)