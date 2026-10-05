# SQL

## 1. Prerequisites

- Basic data types and Boolean logic
- Sets, relations, and cardinality
- Application and database interaction basics
- Basic command-line or database-client usage
- C# data-access fundamentals
  - Connections and commands
  - Parameters
  - Async database calls

## 2. Beginner

- Relational database fundamentals
  - Tables, rows, columns, and schemas
  - Primary and foreign keys
  - Candidate and composite keys
  - Constraints
  - Relationships and referential integrity
- SQL statement categories
  - Data Query Language: `SELECT`
  - Data Manipulation Language: `INSERT`, `UPDATE`, and `DELETE`
  - Data Definition Language: `CREATE`, `ALTER`, `DROP`, and `TRUNCATE`
  - Data Control Language: `GRANT` and `REVOKE`
  - Transaction Control Language: `COMMIT` and `ROLLBACK`
- `SELECT` fundamentals
  - Selecting columns
  - Column and table aliases
  - Expressions and calculated columns
  - `DISTINCT`
- Filtering
  - `WHERE`
  - Comparison and logical operators
  - `IN`, `BETWEEN`, and `LIKE`
  - `NULL`, `IS NULL`, and three-valued logic
- Sorting and limiting results
  - `ORDER BY`
  - Deterministic ordering
  - Row limiting
  - Offset pagination basics
- Aggregate queries
  - `COUNT`, `SUM`, `AVG`, `MIN`, and `MAX`
  - `GROUP BY`
  - `HAVING`
  - `COUNT(*)` versus `COUNT(column)`
- Joins
  - `INNER JOIN`
  - `LEFT JOIN`
  - `RIGHT JOIN`
  - `FULL OUTER JOIN`
  - `CROSS JOIN`
  - Self join
  - Join conditions and duplicate rows
- Subqueries
  - Scalar subqueries
  - Multi-row subqueries
  - Correlated subqueries
- Set operations
  - `UNION` versus `UNION ALL`
  - `INTERSECT`
  - `EXCEPT`
- Data modification
  - `INSERT`
  - `UPDATE`
  - `DELETE`
  - `TRUNCATE` versus `DELETE`
  - Safe filtering before updates and deletes
- Basic schema objects
  - Tables
  - Views
  - Indexes
  - Sequences or identity columns

## 3. Intermediate

- Logical query-processing order
  - `FROM` and joins
  - `WHERE`
  - `GROUP BY`
  - `HAVING`
  - `SELECT`
  - `DISTINCT`
  - `ORDER BY`
  - Row limiting
- Join reasoning
  - One-to-one, one-to-many, and many-to-many joins
  - Filtering in `ON` versus `WHERE`
  - Accidental Cartesian products
  - Semi-joins with `EXISTS`
  - Anti-joins with `NOT EXISTS`
  - `NOT IN` and `NULL` pitfalls
- Common Table Expressions
  - Non-recursive CTEs
  - Recursive CTEs
  - CTEs versus subqueries and temporary objects
- Window functions
  - `OVER`, `PARTITION BY`, and window ordering
  - `ROW_NUMBER`, `RANK`, and `DENSE_RANK`
  - `LAG` and `LEAD`
  - Running totals and moving aggregates
  - Window functions versus `GROUP BY`
- Conditional and null handling
  - `CASE`
  - `COALESCE`
  - `NULLIF`
  - Null propagation
- Date, string, and type operations
  - Date ranges and boundary handling
  - String matching and manipulation
  - Explicit conversion
  - Implicit conversion risks
- Relational schema design
  - Natural versus surrogate keys
  - One-to-many and many-to-many modeling
  - Unique constraints
  - Check constraints
  - First, second, and third normal forms
  - Denormalization trade-offs
- Transactions
  - Atomicity, consistency, isolation, and durability
  - `BEGIN`, `COMMIT`, and `ROLLBACK`
  - Transaction boundaries
  - Isolation levels
  - Dirty, non-repeatable, and phantom reads
- Index fundamentals
  - B-tree indexes
  - Clustered versus nonclustered indexes
  - Composite indexes and column order
  - Covering indexes and included columns
  - Index selectivity
  - Read benefit versus write cost
- Query efficiency
  - Sargable predicates
  - Selecting only required columns
  - Avoiding unnecessary `DISTINCT`
  - `EXISTS` versus `IN` and join alternatives
  - Offset versus keyset pagination
  - N+1 query problem
- Temporary data
  - Temporary tables
  - Table variables where supported
  - CTE and temporary-table trade-offs
- Views and stored routines
  - Views and abstraction boundaries
  - Stored procedures
  - User-defined functions and performance considerations
  - Triggers and their hidden-behavior risks
