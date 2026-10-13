# System Design — Interview Question Bank (Reviewed)

**Purpose:** A curated interview question bank covering system design fundamentals, quality attributes, workload modeling, core building blocks, data and consistency decisions, scaling, resilience, security, observability, and enterprise architecture. Questions progress from foundational knowledge to senior, lead, and architect-level judgment. Main questions are self-contained; discussion bullets probe meaningful trade-offs, failure modes, and production implications.

**How to use:** Difficulty indicates the expected depth of reasoning: [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Treat scenarios as discussions, not puzzles with one predetermined answer. Ask candidates to state assumptions, explain alternatives, identify risks, and describe how they would validate a design. Dedicated banks cover data structures and algorithms, microservices and DDD, cloud providers, Kubernetes, and detailed .NET implementation; this bank includes only the cross-cutting details needed for system design.

## Table of Contents

1. [Fundamentals & Interview Process](#1-fundamentals--interview-process)
2. [Quality Attributes & Workload Characteristics](#2-quality-attributes--workload-characteristics)
3. [Scaling, Capacity & Estimation](#3-scaling-capacity--estimation)
4. [Core Building Blocks & API Design](#4-core-building-blocks--api-design)
5. [API & Protocol Choices](#5-api--protocol-choices)
6. [Data Stores & Data Modeling](#6-data-stores--data-modeling)
7. [Database Scaling, Replication & Failover](#7-database-scaling-replication--failover)
8. [Caching](#8-caching)
9. [Messaging, Streams & Distributed Workflows](#9-messaging-streams--distributed-workflows)
10. [Traffic Management & Resilience](#10-traffic-management--resilience)
11. [Consistency, Transactions & Message Guarantees](#11-consistency-transactions--message-guarantees)
12. [Partitioning & Hot-Key Design](#12-partitioning--hot-key-design)
13. [Failure Domains & Multi-Region Design](#13-failure-domains--multi-region-design)
14. [Security, Abuse & Tenant Isolation](#14-security-abuse--tenant-isolation)
15. [Observability, Operability & Troubleshooting](#15-observability-operability--troubleshooting)
16. [Rate Limiting & Unique ID Generation](#16-rate-limiting--unique-id-generation)
17. [Real-Time Systems](#17-real-time-systems)
18. [Deployment & Schema Evolution](#18-deployment--schema-evolution)
19. [Cost Engineering & Performance](#19-cost-engineering--performance)
20. [Architecture Evolution, Governance & Platform](#20-architecture-evolution-governance--platform)
21. [ASP.NET Core & .NET-Specific Concerns](#21-aspnet-core--net-specific-concerns)
22. [Code Reading & Debugging](#22-code-reading--debugging)
23. [Scenario-Based Interviews](#23-scenario-based-interviews)

---

## 1. Fundamentals & Interview Process

### Q1.1 [J] — Network Request Path

**Explain what happens when a client calls an HTTPS API using a domain name.**

- Trace DNS resolution, connection establishment, TLS negotiation, HTTP request/response, and the roles of proxies or load balancers at a high level.
- Which steps may be reused across requests, and which can add latency?

### Q1.2 [M] — Distributed-System Constraints

**What makes a distributed system harder to reason about than a single process?**

- Discuss network delay, partial failure, independent deployments, duplicated requests, and uncertainty about remote state.
- Why is a timeout evidence that a response was not received, rather than proof that the remote operation did not happen?

### Q1.3 [S] — Time and Ordering

**Why can’t wall-clock timestamps alone establish a reliable total order of events across distributed nodes?**

- Explain clock skew, drift, delayed messages, and the difference between event time and observation time.
- When are sequence numbers, versions, logical clocks, or a single-writer authority more appropriate?

### Q1.4 [J–M] — System-Design Interview Method

**How would you structure a system-design interview from an ambiguous product brief to a defensible high-level design?**

- Clarify users, core use cases, scope, constraints, and explicit non-goals before selecting technologies.
- Define measurable quality attributes, estimate the workload, sketch APIs and data ownership, then identify bottlenecks and failure modes.
- How would you communicate assumptions and adapt when new requirements invalidate an early decision?

### Q1.5 [M] — Requirements and Assumptions

**How do you distinguish functional requirements, quality attributes, constraints, and implementation preferences?**

- Turn statements such as “fast,” “highly available,” or “global” into measurable targets and testable acceptance criteria.
- Which assumptions must be validated with the product owner, and which can safely remain provisional?

### Q1.6 [S] (Scenario) — Missing Workload Data

**Scenario:** A product brief describes the features but supplies no traffic, data-volume, latency, or availability targets.

**Question:** What would you ask, estimate, and document before committing to an architecture?

- How would you produce a useful first estimate without pretending it is precise?
- Which decisions should remain reversible until actual workload data is available?

### Q1.7 [L] (Scenario) — Leading a Design Review

**Scenario:** Several teams disagree about a proposed architecture, and each is optimizing for a different concern.

**Question:** How would you structure the discussion, make the trade-offs explicit, reach a decision, and record unresolved risks?

- What evidence would change your recommendation?
- How would you separate a genuine technical disagreement from unclear ownership or incentives?

### Q1.8 [A] (Scenario) — Enterprise Architecture Governance

**Scenario:** Multiple business units design systems with shared security, data, reliability, and regulatory requirements.

**Question:** What decision rights, guardrails, review mechanisms, and exception processes would you establish without making architecture review a delivery bottleneck?

- Which controls should be mandatory, automated, or advisory?
- How would you measure whether governance improves outcomes rather than merely increasing compliance activity?

---

## 2. Quality Attributes & Workload Characteristics

### Q2.1 [J] — Availability, Reliability, and Durability

**How do availability, reliability, and durability differ, and how can a system satisfy one while failing another?**

- Give examples involving a reachable service, an incorrect response, and a committed write that is later lost.

### Q2.2 [M] — Latency and Throughput

**How do latency, throughput, concurrency, and saturation relate, and why is average latency insufficient for many systems?**

- Explain percentiles such as p95 and p99, queueing effects, and how a system may maintain a good average while some users experience severe delays.

### Q2.3 [M] — Workload Shape

**What workload characteristics should you understand before choosing an architecture?**

- Consider read/write mix, request size, arrival rate, burstiness, fan-out, data growth, tenant skew, geographic distribution, and peak-versus-average load.
- How would batch, interactive, streaming, and latency-sensitive workloads change the design?

### Q2.4 [S] — Quality Attributes as Measurable Targets

**How would you turn business priorities such as “fast,” “available,” “secure,” and “low cost” into measurable design constraints?**

- Define indicators, target windows, percentile or success-rate measures, and the user-visible consequences of missing a target.
- How would you resolve conflicting targets, such as low write latency across regions and strict global consistency?

### Q2.5 [S] (Scenario) — Conflicting Global Requirements

**Scenario:** A product owner requests sub-100 ms reads worldwide and immediately consistent writes across all regions, with no accepted downtime and a fixed budget.

**Question:** How would you expose infeasible or conflicting requirements and negotiate a design that meets the most important business needs?

- Which reads can be served locally, and which operations require coordination?
- What requirements could be relaxed, partitioned by region, or made asynchronous?

### Q2.6 [S] — Read-Heavy and Write-Heavy Systems

**How do read-heavy, write-heavy, bursty, and mixed workloads influence caching, replication, batching, partitioning, and storage choice?**

- Explain why a design optimized for average traffic may fail during bursts or when one tenant dominates the workload.

### Q2.7 [L] — Workload Validation

**How would you validate workload assumptions after launch and use the results to revisit architecture decisions?**

- Which production measurements, load tests, forecasts, and business events would you compare?
- How would you distinguish a temporary spike from a structural change in the workload?

---

## 3. Scaling, Capacity & Estimation

### Q3.1 [J] — Vertical and Horizontal Scaling

**What are vertical and horizontal scaling, and what limits each approach?**

- Discuss cost curves, hardware or service limits, coordination overhead, and the need to remove single-instance bottlenecks.

### Q3.2 [M] — Statelessness and State

**Why are stateless application instances usually easier to scale horizontally, and what changes when a service owns state?**

- Consider session state, background work, local files, in-memory coordination, and externalized state.
- Is making an application stateless always the best choice, or can it move complexity into shared dependencies?

### Q3.3 [M] — Back-of-the-Envelope Estimates

**Given daily active users and an estimate of requests per user, how would you estimate average and peak requests per second?**

- State the assumptions about active hours, request mix, peak-to-average ratio, retries, and internal fan-out.
- How would you estimate storage growth, bandwidth, and approximate cache capacity from the same workload model?

### Q3.4 [S] — Concurrency and Little’s Law

**How would you use Little’s Law to relate throughput, latency, and the average number of in-flight requests?**

- Explain the assumptions and why the relationship is useful for capacity reasoning but does not, by itself, establish safe capacity.

### Q3.5 [S] (Scenario) — One Million Daily Active Users

**Scenario:** A new service expects one million daily active users, but usage patterns and request mix are uncertain.

**Question:** Build a first-pass estimate for request rate, data growth, outbound bandwidth, and peak capacity. Identify the assumptions most likely to change the result.

- Which estimate would you validate with a load test or a small production rollout first?
- How much headroom would you plan for, and what evidence would justify it?

### Q3.6 [S] (Scenario) — Throughput Stops Scaling

**Scenario:** CPU remains low, but throughput stops increasing as more application instances are added.

**Question:** How would you locate the bottleneck before adding more compute?

- Examine database capacity, connection pools, lock contention, downstream rate limits, queue depth, network limits, and load-balancer behavior.
- What experiment would isolate the suspected bottleneck, and how would you confirm the fix?

### Q3.7 [S] — Capacity, SLOs, and Error Budgets

**How should capacity planning use service-level objectives, error budgets, forecasts, and observed saturation?**

- Explain how reliability risk, growth, deployment activity, and the cost of unused headroom affect capacity decisions.
- When should an error-budget burn or a forecasted capacity limit trigger engineering action?

### Q3.8 [S] — Resilience Testing and Failure Analysis

**How do failure-mode analysis, load testing, stress testing, and chaos experiments complement one another?**

- What should be tested in a controlled environment before a fault is introduced in production?
- How would you define abort criteria, blast-radius limits, and evidence that a resilience test succeeded?

### Q3.9 [L] (Scenario) — Tenfold Traffic Spike

**Scenario:** A seasonal event may produce ten times the normal traffic for a short period, while the team has limited time and budget for redesign.

**Question:** How would you prioritize capacity work, load shedding, queueing, caching, dependency protection, and test coverage?

- How would you identify the system’s true limiting resource?
- What degradation would be acceptable, and how would the product owner agree to it?

### Q3.10 [L] — Capacity Planning Across Services

**How would you coordinate capacity planning for a system whose end-to-end throughput depends on several services and shared data stores?**

- Account for fan-out, uneven demand, scaling delay, quotas, recovery capacity, and correlated peaks.
- How would you verify that the capacity plan still holds after a dependency or workload changes?

---

## 4. Core Building Blocks & API Design

### Q4.1 [J] — Common System Components

**What roles do the client, edge/CDN, load balancer, application service, cache, database, object store, and message broker play in a typical system?**

- Trace a read request and a write request through a plausible architecture.
- Which components are optional, and what problem must justify introducing each one?

### Q4.2 [M] — Access Patterns and Data Boundaries

**What is an access pattern, and how should it influence API design and data modeling?**

- Explain why data shape, query requirements, transaction boundaries, and ownership matter more than choosing a database by category alone.

### Q4.3 [M] — Resource-Oriented API Design

**How would you design a resource-oriented HTTP API with clear request and response contracts?**

- Cover resource identity, HTTP methods and status codes, validation, error representation, pagination, filtering, and compatibility.
- How would you avoid exposing internal database or domain implementation details as an accidental public contract?

### Q4.4 [M] — Pagination

**When would you choose offset pagination versus cursor/keyset pagination?**

- Discuss deep-page cost, stable ordering, concurrent inserts/deletes, next-page semantics, and usability for clients.

### Q4.5 [S] — API Idempotency

**What does idempotency mean for an API operation, and how would you make a retried write safe?**

- Explain idempotency keys, request fingerprints, result persistence, key expiry, concurrent duplicate requests, and conflict behavior.
- Why does an idempotency key not replace domain validation or downstream deduplication?

### Q4.6 [S] — API Versioning and Compatibility

**How would you evolve an API contract without breaking deployed clients?**

- Distinguish additive changes from changes to meaning, validation, ordering, defaults, or error behavior.
- How would you measure client adoption and safely retire an old contract?

### Q4.7 [S] — Error Contracts

**How would you design API errors so clients can recover safely and operators can diagnose failures?**

- Distinguish validation, authentication/authorization, conflict, rate-limit, transient dependency, and unexpected server errors.
- Which details should be returned to clients, and which must remain in protected telemetry?

### Q4.8 [S] (Scenario) — Cross-Service Reporting

**Scenario:** A reporting endpoint needs to combine data owned by several services, and the source data changes throughout the day.

**Question:** Compare runtime fan-out, a read model populated by events or CDC, and an analytical store. Recommend an approach based on freshness, latency, completeness, and operational cost.

- How would you represent data freshness and partial results?
- How would you detect and repair missing or delayed updates?

### Q4.9 [L] (Scenario) — API Platform Standards

**Scenario:** Multiple teams expose APIs to browser clients, internal services, and external partners.

**Question:** Which API conventions should be standardized, and which choices should remain specific to the consumer or domain?

- How would you manage authentication, error formats, observability, contract testing, and deprecation?
- How would you support exceptions without creating incompatible conventions everywhere?

---

## 5. API & Protocol Choices

### Q5.1 [M] — REST, gRPC, and GraphQL

**How do REST, gRPC, and GraphQL differ, and what workload or consumer characteristics favor each?**

- Discuss browser and external-client support, typed contracts, streaming, payload shape, caching, tooling, and operational complexity.
- Why is no protocol universally best for every boundary?

### Q5.2 [S] — Synchronous Versus Asynchronous Interaction

**When should a system use request-response, background jobs, messaging, or streaming rather than keeping the caller waiting?**

- Consider user-visible latency, completion guarantees, retries, workflow duration, result retrieval, and operational complexity.
- How should the API communicate accepted, processing, completed, and failed states?

### Q5.3 [S] — Server-Push Choices

**When would you choose WebSockets, Server-Sent Events (SSE), or polling for server-to-client updates?**

- Compare directionality, reconnection, proxy support, connection count, delivery/replay requirements, and infrastructure constraints.
- When does a persistent connection still need a durable event history or a separate messaging system?

### Q5.4 [S] — Safe Retries Across Protocols

**How should clients handle timeouts and retries when the server may have processed a request but the response was lost?**

- Explain operation semantics, idempotency, bounded retries, jitter, deadlines, and status/result lookup.
- Which operations should not be retried automatically without additional safeguards?

### Q5.5 [L] (Scenario) — Choosing a Platform Protocol

**Scenario:** A platform serves browser applications, mobile clients, internal service-to-service calls, and external partners.

**Question:** Propose a protocol strategy by boundary, including how you would manage compatibility, authentication, observability, and adoption over time.

- What evidence would justify adding a second protocol instead of standardizing on one?

---

## 6. Data Stores & Data Modeling

### Q6.1 [M] — Choosing a Data Store

**How would you choose among relational, key-value, document, wide-column, search, time-series, and object storage for a concrete workload?**

- Start with query and update patterns, integrity constraints, consistency, scale, retention, latency, and operational skills.
- What costs arise from choosing a store whose strengths do not match the access pattern?

### Q6.2 [M] — Relational Modeling and Indexes

**How do keys, constraints, indexes, normalization, and transactions support correctness and query performance in a relational system?**

- Discuss the cost of indexes on writes and storage, query plans, uniqueness enforcement, and why an index should be justified by observed or anticipated access patterns.

### Q6.3 [S] — Document and Denormalized Models

**When is denormalization beneficial, and how do you manage duplicated attributes that can become inconsistent?**

- Compare normalized writes with read-optimized projections, materialized views, and document aggregates.
- What mechanisms update derived data, and how is staleness made visible?

### Q6.4 [S] — Operational and Analytical Workloads

**Why are operational transaction stores and analytical platforms often separated, and how would you move data between them?**

- Compare application events, change-data capture, batch extraction, and direct query federation.
- How would you handle freshness, deletes, schema changes, lineage, access control, and backfills?

### Q6.5 [S] — Data Ownership and Retention

**How would you define data ownership, retention, deletion, and audit requirements across services and data stores?**

- Consider source-of-truth selection, derived copies, backups, legal holds, data residency, and the propagation of deletion requests.
- How would you prove that retention and deletion policies were actually applied?

### Q6.6 [S] (Scenario) — Avoiding Unnecessary Distribution

**Scenario:** A small team with moderate expected traffic proposes several microservices, a message broker, and multiple database technologies for a new product.

**Question:** Recommend an architecture that meets current requirements while preserving an affordable path to future separation.

- What operational capabilities would the more distributed design require from day one?
- What measurable signals would justify extracting services or introducing additional data stores later?

### Q6.7 [L] (Scenario) — Data-Store Selection at Scale

**Scenario:** A high-growth workload has transactional updates, flexible search, reporting, and retention requirements, but no single store satisfies every access pattern well.

**Question:** Design the source of truth and any derived read or analytical models, including consistency and recovery behavior.

- How would you prevent a derived store from becoming an undocumented second source of truth?
- How would you reduce avoidable vendor lock-in without sacrificing appropriate use of managed capabilities?

---

## 7. Database Scaling, Replication & Failover

### Q7.1 [S] — Read Replicas and Replication Lag

**How does primary-replica replication work, and what correctness and operational trade-offs arise when reads are served from replicas?**

- Explain asynchronous lag, read-after-write expectations, replica capacity, and the possibility that a replica is unavailable or behind.
- What routing or version-aware techniques can preserve read-your-writes behavior?

### Q7.2 [S] — When to Partition or Shard

**What evidence indicates that a database needs partitioning or sharding rather than query, index, schema, or capacity optimization?**

- Compare partitioning within a database with distributing data across independently managed shards.
- How do transactions, joins, unique constraints, rebalancing, and operational effort change as data is distributed?

### Q7.3 [S] — Synchronous and Asynchronous Replication

**How do synchronous and asynchronous replication differ in latency, availability, and potential data loss?**

- Relate acknowledgement rules and promotion policy to the required recovery point objective (RPO).
- Why does “replication enabled” not by itself guarantee zero data loss during failover?

### Q7.4 [S] — Automated Failover

**How should a system detect database failure, select a new primary, redirect traffic, and prevent split-brain writes?**

- Discuss failure detection uncertainty, fencing or leases, quorum/consensus where applicable, client reconnection, and recovery of the former primary.
- How would you test failover under network partition and partial failure, not only a clean process crash?

### Q7.5 [S] — Online Database Migration

**How would you migrate a large, write-heavy database to a new schema or shard layout with minimal downtime?**

- Compare dual-write, change capture, backfill, validation, cutover, rollback, and old-path retirement.
- How would you avoid lost updates and prove that old and new representations are consistent before cutover?

### Q7.6 [S] — Connection Pooling and Database Saturation

**How does connection pooling help, and how can it still become a bottleneck?**

- Discuss pool size, connection hold time, query latency, concurrency limits, retries, and total connections across all application instances.
- Why might increasing the pool size make database saturation worse?

### Q7.7 [S] (Scenario) — Missing Writes After Regional Failover

**Scenario:** Traffic fails over successfully to a secondary region, but some recently acknowledged writes are missing.

**Question:** Diagnose the possible causes and explain how replication mode, acknowledgement semantics, RPO, promotion policy, and recovery procedures should change.

- How would you establish the actual data-loss window and reconcile divergent records?
- Which tests would demonstrate that the revised recovery process meets the stated RPO?

### Q7.8 [L] (Scenario) — Database Scaling Strategy

**Scenario:** A database is nearing storage and write-throughput limits, and the system cannot tolerate a long migration outage.

**Question:** Build a staged scaling and migration plan that includes partition-key selection, backfill, traffic cutover, verification, and fallback.

- How will you handle cross-partition queries and unique business constraints?
- Which metrics and abort conditions will govern each migration stage?

---

## 8. Caching

### Q8.1 [M] — Cache-Aside and Read/Write Strategies

**How does cache-aside work, and how does it differ from read-through, write-through, and write-behind caching?**

- Discuss who owns cache population, how write-behind affects durability, and which patterns your chosen cache actually supports.

### Q8.2 [S] — TTL and Invalidation

**How would you choose a cache TTL and keep cached data acceptably fresh?**

- Compare TTL expiry, explicit invalidation, versioning, event-driven invalidation, and short-lived caching.
- What failure mode occurs when an invalidation event is lost, delayed, or reordered?

### Q8.3 [S] — Cache Stampedes and Hot Keys

**How would you prevent a cache stampede or a single hot key from overwhelming the backing store?**

- Consider request coalescing, per-key locking, jittered TTLs, stale-while-revalidate, prewarming, replication, and sharding.
- What are the risks of a global lock or of serving stale data during revalidation?

### Q8.4 [S] — Local and Distributed Caches

**When would you use a process-local cache, a distributed cache, or multiple cache levels?**

- Compare latency, cache coherence, memory usage, failure behavior, deployment churn, and invalidation complexity.
- Why can increasing cache hit rate still worsen correctness or total cost?

### Q8.5 [S] — Negative Caching and Cache Consistency

**When is negative caching useful, and how should it be designed for data that may appear or change later?**

- Discuss short TTLs, not-found versus forbidden responses, key cardinality, and cache poisoning or enumeration risks.
- Which data—such as authorization decisions—requires especially explicit staleness and revocation guarantees?

### Q8.6 [S] (Scenario) — Cache-Miss Storm

**Scenario:** Cache hit rate drops sharply after a deployment, and the database becomes overloaded before the service can recover.

**Question:** How would you stabilize the workload, identify the cause, and prevent repeated overload?

- Inspect key distribution, eviction, TTL alignment, serialization, cache errors, deployment changes, and database saturation.
- How would you use admission control, stale responses, or a controlled bypass without causing a second surge?

### Q8.7 [S] (Scenario) — Stale Authorization State

**Scenario:** A distributed cache reduces authorization latency, but revoked permissions can remain effective briefly in some regions.

**Question:** Define an acceptable revocation guarantee and design a caching strategy that meets it.

- Compare short TTLs, version checks, invalidation, and uncached checks for sensitive actions.
- How would you handle a cache outage without silently weakening authorization?

### Q8.8 [L] — Cache Design and Measurement

**How would you decide whether a cache is worthwhile and measure its real effect on latency, dependency load, consistency, and cost?**

- Which metrics beyond hit rate matter, such as miss penalty, evictions, stale reads, hot-key skew, and invalidation delay?
- How would you test cold starts, cache failover, and a partially unavailable cache?

---

## 9. Messaging, Streams & Distributed Workflows

### Q9.1 [M] — Queue, Pub/Sub, and Event Stream

**How do a work queue, publish-subscribe messaging, and a retained event stream differ?**

- Explain consumer ownership, fan-out, retention, replay, ordering scope, and what happens when consumers are unavailable.

### Q9.2 [S] — Consumer Groups, Ordering, and Backpressure

**How do consumer groups and partition keys affect parallelism, ordering, and throughput?**

- Explain why strict order is usually scoped to a key or partition rather than globally guaranteed at scale.
- How should a consumer respond when processing is slower than message arrival?

### Q9.3 [S] — Delivery Semantics and Poison Messages

**What do at-most-once, at-least-once, and exactly-once delivery claims mean in practice?**

- Explain acknowledgement timing, redelivery, duplicate processing, broker-specific guarantees, and the boundary of any “exactly-once” guarantee.
- How would you handle poison messages, bounded retries, dead-letter queues, replay, and operational recovery?

### Q9.4 [S] — Idempotent Consumers

**How would you make a message consumer safe when the same message may be delivered more than once?**

- Consider stable event IDs, an inbox/deduplication record, unique constraints, transaction boundaries, and idempotent downstream APIs.
- What happens if the side effect succeeds but acknowledgement fails—or the acknowledgement succeeds but the side effect does not?

### Q9.5 [S] — Transactional Outbox

**What dual-write failure does the transactional outbox pattern address, and how does it work?**

- Explain atomic persistence of business state and an event record, relay retries, duplicate publication, ordering, and outbox cleanup.
- How would CDC and polling-based relays differ operationally?

### Q9.6 [S] — Sagas and Compensation

**When would you use a saga for a business workflow spanning services, and how do orchestration and choreography differ?**

- Explain forward recovery, compensating actions, timeouts, duplicate commands, and steps that cannot be perfectly reversed.
- Which invariants must remain true while a workflow is only partially complete?

### Q9.7 [S] — Two-Phase Commit and Local Transactions

**Compare a local database transaction, two-phase commit, and an eventually consistent workflow for a multi-resource operation.**

- Discuss atomicity requirements, coordinator or participant failure, lock duration, operational coupling, and recovery.
- When is a simpler business process with explicit pending states more appropriate than distributed transaction coordination?

### Q9.8 [S] (Scenario) — Consumer Lag

**Scenario:** Messages accumulate even though consumers are running, and adding more consumers has not improved throughput.

**Question:** Diagnose the likely bottlenecks and propose a safe remediation plan.

- Inspect partition count and assignment, per-message processing time, retries, poison messages, downstream limits, acknowledgements, and consumer concurrency.
- How would you distinguish insufficient capacity from a blocked or unhealthy consumer group?

### Q9.9 [S] (Scenario) — Order Commit Without Event Publication

**Scenario:** A payment/order service commits a business update, then crashes before publishing the event required by downstream services.

**Question:** Design a recovery-safe way to persist and publish the state change without relying on two independent writes succeeding together.

- How would you handle relay retries, duplicate events, event ordering, replay, and reconciliation?

### Q9.10 [L] — Messaging Guarantees at System Boundaries

**How would you define and verify delivery, ordering, replay, deduplication, and backpressure contracts for a critical messaging platform?**

- Which guarantees are per message, key, partition, consumer, or end-to-end business operation?
- How would you measure backlog age, redrive success, duplicate side effects, and time to recover from a poison-message incident?

---

## 10. Traffic Management & Resilience

### Q10.1 [M] — Load Balancing and Proxies

**How do Layer 4 and Layer 7 load balancing differ, and how do reverse proxies, API gateways, and service discovery fit around them?**

- Compare routing information, TLS termination, protocol awareness, policy enforcement, and operational responsibilities.
- Why are a gateway and a load balancer not interchangeable in every design?

### Q10.2 [S] — Health and Traffic Routing

**How should health checks influence routing without causing healthy instances to be removed during a temporary dependency outage?**

- Distinguish process liveness, readiness to receive traffic, and an end-to-end synthetic check.
- How can aggressive health-check coupling trigger cascading failures or restart loops?

### Q10.3 [M] — Deadlines, Timeouts, Retries, and Jitter

**How would you design an end-to-end timeout budget across a chain of service calls?**

- Explain deadline propagation, per-attempt timeouts, bounded retry budgets, exponential backoff, jitter, cancellation, and idempotency.
- Why can retries at several layers multiply rather than merely add load?

### Q10.4 [S] — Circuit Breakers and Bulkheads

**How do circuit breakers and bulkhead isolation protect a system, and when can they fail to help?**

- Discuss failure thresholds, open/half-open behavior, partitioning resource pools, and the possibility of synchronized recovery.
- What should a caller do when the circuit is open and no safe fallback exists?

### Q10.5 [S] — Load Shedding and Graceful Degradation

**How do admission control, load shedding, graceful degradation, and fallback differ?**

- Prioritize essential user journeys and explain how to reject work early instead of allowing queues to grow without bound.
- Which fallbacks are safe, and which can return misleading or security-sensitive results?

### Q10.6 [S] (Scenario) — Slow Dependency Causes a Cascade

**Scenario:** A dependency becomes slow but continues responding. Callers accumulate in-flight requests, retries increase, and unrelated requests begin failing.

**Question:** Diagnose the cascade and propose coordinated timeout, retry, circuit-breaker, bulkhead, and admission-control policies.

- How would you choose a fallback or explicitly fail the request?
- What evidence would show that the policy prevents amplification without hiding a genuine outage?

### Q10.7 [S] — Resilience as a Dependency Contract

**How should a service define resilience behavior for each dependency instead of applying a single retry policy everywhere?**

- Include criticality, retryable errors, idempotency, latency budget, rate limits, fallback correctness, and dependency quotas.
- How would you stop retries from multiplying across gateway, application, SDK, and worker layers?

### Q10.8 [L] (Scenario) — Regional Traffic and Degradation

**Scenario:** A platform spans regions and depends on a small number of shared services whose capacity is limited during failover.

**Question:** Design routing, regional load shedding, failover priorities, and dependency protection so a regional event does not overwhelm the surviving regions.

- How would you avoid routing traffic into a region that is technically reachable but lacks recovery capacity?
- Which drills and measurements would validate the plan?

---

## 11. Consistency, Transactions & Message Guarantees

### Q11.1 [S] — Consistency Models

**What is the difference between linearizability, sequential consistency, read-after-write consistency, and eventual consistency?**

- Use a concrete example to show which observations each model permits.
- How should the business invariant determine the required consistency level rather than choosing the strongest option by default?

### Q11.2 [S] — CAP and PACELC

**What does the CAP theorem guarantee about consistency and availability during a network partition, and what additional trade-off does PACELC highlight?**

- Explain the conditions under which CAP applies and why it is misleading to reduce all database design to “pick any two.”
- How do latency, replication topology, failure assumptions, and the selected consistency model affect a real design?

### Q11.3 [S] — Optimistic Concurrency and Conflicts

**How would you detect and resolve concurrent updates to the same business entity?**

- Compare version columns/ETags, compare-and-swap, pessimistic locking, merge rules, and explicit user conflict resolution.
- When is last-write-wins unacceptable, and when is automatic merging unsafe?

### Q11.4 [S] — Quorums, Leaders, and Consensus

**How do quorum reads/writes, leader-based replication, leader election, and consensus relate—and what do they not guarantee on their own?**

- Discuss the role of replica count, read/write quorum intersection, failure assumptions, and the exact consistency model provided by a particular implementation.
- Why are clocks and leases not substitutes for a correct consensus or fencing mechanism when split-brain writes are possible?

### Q11.5 [S] (Scenario) — Financial Balance Invariant

**Scenario:** A financial system needs highly available balance reads, while transfers must never overspend an account even when requests are concurrent or a region is unavailable.

**Question:** Define the invariants and propose a storage and transaction model that protects them.

- Which read paths can tolerate staleness, and which operations require authoritative coordination?
- How would you reconcile timeouts, duplicate commands, and uncertain transaction outcomes?

### Q11.6 [L] — Consistency Decisions by Business Invariant

**How would you map business invariants to transaction boundaries, consistency requirements, idempotency, reconciliation, and compensation?**

- Explain which invariants must be enforced synchronously and which can be repaired asynchronously.
- How would you document accepted inconsistency and assign ownership for reconciliation?

---

## 12. Partitioning & Hot-Key Design

### Q12.1 [S] — Partitioning Strategies

**Compare range, hash, directory-based partitioning, and consistent hashing. What workload and operational conditions favor each?**

- Discuss data locality, range queries, skew, hotspots, shard count, metadata management, and movement of existing data.
- Why does consistent hashing reduce some remapping during topology changes but not automatically solve hot keys or rebalancing?

### Q12.2 [S] — Choosing a Partition Key

**How would you choose a partition key for a multi-tenant, write-heavy workload?**

- Consider distribution, query locality, transaction scope, tenant growth, ordered access, and operational isolation.
- What measurements would reveal a bad key before it becomes a production incident?

### Q12.3 [S] — Hot Keys and Hot Tenants

**How do hot keys and hot partitions arise, and how can you mitigate them without destroying ordering or tenant isolation?**

- Compare caching, key salting, write aggregation, dedicated partitions for large tenants, admission control, and changes to the data model.
- What new read amplification or merge complexity can these mitigations introduce?

### Q12.4 [S] — Cross-Partition Operations

**How would you design queries and business operations that span multiple partitions?**

- Discuss scatter-gather, precomputed views, asynchronous workflows, transaction limits, and pagination over distributed results.
- How would you prevent one cross-partition query from consuming disproportionate resources?

### Q12.5 [L] (Scenario) — Resharding a Live System

**Scenario:** One shard is overloaded, and the current partition scheme is approaching its data or throughput limit. The service must keep accepting writes during migration.

**Question:** Design a staged resharding process with routing changes, backfill, concurrent-write handling, verification, and cutover.

- How would you avoid split ownership, lost updates, and inconsistent reads while data moves?
- What metrics or correctness checks would trigger a pause or rollback?

---

## 13. Failure Domains & Multi-Region Design

### Q13.1 [S] — Active-Passive and Active-Active

**How do active-passive and active-active regional architectures differ in availability, latency, consistency, cost, and operational complexity?**

- Distinguish multi-zone resilience within a region from recovery after a regional outage.
- What data ownership or conflict model does active-active require for concurrent writes?

### Q13.2 [S] — RTO and RPO

**What are recovery time objective (RTO) and recovery point objective (RPO), and how do they shape disaster-recovery design?**

- Relate the targets to backup frequency, replication, promotion decisions, dependency recovery, and validation time.
- How would you demonstrate the targets through a timed recovery exercise rather than infer them from architecture diagrams?

### Q13.3 [S] — Failure Domains and Cell Architecture

**How do you identify single points of failure and design isolation boundaries that reduce blast radius?**

- Discuss availability zones, cells or shards, shared control planes, common credentials, DNS, regional dependencies, and correlated failure.
- Why does deploying multiple replicas not eliminate a shared dependency as a single point of failure?

### Q13.4 [S] — Graceful Degradation

**How would you decide which features should remain available when dependencies or regions fail?**

- Separate core transactions from optional recommendations, analytics, enrichment, and other non-critical features.
- How do you keep degraded behavior correct, secure, observable, and understandable to users?

### Q13.5 [S] (Scenario) — Availability Target with a Single-Region Database

**Scenario:** A product requires 99.99% service availability, but its database and several supporting dependencies exist only in one region.

**Question:** Assess the end-to-end availability target, identify the real failure domains, and present realistic options with their costs and data-loss risks.

- How would you quantify the availability contribution of dependencies and maintenance events?
- Which recovery tests must succeed before the target can be claimed?

### Q13.6 [L] (Scenario) — Regulated Global Platform

**Scenario:** A platform serves users in several jurisdictions, has data-residency obligations, and must recover from a regional outage.

**Question:** Design traffic routing, data ownership, replication, failover, and disaster recovery while preserving the applicable residency constraints.

- Which services and metadata may cross regional boundaries, and how would you verify that policy?
- How would you handle a region that is reachable but must remain isolated for compliance reasons?

---

## 14. Security, Abuse & Tenant Isolation

### Q14.1 [S] — Trust Boundaries and Threat Modeling

**How would you identify trust boundaries and perform threat modeling for a system design?**

- Consider actors, assets, entry points, data flows, privilege transitions, abuse cases, and threats introduced by third-party dependencies.
- How would threat scenarios drive concrete controls and tests rather than remain a checklist document?

### Q14.2 [S] — Authentication, Authorization, and Least Privilege

**How do authentication and authorization differ, and how should identity and policy enforcement be placed across system boundaries?**

- Discuss service identities, user context propagation, least privilege, token validation, policy ownership, and reauthorization for sensitive operations.
- Why is trusting a tenant or user ID supplied by the caller insufficient to authorize access to that tenant’s data?

### Q14.3 [S] — Tenant Isolation

**How would you isolate tenants across API, application, cache, database, storage, logs, background jobs, and operational tooling?**

- Compare shared tables with tenant keys, schema/database per tenant, and dedicated deployments.
- How would you test for cross-tenant access, noisy-neighbor effects, and information leakage through identifiers, errors, timing, or metrics?

### Q14.4 [S] — Encryption and Key Management

**How would you protect data in transit and at rest, manage secrets and encryption keys, and respond to key compromise?**

- Discuss key rotation, revocation, access logging, separation of duties, backup protection, token lifetime, and recovery procedures.
- Which actions are needed beyond rotating a signing key to limit the impact of already-issued tokens or exposed data?

### Q14.5 [S] — Abuse Prevention and Resource Exhaustion

**How would you protect an API from automated abuse and expensive requests that evade a simple per-IP rate limit?**

- Combine identity- or tenant-based quotas, endpoint cost controls, concurrency limits, anomaly detection, bot defenses, and upstream protection.
- How would you avoid punishing legitimate users behind shared NATs or relying solely on easily spoofed client attributes?

### Q14.6 [S] — Upload and Content Delivery Security

**How would you design a public file-upload service so uploaded content cannot become a path to malware distribution or server compromise?**

- Consider size/type validation, untrusted filenames and metadata, quarantine, content scanning, isolated processing, authorization, safe download headers, and revocation.
- What happens when scanning is unavailable or a file is discovered to be malicious after distribution?

### Q14.7 [S] — Audit, Retention, and Deletion

**How would you reconcile long-term audit retention with privacy, deletion, legal-hold, and data-residency obligations?**

- Distinguish immutable audit evidence from personal or business data that may have separate retention rules.
- How would you propagate deletion through replicas, search indexes, caches, analytics, backups, and derived data while preserving lawful exceptions?

### Q14.8 [L] (Scenario) — Signing-Key Compromise

**Scenario:** A signing key used to validate access tokens is suspected to be compromised, and several services cache authorization decisions.

**Question:** Describe immediate containment, key rotation or revocation, token and cache invalidation, impact assessment, and recovery.

- How would you distinguish tokens signed by the compromised key and safely move consumers to the new key?
- What evidence would establish that the incident is contained without exposing more sensitive data?

### Q14.9 [A] — Enterprise Security Guardrails

**How would you define enterprise security guardrails that preserve consistent minimum protection while allowing teams to meet domain-specific risks?**

- Which policies should be enforced centrally, and which decisions belong to service owners?
- How would you measure control effectiveness, exception age, incident reduction, and developer friction?

---

## 15. Observability, Operability & Troubleshooting

### Q15.1 [J–M] — Logs, Metrics, Traces, and Alerts

**What different questions are logs, metrics, distributed traces, and alerts designed to answer?**

- Explain how they complement one another when investigating a failing request across multiple services.
- Why should an alert normally represent user impact or an actionable risk rather than merely the presence of an unusual log line?

### Q15.2 [M] — Golden Signals and SLOs

**How would you select service-level indicators and objectives for a user-facing service?**

- Discuss latency percentiles, traffic, errors, saturation, successful business outcomes, measurement windows, and the risk of optimizing a metric that does not reflect user experience.
- How should error-budget burn influence release and reliability work?

### Q15.3 [S] — Correlation and Distributed Tracing

**How would you trace a single request across gateways, services, queues, and background workers?**

- Compare trace context with a correlation or request ID, and explain how context should be propagated across asynchronous boundaries.
- How would you handle missing spans, sampling, sensitive fields, and high-cardinality attributes?

### Q15.4 [S] — Latency Decomposition

**How would you break down end-to-end latency to identify the component that dominates p99 response time?**

- Examine queueing, application work, locks, network time, resource pools, database queries, and downstream dependencies.
- How would you correlate traces with saturation metrics without assuming that the slowest span alone is the root cause?

### Q15.5 [S] — Memory Growth and Resource Saturation

**How would you distinguish a memory leak from expected cache growth, retained queues, workload changes, or runtime behavior?**

- Describe a safe diagnostic process using trends, heap snapshots or dumps, allocation data, garbage-collection telemetry, and controlled comparisons.
- What other constrained resources—threads, connections, file handles, queues—can produce similar symptoms?

### Q15.6 [S] — High-Cardinality Telemetry and Cost

**How do high-cardinality labels, excessive log volume, and indiscriminate trace retention affect an observability platform?**

- Discuss sampling, aggregation, exemplars or trace links, retention tiers, redaction, and protecting telemetry from sensitive data exposure.
- How would you preserve diagnostic value during a high-impact incident while controlling cost?

### Q15.7 [S] (Scenario) — Tail Latency Regression

**Scenario:** p99 latency triples after a release, but average latency and overall error rate remain mostly unchanged.

**Question:** Organize an investigation to determine whether the regression comes from a small subset of requests, a resource pool, a downstream dependency, or an architectural change.

- Which comparisons would you make across versions, tenants, request sizes, routes, and regions?
- What would justify rollback, traffic shifting, or a targeted mitigation?

### Q15.8 [S] — Runbooks and Incident Learning

**What makes an operational runbook useful, and how should incident reviews reduce the chance or impact of recurrence?**

- Include detection, triage, mitigation, safe diagnostics, escalation, recovery verification, and clear decision ownership.
- How would you track corrective actions and evaluate whether they actually reduced incident frequency, duration, or impact?

### Q15.9 [L] — Operability by Design

**How would you make observability, safe production diagnostics, dependency mapping, and incident response part of system design rather than afterthoughts?**

- Which capabilities should be reusable platform defaults, and where does a domain-specific signal or runbook remain necessary?
- How would you measure detection time, mitigation time, repeat incidents, and alert quality?

---

## 16. Rate Limiting & Unique ID Generation

### Q16.1 [S] — Rate-Limiting Algorithms

**Compare token bucket, leaky bucket, fixed window, and sliding-window rate limiting.**

- Explain the effect each has on burst behavior, memory/state requirements, accuracy, and implementation cost.
- How do you distinguish a request-rate limit from a concurrent-request limit or a quota over a billing period?

### Q16.2 [S] — Distributed Rate Limiting

**How would you enforce a rate limit across multiple application instances or regions?**

- Compare a centralized counter, atomic shared state, token allocation to local nodes, and approximate local enforcement.
- What consistency, latency, cost, and availability trade-offs are appropriate for abuse protection versus a strict financial quota?

### Q16.3 [S] — Fairness and Quota Design

**How would you design fair quotas for tenants with different plans, priorities, and request costs?**

- Consider per-identity and per-resource limits, weighted cost, burst allowances, concurrency caps, starvation, and noisy-neighbor protection.
- How should clients learn that they are throttled and know when retrying is appropriate?

### Q16.4 [S] — Distributed Identifier Strategies

**Compare database sequences, random UUIDs, time-ordered identifiers, and worker/region-based IDs.**

- Discuss uniqueness assumptions, ordering, index locality, coordination, clock rollback, identifier leakage, and collision handling.
- Why does a time-ordered identifier not necessarily provide a globally correct causal order?

### Q16.5 [S] (Scenario) — Compact URL Keys

**Scenario:** A URL-shortening service needs short, unique public keys at high throughput across several regions.

**Question:** Compare random keys, allocated numeric ranges encoded with a compact alphabet, and time/worker-based identifiers. Recommend a strategy and explain how uniqueness is enforced.

- How would you account for retries, enumeration abuse, collision handling, key-space exhaustion, and data-store hotspots?

### Q16.6 [L] — Operational Guarantees for Limits and IDs

**How would you define, test, and operate rate-limit and ID-generation guarantees across a distributed platform?**

- Include clock and failover behavior, state recovery, strict versus approximate enforcement, observability, and client-facing semantics.
- How would you prove that a limit is met within its stated tolerance during regional failure or rapid scale-out?

---

## 17. Real-Time Systems

### Q17.1 [S] — Persistent Connections

**What architectural challenges arise when a service maintains a large number of persistent WebSocket or similar connections?**

- Discuss connection distribution, memory per connection, heartbeats, load-balancer timeouts, authentication expiry, reconnect storms, and backpressure.
- Why is connection capacity different from message-processing capacity?

### Q17.2 [S] — Fan-Out, Presence, and Routing

**How would you route a message to a user connected through any of many gateway instances and maintain an approximate presence indicator?**

- Consider connection registries, partitioning, multiple devices, expiration/leases, stale presence, fan-out, and offline delivery.
- Which correctness guarantees does presence need, and which can be eventual?

### Q17.3 [S] — Delivery and Reconnection

**How should a real-time client recover missed events after a disconnect or gateway failure?**

- Discuss sequence numbers or cursors, replay windows, acknowledgements, deduplication, durable history, and snapshot/resynchronization protocols.
- How would you prevent a reconnect storm from overwhelming the service?

### Q17.4 [S] (Scenario) — Large-Scale Chat

**Scenario:** A chat product must support millions of persistent connections, bursts of room activity, offline users, and regional failover.

**Question:** Design connection gateways, message routing, durable storage, fan-out, reconnect/replay, and overload controls.

- How would you treat one extremely active room differently from a typical room?
- What delivery, ordering, retention, and availability guarantees would you state to product stakeholders?

### Q17.5 [L] — Real-Time Platform Trade-Offs

**How would you evaluate whether a real-time feature needs a custom connection platform or can use a managed service?**

- Compare concurrency pricing, latency, protocol control, replay, integrations, regional support, operational ownership, and portability.
- Which metrics would show that the service meets its real-time objective at peak load?

---

## 18. Deployment & Schema Evolution

### Q18.1 [S] — Deployment Strategies

**How do rolling, blue-green, and canary deployments differ in risk, capacity needs, validation, and rollback speed?**

- Discuss mixed-version operation, traffic shifting, health signals, database compatibility, and the ability to reverse a release.
- What does a healthy canary need to measure besides process health?

### Q18.2 [S] — Expand-and-Contract Migrations

**How would you evolve a database schema or event contract when old and new application versions run at the same time?**

- Describe additive expansion, dual compatibility, backfill, code cutover, verification, and eventual contract removal.
- Why can rolling back application code fail to restore compatibility after an irreversible data transformation?

### Q18.3 [S] — Feature Flags and Release Safety

**How do feature flags separate deployment from release, and what risks appear when flags are long-lived?**

- Discuss default behavior, authorization boundaries, experiment isolation, cleanup, observability, and emergency disablement.
- Why should a feature flag not be treated as a replacement for secure authorization or a sound data migration?

### Q18.4 [S] (Scenario) — Mixed-Version Failure

**Scenario:** A canary works when tested alone but fails when old and new instances communicate during a rolling deployment.

**Question:** Diagnose possible API, event, database, cache, and serialization incompatibilities, then propose a safer rollout plan.

- How would you test realistic mixed-version combinations before deployment?
- What is the recovery plan if a contract has already been consumed by a newer client or persisted into data?

### Q18.5 [L] — Deployment Governance

**How would you establish delivery guardrails for compatibility, canary evaluation, rollback, and high-risk changes without forcing every team into the same release schedule?**

- Which checks should be automated and blocking, and which require explicit risk acceptance?
- How would you measure deployment failure rate, recovery time, and the cost of overly restrictive controls?

---

## 19. Cost Engineering & Performance

### Q19.1 [S] — Cost Drivers and Unit Economics

**How would you measure the cost of serving a workload and decide whether an architectural change improves value?**

- Include compute, storage, I/O, bandwidth, egress, managed-service charges, observability, support, and operational effort.
- Which unit economics—such as cost per successful transaction, active tenant, or GB processed—best reflect the product?

### Q19.2 [S] — Managed Versus Self-Hosted

**How would you compare a managed service with a self-hosted alternative?**

- Evaluate reliability, scale limits, security responsibilities, operational staffing, migration cost, exit strategy, and total cost of ownership rather than infrastructure price alone.

### Q19.3 [S] — Tail Latency and Queueing

**Why can a small amount of queueing or a slow dependency dominate tail latency, and how would you reduce the effect?**

- Discuss bounded queues, concurrency limits, batching, request coalescing, admission control, and end-to-end latency budgets.
- Under which conditions can batching or asynchronous processing improve throughput while worsening individual request latency?

### Q19.4 [S] (Scenario) — Cost Grows Faster Than Traffic

**Scenario:** Infrastructure cost doubles every six months, while successful request volume grows only modestly.

**Question:** Identify how you would attribute cost to workload, resource utilization, architecture, data retention, traffic routing, and observability.

- Which changes would you trial first, and what performance or reliability guardrails would constrain optimization?
- How would you avoid improving unit cost while degrading user outcomes or transferring costs to another team?

### Q19.5 [S] — Performance Diagnosis

**How do you determine whether the next performance improvement should target application compute, database queries, network calls, caching, or concurrency?**

- Start with representative measurements and a baseline, then form a hypothesis and change one major factor at a time.
- How would you compare improvements across p50/p95/p99 latency, throughput, error rate, and cost?

### Q19.6 [L] — Performance and Cost Governance

**How would you set performance and cost guardrails that guide teams without imposing a single architecture on all workloads?**

- Consider budgets, service classes, capacity forecasts, load-test expectations, cost attribution, and explicit exception review.
- How would you handle conflicting incentives—for example, one team reducing its compute bill while increasing shared database load?

---

## 20. Architecture Evolution, Governance & Platform

### Q20.1 [S] — Modular Monolith Versus Distributed Services

**How would you decide between a modular monolith and independently deployed services for a new or evolving product?**

- Consider domain boundaries, team ownership, release independence, scaling differences, operational maturity, and the cost of remote calls and distributed data.
- What evidence would justify extracting a service, and what evidence would argue for improving modularity inside the existing deployment?

### Q20.2 [S] — Strangler and Incremental Modernization

**How would you modernize a legacy system incrementally while keeping features shipping and preserving the ability to roll back?**

- Explain current-state dependency mapping, seams for extraction, coexistence, data ownership, routing, compatibility, and risk-based sequencing.
- How would you avoid a prolonged dual-running state becoming a permanent source of inconsistent behavior?

### Q20.3 [S] — Reversible Decisions and ADRs

**How do you distinguish reversible from hard-to-reverse architecture decisions, and how should an architecture decision record help?**

- Record the context, constraints, alternatives, assumptions, consequences, and evidence that would trigger reconsideration.
- How would you prevent decision records from becoming stale documentation rather than useful decision history?

### Q20.4 [S] — Coupling and Independent Delivery

**A system has dozens of services, yet almost every release requires coordinated deployment. How would you diagnose and reduce the coupling?**

- Examine shared databases, synchronous call chains, event contracts, shared libraries, version negotiation, and cross-team ownership.
- How would you decide whether the right fix is contract evolution, data ownership changes, consolidation, or a different deployment boundary?

### Q20.5 [S] — Architecture Fitness Functions and Guardrails

**How can architecture constraints be made testable through automated fitness functions, contract checks, security controls, and operational guardrails?**

- Which controls should be enforced in code or pipelines, and which require a human decision because context matters?
- How would you handle justified exceptions, expiration dates, and gradual migration from legacy designs?

### Q20.6 [S] — Build Versus Buy and Technology Lifecycle

**How would you decide whether to build, buy, or adopt a managed capability, and how would you manage its lifecycle?**

- Evaluate differentiation, time to value, operational burden, integration fit, data and exit constraints, vendor risk, and support lifecycle.
- What would trigger re-evaluation, replacement, or retirement?

### Q20.7 [S] — Organization and Ownership Boundaries

**How should business capabilities, bounded contexts, team ownership, data ownership, and deployment ownership influence architecture?**

- Explain Conway’s Law as a useful organizational observation, not a deterministic rule.
- What signals indicate that a team or service boundary creates excessive coordination or unclear accountability?

### Q20.8 [S] — Integration and Data Platform Boundaries

**How would you choose between synchronous APIs, events, streams, batch integration, and workflow orchestration across internal and external systems?**

- Account for partner SLA gaps, data ownership, replay, versioning, delivery guarantees, latency, and auditability.
- How would you keep operational transactions, analytical workloads, and shared reference data from becoming tightly coupled?

### Q20.9 [S] (Scenario) — A Shared Platform Becomes a Bottleneck

**Scenario:** A central platform promises reusable deployment, observability, security, and configuration capabilities, but every team request requires platform-team intervention.

**Question:** Redesign the ownership and self-service model so that common controls are reusable without making the platform team a delivery gate.

- Which capabilities should be paved roads, APIs, templates, or policy guardrails?
- How would you measure adoption, time to provision, escape rates, and platform-team load?

### Q20.10 [L] (Scenario) — Standardization Without Centralized Approval

**Scenario:** Teams use different technologies for similar workloads. A central review board has become a bottleneck, but unrestricted choice increases support and security costs.

**Question:** Propose a governance model that standardizes justified defaults, documents approved alternatives, and allows exceptions based on evidence.

- How would you sunset technologies and handle teams that cannot migrate at the same pace?
- How would you assess whether the model improves delivery and reliability rather than merely increasing standardization?

### Q20.11 [L] — Modernization Outcomes

**How would you plan and measure architecture evolution over several quarters without treating the number of extracted services or adopted technologies as success?**

- Consider lead time, change failure rate, dependency risk, reliability, cost, team autonomy, security exposure, and delivery of business capabilities.
- How would you sequence work when feature delivery, regulatory deadlines, and platform investment compete for the same capacity?

### Q20.12 [A] (Scenario) — Enterprise Architecture Strategy

**Scenario:** An enterprise has legacy systems, multiple business units, regulatory requirements, a growing cloud footprint, and conflicting incentives around cost and reliability.

**Question:** Establish principles, decision rights, reference patterns, guardrails, exception handling, modernization priorities, and measurable outcome reviews.

- What should be mandated centrally, and what belongs to the teams closest to the workload?
- How would the strategy evolve as technology, regulation, business priorities, and evidence change?

---

## 21. ASP.NET Core & .NET-Specific Concerns

### Q21.1 [M] — Stateless ASP.NET Core APIs

**What does statelessness mean for an ASP.NET Core API, and where can hidden instance-local state interfere with scaling or failover?**

- Consider sessions, in-memory caches, background work, temporary files, and singleton services.
- Which state belongs in a durable or shared system, and which may safely remain process-local?

### Q21.2 [M–S] — `HttpClient` Lifetime and DNS

**How should an ASP.NET Core service manage outbound HTTP clients, handlers, connection pooling, and DNS changes?**

- Compare clients created by `IHttpClientFactory` with long-lived clients configured with an appropriate `PooledConnectionLifetime`.
- Why is creating and disposing a fresh handler/client for every request often inefficient, and why is a factory-created `HttpClient` itself allowed to be short-lived?

### Q21.3 [S] — Outbound HTTP Resilience

**How would you configure outbound calls with deadlines, cancellation, retries, circuit breaking, and telemetry in a .NET service?**

- Explain why retries must be limited to appropriate operations and transient conditions, and why all attempts must fit within the caller’s budget.
- How would you prevent duplicated side effects if a remote operation completed but its response was lost?

### Q21.4 [S] — Async I/O and Thread-Pool Starvation

**How can blocking calls, sync-over-async, excessive concurrency, or unbounded work cause thread-pool starvation in an ASP.NET Core service?**

- How would you distinguish thread-pool starvation from CPU saturation, slow dependencies, connection-pool exhaustion, and lock contention?
- Why does adding `async` syntax alone not guarantee better throughput?

### Q21.5 [S] — Health Checks and Readiness

**How would you design liveness and readiness checks for an ASP.NET Core service with database and downstream dependencies?**

- What should cause the process to restart, what should stop new traffic, and what should only produce an alert?
- How could dependency checks in every health probe cause a restart or traffic-removal cascade?

### Q21.6 [S] — Caching, Rate Limiting, and `ProblemDetails`

**How would you apply output or distributed caching, rate limiting, and consistent `ProblemDetails` responses to an ASP.NET Core API?**

- Discuss cache variation and authorization boundaries, tenant-aware limits, status and error contracts, and avoiding sensitive exception details in client responses.
- Which controls belong in middleware, which belong in domain logic, and which need infrastructure support?

### Q21.7 [S] — OpenTelemetry and Runtime Diagnostics

**How would you instrument and diagnose a .NET service using logs, metrics, traces, runtime counters, allocation profiles, and dumps?**

- Which evidence would you gather first for rising p99 latency, increased GC pauses, or growing memory use?
- How would you capture useful diagnostics safely under production load?

### Q21.8 [S] (Scenario) — .NET Tail-Latency Regression

**Scenario:** A .NET service develops high p99 latency under load. CPU is moderate, memory rises gradually, and outbound dependency calls sometimes take longer than expected.

**Question:** Plan an investigation that separates runtime, thread-pool, HTTP connection, database pool, allocation, and downstream causes.

- Which counters, traces, and controlled experiments would you use before changing code or scaling instances?
- How would you verify the improvement under representative load?

### Q21.9 [L] — .NET Platform Standards

**Which .NET service defaults should be standardized across an organization, and which should remain workload-specific?**

- Consider HTTP client management, telemetry, health probes, cancellation, resilience policies, error contracts, caching, security, and performance testing.
- How would you keep shared libraries and templates from becoming a rigid or obsolete platform dependency?

---

## 22. Code Reading & Debugging

For each snippet, explain the behavior and assumptions, identify the highest-risk issue(s), propose a proportionate fix, and describe how you would test it. The examples are intentionally small; treat omitted types, dependency registrations, and surrounding application setup as context to be clarified rather than automatically as defects.

### Q22.1 [S] (Code) — HTTP Client Lifetime

```csharp
public async Task<Order?> GetOrderAsync(
    Uri uri,
    CancellationToken cancellationToken)
{
    using var client = new HttpClient();
    return await client.GetFromJsonAsync<Order>(uri, cancellationToken);
}
```

**Question:** What is the concern with creating and disposing an `HttpClient` for every operation, and what are the supported alternatives?

- Compare `IHttpClientFactory` with a long-lived client using an appropriate `PooledConnectionLifetime`.
- How would you account for handler lifetime, DNS changes, connection reuse, and request cancellation?

### Q22.2 [S] (Code) — Retry Policy

```csharp
public async Task<Result> SendAsync(CancellationToken cancellationToken)
{
    for (var attempt = 0; attempt < 3; attempt++)
    {
        try
        {
            return await _client.CallAsync(cancellationToken);
        }
        catch (Exception)
        {
            // Retry immediately.
        }
    }

    throw new InvalidOperationException("Operation failed.");
}
```

**Question:** Assume `_client.CallAsync` is a dependency wrapper that returns `Task<Result>`. What makes this retry loop unsafe or ineffective in a production service, and how would you redesign it?

- Which errors are transient, which should fail immediately, and how do operation semantics affect retry safety?
- How would you add bounded backoff with jitter, preserve the original failure, propagate cancellation, and respect an end-to-end deadline?

### Q22.3 [S] (Code) — Database and Message Dual Write

```csharp
public async Task ProcessPaymentAsync(
    Payment payment,
    CancellationToken cancellationToken)
{
    await _db.SavePaymentAsync(payment, cancellationToken);
    await _publisher.PublishAsync(
        new PaymentProcessed(payment.Id), cancellationToken);
}
```

**Question:** What failure window exists between the database commit and event publication, and how could you make the workflow recoverable?

- Compare a transactional outbox with an appropriate distributed transaction, including duplicate publication and consumer idempotency.
- What transaction boundary and crash-injection tests would prove the design is safe?

### Q22.4 [S] (Code) — Unbounded Query

```csharp
public async Task<List<Order>> GetOrdersAsync(CancellationToken cancellationToken)
{
    return await _db.Orders.ToListAsync(cancellationToken);
}
```

**Question:** Under what conditions can this query become a production problem, and how would you redesign the API and query path?

- Discuss pagination, deterministic ordering, projection, query plans, authorization filters, and limits on page size.
- When is cursor/keyset pagination preferable to offset pagination?

### Q22.5 [S] (Code) — Concurrent Updates

```csharp
var order = await _db.Orders.FindAsync([orderId], cancellationToken);
if (order is null)
{
    return Results.NotFound();
}

order.Status = "Shipped";
await _db.SaveChangesAsync(cancellationToken);
return Results.Ok(order);
```

**Question:** What can go wrong if concurrent requests update the same order, and what should determine the concurrency-control strategy?

- Discuss optimistic concurrency tokens, conditional updates, domain-state validation, transaction boundaries, and conflict responses.
- How would you test concurrent attempts to perform incompatible state transitions?

### Q22.6 [S] (Code) — Tenant Authorization

```csharp
app.MapGet("/api/orders/{id:int}", async (
    int id,
    AppDbContext db,
    CancellationToken cancellationToken) =>
{
    return await db.Orders.FindAsync([id], cancellationToken)
        is { } order
        ? Results.Ok(order)
        : Results.NotFound();
});
```

**Question:** What authentication and object-level authorization risks should be assessed before exposing this endpoint in a multi-tenant system?

- How would you scope the lookup to the authenticated tenant and enforce the authorization policy at the correct boundary?
- What tests would detect cross-tenant access and information leaks through status codes or error details?

### Q22.7 [S] (Code) — Idempotent Payment Creation

```csharp
app.MapPost("/api/payments", async (
    CreatePaymentRequest request,
    AppDbContext db,
    CancellationToken cancellationToken) =>
{
    var payment = new Payment(request.OrderId, request.Amount);
    db.Payments.Add(payment);
    await db.SaveChangesAsync(cancellationToken);

    return Results.Created($"/api/payments/{payment.Id}", payment);
});
```

**Question:** If clients retry after a timeout, how could duplicate payment records or duplicate financial effects occur, and what design would prevent them?

- Define the idempotency-key scope, request fingerprint, persistence/uniqueness constraint, concurrent-request behavior, and replayed response.
- Why should a payment workflow also enforce domain invariants and use provider idempotency where available?

### Q22.8 [S] (Code) — Cancellation and Response Handling

```csharp
public async Task<string> GetStatusAsync(
    Uri uri,
    CancellationToken cancellationToken)
{
    using var response = await _httpClient.GetAsync(uri, cancellationToken);
    return await response.Content.ReadAsStringAsync(cancellationToken);
}
```

**Question:** What response-handling, timeout, and resilience decisions remain unspecified in this method?

- Discuss status-code handling, response-body limits, application-specific treatment of transient errors, and request deadlines.
- Should every non-success response be converted to an exception, or should some status codes be handled explicitly?

### Q22.9 [S] (Code) — Structured Logging

```csharp
_logger.LogInformation("Order {OrderId} processed for tenant {TenantId}",
    order.Id, tenantId);
```

**Question:** What makes this more useful than interpolated or unstructured log text, and what safeguards are still needed?

- Discuss stable field names, correlation/trace context, sensitive data, high-cardinality values, and event meaning.
- How would you avoid logging credentials, payment data, or excessive personal information while retaining diagnostic value?

### Q22.10 [S] (Code) — Cache Key Isolation

```csharp
public async Task<Order?> GetOrderAsync(
    string tenantId,
    int orderId,
    CancellationToken cancellationToken)
{
    var cacheKey = $"order:{orderId}";
    var cached = await _cache.GetAsync<Order>(cacheKey, cancellationToken);
    if (cached is not null)
    {
        return cached;
    }

    var order = await _repository.GetForTenantAsync(
        tenantId, orderId, cancellationToken);
    if (order is not null)
    {
        await _cache.SetAsync(cacheKey, order, cancellationToken);
    }

    return order;
}
```

**Question:** What tenant-isolation flaw can occur in this cache flow, and how would you fix and test it?

- Consider tenant-scoped keys, authorization before returning cached data, invalidation, and the consequences of previously populated shared keys.

---

## 23. Scenario-Based Interviews

These longer prompts are intended for 20–40 minute discussions. Ask the candidate to clarify requirements, state workload assumptions, sketch the architecture and key contracts, reason about failure and security, and define how the design will be validated. Avoid grading solely on the named technologies selected.

### Q23.1 [S] (Scenario) — URL Shortening Service

**Scenario:** Design a URL-shortening service that creates compact links, redirects users globally, tracks click analytics, and supports link expiry or revocation. Read traffic is much higher than creation traffic, and popular links can become extremely hot.

**Question:** Propose the APIs, key-generation strategy, metadata store, redirect path, caching, analytics pipeline, and abuse controls.

- Which data must be authoritative on the redirect path, and which analytics can be asynchronous?
- How would you mitigate hot keys, malicious links, enumeration, collisions, and regional failure?
- Which metrics and load tests would validate redirect latency and correctness?

### Q23.2 [S] (Scenario) — Social Activity Feed

**Scenario:** Build a feed for users following other users. Some accounts have millions of followers, reads greatly outnumber writes, and users expect recent posts to appear quickly.

**Question:** Compare fan-out-on-write, fan-out-on-read, and a hybrid feed architecture.

- How do celebrity accounts, freshness, storage amplification, deletion, and ranking affect the design?
- How will you handle duplicate feed entries, backfills, and a delayed fan-out pipeline?

### Q23.3 [S] (Scenario) — Large File Sharing

**Scenario:** Users upload very large files from unreliable networks, resume interrupted uploads, share files with selected recipients, and download them from multiple continents.

**Question:** Design upload and download paths, metadata and object storage, resumability, authorization, virus scanning, and global delivery.

- How would multipart uploads, content hashes, temporary upload state, CDN caching, and revocation interact?
- How would you prevent unscanned or revoked content from being distributed?

### Q23.4 [S] (Scenario) — Multi-Provider Notification Platform

**Scenario:** A platform sends email, SMS, and push notifications through providers with different quotas, latency, pricing, delivery reports, and outage patterns. Business messages must not be silently lost, but duplicates are costly.

**Question:** Design the ingestion API, queue topology, prioritization, provider selection, retry policy, deduplication, and delivery-status model.

- How would you handle provider failover, poison messages, consent/unsubscribe rules, per-tenant quotas, and delayed delivery?
- Which guarantees can you offer when providers do not expose a reliable exactly-once send operation?

### Q23.5 [S] (Scenario) — Search Autocomplete

**Scenario:** An autocomplete API must return suggestions within a tight latency budget while the underlying catalogue changes frequently. Query popularity is highly skewed, and ranking quality matters.

**Question:** Design indexing, update propagation, prefix search, caching, ranking, and fallback behavior.

- How would you balance index freshness, memory footprint, personalization, and response latency?
- How would you measure relevance as well as technical performance, and protect against expensive or abusive queries?

### Q23.6 [S] (Scenario) — Webhook Delivery Platform

**Scenario:** Your system must deliver events to customer-controlled webhook endpoints. Endpoints may be slow, unavailable, rate-limited, or malicious, and customers need delivery history and replay.

**Question:** Design subscriptions, durable delivery, per-endpoint queues, signatures, retries, deduplication guidance, replay, and operational isolation.

- How would you prevent one failing endpoint from delaying unrelated customers?
- How would you defend against SSRF, secret leakage, endpoint changes, and replay of old signed requests?
- What delivery contract would you publish to customers?

### Q23.7 [S] (Scenario) — Real-Time Metrics Ingestion

**Scenario:** Devices send high-volume metrics with intermittent connectivity, out-of-order timestamps, duplicates, and bursts after reconnecting. Customers need recent dashboards and longer-term analytics.

**Question:** Design ingestion, buffering, partitioning, validation, time-series storage, downsampling, retention, and query paths.

- How would you distinguish event time from ingestion time and handle late data?
- What backpressure or sampling behavior is acceptable during overload, and how would users learn that data is incomplete?

### Q23.8 [S] (Scenario) — Multi-Tenant SaaS Under Uneven Load

**Scenario:** A SaaS platform shares much of its infrastructure across tenants. A small number of large customers generate most traffic, need stronger isolation, and may have different regulatory obligations.

**Question:** Design tenant identity boundaries, data partitioning, quotas, noisy-neighbor controls, per-tenant observability, and options for dedicated capacity.

- What evidence would trigger moving a tenant to dedicated resources?
- How would you prevent cross-tenant access and support tenant-specific retention or regional placement without fragmenting the whole platform?

### Q23.9 [S] (Scenario) — Order and Payment Workflow

**Scenario:** An order requires inventory reservation, payment authorization, order confirmation, and notification. Dependencies can time out after completing work, events may be duplicated, and some actions can be compensated only partially.

**Question:** Design the workflow state model, transaction boundaries, idempotency, outbox, retries, compensation, and reconciliation.

- Which invariants must always hold, and how do you represent an uncertain external payment outcome?
- How would operations safely resume stuck workflows and audit potential duplicate financial effects?

### Q23.10 [S] (Scenario) — Real-Time Collaborative Workspace

**Scenario:** Users in different regions edit shared workspace data concurrently. They expect fast local interactions, durable changes, presence indicators, and recovery from disconnects; not every field can be merged blindly.

**Question:** Design command synchronization, conflict handling, persistence, presence, reconnect/replay, and regional behavior.

- Which edits can use last-write-wins, and which require version checks, domain conflict resolution, or CRDT-like semantics?
- How would you handle stale clients, duplicate commands, and simultaneous regional failure?

### Q23.11 [S] (Scenario) — Live Search and Reporting Across Services

**Scenario:** A business dashboard combines frequently updated operational data owned by several teams and must support both low-latency filtering and historical analysis.

**Question:** Propose source-of-truth boundaries, event/CDC pipelines, read models, analytical storage, freshness indicators, and backfill/reconciliation procedures.

- How would you keep search and reporting data from being mistaken for authoritative transactional state?
- How would schema evolution, deletion requests, and data lineage be handled across the pipeline?

### Q23.12 [S] (Scenario) — External Partner Integration

**Scenario:** A critical partner exposes a slow, inconsistently available API with strict quotas and occasional contract changes. The business needs to continue core operations during partner outages.

**Question:** Design an integration boundary with timeouts, retries, circuit breaking, queuing, state reconciliation, contract validation, and degraded behavior.

- Which requests can be delayed and which must fail clearly?
- How would you avoid retry amplification and detect semantic changes that do not break the protocol but change the meaning of responses?

### Q23.13 [L] (Scenario) — Scaling a Write-Heavy System

**Scenario:** A write-heavy service is nearing a single database’s capacity. The business requires continuous writes, existing clients cannot all upgrade at once, and cross-entity queries are important.

**Question:** Compare optimization, vertical scaling, partitioning, sharding, and derived read models; then design a staged migration with measurable safety gates.

- How would you select a partition key, preserve required constraints, and handle traffic while records move?
- What is the rollback plan if verification finds divergence after cutover?

### Q23.14 [L] (Scenario) — Global Platform with Recovery Constraints

**Scenario:** A platform serves users across several continents, has strict latency objectives, must protect regional data boundaries, and requires a defined recovery point and time after a regional outage.

**Question:** Design the regional topology, routing, data ownership, replication, identity dependencies, failure isolation, and disaster-recovery exercises.

- Which operations can be served locally, and which need cross-region coordination?
- How would you prove the RTO/RPO and residency properties under a realistic regional isolation test?

### Q23.15 [L] (Scenario) — Modernizing Without Stopping Delivery

**Scenario:** A revenue-generating legacy system has a shared database, tightly coupled releases, limited automated tests, and weekly feature commitments. A replacement cannot be delivered as a single big-bang program.

**Question:** Develop a phased modernization plan covering discovery, boundaries, data migration, compatibility, traffic shifting, testing, rollback, and ownership.

- Which first change would reduce risk while producing measurable value?
- How would you balance architecture investment with feature delivery and regulatory commitments?
- Which outcome measures would demonstrate improved delivery, reliability, or cost?

### Q23.16 [A] (Scenario) — Enterprise Architecture Strategy

**Scenario:** An enterprise contains multiple business units, legacy platforms, regulatory workloads, duplicated capabilities, inconsistent technology choices, and conflicting targets for cost, reliability, and delivery speed.

**Question:** Propose an architecture strategy covering principles, reference patterns, platform capabilities, data and integration governance, security guardrails, modernization priorities, and decision rights.

- What should be mandatory versus advisory, and how should exceptions be reviewed and expire?
- How would you fund shared capabilities without making the central platform a bottleneck?
- Which business and engineering outcomes would demonstrate that the strategy is working, and how would you revise it when the evidence changes?
