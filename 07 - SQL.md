# SQL & Relational Databases — Complete Interview Questions

Practical questions only. No repetition. Levels: **J** Junior · **M** Mid · **S** Senior · **L** Lead · **A** Architect. Follow-ups indented where they naturally occur in a real interview.

---

## 1. Prerequisites, Data Types & Database Interaction

- **(J)** What is a relation?
  - What is a tuple?
  - What is an attribute?
- **(J)** What is cardinality in a relational table?
  - How does it differ from degree?
- **(J)** What is a Boolean predicate?
  - How does SQL use predicates in `WHERE` and `ON`?
- **(J)** What basic data types exist in a relational database?
  - When would you choose integer, decimal, string, date, or Boolean?
- **(M)** Why is `DECIMAL` often preferred over `FLOAT` for money?
  - What errors can floating-point types introduce?
- **(M)** What is a database connection?
  - What is a command?
  - What is a parameter?
- **(M)** Why should application queries use parameters instead of string concatenation?
  - How does that affect plan reuse?
- **(M)** What does an async database call do in C#?
  - What resources does it avoid blocking?
- **(S)** How does a connection pool interact with database sessions?
  - What happens when the pool is exhausted?

---

## 2. Relational Fundamentals & Keys

- **(J)** What is a table?
  - What is a row?
  - What is a column?
- **(J)** What is a schema?
  - Why separate objects into schemas?
- **(J)** What is a primary key?
  - Can it contain `NULL`?
- **(J)** What is a foreign key?
  - What does it enforce?
- **(M)** What is a candidate key?
  - How does it relate to a primary key?
- **(M)** What is a composite key?
  - When would you use one?
- **(M)** What is an alternate key?
  - How is it usually enforced?
- **(M)** What is referential integrity?
  - What actions can a foreign key take on delete or update?
- **(S)** What is a natural key?
  - What is a surrogate key?
  - What are the trade-offs?
- **(S)** Can a foreign key reference a non-primary unique key?
  - What rules must hold?
- **(S)** What happens when a foreign key column is nullable?
  - How does that affect relationship semantics?

---

## 3. SQL Statement Categories

- **(J)** What is `SELECT` used for?
- **(J)** What are `INSERT`, `UPDATE`, and `DELETE` used for?
- **(J)** What are `CREATE`, `ALTER`, `DROP`, and `TRUNCATE` used for?
- **(M)** What is the difference between DDL and DML?
  - Which is transactional in common databases?
- **(M)** What is DCL?
  - What do `GRANT` and `REVOKE` do?
- **(M)** What is TCL?
  - What do `COMMIT` and `ROLLBACK` do?
- **(S)** Why can `TRUNCATE` behave differently from `DELETE` in logging, triggers, and rollback?
  - When would that matter in production?

---

## 4. SELECT Fundamentals

- **(J)** How do you select specific columns?
  - Why avoid `SELECT *` in application code?
- **(J)** What is a column alias?
  - What is a table alias?
- **(M)** How do you write a calculated column?
  - What naming rules apply to aliases?
- **(M)** What does `DISTINCT` do?
  - How does it affect performance?
- **(S)** When does `DISTINCT` hide a join or grain problem?
  - How would you find the real duplication source?
- **(S)** What is a deterministic projection?
  - Why does it matter for reporting?
- **(M)** What is the difference between an expression in `SELECT` and a stored computed column?
  - When would you use each?

---

## 5. Filtering & NULL

- **(J)** What does `WHERE` do?
- **(J)** What comparison operators are available?
  - How do logical operators combine predicates?
- **(J)** What does `IN` do?
  - What does `BETWEEN` do?
  - What does `LIKE` do?
- **(M)** What is `NULL`?
  - How does it differ from zero or an empty string?
- **(M)** What is three-valued logic?
  - How does it affect `WHERE`, `ON`, and `CHECK`?
- **(S)** Why does `NULL = NULL` not return true?
  - How should you compare nullable values?
- **(S)** Why can `NOT IN` with a `NULL` in the subquery return no rows?
  - What alternatives are safer?
- **(S)** How does `NULL` affect `COUNT`, `SUM`, and `AVG`?
  - What about `COUNT(*)` versus `COUNT(column)`?
- **(S)** What does `IS NULL` do that `= NULL` cannot?
- **(S)** How do `AND` and `OR` behave with `NULL`?
  - Give a predicate that surprises developers.

---

## 6. Sorting, Limiting & Pagination

- **(J)** What does `ORDER BY` do?
- **(M)** Why is ordering without a unique tie-breaker non-deterministic?
  - What production bug can that cause?
- **(M)** How do you limit rows?
  - How does that differ across SQL dialects?
- **(S)** What is offset pagination?
  - What are its performance and correctness problems?
- **(S)** What is keyset pagination?
  - When is it better than offset pagination?
- **(S)** A pagination endpoint skips rows while new records are inserted.
  - How would you make it stable?
- **(S)** How does `ORDER BY` interact with indexes?
  - When can an index avoid a sort?

---

## 7. Aggregates & Grouping

- **(J)** What do `COUNT`, `SUM`, `AVG`, `MIN`, and `MAX` do?
- **(J)** What does `GROUP BY` do?
- **(M)** What does `HAVING` do?
  - How does it differ from `WHERE`?
- **(M)** What is the difference between `COUNT(*)` and `COUNT(column)`?
- **(M)** Can you select a non-aggregated column that is not in `GROUP BY`?
  - What rules apply?
- **(S)** How do you aggregate at the correct grain after joining?
  - What happens if you aggregate after a one-to-many join?
- **(S)** How would you calculate a percentage of total in one query?
  - What window function or subquery would you use?
- **(S)** What is a grouped aggregate with `FILTER` or conditional aggregation?
  - When is it useful?
- **(S)** Why can `AVG` on integers surprise you?
  - How would you force decimal division?

---

## 8. Joins

- **(J)** What is an `INNER JOIN`?
- **(J)** What is a `LEFT JOIN`?
- **(J)** What is a `RIGHT JOIN`?
- **(M)** What is a `FULL OUTER JOIN`?
- **(M)** What is a `CROSS JOIN`?
  - When is it useful?
- **(M)** What is a self join?
  - Give a practical use case.
- **(M)** What is a join condition?
  - What happens if you omit it?
- **(S)** How do duplicate rows appear after a join?
  - How would you detect the relationship causing multiplication?