- Safe application access
  - Parameterized queries
  - SQL injection prevention
  - Connection pooling
  - Command timeouts and cancellation
  - Transaction ownership
- SQL with .NET
  - ADO.NET commands and readers
  - Parameter types and sizes
  - Async query execution
  - EF Core generated SQL
  - Tracking versus no-tracking queries
  - Projection and eager loading

## 4. Advanced

- Query execution plans
  - Estimated versus actual plans
  - Index seek versus scan
  - Key or bookmark lookups
  - Nested-loop, hash, and merge joins
  - Sort and aggregate operators
  - Estimated versus actual row counts
  - Memory grants and spills
- Query optimizer inputs
  - Statistics
  - Cardinality estimation
  - Predicate selectivity
  - Join order
  - Parameter-sensitive plans
  - Plan caching and recompilation trade-offs
- Advanced index design
  - Filtered or partial indexes
  - Covering-index trade-offs
  - Index intersection
  - Redundant and unused indexes
  - Statistics and index maintenance
  - Index design for sorting and grouping
- Advanced query tuning
  - Non-sargable functions and expressions
  - Implicit conversions
  - Parameter sniffing in SQL Server
  - Optional-filter query patterns
  - OR predicates and alternative plans
  - Reading execution statistics
  - Measuring CPU, elapsed time, logical reads, and returned rows
- Concurrency control
  - Locks and lock compatibility
  - Lock escalation
  - Blocking versus deadlocking
  - Deadlock detection and victim selection
  - MVCC
  - Snapshot isolation
  - Optimistic versus pessimistic concurrency
  - Row-version concurrency tokens
- Reliable data modification
  - Lost-update prevention
  - Atomic conditional updates
  - Upsert and merge race conditions
  - Unique constraints as concurrency protection
  - Retry behavior after deadlocks or serialization failures
  - Idempotent writes
- Advanced query patterns
  - Top row per group
  - Gaps and islands
  - Hierarchical data
  - Running totals
  - De-duplication
  - Relational division
- Partitioning
  - Horizontal table partitioning
  - Partition keys
  - Partition elimination
  - Operational and maintenance trade-offs
- Large-data operations
  - Batching updates and deletes
  - Bulk loading
  - Transaction-log growth
  - Online schema and index operations
  - Archival and retention
- Database security
  - Least-privilege database users
  - Roles and permissions
  - Dynamic SQL safety
  - Row-level security
  - Encryption in transit and at rest
  - Sensitive-data masking and auditing
- Production troubleshooting
  - Slow-query identification
  - Blocking-chain analysis
  - Deadlock graphs
  - CPU versus I/O bottlenecks
  - Memory pressure and spills
  - Connection-pool exhaustion
  - Long-running and abandoned transactions
  - Disk, log, and temporary-space pressure

## 5. Expert / Senior

- Workload-level performance engineering
  - Tuning the highest-impact queries first
  - Query-store and historical-plan analysis
  - Plan regressions
  - Workload baselines
  - Capacity and growth forecasting
  - Performance testing with realistic data distribution
- Data-model evolution
  - Backward-compatible schema changes
  - Expand-and-contract migrations
  - Backfilling large tables
  - Dual-read and dual-write risks
  - Zero-downtime deployment sequencing
- Availability and recovery
  - Backups and restore validation
  - Point-in-time recovery
  - Replication and failover
  - Read replicas
  - Recovery Point and Recovery Time Objectives
  - Disaster-recovery testing
- Scaling relational databases
  - Scale-up limits
  - Read scaling
  - Caching
  - Partitioning
  - Sharding trade-offs
  - Avoiding premature sharding
- Data consistency across systems
  - Local database transactions
  - Transactional Outbox
  - Change Data Capture
  - Eventual consistency
  - Reconciliation and repair
- Multi-tenant data design
  - Shared schema, separate schema, and separate database
  - Tenant keys and index design
  - Isolation and noisy-neighbor risks
  - Tenant-aware security and operations
- Data lifecycle
  - Retention and archival
  - Privacy and deletion requirements
  - Audit data
  - Data classification
  - Storage and backup cost
- Database operability
  - Monitoring and alert thresholds
  - Safe production diagnostics
  - Maintenance automation
  - Incident response and runbooks
  - Upgrade and compatibility planning
- .NET data-access architecture
  - EF Core versus direct SQL or micro-ORMs
  - Unit of Work boundaries
  - Compiled queries and batching where justified
  - Resilient retries and transaction interaction
  - Preventing ORM abstractions from hiding database behavior

## 6. Senior / Architect

