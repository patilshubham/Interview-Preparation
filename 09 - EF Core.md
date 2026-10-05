# Entity Framework Core 10 (EF Core) — Complete Interview Questions

Practical questions only. No repetition. Levels: **J** Junior · **M** Mid · **S** Senior · **L** Lead · **A** Architect. Follow-ups indented where they naturally occur in a real interview.

---

## 1. Prerequisites & EF Core Fundamentals

- **(J)** What is object-relational mapping?
  - What problem does it solve?
- **(J)** What is an entity?
  - How does it relate to a table?
- **(J)** What is EF Core?
  - How does it differ from EF6?
- **(M)** How does EF Core differ from ADO.NET?
  - What about micro-ORMs like Dapper?
- **(M)** What is a database provider?
  - Name common providers.
- **(M)** What is the EF Core 10 LTS baseline?
  - How do provider and runtime version compatibility work?
- **(M)** What is the difference between EF Core and a data-access layer?
  - When would you use one without the other?
- **(S)** When would you choose EF Core versus Dapper or raw ADO.NET?
  - What workload characteristics drive the decision?
- **(S)** What does "persistence ignorance" mean in practice with EF Core?
  - What compromises are often required?

---

## 2. DbContext & DbSet

- **(J)** What is a `DbContext`?
  - What is its role?
- **(J)** What is a `DbSet<TEntity>`?
  - How does it behave like a repository?
- **(M)** Is `DbContext` a Unit of Work?
  - Why or why not?
- **(M)** Is `DbSet<TEntity>` a Repository?
  - What repository-like behavior does it provide?
- **(M)** Why is `DbContext` normally scoped in ASP.NET Core?
  - What happens if you make it singleton or transient?
- **(S)** Is `DbContext` thread-safe?
  - What exception occurs if you use it concurrently?
  - How would you structure work to avoid it?
- **(S)** When would you use `IDbContextFactory<TContext>`?
  - How does it differ from `AddDbContext`?
- **(S)** What is `DbContextOptions`?
  - What can you configure with it?
- **(S)** A `DbContext` is used concurrently by several tasks and throws "A second operation was started."
  - How should work and context ownership be structured?
- **(S)** How would you register a `DbContext` for a Blazor Server application?
  - What lifetime issue exists?
- **(L)** How would you design `DbContext` lifetime for a long-running background service?

---

## 3. Entity Model & Configuration

- **(J)** What is an entity type?
  - What is a property?
- **(J)** What is a primary key?
  - How does EF Core detect it by convention?
- **(M)** What is an alternate key?
  - When would you configure one?
- **(M)** What is a required property?
  - How does it differ from an optional property?
- **(M)** What is a shadow property?
  - When would you use one?
- **(M)** What are the three main configuration approaches?
  - What is configuration precedence?
- **(M)** What is `OnModelCreating`?
  - What would you configure there?
- **(S)** How do conventions, data annotations, and Fluent API differ?
  - When would you choose each?
- **(S)** What is the difference between an owned entity type and a complex type?
  - When would you choose each in EF Core 10?
- **(S)** What is a value conversion?
  - When would you use one?
- **(S)** What is a value comparer?
  - When is one required?
- **(S)** How would you map a private backing field?
  - Why would you do that?
- **(S)** How would you configure a global query filter?
  - What are named query filters in EF Core 10?
- **(L)** How would you structure model configuration for a large domain?
  - What conventions would you enforce?

---

## 4. Relationships

- **(J)** What is a one-to-one relationship?
- **(J)** What is a one-to-many relationship?
- **(M)** What is a many-to-many relationship?
  - How is it configured in EF Core?
- **(M)** What is a foreign key?
  - What is a navigation property?
- **(M)** What is a principal entity?
  - What is a dependent entity?
- **(M)** What is a reference navigation?
  - What is a collection navigation?
- **(S)** What is cascade delete?
  - How would you configure it?
- **(S)** What is orphan removal?
  - When does it apply?
- **(S)** What is relationship fix-up?
  - How does it affect in-memory state?
- **(S)** What are skip navigations?
  - When would you use them?
- **(S)** A required relationship deletion unexpectedly removes dependent rows.
  - How would you inspect cascade behavior and model configuration?
- **(S)** How would you model a self-referencing hierarchy?
  - What query patterns would you use?
- **(L)** How would you model an aggregate with encapsulated collections?
  - How would you map it without weakening encapsulation?

---

## 5. Basic Queries & LINQ Translation

- **(J)** How do you query entities?
  - What is LINQ-to-Entities?
- **(J)** How do you filter, order, and project?
- **(M)** What is deferred execution?
  - Why does it matter?
- **(M)** How do you materialize asynchronously?
  - Why use `ToListAsync` instead of `ToList`?
- **(M)** What is the difference between `First`, `Single`, and `Find`?
  - When would you use each?
- **(S)** How does EF Core translate LINQ into SQL?
  - What is an expression tree?
- **(S)** What is the difference between server and client evaluation?
  - When does client evaluation occur?
- **(S)** How can you inspect generated SQL?
  - What is `ToQueryString`?
- **(S)** What causes a LINQ query to fail translation?
  - How would you fix it?