- **(S)** What is the difference between filtering in `ON` and `WHERE` for an outer join?
  - Give an example where the result changes.
- **(S)** What is an accidental Cartesian product?
  - How would you recognize it in a plan or row count?
- **(S)** How would you join a table to only its latest child row per parent?
  - What patterns are safe?
- **(S)** What is a semi-join?
  - How is it expressed with `EXISTS`?
- **(S)** What is an anti-join?
  - How is it expressed with `NOT EXISTS`?

---

## 9. Subqueries

- **(J)** What is a subquery?
- **(M)** What is a scalar subquery?
  - What must it return?
- **(M)** What is a multi-row subquery?
  - How can it be used with `IN` or `ANY`?
- **(S)** What is a correlated subquery?
  - How does it differ from a non-correlated subquery?
- **(S)** When can a correlated subquery be rewritten as a join?
  - What are the trade-offs?
- **(S)** How does `EXISTS` differ from `IN`?
  - Which is safer with `NULL`?
- **(S)** How does `NOT EXISTS` differ from `NOT IN`?
  - Which better handles nullable columns?
- **(S)** A scalar subquery returns more than one row.
  - How would you fix it without hiding the data problem?

---

## 10. Set Operations

- **(J)** What does `UNION` do?
- **(M)** What is the difference between `UNION` and `UNION ALL`?
  - Which is usually faster?
- **(M)** What does `INTERSECT` do?
- **(M)** What does `EXCEPT` do?
- **(S)** How do set operations treat duplicates and `NULL`?
  - How does that affect correctness?
- **(S)** When would `UNION ALL` plus aggregation beat `UNION`?
- **(S)** How do column order, count, and data types affect set operations?
  - What errors can occur?

---

## 11. Data Modification

- **(J)** How do you insert a row?
- **(J)** How do you update a row?
- **(J)** How do you delete a row?
- **(M)** What is the difference between `DELETE` and `TRUNCATE`?
  - Which can be rolled back?
  - Which fires triggers?
- **(M)** Why should you run a `SELECT` with the same `WHERE` before an `UPDATE` or `DELETE`?
- **(S)** How would you safely batch a large delete?
  - Why avoid deleting millions of rows in one transaction?
- **(S)** What is an upsert?
  - What race condition can it create?
- **(S)** How do `MERGE` statements behave under concurrency?
  - What alternatives are safer in some databases?
- **(S)** What is an idempotent write?
  - Why does it matter for retries?
- **(S)** How would you update only the top N rows deterministically?
  - What ordering and locking concerns exist?

---

## 12. Basic Schema Objects

- **(J)** What is a table?
- **(J)** What is a view?
  - How does it differ from a table?
- **(M)** What is an index?
  - Why not index every column?
- **(M)** What is a sequence?
  - What is an identity column?
- **(S)** What is a materialized view?
  - How does it differ from a normal view?
- **(S)** What is a synonym or alias object?
  - When is it useful?
- **(S)** When would you use a view for abstraction?
  - When does a view hurt performance?

---

## 13. Logical Query Processing Order

- **(M)** What is the logical processing order of a `SELECT` query?
  - Why does it matter if the database may optimize differently?
- **(M)** Why can you not use a `SELECT` alias in `WHERE` in many databases?
  - Where can you use it?
- **(S)** Why does `HAVING` run after `GROUP BY`?
  - What errors appear if you confuse it with `WHERE`?
- **(S)** Why does `ORDER BY` normally run after `DISTINCT`?
  - How can that affect results?
- **(S)** How does row limiting fit into logical processing?
- **(S)** How does this order explain why a `LEFT JOIN` filter in `WHERE` can remove null-extended rows?
- **(L)** How would you teach logical query order to debug a complex report query?

---

## 14. Join Reasoning & Relationship Cardinality

- **(M)** What is a one-to-one join?
  - How is it enforced?
- **(M)** What is a one-to-many join?
  - Which side multiplies rows?
- **(S)** What is a many-to-many join?
  - How does a junction table work?
- **(S)** How would you verify join cardinality before writing a report?
  - What queries would you run?
- **(S)** How do you prevent fan-out when joining facts and dimensions?
  - What pre-aggregation patterns help?
- **(S)** A join returns duplicate customers even though customer IDs are unique.
  - How would you identify the relationship causing row multiplication?
- **(S)** How do `EXISTS` and `NOT EXISTS` avoid duplicate rows compared with joins?
- **(S)** When is a `LATERAL` or `APPLY` join appropriate?
  - What problem does it solve?

---

## 15. Common Table Expressions

- **(M)** What is a CTE?
  - How does it differ from a subquery?
- **(M)** When does a CTE improve readability?
  - When does it not improve performance?
- **(S)** What is a recursive CTE?
  - What are the anchor and recursive members?
- **(S)** How would you detect cycles in a recursive CTE?
  - What guard columns or depth limits would you add?
- **(S)** How do recursive CTEs behave with large hierarchies?
  - What performance risks exist?
- **(S)** What are the trade-offs between a CTE and a temporary table?
- **(S)** Can a CTE be referenced multiple times efficiently?
  - How does materialization differ across databases?

---

## 16. Window Functions

- **(M)** What is a window function?
  - How does it differ from `GROUP BY`?
- **(M)** What do `OVER`, `PARTITION BY`, and window ordering do?
- **(S)** What is the difference between `ROW_NUMBER`, `RANK`, and `DENSE_RANK`?
  - Give a case where each is correct.
- **(S)** What do `LAG` and `LEAD` do?
  - How would you calculate change from the previous row?
- **(S)** How do you calculate a running total?
  - What frame clause do you need?
- **(S)** What is a moving aggregate?
  - How does the frame affect results?
- **(S)** How would you get the top row per group?
  - Compare `ROW_NUMBER`, `APPLY`, and correlated subquery approaches.
- **(S)** Why can window functions not always appear in `WHERE`?
  - How would you filter on a window result?
- **(S)** How do window functions interact with indexes and sorting?
  - When can they cause a large sort?

---

## 17. Conditional, NULL, Date, String & Type Operations

- **(M)** What does `CASE` do?
  - How can it implement conditional aggregation?
- **(M)** What does `COALESCE` do?
  - How does it differ from `ISNULL` or `IFNULL`?
- **(M)** What does `NULLIF` do?
  - Give a practical use case.
- **(S)** What is null propagation?
  - How does it affect expressions and joins?
