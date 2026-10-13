# SQL & Relational Databases — Interview Question Bank

**Purpose:** A technically reviewed interview question bank covering SQL fundamentals, relational design, query construction, transactions, indexing, application access, production troubleshooting, data evolution, and database architecture. It is intended for engineers from junior level through senior, lead, and architect roles.

**How to use:** Difficulty markers indicate the expected depth: [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Scenario questions assess diagnosis and engineering judgment; code questions ask the candidate to reason about concrete behavior. Follow-up bullets are prompts for deeper discussion, not a checklist that every answer must exhaust. SQL behavior can vary by vendor and version; candidates should state relevant assumptions when syntax or guarantees differ.

---

## Table of Contents

1. [Prerequisites & Data Types](#1-prerequisites--data-types)
2. [Relational Fundamentals & Keys](#2-relational-fundamentals--keys)
3. [SQL Statement Categories](#3-sql-statement-categories)
4. [SELECT Fundamentals](#4-select-fundamentals)
5. [Filtering, NULL & Three-Valued Logic](#5-filtering-null--three-valued-logic)
6. [Sorting, Limiting & Pagination](#6-sorting-limiting--pagination)
7. [Aggregates & Grouping](#7-aggregates--grouping)
8. [Joins](#8-joins)
9. [Subqueries & Set Operations](#9-subqueries--set-operations)
10. [Logical Query Processing Order](#10-logical-query-processing-order)
11. [Data Modification](#11-data-modification)
12. [Schema Objects](#12-schema-objects)
13. [Common Table Expressions](#13-common-table-expressions)
14. [Window Functions](#14-window-functions)
15. [Conditional, NULL, Date, String & Type Operations](#15-conditional-null-date-string--type-operations)
16. [Relational Schema Design & Normalization](#16-relational-schema-design--normalization)
17. [Transactions & Isolation](#17-transactions--isolation)
18. [Index Fundamentals & Advanced Index Design](#18-index-fundamentals--advanced-index-design)
19. [Query Efficiency & Advanced Query Tuning](#19-query-efficiency--advanced-query-tuning)
20. [Views, Stored Procedures, Functions & Triggers](#20-views-stored-procedures-functions--triggers)
21. [Safe Application Access & Database Security](#21-safe-application-access--database-security)
22. [SQL with .NET / EF Core](#22-sql-with-net--ef-core)
23. [Execution Plans & Query Optimizer Inputs](#23-execution-plans--query-optimizer-inputs)
24. [Concurrency Control & Reliable Data Modification](#24-concurrency-control--reliable-data-modification)
25. [Advanced Query Patterns](#25-advanced-query-patterns)
26. [Partitioning & Large-Data Operations](#26-partitioning--large-data-operations)
27. [Production Troubleshooting & Workload Performance](#27-production-troubleshooting--workload-performance)
28. [Data-Model Evolution](#28-data-model-evolution)
29. [Availability, Recovery & Scaling](#29-availability-recovery--scaling)
30. [Data Consistency Across Systems](#30-data-consistency-across-systems)
31. [Multi-Tenant Data Design](#31-multi-tenant-data-design)
32. [Data Lifecycle, Ownership & Governance](#32-data-lifecycle-ownership--governance)
33. [Database Operability & Technology Choice](#33-database-operability--technology-choice)
34. [Modernization Strategy](#34-modernization-strategy)
35. [Code Reading & Debugging](#35-code-reading--debugging)
36. [Scenario-Based Interviews](#36-scenario-based-interviews)

---

## 1. Prerequisites & Data Types

### Q1.1 [J] — Relational Vocabulary
**In relational database terminology, what are a relation, tuple, attribute, cardinality, and degree?**
- Explain how the formal terms relate to the everyday concepts of table, row, and column.
- How do cardinality and degree differ?

### Q1.2 [J] — Choosing Data Types
**How would you choose appropriate data types for identifiers, counts, money, text, dates, timestamps, and Boolean-like values?**
- Discuss range, precision, storage, sorting, comparison, and portability.
- When can a database-specific type be preferable to a generic type?

### Q1.3 [M] — Decimal and Floating-Point Values
**Why are fixed-precision decimal types generally preferred to binary floating-point types for exact financial amounts?**
- What rounding and representation errors can arise with floating-point arithmetic?
- How should precision, scale, rounding rules, and currency be specified?

### Q1.4 [M] — Connection, Command, and Parameter
**What are a database connection, command, parameter, and result reader, and how do they work together in an application?**
- What resources must be disposed, and which objects can be reused safely?
- Why should values be passed as typed parameters rather than concatenated into SQL text?
- When can parameterization improve plan reuse, and why is plan reuse not guaranteed to produce the best plan for every parameter value?

### Q1.5 [M] — Asynchronous Database I/O
**In C#, what does awaiting an asynchronous database call change, and what does it not change?**
- Explain how asynchronous I/O can free a request thread while the operation is pending, without making the query itself execute faster.
- What happens if the database is slow, the connection pool is exhausted, or cancellation is requested?

### Q1.6 [S] — Connection Pool Exhaustion
**How does connection pooling work, and how would you diagnose a service that cannot obtain a database connection under load?**
- Distinguish a client-side pool limit from database session limits, network failure, and long-held connections.
- What telemetry would you collect before increasing pool size?
- Why can increasing the pool size make database saturation worse?

---

## 2. Relational Fundamentals & Keys

### Q2.1 [J] — Tables, Schemas, and Namespaces
**What are a table and a schema, and why might a database use multiple schemas?**
- Discuss organization, permissions, naming, and ownership.
- How do schemas differ from separate databases? Note that the exact model is vendor-specific.

### Q2.2 [J] — Primary and Foreign Keys
**What do primary-key and foreign-key constraints guarantee?**
- Can a primary key contain `NULL`?
- What does a foreign key prevent, and what does it not guarantee about business correctness?

### Q2.3 [M] — Candidate, Alternate, and Composite Keys
**How do candidate keys, primary keys, alternate keys, and composite keys relate to one another?**
- When should a multi-column uniqueness rule be enforced with a unique constraint?
- How would you model uniqueness when only some rows should participate, if the database supports filtered or partial unique indexes?

### Q2.4 [M] — Referential Actions
**What happens when a referenced row is deleted or its key changes, and how do foreign-key actions affect that behavior?**
- Compare `RESTRICT`/`NO ACTION`, `CASCADE`, `SET NULL`, and `SET DEFAULT` where supported.
- What operational or domain risks can cascading behavior introduce?

### Q2.5 [S] — Natural Versus Surrogate Keys
**How would you choose between a natural key and a surrogate key for a core business entity?**
- Consider stability, uniqueness, size, privacy, integration, and user-facing meaning.
- When should a natural business identifier still have a unique constraint even if a surrogate primary key is used?

### Q2.6 [S] — Nullable Relationships and Alternate Targets
**Can a foreign key reference a unique key other than the primary key, and what does a nullable foreign key mean for the relationship?**
- Explain the need for compatible column definitions and a referenced candidate key, subject to vendor rules.
- How can nullable foreign keys represent optional relationships, and how does that interact with uniqueness and referential actions?

---

## 3. SQL Statement Categories

### Q3.1 [J] — Query and Modification Statements
**What are `SELECT`, `INSERT`, `UPDATE`, and `DELETE` used for?**
- What safeguards would you use before running a broad `UPDATE` or `DELETE`?

### Q3.2 [J] — Schema and Data Operations
**What do `CREATE`, `ALTER`, `DROP`, and `TRUNCATE` do?**
- Explain the distinction between changing an object, removing an object, and removing table rows.

### Q3.3 [M] — DDL, DML, DCL, and TCL
**How are DDL, DML, DCL, and transaction-control statements commonly classified?**
- Give examples of each category.
- Are DDL statements always transactional, or do logging, rollback, and implicit-commit behavior depend on the database engine and statement?

### Q3.4 [S] — `DELETE` Versus `TRUNCATE`
**How can `DELETE` and `TRUNCATE` differ in logging, locking, identity behavior, trigger execution, foreign-key restrictions, and rollback support?**
- State the database engine and transaction context before making claims about exact behavior.
- When is `TRUNCATE` unsuitable even if removing all rows is the goal?

---

## 4. SELECT Fundamentals

### Q4.1 [J] — Projection and Aliases
**How do you select specific columns and assign column or table aliases?**
- Why is `SELECT *` usually a poor default in application queries?
- What portability or maintainability concerns arise when referring to aliases in different clauses?

### Q4.2 [M] — Expressions and Computed Columns
**How does a calculated expression in a query differ from a computed or generated column defined in the schema?**
- When is a schema-level computed column useful, and what determines whether it can be indexed or stored?

### Q4.3 [M] — `DISTINCT` and Result Grain
**What does `DISTINCT` remove, and what work may the database need to perform to remove duplicates?**
- How would you decide whether duplicates are expected or reveal a join-cardinality or data-model problem?

### Q4.4 [S] — Deterministic Results
**What makes a query result deterministic, and why do reporting and API contracts often need explicit ordering and well-defined row grain?**
- Which properties of the data and query must remain stable for the same result to be expected?
- Distinguish deterministic expressions from a deterministic row order.

---

## 5. Filtering, NULL & Three-Valued Logic

### Q5.1 [J] — Predicates and Filtering
**How do `WHERE`, comparison operators, `IN`, `BETWEEN`, and `LIKE` filter rows?**
- What should be considered when using wildcard patterns or inclusive range boundaries?

### Q5.2 [M] — Meaning of `NULL`
**How does `NULL` differ from zero, an empty string, or a known value?**
- Explain SQL's `TRUE`, `FALSE`, and `UNKNOWN` predicate outcomes.
- How do `WHERE`, `ON`, and `CHECK` constraints treat an unknown result, and are the rules identical for all three contexts?

### Q5.3 [S] — Comparing Nullable Values
**Why does `column = NULL` not test for missing values, and how should nullable values be compared?**
- Explain `IS NULL` and `IS NOT NULL`.
- Where supported, how do null-safe comparison operators such as `IS DISTINCT FROM` help?

### Q5.4 [S] — `NOT IN` and Nullable Subqueries (Scenario)
**Scenario:** A query using `NOT IN` against a subquery unexpectedly returns no rows because the subquery can produce `NULL` values.

**Question:** Diagnose the result and rewrite the query while preserving the intended anti-join semantics.
- When is `NOT EXISTS` safer, and which outer/inner correlation predicate must be included?
- What should you check if the outer key itself can be `NULL`?

### Q5.5 [M] — Aggregates and `NULL`
**How do `NULL` values affect `COUNT`, `SUM`, `AVG`, `MIN`, and `MAX`?**
- Explain the difference between `COUNT(*)` and `COUNT(column)`.
- What should an application expect when an aggregate receives no qualifying non-null values?

### Q5.6 [S] — Boolean Predicate Surprises
**How can `AND`, `OR`, and `NOT` produce surprising results when predicates evaluate to `UNKNOWN`?**
- Work through one example and explain how parentheses and explicit null handling affect correctness.

---

## 6. Sorting, Limiting & Pagination

### Q6.1 [J] — Ordering and Row Limits
**How do `ORDER BY` and row-limiting clauses work, and how does syntax differ across database engines?**
- Why should an API never rely on an implied physical row order?

### Q6.2 [M] — Deterministic Pagination
**Why should pagination order include a unique tie-breaker?**
- What production defects can occur when rows share the primary sort value?
- How would you choose the tie-breaker without changing the intended business ordering?

### Q6.3 [S] — Offset Versus Keyset Pagination
**Compare offset pagination with keyset (seek) pagination for a large, frequently changing result set.**
- Discuss work required for deep pages, index support, random page access, and cursor design.
- What consistency guarantees are still missing if rows change between page requests?

### Q6.4 [S] — Pagination Under Concurrent Inserts (Scenario)
**Scenario:** An endpoint uses `ORDER BY CreatedAt` with offset pagination. New rows arrive between requests, causing items to be repeated or skipped.

**Question:** Propose a pagination strategy and explain the guarantees it provides.
- Which columns would form a stable cursor, and how would you handle equal timestamps?
- When is keyset pagination enough, and when would a snapshot or explicit as-of boundary be required?

### Q6.5 [S] — Indexes and Ordering
**Under what conditions can an index satisfy an `ORDER BY` without an explicit sort?**
- Discuss key order, equality predicates, sort direction, collation, and any limitations caused by joins or mixed orderings.

---

## 7. Aggregates & Grouping

### Q7.1 [J] — Aggregate Functions
**What do `COUNT`, `SUM`, `AVG`, `MIN`, and `MAX` return, and how do they interact with `NULL`?**

### Q7.2 [J] — `GROUP BY` and `HAVING`
**What does `GROUP BY` do, and how does `HAVING` differ from `WHERE`?**
- Why should row-level filters usually be applied before aggregation when semantically possible?

### Q7.3 [M] — Grouping Rules and Functional Dependencies
**Can a selected column appear outside an aggregate without appearing in `GROUP BY`?**
- Explain the common SQL rule and why some engines permit limited exceptions based on functional dependencies.

### Q7.4 [S] — Aggregating at the Correct Grain (Scenario)
**Scenario:** A report joins orders to order lines and payments. The resulting total is larger than the source totals because rows multiply across relationships.

**Question:** Diagnose the grain mismatch and redesign the aggregation.
- How would you prove the row grain at each stage?
- When would pre-aggregation, `EXISTS`, or a window function help, and when would it merely mask a flawed join?

### Q7.5 [S] — Percentages and Conditional Aggregates
**How would you calculate each group's percentage of a total and conditionally aggregate multiple categories in one query?**
- Compare window aggregates with a grouped subquery.
- Compare `FILTER (WHERE ...)` with `CASE` inside an aggregate, noting dialect support.

### Q7.6 [S] — Integer Division and Numeric Precision
**Why can an average or ratio produce an unexpected result when integer operands are used?**
- How would you choose casts, precision, scale, and rounding to avoid both truncation and overflow?

---

## 8. Joins

### Q8.1 [J] — Core Join Types
**Explain `INNER JOIN`, `LEFT JOIN`, `RIGHT JOIN`, `FULL OUTER JOIN`, and `CROSS JOIN`.**
- Give a practical use case for a cross join and explain its row-count implications.

### Q8.2 [M] — Self Joins and Join Conditions
**What is a self join, and what happens when a join condition is absent or incomplete?**
- How can an accidental Cartesian product be recognized through row counts and an execution plan?

### Q8.3 [S] — Unexpected Row Multiplication (Scenario)
**Scenario:** A query returns multiple rows for a customer even though the customer table's identifier is unique.

**Question:** Trace the duplication to the relationship or join condition that multiplies rows.
- How would you establish each input's intended grain and cardinality?
- Why is adding `DISTINCT` not a reliable fix unless duplicate elimination is part of the requirement?

### Q8.4 [S] — `ON` Versus `WHERE` for Outer Joins
**How can moving a predicate between `ON` and `WHERE` change a `LEFT JOIN` result?**
- Give an example where the `WHERE` predicate rejects null-extended rows.
- When does a predicate belong in `ON`, and when should it intentionally filter the final result?

### Q8.5 [S] — Latest Child Row per Parent
**How would you return each parent with only its most recent child row?**
- Compare `ROW_NUMBER`, a lateral join/`APPLY` where supported, and a correlated subquery.
- How would you handle ties and parents with no child rows?

### Q8.6 [S] — Semi-Joins and Anti-Joins
**How do `EXISTS` and `NOT EXISTS` express semi-join and anti-join requirements?**
- When is this clearer or safer than joining and using `DISTINCT`?
- How do null semantics affect equivalent-looking alternatives?

---

## 9. Subqueries & Set Operations

### Q9.1 [J] — Subquery Types
**What is a subquery, and how do scalar, multi-row, and correlated subqueries differ?**
- What happens when a scalar subquery returns more than one row, and how does that vary by SQL dialect?

### Q9.2 [M] — `IN`, `ANY`, and `EXISTS`
**How can `IN`, `ANY`/`SOME`, and `EXISTS` express membership or existence tests?**
- What does the subquery need to return for each form?
- Why should a rewrite be justified by semantics and plan evidence rather than a blanket assumption that one form is faster?

### Q9.3 [S] — Correlated Subquery Versus Join
**When can a correlated subquery be rewritten as a join or grouped query without changing the result?**
- Consider duplicate preservation, aggregates, nulls, and whether the original asks for existence or row values.
- How would you compare the alternatives using execution plans and representative data?

### Q9.4 [J] — Set Operations
**What do `UNION`, `UNION ALL`, `INTERSECT`, and `EXCEPT` do?**
- Which operations eliminate duplicates, and what extra work can duplicate elimination require?

### Q9.5 [S] — Set Operation Compatibility
**What compatibility requirements apply to the number, order, and types of columns combined by a set operation?**
- How do implicit conversions, collation differences, duplicate semantics, and `NULL` affect the result?
- When might `UNION ALL` followed by an explicit aggregate be clearer or more efficient than `UNION`?

---

## 10. Logical Query Processing Order

### Q10.1 [M] — Logical Processing Order
**Describe the logical processing stages of a typical `SELECT` query and explain why this order matters even when the optimizer executes a different physical plan.**
- Cover `FROM`/`JOIN`, `WHERE`, grouping and aggregates, `HAVING`, `SELECT`, duplicate elimination, `ORDER BY`, and row limiting where applicable.

### Q10.2 [M] — Aliases and Clause Scope
**Why can a select-list alias not usually be referenced in `WHERE`, while it can often be used in `ORDER BY`?**
- Which dialect-specific exceptions should a candidate be aware of?

### Q10.3 [S] — Debugging a Complex Report (Scenario)
**Scenario:** A report's row count or total becomes incorrect after another join or filter is added.

**Question:** Use logical query stages to isolate the first stage where the result diverges from the intended grain.
- How would you inspect intermediate row counts, predicates, grouping, and duplicate elimination?
- How would you distinguish a semantic error from a poor physical plan?

---

## 11. Data Modification

### Q11.1 [J] — Basic Writes and Safety
**How do `INSERT`, `UPDATE`, and `DELETE` modify data, and what checks would you perform before executing a destructive statement?**
- How can you verify the target rows and affected-row count without assuming that a preflight `SELECT` alone prevents races?

### Q11.2 [M] — `DELETE` Versus `TRUNCATE`
**How do `DELETE` and `TRUNCATE` differ in behavior and operational constraints?**
- Consider triggers, foreign keys, identity/sequence behavior, logging, rollback, and vendor-specific semantics.

### Q11.3 [S] — Large Batched Delete (Scenario)
**Scenario:** A cleanup job must remove millions of expired rows, but a single large transaction causes blocking, log growth, and timeouts.

**Question:** Design a safe, restartable deletion process.
- How would you choose batch size and order rows?
- What would you monitor: log reuse, replication lag, lock waits, I/O, application latency, and rows remaining?
- How would you ensure progress and avoid skipping qualifying rows as data changes?

### Q11.4 [S] — Upserts and `MERGE`
**What is an upsert, and how can a check-then-insert implementation race under concurrency?**
- How do unique constraints and atomic database operations protect correctness?
- What are the concurrency and correctness caveats of `MERGE` in the chosen database, and what alternatives would you evaluate?

### Q11.5 [S] — Idempotent Writes and Retries
**What makes a write operation idempotent, and how would you design retries when the client cannot tell whether a prior request committed?**
- Discuss idempotency keys, unique constraints, deduplication records, and response replay.
- How would you distinguish a retryable transient failure from a validation or business-rule failure?

### Q11.6 [S] — Deterministic Top-N Update
**How would you update only the top N qualifying rows deterministically?**
- What ordering, transaction isolation, locking, and concurrent-worker concerns must be addressed?

---

## 12. Schema Objects

### Q12.1 [J] — Tables, Views, and Indexes
**How do tables, views, and indexes serve different purposes?**
- Why is a normal view usually a stored query definition rather than a separately stored result set?
- How do indexed or materialized views differ, and what maintenance constraints apply?

### Q12.2 [M] — Identity Columns and Sequences
**How do identity/auto-increment columns and sequences work, and how do they differ?**
- Why should generated identifiers generally not be assumed to be gap-free or reflect commit order?

### Q12.3 [S] — Views as Abstraction
**When would you use a view to provide abstraction, simplify access, or limit exposed columns, and when can it complicate performance or ownership?**
- How do permissions, view expansion, and query optimization affect the design?

### Q12.4 [S] — Synonyms and Indirection
**What is a synonym or comparable database-level alias, where supported, and when is indirection useful or risky?**
- How can it affect dependency discovery, deployment, and troubleshooting?

## 13. Common Table Expressions

### Q13.1 [M] — CTEs Versus Subqueries
**What is a common table expression (CTE), and when does it improve query clarity compared with a subquery or derived table?**
- Does a CTE necessarily materialize or execute only once when referenced multiple times?
- Explain why those answers depend on the database optimizer and query form.

### Q13.2 [S] — Recursive CTEs
**How does a recursive CTE traverse hierarchical data, and what are its anchor and recursive members?**
- How would you represent a path, depth, or ancestor relationship?
- What termination and maximum-recursion controls does the chosen database support?

### Q13.3 [S] — Malformed Hierarchies (Scenario)
**Scenario:** A recursive query over an organizational hierarchy runs for too long because the data contains a cycle or malformed parent relationship.

**Question:** Explain how you would detect the data defect and prevent runaway work.
- How would you detect cycles and validate parent-child integrity?
- What depth/path guard would you apply, and why is a recursion limit not a substitute for fixing invalid data?

### Q13.4 [S] — CTEs Versus Temporary Tables
**When would you choose a CTE, derived table, temporary table, or persisted staging table for a multi-step query?**
- Consider reuse, indexing, statistics, materialization, data volume, scope, and transaction behavior.
- What measurements would justify materializing an intermediate result?

---

## 14. Window Functions

### Q14.1 [M] — Window Function Fundamentals
**What is a window function, and how does it differ from aggregation with `GROUP BY`?**
- Explain `OVER`, `PARTITION BY`, and the window `ORDER BY`.

### Q14.2 [S] — Ranking Functions
**How do `ROW_NUMBER`, `RANK`, and `DENSE_RANK` differ when values tie?**
- Which function would you use for exactly one row per group, all rows tied for first, or distinct rank values?
- How would you make the selection deterministic where only one row should win?

### Q14.3 [S] — Previous/Next Row and Running Aggregates
**How would you use `LAG`, `LEAD`, and window aggregates to compare a row with its predecessor or calculate a running total?**
- Explain partitioning, ordering, null/default behavior, and frame boundaries.
- Why can relying on a default window frame produce surprising running-total results, and how would you make the intended frame explicit?

### Q14.4 [S] — Top Row per Group (Scenario)
**Scenario:** A report needs the latest order for every customer, including customers who have no orders.

**Question:** Write or describe a solution and compare a window-function approach with a lateral join/`APPLY` or correlated subquery where supported.
- How would you handle ties on the latest timestamp?
- What index and plan evidence would help decide among alternatives?

### Q14.5 [S] — Filtering and Performance
**Why can a window-function result not generally be filtered in the same query block's `WHERE` clause, and what query shapes can filter it?**
- Compare a CTE/derived table with a `QUALIFY` clause where supported.
- What sorts, memory grants, or large partitions can make window calculations expensive?

---

## 15. Conditional, NULL, Date, String & Type Operations

### Q15.1 [M] — Conditional Expressions and NULL Helpers
**How do `CASE`, `COALESCE`, and `NULLIF` work, and what are their common uses?**
- How do `ISNULL` and `IFNULL` differ from `COALESCE` in supported dialects, including return-type and evaluation nuances?
- How can conditional expressions help implement conditional aggregates or protect division from zero?

### Q15.2 [S] — Date Range Boundaries (Scenario)
**Scenario:** A report filtering a datetime column by month misses records near midnight or at the final fraction of the last day.

**Question:** Define a safe time range for the requested calendar period.
- Why is a half-open range (`>= start` and `< next_period_start`) often safer than an inclusive upper bound?
- Which time zone defines the period, and which date/time type and precision are in use?

### Q15.3 [S] — Collations and String Comparison
**How can collation affect case sensitivity, accent sensitivity, sorting, equality, and `LIKE` behavior?**
- What can happen when joined or compared strings use incompatible collations?
- When should identifiers be normalized or compared using an explicit collation?

### Q15.4 [S] — Implicit Conversion and Explicit Casting
**How can implicit type conversion change correctness or prevent efficient index access?**
- How would you identify which side of a comparison is converted in the plan?
- What are the risks of conversion failures, truncation, precision loss, and non-deterministic parsing?

### Q15.5 [S] — Time Zones and Timestamp Meaning
**How would you store and query timestamps for a system used across time zones?**
- Distinguish an instant in time from a local wall-clock time and a date-only business value.
- How do daylight-saving transitions, offsets, and database-specific timestamp types affect the design?

---

## 16. Relational Schema Design & Normalization

### Q16.1 [M] — Normalization and Anomalies
**What is normalization, and how does it reduce update, insertion, and deletion anomalies?**
- Explain the intent of first, second, and third normal forms using a small relational example.
- What functional dependencies are relevant to deciding the key and normal form?

### Q16.2 [S] — Denormalization With Evidence
**When is denormalization justified, and what consistency and operational costs does it introduce?**
- What measured workload evidence would support it over a normalized design plus suitable indexes?
- How would you make derived data correct after writes, retries, failures, and backfills?

### Q16.3 [S] — Relationship Modeling
**How would you model one-to-many and many-to-many relationships, including attributes that belong to the relationship itself?**
- When should a junction table have its own primary key, and when is a composite key appropriate?
- Which unique and foreign-key constraints enforce the intended model?

### Q16.4 [S] — Database Constraints Versus Application Validation
**Which invariants should be enforced with primary keys, unique constraints, foreign keys, or check constraints rather than only in application code?**
- Which validations cannot reasonably be expressed as a constraint?
- How do concurrent requests expose gaps in application-only checks?

### Q16.5 [S] — Flexible Attributes (Scenario)
**Scenario:** A feature requests flexible user-defined attributes, some of which are searchable, validated, and reported across large datasets.

**Question:** Compare normalized extension tables, JSON/document columns, and an entity-attribute-value model.
- Which query, validation, indexing, schema-evolution, and reporting requirements drive the choice?
- What migration or operational costs arise if the attributes later become central business fields?

### Q16.6 [L] — Modeling Trade-offs
**How would you balance normalization, query performance, maintainability, and the pace of business change in a mature data model?**
- What evidence would justify a denormalized read model or duplicate attribute?
- How would you document and validate the source of truth?

---

## 17. Transactions & Isolation

### Q17.1 [M] — Transactions and ACID
**What is a transaction, and what do atomicity, consistency, isolation, and durability mean in practice?**
- Give an example of each property and identify which guarantees depend on schema constraints, configuration, or storage durability.

### Q17.2 [S] — Transaction Boundaries
**How would you choose a transaction boundary for a business operation, and why is it usually risky to hold a database transaction open while making a remote API call or waiting for user input?**
- Discuss lock duration, connection use, rollback limits, failure ambiguity, and compensation.
- How could an outbox or workflow pattern preserve intent without a distributed transaction?

### Q17.3 [S] — Isolation Levels and Anomalies
**Compare the common isolation levels and explain dirty reads, non-repeatable reads, phantom reads, and lost updates.**
- Which anomalies are prevented by each level in the database you use?
- Avoid assuming that the same isolation-level label implements identical locking or versioning behavior in every engine.

### Q17.4 [S] — MVCC and Snapshot Isolation
**What are multiversion concurrency control (MVCC), statement-level snapshot reads, and transaction-level snapshot isolation?**
- How can row versioning reduce reader-writer blocking while increasing version-store or vacuum/cleanup work?
- Why can snapshot isolation still allow write skew or other anomalies that require stronger coordination?

### Q17.5 [S] — Long-Running Transaction (Scenario)
**Scenario:** A long-running transaction causes blocking and prevents transaction-log truncation or row-version cleanup.

**Question:** Find the session and application workflow responsible, then propose a safe corrective action.
- Which session, transaction, wait, and log/version-store diagnostics would you inspect?
- When is terminating the session appropriate, and what rollback or recovery impact must be considered?

### Q17.6 [L] — Isolation for a High-Throughput Order System
**How would you select an isolation and concurrency strategy for an order workflow that updates inventory, reserves payment state, and writes order lines?**
- Which invariants require atomic enforcement or serialization?
- How would you test contention, retries, and failure cases at realistic concurrency?

---

## 18. Index Fundamentals & Advanced Index Design

### Q18.1 [M] — Index Structures and Clustered Storage
**How does a B-tree index support equality and range searches, and how do clustered and nonclustered index concepts differ across database engines?**
- Explain why a table's physical organization and secondary indexes affect lookup cost.
- Avoid assuming every relational engine has the same clustered-index model.

### Q18.2 [M] — Composite Index Order
**How do you choose the key-column order of a composite index for a workload with filters, joins, sorting, and grouping?**
- Explain leading-column behavior and the role of equality predicates versus range predicates.
- Why is “most selective column first” not a universal index-design rule?

### Q18.3 [S] — Covering, Included, and Partial Indexes
**What is a covering index, and how do included columns and filtered/partial indexes help?**
- How do included columns differ from key columns for ordering and navigation?
- What write, storage, cache, and maintenance costs accompany wider indexes?

### Q18.4 [S] — Selectivity, Seeks, Scans, and Lookups
**How should you interpret an index seek, index/table scan, and key lookup in an execution plan?**
- Why can a scan be the optimal choice for a low-selectivity predicate or a query that returns much of a table?
- When would a covering index be worth its additional cost?

### Q18.5 [S] — Sargability and Predicate Shape
**What makes a predicate sargable, and how can applying a function or implicit conversion to an indexed column affect access?**
- Rewrite a date filter that applies `YEAR()` to the indexed date column.
- Are all function predicates non-sargable in every engine, or can expression/function-based indexes change the result?

### Q18.6 [S] — Index Maintenance and Redundancy
**How would you identify indexes that are unused, redundant, overlapping, or too expensive to maintain?**
- What are the limitations of usage statistics, especially after restart, failover, or a short observation window?
- How do statistics maintenance and index reorganization/rebuild solve different problems?
- What evidence and rollback plan would you require before dropping an index?

### Q18.7 [S] — Indexing a Multi-Tenant Access Pattern (Scenario)
**Scenario:** Most queries filter by tenant and then by status or creation time, while the table also serves global administrative queries.

**Question:** Propose an index strategy based on the actual workload.
- When should tenant ID lead the key, and when would another access path justify a separate index?
- How do tenant data skew, sorting, included columns, and write amplification affect the choice?

### Q18.8 [L] — Too Many Indexes (Scenario)
**Scenario:** A high-write table has twenty indexes and insert/update latency has increased.

**Question:** Build an evidence-based plan to reduce index overhead without degrading critical reads.
- Which workload, query-plan, write-cost, and usage measurements would you collect?
- How would you test a candidate removal and roll back safely?

---

## 19. Query Efficiency & Advanced Query Tuning

### Q19.1 [M] — Query Shape and Data Transfer
**Why should a query return only the required columns and rows?**
- Discuss network transfer, memory, sorting, index coverage, and application materialization.

### Q19.2 [S] — `EXISTS`, `IN`, Joins, and Correlated Queries
**How would you choose between an existence predicate, membership test, join, and correlated subquery for a specific requirement?**
- How do duplicate semantics and `NULL` affect correctness?
- How would you use the execution plan and representative measurements rather than assume one syntax is always faster?

### Q19.3 [S] — N+1 Queries
**What is the N+1 query problem, how does it arise in ORMs, and how would you identify and fix it?**
- Compare projection, eager loading, explicit batching, and split queries.
- What trade-offs can arise from large joins, duplicate parent data, or loading too much at once?

### Q19.4 [S] — Query Regression (Scenario)
**Scenario:** A query that was fast yesterday now performs a large scan and times out.

**Question:** Build a diagnostic sequence that separates query-shape problems, plan changes, data growth, changed statistics, parameter sensitivity, blocking, and resource saturation.
- What baseline and historical plan information would you compare first?
- How would you confirm the fix under both small and large parameter values?

### Q19.5 [S] — An Index Exists but Is Not Used (Scenario)
**Scenario:** An index exists on a filtered column, but the optimizer chooses another access path.

**Question:** Determine whether this is expected or caused by a query or schema issue.
- Inspect predicate shape, data types, selectivity, statistics, collation, parameter values, and estimated versus actual rows.
- What rewrite or index adjustment would you test, and how would you measure total workload impact?

### Q19.6 [S] — Parameter-Sensitive Plans
**How can a cached plan that performs well for one parameter value perform badly for another?**
- Explain parameter sniffing/parameter sensitivity in SQL Server and analogous plan-reuse behavior in other engines.
- Compare targeted recompilation, query-shape changes, selective hints, and engine features that support multiple plan variants.
- Why should hints and forced plans be monitored and periodically reevaluated?

### Q19.7 [S] — Optional Filters and `OR` Predicates
**How would you design a query with several optional filters without producing unstable or inefficient plans?**
- Compare a single optional-filter statement, separate query shapes, and parameterized dynamic SQL.
- How do combinations of `OR`, skewed data, and parameterization affect estimation and index use?

### Q19.8 [S] — CPU, I/O, and Spills
**How would you distinguish a CPU-bound query, an I/O-bound query, and a query suffering from memory-grant spills?**
- Which runtime metrics and plan operators would you inspect?
- Why should tuning focus on measured dominant cost rather than a single operator's visual cost percentage?

### Q19.9 [L] — Workload-Level Tuning
**How would you prioritize query tuning across a production workload rather than optimize one query in isolation?**
- How would you build a baseline using frequency, resource use, latency percentiles, errors, and business criticality?
- What review standards or automated checks would prevent regressions without banning legitimate query patterns?

---

## 20. Views, Stored Procedures, Functions & Triggers

### Q20.1 [M] — Stored Procedures and Functions
**How do stored procedures, scalar functions, table-valued functions, and views differ in purpose and invocation?**
- Compare encapsulation, permissions, composition, result shape, and the ability to participate in query optimization.
- What version- or engine-specific behavior can affect scalar-function performance?

### Q20.2 [S] — Triggers and Hidden Side Effects
**What are database triggers, and what risks arise when business logic is hidden in triggers?**
- Consider multi-row statements, recursive/cascading effects, deployment order, observability, and bulk operations.
- When can a trigger still be an appropriate enforcement or audit mechanism?

### Q20.3 [S] — Diagnosing Trigger Behavior (Scenario)
**Scenario:** A write has unexpected side effects, and a trigger is suspected.

**Question:** Confirm the cause and determine whether the behavior is correct, defective, or duplicated elsewhere.
- How would you inspect trigger definitions, dependencies, execution context, affected rows, and transaction behavior?
- How would you test fixes for single-row and multi-row statements?

### Q20.4 [L] — Database Logic Governance
**A team proposes moving business logic from application services into stored procedures. How would you decide which logic belongs in the database?**
- Compare data-local invariants and set-based operations with domain orchestration, external calls, and application-level workflows.
- What standards would you set for testing, version control, deployment, permissions, observability, and ownership?

---

## 21. Safe Application Access & Database Security

### Q21.1 [M] — SQL Injection and Dynamic SQL
**What is SQL injection, how does parameterization prevent injection through values, and where can dynamic SQL remain unsafe?**
- Why can a parameter not ordinarily stand in for an identifier or sort direction?
- How would you safely construct dynamic identifiers using allowlists and correct identifier quoting?

### Q21.2 [S] — Least Privilege and Tenant Boundaries
**How would you apply least privilege to an application identity, reporting identity, migration identity, and human operator?**
- How do row-level security and tenant-scoped predicates complement one another, and what trust boundary must be protected?
- What threats remain if the application can freely set its own tenant context?

### Q21.3 [S] — Timeouts, Cancellation, and Pooling
**How should an application handle command timeout, cancellation, and connection-pool pressure?**
- What should be logged, and what should not be retried blindly?
- How can a cancelled client request leave server-side work or transaction cleanup to consider?

### Q21.4 [S] — Transaction Ownership
**How should transaction ownership be divided among the application, ORM, and stored procedure?**
- How do nested calls, implicit transactions, ambient transactions, and connection scope complicate ownership?
- What contract should a reusable data-access method provide about commit, rollback, and errors?

### Q21.5 [S] — Encryption, Masking, and Audit
**How do encryption in transit, encryption at rest, data masking, and auditing address different risks?**
- What does each control not protect against?
- How would you design a tamper-resistant audit trail for changes to financial or regulated data, including actor identity, time, old/new values, access controls, and retention?

### Q21.6 [S] — Restricted Contractor Access (Scenario)
**Scenario:** A contractor requires read access to one tenant's data and must not be able to inspect other tenants' records.

**Question:** Design the access path and controls from identity authentication through database authorization.
- How would you prevent bypass through ad hoc queries, background jobs, connection reuse, or a missing tenant predicate?
- How would you test and audit the boundary?

### Q21.7 [L] — Database Security Standard
**How would you define platform-wide database access standards for secrets, identity, network exposure, privileges, encryption, auditing, patching, and incident response?**
- Which controls should be centrally enforced, and which need workload-specific exceptions?

---

## 22. SQL with .NET / EF Core

### Q22.1 [M] — ADO.NET Resource Lifetimes
**How do `DbConnection`, `DbCommand`, `DbParameter`, and `DbDataReader` work together in ADO.NET?**
- Why should connections, commands, and readers be disposed, and what can go wrong when a reader remains open?
- How does connection pooling affect the cost of opening and closing logical connections?

### Q22.2 [M] — Parameter Metadata
**How can parameter type, size, precision, scale, and Unicode choice affect correctness and query plans?**
- Why can a mismatched parameter type cause an implicit conversion on the column side?
- When can unnecessarily broad types such as `NVARCHAR(MAX)` affect estimation, memory, or plan quality?

### Q22.3 [S] — Async, Cancellation, and Retries
**How do asynchronous database calls and cancellation behave in .NET, and what changes when a provider or operation cannot cancel immediately?**
- How should a request cancellation token flow through query execution without being treated as a transient database failure?
- How do retry policies interact with idempotency and unknown commit outcomes?

### Q22.4 [S] — Inspecting EF Core SQL
**How would you inspect SQL generated by EF Core and connect that SQL to actual database behavior?**
- Discuss logging, command tags, query plans, parameter values with sensitive-data precautions, and query-count measurements.

### Q22.5 [S] — Tracking, Projection, and Loading
**How do tracking and no-tracking queries differ, and when are projection and `AsNoTracking` useful?**
- Compare eager, explicit, and lazy loading, including the N+1 risk.
- When can eager loading produce a large join or cartesian explosion, and when might split queries help?

### Q22.6 [S] — N+1 in EF Core (Scenario)
**Scenario:** A read endpoint loads orders and then issues a separate customer query for each order.

**Question:** Diagnose the query pattern and redesign the data access.
- Would you use a projection, join, eager loading, or batching, and why?
- How would you prevent the regression with tests, logging, or query-count budgets?

### Q22.7 [S] — Choosing EF Core, Dapper, or ADO.NET
**When would you choose EF Core, Dapper, or raw ADO.NET for a workload, and what trade-offs matter beyond raw execution speed?**
- Consider maintainability, change tracking, mapping, batching, complex SQL, observability, and team skill.

### Q22.8 [S] — EF Core Execution Strategies and Transactions
**How do EF Core retrying execution strategies interact with explicit transactions, and how should an application handle an unknown transaction-commit outcome?**
- Why must a retry strategy treat a multi-command transaction as one replayable unit?
- How can idempotency or verification of persisted state prevent duplicate effects after a lost connection?

### Q22.9 [S] — Repository Boundaries
**How would you design repository abstractions without creating a generic CRUD wrapper that hides query shape and database capabilities?**
- Which abstractions belong around aggregate persistence, and which read paths may benefit from purpose-built queries?

### Q22.10 [L] — ORM Governance
**How would you keep ORM usage from hiding poor database behavior across a large engineering organization?**
- What standards would you set for query budgets, migrations, parameter types, retries, transaction boundaries, and performance review?

### Q22.11 [A] — Platform Data-Access Strategy
**How would you define a platform-level strategy for EF Core, Dapper, ADO.NET, and stored procedures across services?**
- Which workload characteristics justify exceptions, and how would you govern and measure them?

---

## 23. Execution Plans & Query Optimizer Inputs

### Q23.1 [S] — Estimated and Actual Plans
**What is an execution plan, and what additional evidence can an actual runtime plan provide over an estimated plan?**
- How can capturing actual plans affect overhead or expose sensitive information?

### Q23.2 [S] — Join and Aggregate Operators
**How do nested-loop, hash, and merge joins differ, and what input characteristics make each attractive?**
- How do sort, stream aggregate, and hash aggregate operators affect memory and ordering requirements?

### Q23.3 [S] — Row Estimates and Statistics
**How do statistics, histograms, cardinality estimation, and predicate selectivity influence join order, access path, and memory grant decisions?**
- What does a large estimated-versus-actual row-count difference suggest, and what other causes should be ruled out?

### Q23.4 [S] — Memory Grants and Spills
**What is a memory grant, and what happens when a sort or hash operation spills to temporary storage?**
- How would you distinguish an under-grant from a query shape that inherently needs substantial memory?
- What changes would you test before simply increasing server memory?

### Q23.5 [S] — Reading Plans Systematically
**How would you inspect an execution plan to find the likely source of excessive work?**
- Discuss row estimates, actual rows, repeated executions, lookups, residual predicates, spills, parallelism, and warnings.
- Why can reading a plan strictly right-to-left or focusing only on the largest displayed cost be misleading?

### Q23.6 [S] — Parameter Sensitivity and Plan Cache
**How do parameter sensitivity, plan caching, and recompilation interact in the database engine you use?**
- When might a recompile, query rewrite, plan-management feature, or multiple-plan feature help?
- What are the compilation-cost and operational risks of each mitigation?

### Q23.7 [L] — Plan Regression After Upgrade (Scenario)
**Scenario:** After a database upgrade or compatibility-level change, a critical query adopts a plan that performs much worse.

**Question:** Compare old and new behavior and propose a reversible mitigation.
- Which query text, parameter distribution, statistics, engine settings, and plan properties would you capture?
- How would you choose among statistics maintenance, query rewrite, a temporary plan intervention, or reverting a compatibility change?
- How would you monitor for recurrence and remove temporary mitigations safely?

### Q23.8 [L] — Vendor-Neutral Plan Review
**How would you teach a team to reason about query plans across different relational database engines without assuming identical operator names or optimizer behavior?**
- Which underlying concepts are portable, and which require engine-specific expertise?

---

## 24. Concurrency Control & Reliable Data Modification

### Q24.1 [S] — Locks, Blocking, and Deadlocks
**What are locks and lock compatibility, and how do blocking and deadlocks differ?**
- What conditions create a deadlock cycle, and how does the database choose a victim?
- How would you use a deadlock graph or equivalent diagnostic to identify the resources and statements involved?

### Q24.2 [S] — Lock Escalation and MVCC
**How can lock escalation affect concurrency, and how do row-versioning approaches change reader-writer interactions?**
- What do MVCC and snapshot isolation not eliminate, such as write conflicts, lock contention on writes, or version cleanup pressure?

### Q24.3 [S] — Optimistic and Pessimistic Concurrency
**Compare optimistic and pessimistic concurrency control, and explain when each is appropriate.**
- How can a version column, row-version token, or conditional update detect that a row changed since it was read?
- How would an EF Core application handle a concurrency conflict without silently overwriting another user's update?

### Q24.4 [S] — Lost Update (Scenario)
**Scenario:** Two users read the same inventory quantity, apply separate changes, and the later write silently overwrites the earlier one.

**Question:** Explain the lost-update mechanism and propose a database-enforced solution.
- Compare a concurrency token with an atomic conditional update.
- What result should the application return when the update affects zero rows?

### Q24.5 [S] — Safe Deadlock Retry
**Two transactions deadlock intermittently. How would you reduce the deadlock risk and implement a safe retry policy?**
- Consider consistent access order, transaction scope, indexes, isolation, and work performed between statements.
- Why should retries be bounded, delayed with jitter where appropriate, and limited to known retryable failures?
- What does the application need to know before replaying a transaction?

### Q24.6 [S] — Atomic Conditional Update
**How would you enforce an invariant such as “decrement stock only if sufficient stock remains” in one database operation?**
- Explain why a read-then-write check performed only in application code is vulnerable to races.
- How would you distinguish “not found” from “insufficient inventory” or a concurrency conflict?

### Q24.7 [S] — Unique Constraints and Upsert Races
**How do unique constraints protect correctness under concurrent inserts, and how should an application handle a unique-key conflict during an upsert?**
- Why is a pre-insert existence check insufficient by itself?
- Which atomic upsert or retry pattern is supported by the target engine, and what isolation/locking caveats apply?

### Q24.8 [S] — Reliable Multi-Step Writes
**How would you make a multi-step database write reliable when the process can fail between steps?**
- What belongs in one local transaction, and what requires idempotency, compensation, or a durable workflow?

### Q24.9 [S] — Transactional Outbox
**What is the transactional outbox pattern, and how does it avoid the failure where database state commits but message publication does not?**
- How do dispatch retries, duplicate delivery, ordering, retention, and cleanup work?
- Why does the outbox provide reliable publication intent rather than automatic exactly-once end-to-end processing?

### Q24.10 [S] — Unknown Commit Outcome (Scenario)
**Scenario:** An application times out or loses its connection while committing an order and cannot tell whether the database committed it.

**Question:** Design the request and persistence model so a retry cannot create a duplicate order or payment intent.
- What stable idempotency key and uniqueness rule would you use?
- How would you verify the prior outcome and return a consistent response?

### Q24.11 [L] — High-Contention Inventory
**How would you design a concurrency strategy for a high-contention inventory system?**
- Compare atomic conditional updates, row locking, optimistic retries, reservation records, and queue-based serialization.
- What throughput, fairness, latency, and correctness measures would determine the design?

### Q24.12 [L] — Critical Write-Path Review
**How would you review a critical write path for correctness under concurrent requests, retries, timeouts, and partial failures?**
- How would you test interleavings and ambiguous outcomes rather than only the happy path?
- Which database constraints and operational signals provide defense in depth?

## 25. Advanced Query Patterns

### Q25.1 [S] — Gaps and Islands
**What are gaps-and-islands problems, and how can window functions or grouping keys identify consecutive ranges?**
- Explain how the definition of “consecutive” depends on the business domain, such as dates, numeric sequences, or event timestamps.
- What duplicate, missing, or out-of-order values must be handled?

### Q25.2 [S] — Hierarchical Queries
**How would you query descendants, ancestors, and paths in a hierarchy stored as an adjacency list?**
- When is a recursive CTE appropriate, and when might a closure table or materialized path be preferable?
- How would you detect cycles and support hierarchy changes efficiently?

### Q25.3 [S] — Safe De-duplication
**How would you remove duplicate records while preserving the correct row?**
- How would you define a duplicate, choose the survivor deterministically, and protect legitimate rows?
- How would you preview affected rows, batch the delete, and make the operation recoverable?

### Q25.4 [S] — Relational Division
**How would you find customers who purchased every product in a specified category?**
- Compare a double `NOT EXISTS` pattern with grouped counting.
- How should empty categories, duplicate purchase lines, and cancelled purchases affect the result?

### Q25.5 [S] — Missing Relationships
**How would you identify records in one relation that have no corresponding record in another?**
- Compare `NOT EXISTS` with a `LEFT JOIN ... IS NULL` anti-join.
- Which join columns and nullable conditions can change the result?

### Q25.6 [S] — Slowly Changing Dimensions
**What are Type 1 and Type 2 slowly changing dimensions, and how would you implement each?**
- How do effective dates, current-row flags, late-arriving changes, and concurrent updates affect correctness?

### Q25.7 [L] — Reusable Query Patterns
**How would you build a team library of reusable SQL patterns without turning it into a collection of untested snippets?**
- Which patterns need vendor-specific variants, correctness tests, performance baselines, or explicit assumptions?

---

## 26. Partitioning & Large-Data Operations

### Q26.1 [S] — Partitioning and Elimination
**What is horizontal table partitioning, what is a partition key, and when can partition elimination reduce work?**
- How must a predicate align with the partitioning scheme for elimination to occur?
- Why does partitioning not automatically make an inefficient query faster?

### Q26.2 [S] — Partitioned Indexes and Operations
**How do indexes interact with partitioning, including aligned and non-aligned indexes where those concepts apply?**
- What maintenance, uniqueness, query planning, and partition-switching limitations should be considered for the target engine?

### Q26.3 [S] — Bulk Load and Transaction Log
**How does bulk loading differ from row-by-row insertion, and what affects transaction-log growth during large operations?**
- Explain why batching alone does not guarantee minimal logging; consider database engine, recovery/logging mode, table/index state, and operation type.
- How would you balance batch size, throughput, lock duration, restartability, and validation?

### Q26.4 [S] — Safe Archival
**How would you archive or purge old data while preserving referential integrity, retention policy, and reporting needs?**
- How would you verify row counts, checksums or business-level totals, and downstream dependencies before deleting source data?
- How do archival and backup differ in restore purpose and lifecycle?

### Q26.5 [S] — Online Schema and Index Operations
**What do online or low-downtime schema/index operations provide, and what limitations remain?**
- How can locks, resource consumption, long-running transactions, and edition/version support affect the rollout?

### Q26.6 [S] — Bulk Import Failure (Scenario)
**Scenario:** A nightly import grows the transaction log and times out halfway through a large load.

**Question:** Design a restartable import and validation process.
- How would you stage data, validate it, detect duplicates, and move it into target tables?
- What recovery-model, log-backup, replication, and retry considerations apply in the chosen engine?

### Q26.7 [L] — Partitioning Decision
**Scenario:** A table contains billions of rows and the team proposes partitioning to solve performance problems.

**Question:** Determine whether partitioning addresses the actual bottleneck and define an evidence-based design.
- Which access patterns, retention operations, maintenance windows, data distribution, and query plans would you review?
- Which alternatives—indexing, archival, query redesign, workload isolation, or sharding—should be evaluated first?

### Q26.8 [L] — Multi-Terabyte Migration
**How would you plan a multi-terabyte migration with minimal downtime and a credible rollback path?**
- Discuss bulk copy, change capture, validation, dual-run or cutover strategy, capacity, throttling, reconciliation, and rollback limits.
- Which measurable criteria must be met before switching writes to the new system?

---

## 27. Production Troubleshooting & Workload Performance

### Q27.1 [S] — Finding the Slow Work
**How would you identify the queries consuming the most production resources and distinguish frequent small costs from rare, severe latency?**
- Which query-history tools, engine logs, DMVs or equivalent catalog views, tracing, and application telemetry are available in the target platform?
- How would you capture a useful baseline without excessive diagnostic overhead?

### Q27.2 [S] — Blocking and Deadlocks
**How would you diagnose a blocking chain and distinguish the head blocker from sessions waiting behind it?**
- What transaction, statement, wait, lock, and application-request details would you collect?
- How would you distinguish blocking from a deadlock and avoid killing a session before understanding its rollback impact?

### Q27.3 [S] — CPU, I/O, Memory, and Temporary Storage
**How would you identify whether performance degradation is driven by CPU, storage latency, memory pressure, temporary-space spills, log throughput, or contention?**
- Which query-level and system-level metrics must be correlated?
- How would you avoid treating correlation as proof of root cause?

### Q27.4 [S] — Intermittent Connection Failure (Scenario)
**Scenario:** An application intermittently fails to obtain a database connection under load.

**Question:** Distinguish connection-pool exhaustion, leaked or long-held connections, database session limits, network/TLS problems, and database saturation.
- Which application and server-side counters, traces, and timeout messages would you inspect?
- How would you fix the root cause and verify that the fix survives peak traffic?

### Q27.5 [S] — Fast Query, Slow Request (Scenario)
**Scenario:** API requests time out even though the database's recorded execution time for the main query looks short.

**Question:** Trace end-to-end request time and identify where the latency occurs.
- How would you investigate pool waits, connection acquisition, client-side materialization, serialization, network time, retries, and lock waits before or after the measured query?
- Which tracing spans and metrics would provide decisive evidence?

### Q27.6 [S] — Capacity and Storage Pressure
**How would you respond when database files, transaction logs, temporary storage, or backup storage approach capacity?**
- What is the safe emergency action for each resource, and which actions could worsen the incident?
- How do retention settings, long transactions, replication, version cleanup, and growth configuration affect the response?

### Q27.7 [S] — An Index Improves Reads but Hurts Writes (Scenario)
**Scenario:** A new index materially improves one report but increases write latency and storage cost.

**Question:** Decide whether to retain, redesign, or remove the index using workload-level evidence.
- Which read benefit, write amplification, index size, cache impact, and business priority would you quantify?
- How would you run a safe experiment and monitor for regressions?

### Q27.8 [S] — Working Set No Longer Fits in Memory (Scenario)
**Scenario:** A table and its indexes have grown beyond available memory, and latency has gradually increased.

**Question:** Determine whether the cause is working-set growth, access-pattern change, poor indexing, inefficient queries, or inadequate capacity.
- What would you measure before scaling hardware?
- Which old data could be archived or partitioned without breaking required query semantics?

### Q27.9 [L] — Incident Review and Performance Governance
**How would you run a production database incident review and establish a recurring performance-review process?**
- How would you document impact, timeline, contributing factors, detection gaps, and verified corrective actions without assigning blame?
- How would you prioritize fixes across service SLOs, customer impact, risk, and engineering effort?

### Q27.10 [A] — Database Performance and SLOs
**How would you align database monitoring and performance engineering with service-level objectives and error budgets?**
- Which latency percentiles, availability, saturation, freshness, and failure measures belong at the database and service levels?
- How should SLO breaches influence capacity work, releases, and architectural change?

---

## 28. Data-Model Evolution

### Q28.1 [S] — Backward-Compatible Schema Changes
**How would you make a schema change compatible with currently deployed application versions?**
- Explain expand-and-contract and why a migration may need multiple releases.
- Which changes are additive in syntax but still potentially incompatible for applications, data, locks, or query plans?

### Q28.2 [S] — Large Backfill
**How would you backfill a new column or transformed value in a large table while production writes continue?**
- How would you batch by a stable key, make the job restartable, limit load, and handle rows updated during the backfill?
- What reconciliation and validation prove that the new representation is complete?

### Q28.3 [S] — Dual Read and Dual Write
**What risks arise when an application temporarily reads from or writes to both an old and a new representation?**
- How can write ordering, partial failure, retries, and source-of-truth ambiguity create divergence?
- When is change-data capture or a one-way migration safer than application-level dual writes?

### Q28.4 [S] — Destructive Changes and Rollback
**How would you assess a destructive schema change, and what makes some database changes difficult to roll back?**
- Distinguish code rollback from data rollback after irreversible transformations or writes.
- Which backups, compatibility checks, feature flags, reconciliation steps, or forward-fix plans are needed?

### Q28.5 [L] — Add a Non-Null Column with Minimal Downtime (Scenario)
**Scenario:** A large, heavily used table needs a new non-null column while old and new application versions must coexist.

**Question:** Design the phased schema and application rollout.
- How would you add a compatible column/default, deploy writers, backfill in batches, validate, enforce non-nullability, and later remove compatibility code?
- Which lock duration, default-expression, online-operation, and rollback details depend on the database engine and version?

### Q28.6 [L] — Migration Governance
**How would you govern schema migrations across many teams or services?**
- What standards should cover versioning, review, ownership, deployment order, backward compatibility, data migrations, and production verification?
- Which risky operations require manual approval or a rehearsed recovery plan?

### Q28.7 [A] — Incremental Legacy Schema Migration
**How would you evolve a legacy schema incrementally without a big-bang rewrite?**
- How would you discover implicit contracts, select seams, control coexistence, and prove data equivalence?
- What evidence would tell you to stop, change direction, or retire the old schema?

---

## 29. Availability, Recovery & Scaling

### Q29.1 [S] — Backup and Point-in-Time Recovery
**How do backups and point-in-time recovery work in the chosen database platform, and how would you prove that a backup is recoverable?**
- Why is a successful backup job not sufficient evidence of recoverability?
- How do full, incremental/differential, and log backups or their platform-specific equivalents fit together?

### Q29.2 [S] — RPO, RTO, and Disaster Recovery
**What are recovery point objective (RPO) and recovery time objective (RTO), and how do they drive backup, replication, and failover design?**
- What must a realistic recovery exercise measure beyond database startup?
- How would you verify application dependencies, data integrity, access, and business workflows after recovery?

### Q29.3 [S] — Replication, Failover, and Read Replicas
**How do replication and failover differ, and what availability and consistency properties do read replicas provide?**
- How can asynchronous replication cause stale reads or data loss on failover?
- How would you provide read-after-write behavior for a specific user or operation?

### Q29.4 [S] — Scaling Relational Workloads
**Compare scale-up, read replicas, caching, partitioning, and sharding for a growing relational workload.**
- Which bottlenecks does each approach address, and which does it not address?
- Why can caching and read replicas complicate freshness, invalidation, and write scaling?

### Q29.5 [S] — Hot Partitions and Rebalancing
**How can partition or shard key choice create hot spots, and how would you detect and reduce them?**
- What do skew, key cardinality, locality, rebalancing cost, and cross-partition queries contribute to the design?

### Q29.6 [S] — Multi-Zone and Multi-Region Design
**What availability, latency, cost, and consistency trade-offs arise between multi-zone and multi-region relational deployments?**
- Which components can fail over automatically, and which require coordinated application, routing, credential, and dependency changes?

### Q29.7 [S] — Split-Brain and Failover Safety
**What is split-brain, how can replication topology influence it, and what prevents two nodes from accepting incompatible authoritative writes?**
- Explain the importance of quorum/consensus or provider-specific fencing and failover guarantees.
- How would you test failover under network partition, not only clean node failure?

### Q29.8 [L] — Sharding Decision
**What evidence would justify sharding, and which simpler approaches should be tried first?**
- Consider CPU, I/O, storage, connection limits, query efficiency, partitioning, tenant isolation, and operational limits.
- What prototype would test shard routing, cross-shard operations, migration, backup, and rebalancing risks?

### Q29.9 [L] — Backup Independence
**How would you design backup protection that remains useful if replication copies corrupted or maliciously changed data?**
- Discuss retention, immutability, separate credentials/accounts, point-in-time recovery, restore testing, and recovery access.

### Q29.10 [L] — Multi-Region Relational Architecture
**How would you design a multi-region relational architecture for a global application with explicit availability and consistency requirements?**
- Which region owns writes, how is failover controlled, and how are replication lag and regional data residency addressed?

### Q29.11 [A] — Five-Minute RPO and One-Hour RTO
**A business requires a five-minute RPO and one-hour RTO. How would you translate these targets into architecture, operations, and tests?**
- Define failure scenarios, recovery steps, dependencies, staffing, and measurable acceptance criteria.
- What would you do if a recovery exercise misses either target?

### Q29.12 [A] — Active-Active Relational Writes
**How would you assess a request for active-active relational writes across regions?**
- Which conflict, uniqueness, latency, consistency, global transaction, and failover semantics must be resolved?
- Under what requirements would you recommend single-writer regions, partitioned write ownership, or a different data model instead?

---

## 30. Data Consistency Across Systems

### Q30.1 [S] — Local Transactions and Distributed Workflows
**What guarantees does a local database transaction provide, and why does it not atomically cover an independent message broker or remote service by default?**
- Which failure windows arise when the database write and message publication are performed separately?

### Q30.2 [S] — Outbox Versus Change Data Capture
**How do the transactional outbox pattern and change data capture (CDC) differ, and when would you choose each?**
- Compare application intent, database change capture, ordering, operational coupling, replay, and consumer requirements.
- How would you deduplicate events and make consumers idempotent?

### Q30.3 [S] — Eventual Consistency and Reconciliation
**What is eventual consistency, and how would you explain its user-visible implications to a product owner?**
- How would you detect, reconcile, and repair inconsistent derived state?
- What freshness objective and alert threshold would you define?

### Q30.4 [S] — Database Commit but Message Not Published (Scenario)
**Scenario:** An order transaction commits, but the process fails before publishing the order-created message.

**Question:** Design the persistence and dispatch mechanism so publication intent survives process failure.
- How would dispatch retries, ordering, duplicate delivery, and outbox cleanup work?
- What alerts would reveal a growing backlog or stalled dispatcher?

### Q30.5 [L] — Cross-Service Reporting
**Scenario:** A report requires data from five services, each owning a separate database.

**Question:** Design a reporting solution without direct access to every service's operational tables.
- Compare CDC, domain events, a warehouse/lakehouse, and purpose-built read models.
- How would you represent freshness, schema evolution, deleted data, reconciliation, and eventual consistency?

### Q30.6 [L] — OLTP Database and Search Index
**How would you maintain consistency between an operational relational database and a search index?**
- Which event/outbox/CDC approach would you use, and how would you process retries, ordering, deletes, reindexing, and replay?
- How would you handle temporary index staleness in the product experience?

### Q30.7 [A] — Data Architecture Without Shared Tables
**How would you design enterprise-wide reporting when services cannot share operational-table access?**
- Define ownership, data contracts, lineage, quality checks, access governance, freshness objectives, and operational responsibility.

---

## 31. Multi-Tenant Data Design

### Q31.1 [S] — Tenancy Models
**Compare shared tables with tenant keys, separate schemas, and separate databases for a SaaS platform.**
- Discuss isolation, cost, scale, customization, backup/restore, migration, and per-tenant operations.
- Which compliance, contractual, or noisy-neighbor requirements could rule out an otherwise economical model?

### Q31.2 [S] — Tenant-Aware Indexing and Isolation
**How do tenant keys affect indexing, query plans, constraints, and authorization?**
- When should the tenant key lead a composite index, and when might global access patterns need a different index?
- How can composite keys or unique constraints prevent cross-tenant collisions?

### Q31.3 [S] — Noisy Neighbors and Large Tenants
**How would you isolate noisy tenants and accommodate a few very large tenants alongside many small ones?**
- What limits would you apply to connections, storage, query cost, and background jobs?
- When is tenant placement or moving a tenant to a dedicated database justified?

### Q31.4 [S] — Tenant Data Leak (Scenario)
**Scenario:** A production query returns records belonging to another tenant.

**Question:** Contain the incident, find the root cause, and design defense in depth against recurrence.
- What would you examine across request context, query predicates, pooled connection/session state, background jobs, and database security?
- How would you prove isolation with automated tests, audit evidence, and production-safe checks?

### Q31.5 [S] — Moving a Tenant
**How would you move one tenant from a shared database to another database with minimal downtime?**
- How would you capture concurrent changes, validate completeness, switch routing, support rollback, and preserve tenant-specific keys and secrets?

### Q31.6 [L] — Select a Tenancy Model
**How would you select a tenancy model for a new SaaS product using evidence rather than defaulting to one shared database or one database per tenant?**
- Which expected scale, isolation, compliance, restore, cost, and operational requirements drive the decision?

### Q31.7 [A] — Isolation, Operations, and Billing
**How would you design tenant isolation, capacity controls, operational support, data lifecycle, and billing as one coherent platform model?**
- Which guarantees should be shared infrastructure capabilities, and which need tenant-specific controls?

---

## 32. Data Lifecycle, Ownership & Governance

### Q32.1 [S] — Retention, Archival, and Audit Data
**How do retention, archival, backup, and audit retention serve different purposes?**
- How would you define retention rules, legal holds, access controls, and auditable deletion?
- Why should audit retention not be chosen by an arbitrary universal duration?

### Q32.2 [S] — Privacy Deletion Across Systems
**Scenario:** A valid privacy request requires removing or anonymizing one customer's data across operational databases, replicas, analytics, caches, search indexes, and backups.

**Question:** Design a controlled deletion lifecycle and explain how you would prove completion.
- How would you discover data lineage and downstream copies?
- What may need deletion, anonymization, tombstoning, or retention under a documented legal exception?
- How should backup expiry and restore procedures prevent deleted data from silently reappearing?

### Q32.3 [S] — Data Classification and Storage Cost
**How should data classification affect encryption, access, logging, retention, and analytics use?**
- How would you reduce storage and backup costs without violating recovery, audit, or retention needs?

### Q32.4 [S] — Bounded-Context Data Ownership
**What does data ownership mean when each service or bounded context owns its persistence model?**
- Why does direct cross-service table access undermine independent deployment and evolution?
- What alternatives support cross-domain reporting and queries?

### Q32.5 [S] — Migration Ownership and Compatibility
**Who should own schema migration, and what compatibility policy is needed when several applications depend on the same database?**
- How would you detect consumers and coordinate a safe deprecation window?

### Q32.6 [L] — Shared Database Blocks Independent Deployment (Scenario)
**Scenario:** Multiple teams deploy through a shared database, and one team's schema change repeatedly breaks another team's release.

**Question:** Define an incremental path toward clear data ownership without a big-bang migration.
- How would you introduce contracts, ownership boundaries, compatibility tests, migration pipelines, and reporting alternatives?
- Which interim shared-database controls would reduce risk while ownership changes?

### Q32.7 [L] — Automated Retention and Schema Governance
**How would you automate retention, deletion, migration review, and schema-contract governance across services?**
- Which changes should be blocked by automated policy, and which require manual approval because of data-loss or downtime risk?

---

## 33. Database Operability & Technology Choice

### Q33.1 [S] — Database Observability
**Which database and application metrics would you monitor, and how would you define actionable alert thresholds?**
- Cover latency, throughput, errors, saturation, connections, locks, log/temporary storage, replication lag, backup health, and capacity.
- How would you establish thresholds from workload baselines and SLOs rather than static guesses?

### Q33.2 [S] — Safe Production Diagnostics
**How would you investigate a production database safely during peak load?**
- Which diagnostics may add overhead or acquire locks, and how would you limit their scope?
- What belongs in an incident runbook, and what requires database-owner approval?

### Q33.3 [S] — Upgrades and Compatibility
**How would you plan a database engine upgrade and detect query or behavior regressions after rollout?**
- How would you test schema compatibility, driver/provider changes, query plans, extensions, maintenance jobs, and failover?
- What canary, rollback, and post-deployment monitoring would you require?

### Q33.4 [S] — Choosing a Data Store
**How would you choose between relational, document, key-value, search, and analytical stores for a workload?**
- Start from access patterns, invariants, consistency, query shape, scale, and operational capability rather than fashion.
- What costs arise from polyglot persistence, and how would you justify another datastore?

### Q33.5 [S] — OLTP, OLAP, ETL, and ELT
**How do OLTP and OLAP workloads differ, and how do a warehouse, lakehouse, ETL/ELT pipeline, read model, and materialized view fit different needs?**
- What isolation, freshness, transformation, governance, and cost trade-offs determine the architecture?

### Q33.6 [S] — Managed Versus Self-Hosted
**How would you compare a managed database service with a self-hosted deployment?**
- Consider operational burden, tuning control, availability options, networking, compliance, upgrade cadence, portability, and total cost.

### Q33.7 [L] — Database Estate Governance
**How would you make a database estate operable across multiple product teams?**
- What shared standards should cover provisioning, access, schema migrations, backups, observability, upgrades, cost, and incident ownership?
- Where should teams be allowed to use exceptions, and how would those exceptions be reviewed?

### Q33.8 [A] — Regulated Data Platform
**How would you design database operations for a regulated environment with strong audit, access, retention, recovery, and change-control requirements?**
- How would you demonstrate controls through evidence and tests rather than policy documents alone?

### Q33.9 [A] — Operational and Analytical Data Architecture
**How would you design a data architecture that supports transactional workloads and organization-wide analytical workloads together?**
- Define ownership, movement, freshness, data quality, lineage, access, retention, and failure recovery across the boundary.

---

## 34. Modernization Strategy

### Q34.1 [S] — Assessing a Legacy Schema
**How would you assess a legacy database whose schema, constraints, queries, and business rules are poorly documented?**
- How would you discover dependencies and characterize behavior before changing it?
- Which operational, quality, performance, and business risks should be prioritized first?

### Q34.2 [S] — Incremental Decomposition
**What is incremental decomposition, and how can it reduce the risk of replacing a legacy database or monolithic schema?**
- How would you choose a bounded context or migration seam and control temporary coexistence?

### Q34.3 [S] — Characterizing Complex Stored Logic (Scenario)
**Scenario:** A critical stored procedure has many branches, no reliable documentation, and unknown downstream callers.

**Question:** Establish its behavior and refactor it safely.
- How would you capture representative inputs/outputs, side effects, error behavior, transaction semantics, and dependencies?
- Which characterization, regression, performance, and rollback tests would you create before changing implementation?

### Q34.4 [S] — Business Logic in Triggers and Procedures (Scenario)
**Scenario:** Business rules are distributed across application code, triggers, and stored procedures, and the organization wants to modernize the system.

**Question:** Propose an incremental migration that preserves business behavior and data integrity.
- How would you decide which rules remain database-enforced and which move to application/domain code?
- How would you detect duplicate execution or divergent rules during coexistence?

### Q34.5 [S] — When Not to Rewrite
**When should a team avoid rewriting or replacing a database, even when its current implementation is difficult to maintain?**
- Compare business risk, proven pain points, migration cost, operational capability, and incremental alternatives.

### Q34.6 [L] — Legacy Database Modernization
**How would you plan a multi-stage modernization of a legacy database while maintaining production service?**
- How would you sequence discovery, constraints, schema cleanup, query improvements, ownership changes, migration, and deprecation?
- What measurable exit criteria would prove each stage succeeded?

### Q34.7 [A] — Re-platform, Refactor, or Replace
**How would you decide whether to re-platform, refactor, or replace a legacy database?**
- Compare capability gaps, licensing and operating cost, data gravity, compatibility, migration risk, support horizon, and target-state needs.
- How would you prototype the highest-risk assumptions before committing?

---

## 35. Code Reading & Debugging

For each snippet, state what it does, identify the correctness, security, or performance risks, and propose a fix. State database/provider assumptions when they affect the solution.

### Q35.1 [S] (Code) — SQL Injection
**What is wrong with this query construction, and how would you rewrite it?**

```csharp
var sql = "SELECT * FROM Users WHERE Email = '" + email + "'";
var cmd = new SqlCommand(sql, connection);
```

- Explain the attack this can enable and why input escaping alone is not the preferred defense.
- How would you use a typed parameter, and how would you handle dynamic identifiers if they were required?

### Q35.2 [S] (Code) — Missing Transaction Boundary
**What failure mode can occur in this write sequence, and where should atomicity be enforced?**

```csharp
await repo.InsertOrderAsync(order);
await repo.InsertOrderLinesAsync(order.Lines);
await repo.InsertPaymentAsync(order.Payment);
```

- What state could remain if the second or third call fails?
- Which operations belong in one local transaction, and which payment interactions may require a separate workflow or outbox/saga design?

### Q35.3 [S] (Code) — N+1 Query Pattern
**What is inefficient about this EF Core query pattern, and how would you redesign it?**

```csharp
var orders = await db.Orders.ToListAsync();
foreach (var order in orders)
{
    var customer = await db.Customers.FindAsync(order.CustomerId);
}
```

- What determines whether `FindAsync` issues a database round trip on each iteration?
- How could a projection, join, or eager load avoid N+1 calls without loading unnecessary data?

### Q35.4 [S] (Code) — Read-Only Projection
**How would you improve this read-only endpoint, and what depends on whether the projection is executed by the database or in memory?**

```csharp
var users = await db.Users
    .Where(u => u.IsActive)
    .ToListAsync();
return Ok(users.Select(u => new UserDto(u.Id, u.Name)));
```

- Why might projection before materialization reduce data transfer and tracking work?
- When is `AsNoTracking` useful, and would it be necessary for every projection shape in every EF Core version?

### Q35.5 [S] (Code) — Non-Sargable Date Filter
**Why may this predicate prevent an efficient range seek, and how would you rewrite it?**

```sql
SELECT *
FROM Orders
WHERE YEAR(OrderDate) = 2025;
```

- Propose a half-open date range and explain why its boundaries matter.
- When might an expression/function-based index be an alternative?

### Q35.6 [S] (Code) — Outer Join Filter
**What rows does this query return, and how might that differ from the likely intent?**

```sql
SELECT c.Name, o.Id
FROM Customers c
LEFT JOIN Orders o ON o.CustomerId = c.Id
WHERE o.Status = 'Open';
```

- Explain how the `WHERE` condition removes null-extended rows.
- Rewrite it to preserve all customers while returning only open orders, if that is the requirement.

### Q35.7 [S] (Code) — `NOT IN` with `NULL`
**What nullable-data problem can affect this anti-join, and how would you verify the intended semantics?**

```sql
SELECT *
FROM Customers
WHERE Id NOT IN (SELECT CustomerId FROM Orders);
```

- Rewrite it with `NOT EXISTS` and the correct correlation predicate.
- What should happen if the outer `Id` is nullable?

### Q35.8 [S] (Code) — Unstable Pagination
**What are the correctness and performance concerns in this pagination query?**

```sql
SELECT *
FROM Orders
ORDER BY OrderDate
OFFSET 100 ROWS FETCH NEXT 20 ROWS ONLY;
```

- Add a unique tie-breaker to make the ordering deterministic.
- When would keyset pagination be preferable, and what consistency problems could remain if rows are updated between pages?

### Q35.9 [S] (Code) — Unsafe Balance Update
**What business invariant is not enforced by this update, and how would you make the operation concurrency-safe?**

```sql
UPDATE Accounts
SET Balance = Balance - 100
WHERE AccountId = @id;
```

- How would you prevent an impermissible negative balance atomically?
- What would the application inspect in the affected-row count, and what additional transaction/audit requirements may apply?

### Q35.10 [S] (Code) — Recursive CTE Guardrails
**What risks remain in this recursive CTE, and how would you make hierarchy traversal safer?**

```sql
WITH Tree AS (
    SELECT Id, ParentId, 1 AS Depth
    FROM Nodes
    WHERE ParentId IS NULL
    UNION ALL
    SELECT n.Id, n.ParentId, t.Depth + 1
    FROM Nodes n
    JOIN Tree t ON n.ParentId = t.Id
)
SELECT * FROM Tree;
```

- How could cycles, unreachable nodes, duplicate paths, or excessive depth affect behavior?
- What validation, cycle detection, depth limit, or engine-specific recursion control would you add?

### Q35.11 [S] (Code) — Parameter Type Mismatch
**Why can this predicate lead to an implicit conversion or poor plan, and how should the parameter be represented?**

```sql
SELECT *
FROM Users
WHERE NationalId = 123456789; -- NationalId is VARCHAR(20)
```

- Why should identifiers that may contain leading zeros be modeled and passed as strings?
- How would you confirm whether conversion is affecting index access?

### Q35.12 [S] (Code) — Counting Rows
**What does this aggregate count, and how would you express the likely intent?**

```sql
SELECT COUNT(ManagerId) AS EmployeeCount
FROM Employees;
```

- Explain the difference between `COUNT(ManagerId)` and `COUNT(*)` when `ManagerId` is nullable.

### Q35.13 [S] (Code) — Lost Update in EF Core
**What concurrency problem can occur in this code, and how would you prevent it?**

```csharp
var product = await db.Products.FindAsync(id);
product.Stock -= quantity;
await db.SaveChangesAsync();
```

- Compare optimistic concurrency tokens with a conditional database update.
- What must the application do if another transaction changes stock first?

### Q35.14 [S] (Code) — Unsafe Retry Loop
**What is wrong with this retry pattern for creating an order, and how would you redesign it?**

```csharp
for (int i = 0; i < 3; i++)
{
    try { return await api.PostAsJsonAsync("/orders", request); }
    catch { /* retry */ }
}
```

- Why is catching every exception and retrying immediately unsafe?
- How would you classify retryable failures, apply bounded backoff, propagate cancellation, inspect HTTP status, and prevent duplicate creation with an idempotency key?

---

## 36. Scenario-Based Interviews

These longer scenarios are intended for a 20–40 minute discussion. They combine diagnosis, trade-offs, implementation strategy, and operational validation. They deliberately focus on end-to-end reasoning; use the detailed topic sections for narrower concept checks.

### Q36.1 [S] (Scenario) — Reporting Query Disrupts Production
**Scenario:** A monthly report now takes hours and increases latency for customer-facing queries.

**Question:** Diagnose the workload and propose a durable solution without optimizing only for the report in isolation.
- How would you establish a baseline, find the expensive plan operators, and validate row grain and aggregation correctness?
- Which query, index, batching, or pre-aggregation changes would you test?
- When would you isolate reporting with a replica, read model, warehouse, or scheduled extract, and how would you quantify freshness trade-offs?

### Q36.2 [S] (Scenario) — Deadlocks During Checkout
**Scenario:** A deployment is followed by intermittent deadlocks in the checkout path.

**Question:** Identify the cause and define a safe mitigation and regression test.
- How would you collect deadlock graphs, identify the involved statements and resources, and compare transaction scope and access order?
- How would you evaluate indexes, concurrency level, and bounded retry behavior?
- Which load and correctness tests must pass before rollout?

### Q36.3 [S] (Scenario) — Search Endpoint Becomes Slow
**Scenario:** Users report that a search page has become slow after data volume increased.

**Question:** Trace the request to the underlying query and demonstrate which proposed index or query rewrite improves the real workload.
- How would you locate the exact SQL, inspect representative parameters and plans, and measure logical reads and latency percentiles?
- How would you measure the write, storage, and cache impact of an index?

### Q36.4 [S] (Scenario) — Read-After-Write Staleness
**Scenario:** A user updates their profile and immediately sees old data because the subsequent read goes to a lagging replica.

**Question:** Choose a strategy that meets the product's read-after-write requirement and explain its cost.
- Would you temporarily route reads to the primary, track a replication position/token, or alter the user experience?
- How would you handle replica lag, failover, and the limits of a consistency token?

### Q36.5 [S] (Scenario) — Transaction Held Across User Input
**Scenario:** A batch workflow opens a transaction and waits for user approval before continuing.

**Question:** Explain the production impact and redesign the workflow.
- How would you find the open transaction, identify its owner, and assess blocking or log/version retention?
- What state machine, short transactions, optimistic concurrency, or compensation pattern would replace it?
- Which timeouts and telemetry would prevent recurrence?

### Q36.6 [S] (Scenario) — Table Growth and Archival
**Scenario:** A transactional table contains years of history; queries and backups are slower, and the team proposes archiving older rows.

**Question:** Decide whether archival, partitioning, indexing, retention, or a reporting-store change best addresses the problem.
- Which access patterns and legal/business retention rules would you establish first?
- How would you validate archived data, preserve reporting, and safely delete source records?

### Q36.7 [S] (Scenario) — Gradual Performance Regression
**Scenario:** Database performance deteriorated gradually over several weeks, without one obvious deployment causing it.

**Question:** Build a hypothesis-driven investigation using workload history and system telemetry.
- How would you compare query plans, parameter distributions, data growth, statistics, waits, resource saturation, and changes in call frequency?
- How would you prioritize remediation and demonstrate sustained improvement?

### Q36.8 [S] (Scenario) — Regional Failover
**Scenario:** A region fails and the service must move to another region, where the replica may be behind the former primary.

**Question:** Describe the failover decision and recovery verification process.
- How would you assess possible data loss, fence off the old primary, redirect clients, and restore credentials/dependencies?
- How would you reconcile uncertain writes and verify RPO/RTO after the service returns?

### Q36.9 [S] (Scenario) — Privacy Deletion Request
**Scenario:** A customer requests deletion, but their data is copied into operational stores, replicas, caches, analytics, and backups.

**Question:** Design a controlled deletion workflow with defensible completion evidence.
- How would you discover downstream copies, manage legal holds/exceptions, and prevent deleted data from reappearing after restore?
- How would you distinguish deletion, anonymization, tombstoning, and backup expiry?

### Q36.10 [L] (Scenario) — Database Costs Growing Faster Than Traffic
**Scenario:** Database costs rise significantly faster than request volume.

**Question:** Identify the cost drivers and recommend the highest-value interventions before proposing a major architecture change.
- How would you separate compute, storage, I/O, backups, replicas, licensing, and inefficient-workload drivers?
- How would you quantify the cost and service-level impact of each proposed optimization?

### Q36.11 [L] (Scenario) — Teams Want to Shard
**Scenario:** The database team proposes sharding to address growth, but sharding would add significant operational and application complexity.

**Question:** Define the evidence required for the decision and the smaller-scale options to test first.
- Which capacity ceilings and workload constraints must be demonstrated?
- How would partitioning, query/index tuning, archival, read scaling, or dedicated placement compare?
- What prototype should validate shard routing, global operations, rebalancing, migration, observability, backup, and restore?

### Q36.12 [L] (Scenario) — Shared Database Blocks Team Autonomy
**Scenario:** Multiple teams share tables and deploy changes on coordinated schedules because their schema dependencies are tightly coupled.

**Question:** Create an incremental plan for independent ownership and deployment.
- How would you map consumers, introduce schema contracts and compatibility windows, and separate write ownership?
- How would you support reporting and migration while old and new data paths coexist?

### Q36.13 [L] (Scenario) — Five-Minute RPO and One-Hour RTO
**Scenario:** The business requires an RPO of five minutes and an RTO of one hour for a critical application.

**Question:** Translate the targets into an architecture and measurable recovery exercise.
- Which failure modes, data loss scenarios, dependencies, runbooks, and staffing assumptions must be included?
- How would you prove the actual recovery point and time, and what happens if the test misses the target?

### Q36.14 [L] (Scenario) — Database Technology Standards
**Scenario:** Different teams select different database technologies for similar workloads, increasing support, security, and operational cost.

**Question:** Define a standards and exception process that encourages reuse without forcing every workload into the same technology.
- Which workload characteristics and risk criteria should drive the standard choice?
- How would you govern exceptions, lifecycle support, cost, observability, and data movement between stores?

### Q36.15 [A] (Scenario) — Global Active-Active Writes
**Scenario:** A global product requests active-active writes to relational data in multiple regions to reduce latency and improve regional resilience.

**Question:** Evaluate the request and recommend an architecture that meets the actual business requirements.
- Which consistency, conflict resolution, uniqueness, transaction, latency, and failover semantics need explicit decisions?
- Would single-writer ownership, partitioned write ownership, regional autonomy, or a different model satisfy the requirements with less risk?
- What proof-of-concept and failure tests are needed before committing?

### Q36.16 [A] (Scenario) — Re-platform, Refactor, or Replace
**Scenario:** A legacy database has rising operational cost, limited supportability, and complex business logic, but it remains central to revenue.

**Question:** Decide whether to re-platform, refactor incrementally, or replace the database, and outline the decision process.
- Which business, compatibility, data-volume, dependency, skills, compliance, cost, and downtime constraints drive the options?
- How would you prototype the highest-risk migration assumptions, validate data equivalence, plan coexistence, and sequence cutover?
- What measurable exit criteria and rollback/forward-recovery strategy would govern each phase?

