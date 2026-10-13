# Entity Framework Core 10 — Interview Question Bank

**Purpose:** A curated, interview-ready question bank covering EF Core fundamentals, mapping, querying, tracking, transactions, migrations, multi-tenancy, and production reliability for software engineers, senior engineers, technical leads, and software architects. Questions are organized by topic, progress from fundamentals to architect-level reasoning, and include realistic scenario-based questions with structured follow-ups. Main questions are independently understandable; follow-ups explore depth, trade-offs, failure modes, and production implications.

**How to use:** Levels indicate the depth of reasoning expected — [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Questions marked **(Scenario)** describe a realistic engineering situation. Questions marked **(Code)** include a snippet to read and critique. Short alternatives are optional, more conversational ways to open the same topic. This bank focuses on EF Core itself; .NET/ASP.NET Core hosting, SQL fundamentals, and general web platform topics have separate banks.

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

**Q1.1 [J]** What is object-relational mapping, and what problem does it solve?

**Q1.2 [J]** What is an entity, and how does it relate to a database table?

**Q1.3 [J]** What is EF Core, and how does it differ from EF6?

**Q1.4 [M]** How does EF Core differ from ADO.NET?

- **Q1.4.1:** What about micro-ORMs like Dapper?

**Q1.5 [M]** What is a database provider, and what are the common providers?

**Q1.6 [M]** What is the difference between EF Core and a data-access layer?

- **Q1.6.1:** When would you use one without the other?

**Q1.7 [S] (Scenario)** You are choosing a data-access technology for a new service.

- **Q1.7.1:** When would you choose EF Core versus Dapper or raw ADO.NET?
- **Q1.7.2:** What workload characteristics drive the decision?

**Q1.8 [S]** What does persistence ignorance mean in practice with EF Core, and what compromises are often required to achieve it?

---

## 2. DbContext & DbSet

**Q2.1 [J]** What is a `DbContext`, and what is its role?

**Q2.2 [J]** What is a `DbSet<TEntity>`, and how does it behave like a repository?

**Q2.3 [M]** Is `DbContext` a Unit of Work? Why or why not?

**Q2.4 [M]** Is `DbSet<TEntity>` a Repository, and what repository-like behavior does it provide?

**Q2.5 [M]** Why is `DbContext` normally scoped in ASP.NET Core?

- **Q2.5.1:** What happens if you make it singleton or transient?

**Q2.6 [S]** Is `DbContext` thread-safe?

- **Q2.6.1:** What exception occurs if you use it concurrently?
- **Q2.6.2:** How would you structure work to avoid it?

**Q2.7 [S]** When would you use `IDbContextFactory<TContext>`, and how does it differ from `AddDbContext`?

**Q2.8 [S]** What is `DbContextOptions`, and what can you configure with it?

**Q2.9 [S] (Scenario)** A `DbContext` is used concurrently by several tasks and throws "A second operation was started on this context."

- **Q2.9.1:** How should work and context ownership be structured to prevent the failure?

**Q2.10 [S] (Scenario)** You are registering a `DbContext` for a Blazor Server application.

- **Q2.10.1:** What lifetime issue exists?
- **Q2.10.2:** How would you register it safely?

**Q2.11 [L]** How would you design `DbContext` lifetime for a long-running background service?

---

## 3. Entity Model & Configuration

**Q3.1 [J]** What is an entity type, and what is a property?

**Q3.2 [J]** What is a primary key, and how does EF Core detect it by convention?

**Q3.3 [M]** What is an alternate key, and when would you configure one?

**Q3.4 [M]** What is a required property, and how does it differ from an optional property?

**Q3.5 [M]** What is a shadow property, and when would you use one?

**Q3.6 [M]** What are the three main configuration approaches in EF Core, and what is the precedence between them?

**Q3.7 [M]** What is `OnModelCreating`, and what would you configure there?

**Q3.8 [S]** How do conventions, data annotations, and the Fluent API differ?

- **Q3.8.1:** When would you choose each?

**Q3.9 [S]** What is the difference between an owned entity type and a complex type in EF Core 10?

- **Q3.9.1:** When would you choose each?

**Q3.10 [S]** What is a value conversion, and when would you use one?

**Q3.11 [S]** What is a value comparer, and when is one required?

**Q3.12 [S]** How would you map a private backing field, and why would you do that?

**Q3.13 [S]** How would you configure a global query filter, and what are named query filters in EF Core 10?

**Q3.14 [L] (Scenario)** You are structuring model configuration for a large domain with many entities.

- **Q3.14.1:** What conventions would you enforce?
- **Q3.14.2:** How would you keep configuration close to the entity while avoiding bloat?

---

## 4. Relationships

**Q4.1 [J]** What is a one-to-one relationship, and what is a one-to-many relationship?

**Q4.2 [M]** What is a many-to-many relationship, and how is it configured in EF Core?

**Q4.3 [M]** What is a foreign key, and what is a navigation property?

**Q4.4 [M]** What is a principal entity, and what is a dependent entity?

**Q4.5 [M]** What is a reference navigation, and what is a collection navigation?

**Q4.6 [S]** What is cascade delete, and how would you configure it?

**Q4.7 [S]** What is orphan removal, and when does it apply?

**Q4.8 [S]** What is relationship fix-up, and how does it affect in-memory state?

**Q4.9 [S]** What are skip navigations, and when would you use them?

**Q4.10 [S] (Scenario)** A required relationship deletion unexpectedly removes dependent rows.

- **Q4.10.1:** How would you inspect cascade behavior and model configuration?
- **Q4.10.2:** What would you change?

**Q4.11 [S]** How would you model a self-referencing hierarchy, and what query patterns would you use?

**Q4.12 [L] (Scenario)** A domain aggregate exposes only methods and hides its child collections.

- **Q4.12.1:** How would you map it without weakening encapsulation?

---

## 5. Querying & LINQ Translation

**Q5.1 [J]** How do you query entities, and what is LINQ-to-Entities?

**Q5.2 [J]** How do you filter, order, and project entities?

**Q5.3 [M]** What is deferred execution, and why does it matter?

**Q5.4 [M]** How do you materialize asynchronously, and why use `ToListAsync` instead of `ToList`?

**Q5.5 [M]** What is the difference between `First`, `Single`, and `Find`, and when would you use each?

**Q5.6 [S]** How does EF Core translate LINQ into SQL, and what is an expression tree?

**Q5.7 [S]** What is the difference between server and client evaluation, and when does client evaluation occur?

**Q5.8 [S]** How can you inspect generated SQL, and what is `ToQueryString`?

**Q5.9 [S]** What causes a LINQ query to fail translation, and how would you fix it?

**Q5.10 [S] (Scenario)** A LINQ query works in memory but fails translation when run against the database in production.

- **Q5.10.1:** How would you separate provider-translatable logic from client-side logic?

**Q5.11 [S]** What is the risk of returning `IQueryable` across architectural boundaries, and how would you prevent it?

**Q5.12 [L]** How would you review LINQ queries for translation and performance, and what would you check?

---

## 6. Loading Related Data

**Q6.1 [J]** What is eager loading, and how do you use `Include` and `ThenInclude`?

**Q6.2 [M]** What is explicit loading, and when would you use it?

**Q6.3 [M]** What is lazy loading, and what are its trade-offs?

**Q6.4 [S]** What is the N+1 query problem, and how would you detect and fix it?

**Q6.5 [S]** What is a filtered `Include`, and when would you use it?

**Q6.6 [S]** What is the difference between single and split queries, and what is cartesian explosion?

**Q6.7 [S] (Scenario)** A query with several collection `Include` calls returns millions of duplicated rows.

- **Q6.7.1:** Would projection or split queries be a better fix?
- **Q6.7.2:** How would you decide?

**Q6.8 [S] (Scenario)** A split query returns inconsistent related data during concurrent updates.

- **Q6.8.1:** How would you balance consistency and cartesian explosion?

**Q6.9 [S] (Scenario)** P99 latency increases after adding an `Include`.

- **Q6.9.1:** How would you compare row counts, SQL shape, tracking, and network payload?

**Q6.10 [S] (Scenario)** Lazy loading during JSON serialization triggers unexpected queries and reference loops.

- **Q6.10.1:** How would you change loading behavior and the API model?

**Q6.11 [L] (Scenario)** You are setting conventions for loading related data across a domain.

- **Q6.11.1:** How would you decide between eager, explicit, and lazy loading?
- **Q6.11.2:** What conventions would you set and enforce?

---

## 7. Change Tracking & Entity States

**Q7.1 [J]** What is change tracking, and what entity states does EF Core track?

**Q7.2 [J]** What is `SaveChanges`, and what does it do?

**Q7.3 [M]** What is the difference between `Added`, `Unchanged`, `Modified`, `Deleted`, and `Detached`?

**Q7.4 [M]** What are original values and current values?

**Q7.5 [M]** What is identity resolution?

**Q7.6 [S]** What is snapshot change detection, and what is its cost?

**Q7.7 [S]** What is the difference between `Attach` and `Update`, and when would you use each?

**Q7.8 [S]** What is a disconnected entity graph, and what update risks exist?

**Q7.9 [S]** How would you mark one property as modified explicitly, and when would you do that?

**Q7.10 [S] (Scenario)** Calling `Update` on a disconnected graph marks every property and child as modified.

- **Q7.10.1:** How would you prevent accidental overwrites?
- **Q7.10.2:** What would you change about how the graph is passed into the data layer?

**Q7.11 [S] (Scenario)** A no-tracking entity is modified, but `SaveChanges` writes nothing.

- **Q7.11.1:** How would you decide whether to attach it or use a targeted update?

**Q7.12 [S] (Scenario)** A long-lived context returns stale data after another process updates the database.

- **Q7.12.1:** What lifetime and tracking assumptions are wrong?
- **Q7.12.2:** How would you fix the design?

**Q7.13 [S] (Scenario)** A record with a mutable collection value object is not detected as changed.

- **Q7.13.1:** When is a `ValueComparer` required?
- **Q7.13.2:** How would you fix the model?

**Q7.14 [L]** How would you design a change-tracking strategy for a high-throughput application, and what would you avoid?

---

## 8. Tracking Choices & Defaults

**Q8.1 [M]** What is `AsNoTracking`, and when would you use it?

**Q8.2 [M]** What is `AsNoTrackingWithIdentityResolution`, and how does it differ from `AsNoTracking`?

**Q8.3 [S]** When would you set no-tracking as the default for a context, and what are the trade-offs?

**Q8.4 [S] (Scenario)** A read-only endpoint consumes excessive memory under load.

- **Q8.4.1:** How would tracking, projection, result size, and streaming affect the diagnosis?
- **Q8.4.2:** What would you change?

**Q8.5 [S]** What are the risks of a long-lived context, and how would you detect them?

**Q8.6 [S]** How would you decide between tracking and no-tracking for a specific query, and what factors matter?

**Q8.7 [L] (Scenario)** You are setting tracking defaults for a read-heavy API.

- **Q8.7.1:** What defaults would you choose?
- **Q8.7.2:** How would you enforce them consistently across the team?

---

## 9. Projection, Query Performance & Pagination

**Q9.1 [M]** What is projection, and why project instead of loading full entities?

**Q9.2 [M]** What is a DTO projection, and how does it differ from an anonymous type?

**Q9.3 [S]** What is server-side calculation, and when would you calculate in SQL versus in memory?

**Q9.4 [S]** Why should read APIs avoid returning entities directly, and what problems does it cause?

**Q9.5 [S]** What is the benefit of projecting before materialization, and how does it affect memory and network?

**Q9.6 [S] (Scenario)** A parameterized `Contains` query is fast for five IDs but slow for thousands.

- **Q9.6.1:** How would cardinality and EF Core 10 translation choices affect tuning?
- **Q9.6.2:** What would you change?

**Q9.7 [S]** What are query tags, and why would you use them?

**Q9.8 [S]** What is offset pagination, and what are its problems?

**Q9.9 [S]** What is keyset pagination, and when is it better than offset pagination?

**Q9.10 [S] (Scenario)** Offset pagination becomes slow on later pages and produces duplicates while new rows are inserted.

- **Q9.10.1:** How would you implement keyset pagination in EF Core?
- **Q9.10.2:** What tie-breaker columns would you choose?

**Q9.11 [S]** Why is deterministic ordering required for pagination, and what happens without it?

**Q9.12 [L]** How would you design pagination for a high-volume API, and what would you standardize?

---

## 10. Bulk Data Modification

**Q10.1 [S]** What is `ExecuteUpdate`, and how does it differ from tracking and saving?

**Q10.2 [S]** What is `ExecuteDelete`, and when would you use it?

**Q10.3 [S]** What are the benefits of bulk operations, and what are their limitations?

**Q10.4 [S] (Scenario)** An `ExecuteUpdate` succeeds, but already tracked entities still show old values.

- **Q10.4.1:** How would you handle tracker consistency?
- **Q10.4.2:** What would you change in the calling code?

**Q10.5 [S] (Scenario)** A high-volume update changes one column on millions of rows.

- **Q10.5.1:** Would you track entities, use `ExecuteUpdate`, raw SQL, or a bulk library?
- **Q10.5.2:** What would you measure before and after?

**Q10.6 [S]** How does batching work in `SaveChanges`, and how would you configure it?

**Q10.7 [S]** What are third-party bulk libraries, and when would you use one over built-in APIs?

**Q10.8 [L]** How would you design a bulk data modification pipeline, and what would you consider?

---

## 11. Context & Connection Pooling

**Q11.1 [S]** What is `AddDbContextPool`, and how does it differ from `AddDbContext`?

**Q11.2 [S]** What is context state reset, and why does it matter?

**Q11.3 [S]** What are tenant-state leakage risks with pooling, and how would you prevent them?

**Q11.4 [S]** What is database connection pooling, and how does it differ from context pooling?

**Q11.5 [S] (Scenario)** A pooled context leaks one tenant's query-filter state into another request.

- **Q11.5.1:** How would you redesign tenant state and context creation?
- **Q11.5.2:** How would you test for this class of leakage?

**Q11.6 [S] (Scenario)** Connection-pool exhaustion causes timeouts although individual queries are fast.

- **Q11.6.1:** Which context, transaction, and connection lifetimes would you inspect?
- **Q11.6.2:** What would you fix first?

**Q11.7 [L]** How would you decide whether to pool contexts, and what would you test before enabling pooling?

**Q11.8 [A] (Scenario)** You are designing connection and context management for a multi-tenant application.

- **Q11.8.1:** What constraints does multi-tenancy place on pooling?
- **Q11.8.2:** How would you isolate tenants without giving up pooling benefits?

---

## 12. Transactions

**Q12.1 [J]** How does `SaveChanges` use transactions?

**Q12.2 [M]** When would you use an explicit transaction, and how do you create one?

**Q12.3 [M]** What happens if you call `SaveChanges` multiple times, and how would you wrap them in a single transaction?

**Q12.4 [S]** What are savepoints, and when would you use them?

**Q12.5 [S]** How do you share a transaction across contexts, and what are the risks?

**Q12.6 [S] (Scenario)** A transaction updates the database and then calls an external API while locks remain held.

- **Q12.6.1:** What production risks does this create?
- **Q12.6.2:** How would you redesign the workflow?

**Q12.7 [S]** What is an execution strategy, and how does it interact with explicit transactions?

**Q12.8 [S] (Scenario)** A transient database fault occurs inside an explicit transaction.

- **Q12.8.1:** How must the execution strategy wrap the operation?
- **Q12.8.2:** What pattern would you use to keep the whole operation retryable?

**Q12.9 [S]** What is the commit-unknown problem, and how would you make an operation recoverable when it occurs?

**Q12.10 [L]** How would you design transaction boundaries for a complex workflow, and what would you avoid?

---

## 13. Optimistic Concurrency

**Q13.1 [M]** What is optimistic concurrency, and how does it differ from pessimistic concurrency?

**Q13.2 [M]** What is a concurrency token, and how would you configure one?

**Q13.3 [S]** What is `rowversion` in SQL Server, and how does it work with EF Core?

**Q13.4 [S]** What is `DbUpdateConcurrencyException`, and how would you handle it?

**Q13.5 [S]** What are client wins, store wins, and merge decisions, and when would you use each?

**Q13.6 [S] (Scenario)** Two users edit the same record, and the last save silently overwrites the other.

- **Q13.6.1:** How would you add optimistic concurrency?
- **Q13.6.2:** How would you handle the resulting conflict in the API?
- **Q13.6.3:** How would you test the conflict path?

**Q13.7 [S]** How do a concurrency token and a transaction isolation level differ, and when would you use each?

**Q13.8 [L] (Scenario)** You are designing concurrency for a collaborative editing feature.

- **Q13.8.1:** What would you consider beyond a single rowversion column?
- **Q13.8.2:** What would you do differently at field-level granularity?

---

## 14. Raw SQL

**Q14.1 [M]** What is `FromSql`, and how do you parameterize it?

**Q14.2 [M]** What is `ExecuteSql`, and when would you use it?

**Q14.3 [S]** What are the risks of raw SQL, and how would you mitigate them?

**Q14.4 [S]** Can you compose LINQ over raw SQL, and what are the limitations?

**Q14.5 [S]** How do you prevent SQL injection with raw SQL APIs, and what would you avoid?

**Q14.6 [S] (Scenario)** A data-heavy endpoint is difficult to express efficiently in EF Core.

- **Q14.6.1:** When would you use raw SQL or Dapper?
- **Q14.6.2:** How would you keep raw SQL maintainable and testable?

**Q14.7 [L]** How would you standardize raw SQL usage in a codebase, and what review process would you use?

---

## 15. Migrations & Schema Evolution

**Q15.1 [J]** What is a migration, and how do you create one?

**Q15.2 [J]** How do you apply and revert migrations?

**Q15.3 [M]** What is the model snapshot, and why does it matter?

**Q15.4 [M]** What is the difference between `EnsureCreated` and migrations, and when would you use each?

**Q15.5 [S]** Why should generated migrations be reviewed, and what would you check?

**Q15.6 [S]** What is an idempotent migration script, and when would you use one?

**Q15.7 [S]** What is a migration bundle, and how does it differ from a script?

**Q15.8 [S]** Where should production migrations be applied, and why not at application startup?

**Q15.9 [S] (Scenario)** Several application instances try to apply migrations during startup.

- **Q15.9.1:** What race and availability risks exist?
- **Q15.9.2:** Where should migrations run instead?

**Q15.10 [S] (Scenario)** A migration succeeds on staging but locks a large production table for minutes.

- **Q15.10.1:** How would you redesign and validate the rollout?
- **Q15.10.2:** What would you change about the migration itself?

**Q15.11 [S] (Scenario)** You must add a non-null column to a very large table with zero downtime while old and new application versions run together.

- **Q15.11.1:** What is your expand-and-contract sequence?
- **Q15.11.2:** How do you backfill and validate?
- **Q15.11.3:** What is your rollback or roll-forward plan?

**Q15.12 [L]** How would you design a migration pipeline for a production system, and what would you automate?

**Q15.13 [A] (Scenario)** You are governing schema migrations across many services and teams.

- **Q15.13.1:** What would you standardize?
- **Q15.13.2:** How would you handle destructive changes?

---

## 16. Advanced Mapping

**Q16.1 [S]** What is a complex type, and how does it differ from an owned entity?

- **Q16.1.1:** When would you use a complex type over an owned entity?

**Q16.2 [S]** What is a JSON column, and how would you map one in EF Core 10?

**Q16.3 [S]** What is table splitting, and when would you use it?

**Q16.4 [S]** What is entity splitting, and what problem does it solve?

**Q16.5 [S]** What is a temporal table, and how would you query one?

**Q16.6 [S] (Scenario)** A soft-delete filter and a tenant filter both apply to the same entity.

- **Q16.6.1:** How do named query filters in EF Core 10 help?
- **Q16.6.2:** Which operations may bypass these filters, and how would you handle them?

**Q16.7 [S] (Scenario)** An `Address` type has no identity and belongs to a customer.

- **Q16.7.1:** Would you map it as an entity, an owned entity, or a complex type?
- **Q16.7.2:** What trade-offs affect the decision?

**Q16.8 [S] (Scenario)** Flexible attributes must be queried and change frequently.

- **Q16.8.1:** Would you use normalized tables, JSON complex types, or another store?
- **Q16.8.2:** What query and validation requirements drive the decision?

**Q16.9 [L]** How would you decide between owned entities and complex types across a domain, and what trade-offs matter?

---

## 17. Inheritance Mapping

**Q17.1 [M]** What is inheritance mapping, and why would you use it?

**Q17.2 [S]** What is table-per-hierarchy, and what are its trade-offs?

**Q17.3 [S]** What is table-per-type, and what are its trade-offs?

**Q17.4 [S]** What is table-per-concrete-type, and what are its trade-offs?

**Q17.5 [S] (Scenario)** A class hierarchy can use TPH, TPT, or TPC.

- **Q17.5.1:** Which query, schema, and maintenance trade-offs determine the choice?
- **Q17.5.2:** What would you choose for a hierarchy with thousands of rows versus millions?

**Q17.6 [S]** How does inheritance affect query performance, and what would you measure?

**Q17.7 [L] (Scenario)** You are choosing an inheritance strategy for a large domain with many subtypes.

- **Q17.7.1:** What evidence would you collect before committing?
- **Q17.7.2:** How would you validate the choice in production?

---

## 18. Resilient Transactions & Distributed Consistency

**Q18.1 [S]** What is an execution strategy, and how does it handle transient failures?

**Q18.2 [S]** How do retries interact with explicit transactions, and what pattern is required?

**Q18.3 [S] (Scenario)** An execution strategy retries a payment-related transaction and duplicates a side effect.

- **Q18.3.1:** How should idempotency and retry boundaries change?
- **Q18.3.2:** Where should the idempotency key be stored?

**Q18.4 [S]** What is an idempotent operation, and how would you implement one?

**Q18.5 [S] (Scenario)** The order transaction commits, but its integration event is never published because the process crashes between the two operations.

- **Q18.5.1:** How would you implement the transactional outbox pattern with EF Core?
- **Q18.5.2:** How would you publish and clean up outbox rows reliably?

**Q18.6 [S]** What is domain event dispatch timing, and when would you dispatch events relative to `SaveChanges`?

**Q18.7 [S]** What is an idempotent consumer, and how would you implement one?

**Q18.8 [S]** Why avoid database transactions around remote calls, and what alternatives exist?

**Q18.9 [L]** How would you design a reliable distributed workflow using EF Core?

**Q18.10 [A] (Scenario)** You must choose between local transactions, the outbox pattern, and sagas for a business workflow.

- **Q18.10.1:** What consistency, latency, and complexity trade-offs guide the choice?
- **Q18.10.2:** How would you sequence adoption if the system already uses local transactions?

---

## 19. EF Core 10 Advanced Features

**Q19.1 [S]** What is `LeftJoin` in EF Core 10, and how does it differ from `GroupJoin` + `SelectMany`?

**Q19.2 [S]** What is `RightJoin`, and when would you use it?

**Q19.3 [S]** How does parameterized collection translation work in EF Core 10, and what are the performance implications?

**Q19.4 [S]** How do complex types mapped to JSON work, and what query capabilities exist?

**Q19.5 [S]** What is bulk update of complex JSON properties, and when would you use it?

**Q19.6 [S]** What is vector search, and which providers support it?

**Q19.7 [S]** How do named query filters improve soft-delete and multi-tenancy models?

**Q19.8 [L] (Scenario)** You are evaluating which EF Core 10 features materially affect your modeling and querying strategy.

- **Q19.8.1:** Which features would you adopt first?
- **Q19.8.2:** How would you sequence adoption without disrupting the team?

---

## 20. Interceptors & Diagnostics

**Q20.1 [S]** What is an interceptor, and how does it differ from ASP.NET Core middleware?

**Q20.2 [S]** What is a command interceptor, and when would you use it?

**Q20.3 [S]** What is a `SaveChanges` interceptor, and what would you do in one?

**Q20.4 [S]** What is a connection interceptor, and what is a transaction interceptor?

**Q20.5 [S]** What is a diagnostic listener, and how does it differ from logging?

**Q20.6 [S]** How does OpenTelemetry integrate with EF Core, and what would you instrument?

**Q20.7 [S] (Scenario)** Interceptors are used to log every command, and the logs contain PII.

- **Q20.7.1:** How would you redact sensitive data from logs?
- **Q20.7.2:** What would you check to ensure no sensitive values leak?

**Q20.8 [L] (Scenario)** You are standardizing diagnostics for an EF Core application across a team.

- **Q20.8.1:** What would you standardize?
- **Q20.8.2:** How would you make the diagnostics useful during incidents without adding noise?

---

## 21. Security

**Q21.1 [S]** How does EF Core prevent SQL injection, and what about raw SQL?

**Q21.2 [S]** What is the risk of sensitive-data logging, and how would you prevent it?

**Q21.3 [S]** What is least privilege for database credentials, and how would you apply it to an application account?

**Q21.4 [S]** How do tenant filters provide defense in depth, and why are they not sole isolation?

**Q21.5 [S]** How would you protect connection strings, and what providers would you use?

**Q21.6 [S]** How would you audit data changes, and what would you log?

**Q21.7 [S] (Scenario)** You are reviewing raw SQL for security in a codebase.

- **Q21.7.1:** What would you check?
- **Q21.7.2:** What patterns would you reject outright?

**Q21.8 [L]** How would you establish EF Core security standards, and what would you enforce?

---

## 22. Testing

**Q22.1 [M]** Why use a real provider for integration tests?

- **Q22.1.1:** What does it catch that the InMemory provider does not?

**Q22.2 [S]** What are the limitations of the InMemory provider, and when is it appropriate?

**Q22.3 [S]** What are the limitations of SQLite for testing, and what behavior differs from SQL Server or PostgreSQL?

**Q22.4 [S]** What is Testcontainers, and how does it help with database testing?

**Q22.5 [S]** How would you clean up a database between tests, and what isolation strategy would you use?

**Q22.6 [S]** How would you test migrations, and what would you verify?

**Q22.7 [S]** How would you test concurrency, and what would you simulate?

**Q22.8 [S]** How would you test query translation, and what would you assert?

**Q22.9 [S] (Scenario)** Integration tests pass locally but fail in CI.

- **Q22.9.1:** How would you investigate?
- **Q22.9.2:** What would you change to make them deterministic?

**Q22.10 [L]** What is your EF Core testing strategy, and what would you automate?

---

## 23. Data-Access Architecture & Domain Modeling

**Q23.1 [S]** Should you use EF Core directly in application use cases, and when would you add a repository?

**Q23.2 [S]** What is a generic repository, and what are its limitations?

**Q23.3 [S]** Is `DbContext` a Unit of Work, and how does that affect architecture?

**Q23.4 [S]** What are query objects and specifications, and when would you use them?

**Q23.5 [S] (Scenario)** A team adds a generic repository over every `DbSet`.

- **Q23.5.1:** What value must it provide beyond `DbContext` and `DbSet`?
- **Q23.5.2:** What would you recommend?

**Q23.6 [S] (Scenario)** A reporting endpoint requires complex joins and aggregates that are unrelated to aggregate persistence.

- **Q23.6.1:** Would you use EF projection, raw SQL, Dapper, or a read model?
- **Q23.6.2:** What would you choose, and why?

**Q23.7 [S] (Scenario)** A domain aggregate hides child collections and setters to protect its invariants.

- **Q23.7.1:** How would you map it without weakening encapsulation?
- **Q23.7.2:** What compromises are unavoidable?

**Q23.8 [S]** What is an aggregate, and how would you persist one with EF Core?

**Q23.9 [S]** What is a value object, and how would you map one?

**Q23.10 [S]** What are domain events, and when would you dispatch them relative to persistence?

**Q23.11 [S]** How does persistence timing affect domain events, and what patterns exist?

**Q23.12 [S]** What is a command model, and what is a read projection?

**Q23.13 [S]** When would you use a read model, and what problem does it solve?

**Q23.14 [S]** What is CQRS, and when does it add value?

**Q23.15 [S]** Why avoid aggregate repositories for reporting, and what alternatives exist?

**Q23.16 [S] (Scenario)** You need to separate read and write models in an EF Core application.

- **Q23.16.1:** Would you use different contexts?
- **Q23.16.2:** What would you share, and what would you keep separate?

**Q23.17 [L]** How would you design a data-access architecture for a complex domain?

- **Q23.17.1:** When would you use EF Core directly versus abstractions?
- **Q23.17.2:** What would you standardize across teams?

**Q23.18 [A] (Scenario)** You must decide between a single model and CQRS for a large application.

- **Q23.18.1:** What evidence would drive the decision?
- **Q23.18.2:** How would you sequence adoption if CQRS is chosen?

**Q23.19 [A] (Scenario)** You are choosing between EF Core, Dapper, and ADO.NET per workload across a platform.

- **Q23.19.1:** What workload characteristics drive each choice?
- **Q23.19.2:** How would you govern exceptions?

---

## 24. Multi-Tenancy

**Q24.1 [S]** What are shared database and shared schema tenancy models, and what are the trade-offs?

**Q24.2 [S]** What is schema-per-tenant, and when would you use it?

**Q24.3 [S]** What is database-per-tenant, and what are the trade-offs?

**Q24.4 [S]** How would you implement tenant-aware model and connection selection?

**Q24.5 [S]** How do query filters provide defense in depth, and why are they not sole isolation?

**Q24.6 [S] (Scenario)** A pooled context leaks one tenant's query-filter state into another request.

- **Q24.6.1:** How would you redesign tenant state and context creation?
- **Q24.6.2:** How would you test for tenant-data leakage?

**Q24.7 [S] (Scenario)** A SaaS platform has a few very large tenants and thousands of small tenants.

- **Q24.7.1:** Which database-isolation model would you choose?
- **Q24.7.2:** How would you handle the very large tenants without isolating the small ones excessively?

**Q24.8 [S]** How would you handle backup and restore per tenant?

**Q24.9 [S]** How would you handle data residency and deletion per tenant?

**Q24.10 [L] (Scenario)** You are designing a multi-tenant EF Core architecture.

- **Q24.10.1:** What isolation, cost, and operational trade-offs drive the design?
- **Q24.10.2:** What tests would you require before shipping?

**Q24.11 [A]** How would you balance isolation, cost, and operational complexity in a multi-tenant data architecture?

---

## 25. Performance Engineering

**Q25.1 [S]** What are the most common EF Core performance problems, and how would you detect each?

**Q25.2 [S]** What is a workload-level query analysis, and what would you measure?

**Q25.3 [S]** What are baselines and regressions, and how would you establish them?

**Q25.4 [S]** What is query store or provider-equivalent history, and how does it help?

**Q25.5 [S]** How would you performance-test with realistic data distribution, and why is uniform test data misleading?

**Q25.6 [S]** What are compiled models, and when do they help startup cost?

**Q25.7 [S]** What is load testing versus soak testing, and when would you use each?

**Q25.8 [S] (Scenario)** Database load grows faster than traffic.

- **Q25.8.1:** How would you identify ORM-generated chatty access, missing indexes, retention, and workload issues?
- **Q25.8.2:** What would you fix first?

**Q25.9 [S] (Scenario)** A dashboard endpoint that was fast last month now takes several seconds.

- **Q25.9.1:** How would you investigate?
- **Q25.9.2:** What would you measure before and after?
- **Q25.9.3:** What would you fix?

**Q25.10 [S]** How would you establish query and connection performance budgets for an application?

**Q25.11 [L]** How would you run a performance investigation for an EF Core application?

**Q25.12 [A]** How would you design a performance engineering practice for data access across teams?

---

## 26. Provider & Version Strategy

**Q26.1 [S]** What are provider capability differences, and how would you handle them?

**Q26.2 [S]** How do EF Core and provider versions align, and what happens when they do not?

**Q26.3 [S]** What are major-version breaking changes, and how would you test them?

**Q26.4 [S]** How would you upgrade EF Core and its provider safely, and what is your testing strategy?

**Q26.5 [S]** What is the latest-patch adoption policy, and why does it matter?

**Q26.6 [S] (Scenario)** A critical system must upgrade from EF Core 8 to 10.

- **Q26.6.1:** How would you test provider compatibility, breaking changes, SQL differences, and migrations?
- **Q26.6.2:** What would you do first?

**Q26.7 [S] (Scenario)** A service needs provider-specific full-text or vector search.

- **Q26.7.1:** How would provider capabilities and portability affect the design?
- **Q26.7.2:** What would you do to avoid permanent lock-in?

**Q26.8 [L] (Scenario)** You are planning an EF Core upgrade across a large application with mixed providers and packages.

- **Q26.8.1:** What would you standardize?
- **Q26.8.2:** How would you sequence the upgrade?

**Q26.9 [A]** How would you govern provider and package lifecycle across a service estate?

---

## 27. Modernization

**Q27.1 [S]** How would you migrate from EF6 to EF Core, and what are the major differences?

**Q27.2 [S] (Scenario)** A system is heavily dependent on stored procedures.

- **Q27.2.1:** Would you keep procedures or move to EF Core?
- **Q27.2.2:** What hybrid pattern would you recommend?

**Q27.3 [S]** How would you map a legacy schema, and what challenges exist?

**Q27.4 [S]** What is incremental replacement, and how would you sequence it?

**Q27.5 [S]** How would you validate data during a migration, and what is your rollback plan?

**Q27.6 [S] (Scenario)** A legacy EF6 application must move to EF Core 10 while features continue shipping.

- **Q27.6.1:** How would you sequence the migration?
- **Q27.6.2:** What would you migrate first?
- **Q27.6.3:** How would you validate the result?

**Q27.7 [L]** How would you modernize a legacy data-access layer incrementally?

**Q27.8 [A] (Scenario)** You must decide whether EF Core remains the right tool for a workload that has outgrown it.

- **Q27.8.1:** What evidence would drive the decision?
- **Q27.8.2:** What would you evaluate before committing to a replacement?

---

## 28. Code Reading & Debugging

For each snippet: state what the code does, identify what is wrong or risky, and propose the fix.

**Q28.1 [S] (Code)** What is wrong with this query pattern, and how would you fix it?

```csharp
var orders = await context.Orders.ToListAsync();
foreach (var order in orders)
{
    var lines = await context.OrderLines
        .Where(l => l.OrderId == order.Id)
        .ToListAsync();
}
```

- **Q28.1.1:** What is the resulting query count, and how would you reduce it?

**Q28.2 [S] (Code)** What is wrong with this query, and how would you fix it?

```csharp
var orders = await context.Orders
    .Include(o => o.Lines)
    .Include(o => o.Payments)
    .Include(o => o.Shipments)
    .ToListAsync();
```

- **Q28.2.1:** What is the row count this query might return?
- **Q28.2.2:** What alternatives would you use?

**Q28.3 [S] (Code)** What is wrong with this read-only query, and how would you fix it?

```csharp
var users = await context.Users
    .Where(u => u.IsActive)
    .ToListAsync();
return Ok(users.Select(u => new UserDto(u.Id, u.Name)));
```

- **Q28.3.1:** What is the performance impact of tracking entities that will not be modified?

**Q28.4 [S] (Code)** What problem does this code demonstrate?

```csharp
var product = await context.Products.FindAsync(id);
await context.Products
    .Where(p => p.Id == id)
    .ExecuteUpdateAsync(s => s.SetProperty(p => p.Price, 100));
// product.Price is still old value
```

- **Q28.4.1:** How would you keep the tracker consistent?

**Q28.5 [S] (Code)** What concurrency problem does this code have?

```csharp
public void Update(Order order)
{
    context.Update(order);
    context.SaveChanges();
}
```

- **Q28.5.1:** What would happen if two clients called this in sequence with slightly different payloads?
- **Q28.5.2:** How would you fix it?

**Q28.6 [S] (Code)** What concurrency problem does this code have?

```csharp
var product = await context.Products.FindAsync(id);
product.Stock -= quantity;
await context.SaveChangesAsync();
```

- **Q28.6.1:** How would you add optimistic concurrency protection?

**Q28.7 [S] (Code)** What is wrong with this migration setup?

```csharp
app.UseMigrationsEndPoint();
using (var scope = app.Services.CreateScope())
{
    var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
    db.Database.Migrate();
}
```

- **Q28.7.1:** What happens when several instances start at once?

**Q28.8 [S] (Code)** What problem does this code introduce?

```csharp
public class Order
{
    public virtual ICollection<OrderLine> Lines { get; set; }
}
// JSON serialization triggers lazy load
```

- **Q28.8.1:** What would you change about the model and API layer?

**Q28.9 [S] (Code)** What is wrong with this explicit transaction?

```csharp
using var transaction = await context.Database.BeginTransactionAsync();
// ... operations
await transaction.CommitAsync();
```

- **Q28.9.1:** How does the execution strategy interact with this pattern?

**Q28.10 [S] (Code)** What is the security problem here, and how would you fix it?

```csharp
var users = await context.Users
    .FromSqlRaw($"SELECT * FROM Users WHERE Email = '{email}'")
    .ToListAsync();
```

- **Q28.10.1:** How would you write the same query safely?

**Q28.11 [S] (Code)** What is wrong with this DI registration?

```csharp
services.AddSingleton<AppDbContext>();
```

- **Q28.11.1:** What failure modes does this introduce?

**Q28.12 [S] (Code)** What is wrong with this pooled-context setup?

```csharp
services.AddDbContextPool<AppDbContext>(options =>
    options.UseSqlServer(connectionString));
// Tenant ID stored in context field
```

- **Q28.12.1:** What could leak between requests?
- **Q28.12.2:** How would you fix it?

**Q28.13 [S] (Code)** What problem does this mapping have?

```csharp
public class Customer
{
    public List<string> Tags { get; set; }
}
// Mapped as JSON column, changes not detected
```

- **Q28.13.1:** When is a `ValueComparer` required?
- **Q28.13.2:** How would you fix it?

**Q28.14 [S] (Code)** What is missing from this query?

```csharp
var orders = await context.Orders
    .Include(o => o.Lines)
    .ToListAsync();
```

- **Q28.14.1:** What problems does this cause for a production endpoint?

**Q28.15 [S] (Code)** What is wrong with this endpoint, and how would you fix it?

```csharp
[HttpGet]
public async Task<IActionResult> Get()
{
    var data = await context.Orders.ToListAsync();
    return Ok(data);
}
```

- **Q28.15.1:** What risks does ignoring `RequestAborted` introduce?

---

## 29. Scenario-Based Interviews

Long-form scenarios for a 20–40 minute interview conversation. Each opens with a realistic situation; follow-ups explore diagnosis, trade-offs, and prevention.

**Q29.1 [S] (Scenario)** An endpoint that fetches orders now executes one query for orders and one additional query per order to load its lines.

*Short alternative (optional):* "Tell me how you've caught and fixed an N+1 problem in EF Core."

- **Q29.1.1:** How would you confirm and remove the N+1 pattern?
- **Q29.1.2:** What loading strategy would you use instead?
- **Q29.1.3:** How would you prevent the pattern from recurring across the team?

**Q29.2 [S] (Scenario)** A report query returns millions of rows instead of the expected hundreds, and memory spikes.

- **Q29.2.1:** How would you diagnose the cause?
- **Q29.2.2:** What would you change?
- **Q29.2.3:** How would you prevent it?

**Q29.3 [S] (Scenario)** A user updates their profile, then immediately sees old data through a read path.

- **Q29.3.1:** How would you handle read-after-write?
- **Q29.3.2:** What would you change about the read path?
- **Q29.3.3:** How would you verify the fix?

**Q29.4 [S] (Scenario)** Two users edit the same record and the second save silently overwrites the first.

- **Q29.4.1:** How would you implement optimistic concurrency?
- **Q29.4.2:** How would the API surface the conflict to the client?
- **Q29.4.3:** How would you test the conflict path?

**Q29.5 [S] (Scenario)** A migration succeeds on staging but locks a large production table for several minutes during deployment.

- **Q29.5.1:** How would you recover?
- **Q29.5.2:** What would you change about the migration?
- **Q29.5.3:** How would you prevent a repeat?

**Q29.6 [S] (Scenario)** A retry after a timeout on a payment endpoint creates two orders in the database.

- **Q29.6.1:** Which EF Core features or patterns were missing?
- **Q29.6.2:** How would you fix it?
- **Q29.6.3:** How would you test idempotency under concurrent retries?

**Q29.7 [S] (Scenario)** A multi-tenant EF Core query occasionally returns another tenant's rows.

- **Q29.7.1:** How would you investigate the application, EF Core, database, and testing layers?
- **Q29.7.2:** What controls would you add?
- **Q29.7.3:** How would you test for cross-tenant leakage?

**Q29.8 [S] (Scenario)** The application occasionally cannot connect to the database, though individual queries are fast.

- **Q29.8.1:** How would you distinguish pool exhaustion from database max sessions?
- **Q29.8.2:** What would you inspect in the app and the database?
- **Q29.8.3:** How would you fix it?

**Q29.9 [S] (Scenario)** A nightly job updates millions of rows in one transaction and times out.

- **Q29.9.1:** How would you batch it?
- **Q29.9.2:** Which EF Core features would you use?
- **Q29.9.3:** How would you validate the result?

**Q29.10 [S] (Scenario)** The order transaction commits successfully, but the integration event announcing it is never published.

- **Q29.10.1:** How would you implement the outbox pattern with EF Core?
- **Q29.10.2:** How would you ensure the event is published reliably?
- **Q29.10.3:** How would you prevent duplicate publishes?

**Q29.11 [S] (Scenario)** A reporting endpoint requires complex joins and aggregates that are unrelated to the aggregate persistence model.

- **Q29.11.1:** Would you use EF Core, Dapper, raw SQL, or a read model?
- **Q29.11.2:** What would you choose, and why?
- **Q29.11.3:** How would you keep the reporting query maintainable?

**Q29.12 [S] (Scenario)** A service's memory grows steadily until it is restarted, and EF Core is suspected.

- **Q29.12.1:** How would you distinguish tracked entities, unbounded caches, and retained event handlers as causes?
- **Q29.12.2:** What tools would you use?
- **Q29.12.3:** What would you change?

**Q29.13 [S] (Scenario)** After an EF Core upgrade, a critical query uses a worse execution plan.

- **Q29.13.1:** How would you compare old and new plans?
- **Q29.13.2:** What would you change?
- **Q29.13.3:** How would you prevent regressions?

**Q29.14 [S] (Scenario)** A shared EF model and database are used by several services, and deploys are increasingly coupled.

- **Q29.14.1:** How would you separate ownership without a big-bang rewrite?
- **Q29.14.2:** What would you do first?
- **Q29.14.3:** What contract and migration process would you introduce?

**Q29.15 [S] (Scenario)** A team is adding a generic repository over every `DbSet` in a large application.

- **Q29.15.1:** What value must it provide beyond `DbContext` and `DbSet`?
- **Q29.15.2:** What would you recommend?
- **Q29.15.3:** How would you measure whether the abstraction helped?

**Q29.16 [S] (Scenario)** A domain aggregate hides child collections and setters to enforce invariants, and the ORM cannot map it without weakening encapsulation.

- **Q29.16.1:** How would you map it without weakening encapsulation?
- **Q29.16.2:** What compromises are unavoidable?
- **Q29.16.3:** How would you test that invariants are still protected?

**Q29.17 [S] (Scenario)** Flexible user-defined attributes must be queried but change frequently.

- **Q29.17.1:** Would you use normalized tables, JSON complex types, or another store?
- **Q29.17.2:** What query and validation requirements drive the decision?
- **Q29.17.3:** What would you do if the requirements change next quarter?

**Q29.18 [S] (Scenario)** A `DbContext` is used concurrently by several tasks and throws "A second operation was started on this context."

- **Q29.18.1:** How should work and context ownership be structured?
- **Q29.18.2:** What patterns prevent accidental concurrent use?

**Q29.19 [S] (Scenario)** A pooled context leaks tenant-specific state between requests.

- **Q29.19.1:** How would you diagnose it?
- **Q29.19.2:** What would you change?
- **Q29.19.3:** How would you test for it?

**Q29.20 [S] (Scenario)** Lazy loading during JSON serialization triggers unexpected queries and reference loops.

- **Q29.20.1:** How would you change loading behavior?
- **Q29.20.2:** How would you change the API model?
- **Q29.20.3:** What would you standardize for the team?

**Q29.21 [S] (Scenario)** Start-up is slow because the EF Core model is large.

- **Q29.21.1:** What are compiled models?
- **Q29.21.2:** How would you implement them?
- **Q29.21.3:** What are the trade-offs?

**Q29.22 [L] (Scenario)** A critical system must upgrade from EF Core 8 to 10 while features continue shipping.

- **Q29.22.1:** How would you test provider compatibility, breaking changes, SQL differences, and migrations?
- **Q29.22.2:** What would you do first?
- **Q29.22.3:** How would you sequence the upgrade?

**Q29.23 [L] (Scenario)** A SaaS platform has a few very large tenants and thousands of small tenants, and the tenancy model is being revisited.

- **Q29.23.1:** Which database-isolation model would you choose?
- **Q29.23.2:** What evidence would drive the decision?
- **Q29.23.3:** How would you migrate the very large tenants without downtime?

**Q29.24 [L] (Scenario)** Database load grows faster than traffic, and the cause is not obvious.

- **Q29.24.1:** How would you identify ORM-generated chatty access, missing indexes, retention, and workload issues?
- **Q29.24.2:** What would you fix first?
- **Q29.24.3:** How would you establish a baseline so future regressions are visible?

**Q29.25 [L] (Scenario)** A zero-downtime deployment changes a required column while old and new application versions run together.

- **Q29.25.1:** How would you sequence the migration and backfill?
- **Q29.25.2:** How would you validate correctness without pausing delivery?
- **Q29.25.3:** What is your rollback or roll-forward plan?

**Q29.26 [L] (Scenario)** A team wants all business rules enforced by EF interceptors and query filters.

- **Q29.26.1:** Which rules belong in the domain, application, or database boundary instead?
- **Q29.26.2:** What would you recommend?
- **Q29.26.3:** How would you explain the trade-offs to the team?

**Q29.27 [L] (Scenario)** A legacy EF6 application must move to EF Core 10 with minimal risk.

- **Q29.27.1:** How would you sequence the migration?
- **Q29.27.2:** What are the major differences you need to plan for?
- **Q29.27.3:** How would you validate behavior throughout?

**Q29.28 [A] (Scenario)** You must decide whether EF Core remains the right data-access tool for a workload that has outgrown it.

- **Q29.28.1:** What evidence would drive the decision?
- **Q29.28.2:** What alternatives would you evaluate?
- **Q29.28.3:** How would you sequence a migration if a change is warranted?

---

*End of question bank.*