- **(S)** How would you compare date ranges safely?
  - Why is `BETWEEN` risky with datetime values?
- **(S)** What is the difference between inclusive and exclusive date boundaries?
  - Which is safer for end-of-month and midnight?
- **(S)** How do string collations affect comparison, sorting, and `LIKE`?
- **(S)** What are the risks of implicit conversion?
  - How can it make an index unusable?
- **(S)** How would you explicitly convert a value?
  - What happens if conversion fails?
- **(S)** How would you handle time zones in stored timestamps?
  - What data type choices matter?

---

## 18. Relational Schema Design & Normalization

- **(M)** What is normalization?
  - Why is it useful?
- **(M)** What is first normal form?
  - What violates it?
- **(M)** What is second normal form?
  - What partial dependency does it remove?
- **(M)** What is third normal form?
  - What transitive dependency does it remove?
- **(S)** When is denormalization appropriate?
  - What consistency risks does it introduce?
- **(S)** What is a natural key versus a surrogate key?
  - How do they affect joins and stability?
- **(S)** How do you model one-to-many?
  - How do you model many-to-many?
- **(S)** What is a unique constraint?
  - How does it differ from a primary key?
- **(S)** What is a check constraint?
  - When would you use one instead of application validation?
- **(S)** How would you design a schema for flexible user-defined attributes?
  - Compare normalized tables, JSON columns, and entity-attribute-value models.
- **(L)** How do you balance normalization, query performance, and maintainability?
  - What evidence would justify denormalization?

---

## 19. Transactions & Isolation

- **(M)** What is a transaction?
- **(M)** What are ACID properties?
  - Give an example of each.
- **(M)** What do `BEGIN`, `COMMIT`, and `ROLLBACK` do?
- **(S)** What is a transaction boundary?
  - Why should it not include remote API calls?
- **(S)** What are standard isolation levels?
  - How do they differ?
- **(S)** What is a dirty read?
  - What is a non-repeatable read?
  - What is a phantom read?
- **(S)** Which isolation level prevents each anomaly?
  - What trade-offs appear?
- **(S)** What is snapshot isolation?
  - How does it differ from serializable?
- **(S)** What is MVCC?
  - How does it affect readers and writers?
- **(S)** A long-running transaction blocks others and prevents log truncation.
  - How would you find its owner and correct the workflow?
- **(L)** How would you choose an isolation level for a high-throughput order system?
  - What risks remain?

---

## 20. Index Fundamentals

- **(M)** What is a B-tree index?
  - Why is it good for range queries?
- **(M)** What is a clustered index?
  - How does it differ from a nonclustered index?
- **(M)** What is a composite index?
  - Why does column order matter?
- **(S)** What is a covering index?
  - What are included columns?
- **(S)** What is index selectivity?
  - When is an index unlikely to help?
- **(S)** What is the read benefit versus write cost of an index?
  - How would you decide whether to keep one?
- **(S)** How does an index support `ORDER BY`?
  - When can it avoid a sort?
- **(S)** Why can a function on an indexed column prevent index use?
  - How would you rewrite the predicate?
- **(S)** What is a filtered or partial index?
  - When is it useful?
- **(S)** What is an index seek versus a scan?
  - Why is a scan not always bad?
- **(S)** What is a key lookup or bookmark lookup?
  - How would a covering index remove it?
- **(L)** How would you review an index design for a write-heavy table?
  - What would you remove or consolidate?

---

## 21. Query Efficiency

- **(M)** What does sargable mean?
  - Give an example of a non-sargable predicate.
- **(M)** Why select only required columns?
  - How does that affect covering indexes and network cost?
- **(S)** Why can unnecessary `DISTINCT` hurt performance?
  - How would you remove it safely?
- **(S)** How do `EXISTS`, `IN`, and joins compare?
  - When does the optimizer treat them similarly?
- **(S)** What is offset versus keyset pagination?
  - Which scales better?
- **(S)** What is the N+1 query problem?
  - How would you detect and fix it in an ORM?
- **(S)** What is a correlated subquery performance risk?
  - How would you rewrite it?
- **(S)** How would you measure logical reads, CPU, elapsed time, and returned rows?
  - Which matters most for diagnosis?
- **(S)** A query is fast with one parameter but slow with another.
  - How would you diagnose a parameter-sensitive plan?
- **(L)** How would you set query-review standards for a team?
  - What automated checks would you use?

---

## 22. Temporary Data

- **(M)** What is a temporary table?
  - When would you use one?
- **(M)** What is a table variable?
  - How does it differ from a temporary table where supported?
- **(S)** What are the trade-offs between a CTE, subquery, temporary table, and table variable?
- **(S)** How do statistics affect temporary tables?
  - Why can a temp table be faster than a CTE?
- **(S)** What causes tempdb or temporary-space pressure?
  - How would you reduce it?
- **(S)** When would you avoid temporary tables in a high-concurrency query?
  - What alternatives exist?

---

## 23. Views, Stored Procedures, Functions & Triggers

- **(M)** What is a view?
  - What abstraction does it provide?
- **(M)** What is a stored procedure?
  - What are its benefits and drawbacks?
- **(S)** What is a user-defined function?
  - Why can scalar UDFs hurt performance?
- **(S)** What is a table-valued function?
  - How does it differ from a view?
- **(S)** What is a trigger?
  - Why are triggers often avoided for business logic?
- **(S)** How can triggers cause hidden behavior during deployments or bulk operations?
- **(S)** How would you debug a production change caused by a trigger?
  - What would you inspect?
- **(L)** When would you allow stored procedures in an application architecture?
  - What governance would you require?

---

## 24. Safe Application Access & Security

- **(M)** What is SQL injection?
  - How do parameterized queries prevent it?
- **(S)** Why can dynamic SQL still be dangerous inside a stored procedure?
  - How would you make it safe?
- **(S)** What is least privilege for a database user?
  - How would you apply it to an application account?
- **(M)** What is connection pooling?
  - Why does it matter?
- **(S)** What are command timeouts and cancellation?
  - How should an application handle them?
- **(S)** Who should own a transaction: application, ORM, or database procedure?
  - Why does ownership matter?
- **(S)** What is row-level security?
  - When would you use it?
- **(S)** What is data masking?
  - How does it differ from encryption?
- **(S)** What is encryption in transit and at rest?
  - What threats does each address?
- **(L)** How would you define secure database access standards for a platform?

---

## 25. SQL with .NET / EF Core