- **(S)** A LINQ query works in memory but fails translation in production.
  - How would you separate provider-translatable and client-side logic?
- **(S)** What is the risk of returning `IQueryable` across architectural boundaries?
  - How would you prevent it?
- **(L)** How would you review LINQ queries for translation and performance?
  - What would you check?

---

## 6. Loading Related Data

- **(J)** What is eager loading?
  - How do you use `Include` and `ThenInclude`?
- **(M)** What is explicit loading?
  - When would you use it?
- **(M)** What is lazy loading?
  - What are its trade-offs?
- **(S)** What is the N+1 query problem?
  - How would you detect and fix it?
- **(S)** What is a filtered Include?
  - When would you use it?
- **(S)** What is the difference between single and split queries?
  - What is cartesian explosion?
- **(S)** A query with several collection Includes returns millions of duplicated rows.
  - Would projection or split queries be a better fix?
- **(S)** A split query returns inconsistent related data during concurrent updates.
  - How would you balance consistency and cartesian explosion?
- **(S)** P99 latency increases after adding `Include`.
  - How would you compare row counts, SQL shape, tracking, and network payload?
- **(S)** Lazy loading during JSON serialization triggers unexpected queries and reference loops.
  - How would you change loading and API models?
- **(L)** How would you decide between eager, explicit, and lazy loading for a domain?
  - What conventions would you set?

---

## 7. Change Tracking

- **(J)** What is change tracking?
  - What entity states does EF Core track?
- **(J)** What is `SaveChanges`?
  - What does it do?
- **(M)** What is the difference between `Added`, `Unchanged`, `Modified`, `Deleted`, and `Detached`?
- **(M)** What are original and current values?
- **(M)** What is identity resolution?
- **(S)** What is snapshot change detection?
  - What is its cost?
- **(S)** What is the difference between `Attach` and `Update`?
  - When would you use each?
- **(S)** What is a disconnected entity graph?
  - What update risks exist?
- **(S)** How would you mark one property as modified explicitly?
  - When would you do that?
- **(S)** Calling `Update` on a disconnected graph marks every property and child as modified.
  - How would you prevent accidental overwrites?
- **(S)** A no-tracking entity is modified, but `SaveChanges` writes nothing.
  - How would you decide whether to attach it or use a targeted update?
- **(S)** A long-lived context returns stale data after another process updates the database.
  - What lifetime and tracking assumptions are wrong?
- **(S)** A record with a mutable collection value object is not detected as changed.
  - When is a `ValueComparer` required?
- **(L)** How would you design a change-tracking strategy for a high-throughput application?
  - What would you avoid?

---

## 8. Tracking Choices

- **(M)** What is `AsNoTracking`?
  - When would you use it?
- **(M)** What is `AsNoTrackingWithIdentityResolution`?
  - How does it differ from `AsNoTracking`?
- **(S)** When would you set no-tracking as the default for a context?
  - What are the trade-offs?
- **(S)** A read-only endpoint consumes excessive memory.
  - How would tracking, projection, result size, and streaming affect the diagnosis?
- **(S)** What are the risks of a long-lived context?
  - How would you detect them?
- **(S)** How would you decide between tracking and no-tracking for a query?
  - What factors matter?
- **(L)** What tracking defaults would you set for a read-heavy API?
  - How would you enforce them?

---

## 9. Query Projection & Performance

- **(M)** What is projection?
  - Why project instead of loading full entities?
- **(M)** What is a DTO projection?
  - How does it differ from anonymous types?
- **(S)** What is server-side calculation?
  - When would you calculate in SQL versus in memory?
- **(S)** Why should read APIs avoid returning entities directly?
  - What problems does it cause?
- **(S)** What is the benefit of projecting before materialization?
  - How does it affect memory and network?
- **(S)** A parameterized `Contains` query is fast for five IDs but slow for thousands.
  - How would cardinality and EF Core 10 translation choices affect tuning?
- **(S)** How would you optimize a query that returns too many columns?
- **(S)** How would you profile an EF Core query?
  - What tools would you use?
- **(S)** What are query tags?
  - Why would you use them?
- **(L)** How would you set query performance budgets for an application?
  - What would you measure?

---

## 10. Pagination

- **(M)** What is offset pagination?
  - What are its problems?
- **(S)** What is keyset pagination?
  - When is it better?
- **(S)** Offset pagination becomes slow on later pages and produces duplicates during inserts.
  - How would you implement keyset pagination?
- **(S)** Why is deterministic ordering required for pagination?
  - What happens without it?
- **(S)** How would you implement pagination in EF Core?
  - What would you avoid?
- **(L)** How would you design pagination for a high-volume API?
  - What would you standardize?

---

## 11. Bulk Data Modification

- **(S)** What is `ExecuteUpdate`?
  - How does it differ from tracking and saving?
- **(S)** What is `ExecuteDelete`?
  - When would you use it?
- **(S)** What are the benefits of bulk operations?
  - What are the limitations?
- **(S)** An `ExecuteUpdate` succeeds, but already tracked entities still show old values.
  - How would you handle tracker consistency?
- **(S)** A high-volume update changes one column on millions of rows.
  - Would you track entities, use `ExecuteUpdate`, raw SQL, or a bulk library?
