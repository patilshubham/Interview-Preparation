# Entity Framework Core 10 — Interview Question Bank

**Purpose:** A curated interview bank covering EF Core fundamentals, modeling, querying, change tracking, transactions, schema evolution, multi-tenancy, performance, security, and production reliability. The questions progress from junior fundamentals to architect-level decisions and emphasize explanation, diagnosis, trade-offs, and evidence.

**How to use:** Difficulty markers indicate expected depth: [J] Junior · [M] Mid-level · [S] Senior · [L] Lead · [A] Architect. A scenario should be answered by explaining both the likely mechanism and how to verify it. A code question should be answered by describing observable behavior, risks, and a concrete correction. This bank focuses on EF Core; general .NET/ASP.NET Core, SQL, and platform topics are covered separately.

> **Version scope:** EF Core 10 targets .NET 10. Provider support and generated SQL can differ, so provider-specific questions should be answered for the actual database and provider version in use.

---

## Table of Contents

1. [EF Core Fundamentals](#1-ef-core-fundamentals)
2. [DbContext & DbSet](#2-dbcontext--dbset)
3. [Entity Model & Configuration](#3-entity-model--configuration)
4. [Relationships](#4-relationships)
5. [Querying & LINQ Translation](#5-querying--linq-translation)
6. [Loading Related Data](#6-loading-related-data)
7. [Change Tracking & Entity States](#7-change-tracking--entity-states)
8. [Tracking Choices & Defaults](#8-tracking-choices--defaults)
9. [Projection, Query Performance & Pagination](#9-projection-query-performance--pagination)
10. [Bulk Data Modification](#10-bulk-data-modification)
11. [Context & Connection Pooling](#11-context--connection-pooling)
12. [Transactions](#12-transactions)
13. [Optimistic Concurrency](#13-optimistic-concurrency)
14. [Raw SQL](#14-raw-sql)
15. [Migrations & Schema Evolution](#15-migrations--schema-evolution)
16. [Advanced Mapping](#16-advanced-mapping)
17. [Inheritance Mapping](#17-inheritance-mapping)
18. [Resilient Transactions & Distributed Consistency](#18-resilient-transactions--distributed-consistency)
19. [EF Core 10 Advanced Features](#19-ef-core-10-advanced-features)
20. [Interceptors & Diagnostics](#20-interceptors--diagnostics)
21. [Security](#21-security)
22. [Testing](#22-testing)
23. [Data-Access Architecture & Domain Modeling](#23-data-access-architecture--domain-modeling)
24. [Multi-Tenancy](#24-multi-tenancy)
25. [Performance Engineering](#25-performance-engineering)
26. [Provider & Version Strategy](#26-provider--version-strategy)
27. [Modernization](#27-modernization)
28. [Code Reading & Debugging](#28-code-reading--debugging)
29. [Scenario-Based Interviews](#29-scenario-based-interviews)

---

## 1. EF Core Fundamentals

### Q1.1 [J] — Object-Relational Mapping

**What is object-relational mapping (ORM), and what problem does it solve?**

- How does an ORM map object-oriented types and relationships to relational tables and constraints?
- Which database concerns remain visible even when using an ORM?

### Q1.2 [J] — Entities and Tables

**What is an EF Core entity, and how does an entity type relate to a database table or view?**

- Must every entity map to exactly one table?
- How do keys, owned types, complex types, views, and keyless entity types affect that model?

### Q1.3 [J] — EF Core vs. EF6

**What are the major differences between Entity Framework 6 and EF Core, and why is the distinction important when maintaining or migrating an application?**

- Compare platform support, provider ecosystem, APIs, modeling capabilities, and migration considerations.
- Why should compatibility be verified against the actual provider rather than inferred from the EF Core version alone?

### Q1.4 [M] — EF Core vs. ADO.NET and Micro-ORMs

**How does EF Core differ from direct ADO.NET access and a micro-ORM such as Dapper?**

- Compare mapping, change tracking, query composition, control over SQL, development effort, and runtime overhead.
- Under what workload or team constraints would you prefer one approach, or use more than one in the same service?

### Q1.5 [M] — Database Providers

**What is an EF Core database provider, and how can provider differences affect application behavior?**

- How can translation support, data types, migrations, transactions, concurrency tokens, and generated SQL differ?
- What should be tested against the production provider rather than assumed to be portable?

### Q1.6 [M] — EF Core and the Data-Access Layer

**How is EF Core different from an application's data-access layer, and what responsibilities belong in each?**

- When is direct use of `DbContext` in an application use case reasonable?
- What concrete value should an additional abstraction provide before you introduce it?

### Q1.7 [S] (Scenario) — Choosing a Data-Access Technology

**Scenario:** A new service needs transactional updates, several complex read queries, and a latency-sensitive reporting endpoint.

**Question:** How would you choose between EF Core, Dapper, and raw ADO.NET for these workloads?

- What evidence would you gather about query complexity, throughput, maintainability, team skills, and database behavior?
- How would you avoid choosing solely from microbenchmarks or assuming one technology must serve every query?

### Q1.8 [S] — Persistence Ignorance

**What does persistence ignorance mean in practice, and which compromises arise when mapping a rich domain model with EF Core?**

- How can private setters, backing fields, constructor binding, navigation encapsulation, and ORM conventions help or constrain the design?
- How would you distinguish an acceptable persistence concern from one that undermines domain invariants?

---

## 2. DbContext & DbSet

### Q2.1 [J] — DbContext Responsibilities

**What is a `DbContext`, and what responsibilities does it coordinate during a unit of database work?**

- Discuss the model, query execution, identity map/change tracker, database connection access, and persistence through `SaveChanges`.
- Why is a context generally a short-lived unit-of-work object rather than an application-wide cache?

### Q2.2 [J] — DbSet

**What is a `DbSet<TEntity>`, and which repository-like operations does it expose?**

- How do querying, adding, attaching, updating, and removing differ?
- Why is `DbSet<TEntity>` not a full substitute for every repository design?

### Q2.3 [M] — Unit of Work and Repository

**In what sense do `DbContext` and `DbSet<TEntity>` resemble Unit of Work and Repository patterns, and where is the analogy imperfect?**

- What responsibilities are already supplied by EF Core?
- What additional behavior might justify a domain-specific repository?

### Q2.4 [M] — Context Lifetime

**Why is a scoped `DbContext` commonly used in request-based ASP.NET Core applications, and when might that lifetime be inappropriate?**

- What risks arise from singleton registration, sharing a context across requests, or creating contexts too frequently without a clear unit of work?
- Why does dependency-injection scope not make the context safe for concurrent use?

### Q2.5 [S] — Thread Safety

**Is `DbContext` thread-safe, and how should code be structured when independent database operations must run concurrently?**

- What does the “A second operation was started on this context” exception indicate, and why can it appear even when the code uses `async`/`await`?
- When would separate contexts created by `IDbContextFactory<TContext>` be appropriate?

### Q2.6 [S] — Context Factory

**When would you use `IDbContextFactory<TContext>` instead of injecting a context registered with `AddDbContext`?**

- Discuss background jobs, Blazor Server circuits, parallel independent work, and explicit context ownership.
- Who disposes a factory-created context, and how do you keep its lifetime bounded?

### Q2.7 [S] — Context Options

**What belongs in `DbContextOptions`, and which configuration choices should remain stable for the lifetime of a context type?**

- Discuss providers, connection configuration, logging, warnings, interceptors, and provider-specific options.
- How would you handle settings that vary per tenant or operation?

### Q2.8 [S] (Scenario) — Blazor Server or Background Work

**Scenario:** A Blazor Server component or long-running hosted service performs database work over a lifetime that can outlast a normal HTTP request. The context is reused and eventually throws concurrency errors or exposes stale state.

**Question:** How would you redesign context creation, ownership, and disposal?

- Where should each unit of work begin and end?
- When is a factory preferable, and how would you prevent contexts from escaping their intended scope?

---

## 3. Entity Model & Configuration

### Q3.1 [J] — Entity Types and Properties

**What are entity types and properties in the EF Core model, and how can they differ from the CLR classes and properties in the application?**

- What are shadow properties, field-only access, and keyless entity types used for?

### Q3.2 [J] — Keys and Conventions

**How does EF Core discover a primary key by convention, and when would you configure a key explicitly?**

- How do composite keys and alternate keys differ?
- When should a unique index be used instead of an alternate key?

### Q3.3 [M] — Required and Optional Properties

**How are required and optional properties represented in the EF model and database schema?**

- How do nullable reference types, value types, configuration, and existing database nullability interact?
- Why should a C# nullable annotation not be treated as a replacement for schema review?

### Q3.4 [M] — Configuration Mechanisms

**How do conventions, data annotations, and the Fluent API differ, and how does EF Core resolve overlapping configuration?**

- Why is Fluent API configuration generally the most expressive and takes precedence over conventions and data annotations?
- What configuration conventions would you establish across a large codebase?

### Q3.5 [M] — Model Building

**What is `OnModelCreating`, and how would you organize model configuration as the number of entity types grows?**

- When would you use `IEntityTypeConfiguration<TEntity>` and `ApplyConfigurationsFromAssembly`?
- How would you prevent configuration from becoming difficult to discover or review?

### Q3.6 [M] — Shadow Properties

**What is a shadow property, and when is it preferable to a CLR property?**

- How can a shadow foreign key or audit field be read, queried, and configured?
- What debugging or maintenance costs can shadow properties introduce?

### Q3.7 [S] — Value Conversions and Comparers

**What does a value converter do, and how is it different from a value comparer?**

- Give examples such as mapping an enum or strongly typed identifier to a scalar column.
- When does a mutable converted value require a comparer that defines equality, hashing, and snapshot behavior?

### Q3.8 [S] — Backing Fields and Encapsulation

**How can EF Core map private backing fields or constructor-bound entities without exposing public setters?**

- How would you configure field access and navigation fields?
- What trade-offs arise when an ORM must materialize objects that protect domain invariants?

### Q3.9 [S] — Global and Named Query Filters

**How do global query filters work, and what changed with named query filters in EF Core 10?**

- How can soft-delete and tenant filters be composed and selectively disabled?
- What risks arise when code calls `IgnoreQueryFilters`, especially for tenant isolation?

### Q3.10 [S] — Owned Entities vs. Complex Types

**How do owned entity types and complex types differ in EF Core 10, and how would you choose between them?**

- Compare identity/key semantics, ownership, tracking, navigation capabilities, and suitability for value-like objects.
- How can mapping the same CLR object instance to multiple complex properties affect updates?

### Q3.11 [L] (Scenario) — Large Model Governance

**Scenario:** A large domain has many entities, several teams, shared conventions, and recurring migration conflicts.

**Question:** How would you organize model configuration and establish rules for keys, naming, precision, indexes, relationships, and query filters?

- What belongs in reusable conventions or shared configuration versus entity-specific configuration?
- How would you validate conventions automatically and keep exceptions reviewable?

---

## 4. Relationships

### Q4.1 [J] — Relationship Cardinality

**How do one-to-one, one-to-many, and many-to-many relationships map to relational constraints and EF Core navigations?**

- What determines the principal and dependent ends of a relationship?
- How can a relationship exist in the model without both navigation properties?

### Q4.2 [M] — Foreign Keys and Navigations

**What is the difference between a foreign-key property, a reference navigation, and a collection navigation?**

- How does EF Core discover relationships when one or more of these are omitted?
- When would you expose a private collection or only a read-only view to application code?

### Q4.3 [M] — Many-to-Many Relationships

**How does EF Core map a many-to-many relationship, and when should the join entity be explicit?**

- What are skip navigations?
- When do attributes on the relationship—such as role, order, status, or created time—require an explicit join entity?

### Q4.4 [S] — Cascade Delete and Orphans

**How do cascade delete and orphan deletion differ, and how does behavior depend on relationship requiredness and database configuration?**

- What may happen to tracked dependents versus dependents not loaded into the context?
- How would you inspect and change `DeleteBehavior` when accidental deletion is possible?

### Q4.5 [S] — Relationship Fix-up

**What is relationship fix-up, and how can changing a foreign key or navigation affect the in-memory graph?**

- How can fix-up make an already-loaded navigation appear populated without another query?
- Why does fix-up not imply that every related row has been loaded?

### Q4.6 [S] — Self-Referencing Hierarchies

**How would you model a self-referencing hierarchy such as categories or organizational units, and what are the limits of straightforward navigation loading?**

- How would you query descendants, prevent cycles, and handle deep or large trees?
- When might a recursive CTE, closure table, path representation, or provider-specific feature be appropriate?

### Q4.7 [S] (Scenario) — Unexpected Dependent Deletion

**Scenario:** Deleting a required principal or removing a child from a collection unexpectedly deletes dependent rows during `SaveChanges`.

**Question:** How would you determine whether EF Core's tracked cascade behavior, orphan deletion, or a database foreign-key action caused the deletion?

- Which model metadata, migration, database constraint, and change-tracker state would you inspect?
- How would you change the model and test the intended behavior safely?

---

## 5. Querying & LINQ Translation

### Q5.1 [J] — LINQ-to-Entities

**How do you construct a query with EF Core, and what does it mean for a LINQ query to be translated to SQL?**

- How do filtering, ordering, joins, and projection differ from equivalent in-memory LINQ operations?

### Q5.2 [M] — Deferred Execution and Materialization

**What is deferred execution, and when does an EF Core query actually execute?**

- Compare `ToListAsync`, `SingleAsync`, `AsAsyncEnumerable`, and operators that only build an `IQueryable`.
- Why can repeated enumeration execute the same query multiple times?

### Q5.3 [M] — First, Single, and Find

**How do `First`/`FirstOrDefault`, `Single`/`SingleOrDefault`, and `Find` differ?**

- Which methods assert uniqueness, and what happens when zero or multiple rows match?
- Why can `Find` return a tracked entity without querying the database, and what does that imply about freshness?

### Q5.4 [M] — Async Query Execution

**When should asynchronous EF Core APIs be used, and what do they improve—and not improve?**

- Why does `async` not make a query's SQL cheaper or allow concurrent operations on the same context?
- How should cancellation tokens be propagated to database calls?

### Q5.5 [S] — Expression Trees and Translation

**How does EF Core translate LINQ expression trees, and why might semantically similar LINQ expressions translate differently?**

- Which expressions are evaluated on the client, and what is the modern restriction on client evaluation inside a query's filtering or other server-translated parts?
- How do provider capabilities and method translations affect portability?

### Q5.6 [S] — Translation Failures

**A LINQ query cannot be translated by the target provider. How would you diagnose and fix it without unintentionally pulling an unbounded result set into memory?**

- How would you isolate the unsupported expression and decide whether to rewrite it, use a supported database function, or deliberately switch to client-side processing after a bounded query?
- What correctness, index-use, and data-volume implications would you check?

### Q5.7 [S] — Generated SQL

**How would you inspect and diagnose SQL generated by EF Core?**

- What does `ToQueryString()` show, and why is it not a substitute for command logging, actual execution metrics, or an execution plan?
- How would you correlate a LINQ query with the database command observed in production?

### Q5.8 [S] — Exposing IQueryable

**What risks arise when returning `IQueryable` across application or service boundaries?**

- How can deferred execution leak data-access concerns, allow callers to compose expensive queries, or outlive the context?
- What alternatives would you use for reusable query logic and API contracts?

### Q5.9 [S] (Scenario) — Works In Memory, Fails Against the Provider

**Scenario:** A query passes unit tests over in-memory collections but fails translation—or behaves differently—when executed against the production database.

**Question:** How would you isolate whether the cause is LINQ semantics, provider translation, collation/null behavior, or test fidelity?

- What minimal query and provider-backed test would reproduce the issue?
- When would you change the query, add a provider-specific implementation, or change the test strategy?

### Q5.10 [L] — Query Review Standard

**How would you review EF Core queries for correctness and performance before they reach production?**

- What would you check about SQL shape, cardinality, indexes, projection, cancellation, tracking, parameterization, and transaction scope?
- Which concerns can be caught by code review or analyzers, and which require representative data and measurement?

---

## 6. Loading Related Data

### Q6.1 [J] — Eager Loading

**What is eager loading, and how do `Include` and `ThenInclude` affect the query?**

- When should projection be preferred over loading a complete entity graph?

### Q6.2 [M] — Explicit and Lazy Loading

**How do explicit loading and lazy loading differ, and when is each appropriate?**

- What configuration is required for lazy loading, and why does a `virtual` navigation alone not enable it?
- What hidden database activity can lazy loading introduce in loops, serializers, or templates?

### Q6.3 [S] — N+1 Queries

**What is the N+1 query problem, how would you detect it, and which alternatives might remove it?**

- Compare projection, eager loading, explicit batched loading, and carefully chosen split queries.
- Why is adding `Include` not automatically the best fix for every N+1 problem?

### Q6.4 [S] — Filtered Include

**What is a filtered `Include`, and what should be considered when using it with a tracking context?**

- How can navigation fix-up cause previously tracked entities to appear in the navigation even when they do not satisfy the filter?
- When would a fresh context or DTO projection produce more predictable results?

### Q6.5 [S] — Single vs. Split Queries

**How do single and split queries differ, and what is cartesian explosion?**

- What are the effects on row counts, round-trips, payload, memory, and consistency under concurrent writes?
- How does a transaction/isolation choice influence consistency when multiple SQL statements are used?

### Q6.6 [S] (Scenario) — A Slow Multi-Collection Query

**Scenario:** Adding several collection `Include` calls causes a large increase in returned rows and P99 latency.

**Question:** How would you use generated SQL, actual row counts, execution plans, and payload measurements to choose between projection, a single query, and a split query?

- Which changes would you test first, and how would you confirm they reduce database work rather than only move cost into application memory?

### Q6.7 [S] (Scenario) — Serialization Triggers Queries

**Scenario:** Returning entity graphs from an API triggers unexpected database commands during JSON serialization and can produce reference loops.

**Question:** How would you redesign loading and API shaping to make database access explicit and response payloads predictable?

- What role should DTO projections, explicit loading, lazy-loading configuration, and serializer settings play?

### Q6.8 [L] — Loading Policy

**How would you establish loading conventions for a large EF Core application?**

- Which kinds of queries should prefer projection, eager loading, explicit loading, or lazy loading?
- How would you detect regressions such as hidden I/O, N+1 queries, or over-fetching in code review and telemetry?

---

## 7. Change Tracking & Entity States

### Q7.1 [J] — Entity States

**What are the EF Core entity states `Added`, `Unchanged`, `Modified`, `Deleted`, and `Detached`, and how do entities enter them?**

- How does the state affect commands generated by `SaveChanges`?

### Q7.2 [J] — SaveChanges

**What does `SaveChanges`/`SaveChangesAsync` do, and what work happens before SQL commands are sent?**

- Explain change detection, command generation, transaction behavior for relational providers, and the point at which tracked states are accepted as saved.

### Q7.3 [M] — Original and Current Values

**What are original and current property values, and how can you inspect them when diagnosing an unexpected update?**

- How do original values affect concurrency checks and modified-property detection?

### Q7.4 [M] — Identity Resolution

**What is identity resolution, and why does a tracking query generally use one tracked instance for a given entity key?**

- How does identity resolution differ for tracking queries, `AsNoTracking`, and `AsNoTrackingWithIdentityResolution`?

### Q7.5 [S] — Change Detection

**How does snapshot change detection work, and when can its cost become significant?**

- How do notifications, change-tracking proxies, `DetectChanges`, and mutable property values affect detection?
- Why should disabling automatic change detection be supported by measurement and explicit correctness tests?

### Q7.6 [S] — Attach vs. Update

**How do `Attach` and `Update` differ for disconnected entities and graphs?**

- What assumptions does `Update` make about which properties and related entities should change?
- How would you implement a targeted update when only a small subset of fields is allowed to change?

### Q7.7 [S] — Disconnected Graphs

**What is a disconnected entity graph, and what risks arise when an API sends it back to be persisted?**

- Discuss over-posting, omitted children, duplicate instances with the same key, unintended inserts/deletes, and stale values.
- When would you load the existing entity and apply an allowed set of changes instead?

### Q7.8 [S] (Scenario) — No-Tracking Entity Is Modified

**Scenario:** An entity was queried with `AsNoTracking`, changed in memory, and then `SaveChanges` writes nothing.

**Question:** How would you choose between attaching and marking selected properties, reloading and applying changes, or using a set-based update?

- What information is needed to preserve concurrency checks and prevent unauthorized field updates?

### Q7.9 [S] (Scenario) — Mutable Value Is Not Detected

**Scenario:** A property contains a mutable collection or converted value object. In-place mutations are not persisted as expected.

**Question:** How would you determine whether the issue is model mapping, snapshot comparison, or change detection, and when would a `ValueComparer` be needed?

### Q7.10 [L] — Tracking Strategy at Scale

**How would you choose a change-tracking strategy for high-throughput workloads with both read-heavy and write-heavy paths?**

- When are short-lived contexts, targeted updates, no-tracking projections, batching, and bounded entity graphs most useful?
- Which optimizations would you avoid without profiling evidence?

---

## 8. Tracking Choices & Defaults

### Q8.1 [M] — No-Tracking Queries

**What does `AsNoTracking` change, and what behavior or capabilities are lost compared with a tracking query?**

- When is it suitable, and when is it unsafe to assume that a no-tracking result can later be saved automatically?

### Q8.2 [M] — No-Tracking with Identity Resolution

**How does `AsNoTrackingWithIdentityResolution` differ from `AsNoTracking`?**

- What extra work does identity resolution perform, and when could it be beneficial for a graph with repeated references?

### Q8.3 [S] — Default Tracking Behavior

**When would you configure a context to use no-tracking queries by default, and how would write use cases opt into tracking?**

- What assumptions about query composition and entity mutation make this default safe or unsafe?

### Q8.4 [S] (Scenario) — Memory Pressure on a Read Endpoint

**Scenario:** A read-only endpoint experiences high memory allocation and garbage-collection pressure as result volume grows.

**Question:** How would you distinguish tracking overhead from over-fetching, large result sets, buffering, duplicate rows, or application-level retention?

- Which measurements and query changes would you compare before deciding that `AsNoTracking` is the main fix?

### Q8.5 [S] — Long-Lived Contexts and Stale Data

**What correctness and memory problems can arise from a long-lived context, and how would you diagnose them?**

- How can identity resolution cause a query to return an already-tracked entity rather than overwrite its current values from the database?
- What lifetime and cache responsibilities belong outside the context?

### Q8.6 [L] — Tracking Conventions

**How would you define tracking conventions for a read-heavy API with a smaller number of command paths?**

- How would you balance projection-first reads, explicit tracking on writes, consistency, testability, and team-wide enforcement?

---

## 9. Projection, Query Performance & Pagination

### Q9.1 [M] — Projection

**What is projection, and why is selecting only the fields needed for a response often better than materializing full entities?**

- How does projection affect columns read, transferred data, materialization, tracking, and API coupling?

### Q9.2 [M] — DTO Projection

**How would you project query results into a DTO, and what is the difference between projecting in SQL and mapping after `ToListAsync`?**

- Why can a projection that contains only scalar values avoid entity tracking even without `AsNoTracking`?
- What can happen if the projection also contains entity instances?

### Q9.3 [S] — Server-Side vs. Client-Side Calculation

**How would you decide whether a calculation should execute in the database or in application memory?**

- Consider data volume, translation support, index use, correctness, provider behavior, and the cost of transferring intermediate results.

### Q9.4 [S] — API Boundaries and Entities

**Why can returning EF entities directly from a public API create correctness, security, and maintenance problems?**

- Discuss accidental field exposure, over-posting, navigation loading, serialization cycles, schema coupling, and response-contract stability.

### Q9.5 [S] — Parameterized Collections in EF Core 10

**How does EF Core 10's default translation of parameterized collections such as `ids.Contains(x.Id)` differ from prior versions, and how would you investigate a regression?**

- Compare multiple scalar parameters, a single JSON parameter, and constants; why can no one strategy be fastest for every cardinality and provider?
- What database parameter limits, SQL shape, plan-cache behavior, and realistic collection-size distributions would you measure?

### Q9.6 [S] — Query Tags

**What are query tags, and how can they help correlate a LINQ query with database telemetry?**

- What should and should not be placed in tags, especially when values could expose secrets or high-cardinality data?

### Q9.7 [S] — Offset and Keyset Pagination

**How do offset pagination and keyset (seek) pagination differ, and when is keyset pagination preferable?**

- Why does pagination require a fully deterministic ordering with a unique tie-breaker?
- How do concurrent inserts or deletes affect repeated requests, and what consistency guarantees are actually needed?

### Q9.8 [S] (Scenario) — Slow Later Pages

**Scenario:** An API's first page is fast, later offset pages are slow, and clients report duplicates or skipped items while new rows are inserted.

**Question:** How would you implement and validate keyset pagination for this endpoint?

- Which indexed sort keys and tie-breaker would you choose?
- How would filtering, descending order, nullable sort columns, and cursor validation affect the implementation?

### Q9.9 [L] — Pagination Standard

**How would you standardize pagination for high-volume APIs?**

- What limits, stable sort rules, cursor format, index requirements, count-query policy, and compatibility guarantees would you define?
- When is offset pagination still appropriate?

---

## 10. Bulk Data Modification

### Q10.1 [S] — ExecuteUpdate and ExecuteDelete

**How do `ExecuteUpdate` and `ExecuteDelete` differ from modifying tracked entities and calling `SaveChanges`?**

- Why do these APIs execute immediately and bypass the change tracker?
- What limitations apply to batching, generated values, navigation-based updates, and provider support?

### Q10.2 [S] — Bulk Updates and Concurrency

**How would you implement a set-based update that must also enforce a concurrency condition?**

- How can a predicate containing a key and concurrency token, followed by checking affected-row count, detect a conflict?
- What would you do about already-tracked entities whose values may now be stale?

### Q10.3 [S] — SaveChanges Batching

**How does EF Core batch commands during `SaveChanges`, and how would you tune batching for the selected provider?**

- How does command batching differ from set-based bulk modification?
- Which provider limits, statement dependencies, and round-trip measurements would you consider?

### Q10.4 [S] — Choosing a Bulk Technique

**How would you choose among tracked updates, `ExecuteUpdate`/`ExecuteDelete`, raw SQL, and a third-party bulk library for a large data modification?**

- Compare row count, per-row business logic, generated values, concurrency, transaction boundaries, provider support, and operational visibility.
- What benchmarks and correctness tests should be completed before deployment?

### Q10.5 [S] (Scenario) — Updating Millions of Rows

**Scenario:** A scheduled process must update one column across millions of records and currently loads entities into memory, then times out.

**Question:** How would you redesign the process for predictable throughput, bounded resource use, and recoverability?

- When would you choose a single set-based statement versus bounded batches?
- How would you handle locks, transaction-log growth, throttling, checkpoints, retries, and reconciliation after partial progress?

### Q10.6 [L] — Bulk Pipeline Design

**How would you design a bulk data-modification pipeline for production?**

- How would you choose batch size, idempotency strategy, checkpointing, observability, retry policy, and failure recovery?
- Which invariants must be enforced in SQL constraints or predicates because bulk APIs bypass normal entity-level workflows?

---

## 11. Context & Connection Pooling

### Q11.1 [S] — DbContext Pooling

**What does `AddDbContextPool` do, and how does it differ from `AddDbContext`?**

- Which initialization costs can pooling reduce, and why should performance be measured before enabling it?
- Why should pooled contexts be treated as reused instances whose per-request state requires particular care?

### Q11.2 [S] — Context State Reset

**What state does EF Core reset when returning a context to its pool, and what state must application code reset itself?**

- Why is `OnConfiguring` not suitable for configuring values that change between requests on a pooled context?
- What can go wrong if application code manually opens a connection or changes driver state and fails to restore it?

### Q11.3 [S] — Connection Pooling

**How does database-driver connection pooling differ from EF Core context pooling?**

- Which layer controls each pool, and which settings and metrics would you inspect?
- Why can connection-pool exhaustion occur even when individual queries are fast?

### Q11.4 [S] (Scenario) — Pool Exhaustion

**Scenario:** Requests time out while waiting for database connections, but sampled query execution times are low.

**Question:** How would you distinguish connection-pool exhaustion, database session limits, leaked/open connections, long transactions, and excessive concurrency?

- What pool wait, active connection, transaction duration, and request-concurrency evidence would you collect?
- What would you change before simply increasing the maximum pool size?

### Q11.5 [L] — Deciding Whether to Pool

**How would you decide whether context pooling is worthwhile, and what tests would you require before enabling it?**

- How would you benchmark allocation and latency in a representative, contended workload?
- How would you test initialization, disposal, connection state, mutable per-request state, and pool saturation?

### Q11.6 [A] (Scenario) — Pooling in a Multi-Tenant System

**Scenario:** A multi-tenant service wants context pooling but injects tenant-specific state into the context for global query filters.

**Question:** How would you initialize tenant state safely for each leased context, or decide not to pool it?

- How would you ensure the state is authenticated, assigned before use, and cannot survive into the next lease?
- What adversarial cross-tenant tests would demonstrate isolation?

---

## 12. Transactions

### Q12.1 [J] — SaveChanges Transactions

**What transactional guarantees does `SaveChanges` provide for a relational provider?**

- When does EF Core create a transaction, and why is a separate explicit transaction not required for every save?
- What provider or configuration differences should be verified?

### Q12.2 [M] — Explicit Transactions

**When should an application use an explicit transaction around multiple database operations?**

- How would you begin, commit, and dispose an asynchronous transaction safely?
- Why do multiple `SaveChanges` calls normally create separate transactions unless an existing transaction is used?

### Q12.3 [S] — Savepoints and Shared Transactions

**What are savepoints, and how can a transaction be shared across contexts?**

- What connection/transaction coordination is required when sharing a transaction?
- What provider caveats apply—for example, SQL Server's Multiple Active Result Sets setting and EF Core's savepoint behavior?

### Q12.4 [S] — Transactions and Remote Calls

**Why is it usually a poor design to keep a database transaction open while waiting for a remote API or message broker?**

- Discuss lock duration, connection occupancy, timeouts, partial failure, and the absence of a shared atomic transaction.
- Which alternatives—such as an outbox, durable workflow, or saga—fit different requirements?

### Q12.5 [S] — Execution Strategies and Explicit Transactions

**How do provider execution strategies retry transient failures, and why must an explicit transaction generally be executed inside the strategy's retry delegate?**

- Why must the retried unit of work be repeatable, and what happens if retrying only the final command is insufficient?
- How would you handle side effects and entity state when an attempt fails?

### Q12.6 [S] — Unknown Commit Outcome

**What is the commit-unknown problem, and how would you make an operation recoverable when the client loses its connection during commit?**

- How can a client fail to know whether the database committed even when a retry is available?
- What role can an idempotency key, unique constraint, operation record, or verification query play?

### Q12.7 [L] — Transaction Boundary Design

**How would you choose transaction boundaries for a multi-step business workflow?**

- Which consistency invariants require one local transaction, and which can tolerate eventual consistency?
- How would you limit transaction duration and document retry and compensation behavior?

---

## 13. Optimistic Concurrency

### Q13.1 [M] — Optimistic Concurrency

**What is optimistic concurrency, and how does it differ from pessimistic locking or relying only on transaction isolation?**

- What assumptions make optimistic concurrency appropriate?
- Which race conditions are not solved by a concurrency token alone?

### Q13.2 [M] — Concurrency Tokens

**How does EF Core use a concurrency token when updating or deleting an entity?**

- How can a token be configured with `[ConcurrencyCheck]` or Fluent API?
- Why does the database/provider determine how the token is stored and changed?

### Q13.3 [S] — SQL Server rowversion

**How does SQL Server `rowversion` work with EF Core, and why should it not be treated as a timestamp or business sequence?**

- How does the generated value participate in an update's concurrency predicate?
- What provider-neutral alternative would you use where `rowversion` is not available?

### Q13.4 [S] — Handling Conflicts

**What causes `DbUpdateConcurrencyException`, and how would you handle a conflict?**

- When would you choose store wins, client wins, or an explicit merge?
- Why should an API not blindly retry the same stale values without re-evaluating business intent?

### Q13.5 [S] (Scenario) — Lost Update

**Scenario:** Two users load the same record. The second save overwrites the first user's change without warning.

**Question:** How would you add concurrency protection and expose conflicts through the API contract?

- How would you test a true interleaving of two independent contexts?
- What response would let a client reload, compare, or merge the current state?

### Q13.6 [S] — Concurrency Tokens vs. Isolation Levels

**How do concurrency tokens and transaction isolation levels address different consistency problems?**

- What anomalies can occur under common isolation levels?
- When could a transaction require stronger isolation even when every updated row has a concurrency token?

### Q13.7 [L] (Scenario) — Collaborative Editing

**Scenario:** Multiple users can edit different fields of a shared document, and rejecting every concurrent update would be disruptive.

**Question:** How would you design concurrency and merge behavior beyond a single row-level token?

- Which changes can be merged safely, which conflict at the business level, and where should conflict resolution live?
- How would you preserve auditability and prevent silent data loss?

---

## 14. Raw SQL

### Q14.1 [M] — Querying with Raw SQL

**When would you use `FromSql` or `FromSqlRaw` rather than LINQ, and how do you parameterize values safely?**

- What requirements apply to the result shape for entity queries versus keyless/read models?
- Which LINQ operations can be composed over a raw SQL query, and what SQL-shape limitations may prevent composition?

### Q14.2 [M] — Executing Commands

**How would you execute SQL that does not return entity results, and how do the interpolated and raw execution APIs differ?**

- Why should values be parameters rather than concatenated SQL text?
- How should return codes, affected-row counts, transactions, and cancellation be handled?

### Q14.3 [S] — SQL Injection and Dynamic SQL

**How do EF Core raw SQL APIs help prevent SQL injection, and which common patterns defeat that protection?**

- Why cannot a database parameter stand in for a table name, column name, or sort direction?
- How would you safely build dynamic SQL identifiers using allowlists and provider-appropriate quoting?

### Q14.4 [S] — Maintainable Raw SQL

**How would you decide whether a difficult query belongs in LINQ, raw SQL, a stored procedure, or Dapper?**

- How would you maintain parameterization, result mapping, observability, and tests as the SQL evolves?

### Q14.5 [L] — Raw SQL Governance

**How would you establish a review standard for raw SQL across a large codebase?**

- What rules would cover injection, least privilege, query plans, schema dependencies, timeouts, cancellation, logging, and provider lock-in?
- Which exceptions would require explicit review or benchmark evidence?

---

## 15. Migrations & Schema Evolution

### Q15.1 [J] — Migration Basics

**What is an EF Core migration, and how do model changes, migration files, and the model snapshot relate to one another?**

- How are migrations generated, reviewed, and applied?
- Why does editing the current model not automatically change an existing production schema?

### Q15.2 [J] — Migrations vs. EnsureCreated

**How do `EnsureCreated` and migrations differ, and why should they not be mixed for the same managed schema lifecycle?**

- Which use cases are suited to `EnsureCreated`?
- How can a database created without migration history be moved safely to a migration-managed schema?

### Q15.3 [M] — Reviewing Migrations

**What should you inspect in a generated migration before applying it?**

- Consider data loss, defaults, nullability, indexes, constraints, table rebuilds, locks, and compatibility with the deployed application version.
- Why is a successful migration on a small staging dataset not sufficient evidence for production safety?

### Q15.4 [S] — Deployment Artifacts

**What are idempotent migration scripts and migration bundles, and how do they differ operationally?**

- What are the benefits and risks of applying migrations from a controlled deployment step rather than automatically at application startup?
- How would you handle credentials, approval, execution identity, logging, and rollback planning?

### Q15.5 [S] (Scenario) — Concurrent Startup Migrations

**Scenario:** Several application instances call `Database.Migrate()` during startup while a deployment is scaling out.

**Question:** What race, privilege, availability, and release-order risks exist, and how would you design the migration process instead?

- How would you ensure one controlled schema change and verify that application instances remain compatible during rollout?

### Q15.6 [S] (Scenario) — A Migration Locks a Large Table

**Scenario:** A migration succeeds in staging but blocks production traffic while altering a large table.

**Question:** How would you assess the operation's lock behavior and redesign the deployment for reduced risk?

- What would you inspect in the generated SQL and provider documentation?
- How would you use phased changes, online index operations where supported, backfill jobs, and production-like rehearsal?

### Q15.7 [S] (Scenario) — Zero-Downtime Required Column

**Scenario:** A non-null column must be added to a large table while old and new application versions run concurrently.

**Question:** Describe an expand-and-contract sequence that introduces the column, backfills existing rows, validates the data, and eventually enforces the constraint.

- How would you batch and monitor the backfill?
- What compatibility, rollback, and roll-forward decisions must be agreed before release?

### Q15.8 [L] — Production Migration Pipeline

**How would you design a production migration pipeline for a high-availability system?**

- What would you automate for script generation, review, rehearsal, lock/timeout checks, approval, backups, deployment order, and post-deployment validation?
- How would you govern destructive changes across multiple teams and services?

---

## 16. Advanced Mapping

### Q16.1 [S] — Complex Types and Owned Entities

**How do complex types differ from owned entity types, and which domain concepts are good candidates for each?**

- Compare identity, keys, relationships, lifecycle, tracking, and persistence representation.
- How would immutability or shared CLR instances affect your model choice?

### Q16.2 [S] — JSON Mapping

**How can EF Core map structured values into JSON columns, and how does mapping a complex type to JSON differ from storing serialized JSON through a value converter?**

- Which querying and update capabilities depend on EF Core version, provider, and database version?
- How would you validate generated SQL and migrations for the selected database?

### Q16.3 [S] — Table Splitting and Entity Splitting

**What are table splitting and entity splitting, and when might each be useful?**

- How do they differ in physical storage and entity mapping?
- What constraints or query costs make these patterns more complex than ordinary table mapping?

### Q16.4 [S] — Temporal Tables

**What is a temporal table, and how can EF Core query historical versions of a row?**

- Which responsibilities remain database/provider-specific?
- How would you distinguish temporal history from an application audit log or domain event log?

### Q16.5 [S] (Scenario) — Soft Delete and Tenant Filters

**Scenario:** An entity uses both a soft-delete filter and a tenant filter. Administrative tooling must sometimes include deleted records without weakening tenant isolation.

**Question:** How would you compose named filters in EF Core 10 and design the exceptional query path safely?

- What happens when filters are disabled, and what authorization and auditing controls should guard that operation?

### Q16.6 [S] (Scenario) — Modeling Flexible Attributes

**Scenario:** User-defined attributes change frequently but some fields must be filtered, sorted, validated, and indexed.

**Question:** How would you choose between normalized tables, JSON mapping, primitive collections, or a separate search/read store?

- Which query patterns, data integrity rules, indexing options, migration costs, and provider capabilities drive the choice?

### Q16.7 [L] — Mapping Standards

**How would you establish domain-wide guidance for value objects, complex types, owned entities, JSON columns, and normalized relational tables?**

- What evidence would justify a denormalized representation?
- How would you prevent provider-specific conveniences from silently becoming portability or operational constraints?

---

## 17. Inheritance Mapping

### Q17.1 [M] — Inheritance in the EF Model

**How does EF Core map inheritance hierarchies, and what domain or schema requirements justify using inheritance in persistence?**

- How would you distinguish a useful polymorphic domain model from a hierarchy introduced only to reduce duplicate properties?

### Q17.2 [S] — TPH, TPT, and TPC

**Compare table-per-hierarchy (TPH), table-per-type (TPT), and table-per-concrete-type (TPC) mapping.**

- How do joins, discriminator columns, nullability, duplicated columns, indexes, uniqueness constraints, and polymorphic queries differ?
- Why is neither row count nor strategy name alone enough to predict the fastest design?

### Q17.3 [S] (Scenario) — Choosing an Inheritance Strategy

**Scenario:** A large hierarchy has dozens of concrete types. Most queries target one subtype, while some reports query across the hierarchy.

**Question:** What workload evidence and schema requirements would drive the choice among TPH, TPT, TPC, or a different relational model?

- Which representative queries and write paths would you benchmark?
- How would you validate query plans, migrations, and performance after release?

### Q17.4 [L] — Inheritance at Scale

**How would you evaluate whether a large EF Core inheritance hierarchy remains maintainable as the domain grows?**

- When would separate aggregates, composition, explicit tables, or read models be better than persistence inheritance?

---

## 18. Resilient Transactions & Distributed Consistency

### Q18.1 [S] — Retryable Operations

**How do EF Core provider execution strategies handle transient failures, and what makes a database operation safe to retry?**

- Which failures should not be retried, and how can retry amplification worsen an outage?
- How do explicit transactions alter the retry boundary?

### Q18.2 [S] — Idempotency

**What is an idempotent operation, and how would you implement idempotency for a write endpoint that clients may retry after a timeout?**

- How would you scope and persist an idempotency key, handle concurrent duplicate requests, and return the original outcome?
- Why is an in-memory deduplication cache insufficient for durable protection?

### Q18.3 [S] (Scenario) — Duplicate Side Effect After Retry

**Scenario:** A payment-related transaction is retried after a timeout and creates a duplicate order or triggers a duplicate downstream effect.

**Question:** How would you determine whether the commit outcome is unknown, and redesign the operation to be safely repeatable?

- Which effects belong in a local transaction, and which need a durable idempotency record or outbox?

### Q18.4 [S] — Transactional Outbox

**What problem does the transactional outbox solve, and how would you implement it with EF Core?**

- How should the business state change and outbox record be committed atomically?
- How would a dispatcher claim, publish, retry, and mark records while tolerating a crash after publish but before acknowledgement?
- Why should consumers still be idempotent?

### Q18.5 [S] — Domain Event Timing

**When should domain events be collected and dispatched relative to `SaveChanges`, and what consistency trade-offs do the alternatives introduce?**

- Compare in-process handlers before/after persistence with publishing integration events through an outbox.
- How would you handle a handler failure when the database transaction has already committed?

### Q18.6 [S] — Idempotent Consumers

**How would you make a message consumer idempotent when the same message may be delivered more than once?**

- What should be stored transactionally with the consumer's business update?
- How would you handle message identity, retention, concurrent duplicate delivery, and replay?

### Q18.7 [L] — Reliable Distributed Workflow

**How would you design consistency for a workflow that spans a database, a message broker, and one or more remote services?**

- What belongs in a local transaction, an outbox/inbox, or a saga with compensating actions?
- How would you define observability, recovery procedures, and business-level invariants?

### Q18.8 [A] (Scenario) — Local Transaction, Outbox, or Saga

**Scenario:** A cross-service workflow must coordinate order creation, inventory reservation, and payment authorization, with partial failures and uncertain response times.

**Question:** Choose an approach—or a combination of approaches—and justify the consistency, latency, operational, and recovery trade-offs.

- Which failure cases would you model explicitly before implementing it?
- How would you migrate incrementally from a system that currently performs remote calls inside a local transaction?

---

## 19. EF Core 10 Advanced Features

### Q19.1 [S] — LINQ LeftJoin and RightJoin

**How do the .NET 10 LINQ `LeftJoin` and `RightJoin` operators work with EF Core 10, and how do they compare with the older `GroupJoin`/`SelectMany`/`DefaultIfEmpty` pattern?**

- What provider translation and query-shape limitations would you verify?
- When might rewriting a right join as a left join with reversed inputs make the query easier to read?

### Q19.2 [S] — Parameterized Collection Translation

**What changed in EF Core 10's default translation of parameterized collections, and how would you choose a translation strategy for a real workload?**

- Compare plan quality for different list cardinalities with query-plan reuse and SQL/parameter limits.
- How would you use measurements to decide whether the default, JSON parameter, or constants work best for a particular provider/query?

### Q19.3 [S] — JSON Complex Types and Set-Based Updates

**What EF Core 10 capabilities exist for complex types mapped to JSON, including set-based updates, and what depends on the database provider?**

- How would you verify translation of nested property updates and guard against provider-specific behavior changes?

### Q19.4 [S] — Named Query Filters

**How do EF Core 10 named query filters improve models that combine tenant isolation and soft deletion?**

- How would you selectively disable a filter without accidentally disabling a required security boundary?

### Q19.5 [S] — EF Core 10 Upgrade Validation

**Which EF Core 10 feature changes could affect an existing application's SQL or behavior, and how would you validate them before upgrading?**

- Consider parameterized collections, joins, split-query ordering, JSON mapping/update behavior, filters, provider support, and generated migrations.

### Q19.6 [L] (Scenario) — Feature Adoption

**Scenario:** A team wants to adopt several EF Core 10 features at once across services with different database providers.

**Question:** How would you decide which features to adopt first and how to introduce them without adding unnecessary risk?

- Which benefits are available from EF Core itself versus a database/provider-specific capability?
- How would you use compatibility tests, benchmarks, feature flags, and staged rollout to sequence adoption?

> **Scope note:** Vector search is not a universal EF Core 10 capability. Treat it as a provider/database-specific design decision and evaluate it under provider and version strategy rather than assuming that EF Core 10 itself guarantees support.

---

## 20. Interceptors & Diagnostics

### Q20.1 [S] — Interceptors vs. Middleware

**What is an EF Core interceptor, how does it differ from logging or ASP.NET Core middleware, and when is interception appropriate?**

- Which EF operations can be intercepted, and when is observation preferable to changing behavior?
- What risks arise when interceptors contain business logic or silently rewrite commands?

### Q20.2 [S] — Interceptor Types

**How would command, connection, transaction, and `SaveChanges` interceptors differ in purpose?**

- Which cross-cutting concerns fit each type, and which concerns should be implemented elsewhere?
- How would you prevent an interceptor from introducing unexpected extra queries or recursive behavior?

### Q20.3 [S] — Diagnostics and Logging

**How do EF Core logging, diagnostic events, `DiagnosticListener`, interceptors, and OpenTelemetry differ, and how would you choose among them?**

- Which signals would you collect for command duration, failures, connection waits, retries, and query correlation?
- How would you manage cardinality and overhead in production telemetry?

### Q20.4 [S] (Scenario) — Sensitive Values in Diagnostics

**Scenario:** Database command logs help diagnose an incident but contain email addresses, tokens, or other sensitive values.

**Question:** How would you retain useful diagnostic context while preventing sensitive-data exposure?

- Which logging options expose parameter values, and how would you redact or omit them?
- How would you test logs, traces, exception paths, and dashboards for leakage?

### Q20.5 [L] — Team-Wide Observability

**How would you establish a common EF Core diagnostics standard across teams?**

- What metrics, traces, query identifiers, slow-query thresholds, and sampling rules would you require?
- How would the standard help distinguish application overhead, connection-pool waits, database execution time, and excessive query count during an incident?

---

## 21. Security

### Q21.1 [S] — SQL Injection

**How does EF Core normally parameterize LINQ queries, and which raw SQL patterns can reintroduce SQL injection?**

- Why are parameterized values different from dynamic identifiers such as table names or sort expressions?
- What safe allowlist and review patterns would you enforce for dynamic SQL?

### Q21.2 [S] — Sensitive Data Logging

**What can sensitive-data logging reveal, and how would you control it across development, test, and production environments?**

- What information can appear in logs, traces, exception messages, query tags, or support dumps?
- How would you ensure production diagnostics remain useful without logging secrets or personal data?

### Q21.3 [S] — Database Least Privilege

**How would you apply least privilege to an application's database identity?**

- Why should runtime permissions differ from migration/deployment permissions where practical?
- How would you limit permissions for read-only workloads, administrative operations, and tenant-specific access?

### Q21.4 [S] — Tenant Isolation

**Why are EF Core global query filters useful defense in depth for multi-tenancy but insufficient as the sole security boundary?**

- Which raw SQL, filter-disabling, bulk-update, or incorrectly scoped paths require extra care?
- When would database row-level security, separate schemas, databases, credentials, or other isolation controls be justified?

### Q21.5 [S] — Connection String and Secret Management

**How should database connection strings and credentials be supplied, protected, rotated, and audited?**

- What belongs in local development configuration versus a production secret manager?
- How would you avoid leaking credentials through logs, diagnostics, build artifacts, or connection-string parsing errors?

### Q21.6 [S] — Auditing Data Changes

**How would you design an audit trail for changes made through EF Core?**

- What should be captured about actor, timestamp, operation, and changed values, and how would you protect sensitive fields?
- What changes can bypass a `SaveChanges`-based audit mechanism, including set-based updates or direct SQL?
- When is database-native auditing more appropriate?

### Q21.7 [L] — Security Standards

**How would you establish EF Core security standards for a production codebase?**

- Which checks would cover SQL injection, tenant scoping, least privilege, secret handling, audit coverage, filter bypasses, and sensitive-data logging?
- How would standards be enforced through code review, automated tests, static analysis, and incident review?

---

## 22. Testing

### Q22.1 [M] — Why Use the Real Provider?

**Why should important EF Core behavior be tested against the production database provider, and what can an in-memory collection or the EF Core InMemory provider fail to reproduce?**

- Consider SQL translation, relational constraints, transactions, collation, null semantics, generated values, and provider-specific behavior.

### Q22.2 [S] — InMemory and SQLite Trade-offs

**When is the EF Core InMemory provider appropriate, and what are the limits of SQLite as a substitute for SQL Server or PostgreSQL?**

- Which tests need the actual production engine or a compatible Testcontainer?
- Why is a passing test suite not proof that production query plans or locking behavior will match?

### Q22.3 [S] — Testcontainers and Isolation

**How would you use Testcontainers or an equivalent ephemeral database approach for integration tests?**

- How would you isolate tests using databases, schemas, transactions, cleanup, or unique test data?
- What causes parallel-test collisions and nondeterministic outcomes?

### Q22.4 [S] — Migration Testing

**How would you test EF Core migrations from a supported previous schema to the new schema?**

- What would you verify about data preservation, generated SQL, deployment ordering, rollback limitations, and large-table behavior?
- How would you test both an empty database and a populated production-like database?

### Q22.5 [S] — Concurrency and Query Translation Tests

**How would you test optimistic concurrency, query translation, and provider-specific behavior reliably?**

- Why should concurrency tests use independent contexts and controlled interleavings?
- Which assertions should check returned data and affected rows rather than exact SQL text that may change between patch versions?

### Q22.6 [S] (Scenario) — Works Locally, Fails in CI

**Scenario:** EF Core integration tests pass locally but fail intermittently in CI.

**Question:** How would you distinguish timing and parallelism problems from provider/version drift, database readiness, shared test data, migrations, and environment configuration?

- Which logs and reproduction techniques would you use?
- What changes would make the tests deterministic without hiding real concurrency defects?

### Q22.7 [L] — Testing Strategy

**How would you design a layered testing strategy for a large EF Core application?**

- Which logic belongs in unit tests, which behavior requires provider-backed integration tests, and what needs migration, load, or resilience tests?
- What should be automated in CI and as a pre-production gate?

---

## 23. Data-Access Architecture & Domain Modeling

### Q23.1 [S] — Direct DbContext vs. Repositories

**When is it appropriate to use EF Core directly in an application use case, and when does a repository abstraction add meaningful value?**

- What should a repository protect or express beyond forwarding methods to `DbSet`?
- How can unnecessary abstractions make queries harder to compose or hide important EF Core behavior?

### Q23.2 [S] — Generic Repositories

**What are the limitations of a generic repository over every entity type?**

- How might it struggle to express aggregate-specific behavior, projections, query composition, or set-based operations?
- What measurable benefits would justify keeping such an abstraction?

### Q23.3 [S] — Query Objects and Specifications

**What are query objects and specification patterns, and when do they improve data-access design?**

- How would you keep shared filtering or authorization rules reusable without building a difficult-to-understand expression framework?

### Q23.4 [S] — Aggregates and Value Objects

**How should aggregate boundaries and value objects influence EF Core mapping and persistence operations?**

- How do private backing fields, constructors, encapsulated collections, owned types, and complex types support domain modeling?
- Which invariants should be enforced in domain methods, application workflows, or database constraints?

### Q23.5 [S] (Scenario) — Reporting vs. Aggregate Persistence

**Scenario:** A reporting endpoint requires joins and aggregates across several entities but has no need to load or modify the corresponding domain aggregate.

**Question:** Would you use EF Core projection, a query object, raw SQL, Dapper, or a dedicated read model? Justify the choice.

- How would you balance clarity, query plans, testability, ownership, and consistency requirements?

### Q23.6 [S] — CQRS and Read Models

**What problem does CQRS solve, and when does separating command handling from read projections add value?**

- Does CQRS require separate databases or different ORM technologies?
- What costs arise from duplicated models, projection maintenance, eventual consistency, and operational complexity?

### Q23.7 [S] — Domain Events and Persistence

**How do domain events differ from integration events, and how should persistence timing affect their dispatch?**

- How would you avoid losing an integration event if the process crashes after a database commit?
- How would you test invariants and failure paths without coupling the domain model to EF Core APIs?

### Q23.8 [S] (Scenario) — Encapsulated Aggregate

**Scenario:** An aggregate exposes methods and read-only child collections to protect invariants, but simple property setters would make EF Core mapping easier.

**Question:** How would you map the aggregate while preserving encapsulation, and what compromises are acceptable?

- How would you test that materialization and persistence do not bypass domain invariants?

### Q23.9 [L] — Data-Access Architecture

**How would you design and govern data access for a complex application with transactional writes, reporting queries, and several teams?**

- Where would you allow direct EF Core use, domain repositories, query abstractions, raw SQL, or separate read models?
- What standards would you enforce for transaction boundaries, performance, security, testing, and ownership?

### Q23.10 [A] (Scenario) — Choosing a Persistence Strategy

**Scenario:** A platform has multiple workloads with different latency, throughput, query complexity, and data-consistency requirements.

**Question:** How would you decide where EF Core is sufficient and where Dapper, ADO.NET, stored procedures, or a separate read store may be justified?

- What evidence would you collect before adopting multiple data-access approaches?
- How would you govern exceptions and prevent the platform from fragmenting into inconsistent patterns?

---

## 24. Multi-Tenancy

### Q24.1 [S] — Tenancy Models

**Compare shared tables with a tenant key, schema-per-tenant, and database-per-tenant designs.**

- How do isolation, cost, scaling, migration coordination, backup/restore, noisy-neighbor effects, and data residency differ?
- Why can a hybrid strategy be appropriate when tenant sizes vary widely?

### Q24.2 [S] — Tenant-Aware Context Creation

**How would you make EF Core context creation and connection selection tenant-aware?**

- How would you derive tenant identity from trusted authentication or server-side context rather than an untrusted request field?
- Which model-cache, connection-string, pooling, and context-lifetime issues must be considered?

### Q24.3 [S] — Query Filters and Isolation

**How would you implement tenant query filters, and why are they not sufficient as the only isolation mechanism?**

- How should writes validate the tenant key, including when the tenant identifier is not part of the incoming DTO?
- How would you secure raw SQL, bulk operations, background jobs, administrative queries, and filter-bypass code?

### Q24.4 [S] (Scenario) — Cross-Tenant Leakage

**Scenario:** A SaaS application occasionally returns rows belonging to another tenant. The defect appears only under concurrent load.

**Question:** How would you investigate context reuse, mutable tenant state, pooled contexts, filters, query caching, and database-level controls?

- Which tests would attempt cross-tenant access under concurrent requests?
- What defense-in-depth controls would reduce the impact of another application bug?

### Q24.5 [S] (Scenario) — Large and Small Tenants

**Scenario:** A service has a few very large tenants and thousands of small tenants, with different isolation, performance, backup, and residency requirements.

**Question:** How would you choose a tenancy model or hybrid placement strategy, and how would you migrate large tenants with minimal downtime?

- What would you measure about workload distribution, operational cost, migration effort, and isolation needs?

### Q24.6 [S] — Tenant Lifecycle Operations

**How would you design per-tenant backup/restore, deletion, data residency, and schema migration processes?**

- How would you verify the scope of a restore or deletion so it cannot affect other tenants?
- What audit, retention, legal-hold, and operational controls would you require?

### Q24.7 [L] — Multi-Tenant Architecture Review

**How would you review a multi-tenant EF Core architecture for isolation, maintainability, cost, and operational safety?**

- What threat model, cross-tenant test matrix, pool-state checks, and recovery exercises would you require before launch?

---

## 25. Performance Engineering

### Q25.1 [S] — Common Performance Problems

**What are common EF Core performance problems, and how would you distinguish them from database or infrastructure bottlenecks?**

- Consider N+1 queries, over-fetching, tracking overhead, bad SQL, missing indexes, plan regressions, connection waits, lock contention, and application-level memory retention.

### Q25.2 [S] — Workload-Level Analysis

**How would you analyze database workload at the application and database levels?**

- Which metrics would you inspect for query count, duration, rows read/returned, query plans, waits, pool utilization, allocations, and tail latency?
- How would you avoid optimizing a single query while ignoring total workload cost?

### Q25.3 [S] — Baselines and Regressions

**How would you establish a reliable performance baseline and detect query regressions over time?**

- What would you capture about representative data, parameter distributions, concurrency, cache state, database version, and provider version?
- How would you avoid treating noisy microbenchmarks as production truth?

### Q25.4 [S] — Query Store and Plan History

**How can Query Store or a provider-equivalent tool help diagnose query performance regressions?**

- How would you compare old and new plans, parameter sensitivity, row estimates, and waits?
- What actions would you take before forcing a plan or changing an EF query?

### Q25.5 [S] — Realistic Data and Load Tests

**How would you create realistic EF Core performance tests, and why can uniform or tiny test datasets be misleading?**

- How do skewed tenant sizes, hot keys, nullable values, collection cardinality, data growth, and concurrency affect plans and outcomes?
- How would you distinguish load tests from soak tests?

### Q25.6 [S] — Compiled Models and Queries

**What are compiled models and compiled queries, which costs can they reduce, and when are they worth considering?**

- How would you tell model startup cost from database query latency?
- What maintenance, model-change, and parameterization constraints should be benchmarked?

### Q25.7 [S] (Scenario) — Database Load Grows Faster Than Traffic

**Scenario:** Database CPU and query volume grow faster than request traffic, but no single slow query explains the increase.

**Question:** How would you investigate per-request query count, chatty access, retries, polling, background jobs, plan changes, missing indexes, and retention-related workload?

- How would you identify the highest-impact fix and verify it against a baseline?

### Q25.8 [S] (Scenario) — Dashboard Regression

**Scenario:** A dashboard endpoint that was fast last month now takes several seconds, with a large increase in P99 latency.

**Question:** How would you compare the workload and execution plans between the good and bad periods?

- What would you measure before and after making changes?
- How would you distinguish a query regression from data growth, parameter skew, pool contention, or downstream bottlenecks?

### Q25.9 [S] — Performance Budgets

**How would you establish query, connection, and response-time budgets for an EF Core service?**

- How would budgets account for tail latency, query count, result size, retries, and business-critical workflows?

### Q25.10 [L] — Incident-Led Performance Investigation

**How would you lead a production EF Core performance investigation from symptom to verified fix?**

- How would you form and test hypotheses, prioritize changes, coordinate app/database teams, and communicate residual risk?

### Q25.11 [A] — Performance Engineering Practice

**How would you establish a performance engineering practice for data access across multiple teams and services?**

- What benchmarks, workload fixtures, dashboards, regression gates, capacity planning, and ownership practices would you standardize?

---

## 26. Provider & Version Strategy

### Q26.1 [S] — Provider Capabilities

**How do provider capabilities affect EF Core modeling and querying, and how would you keep provider-specific functionality explicit?**

- Consider JSON updates, full-text search, vector search, temporal tables, generated columns, bulk behavior, and migration features.
- Why should vector search be evaluated as a provider/database capability rather than assumed to be universally built into EF Core?

### Q26.2 [S] — Version Alignment

**How should the EF Core version, provider package, database engine version, .NET target, and design-time tooling be aligned?**

- What problems can arise when a provider does not support the EF Core major version in use?
- How would you verify compatibility rather than relying only on successful package restore?

### Q26.3 [S] — Breaking Changes

**How would you evaluate and test EF Core major-version breaking changes before upgrading?**

- What would you compare in generated SQL, model validation, change tracking, migrations, query translation, and provider behavior?

### Q26.4 [S] — Patch Adoption

**What policy would you use for adopting EF Core and provider patch releases in production?**

- How would you balance security fixes, bug fixes, provider compatibility, regression testing, and release cadence?

### Q26.5 [S] (Scenario) — EF Core 8 to 10 Upgrade

**Scenario:** A critical service must move from EF Core 8 to EF Core 10 while feature development continues.

**Question:** How would you plan compatibility checks, representative query tests, migration validation, performance baselines, and rollout/rollback?

- Which EF Core 10 changes—such as collection parameter translation, new LINQ joins, named filters, JSON update support, and split-query ordering—deserve targeted regression tests?
- How would you stage the upgrade across environments and services?

### Q26.6 [L] (Scenario) — Mixed Providers and Packages

**Scenario:** An application estate uses multiple relational providers and third-party packages, and upgrades are repeatedly blocked by version conflicts.

**Question:** How would you govern package compatibility and sequence upgrades across the estate?

- What would you standardize, and what exceptions would remain provider-specific?
- How would you prevent a shared package policy from forcing an incompatible provider upgrade?

### Q26.7 [A] — Provider Lifecycle Governance

**How would you govern EF Core and provider lifecycle across a service estate?**

- What support windows, security response targets, compatibility matrices, test suites, and upgrade deadlines would you require?

---

## 27. Modernization

### Q27.1 [S] — EF6 to EF Core Migration

**How would you plan a migration from EF6 to EF Core, and which differences can require code or behavior changes rather than a package replacement?**

- How would you inventory mappings, lazy loading, transaction patterns, raw SQL, provider features, migrations, and query behavior?
- How would you separate schema migration from ORM migration when appropriate?

### Q27.2 [S] (Scenario) — Stored-Procedure-Heavy System

**Scenario:** A legacy system relies heavily on stored procedures for complex queries and writes.

**Question:** Which procedures would you retain, wrap, or replace with EF Core, and what would drive those decisions?

- How would you create a hybrid boundary that preserves tested database logic without duplicating business rules across SQL and application code?

### Q27.3 [S] — Legacy Schema Mapping

**How would you map a legacy database schema that does not follow EF Core conventions or the current domain model?**

- Consider composite keys, naming, views, keyless types, denormalized columns, triggers, defaults, and tables without reliable primary keys.
- How would you avoid changing the schema merely to make the ORM mapping convenient?

### Q27.4 [S] — Incremental Replacement

**How would you replace a legacy data-access layer incrementally while continuing to ship features?**

- What boundaries, compatibility tests, data validation, telemetry, and rollback controls would you use?
- When is a strangler-style approach safer than a big-bang migration?

### Q27.5 [S] — Data Validation and Recovery

**How would you validate data and behavioral equivalence during a data-access migration?**

- How would you compare representative outputs, boundary cases, transaction behavior, concurrency, and query performance?
- What is the difference between rolling back application code and rolling back an irreversible schema/data change?

### Q27.6 [L] — Legacy Modernization Strategy

**How would you prioritize modernization work in a legacy data-access layer when risk, maintainability, and feature delivery all matter?**

- Which evidence would identify the best first slice?
- How would you define success beyond code replacement, including operational stability and measurable performance?

### Q27.7 [A] (Scenario) — Workload Outgrows the ORM

**Scenario:** A workload has specialized SQL requirements or throughput constraints, and the team believes EF Core has become the bottleneck.

**Question:** How would you determine whether the bottleneck is EF Core itself, the generated query, the database schema, or the surrounding workload before considering a replacement?

- Which alternatives would you benchmark and what correctness, maintainability, and operational costs would you include?
- How would you introduce a replacement incrementally if evidence supports it?

---

## 28. Code Reading & Debugging

For each snippet, explain the actual behavior, identify risks that follow from the code (and assumptions that do not), and propose a concrete correction. State any relevant provider/version assumptions.

### Q28.1 [S] (Code) — N+1 Query Pattern

**What is the query-count problem in this code, and how would you fix it?**

```csharp
var orders = await context.Orders.ToListAsync(cancellationToken);
foreach (var order in orders)
{
    var lines = await context.OrderLines
        .Where(line => line.OrderId == order.Id)
        .ToListAsync(cancellationToken);
}
```

- How many database queries are executed for a non-empty set of `N` orders?
- Would you choose a projection, `Include`, or a separate batched query for the required response, and why?

### Q28.2 [S] (Code) — Multiple Collection Includes

**What performance risks should be investigated in this query, and what alternatives would you benchmark?**

```csharp
var orders = await context.Orders
    .Include(order => order.Lines)
    .Include(order => order.Payments)
    .Include(order => order.Shipments)
    .ToListAsync(cancellationToken);
```

- Under what conditions can joining sibling collections multiply rows dramatically?
- How would projection or `AsSplitQuery()` change SQL shape, round-trips, and consistency considerations?

### Q28.3 [S] (Code) — Materializing Before Projection

**What is inefficient about this read-only query, and how would you move projection to the database?**

```csharp
var users = await context.Users
    .Where(user => user.IsActive)
    .ToListAsync(cancellationToken);

return Ok(users.Select(user => new UserDto(user.Id, user.Name)));
```

- Which columns and entities are materialized unnecessarily?
- Would `AsNoTracking()` alone solve the main issue, or is projecting before materialization more important?

### Q28.4 [S] (Code) — ExecuteUpdate and Stale Tracked State

**Why can the in-memory value remain stale after this operation, and how would you prevent subsequent code from persisting an unintended value?**

```csharp
var product = await context.Products.FindAsync([id], cancellationToken);

await context.Products
    .Where(item => item.Id == id)
    .ExecuteUpdateAsync(
        setters => setters.SetProperty(item => item.Price, 100m),
        cancellationToken);

// product.Price may still contain its previously tracked value.
```

- What are the options for reloading, clearing/discarding the context, or using a separate context?
- How do set-based updates affect concurrency checks and transaction boundaries?

### Q28.5 [S] (Code) — Disconnected Graph Update

**What risks does this update pattern introduce, and which additional protections would be needed for a safe API update?**

```csharp
public async Task UpdateAsync(Order order, CancellationToken cancellationToken)
{
    context.Update(order);
    await context.SaveChangesAsync(cancellationToken);
}
```

- What can happen to omitted or included child entities and fields that the client should not control?
- How would you load the existing record, apply allowed changes, and enforce optimistic concurrency?

### Q28.6 [S] (Code) — Read-Modify-Write Race

**What race condition can occur in this stock update, and how would you prevent overselling?**

```csharp
var product = await context.Products.FindAsync([id], cancellationToken);
product!.Stock -= quantity;
await context.SaveChangesAsync(cancellationToken);
```

- When would a concurrency token help?
- When might a conditional set-based update—checking sufficient stock in the predicate and examining affected-row count—be more appropriate?

### Q28.7 [S] (Code) — Migration at Startup

**What deployment risks are present here, and what is the purpose of `UseMigrationsEndPoint`?**

```csharp
app.UseMigrationsEndPoint();

using (var scope = app.Services.CreateScope())
{
    var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    db.Database.Migrate();
}
```

- Why is the migrations endpoint generally intended for development rather than public production exposure?
- What can happen when multiple replicas start simultaneously, and how would you move schema changes into a controlled deployment step?

### Q28.8 [S] (Code) — Lazy Loading Assumptions

**Does this code by itself guarantee lazy loading, and what API design risks could arise if lazy loading is enabled?**

```csharp
public class Order
{
    public int Id { get; private set; }
    public virtual ICollection<OrderLine> Lines { get; private set; }
        = new List<OrderLine>();
}
```

- What additional proxy configuration or `ILazyLoader` setup is needed for lazy loading?
- If serialization triggers loading, how would DTO projection and explicit query shaping make behavior predictable?

### Q28.9 [S] (Code) — Explicit Transaction and Retry Strategy

**Under a provider's retrying execution strategy, what is missing from this pattern, and how would you make the entire transaction retryable?**

```csharp
using var transaction = await context.Database
    .BeginTransactionAsync(cancellationToken);

// Perform database operations.
await context.SaveChangesAsync(cancellationToken);
await transaction.CommitAsync(cancellationToken);
```

- Why is an explicit transaction not inherently wrong, but incompatible with the default retry boundary unless the operation is structured appropriately?
- How would you handle commit uncertainty and avoid duplicating side effects on retry?

### Q28.10 [S] (Code) — SQL Injection

**What is the security vulnerability here, and how would you parameterize the query correctly?**

```csharp
var users = await context.Users
    .FromSqlRaw($"SELECT * FROM Users WHERE Email = '{email}'")
    .ToListAsync(cancellationToken);
```

- What is the difference between interpolating into a raw SQL string and using an API that converts interpolated values into parameters?
- How would you handle dynamic column names or sort directions, which cannot be supplied as ordinary value parameters?

### Q28.11 [S] (Code) — Singleton DbContext

**What lifetime and concurrency defects can this registration cause?**

```csharp
services.AddSingleton<AppDbContext>();
```

- Why is `DbContext` not thread-safe, and what stale-state or unbounded-tracking risks can arise?
- Which scoped or factory-based registration would better represent unit-of-work ownership?

### Q28.12 [S] (Code) — Tenant State and Context Pooling

**What tenant-isolation hazard is not addressed by this pooled-context registration?**

```csharp
services.AddDbContextPool<AppDbContext>(options =>
    options.UseSqlServer(connectionString));

// AppDbContext also stores a mutable TenantId field used by a query filter.
```

- Why will EF Core not automatically reset arbitrary application fields to the correct tenant value?
- How would you assign and validate tenant state for every lease, and what tests would attempt to expose leakage?

### Q28.13 [S] (Code) — Mutable Converted Value

**What information is missing before concluding that this property needs a `ValueComparer`, and how would you diagnose the issue?**

```csharp
public class Customer
{
    public int Id { get; private set; }
    public List<string> Tags { get; private set; } = new();
}

// Assume Tags is persisted using a value conversion to a scalar/JSON representation.
```

- How do conversion, snapshot copying, equality comparison, and the provider's native JSON mapping differ?
- What test would prove that an in-place collection mutation is detected and saved?

### Q28.14 [S] (Code) — Unbounded Entity Graph

**A production endpoint must return a bounded list of recent order summaries, but currently uses this query. What would you change?**

```csharp
var orders = await context.Orders
    .Include(order => order.Lines)
    .ToListAsync(cancellationToken);
```

- Which filters, deterministic ordering, page limit, projection, and cancellation behavior are missing for that requirement?
- When is including order lines justified, and when would an aggregate projection be safer?

### Q28.15 [S] (Code) — Cancellation Propagation

**What is missing from this endpoint's database call, and why does it matter under client disconnects or service overload?**

```csharp
[HttpGet]
public async Task<IActionResult> Get()
{
    var data = await context.Orders.ToListAsync();
    return Ok(data);
}
```

- How would you pass `HttpContext.RequestAborted` through the query and underlying operations?
- Why does cancellation not guarantee that every database provider immediately stops server-side work?

---

## 29. Scenario-Based Interviews

These longer scenarios are designed for a 20–40 minute discussion. They emphasize end-to-end reasoning and complement the topic-focused questions rather than repeat every definition. Ask the candidate to state assumptions, identify evidence, prioritize interventions, and define success measures.

### Q29.1 [S] (Scenario) — Query Volume and Memory Spike

**Scenario:** A reporting endpoint returns millions of rows instead of a few hundred, causing memory spikes and database load. Recent changes added several navigations and a loop over results.

**Question:** How would you determine whether the cause is N+1 access, row multiplication, missing filters, over-fetching, incorrect joins, or an unexpectedly large data set?

- What would you inspect in generated SQL, row counts, execution plans, and application allocations?
- How would you redesign the query and prevent recurrence through tests, reviews, or telemetry?

### Q29.2 [S] (Scenario) — Read-After-Write Returns Old Data

**Scenario:** A user updates a profile successfully but immediately sees the old version through the read path.

**Question:** How would you trace the write and read paths to distinguish a stale tracked entity, application cache, read replica lag, transaction visibility, or asynchronous projection delay?

- What consistency guarantee does the product require, and which fix best satisfies it?
- How would you verify that the change resolves the cause rather than merely adding another refresh?

### Q29.3 [S] (Scenario) — Database Connectivity Degrades

**Scenario:** Requests periodically fail to acquire database connections even though many individual query durations appear low.

**Question:** How would you distinguish client-side pool exhaustion from database session limits, leaked connections, long transactions, slow commands hidden by sampling, or excessive concurrency?

- Which application and database metrics would you collect?
- What would you fix before changing connection-pool limits?

### Q29.4 [S] (Scenario) — Retry Creates Duplicate Orders

**Scenario:** A client retries a payment-related request after a timeout, and two orders appear even though the first request may have committed.

**Question:** How would you make the operation recoverable under concurrent retries and an unknown commit outcome?

- Which database constraints, idempotency record, transaction boundary, and downstream idempotency mechanisms are needed?
- How would you test simultaneous retries and process failure between commit and response?

### Q29.5 [S] (Scenario) — Reliable Integration Events

**Scenario:** An order commits successfully, but the process crashes before publishing its integration event.

**Question:** How would you implement and operate a transactional outbox with EF Core?

- How would you claim and publish outbox rows, retry transient broker failures, handle a crash after publication, and clean up safely?
- What idempotency responsibilities remain with consumers?

### Q29.6 [S] (Scenario) — Multi-Tenant Data Leakage

**Scenario:** A multi-tenant query occasionally returns another tenant's records, and the problem appears only under load.

**Question:** How would you investigate tenant resolution, context lifetime/pooling, global filters, raw SQL, background jobs, and database isolation controls?

- Which concurrent cross-tenant tests and database-level guardrails would you introduce?
- How would you assess and communicate the incident's scope while preventing recurrence?

### Q29.7 [S] (Scenario) — Production Migration Incident

**Scenario:** A schema migration blocks a large production table and causes timeouts during deployment.

**Question:** How would you handle the immediate incident and redesign the migration process to avoid a repeat?

- Which lock, transaction, query, and deployment evidence would inform whether to wait, abort, or roll forward?
- How would expand-and-contract, bounded backfills, compatibility checks, and production-like rehearsal change the rollout?

### Q29.8 [S] (Scenario) — Nightly Bulk Update

**Scenario:** A nightly job updates millions of rows in one transaction, times out, and is difficult to restart safely.

**Question:** How would you choose between set-based updates, bounded batches, raw SQL, or a bulk library, while controlling locks and making progress recoverable?

- What idempotency/checkpointing scheme and validation would you use?
- How would you estimate and monitor transaction-log growth, retry cost, and partial completion?

### Q29.9 [S] (Scenario) — Memory Grows Until Restart

**Scenario:** A service's memory grows steadily over several days. EF Core is suspected, but restarting the service temporarily resolves the symptom.

**Question:** How would you distinguish a long-lived context retaining tracked entities from unbounded caches, buffered results, static references, or retained event handlers?

- What runtime counters, heap snapshots, allocation traces, and context-lifetime evidence would you collect?
- How would you prove the fix under a soak test?

### Q29.10 [S] (Scenario) — Query Plan Regression After Upgrade

**Scenario:** After an EF Core/provider upgrade, a critical query uses a worse database execution plan and latency increases substantially.

**Question:** How would you determine whether the change comes from generated SQL, parameterization, provider translation, database statistics, parameter sensitivity, or a schema/index issue?

- How would you compare before/after SQL and plans using representative parameters?
- What rollback, targeted configuration, or query rewrite would you test, and how would you prevent a recurrence?

### Q29.11 [S] (Scenario) — Shared Database and Deploy Coupling

**Scenario:** Several services share a database and EF Core model, and changes increasingly require coordinated releases.

**Question:** How would you clarify data ownership and reduce deployment coupling without a big-bang rewrite?

- What contracts, compatibility rules, expand-and-contract migrations, and ownership boundaries would you introduce first?
- When is separating the schema enough, and when does a separate datastore or service boundary become justified?

### Q29.12 [S] (Scenario) — Generic Repository Proposal

**Scenario:** A team proposes a generic repository wrapping every `DbSet` to improve testability and enforce consistency.

**Question:** How would you assess whether the abstraction creates value or simply duplicates EF Core's existing APIs?

- Which concrete requirements—policy enforcement, aggregate persistence, domain semantics, or provider independence—would justify it?
- How would you compare maintainability and test quality before and after introducing it?

### Q29.13 [S] (Scenario) — Flexible Attributes

**Scenario:** User-defined attributes change frequently, but some must be filtered, sorted, validated, and indexed; other attributes are rarely queried.

**Question:** How would you choose among normalized tables, JSON mapping, primitive collections, and a dedicated search/read store?

- How would query frequency, constraints, indexing, schema evolution, and provider support affect the decision?
- What would you review if requirements become more query-heavy next quarter?

### Q29.14 [L] (Scenario) — EF Core Upgrade Across Services

**Scenario:** A service estate must upgrade from EF Core 8 to EF Core 10 while teams continue delivering features and some services use different providers.

**Question:** How would you plan compatibility inventory, provider upgrades, regression testing, migrations, performance comparison, rollout, and recovery?

- Which version-specific SQL behaviors and features need targeted tests?
- How would you sequence pilot services, shared dependencies, and higher-risk workloads?

### Q29.15 [L] (Scenario) — Hybrid Multi-Tenant Isolation

**Scenario:** A SaaS platform has thousands of small tenants and a few very large customers asking for stricter isolation, separate backups, or data residency guarantees.

**Question:** How would you select a hybrid tenancy model and migrate a large tenant with minimal downtime?

- What measurable factors would drive tenant placement and future rebalancing?
- How would you preserve application compatibility, validate data completeness, and test tenant-specific restore and deletion?

### Q29.16 [L] (Scenario) — Business Rules in Interceptors and Filters

**Scenario:** A team wants all business rules enforced in EF Core interceptors and global query filters to ensure consistency.

**Question:** Which responsibilities belong in the domain model, application use cases, EF Core mapping/query pipeline, or database constraints—and why?

- What could be bypassed by raw SQL, bulk APIs, another service, or a different write path?
- How would you explain the role of defense in depth without turning infrastructure hooks into an opaque business-rule engine?

### Q29.17 [A] (Scenario) — Is EF Core Still the Right Tool?

**Scenario:** A workload has grown beyond its original requirements and now includes high-throughput writes, provider-specific queries, and strict tail-latency targets. The team attributes the bottleneck to EF Core.

**Question:** How would you decide whether to optimize the existing EF Core path, isolate a specific query behind raw SQL/Dapper/ADO.NET, or adopt a different persistence design?

- What evidence must distinguish ORM overhead from database plan quality, schema design, locking, network latency, and excess workload?
- How would you evaluate correctness, migration complexity, operability, team skills, and measurable gains before committing?

---