- **(M)** How does ADO.NET execute a query?
  - What is a `DbCommand`?
  - What is a `DbDataReader`?
- **(M)** Why must connections and readers be disposed?
  - What happens if they are not?
- **(M)** How do parameter types and sizes affect query plans?
  - Why can `NVARCHAR(MAX)` be a problem?
- **(S)** How do async database calls work in .NET?
  - What does cancellation do?
- **(S)** What is EF Core generated SQL?
  - How would you inspect it?
- **(S)** What is the difference between tracking and no-tracking queries?
  - When should you use `AsNoTracking`?
- **(S)** Why are projections often better than loading full entities for reads?
- **(S)** What is eager loading?
  - How does it differ from lazy loading and explicit loading?
- **(S)** What is the N+1 query problem in EF Core?
  - How would you fix it?
- **(S)** When would you choose EF Core, Dapper, or raw ADO.NET?
  - What are the trade-offs?
- **(S)** How do EF Core retries interact with explicit transactions?
  - What execution strategy issues can occur?
- **(L)** How would you prevent ORM abstractions from hiding bad database behavior?

---

## 26. Execution Plans

- **(S)** What is an execution plan?
  - What is the difference between estimated and actual?
- **(S)** What is an index seek?
  - What is an index scan?
- **(S)** What is a key lookup?
  - How would you remove it?
- **(S)** How do nested-loop, hash, and merge joins differ?
  - When does each make sense?
- **(S)** What is a sort operator?
  - What is an aggregate operator?
- **(S)** Why do estimated and actual row counts differ?
  - What does that indicate?
- **(S)** What is a memory grant?
  - What is a spill?
- **(S)** How would you read a plan from right to left or inside out?
  - What operators would you inspect first?
- **(S)** A query suddenly does a full scan and times out.
  - Which plan changes would you compare?
- **(L)** How would you teach plan reading to a team without over-indexing on one database vendor?

---

## 27. Query Optimizer Inputs

- **(S)** What are statistics?
  - Why do they matter to the optimizer?
- **(S)** What is cardinality estimation?
  - How does it affect join order and memory grants?
- **(S)** What is predicate selectivity?
  - How does it influence index choice?
- **(S)** What is join order?
  - Why can the optimizer choose a surprising order?
- **(S)** What is parameter sniffing in SQL Server?
  - How would you mitigate it?
- **(S)** What is plan caching?
  - What is recompilation?
- **(S)** What are the trade-offs between cached plans and recompilation?
- **(S)** How do data distribution changes cause plan regressions?
  - What would you monitor?
- **(L)** How would you investigate a workload-wide plan regression after an upgrade?

---

## 28. Advanced Index Design

- **(S)** What is a filtered or partial index?
  - When does it reduce maintenance cost?
- **(S)** What is an index intersection?
  - When can the optimizer use it?
- **(S)** What is a redundant index?
  - How would you identify one?
- **(S)** What is an unused index?
  - Why can removing it be risky?
- **(S)** How do statistics maintenance and index maintenance differ?
  - What operations cause fragmentation?
- **(S)** How would you design an index for sorting and grouping?
  - What column order would you choose?
- **(S)** How do included columns change covering behavior?
  - What are the size trade-offs?
- **(S)** How would you design indexes for a multi-tenant table?
  - Why should tenant key usually lead?
- **(L)** How would you audit an index estate with hundreds of indexes?
  - What metrics would drive recommendations?

---

## 29. Advanced Query Tuning

- **(S)** Why can a function on a column make a predicate non-sargable?
  - How would you rewrite it?
- **(S)** How do implicit conversions cause index scans?
  - How would you detect the data-type mismatch?
- **(S)** What is parameter sniffing?
  - What are `OPTION (RECOMPILE)`, `OPTIMIZE FOR`, and plan guides?
- **(S)** How would you write an optional-filter query?
  - What patterns avoid bad plans?
- **(S)** How do `OR` predicates affect plans?
  - What alternatives exist?
- **(S)** What execution statistics matter most?
  - CPU, elapsed time, logical reads, physical reads, or returned rows?
- **(S)** How would you tune a query that spills to tempdb?
  - What would you change first?
- **(S)** How would you tune a query that is CPU-bound?
  - What plan operators would you inspect?
- **(S)** How would you tune a query that is I/O-bound?
  - What index or partitioning changes would you consider?
- **(L)** How would you prioritize query tuning across a production workload?

---

## 30. Concurrency Control

- **(S)** What is a lock?
  - What is lock compatibility?
- **(S)** What is lock escalation?
  - Why can it cause blocking?
- **(S)** What is blocking?
  - What is deadlocking?
- **(S)** How does deadlock detection choose a victim?
  - How would you read a deadlock graph?
- **(S)** What is MVCC?
  - How does it reduce reader-writer blocking?
- **(S)** What is snapshot isolation?
  - What update conflicts can occur?
- **(S)** What is optimistic concurrency?
  - What is pessimistic concurrency?
- **(S)** How do row-version concurrency tokens work?
  - How would you implement one in .NET?
- **(S)** Two users edit the same row and one silently overwrites the other.
  - How would you prevent the lost update?
- **(S)** Two transactions deadlock intermittently.
  - How would you change access order, indexes, or transaction scope?
- **(L)** How would you design a concurrency strategy for a high-contention inventory system?

---

## 31. Reliable Data Modification

- **(S)** What is a lost update?
  - How do you prevent it?
- **(S)** What is an atomic conditional update?
  - How would you write one?
- **(S)** What race condition exists in a naive upsert?
  - How can a unique constraint protect correctness?
- **(S)** How do unique constraints act as concurrency protection?
- **(S)** What retry behavior is safe after a deadlock?
  - What about serialization failure?
- **(S)** What is an idempotent write?
  - How would you design one for payment or order creation?
- **(S)** A retry after timeout creates two orders.
  - Which method semantics or idempotency mechanism were missing?
- **(S)** How would you make a multi-step write reliable without distributed transactions?
  - What patterns would you use?
- **(S)** What is the transactional outbox pattern?
  - How does it solve database-plus-message consistency?
- **(L)** How would you review a critical write path for correctness under retries and concurrency?

---

## 32. Advanced Query Patterns

- **(S)** How do you find the top row per group?
  - Compare window functions, `APPLY`, and correlated subqueries.
- **(S)** How do you solve gaps and islands?
  - What window functions help?