- **(S)** How does batching work in `SaveChanges`?
  - How would you configure it?
- **(S)** What are third-party bulk libraries?
  - When would you use one over built-in APIs?
- **(L)** How would you design a bulk data modification pipeline?
  - What would you consider?

---

## 12. Context & Connection Pooling

- **(S)** What is `AddDbContextPool`?
  - How does it differ from `AddDbContext`?
- **(S)** What is context state reset?
  - Why does it matter?
- **(S)** What are tenant-state leakage risks with pooling?
  - How would you prevent them?
- **(S)** What is database connection pooling?
  - How does it differ from context pooling?
- **(S)** A pooled context leaks one tenant's query-filter state into another request.
  - How would you redesign tenant state and context creation?
- **(S)** Connection-pool exhaustion causes timeouts although individual queries are fast.
  - Which context, transaction, and connection lifetimes would you inspect?
- **(L)** How would you decide whether to pool contexts?
  - What would you test?
- **(A)** How would you design connection and context management for a multi-tenant application?

---

## 13. Transactions

- **(J)** How does `SaveChanges` use transactions?
- **(M)** When would you use an explicit transaction?
  - How do you create one?
- **(M)** What happens if you call `SaveChanges` multiple times?
  - How would you wrap them?
- **(S)** What are savepoints?
  - When would you use them?
- **(S)** How do you share a transaction across contexts?
  - What are the risks?
- **(S)** A transaction updates the database and then calls an external API while locks remain held.
  - How would you redesign the workflow?
- **(S)** What is an execution strategy?
  - How does it interact with explicit transactions?
- **(S)** A transient database fault occurs inside an explicit transaction.
  - How must the execution strategy wrap the operation?
- **(S)** What is the commit-unknown problem?
  - How would you make an operation recoverable?
- **(L)** How would you design transaction boundaries for a complex workflow?
  - What would you avoid?

---

## 14. Optimistic Concurrency

- **(M)** What is optimistic concurrency?
  - How does it differ from pessimistic?
- **(M)** What is a concurrency token?
  - How would you configure one?
- **(S)** What is `rowversion` in SQL Server?
  - How does it work with EF Core?
- **(S)** What is `DbUpdateConcurrencyException`?
  - How would you handle it?
- **(S)** What are client wins, store wins, and merge decisions?
  - When would you use each?
- **(S)** Two users edit the same record and the last save silently wins.
  - How would you add and handle optimistic concurrency?
- **(S)** How do a concurrency token and transaction isolation level differ?
  - When would you use each?
- **(L)** How would you design concurrency for a collaborative editing feature?
  - What would you consider?

---

## 15. Raw SQL

- **(M)** What is `FromSql`?
  - How do you parameterize it?
- **(M)** What is `ExecuteSql`?
  - When would you use it?
- **(S)** What are the risks of raw SQL?
  - How would you mitigate them?
- **(S)** Can you compose LINQ over raw SQL?
  - What are the limitations?
- **(S)** How do you prevent SQL injection with raw SQL APIs?
  - What would you avoid?
- **(S)** A data-heavy endpoint is difficult to express efficiently in EF Core.
  - When would you use raw SQL or Dapper?
- **(L)** How would you standardize raw SQL usage in a codebase?
  - What review process would you use?

---

## 16. Migrations

- **(J)** What is a migration?
  - How do you create one?
- **(J)** How do you apply and revert migrations?
- **(M)** What is the model snapshot?
  - Why does it matter?
- **(M)** What is the difference between `EnsureCreated` and migrations?
  - When would you use each?
- **(S)** Why should generated migrations be reviewed?
  - What would you check?
- **(S)** What is an idempotent migration script?
  - When would you use one?
- **(S)** What is a migration bundle?
  - How does it differ from a script?
- **(S)** Where should production migrations be applied?
  - Why not at application startup?
- **(S)** Several application instances try to apply migrations during startup.
  - What race and availability risks exist, and where should migrations run?
- **(S)** A migration succeeds on staging but locks a large production table for minutes.
  - How would you redesign and validate the rollout?
- **(S)** How would you handle a zero-downtime migration that changes a required column?
  - What is your expand-and-contract sequence?
- **(S)** How would you backfill a large table?
  - How would you validate?
- **(L)** How would you design a migration pipeline for a production system?
  - What would you automate?
- **(A)** How would you govern schema migrations across many services?

---

## 17. Advanced Mapping

- **(S)** What is a complex type?
  - How does it differ from an owned entity?
- **(S)** When would you use a complex type over an owned entity?
- **(S)** What is a JSON column?
  - How would you map it in EF Core 10?
- **(S)** What is table splitting?
  - When would you use it?
- **(S)** What is entity splitting?
  - What problem does it solve?
- **(S)** What is a temporal table?
  - How would you query it?
- **(S)** What is a global query filter?
  - What are named query filters in EF Core 10?
- **(S)** A soft-delete and tenant filter both apply to an entity.
  - How would named query filters help, and which operations may bypass them?
- **(S)** An address has no identity and belongs to a customer.
  - Would you map it as an entity, owned entity, or complex type?