- Database technology selection
  - Relational versus document, key-value, search, and analytical stores
  - Choosing from access patterns and consistency requirements
  - Polyglot persistence costs
  - Managed versus self-hosted databases
- Operational and analytical architecture
  - OLTP versus OLAP workloads
  - Data warehouse or lakehouse integration
  - ETL and ELT
  - Change Data Capture
  - Read models and materialized views
- Data ownership
  - Application and bounded-context ownership
  - Database per service trade-offs
  - Avoiding cross-service table access
  - Cross-domain reporting
- High-availability architecture
  - Replication topology
  - Automatic failover
  - Multi-zone and multi-region deployment
  - Consistency and latency trade-offs
  - Backup independence from replication
- Scalability architecture
  - Caching and read replicas
  - Partitioning and sharding
  - Data locality
  - Hot-partition prevention
  - Rebalancing and tenant movement
- Security and governance
  - Identity and access management
  - Encryption and key ownership
  - Auditability
  - Data classification and lineage
  - Privacy, retention, residency, and deletion
- Schema and contract governance
  - Migration ownership
  - Compatibility policies
  - Database change automation
  - Review of destructive changes
  - Data-quality constraints
- Resilience and operations
  - SLOs and error budgets
  - Capacity management
  - Disaster-recovery exercises
  - Vendor and regional outage planning
  - Cost and license management
- Modernization strategy
  - Legacy schema assessment
  - Incremental decomposition
  - Data migration and validation
  - Coexistence and rollback
  - Avoiding unnecessary database rewrites

## 7. Scenario-Based Interview Questions

### Query Correctness and Debugging

- A `LEFT JOIN` unexpectedly returns fewer rows after a filter is added to `WHERE`. How would you explain and fix it?
- A query using `NOT IN` returns no rows because the subquery contains `NULL`. What alternative would you use?
- A join returns duplicate customers even though customer IDs are unique. How would you identify the relationship causing row multiplication?
- A report gives inconsistent results because it uses `TOP` or `LIMIT` without deterministic ordering. How would you correct it?
- A pagination endpoint skips or repeats rows while new records are inserted. Would you change its ordering or use keyset pagination?
- A total is incorrect after joining an order table to order lines. How would you prevent aggregation at the wrong grain?
- A date filter misses records near midnight or at the end of a month. How would you define safe inclusive and exclusive boundaries?
- A recursive CTE never terminates for malformed hierarchy data. How would you detect cycles and protect the query?

### Performance and Production Issues

- A query that was fast yesterday now performs a full scan and times out. Which plan, statistics, parameter, and data-distribution changes would you inspect?
- An index exists on a filtered column, but the optimizer does not use it. How would you check sargability, data types, selectivity, and covering needs?
- A query is fast with one parameter but slow with another. How would you diagnose a parameter-sensitive plan?
- CPU usage is high while storage latency is low. Which execution-plan operators and query patterns would you investigate?
- Database I/O spikes after a deployment that changed an EF Core query. How would you compare generated SQL, plans, row counts, and N+1 behavior?
- A large sort spills to temporary storage. How would cardinality estimates, memory grants, indexing, and result size influence the fix?
- Application requests time out, but database queries appear fast. How would you investigate connection-pool exhaustion, blocking, and client-side delays?
- A delete of old data blocks production traffic and grows the transaction log. How would you batch and schedule the operation safely?
- A new index improves one report but significantly slows writes. How would you decide whether to keep, change, or remove it?
- A table and all its indexes no longer fit in memory. Which workload and index changes would you consider before scaling hardware?

### Transactions, Concurrency, and Failures

- Two users edit the same row and one silently overwrites the other. How would you implement optimistic concurrency?
- Two transactions deadlock intermittently. How would you read the deadlock graph and change access order, indexes, or transaction scope?
- A transaction performs an API call while holding database locks. What production risks does this create, and how would you redesign it?
- An application retries after a timeout but cannot tell whether the insert committed. How would you make the operation idempotent?
- An upsert occasionally creates duplicates under load. Which constraint and atomic operation should protect correctness?
- A long-running transaction causes blocking and prevents log truncation. How would you find its owner and correct the workflow?
- A read replica serves stale data immediately after an account update. How would you meet read-after-write expectations?
- The database commits an order, but the message announcing it is never published. How would the Outbox pattern address the failure?

### Design and Architecture Decisions