- **(S)** How do you query hierarchical data?
  - What are recursive CTEs used for?
- **(S)** How do you calculate running totals?
  - What frame clause is required?
- **(S)** How do you de-duplicate rows safely?
  - What ordering and key choices matter?
- **(S)** What is relational division?
  - How would you find customers who bought every product in a category?
- **(S)** How would you find missing relationships between two tables?
  - What anti-join pattern would you use?
- **(S)** How would you implement a slowly changing dimension?
  - What are Type 1 and Type 2 changes?
- **(L)** How would you build a reusable query-pattern library for a team?

---

## 33. Partitioning

- **(S)** What is horizontal table partitioning?
  - What is a partition key?
- **(S)** What is partition elimination?
  - How does it improve performance?
- **(S)** How do partitioning and indexing interact?
  - What are aligned indexes?
- **(S)** What are the operational trade-offs of partitioning?
  - What maintenance becomes easier or harder?
- **(S)** When would partitioning not help?
  - What access patterns defeat it?
- **(L)** How would you decide whether to partition a large table?
  - What evidence would you require?

---

## 34. Large-Data Operations

- **(S)** How would you batch a large update or delete?
  - Why avoid one huge transaction?
- **(S)** What is bulk loading?
  - How does it differ from row-by-row insert?
- **(S)** What causes transaction-log growth?
  - How would you control it?
- **(S)** What are online schema and index operations?
  - What are their limitations?
- **(S)** How would you archive old data safely?
  - What retention and verification steps are needed?
- **(S)** A delete of old data blocks production traffic and grows the log.
  - How would you batch and schedule it safely?
- **(L)** How would you plan a multi-terabyte data migration with minimal downtime?

---

## 35. Database Security

- **(S)** What is least privilege?
  - How would you apply it to application users?
- **(S)** What are roles and permissions?
  - How would you audit them?
- **(S)** What is dynamic SQL safety?
  - How do you prevent injection in dynamic statements?
- **(S)** What is row-level security?
  - When would you use it?
- **(S)** What is encryption in transit?
  - What is encryption at rest?
- **(S)** What is sensitive-data masking?
  - How does it differ from tokenization?
- **(S)** What is auditing?
  - What should be audited?
- **(S)** A contractor needs read access to one tenant only.
  - How would you implement that securely?
- **(L)** How would you design database security governance across teams?

---

## 36. Production Troubleshooting

- **(S)** How do you identify a slow query?
  - What DMVs, logs, or query stores would you use?
- **(S)** How do you analyze a blocking chain?
  - What would you look for first?
- **(S)** How do you read a deadlock graph?
  - What changes would you propose?
- **(S)** How do you distinguish CPU versus I/O bottlenecks?
- **(S)** What causes memory pressure and spills?
  - How would you reduce them?
- **(S)** What is connection-pool exhaustion?
  - How would you diagnose it?
- **(S)** How do long-running or abandoned transactions affect production?
  - How would you find and stop them safely?
- **(S)** What do disk, log, and temporary-space pressure look like?
  - How would you respond?
- **(S)** Application requests time out, but database queries appear fast.
  - How would you investigate pooling, blocking, and client-side delays?
- **(L)** How would you run a production database incident review?

---

## 37. Workload-Level Performance Engineering

- **(S)** How do you tune the highest-impact queries first?
  - What data would you collect?
- **(S)** What is query-store or historical-plan analysis?
  - How does it help with regressions?
- **(S)** What is a plan regression?
  - How would you detect and fix one?
- **(S)** What is a workload baseline?
  - Why is it necessary?
- **(S)** How would you forecast capacity and growth?
  - What metrics matter?
- **(S)** How would you performance-test with realistic data distribution?
  - Why is uniform test data misleading?
- **(L)** How would you create a database performance review process?
- **(A)** How would you align database performance engineering with SLOs?

---

## 38. Data-Model Evolution

- **(S)** How do you make a backward-compatible schema change?
- **(S)** What is expand-and-contract migration?
  - Why is it used for zero downtime?
- **(S)** How would you backfill a large table?
  - How would you verify correctness?
- **(S)** What are dual-read and dual-write risks?
  - When would you use them?
- **(S)** How would you sequence a zero-downtime deployment with old and new app versions?
- **(S)** What destructive changes require special review?
  - How would you roll them back?
- **(L)** How would you govern schema migrations across many services?
- **(A)** How would you migrate a legacy schema incrementally without a big-bang rewrite?

---

## 39. Availability & Recovery

- **(S)** What is a backup?
  - How do you validate a restore?
- **(S)** What is point-in-time recovery?
- **(S)** What is replication?
  - What is failover?
- **(S)** What are read replicas?
  - What consistency issues do they introduce?
- **(S)** What are RPO and RTO?
  - How do they drive backup and replication design?
- **(S)** How would you test disaster recovery?
  - What would a realistic test include?
- **(S)** A read replica serves stale data immediately after an account update.
  - How would you meet read-after-write expectations?
- **(L)** How would you design backup independence from replication?
- **(A)** How would you turn a five-minute RPO and one-hour RTO into concrete architecture?

---

## 40. Scaling Relational Databases

- **(S)** What is scale-up?
  - What are its limits?
- **(S)** How do read replicas scale reads?
  - What about write scaling?
- **(S)** How does caching help?
  - What invalidation problems arise?
- **(S)** What is partitioning?
  - How does it differ from sharding?
- **(S)** What are sharding trade-offs?
  - Why avoid premature sharding?
- **(S)** How would you prevent hot partitions?
- **(S)** How would you rebalance shards?
- **(S)** A table approaches billions of rows.
  - How would access patterns, retention, partitioning, and archival shape the design?
- **(L)** What evidence would justify a sharding project?
  - Which simpler options would you try first?
- **(A)** How would you design a global relational data layer with regional read and write needs?

---

## 41. Data Consistency Across Systems

- **(S)** What is a local database transaction?
  - What can it not cover?
- **(S)** What is the transactional outbox pattern?
- **(S)** What is change data capture?
  - How does it differ from polling?
- **(S)** What is eventual consistency?
  - How would you explain it to a product owner?
- **(S)** How would you reconcile and repair inconsistent data?
- **(S)** A database commits an order, but the message announcing it is never published.
  - How would the outbox pattern address the failure?
- **(S)** How do CDC and outbox differ?
  - When would you use each?
- **(L)** How would you design consistency between an OLTP database and a search index?
- **(A)** How would you handle cross-service reporting without shared table access?