- **(S)** Flexible attributes must be queried but change frequently.
  - Would you use normalized tables, JSON complex types, or another store?
- **(L)** How would you decide between owned entities and complex types?
  - What trade-offs matter?

---

## 18. Inheritance Mapping

- **(M)** What is inheritance mapping?
  - Why would you use it?
- **(S)** What is table-per-hierarchy?
  - What are its trade-offs?
- **(S)** What is table-per-type?
  - What are its trade-offs?
- **(S)** What is table-per-concrete-type?
  - What are its trade-offs?
- **(S)** A hierarchy can use TPH, TPT, or TPC.
  - Which query, schema, and maintenance trade-offs determine the choice?
- **(S)** How does inheritance affect query performance?
  - What would you measure?
- **(L)** How would you choose an inheritance strategy for a large domain?
  - What evidence would you collect?

---

## 19. Resilient Transactions & Distributed Consistency

- **(S)** What is an execution strategy?
  - How does it handle transient failures?
- **(S)** How do retries interact with explicit transactions?
  - What pattern is required?
- **(S)** What is the commit-unknown problem?
  - How would you make an operation recoverable?
- **(S)** What is an idempotent operation?
  - How would you implement one?
- **(S)** An execution strategy retries a payment-related transaction and duplicates a side effect.
  - How should idempotency and retry boundaries change?
- **(S)** What is the transactional Outbox pattern?
  - How would you implement it with EF Core?
- **(S)** The order transaction commits, but its integration event is never published.
  - How would you implement an Outbox with EF Core?
- **(S)** What is domain event dispatch timing?
  - When would you dispatch events?
- **(S)** What is an idempotent consumer?
  - How would you implement one?
- **(S)** Why avoid database transactions around remote calls?
  - What alternatives exist?
- **(L)** How would you design a reliable distributed workflow with EF Core?
- **(A)** How would you choose between local transactions, Outbox, and Sagas?

---

## 20. Advanced Query Features (EF Core 10)

- **(S)** What is `LeftJoin` in EF Core 10?
  - How does it differ from `GroupJoin` + `SelectMany`?
- **(S)** What is `RightJoin`?
  - When would you use it?
- **(S)** How does parameterized collection translation work in EF Core 10?
  - What are the performance implications?
- **(S)** How do complex types mapped to JSON work?
  - What query capabilities exist?
- **(S)** What is bulk update of complex JSON properties?
  - When would you use it?
- **(S)** What is vector search?
  - Which providers support it?
- **(S)** How do named query filters improve soft-delete and multi-tenancy models?
- **(L)** Which EF Core 10 features materially affect modeling and querying?
  - How would you adopt them?

---

## 21. Interceptors & Diagnostics

- **(S)** What is an interceptor?
  - How does it differ from middleware?
- **(S)** What is a command interceptor?
  - When would you use it?
- **(S)** What is a `SaveChanges` interceptor?
  - What would you do in one?
- **(S)** What is a connection interceptor?
  - What is a transaction interceptor?
- **(S)** What is a diagnostic listener?
  - How does it differ from logging?
- **(S)** How does OpenTelemetry integrate with EF Core?
  - What would you instrument?
- **(S)** How would you redact sensitive data from logs?
  - What would you check?
- **(L)** How would you design diagnostics for an EF Core application?
  - What would you standardize?

---

## 22. Security

- **(S)** How does EF Core prevent SQL injection?
  - What about raw SQL?
- **(S)** What is the risk of sensitive-data logging?
  - How would you prevent it?
- **(S)** What is least privilege for database credentials?
  - How would you apply it?
- **(S)** How do tenant filters provide defense in depth?
  - Why are they not sole isolation?
- **(S)** How would you protect connection strings?
  - What providers would you use?
- **(S)** How would you audit data changes?
  - What would you log?
- **(S)** How would you review raw SQL for security?
  - What would you check?
- **(L)** How would you establish EF Core security standards?
  - What would you enforce?

---

## 23. Testing

- **(M)** Why use a real provider for integration tests?
  - What does it catch that InMemory does not?
- **(S)** What are the limitations of the InMemory provider?
  - When is it appropriate?
- **(S)** What are the limitations of SQLite for testing?
  - What behavior differs from SQL Server or PostgreSQL?
- **(S)** What is Testcontainers?
  - How does it help with database testing?
- **(S)** How would you clean up a database between tests?
  - What isolation strategy would you use?
- **(S)** How would you test migrations?
  - What would you verify?
- **(S)** How would you test concurrency?
  - What would you simulate?
- **(S)** How would you test query translation?
  - What would you assert?
- **(L)** What is your EF Core testing strategy?
  - What would you automate?

---

## 24. Data-Access Architecture

- **(S)** Should you use EF Core directly in application use cases?
  - When would you add a repository?
- **(S)** What is a generic repository?
  - What are its limitations?
- **(S)** Is `DbContext` a Unit of Work?
  - How does that affect architecture?
- **(S)** What are query objects and specifications?
  - When would you use them?
- **(S)** A team adds a generic repository over every `DbSet`.
  - What value must it provide beyond `DbContext` and `DbSet`?
