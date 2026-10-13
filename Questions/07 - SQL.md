# SQL & Relational Databases — Interview Question Bank

**Purpose:** A curated, interview-ready question bank covering SQL, relational modeling, transactions, indexing, query tuning, and production database engineering for software engineers, senior engineers, technical leads, and software architects. Questions are organized by topic, progress from fundamentals to architect-level reasoning, and include realistic scenario-based questions with structured follow-ups. Main questions are independently understandable; follow-ups explore depth, trade-offs, failure modes, and production implications.

**How to use:** Levels indicate the depth of reasoning expected — [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Questions marked **(Scenario)** describe a realistic engineering situation. Questions marked **(Code)** include a snippet to read and critique. Short alternatives are optional, more conversational ways to open the same topic.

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

**Q1.1 [J]** In relational terms, what is a relation, a tuple, and an attribute?

**Q1.2 [J]** What is cardinality in a relational table, and how does it differ from degree?

**Q1.3 [J]** What is a Boolean predicate, and how does SQL use predicates in `WHERE` and `ON`?

**Q1.4 [J]** What basic data types exist in a relational database, and when would you choose integer, decimal, string, date, or Boolean?

**Q1.5 [M]** Why is `DECIMAL` often preferred over `FLOAT` for money?

- **Q1.5.1:** What kinds of errors can floating-point types introduce into financial calculations?

**Q1.6 [M]** What is a database connection, a command, and a parameter?

**Q1.7 [M]** Why should application queries use parameters instead of string concatenation?

- **Q1.7.1:** How does parameterization affect plan reuse?

**Q1.8 [M]** What does an asynchronous database call do in C#, and which resources does it avoid blocking?

**Q1.9 [S]** How does a connection pool interact with database sessions, and what happens when the pool is exhausted?

---

## 2. Relational Fundamentals & Keys

**Q2.1 [J]** What is a table, a row, and a column?

**Q2.2 [J]** What is a schema, and why separate objects into schemas?

**Q2.3 [J]** What is a primary key, and can it contain `NULL`?

**Q2.4 [J]** What is a foreign key, and what does it enforce?

**Q2.5 [M]** What is a candidate key, and how does it relate to a primary key?

**Q2.6 [M]** What is a composite key, and when would you use one?

**Q2.7 [M]** What is an alternate key, and how is it usually enforced?

**Q2.8 [M]** What is referential integrity, and what actions can a foreign key take on delete or update?

**Q2.9 [S]** What is the difference between a natural key and a surrogate key, and what are the trade-offs?

- **Q2.9.1:** How does each choice affect join stability over time?

**Q2.10 [S]** Can a foreign key reference a non-primary unique key, and what rules must hold?

**Q2.11 [S]** What happens when a foreign key column is nullable, and how does that affect relationship semantics?

---

## 3. SQL Statement Categories

**Q3.1 [J]** What is `SELECT` used for, and what are `INSERT`, `UPDATE`, and `DELETE` used for?

**Q3.2 [J]** What are `CREATE`, `ALTER`, `DROP`, and `TRUNCATE` used for?

**Q3.3 [M]** What is the difference between DDL and DML, and which is transactional in common databases?

**Q3.4 [M]** What is DCL, and what do `GRANT` and `REVOKE` do?

**Q3.5 [M]** What is TCL, and what do `COMMIT` and `ROLLBACK` do?

**Q3.6 [S]** Why can `TRUNCATE` behave differently from `DELETE` in logging, triggers, and rollback?

- **Q3.6.1:** When would this behavioral difference matter in production?

---

## 4. SELECT Fundamentals

**Q4.1 [J]** How do you select specific columns, and why avoid `SELECT *` in application code?

**Q4.2 [J]** What is a column alias, and what is a table alias?

**Q4.3 [M]** How do you write a calculated column, and what naming rules apply to aliases?

**Q4.4 [M]** What does `DISTINCT` do, and how does it affect performance?

**Q4.5 [S]** When does `DISTINCT` hide a join or grain problem, and how would you find the real duplication source?

**Q4.6 [S]** What is a deterministic projection, and why does it matter for reporting?

**Q4.7 [M]** What is the difference between an expression in `SELECT` and a stored computed column?

- **Q4.7.1:** When would you use each?

---

## 5. Filtering, NULL & Three-Valued Logic

**Q5.1 [J]** What does `WHERE` do, and what comparison and logical operators are available?

**Q5.2 [J]** What do `IN`, `BETWEEN`, and `LIKE` do?

**Q5.3 [M]** What is `NULL`, and how does it differ from zero or an empty string?

**Q5.4 [M]** What is three-valued logic, and how does it affect `WHERE`, `ON`, and `CHECK`?

**Q5.5 [S]** Why does `NULL = NULL` not return true, and how should you compare nullable values?

**Q5.6 [S] (Scenario)** A query using `NOT IN` against a subquery that contains a `NULL` returns no rows.

- **Q5.6.1:** What alternatives are safer, and how does `NOT EXISTS` change the result?

**Q5.7 [S]** How does `NULL` affect `COUNT`, `SUM`, and `AVG`?

- **Q5.7.1:** What is the difference between `COUNT(*)` and `COUNT(column)`?

**Q5.8 [S]** What does `IS NULL` do that `= NULL` cannot?

**Q5.9 [S]** How do `AND` and `OR` behave with `NULL`, and can you give a predicate that surprises developers?

---

## 6. Sorting, Limiting & Pagination

**Q6.1 [J]** What does `ORDER BY` do?

**Q6.2 [M]** Why is ordering without a unique tie-breaker non-deterministic?

- **Q6.2.1:** What production bug can that cause?

**Q6.3 [M]** How do you limit rows, and how does that differ across SQL dialects?

**Q6.4 [S]** What is offset pagination, and what are its performance and correctness problems?

**Q6.5 [S]** What is keyset pagination, and when is it better than offset pagination?

**Q6.6 [S] (Scenario)** A pagination endpoint skips or repeats rows while new records are inserted.

- **Q6.6.1:** How would you make the pagination stable, and what cursor columns would you choose?

**Q6.7 [S]** How does `ORDER BY` interact with indexes, and when can an index avoid a sort?

---

## 7. Aggregates & Grouping

**Q7.1 [J]** What do `COUNT`, `SUM`, `AVG`, `MIN`, and `MAX` do?

**Q7.2 [J]** What does `GROUP BY` do?

**Q7.3 [M]** What does `HAVING` do, and how does it differ from `WHERE`?

**Q7.4 [M]** What is the difference between `COUNT(*)` and `COUNT(column)`?

**Q7.5 [M]** Can you select a non-aggregated column that is not in `GROUP BY`?

- **Q7.5.1:** What rules apply?

**Q7.6 [S] (Scenario)** After joining a parent table to a child table, a total is incorrect because aggregation happened at the wrong grain.

- **Q7.6.1:** How would you aggregate at the correct grain, and what patterns help (pre-aggregation, window functions)?

**Q7.7 [S]** How would you calculate a percentage of total in one query, using a window function or subquery?

**Q7.8 [S]** What is conditional aggregation using `FILTER` or a `CASE` inside the aggregate, and when is it useful?

**Q7.9 [S]** Why can `AVG` on integers surprise you, and how would you force decimal division?

---

## 8. Joins

**Q8.1 [J]** What is an `INNER JOIN`, a `LEFT JOIN`, and a `RIGHT JOIN`?

**Q8.2 [M]** What is a `FULL OUTER JOIN`, and what is a `CROSS JOIN`?

- **Q8.2.1:** When is a `CROSS JOIN` useful?

**Q8.3 [M]** What is a self join, and when would you use one?

**Q8.4 [M]** What is a join condition, and what happens if you omit it?

**Q8.5 [S] (Scenario)** A join returns duplicate customers even though customer IDs are unique.

- **Q8.5.1:** How would you identify the relationship causing row multiplication?
- **Q8.5.2:** What query would prove the true grain of each side of the join?

**Q8.6 [S]** What is the difference between filtering in `ON` and filtering in `WHERE` for an outer join?

- **Q8.6.1:** Give an example where the result changes.

**Q8.7 [S] (Scenario)** A `LEFT JOIN` unexpectedly returns fewer rows after a filter is added to `WHERE`.

- **Q8.7.1:** Why does this happen, and where should the predicate move?

**Q8.8 [S]** What is an accidental Cartesian product, and how would you recognize one in a plan or row count?

**Q8.9 [S]** How would you join a table to only its latest child row per parent, and what patterns are safe?

**Q8.10 [S]** What is a semi-join, and how is it expressed with `EXISTS`?

- **Q8.10.1:** What is an anti-join, and how is it expressed with `NOT EXISTS`?

---

## 9. Subqueries & Set Operations

**Q9.1 [J]** What is a subquery?

**Q9.2 [M]** What is a scalar subquery, and what must it return?

**Q9.3 [M]** What is a multi-row subquery, and how can it be used with `IN` or `ANY`?

**Q9.4 [S]** What is a correlated subquery, and how does it differ from a non-correlated subquery?

**Q9.5 [S]** When can a correlated subquery be rewritten as a join, and what are the trade-offs?

**Q9.6 [S]** How does `EXISTS` differ from `IN`, and which is safer with `NULL`?

- **Q9.6.1:** How does `NOT EXISTS` differ from `NOT IN`, and which better handles nullable columns?

**Q9.7 [S] (Scenario)** A scalar subquery returns more than one row.

- **Q9.7.1:** How would you fix it without hiding the underlying data problem?

**Q9.8 [J]** What does `UNION` do, and what does `UNION ALL` do?

- **Q9.8.1:** Which is usually faster, and why?

**Q9.9 [M]** What do `INTERSECT` and `EXCEPT` do?

**Q9.10 [S]** How do set operations treat duplicates and `NULL`, and how does that affect correctness?

**Q9.11 [S]** When would `UNION ALL` plus aggregation beat `UNION`?

**Q9.12 [S]** How do column order, count, and data types affect set operations, and what errors can occur?

---

## 10. Logical Query Processing Order

**Q10.1 [M]** What is the logical processing order of a `SELECT` query?

- **Q10.1.1:** Why does it matter if the database may optimize differently?

**Q10.2 [M]** Why can you not use a `SELECT` alias in `WHERE` in many databases, and where can you use it?

**Q10.3 [S]** Why does `HAVING` run after `GROUP BY`, and what errors appear if you confuse it with `WHERE`?

**Q10.4 [S]** Why does `ORDER BY` normally run after `DISTINCT`, and how can that affect results?

**Q10.5 [S]** How does row limiting fit into logical processing?

**Q10.6 [S]** How does this order explain why a `LEFT JOIN` filter in `WHERE` can remove null-extended rows?

**Q10.7 [L] (Scenario)** You need to debug a complex report query. How would you use the logical query order to reason about which step is producing the wrong result?

---

## 11. Data Modification

**Q11.1 [J]** How do you insert, update, and delete a row?

**Q11.2 [M]** What is the difference between `DELETE` and `TRUNCATE`?

- **Q11.2.1:** Which can be rolled back, and which fires triggers?

**Q11.3 [M]** Why should you run a `SELECT` with the same `WHERE` before an `UPDATE` or `DELETE`?

**Q11.4 [S] (Scenario)** A nightly cleanup must delete millions of rows, but a single large delete blocks production traffic and grows the transaction log.

- **Q11.4.1:** How would you batch the delete safely?
- **Q11.4.2:** What would you monitor during the process?

**Q11.5 [S]** What is an upsert, and what race condition can it create?

**Q11.6 [S]** How do `MERGE` statements behave under concurrency, and what alternatives are safer in some databases?

**Q11.7 [S]** What is an idempotent write, and why does it matter for retries?

**Q11.8 [S]** How would you update only the top N rows deterministically?

- **Q11.8.1:** What ordering and locking concerns exist?

---

## 12. Schema Objects

**Q12.1 [J]** What is a table, and what is a view?

- **Q12.1.1:** How does a view differ from a table?

**Q12.2 [M]** What is an index, and why not index every column?

**Q12.3 [M]** What is a sequence, and what is an identity column?

**Q12.4 [S]** What is a materialized view, and how does it differ from a normal view?

**Q12.5 [S]** What is a synonym or alias object, and when is it useful?

**Q12.6 [S]** When would you use a view for abstraction, and when does a view hurt performance?

---

## 13. Common Table Expressions

**Q13.1 [M]** What is a CTE, and how does it differ from a subquery?

**Q13.2 [M]** When does a CTE improve readability, and when does it not improve performance?

**Q13.3 [S]** What is a recursive CTE, and what are the anchor and recursive members?

**Q13.4 [S] (Scenario)** A recursive CTE never terminates for malformed hierarchy data.

- **Q13.4.1:** How would you detect cycles and protect the query?
- **Q13.4.2:** What depth or path guard would you add?

**Q13.5 [S]** How do recursive CTEs behave with large hierarchies, and what performance risks exist?

**Q13.6 [S]** What are the trade-offs between a CTE and a temporary table?

**Q13.7 [S]** Can a CTE be referenced multiple times efficiently, and how does materialization differ across databases?

---

## 14. Window Functions

**Q14.1 [M]** What is a window function, and how does it differ from `GROUP BY`?

**Q14.2 [M]** What do `OVER`, `PARTITION BY`, and window ordering do?

**Q14.3 [S]** What is the difference between `ROW_NUMBER`, `RANK`, and `DENSE_RANK`?

- **Q14.3.1:** Give a case where each is the correct choice.

**Q14.4 [S]** What do `LAG` and `LEAD` do, and how would you calculate change from the previous row?

**Q14.5 [S]** How do you calculate a running total, and what frame clause do you need?

**Q14.6 [S]** What is a moving aggregate, and how does the frame affect results?

**Q14.7 [S] (Scenario)** You need the top row per group. How would you compare `ROW_NUMBER`, `APPLY`, and correlated subquery approaches?

**Q14.8 [S]** Why can window functions not always appear in `WHERE`, and how would you filter on a window result?

**Q14.9 [S]** How do window functions interact with indexes and sorting, and when can they cause a large sort?

---

## 15. Conditional, NULL, Date, String & Type Operations

**Q15.1 [M]** What does `CASE` do, and how can it implement conditional aggregation?

**Q15.2 [M]** What does `COALESCE` do, and how does it differ from `ISNULL` or `IFNULL`?

**Q15.3 [M]** What does `NULLIF` do, and what is a practical use case?

**Q15.4 [S]** What is null propagation, and how does it affect expressions and joins?

**Q15.5 [S] (Scenario)** A date filter misses records near midnight or at the end of a month.

- **Q15.5.1:** How would you define safe inclusive and exclusive boundaries?
- **Q15.5.2:** Why is `BETWEEN` risky with datetime values, and what data types matter?

**Q15.6 [S]** How do string collations affect comparison, sorting, and `LIKE`?

**Q15.7 [S]** What are the risks of implicit conversion, and how can it make an index unusable?

**Q15.8 [S]** How would you explicitly convert a value, and what happens if conversion fails?

**Q15.9 [S]** How would you handle time zones in stored timestamps, and what data type choices matter?

---

## 16. Relational Schema Design & Normalization

**Q16.1 [M]** What is normalization, and why is it useful?

**Q16.2 [M]** What is first normal form, and what violates it?

**Q16.3 [M]** What is second normal form, and what partial dependency does it remove?

**Q16.4 [M]** What is third normal form, and what transitive dependency does it remove?

**Q16.5 [S]** When is denormalization appropriate, and what consistency risks does it introduce?

**Q16.6 [S]** What is a natural key versus a surrogate key, and how do they affect joins and stability?

**Q16.7 [S]** How do you model one-to-many and many-to-many relationships?

**Q16.8 [S]** What is a unique constraint, and how does it differ from a primary key?

**Q16.9 [S]** What is a check constraint, and when would you use one instead of application validation?

**Q16.10 [S] (Scenario)** A new feature needs to store flexible user-defined attributes.

- **Q16.10.1:** How would you compare normalized tables, JSON columns, and entity-attribute-value models?
- **Q16.10.2:** What query and validation requirements drive the decision?

**Q16.11 [L]** How do you balance normalization, query performance, and maintainability, and what evidence would justify denormalization?

---

## 17. Transactions & Isolation

**Q17.1 [M]** What is a transaction, and what are ACID properties?

- **Q17.1.1:** Give an example of each property.

**Q17.2 [M]** What do `BEGIN`, `COMMIT`, and `ROLLBACK` do?

**Q17.3 [S]** What is a transaction boundary, and why should it not include remote API calls?

**Q17.4 [S]** What are the standard isolation levels, and how do they differ?

**Q17.5 [S]** What is a dirty read, a non-repeatable read, and a phantom read?

- **Q17.5.1:** Which isolation level prevents each anomaly, and what trade-offs appear?

**Q17.6 [S]** What is snapshot isolation, and how does it differ from serializable?

**Q17.7 [S]** What is MVCC, and how does it affect readers and writers?

**Q17.8 [S] (Scenario)** A long-running transaction blocks others and prevents log truncation.

- **Q17.8.1:** How would you find its owner?
- **Q17.8.2:** How would you correct the workflow that produced it?

**Q17.9 [L] (Scenario)** How would you choose an isolation level for a high-throughput order system, and what risks remain at the level you choose?

---

## 18. Index Fundamentals & Advanced Index Design

**Q18.1 [M]** What is a B-tree index, and why is it good for range queries?

**Q18.2 [M]** What is a clustered index, and how does it differ from a nonclustered index?

**Q18.3 [M]** What is a composite index, and why does column order matter?

**Q18.4 [S]** What is a covering index, and what are included columns?

**Q18.5 [S]** What is index selectivity, and when is an index unlikely to help?

**Q18.6 [S]** What is the read benefit versus write cost of an index, and how would you decide whether to keep one?

**Q18.7 [S]** How does an index support `ORDER BY`, and when can it avoid a sort?

**Q18.8 [S]** Why can a function on an indexed column prevent index use, and how would you rewrite the predicate?

**Q18.9 [S]** What is a filtered or partial index, and when is it useful?

**Q18.10 [S]** What is an index seek versus a scan, and why is a scan not always bad?

**Q18.11 [S]** What is a key lookup, and how would a covering index remove it?

**Q18.12 [S]** What is an index intersection, and when can the optimizer use one?

**Q18.13 [S]** What is a redundant index, and how would you identify one?

**Q18.14 [S]** What is an unused index, and why can removing it be risky?

**Q18.15 [S]** How do statistics maintenance and index maintenance differ, and what operations cause fragmentation?

**Q18.16 [S]** How would you design an index for sorting and grouping, and what column order would you choose?

**Q18.17 [S]** How do included columns change covering behavior, and what are the size trade-offs?

**Q18.18 [S] (Scenario)** A multi-tenant table is frequently queried by tenant and then by status.

- **Q18.18.1:** How would you design indexes for this access pattern, and why should the tenant key usually lead?

**Q18.19 [L] (Scenario)** A table has twenty indexes and writes are slow.

- **Q18.19.1:** How would you identify unused and redundant indexes?
- **Q18.19.2:** What evidence would justify removal, and how would you roll back if needed?

---

## 19. Query Efficiency & Advanced Query Tuning

**Q19.1 [M]** What does sargable mean, and what is an example of a non-sargable predicate?

**Q19.2 [M]** Why select only required columns, and how does that affect covering indexes and network cost?

**Q19.3 [S]** Why can unnecessary `DISTINCT` hurt performance, and how would you remove it safely?

**Q19.4 [S]** How do `EXISTS`, `IN`, and joins compare, and when does the optimizer treat them similarly?

**Q19.5 [S]** What is offset versus keyset pagination, and which scales better?

**Q19.6 [S]** What is the N+1 query problem, and how would you detect and fix it in an ORM?

**Q19.7 [S]** What is a correlated subquery performance risk, and how would you rewrite it?

**Q19.8 [S] (Scenario)** A query was fast yesterday but now performs a full scan and times out.

- **Q19.8.1:** Which plan, statistics, parameter, and data-distribution changes would you inspect?
- **Q19.8.2:** What would you compare first?

**Q19.9 [S] (Scenario)** An index exists on a filtered column, but the optimizer does not use it.

- **Q19.9.1:** How would you check sargability, data types, selectivity, and covering needs?
- **Q19.9.2:** What rewrite would you try?

**Q19.10 [S] (Scenario)** A query is fast with one parameter but slow with another.

- **Q19.10.1:** How would you diagnose a parameter-sensitive plan, and what mitigations exist (`OPTION (RECOMPILE)`, `OPTIMIZE FOR`, plan guides)?

**Q19.11 [S]** How would you write an optional-filter query, and what patterns avoid bad plans?

**Q19.12 [S]** How do `OR` predicates affect plans, and what alternatives exist?

**Q19.13 [S]** What execution statistics matter most — CPU, elapsed time, logical reads, physical reads, or returned rows?

**Q19.14 [S]** How would you tune a query that spills to tempdb, and what would you change first?

**Q19.15 [S]** How would you tune a query that is CPU-bound, and what plan operators would you inspect?

**Q19.16 [S]** How would you tune a query that is I/O-bound, and what index or partitioning changes would you consider?

**Q19.17 [L]** How would you prioritize query tuning across a production workload, and what data would you collect?

- **Q19.17.1:** What is a workload baseline, and why is it necessary?

**Q19.18 [L]** How would you set query-review standards for a team, and what automated checks would you use?

---

## 20. Views, Stored Procedures, Functions & Triggers

**Q20.1 [M]** What is a view, and what abstraction does it provide?

**Q20.2 [M]** What is a stored procedure, and what are its benefits and drawbacks?

**Q20.3 [S]** What is a user-defined function, and why can scalar UDFs hurt performance?

**Q20.4 [S]** What is a table-valued function, and how does it differ from a view?

**Q20.5 [S]** What is a trigger, and why are triggers often avoided for business logic?

- **Q20.5.1:** How can triggers cause hidden behavior during deployments or bulk operations?

**Q20.6 [S] (Scenario)** A production change is suspected to be caused by a trigger.

- **Q20.6.1:** What would you inspect to confirm the trigger is responsible?

**Q20.7 [L] (Scenario)** A team wants to move business logic into stored procedures in the database.

- **Q20.7.1:** When would you allow that, and what governance would you require?

---

## 21. Safe Application Access & Database Security

**Q21.1 [M]** What is SQL injection, and how do parameterized queries prevent it?

**Q21.2 [S]** Why can dynamic SQL still be dangerous inside a stored procedure, and how would you make it safe?

**Q21.3 [S]** What is least privilege for a database user, and how would you apply it to an application account?

**Q21.4 [M]** What is connection pooling, and why does it matter?

**Q21.5 [S]** What are command timeouts and cancellation, and how should an application handle them?

**Q21.6 [S]** Who should own a transaction — application, ORM, or database procedure — and why does ownership matter?

**Q21.7 [S]** What is row-level security, and when would you use it?

**Q21.8 [S]** What is data masking, and how does it differ from encryption?

**Q21.9 [S]** What is encryption in transit and at rest, and what threats does each address?

**Q21.10 [S] (Scenario)** A compliance audit requires proof of who changed financial records.

- **Q21.10.1:** What auditing would you add, how would you protect audit data, and how would you query it efficiently?

**Q21.11 [S] (Scenario)** A contractor needs read access to only one tenant's data.

- **Q21.11.1:** How would you implement that securely?

**Q21.12 [L]** How would you define secure database access standards for a platform?

---

## 22. SQL with .NET / EF Core

**Q22.1 [M]** How does ADO.NET execute a query, and what are `DbCommand` and `DbDataReader`?

**Q22.2 [M]** Why must connections and readers be disposed, and what happens if they are not?

**Q22.3 [M]** How do parameter types and sizes affect query plans, and why can `NVARCHAR(MAX)` be a problem?

**Q22.4 [S]** How do asynchronous database calls work in .NET, and what does cancellation do?

**Q22.5 [S]** What is EF Core generated SQL, and how would you inspect it?

**Q22.6 [S]** What is the difference between tracking and no-tracking queries, and when should you use `AsNoTracking`?

**Q22.7 [S]** Why are projections often better than loading full entities for reads?

**Q22.8 [S]** What is eager loading, and how does it differ from lazy loading and explicit loading?

**Q22.9 [S] (Scenario)** An EF Core query produces N+1 database calls.

- **Q22.9.1:** How would you detect the problem?
- **Q22.9.2:** How would you fix it, and how would you prevent regression?

**Q22.10 [S]** When would you choose EF Core, Dapper, or raw ADO.NET, and what are the trade-offs?

**Q22.11 [S]** How do EF Core retries interact with explicit transactions, and what execution-strategy issues can occur?

**Q22.12 [S]** How would you design repositories without creating a generic table wrapper?

**Q22.13 [L]** How would you prevent ORM abstractions from hiding bad database behavior?

**Q22.14 [A] (Scenario)** How would you decide between EF Core, Dapper, ADO.NET, and stored procedures at platform level?

---

## 23. Execution Plans & Query Optimizer Inputs

**Q23.1 [S]** What is an execution plan, and what is the difference between estimated and actual plans?

**Q23.2 [S]** What is an index seek, and what is an index scan?

**Q23.3 [S]** What is a key lookup, and how would you remove it?

**Q23.4 [S]** How do nested-loop, hash, and merge joins differ, and when does each make sense?

**Q23.5 [S]** What is a sort operator, and what is an aggregate operator?

**Q23.6 [S]** Why do estimated and actual row counts differ, and what does that indicate?

**Q23.7 [S]** What is a memory grant, and what is a spill?

**Q23.8 [S]** How would you read a plan from right to left or inside out, and what operators would you inspect first?

**Q23.9 [S] (Scenario)** A query suddenly does a full scan and times out.

- **Q23.9.1:** Which plan changes would you compare?

**Q23.10 [S]** What are statistics, and why do they matter to the optimizer?

**Q23.11 [S]** What is cardinality estimation, and how does it affect join order and memory grants?

**Q23.12 [S]** What is predicate selectivity, and how does it influence index choice?

**Q23.13 [S]** What is join order, and why can the optimizer choose a surprising order?

**Q23.14 [S]** What is parameter sniffing in SQL Server, and how would you mitigate it?

**Q23.15 [S]** What is plan caching, and what is recompilation?

- **Q23.15.1:** What are the trade-offs between cached plans and recompilation?

**Q23.16 [S]** How do data distribution changes cause plan regressions, and what would you monitor?

**Q23.17 [L] (Scenario)** After a database upgrade, a critical query uses a worse plan.

- **Q23.17.1:** How would you compare old and new plans?
- **Q23.17.2:** What statistics, hints, or query rewrites would you consider?
- **Q23.17.3:** How would you prevent future regressions?

**Q23.18 [L]** How would you teach plan reading to a team without over-indexing on one database vendor?

---

## 24. Concurrency Control & Reliable Data Modification

**Q24.1 [S]** What is a lock, and what is lock compatibility?

**Q24.2 [S]** What is lock escalation, and why can it cause blocking?

**Q24.3 [S]** What is blocking, and what is deadlocking?

**Q24.4 [S]** How does deadlock detection choose a victim, and how would you read a deadlock graph?

**Q24.5 [S]** What is MVCC, and how does it reduce reader-writer blocking?

**Q24.6 [S]** What is snapshot isolation, and what update conflicts can occur?

**Q24.7 [S]** What is optimistic concurrency, and what is pessimistic concurrency?

**Q24.8 [S]** How do row-version concurrency tokens work, and how would you implement one in .NET?

**Q24.9 [S] (Scenario)** Two users edit the same row and one silently overwrites the other.

- **Q24.9.1:** How would you prevent the lost update?
- **Q24.9.2:** What token or versioning strategy would you use?

**Q24.10 [S] (Scenario)** Two transactions deadlock intermittently.

- **Q24.10.1:** How would you read the deadlock graph and change access order, indexes, or transaction scope?
- **Q24.10.2:** What retry behavior is safe?

**Q24.11 [S]** What is an atomic conditional update, and how would you write one?

**Q24.12 [S]** What race condition exists in a naive upsert, and how can a unique constraint protect correctness?

**Q24.13 [S]** How do unique constraints act as concurrency protection?

**Q24.14 [S]** What retry behavior is safe after a deadlock, and what about serialization failure?

**Q24.15 [S]** What is an idempotent write, and how would you design one for payment or order creation?

**Q24.16 [S] (Scenario)** An application retries after a timeout but cannot tell whether the insert committed.

- **Q24.16.1:** How would you make the operation idempotent?
- **Q24.16.2:** What unique key or request ID would you use?

**Q24.17 [S] (Scenario)** An upsert occasionally creates duplicates under load.

- **Q24.17.1:** Which constraint and atomic operation should protect correctness?
- **Q24.17.2:** How would you handle a retry on unique violation?

**Q24.18 [S]** How would you make a multi-step write reliable without distributed transactions, and what patterns would you use?

**Q24.19 [S]** What is the transactional outbox pattern, and how does it solve database-plus-message consistency?

**Q24.20 [L]** How would you design a concurrency strategy for a high-contention inventory system?

**Q24.21 [L]** How would you review a critical write path for correctness under retries and concurrency?

---

## 25. Advanced Query Patterns

**Q25.1 [S]** How do you find the top row per group, and how do window functions, `APPLY`, and correlated subqueries compare?

**Q25.2 [S]** How do you solve gaps-and-islands problems, and what window functions help?

**Q25.3 [S]** How do you query hierarchical data, and what are recursive CTEs used for?

**Q25.4 [S]** How do you calculate running totals, and what frame clause is required?

**Q25.5 [S]** How do you de-duplicate rows safely, and what ordering and key choices matter?

**Q25.6 [S]** What is relational division, and how would you find customers who bought every product in a category?

**Q25.7 [S]** How would you find missing relationships between two tables, and what anti-join pattern would you use?

**Q25.8 [S]** How would you implement a slowly changing dimension, and what are Type 1 and Type 2 changes?

**Q25.9 [L]** How would you build a reusable query-pattern library for a team?

---

## 26. Partitioning & Large-Data Operations

**Q26.1 [S]** What is horizontal table partitioning, and what is a partition key?

**Q26.2 [S]** What is partition elimination, and how does it improve performance?

**Q26.3 [S]** How do partitioning and indexing interact, and what are aligned indexes?

**Q26.4 [S]** What are the operational trade-offs of partitioning, and what maintenance becomes easier or harder?

**Q26.5 [S]** When would partitioning not help, and what access patterns defeat it?

**Q26.6 [S]** How would you batch a large update or delete, and why avoid one huge transaction?

**Q26.7 [S]** What is bulk loading, and how does it differ from row-by-row insert?

**Q26.8 [S]** What causes transaction-log growth, and how would you control it?

**Q26.9 [S]** What are online schema and index operations, and what are their limitations?

**Q26.10 [S]** How would you archive old data safely, and what retention and verification steps are needed?

**Q26.11 [S] (Scenario)** A nightly bulk import grows the transaction log and times out.

- **Q26.11.1:** How would you batch it, and what logging and recovery-model considerations apply?
- **Q26.11.2:** How would you validate loaded data?

**Q26.12 [L] (Scenario)** How would you decide whether to partition a large table, and what evidence would you require?

**Q26.13 [L] (Scenario)** A delete of old data blocks production traffic and grows the log.

- **Q26.13.1:** How would you batch and schedule it safely, and how would you verify progress?

**Q26.14 [L]** How would you plan a multi-terabyte data migration with minimal downtime?

---

## 27. Production Troubleshooting & Workload Performance

**Q27.1 [S]** How do you identify a slow query, and what DMVs, logs, or query store would you use?

**Q27.2 [S]** How do you analyze a blocking chain, and what would you look for first?

**Q27.3 [S]** How do you read a deadlock graph, and what changes would you propose?

**Q27.4 [S]** How do you distinguish CPU versus I/O bottlenecks?

**Q27.5 [S]** What causes memory pressure and spills, and how would you reduce them?

**Q27.6 [S] (Scenario)** The application occasionally cannot connect to the database.

- **Q27.6.1:** How would you distinguish pool exhaustion from database max sessions?
- **Q27.6.2:** What would you inspect in the app and database?
- **Q27.6.3:** How would you fix it?

**Q27.7 [S]** How do long-running or abandoned transactions affect production, and how would you find and stop them safely?

**Q27.8 [S] (Scenario)** Application requests time out, but database queries appear fast.

- **Q27.8.1:** How would you investigate pooling, blocking, and client-side delays?
- **Q27.8.2:** What counters would you check?

**Q27.9 [S]** What do disk, log, and temporary-space pressure look like, and how would you respond?

**Q27.10 [S]** What is query-store or historical-plan analysis, and how does it help with regressions?

**Q27.11 [S]** What is a plan regression, and how would you detect and fix one?

**Q27.12 [S] (Scenario)** A new index improves one report but significantly slows writes.

- **Q27.12.1:** How would you decide whether to keep, change, or remove it?
- **Q27.12.2:** What workload evidence would you collect?

**Q27.13 [S] (Scenario)** A table and all its indexes no longer fit in memory.

- **Q27.13.1:** Which workload and index changes would you consider before scaling hardware?
- **Q27.13.2:** What would you archive?

**Q27.14 [L]** How would you run a production database incident review?

**Q27.15 [L]** How would you create a database performance review process?

**Q27.16 [A]** How would you align database performance engineering with service-level objectives?

---

## 28. Data-Model Evolution

**Q28.1 [S]** How do you make a backward-compatible schema change?

**Q28.2 [S]** What is expand-and-contract migration, and why is it used for zero downtime?

**Q28.3 [S]** How would you backfill a large table, and how would you verify correctness?

**Q28.4 [S]** What are dual-read and dual-write risks, and when would you use them?

**Q28.5 [S]** How would you sequence a zero-downtime deployment when old and new application versions must coexist?

**Q28.6 [S]** What destructive changes require special review, and how would you roll them back?

**Q28.7 [L] (Scenario)** You must add a non-null column to a very large table with zero downtime.

- **Q28.7.1:** What is your expand-and-contract sequence?
- **Q28.7.2:** How do you backfill and validate?
- **Q28.7.3:** What is your rollback plan?

**Q28.8 [L]** How would you govern schema migrations across many services?

**Q28.9 [A]** How would you migrate a legacy schema incrementally without a big-bang rewrite?

---

## 29. Availability, Recovery & Scaling

**Q29.1 [S]** What is a backup, and how do you validate a restore?

**Q29.2 [S]** What is point-in-time recovery?

**Q29.3 [S]** What is replication, and what is failover?

**Q29.4 [S]** What are read replicas, and what consistency issues do they introduce?

**Q29.5 [S]** What are RPO and RTO, and how do they drive backup and replication design?

**Q29.6 [S]** How would you test disaster recovery, and what would a realistic test include?

**Q29.7 [S] (Scenario)** A read replica serves stale data immediately after an account update.

- **Q29.7.1:** How would you meet read-after-write expectations?
- **Q29.7.2:** Would you route the read to primary, use a token, or change the UX?

**Q29.8 [S]** What is scale-up, and what are its limits?

**Q29.9 [S]** How do read replicas scale reads, and what about write scaling?

**Q29.10 [S]** How does caching help, and what invalidation problems arise?

**Q29.11 [S]** What is partitioning, and how does it differ from sharding?

**Q29.12 [S]** What are sharding trade-offs, and why avoid premature sharding?

**Q29.13 [S]** How would you prevent hot partitions, and how would you rebalance shards?

**Q29.14 [S] (Scenario)** A table approaches billions of rows.

- **Q29.14.1:** How would access patterns, retention, partitioning, and archival shape the design?
- **Q29.14.2:** What would you measure before partitioning?

**Q29.15 [S]** What is replication topology, and how does it affect failover?

**Q29.16 [S]** What is automatic failover, and what split-brain risks exist?

**Q29.17 [S]** What are multi-zone and multi-region deployments, and what consistency and latency trade-offs appear?

**Q29.18 [S]** What are SLOs and error budgets for a database, and how would you plan for a vendor or regional outage?

**Q29.19 [L]** What evidence would justify a sharding project, and which simpler options would you try first?

**Q29.20 [L]** How would you design backup independence from replication?

**Q29.21 [L]** How would you design a multi-region relational architecture?

**Q29.22 [A]** How would you turn a five-minute RPO and one-hour RTO into concrete architecture?

**Q29.23 [A]** How would you handle active-active relational writes across regions?

---

## 30. Data Consistency Across Systems

**Q30.1 [S]** What is a local database transaction, and what can it not cover?

**Q30.2 [S]** What is the transactional outbox pattern, and how does it prevent the database-commit-message-not-sent failure?

**Q30.3 [S]** What is change data capture, and how does it differ from polling?

**Q30.4 [S]** What is eventual consistency, and how would you explain it to a product owner?

**Q30.5 [S]** How would you reconcile and repair inconsistent data?

**Q30.6 [S] (Scenario)** The database commits an order, but the message announcing it is never published.

- **Q30.6.1:** How would the outbox pattern address the failure?
- **Q30.6.2:** How would you publish and clean up outbox rows?

**Q30.7 [S]** How do CDC and outbox differ, and when would you use each?

**Q30.8 [L] (Scenario)** A report needs data from five services with separate databases.

- **Q30.8.1:** How would you avoid direct cross-database joins?
- **Q30.8.2:** Would you use CDC, events, a warehouse, or read models?
- **Q30.8.3:** How would you handle eventual consistency?

**Q30.9 [L]** How would you design consistency between an OLTP database and a search index?

**Q30.10 [A]** How would you handle cross-service reporting without shared table access?

---

## 31. Multi-Tenant Data Design

**Q31.1 [S]** What are shared-schema, separate-schema, and separate-database tenancy models, and what are the trade-offs?

**Q31.2 [S]** How do tenant keys affect index design, and why should the tenant key often lead?

**Q31.3 [S]** What is a noisy-neighbor risk, and how would you isolate tenants?

**Q31.4 [S]** How would you enforce tenant-aware security?

**Q31.5 [S]** How would you handle a few very large tenants and many small ones?

**Q31.6 [S]** How would you move one tenant to another database?

**Q31.7 [S] (Scenario)** A multi-tenant query returns another tenant's rows.

- **Q31.7.1:** How would you investigate the predicate, index, and security layer?
- **Q31.7.2:** How would you enforce tenant isolation to prevent recurrence?

**Q31.8 [L] (Scenario)** Which tenancy model would you choose for a multi-tenant SaaS product, and what evidence would drive the decision?

**Q31.9 [A]** How would you design tenant isolation, operations, and billing together?

---

## 32. Data Lifecycle, Ownership & Governance

**Q32.1 [S]** What is data retention, and how would you enforce it?

**Q32.2 [S]** What is archival, and how does it differ from backup?

**Q32.3 [S]** What are privacy and deletion requirements, and how do they affect replicas, analytics, and backups?

**Q32.4 [S]** What is audit data, and how long should it be kept?

**Q32.5 [S]** What is data classification, and how does it affect storage and access?

**Q32.6 [S]** How would you reduce storage and backup cost?

**Q32.7 [S] (Scenario)** Privacy rules require deleting one customer's data across operational stores, replicas, analytics, and backups.

- **Q32.7.1:** How would you design the lifecycle?
- **Q32.7.2:** What can be deleted versus tombstoned?

**Q32.8 [S] (Scenario)** A customer requests deletion under privacy law.

- **Q32.8.1:** What systems contain their data?
- **Q32.8.2:** What can be deleted, anonymized, or retained, and how would you prove completion?

**Q32.9 [S]** What does application or bounded-context ownership mean for data?

**Q32.10 [S]** What are the trade-offs of database per service, and why avoid cross-service table access?

- **Q32.10.1:** What alternatives exist for cross-domain reporting?

**Q32.11 [S]** What is migration ownership, and what is a compatibility policy?

**Q32.12 [S]** How would you automate database change review, and what destructive changes require manual approval?

**Q32.13 [L] (Scenario)** A shared database prevents teams from deploying independently.

- **Q32.13.1:** How would you separate ownership without a big-bang migration?
- **Q32.13.2:** What contract and migration process would you introduce?

**Q32.14 [L]** How would you implement retention and deletion as automated processes?

**Q32.15 [L]** How would you govern schema contracts across many services?

---

## 33. Database Operability & Technology Choice

**Q33.1 [S]** What database metrics should be monitored, and what alert thresholds would you set?

**Q33.2 [S]** What are safe production diagnostics, and what commands would you avoid during peak load?

**Q33.3 [S]** What maintenance should be automated, and what belongs in an incident runbook?

**Q33.4 [S]** How would you plan an upgrade and compatibility test, and how would you monitor query regressions after deployment?

**Q33.5 [S]** How do you choose between relational, document, key-value, search, and analytical stores, and what access patterns drive the choice?

**Q33.6 [S]** What consistency requirements favor a relational database, and when do they favor another store?

**Q33.7 [S]** What is polyglot persistence, and what are its costs?

**Q33.8 [S]** Managed versus self-hosted database: what are the trade-offs?

**Q33.9 [S]** How do OLTP and OLAP workloads differ, and what is a data warehouse or lakehouse?

**Q33.10 [S]** What are ETL and ELT, and what are read models and materialized views?

**Q33.11 [L]** How would you make a database estate operable across teams?

**Q33.12 [L]** How would you standardize database choices across teams, and where would you allow exceptions?

**Q33.13 [A]** How would you design database operations for a regulated environment?

**Q33.14 [A]** How would you design a data architecture for operational and analytical workloads together?

---

## 34. Modernization Strategy

**Q34.1 [S]** How would you assess a legacy schema?

**Q34.2 [S]** What is incremental decomposition, and how does it reduce risk?

**Q34.3 [S]** How would you migrate and validate data, and what is a coexistence plan with a rollback path?

**Q34.4 [S]** When should you avoid rewriting a database?

**Q34.5 [S] (Scenario)** A critical stored procedure has no documentation and many branches.

- **Q34.5.1:** How would you characterize its behavior?
- **Q34.5.2:** How would you refactor it safely, and what tests would you write?

**Q34.6 [S] (Scenario)** A legacy database contains business logic in triggers and stored procedures.

- **Q34.6.1:** How would you modernize it without breaking behavior?
- **Q34.6.2:** What characterization tests would you write?

**Q34.7 [L]** How would you modernize a legacy database incrementally?

**Q34.8 [A]** How would you decide whether to re-platform, refactor, or replace a database?

---

## 35. Code Reading & Debugging

For each snippet: state what the code does, identify what is wrong or risky, and propose the fix.

**Q35.1 [S] (Code)** What is wrong with this query, and how would you fix it?

```csharp
var sql = "SELECT * FROM Users WHERE Email = '" + email + "'";
var cmd = new SqlCommand(sql, connection);
```

- **Q35.1.1:** What attack does this enable, and how would you restructure it?

**Q35.2 [S] (Code)** What is wrong with this write sequence?

```csharp
await repo.InsertOrderAsync(order);
await repo.InsertOrderLinesAsync(order.Lines);
await repo.InsertPaymentAsync(order.Payment);
```

- **Q35.2.1:** What would happen if the second call fails?

**Q35.3 [S] (Code)** What is wrong with this EF Core query pattern, and how would you fix it?

```csharp
var orders = await db.Orders.ToListAsync();
foreach (var order in orders)
{
    var customer = await db.Customers.FindAsync(order.CustomerId);
}
```

- **Q35.3.1:** How would you rewrite it to eliminate the N+1 problem?

**Q35.4 [S] (Code)** What is missing from this read-only query?

```csharp
var users = await db.Users
    .Where(u => u.IsActive)
    .ToListAsync();
return Ok(users.Select(u => new UserDto(u.Id, u.Name)));
```

- **Q35.4.1:** What is the performance impact of tracking entities that will not be modified?

**Q35.5 [S] (Code)** Why is this predicate non-sargable, and how would you rewrite it?

```sql
SELECT *
FROM Orders
WHERE YEAR(OrderDate) = 2025;
```

**Q35.6 [S] (Code)** What is wrong with this query, and how would you fix it?

```sql
SELECT c.Name, o.Id
FROM Customers c
LEFT JOIN Orders o ON o.CustomerId = c.Id
WHERE o.Status = 'Open';
```

- **Q35.6.1:** Where should the predicate move?

**Q35.7 [S] (Code)** What problem does this query have with nullable columns?

```sql
SELECT *
FROM Customers
WHERE Id NOT IN (SELECT CustomerId FROM Orders);
```

- **Q35.7.1:** What alternative is safer?

**Q35.8 [S] (Code)** What is wrong with this pagination query?

```sql
SELECT *
FROM Orders
ORDER BY OrderDate
OFFSET 100 ROWS FETCH NEXT 20 ROWS ONLY;
```

- **Q35.8.1:** What tie-breaker would make the ordering deterministic?
- **Q35.8.2:** What alternative handles concurrent inserts more robustly?

**Q35.9 [S] (Code)** What is wrong with this update, and how would you fix it?

```sql
UPDATE Accounts
SET Balance = Balance - 100
WHERE AccountId = @id;
```

- **Q35.9.1:** What checks or guards would you add?

**Q35.10 [S] (Code)** What is missing from this recursive CTE?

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

- **Q35.10.1:** What could go wrong with malformed hierarchy data?
- **Q35.10.2:** What guard would you add?

**Q35.11 [S] (Code)** Why is this predicate likely to prevent index use?

```sql
SELECT *
FROM Users
WHERE NationalId = 123456789; -- NationalId is VARCHAR(20)
```

- **Q35.11.1:** How would you fix the mismatch?

**Q35.12 [S] (Code)** What does this query actually return, and why might it differ from intent?

```sql
SELECT COUNT(ManagerId) AS EmployeeCount
FROM Employees;
```

- **Q35.12.1:** What is the correct formulation when the intent is to count all rows?

**Q35.13 [S] (Code)** What concurrency problem does this code have?

```csharp
var product = await db.Products.FindAsync(id);
product.Stock -= quantity;
await db.SaveChangesAsync();
```

- **Q35.13.1:** How would you add optimistic concurrency protection?

**Q35.14 [S] (Code)** What is wrong with this retry pattern?

```csharp
for (int i = 0; i < 3; i++)
{
    try { return await api.PostAsJsonAsync("/orders", request); }
    catch { /* retry */ }
}
```

- **Q35.14.1:** What idempotency mechanism is missing?
- **Q35.14.2:** How would you distinguish retryable from non-retryable failures?

---

## 36. Scenario-Based Interviews

Long-form scenarios for a 20–40 minute interview conversation. Each opens with a realistic situation; follow-ups explore diagnosis, trade-offs, and prevention.

**Q36.1 [S] (Scenario)** A monthly report now takes hours and blocks other queries.

*Short alternative (optional):* "Tell me how you've handled a slow report that starts affecting production."

- **Q36.1.1:** How would you capture the plan and baseline?
- **Q36.1.2:** What indexes or rewrites would you try?
- **Q36.1.3:** How would you isolate reporting from OLTP?

**Q36.2 [S] (Scenario)** A deployment introduces intermittent deadlocks during checkout.

- **Q36.2.1:** How would you collect deadlock graphs?
- **Q36.2.2:** What access-order or transaction-scope changes would you make?
- **Q36.2.3:** How would you test the fix?

**Q36.3 [S] (Scenario)** You must add a non-null column to a very large table with zero downtime.

- **Q36.3.1:** What is your expand-and-contract sequence?
- **Q36.3.2:** How do you backfill and validate?
- **Q36.3.3:** What is your rollback plan?

**Q36.4 [S] (Scenario)** Users complain that a search page is slow.

- **Q36.4.1:** How would you find the query?
- **Q36.4.2:** How would you prove an index helps?
- **Q36.4.3:** How would you measure write impact?

**Q36.5 [S] (Scenario)** A user updates their profile, then immediately sees old data when reading from a replica.

- **Q36.5.1:** How would you route reads or use read-after-write tokens?
- **Q36.5.2:** What consistency trade-off would you explain to the product owner?

**Q36.6 [S] (Scenario)** A batch job opens a transaction and waits for user input.

- **Q36.6.1:** How would you detect it?
- **Q36.6.2:** How would you redesign the workflow?
- **Q36.6.3:** What guardrails would prevent recurrence?

**Q36.7 [S] (Scenario)** A multi-tenant query returns another tenant's rows.

- **Q36.7.1:** How would you investigate the predicate, index, and security layer?
- **Q36.7.2:** How would you enforce tenant isolation to prevent recurrence?

**Q36.8 [S] (Scenario)** A transactional table has years of data and slow queries, and the team wants to archive.

- **Q36.8.1:** How would you decide what to archive?
- **Q36.8.2:** How would you validate archival and retention?
- **Q36.8.3:** How would you keep reporting working?

**Q36.9 [S] (Scenario)** After a database upgrade, a critical query uses a worse plan.

- **Q36.9.1:** How would you compare old and new plans?
- **Q36.9.2:** What statistics, hints, or query rewrites would you consider?
- **Q36.9.3:** How would you prevent future regressions?

**Q36.10 [S] (Scenario)** The application occasionally cannot connect to the database.

- **Q36.10.1:** How would you distinguish pool exhaustion from database max sessions?
- **Q36.10.2:** What would you inspect in the app and database?
- **Q36.10.3:** How would you fix it?

**Q36.11 [S] (Scenario)** A nightly bulk import grows the transaction log and times out.

- **Q36.11.1:** How would you batch it, and what logging and recovery-model considerations apply?
- **Q36.11.2:** How would you validate loaded data?

**Q36.12 [S] (Scenario)** Auditors require proof of who changed financial records.

- **Q36.12.1:** What auditing would you add, how would you protect audit data, and how would you query it efficiently?

**Q36.13 [S] (Scenario)** A report needs data from five services with separate databases.

- **Q36.13.1:** How would you avoid direct cross-database joins?
- **Q36.13.2:** Would you use CDC, events, a warehouse, or read models?
- **Q36.13.3:** How would you handle eventual consistency?

**Q36.14 [S] (Scenario)** A critical stored procedure has no documentation and many branches.

- **Q36.14.1:** How would you characterize its behavior?
- **Q36.14.2:** How would you refactor it safely?
- **Q36.14.3:** What tests would you write?

**Q36.15 [S] (Scenario)** A region fails and traffic must move to another region.

- **Q36.15.1:** What is the database failover sequence?
- **Q36.15.2:** How do you handle replication lag and potential data loss?
- **Q36.15.3:** How do you verify recovery?

**Q36.16 [S] (Scenario)** Performance degraded gradually over weeks.

- **Q36.16.1:** How would you use query-store or historical-plan data?
- **Q36.16.2:** What regressions would you look for?
- **Q36.16.3:** How would you prioritize fixes?

**Q36.17 [S] (Scenario)** A table has twenty indexes and writes are slow.

- **Q36.17.1:** How would you identify unused and redundant indexes?
- **Q36.17.2:** What evidence would justify removal?
- **Q36.17.3:** How would you roll back if needed?

**Q36.18 [S] (Scenario)** A customer requests deletion under privacy law.

- **Q36.18.1:** What systems contain their data?
- **Q36.18.2:** What can be deleted, anonymized, or retained?
- **Q36.18.3:** How would you prove completion?

**Q36.19 [L] (Scenario)** A shared database prevents teams from deploying independently.

- **Q36.19.1:** How would you separate ownership without a big-bang migration?
- **Q36.19.2:** What contract and migration process would you introduce?

**Q36.20 [L] (Scenario)** You must migrate a schema with no downtime while old and new application versions run together.

- **Q36.20.1:** How would you sequence the schema changes?
- **Q36.20.2:** What expand-and-contract steps would you use?

**Q36.21 [L] (Scenario)** The business requests a five-minute RPO and one-hour RTO.

- **Q36.21.1:** How would you turn these into backup, replication, and recovery tests?
- **Q36.21.2:** What would you measure to prove they are met?

**Q36.22 [L] (Scenario)** Database costs grow faster than traffic.

- **Q36.22.1:** How would you identify storage, compute, licensing, and workload drivers?
- **Q36.22.2:** What optimization would you prioritize?

**Q36.23 [L] (Scenario)** A proposed sharding project adds major complexity.

- **Q36.23.1:** What evidence would justify it?
- **Q36.23.2:** Which simpler options would you try first?
- **Q36.23.3:** What would you prototype before committing?

**Q36.24 [L] (Scenario)** Privacy rules require deleting one customer's data across operational stores, replicas, analytics, and backups.

- **Q36.24.1:** How would you design the lifecycle?
- **Q36.24.2:** What can be deleted versus tombstoned?

**Q36.25 [L] (Scenario)** Different teams choose different database technologies for similar workloads.

- **Q36.25.1:** Where would you standardize and where would you permit exceptions?
- **Q36.25.2:** How would you govern exceptions?

**Q36.26 [A] (Scenario)** A global application requests active-active relational writes in multiple regions.

- **Q36.26.1:** Which consistency and conflict trade-offs must be resolved?
- **Q36.26.2:** What would you avoid?

**Q36.27 [A] (Scenario)** You must decide between re-platforming, refactoring, or replacing a legacy database.

- **Q36.27.1:** What evidence would drive each option?
- **Q36.27.2:** What is the risk profile of each?
- **Q36.27.3:** How would you sequence the migration?

---

*End of question bank.*