---

## 42. Multi-Tenant Data Design

- **(S)** What are shared-schema, separate-schema, and separate-database tenancy models?
  - What are the trade-offs?
- **(S)** How do tenant keys affect index design?
  - Why should the tenant key often lead?
- **(S)** What is a noisy-neighbor risk?
  - How would you isolate tenants?
- **(S)** How would you enforce tenant-aware security?
- **(S)** How would you handle a few very large tenants and many small ones?
- **(S)** How would you move one tenant to another database?
- **(L)** Which tenancy model would you choose for a multi-tenant SaaS product?
  - What evidence would drive the decision?
- **(A)** How would you design tenant isolation, operations, and billing together?

---

## 43. Data Lifecycle

- **(S)** What is data retention?
  - How would you enforce it?
- **(S)** What is archival?
  - How does it differ from backup?
- **(S)** What are privacy and deletion requirements?
  - How do they affect replicas, analytics, and backups?
- **(S)** What is audit data?
  - How long should it be kept?
- **(S)** What is data classification?
  - How does it affect storage and access?
- **(S)** How would you reduce storage and backup cost?
- **(S)** Privacy rules require deleting one customer's data across operational stores, replicas, analytics, and backups.
  - How would you design the lifecycle?
- **(L)** How would you implement retention and deletion as automated processes?

---

## 44. Database Operability

- **(S)** What database metrics should be monitored?
  - What alert thresholds would you set?
- **(S)** What are safe production diagnostics?
  - What commands would you avoid during peak load?
- **(S)** What maintenance should be automated?
- **(S)** What belongs in an incident runbook?
- **(S)** How would you plan an upgrade and compatibility test?
- **(S)** How would you monitor query regressions after deployment?
- **(L)** How would you make a database estate operable across teams?
- **(A)** How would you design database operations for a regulated environment?

---

## 45. .NET Data-Access Architecture

- **(S)** When would you choose EF Core?
  - When direct SQL or a micro-ORM?
- **(S)** What is a Unit of Work boundary?
  - How does it relate to database transactions?
- **(S)** When are compiled queries and batching justified?
- **(S)** How do resilient retries interact with transactions?
- **(S)** How would you prevent an ORM from hiding N+1 queries?
- **(S)** How would you inspect and test generated SQL?
- **(S)** How would you design repositories without creating a generic table wrapper?
- **(L)** What is your standard data-access architecture for a .NET service?
- **(A)** How would you decide between EF Core, Dapper, ADO.NET, and stored procedures at platform level?

---

## 46. Database Technology & Architecture

- **(S)** How do you choose between relational, document, key-value, search, and analytical stores?
  - What access patterns drive the choice?
- **(S)** What consistency requirements favor a relational database?
  - When do they favor another store?
- **(S)** What is polyglot persistence?
  - What are its costs?
- **(S)** Managed versus self-hosted database: what are the trade-offs?
- **(S)** How do OLTP and OLAP workloads differ?
- **(S)** What is a data warehouse or lakehouse?
  - How does it integrate with OLTP?
- **(S)** What are ETL and ELT?
- **(S)** What are read models and materialized views?
- **(L)** How would you standardize database choices across teams?
  - Where would you allow exceptions?
- **(A)** How would you design a data architecture for operational and analytical workloads together?

---

## 47. Data Ownership & Governance

- **(S)** What does application or bounded-context ownership mean for data?
- **(S)** What are the trade-offs of database per service?
- **(S)** Why avoid cross-service table access?
  - What alternatives exist?
- **(S)** How would you support cross-domain reporting?
- **(S)** What is migration ownership?
- **(S)** What is a compatibility policy?
- **(S)** How would you automate database change review?
- **(S)** What destructive changes require manual approval?
- **(S)** What are data-quality constraints?
  - Where should they live?
- **(L)** A shared database prevents teams from deploying independently.
  - How would you separate ownership without a big-bang migration?
- **(A)** How would you govern schema contracts across many services?

---

## 48. High Availability, Scalability & Resilience Architecture

- **(S)** What is replication topology?
  - How does it affect failover?
- **(S)** What is automatic failover?
  - What split-brain risks exist?
- **(S)** What are multi-zone and multi-region deployments?
  - What consistency and latency trade-offs appear?
- **(S)** How do caching and read replicas scale reads?
- **(S)** How do partitioning and sharding differ architecturally?
- **(S)** What is data locality?
  - Why does it matter?
- **(S)** How would you prevent hot partitions?
- **(S)** How would you rebalance tenants?
- **(S)** What are SLOs and error budgets for a database?
- **(S)** How would you plan for vendor or regional outage?
- **(L)** How would you design a multi-region relational architecture?
- **(A)** How would you handle active-active relational writes across regions?

---

## 49. Modernization Strategy

- **(S)** How would you assess a legacy schema?
- **(S)** What is incremental decomposition?
  - How does it reduce risk?
- **(S)** How would you migrate and validate data?
- **(S)** What is coexistence?
  - What rollback plan is needed?
- **(S)** When should you avoid rewriting a database?
- **(S)** A legacy database contains business logic in triggers and stored procedures.
  - How would you modernize it without breaking behavior?
- **(L)** How would you modernize a legacy database incrementally?
- **(A)** How would you decide whether to re-platform, refactor, or replace a database?

---

## 50. Scenario-Based Questions — Query Correctness & Debugging

**S1. `LEFT JOIN` Loses Rows After `WHERE` Filter**
A `LEFT JOIN` unexpectedly returns fewer rows after a filter is added to `WHERE`.
- How would you explain and fix it?
- Where should the predicate move?

**S2. `NOT IN` Returns No Rows**
A query using `NOT IN` returns no rows because the subquery contains `NULL`.
- What alternative would you use?
- How would `NOT EXISTS` change the result?

**S3. Duplicate Customers from a Join**
A join returns duplicate customers even though customer IDs are unique.
- How would you identify the relationship causing row multiplication?
- What query would prove the grain?

**S4. Non-Deterministic `TOP`**
A report gives inconsistent results because it uses `TOP` or `LIMIT` without deterministic ordering.
- How would you correct it?
- What tie-breaker would you add?

**S5. Pagination Skips or Repeats Rows**
A pagination endpoint skips or repeats rows while new records are inserted.
- Would you change its ordering or use keyset pagination?
- What cursor columns would you choose?