- **(S)** A reporting endpoint requires complex joins and aggregates unrelated to aggregate persistence.
  - Would you use EF projection, raw SQL, Dapper, or a read model?
- **(S)** A domain aggregate hides child collections and setters.
  - How would you map it without weakening encapsulation?
- **(S)** How would you persist DDD aggregates without exposing invalid mutation?
- **(S)** How would you balance persistence ignorance with practical EF Core constraints?
- **(L)** How would you design a data-access architecture for a complex domain?
  - When would you use EF Core directly versus abstractions?
- **(A)** How would you choose between EF Core, Dapper, and ADO.NET per workload?

---

## 25. Domain-Driven Design Integration

- **(S)** What is an aggregate?
  - How would you persist one with EF Core?
- **(S)** What are encapsulated collections?
  - How would you map them?
- **(S)** What is a value object?
  - How would you map one?
- **(S)** What are domain events?
  - When would you dispatch them?
- **(S)** How does persistence timing affect domain events?
  - What patterns exist?
- **(S)** How would you map a value object as a complex type?
  - What are the trade-offs?
- **(L)** How would you integrate EF Core with a DDD domain model?
  - What compromises are unavoidable?
- **(A)** How would you design persistence for a domain with strict invariants?

---

## 26. Query Architecture

- **(S)** What is a command model?
  - What is a read projection?
- **(S)** When would you use a read model?
  - What problem does it solve?
- **(S)** What is CQRS?
  - When does it add value?
- **(S)** Why avoid aggregate repositories for reporting?
  - What alternatives exist?
- **(S)** How would you separate read and write models in EF Core?
  - Would you use different contexts?
- **(S)** A reporting endpoint requires complex joins and aggregates.
  - Would you use EF projection, raw SQL, Dapper, or a read model?
- **(L)** How would you design query architecture for a complex application?
- **(A)** How would you decide between a single model and CQRS?

---

## 27. Schema Evolution & Zero-Downtime Migrations

- **(S)** What is a backward-compatible migration?
  - How would you implement one?
- **(S)** What is expand-and-contract?
  - Why is it used?
- **(S)** How would you backfill a large table?
  - How would you validate?
- **(S)** What are online index operations?
  - When would you use them?
- **(S)** How do you handle mixed application-version compatibility?
  - What deployment sequence is required?
- **(S)** A zero-downtime deployment changes a required column while old instances are running.
  - How would you sequence the migration and backfill?
- **(S)** What is a roll-forward strategy?
  - When would you use it instead of rollback?
- **(L)** How would you design a schema-evolution process for a high-availability system?
- **(A)** How would you govern schema changes across many teams?

---

## 28. Multi-Tenancy

- **(S)** What are shared database and schema models?
  - What are the trade-offs?
- **(S)** What is schema per tenant?
  - When would you use it?
- **(S)** What is database per tenant?
  - What are the trade-offs?
- **(S)** How would you implement tenant-aware model and connection selection?
- **(S)** How do query filters provide defense in depth?
  - Why are they not sole isolation?
- **(S)** A pooled context leaks one tenant's query-filter state into another request.
  - How would you redesign tenant state and context creation?
- **(S)** How would you prevent tenant-data leakage?
  - What controls would you add?
- **(S)** A SaaS platform has a few very large tenants and thousands of small tenants.
  - Which database-isolation model would you choose?
- **(S)** How would you handle backup and restore per tenant?
- **(S)** How would you handle data residency and deletion?
- **(L)** How would you design a multi-tenant EF Core architecture?
- **(A)** How would you balance isolation, cost, and operational complexity?

---

## 29. Performance Engineering

- **(S)** What are the most common EF Core performance problems?
  - How would you detect each?
- **(S)** What is a workload-level query analysis?
  - What would you measure?
- **(S)** What are baselines and regressions?
  - How would you establish them?
- **(S)** What is query store or provider-equivalent history?
  - How does it help?
- **(S)** How would you performance-test with realistic data distribution?
  - Why is uniform test data misleading?
- **(S)** What are compiled models?
  - When do they help startup cost?
- **(S)** What is load and soak testing?
  - When would you use each?
- **(S)** Database load grows faster than traffic.
  - How would you identify ORM-generated chatty access, missing indexes, retention, and workload issues?
- **(S)** How would you establish query and connection performance budgets?
- **(L)** How would you run a performance investigation for an EF Core application?
- **(A)** How would you design a performance engineering practice for data access?

---

## 30. Provider & Version Strategy

- **(S)** What are provider capability differences?
  - How would you handle them?
- **(S)** How do EF Core and provider versions align?
  - What happens when they do not?
- **(S)** What are major-version breaking changes?
  - How would you test them?
- **(S)** How would you upgrade EF Core and its provider safely?
  - What is your testing strategy?
- **(S)** What is the latest patch adoption policy?
  - Why does it matter?
- **(S)** A critical system must upgrade from EF Core 8 to 10.
  - How would you test provider compatibility, breaking changes, SQL differences, and migrations?
- **(S)** A service needs provider-specific full-text or vector search.
  - How would provider capabilities and portability affect the design?
- **(L)** How would you plan an EF Core upgrade across a large application?
- **(A)** How would you govern provider and package lifecycle?