- A new feature stores flexible user-defined attributes. Would you normalize them, use JSON columns, or choose another store?
- A system needs full-text search with relevance ranking. Would you rely on relational indexes or add a search engine?
- A multi-tenant SaaS product has a few very large tenants and many small ones. Which tenancy model would you choose?
- A team proposes one generic repository for every table. How would you evaluate its effect on queries, transactions, and domain boundaries?
- An ORM-generated query is difficult to optimize. When would you use projection, raw SQL, a stored procedure, or a read model?
- Reporting queries affect transactional performance. How would you separate OLTP and analytical workloads?
- A table is approaching billions of rows. How would access patterns, retention, partitioning, and archival shape the design?
- A global application requests active-active relational writes in multiple regions. Which consistency and conflict trade-offs must be resolved?

### Senior and Architect Decisions

- A shared database prevents teams from deploying independently. How would you separate ownership without a big-bang migration?
- A database must be migrated with no downtime while old and new application versions run together. How would you sequence the schema changes?
- The business requests a five-minute RPO and one-hour RTO. How would you turn these into backup, replication, and recovery tests?
- Database costs grow faster than traffic. How would you identify storage, compute, licensing, and workload drivers?
- A proposed sharding project adds major complexity. What evidence would justify it, and which simpler options would you try first?
- Privacy rules require deleting one customer's data across operational stores, replicas, analytics, and backups. How would you design the lifecycle?
- Different teams choose different database technologies for similar workloads. Where would you standardize and where would you permit exceptions?
- A legacy database contains business logic in triggers and stored procedures. How would you modernize it without breaking behavior?

## 8. Common Interview Questions

### Fundamentals and Querying

- What is SQL, and how does it differ from a database management system?
- What are primary, candidate, alternate, composite, and foreign keys?
- What is referential integrity?
- How does `NULL` differ from zero or an empty string?
- What is three-valued logic?
- What is the logical processing order of a `SELECT` query?
- What is the difference between `WHERE` and `HAVING`?
- What is the difference between `UNION` and `UNION ALL`?
- Compare inner, left, right, full, and cross joins.
- What is the difference between filtering in `ON` and `WHERE` for an outer join?
- What is a correlated subquery?
- When would you use `EXISTS` instead of a join or `IN`?
- Why can `NOT IN` behave unexpectedly with `NULL`?
- What is the difference between a CTE, subquery, view, and temporary table?
- What is the difference between `DELETE`, `TRUNCATE`, and `DROP`?
- When would you use a trigger, and why are triggers often avoided?

### Schema, Indexes, and Transactions

- What is normalization, and why is it useful?
- What are first, second, and third normal forms?
- When is denormalization appropriate?
- What is the difference between a natural and surrogate key?
- What is a clustered index?
- How does a composite index's column order matter?
- What is a covering index?
- Why can too many indexes hurt performance?
- What makes a predicate sargable?
- What are the ACID properties?
- What are the standard transaction isolation levels?
- What are dirty reads, non-repeatable reads, and phantom reads?
- What is the difference between blocking and deadlocking?
- How do optimistic and pessimistic concurrency differ?
- What is MVCC?

### Advanced Queries and Performance

- How do `ROW_NUMBER`, `RANK`, and `DENSE_RANK` differ?
- How do window functions differ from aggregate queries?
- How would you find the top row per group?
- How would you remove duplicate rows safely?
- What is an execution plan?
- What is the difference between an index seek and scan?
- How do nested-loop, hash, and merge joins differ?
- Why do statistics matter to the optimizer?
- What causes estimated and actual row counts to differ?
- What is parameter sniffing in SQL Server?
- What causes sort or hash spills?
- How do offset and keyset pagination compare?
- How would you investigate a slow query?
- Which measurements matter besides query duration?

### Security and .NET

- How do parameterized queries prevent SQL injection?
- Why can dynamic SQL still be dangerous inside stored procedures?
- How should database permissions follow least privilege?
- How does connection pooling work in .NET?
- Why must database connections and readers be disposed?
- How should cancellation and timeouts be handled in database calls?
- What is the N+1 query problem in EF Core?
- When should EF Core queries use `AsNoTracking`?
- Why are projections often better than loading full entities for reads?
- When would you choose EF Core, Dapper, or ADO.NET?
- How do EF Core retries interact with explicit transactions?

### Senior-Level Questions

- How do you choose the right database technology for a workload?
- How do OLTP and OLAP schemas and workloads differ?
- How do you scale a relational database?
- When are read replicas useful, and what consistency issues do they introduce?
- When should a database be partitioned or sharded?
- How do you perform a zero-downtime schema migration?
- How do you define and test RPO and RTO?
- How do CDC and the Outbox pattern differ?
- How would you design cross-service reporting without shared table access?
- How do you isolate tenants in a shared database?
- How do you balance normalization, performance, and maintainability?
- How do you determine whether a database optimization succeeded?