**S6. Incorrect Total After Joining Orders to Lines**
A total is incorrect after joining an order table to order lines.
- How would you prevent aggregation at the wrong grain?
- Would you pre-aggregate or use a window function?

**S7. Date Filter Misses Boundary Records**
A date filter misses records near midnight or at the end of a month.
- How would you define safe inclusive and exclusive boundaries?
- What data types matter?

**S8. Recursive CTE Never Terminates**
A recursive CTE never terminates for malformed hierarchy data.
- How would you detect cycles and protect the query?
- What depth or path guard would you add?

---

## 51. Scenario-Based Questions — Performance & Production

**S9. Query Was Fast Yesterday, Now Times Out**
A query that was fast yesterday now performs a full scan and times out.
- Which plan, statistics, parameter, and data-distribution changes would you inspect?
- What would you compare first?

**S10. Index Exists but Is Not Used**
An index exists on a filtered column, but the optimizer does not use it.
- How would you check sargability, data types, selectivity, and covering needs?
- What rewrite would you try?

**S11. Parameter-Sensitive Plan**
A query is fast with one parameter but slow with another.
- How would you diagnose a parameter-sensitive plan?
- What mitigations exist?

**S12. High CPU, Low Storage Latency**
CPU usage is high while storage latency is low.
- Which execution-plan operators and query patterns would you investigate?
- What would you measure?

**S13. I/O Spikes After EF Core Deployment**
Database I/O spikes after a deployment that changed an EF Core query.
- How would you compare generated SQL, plans, row counts, and N+1 behavior?
- What would you revert or fix?

**S14. Large Sort Spills to Tempdb**
A large sort spills to temporary storage.
- How would cardinality estimates, memory grants, indexing, and result size influence the fix?
- What would you change first?

**S15. App Timeouts but Fast Database Queries**
Application requests time out, but database queries appear fast.
- How would you investigate connection-pool exhaustion, blocking, and client-side delays?
- What counters would you check?

**S16. Large Delete Blocks Production**
A delete of old data blocks production traffic and grows the transaction log.
- How would you batch and schedule the operation safely?
- How would you verify progress?

**S17. New Index Slows Writes**
A new index improves one report but significantly slows writes.
- How would you decide whether to keep, change, or remove it?
- What workload evidence would you collect?

**S18. Table and Indexes No Longer Fit in Memory**
A table and all its indexes no longer fit in memory.
- Which workload and index changes would you consider before scaling hardware?
- What would you archive?

---

## 52. Scenario-Based Questions — Transactions, Concurrency & Failures

**S19. Silent Overwrite**
Two users edit the same row and one silently overwrites the other.
- How would you implement optimistic concurrency?
- What token would you use?

**S20. Intermittent Deadlocks**
Two transactions deadlock intermittently.
- How would you read the deadlock graph and change access order, indexes, or transaction scope?
- What retry behavior is safe?

**S21. API Call Inside Transaction**
A transaction performs an API call while holding database locks.
- What production risks does this create, and how would you redesign it?
- Where should the external call move?

**S22. Ambiguous Insert After Timeout**
An application retries after a timeout but cannot tell whether the insert committed.
- How would you make the operation idempotent?
- What unique key or request ID would you use?

**S23. Upsert Creates Duplicates**
An upsert occasionally creates duplicates under load.
- Which constraint and atomic operation should protect correctness?
- How would you handle retry on unique violation?

**S24. Long-Running Transaction Blocks Log Truncation**
A long-running transaction causes blocking and prevents log truncation.
- How would you find its owner and correct the workflow?
- What monitoring would prevent recurrence?

**S25. Read Replica Serves Stale Data**
A read replica serves stale data immediately after an account update.
- How would you meet read-after-write expectations?
- Would you route the read to primary, use a token, or change UX?

**S26. Order Committed but Message Not Published**
The database commits an order, but the message announcing it is never published.
- How would the Outbox pattern address the failure?
- How would you publish and clean up outbox rows?

---

## 53. Scenario-Based Questions — Design & Architecture

**S27. Flexible User-Defined Attributes**
A new feature stores flexible user-defined attributes.
- Would you normalize them, use JSON columns, or choose another store?
- What query and validation requirements drive the decision?

**S28. Full-Text Search with Relevance**
A system needs full-text search with relevance ranking.
- Would you rely on relational indexes or add a search engine?
- How would you keep the index updated?

**S29. Multi-Tenant SaaS with Uneven Tenants**
A multi-tenant SaaS product has a few very large tenants and many small ones.
- Which tenancy model would you choose?
- How would you isolate noisy neighbors?

**S30. Generic Repository for Every Table**
A team proposes one generic repository for every table.
- How would you evaluate its effect on queries, transactions, and domain boundaries?
- What would you allow instead?

**S31. ORM Query Difficult to Optimize**
An ORM-generated query is difficult to optimize.
- When would you use projection, raw SQL, a stored procedure, or a read model?
- How would you keep it maintainable?

**S32. Reporting Affects OLTP**
Reporting queries affect transactional performance.
- How would you separate OLTP and analytical workloads?
- Would you use replicas, CDC, a warehouse, or materialized views?

**S33. Table Approaching Billions of Rows**
A table is approaching billions of rows.
- How would access patterns, retention, partitioning, and archival shape the design?
- What would you measure before partitioning?

**S34. Active-Active Writes in Multiple Regions**
A global application requests active-active relational writes in multiple regions.
- Which consistency and conflict trade-offs must be resolved?
- What would you avoid?

---

## 54. Scenario-Based Questions — Senior & Architect

**S35. Shared Database Blocks Independent Deployment**
A shared database prevents teams from deploying independently.
- How would you separate ownership without a big-bang migration?
- What contract and migration process would you introduce?

**S36. Zero-Downtime Schema Migration**
A database must be migrated with no downtime while old and new application versions run together.
- How would you sequence the schema changes?
- What expand-and-contract steps would you use?

**S37. Five-Minute RPO and One-Hour RTO**
The business requests a five-minute RPO and one-hour RTO.
- How would you turn these into backup, replication, and recovery tests?
- What would you measure?

**S38. Database Costs Grow Faster Than Traffic**
Database costs grow faster than traffic.
- How would you identify storage, compute, licensing, and workload drivers?
- What optimization would you prioritize?

**S39. Proposed Sharding Project**
A proposed sharding project adds major complexity.
- What evidence would justify it, and which simpler options would you try first?
- What would you prototype?