---

## 31. Modernization

- **(S)** How would you migrate from EF6 to EF Core?
  - What are the major differences?
- **(S)** How would you handle a stored-procedure-heavy system?
  - Would you keep procedures or move to EF Core?
- **(S)** How would you map a legacy schema?
  - What challenges exist?
- **(S)** What is incremental replacement?
  - How would you sequence it?
- **(S)** How would you validate data during migration?
- **(S)** What is your rollback plan?
- **(S)** A critical system must upgrade from EF Core 8 to 10.
  - How would you test provider compatibility, breaking changes, SQL differences, and migrations?
- **(L)** How would you modernize a legacy data-access layer?
- **(A)** How would you decide whether EF Core remains the right tool for a workload?

---

## 32. Scenario-Based Questions — Query & Performance Problems

**S1. N+1 Query Pattern**
An endpoint executes one query for orders and one additional query per order for lines.
- How would you confirm and remove the N+1 pattern?
- What would you change?

**S2. Cartesian Explosion**
A query with several collection Includes returns millions of duplicated rows.
- Would projection or split queries be a better fix?
- How would you decide?

**S3. Split Query Inconsistency**
A split query returns inconsistent related data during concurrent updates.
- How would you balance consistency and cartesian explosion?
- What would you change?

**S4. Index Exists but Query Scans**
An index exists, but the EF-generated query still scans the table.
- How would you inspect translation, data types, functions, and execution plans?
- What would you fix?

**S5. Read-Only Endpoint Memory**
A read-only endpoint consumes excessive memory.
- How would tracking, projection, result size, and streaming affect the diagnosis?
- What would you change?

**S6. Translation Failure**
A LINQ query works in memory but fails translation in production.
- How would you separate provider-translatable and client-side logic?
- What would you fix?

**S7. P99 Latency After Include**
P99 latency increases after adding `Include`.
- How would you compare row counts, SQL shape, tracking, and network payload?
- What would you change?

**S8. Offset Pagination Problems**
Offset pagination becomes slow on later pages and produces duplicates during inserts.
- How would you implement keyset pagination?
- What would you change?

**S9. Parameterized Contains Performance**
A parameterized `Contains` query is fast for five IDs but slow for thousands.
- How would cardinality and EF Core 10 translation choices affect tuning?
- What would you change?

**S10. ExecuteUpdate Tracker Staleness**
An `ExecuteUpdate` succeeds, but already tracked entities still show old values.
- How would you handle tracker consistency?
- What would you change?

---

## 33. Scenario-Based Questions — Change Tracking & Correctness

**S11. No-Tracking Entity Modified**
A no-tracking entity is modified, but `SaveChanges` writes nothing.
- How would you decide whether to attach it or use a targeted update?
- What would you change?

**S12. Disconnected Graph Update**
Calling `Update` on a disconnected graph marks every property and child as modified.
- How would you prevent accidental overwrites?
- What would you change?

**S13. Stale Long-Lived Context**
A long-lived context returns stale data after another process updates the database.
- What lifetime and tracking assumptions are wrong?
- How would you fix it?

**S14. Silent Last-Write-Wins**
Two users edit the same record and the last save silently wins.
- How would you add and handle optimistic concurrency?
- What would you change?

**S15. Mutable Collection Not Detected**
A record with a mutable collection value object is not detected as changed.
- When is a `ValueComparer` required?
- How would you fix it?

**S16. Pooled Context Tenant Leak**
A pooled context leaks one tenant's query-filter state into another request.
- How would you redesign tenant state and context creation?
- What would you change?

**S17. Lazy Loading During Serialization**
Lazy loading during JSON serialization triggers unexpected queries and reference loops.
- How would you change loading and API models?
- What would you fix?

**S18. Unexpected Cascade Delete**
A required relationship deletion unexpectedly removes dependent rows.
- How would you inspect cascade behavior and model configuration?
- What would you change?

**S19. Concurrent Context Use**
A `DbContext` is used concurrently by several tasks and throws "A second operation was started."
- How should work and context ownership be structured?
- What would you change?

---

## 34. Scenario-Based Questions — Transactions & Production Failures

**S20. External API Inside Transaction**
A transaction updates the database and then calls an external API while locks remain held.
- How would you redesign the workflow?
- What would you change?

**S21. Retry Duplicates Side Effect**
An execution strategy retries a payment-related transaction and duplicates a side effect.
- How should idempotency and retry boundaries change?
- What would you fix?

**S22. Commit Unknown**
The connection drops during commit, leaving the application unsure whether the transaction succeeded.
- How would you make the operation recoverable?
- What would you change?

**S23. Deadlock After Deployment**
Two transactions deadlock after a new workflow is deployed.
- How would you use SQL diagnostics and transaction scope to address it?
- What would you fix?

**S24. Outbox Missing Event**
The order transaction commits, but its integration event is never published.
- How would you implement an Outbox with EF Core?
- What would you change?

**S25. Migration Locks Production Table**
A migration succeeds on staging but locks a large production table for minutes.
- How would you redesign and validate the rollout?
- What would you change?

**S26. Concurrent Migration Startup**
Several application instances try to apply migrations during startup.
- What race and availability risks exist, and where should migrations run?
- What would you fix?

**S27. Transient Fault in Explicit Transaction**
A transient database fault occurs inside an explicit transaction.
- How must the execution strategy wrap the operation?
- What would you change?

**S28. Connection-Pool Exhaustion**
Connection-pool exhaustion causes timeouts although individual queries are fast.
- Which context, transaction, and connection lifetimes would you inspect?
- What would you fix?

---

## 35. Scenario-Based Questions — Modeling & Design

**S29. Address Mapping Choice**
An address has no identity and belongs to a customer.
- Would you map it as an entity, owned entity, or EF Core 10 complex type?
- What would you choose and why?

**S30. Flexible Attributes**
Flexible attributes must be queried but change frequently.
- Would you use normalized tables, JSON complex types, or another store?
- What would you design?

**S31. Encapsulated Aggregate**
A domain aggregate hides child collections and setters.
- How would you map it without weakening encapsulation?
- What would you change?

**S32. Inheritance Strategy**
A hierarchy can use TPH, TPT, or TPC.
- Which query, schema, and maintenance trade-offs determine the choice?
- What would you choose?

**S33. Generic Repository Over Every DbSet**
A team adds a generic repository over every `DbSet`.
- What value must it provide beyond `DbContext` and `DbSet`?
- What would you recommend?

**S34. Reporting Endpoint Complexity**
A reporting endpoint requires complex joins and aggregates unrelated to aggregate persistence.
- Would you use EF projection, raw SQL, Dapper, or a read model?
- What would you choose?

**S35. Soft-Delete and Tenant Filter**
A soft-delete and tenant filter both apply to an entity.
- How would named query filters help, and which operations may bypass them?
- What would you change?

**S36. High-Volume Column Update**
A high-volume update changes one column on millions of rows.
- Would you track entities, use `ExecuteUpdate`, raw SQL, or a bulk library?
- What would you choose?

**S37. Provider-Specific Search**
A service needs provider-specific full-text or vector search.
- How would provider capabilities and portability affect the design?
- What would you do?

---

## 36. Scenario-Based Questions — Senior & Architect Decisions

**S38. Shared EF Model Coupling**
A shared EF model and database couple several services.
- How would you separate ownership without a big-bang rewrite?
- What would you do first?

**S39. Mixed Data-Access Paths**
An application mixes EF Core, stored procedures, and Dapper.
- How would you define when each data-access path is appropriate?
- What standards would you set?

**S40. Zero-Downtime Required Column Change**
A zero-downtime deployment changes a required column while old instances are running.
- How would you sequence the migration and backfill?
- What would you do?

**S41. Multi-Tenant Isolation Model**
A SaaS platform has a few very large tenants and thousands of small tenants.
- Which database-isolation model would you choose?
- What evidence would drive the decision?

**S42. Business Rules in Interceptors**
A team wants all business rules enforced by EF interceptors and query filters.
- Which rules belong in domain, application, or database boundaries instead?
- What would you recommend?

**S43. Database Load Grows Faster Than Traffic**
Database load grows faster than traffic.
- How would you identify ORM-generated chatty access, missing indexes, retention, and workload issues?
- What would you fix first?

**S44. EF Core 8 to 10 Upgrade**
A critical system must upgrade from EF Core 8 to 10.
- How would you test provider compatibility, breaking changes, SQL differences, and migrations?
- What would you do first?

**S45. Abstractions Hide Database Behavior**
EF Core abstractions hide important database behavior from developers.
- Which reviews, diagnostics, and training would you standardize?
- What would you change?

---

## 37. Code Reading & Debugging

Read each snippet. What is wrong, and how would you fix it?

**(S)** N+1 query
```csharp
var orders = await context.Orders.ToListAsync();
foreach (var order in orders)
{
    var lines = await context.OrderLines
        .Where(l => l.OrderId == order.Id)
        .ToListAsync();
}
```

**(S)** Cartesian explosion
```csharp
var orders = await context.Orders
    .Include(o => o.Lines)
    .Include(o => o.Payments)
    .Include(o => o.Shipments)
    .ToListAsync();
```

**(S)** Tracking on read-only query
```csharp
var users = await context.Users
    .Where(u => u.IsActive)
    .ToListAsync();
return Ok(users.Select(u => new UserDto(u.Id, u.Name)));
```

**(S)** Stale tracked entity after ExecuteUpdate
```csharp
var product = await context.Products.FindAsync(id);
await context.Products
    .Where(p => p.Id == id)
    .ExecuteUpdateAsync(s => s.SetProperty(p => p.Price, 100));
// product.Price is still old value
```

**(S)** Disconnected graph overwrite
```csharp
public void Update(Order order)
{
    context.Update(order);
    context.SaveChanges();
}
```

**(S)** No concurrency token
```csharp
var product = await context.Products.FindAsync(id);
product.Stock -= quantity;
await context.SaveChangesAsync();
```

**(S)** Migration at startup
```csharp
app.UseMigrationsEndPoint();
using (var scope = app.Services.CreateScope())
{
    var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    db.Database.Migrate();
}
```