**S40. Privacy Deletion Across Systems**
Privacy rules require deleting one customer's data across operational stores, replicas, analytics, and backups.
- How would you design the lifecycle?
- What can be deleted versus tombstoned?

**S41. Teams Choose Different Databases**
Different teams choose different database technologies for similar workloads.
- Where would you standardize and where would you permit exceptions?
- How would you govern exceptions?

**S42. Legacy Logic in Triggers and Procedures**
A legacy database contains business logic in triggers and stored procedures.
- How would you modernize it without breaking behavior?
- What characterization tests would you write?

---

## 55. Code Reading & Debugging

Read each snippet. What is wrong, and how would you fix it?

**(S)** String-concatenated query
```csharp
var sql = "SELECT * FROM Users WHERE Email = '" + email + "'";
var cmd = new SqlCommand(sql, connection);
```

**(S)** Missing transaction around related writes
```csharp
await repo.InsertOrderAsync(order);
await repo.InsertOrderLinesAsync(order.Lines);
await repo.InsertPaymentAsync(order.Payment);
```

**(S)** N+1 query in EF Core
```csharp
var orders = await db.Orders.ToListAsync();
foreach (var order in orders)
{
    var customer = await db.Customers.FindAsync(order.CustomerId);
}
```

**(S)** `AsNoTracking` missing on read-only query
```csharp
var users = await db.Users
    .Where(u => u.IsActive)
    .ToListAsync();
return Ok(users.Select(u => new UserDto(u.Id, u.Name)));
```

**(S)** Non-sargable predicate
```sql
SELECT *
FROM Orders
WHERE YEAR(OrderDate) = 2025;
```

**(S)** `LEFT JOIN` filtered in `WHERE`
```sql
SELECT c.Name, o.Id
FROM Customers c
LEFT JOIN Orders o ON o.CustomerId = c.Id
WHERE o.Status = 'Open';
```

**(S)** `NOT IN` with nullable subquery
```sql
SELECT *
FROM Customers
WHERE Id NOT IN (SELECT CustomerId FROM Orders);
```

**(S)** Pagination without deterministic order
```sql
SELECT *
FROM Orders
ORDER BY OrderDate
OFFSET 100 ROWS FETCH NEXT 20 ROWS ONLY;
```

**(S)** Update without transaction or filter check
```sql
UPDATE Accounts
SET Balance = Balance - 100
WHERE AccountId = @id;
```

**(S)** Recursive CTE without cycle guard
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

**(S)** Implicit conversion in predicate
```sql
SELECT *
FROM Users
WHERE NationalId = 123456789; -- NationalId is VARCHAR(20)
```

**(S)** `COUNT(column)` where `COUNT(*)` intended
```sql
SELECT COUNT(ManagerId) AS EmployeeCount
FROM Employees;
```

**(S)** Missing concurrency token
```csharp
var product = await db.Products.FindAsync(id);
product.Stock -= quantity;
await db.SaveChangesAsync();
```

**(S)** Retry without idempotency
```csharp
for (int i = 0; i < 3; i++)
{
    try { return await api.PostAsJsonAsync("/orders", request); }
    catch { /* retry */ }
}
```

---

## 56. Real-World Scenario Scripts

**S43. The Slow Report**
A monthly report now takes hours and blocks other queries.
- How would you capture the plan and baseline?
- What indexes or rewrites would you try?
- How would you isolate reporting from OLTP?

**S44. The Deadlock Outage**
A deployment introduces intermittent deadlocks during checkout.
- How would you collect deadlock graphs?
- What access-order or transaction-scope changes would you make?
- How would you test the fix?

**S45. The Migration With No Downtime**
You must add a non-null column to a very large table with zero downtime.
- What is your expand-and-contract sequence?
- How do you backfill and validate?
- What is your rollback plan?

**S46. The Missing Index**
Users complain that a search page is slow.
- How would you find the query?
- How would you prove an index helps?
- How would you measure write impact?

**S47. The Stale Read Replica**
A user updates their profile, then immediately sees old data.
- How would you route reads or use read-after-write tokens?
- What consistency trade-off would you explain?

**S48. The Runaway Transaction**
A batch job opens a transaction and waits for user input.
- How would you detect it?
- How would you redesign the workflow?
- What guardrails would prevent recurrence?

**S49. The Tenant Data Leak**
A multi-tenant query returns another tenant's rows.
- How would you investigate the predicate, index, and security layer?
- How would you enforce tenant isolation?

**S50. The Archive Project**
A transactional table has years of data and slow queries.
- How would you decide what to archive?
- How would you validate archival and retention?
- How would you keep reporting working?

**S51. The Plan Regression**
After a database upgrade, a critical query uses a worse plan.
- How would you compare old and new plans?
- What statistics, hints, or query rewrites would you consider?
- How would you prevent future regressions?

**S52. The Connection Pool Exhaustion**
The application occasionally cannot connect to the database.
- How would you distinguish pool exhaustion from database max sessions?
- What would you inspect in the app and database?
- How would you fix it?

**S53. The Bulk Import**
A nightly bulk import grows the transaction log and times out.
- How would you batch it?
- What logging and recovery model considerations apply?
- How would you validate loaded data?

**S54. The Sensitive Data Audit**
Auditors require proof of who changed financial records.
- What auditing would you add?
- How would you protect audit data?
- How would you query it efficiently?

**S55. The Cross-Service Report**
A report needs data from five services with separate databases.
- How would you avoid direct cross-database joins?
- Would you use CDC, events, a warehouse, or read models?
- How would you handle eventual consistency?

**S56. The Legacy Stored Procedure**
A critical stored procedure has no documentation and many branches.
- How would you characterize its behavior?
- How would you refactor it safely?
- What tests would you write?

**S57. The Global Failover**
A region fails and traffic must move to another region.
- What is the database failover sequence?
- How do you handle replication lag and data loss?
- How do you verify recovery?

**S58. The Query Store Investigation**
Performance degraded gradually over weeks.
- How would you use query store or historical plan data?
- What regressions would you look for?
- How would you prioritize fixes?

**S59. The Index Cleanup**
A table has twenty indexes and writes are slow.
- How would you identify unused and redundant indexes?
- What evidence would justify removal?
- How would you roll back if needed?

**S60. The Data Deletion Request**
A customer requests deletion under privacy law.
- What systems contain their data?
- What can be deleted, anonymized, or retained?
- How would you prove completion?

---