**(S)** Lazy loading during serialization
```csharp
public class Order
{
    public virtual ICollection<OrderLine> Lines { get; set; }
}
// JSON serialization triggers lazy load
```

**(S)** Shared transaction without execution strategy
```csharp
using var transaction = await context.Database.BeginTransactionAsync();
// ... operations
await transaction.CommitAsync();
```

**(S)** Raw SQL without parameters
```csharp
var users = await context.Users
    .FromSqlRaw($"SELECT * FROM Users WHERE Email = '{email}'")
    .ToListAsync();
```

**(S)** Long-lived context in singleton
```csharp
services.AddSingleton<AppDbContext>();
```

**(S)** Pooled context with tenant state
```csharp
services.AddDbContextPool<AppDbContext>(options =>
    options.UseSqlServer(connectionString));
// Tenant ID stored in context field
```

**(S)** Missing ValueComparer
```csharp
public class Customer
{
    public List<string> Tags { get; set; }
}
// Mapped as JSON column, changes not detected
```

**(S)** Ignoring RequestAborted
```csharp
[HttpGet]
public async Task<IActionResult> Get()
{
    var data = await context.Orders.ToListAsync();
    return Ok(data);
}
```

**(S)** Unbounded result set
```csharp
var orders = await context.Orders
    .Include(o => o.Lines)
    .ToListAsync();
```

---

## 38. Real-World Scenario Scripts

**S46. The Slow Dashboard**
A dashboard endpoint that was fast last month now takes seconds.
- How would you investigate?
- What would you measure?
- What would you fix?

**S47. The Memory Leak**
A service's memory grows steadily until it is restarted.
- How would you diagnose?
- What tools would you use?
- What would you fix?

**S48. The Migration Outage**
A migration locks a production table during peak traffic.
- How would you recover?
- What would you change?
- How would you prevent it?

**S49. The Duplicate Orders**
A retry after timeout creates two orders.
- Which EF Core features or patterns were missing?
- How would you fix it?

**S50. The Tenant Data Leak**
A multi-tenant query returns another tenant's data.
- How would you investigate?
- What controls would you add?
- How would you test?

**S51. The Connection Exhaustion**
The application occasionally cannot connect to the database.
- How would you distinguish pool exhaustion from database max sessions?
- What would you inspect?
- How would you fix it?

**S52. The Upgrade Blocker**
A critical provider or package blocks an EF Core upgrade.
- How would you assess compatibility?
- What alternatives would you evaluate?
- How would you plan the upgrade?

**S53. The Stale Read**
A user updates their profile but immediately sees old data.
- How would you handle read-after-write?
- What would you change?

**S54. The Cartesian Explosion**
A report query returns millions of rows instead of hundreds.
- How would you diagnose?
- What would you change?
- How would you prevent it?

**S55. The Concurrency Conflict**
Two users edit the same record and one silently overwrites the other.
- How would you implement optimistic concurrency?
- What would you change?

**S56. The Outbox Gap**
The database commits but the integration event is never published.
- How would you implement an Outbox?
- How would you ensure reliability?

**S57. The Bulk Update**
A nightly job updates millions of rows and times out.
- How would you batch it?
- What EF Core features would you use?
- How would you validate?

**S58. The Reporting Query**
A reporting endpoint requires complex joins and aggregates.
- Would you use EF Core, Dapper, raw SQL, or a read model?
- What would you choose and why?

**S59. The Multi-Tenant Migration**
You need to move one tenant to a separate database.
- How would you plan the migration?
- How would you validate?
- What would you change?

**S60. The EF6 Migration**
A legacy EF6 application must move to EF Core 10.
- How would you sequence the migration?
- What are the major differences?
- How would you validate?

**S61. The Provider Switch**
A team wants to switch from SQL Server to PostgreSQL.
- What would you evaluate?
- What would you change?
- How would you test?

**S62. The Query Regression**
After an upgrade, a critical query uses a worse plan.
- How would you compare old and new plans?
- What would you change?
- How would you prevent regressions?

**S63. The Soft-Delete Bug**
Soft-deleted records appear in reports.
- How would you investigate?
- What would you fix?
- How would you test?

**S64. The Pooled Context Problem**
A pooled context causes tenant state to leak between requests.
- How would you diagnose?
- What would you change?
- How would you test?

**S65. The Zero-Downtime Migration**
You must add a non-null column to a very large table with zero downtime.
- What is your expand-and-contract sequence?
- How do you backfill and validate?
- What is your rollback plan?

**S66. The Compile-Time Model**
Startup is slow because the model is large.
- What are compiled models?
- How would you implement them?
- What are the trade-offs?

**S67. The Interceptor Governance**
Teams use interceptors for different cross-cutting concerns.
- How would you standardize?
- What would you allow?
- What would you forbid?

**S68. The Test Suite Failure**
Integration tests pass locally but fail in CI.
- How would you investigate?
- What would you change?
- How would you isolate?

**S69. The Audit Requirement**
Auditors require proof of who changed financial records.
- How would you implement auditing with EF Core?
- What would you log?
- How would you query it?

**S70. The Performance Budget**
A critical API must meet strict latency SLOs.
- How would you set query and connection budgets?
- How would you enforce them?
- How would you monitor?

---