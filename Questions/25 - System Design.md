# System Design — Interview Question Bank

**Purpose:** A curated, interview-ready question bank covering system design fundamentals, requirements and trade-offs, core building blocks, data and consistency decisions, scalability, resilience, security, observability, and enterprise architecture for software engineers, senior engineers, technical leads, and software architects. Questions are organized by topic, progress from fundamentals to architect-level reasoning, and include realistic scenario-based questions with structured follow-ups. Main questions are independently understandable; follow-ups explore depth, trade-offs, failure modes, and production implications.

**How to use:** Levels indicate the depth of reasoning expected — [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Questions marked **(Scenario)** describe a realistic engineering situation. Questions marked **(Code)** include a snippet to read and critique. Short alternatives are optional, more conversational ways to open the same topic. This bank focuses on system design as a discipline; microservices, DDD, Kubernetes, cloud platforms, and .NET/ASP.NET Core implementation have separate banks, though cross-references are noted where useful.

---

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

**Q1.1 [J]** What is a data structure, and what is algorithmic complexity?

**Q1.2 [J]** What is Big-O notation, and why does it matter?

**Q1.3 [J]** What is DNS, and how does DNS resolution work?

**Q1.4 [J]** What is TCP, and what is TLS?

**Q1.5 [J]** What is HTTP, and what is a proxy?

**Q1.6 [M]** What is a load balancer, and how does it work?

**Q1.7 [M]** What is a relational database, and what is an index?

**Q1.8 [M]** What is a transaction, and what is ACID?

**Q1.9 [M]** What is replication, and how does it work?

**Q1.10 [S]** What is a process, what is a thread, what is concurrency, and what is parallelism?

**Q1.11 [S]** What is network latency, and what is partial failure?

**Q1.12 [S]** What is a distributed system, and why are they hard?

**Q1.13 [S]** What is a clock, and why is ordering hard in distributed systems?

**Q1.14 [S]** What is back-of-the-envelope arithmetic, and how would you estimate QPS?

**Q1.15 [J]** How do you approach a system design interview, and what is your framework?

**Q1.16 [J]** What are functional requirements, and what are non-functional requirements?

**Q1.17 [M]** How do you define scope, and what assumptions do you establish?

**Q1.18 [M]** How do you estimate scale, and what factors matter?

**Q1.19 [S]** How do you design APIs, data models, and a high-level architecture?

**Q1.20 [S]** How do you find bottlenecks, and what would you optimize first?

**Q1.21 [S] (Scenario)** You are asked to design a new system with no traffic estimates.

Follow-up questions:

- **Q1.21.1:** Which questions and assumptions would you establish before drawing components?
- **Q1.21.2:** What would you do first?

**Q1.22 [L] (Scenario)** You are leading a system design discussion.

Follow-up questions:

- **Q1.22.1:** How would you structure the conversation and prioritize investigation?
- **Q1.22.2:** How would you handle disagreement about the design?

**Q1.23 [A] (Scenario)** You are governing system design across an enterprise.

Follow-up questions:

- **Q1.23.1:** What governance would you put in place?
- **Q1.23.2:** How would you balance standardization against team autonomy?

---

## 2. Quality Attributes & Workload Characteristics

**Q2.1 [J]** What is scalability, and what is availability?

**Q2.2 [J]** What is reliability, and what is durability?

**Q2.3 [M]** What is consistency, and what is latency?

**Q2.4 [M]** What is throughput, and how does it differ from latency?

**Q2.5 [S]** What is maintainability, and what is security?

**Q2.6 [S]** What is cost, and how does it affect design?

**Q2.7 [S] (Scenario)** A product requires both sub-100 ms reads and immediately consistent global writes.

Follow-up questions:

- **Q2.7.1:** How would you expose and resolve the trade-off?
- **Q2.7.2:** What would you recommend to the product owner?

**Q2.8 [J]** What is read-heavy, and what is write-heavy?

**Q2.9 [J]** What is peak traffic, and what is average traffic?

**Q2.10 [M]** What is request-response, and what is asynchronous work?

**Q2.11 [M]** What is batch processing, and what is real-time processing?

**Q2.12 [S] (Scenario)** A workload is read-heavy with occasional writes.

Follow-up questions:

- **Q2.12.1:** How would you design for it?
- **Q2.12.2:** What caching and replication choices would you make?

**Q2.13 [S] (Scenario)** A workload is write-heavy with high throughput.

Follow-up questions:

- **Q2.13.1:** How would you design for it?
- **Q2.13.2:** What partitioning and batching choices would you make?

**Q2.14 [L] (Scenario)** You are prioritizing quality attributes for a system.

Follow-up questions:

- **Q2.14.1:** How would you identify the dominant constraint?
- **Q2.14.2:** How would you document the trade-offs?

**Q2.15 [L] (Scenario)** You are characterizing a workload for a new system.

Follow-up questions:

- **Q2.15.1:** What dimensions would you characterize?
- **Q2.15.2:** How would you validate the characterization over time?

**Q2.16 [A] (Scenario)** You are governing quality attributes and workload analysis across an enterprise.

Follow-up questions:

- **Q2.16.1:** What would you standardize?
- **Q2.16.2:** How would you handle teams that resist?

---

## 3. Scaling, Capacity & Estimation

**Q3.1 [J]** What is vertical scaling, and what is horizontal scaling?

**Q3.2 [J]** What is a stateless service, and what is a stateful service?

**Q3.3 [M]** What is scale up, and what is scale out?

**Q3.4 [M]** Why are stateless services easier to scale, and what challenges do stateful services introduce?

**Q3.5 [S] (Scenario)** A service is stateful and cannot scale horizontally.

Follow-up questions:

- **Q3.5.1:** How would you redesign it?
- **Q3.5.2:** What would you change first?

**Q3.6 [S] (Scenario)** CPU is low, but request throughput stops increasing as instances are added.

Follow-up questions:

- **Q3.6.1:** How would you find the actual bottleneck?
- **Q3.6.2:** What would you measure?

**Q3.7 [M]** What is requests per second, and how would you estimate it?

**Q3.8 [M]** What is concurrent requests, and how would you estimate it?

**Q3.9 [S]** What is storage growth, bandwidth, cache size, peak-load headroom, and read and write ratio?

**Q3.10 [S] (Scenario)** You are asked to design a system with 1 million daily active users.

Follow-up questions:

- **Q3.10.1:** How would you estimate QPS, storage, and bandwidth?
- **Q3.10.2:** What assumptions would you document?

**Q3.11 [S]** What is traffic forecasting, capacity headroom, and Little's Law?

**Q3.12 [S]** What is an SLO, and what is an error budget?

**Q3.13 [S]** What is failure-mode and effects analysis, chaos testing, and resilience testing?

**Q3.14 [S] (Scenario)** A system must handle a 10x traffic spike.

Follow-up questions:

- **Q3.14.1:** How would you design for it?
- **Q3.14.2:** How would you test the design?

**Q3.15 [L] (Scenario)** You are designing a scaling strategy.

Follow-up questions:

- **Q3.15.1:** How would you handle stateful services?
- **Q3.15.2:** How would you handle cross-region scaling?

**Q3.16 [L] (Scenario)** You are leading capacity planning.

Follow-up questions:

- **Q3.16.1:** How would you use SLOs and error budgets?
- **Q3.16.2:** How would you validate the plan?

**Q3.17 [A] (Scenario)** You are governing scaling and capacity across an enterprise.

Follow-up questions:

- **Q3.17.1:** What standards would you set?
- **Q3.17.2:** How would you handle teams with unusual workloads?

---

## 4. Core Building Blocks & API Design

**Q4.1 [J]** What is a client, and what is an edge layer?

**Q4.2 [J]** What is a CDN, and what is a load balancer?

**Q4.3 [M]** What is an application server, and what is a cache?

**Q4.4 [M]** What is a database, and what is object storage?

**Q4.5 [S]** What is a message queue, and when would you use one?

**Q4.6 [S] (Scenario)** A system has no caching layer.

Follow-up questions:

- **Q4.6.1:** What problems does this cause?
- **Q4.6.2:** What would you change?

**Q4.7 [S] (Scenario)** A system has no load balancer.

Follow-up questions:

- **Q4.7.1:** What problems does this cause?
- **Q4.7.2:** What would you change?

**Q4.8 [J]** What is structured data, and what is unstructured data?

**Q4.9 [J]** What is an access pattern, and why does it matter?

**Q4.10 [M]** What is a primary key, and what is an index?

**Q4.11 [M]** What is a transaction, and what are its properties?

**Q4.12 [S]** What is data retention, and how would you enforce it?

**Q4.13 [S] (Scenario)** A reporting query joins data owned by several services.

Follow-up questions:

- **Q4.13.1:** Would you use runtime fan-out, replication, CDC, or an analytical store?
- **Q4.13.2:** What would you recommend?

**Q4.14 [J]** What is a REST resource, and what are HTTP semantics?

**Q4.15 [J]** What is a request contract, and what is a response contract?

**Q4.16 [M]** What is pagination, offset pagination, and cursor pagination?

**Q4.17 [M]** What is idempotency, and why does it matter?

**Q4.18 [S]** What is API versioning, and how would you implement it?

**Q4.19 [S]** What is an error response, and how would you design one?

**Q4.20 [S] (Scenario)** A write API may be retried by clients, proxies, and workers.

Follow-up questions:

- **Q4.20.1:** How would you design idempotency and response recovery?
- **Q4.20.2:** What would you implement?

**Q4.21 [L] (Scenario)** You are designing an API.

Follow-up questions:

- **Q4.21.1:** What would you standardize?
- **Q4.21.2:** How would you handle multiple client types?

**Q4.22 [A] (Scenario)** You are governing APIs across an enterprise.

Follow-up questions:

- **Q4.22.1:** What governance would you put in place?
- **Q4.22.2:** How would you handle teams that resist?

---

## 5. API & Protocol Choices

**Q5.1 [M]** What is REST, what is gRPC, and what is GraphQL?

**Q5.2 [M]** When would you choose each, and what factors matter?

**Q5.3 [S]** What is HTTP request-response, and what is WebSocket?

**Q5.4 [S]** What is a synchronous API, and what is an asynchronous API?

**Q5.5 [S]** What is an idempotency key, and how does it make retries safe?

**Q5.6 [S]** What is rate limiting, and how would you implement it?

**Q5.7 [S]** What is a backward-compatible contract change, and how would you implement it?

**Q5.8 [S] (Scenario)** A client needs real-time updates from a server.

Follow-up questions:

- **Q5.8.1:** Would you use WebSockets, SSE, or polling?
- **Q5.8.2:** What trade-offs would you explain?

**Q5.9 [L] (Scenario)** You are choosing an API protocol for a platform.

Follow-up questions:

- **Q5.9.1:** How would you handle multiple client types?
- **Q5.9.2:** How would you sequence adoption?

**Q5.10 [A] (Scenario)** You are governing API protocols across an enterprise.

Follow-up questions:

- **Q5.10.1:** What standards would you set?
- **Q5.10.2:** How would you handle teams that resist?

---

## 6. Data Stores & Data Modeling

**Q6.1 [M]** What is a relational database, and when would you use one?

**Q6.2 [M]** What is a key-value store, and when would you use one?

**Q6.3 [S]** What is a document database, and when would you use one?

**Q6.4 [S]** What is a wide-column store, and when would you use one?

**Q6.5 [S]** What is a search engine, and when would you use one?

**Q6.6 [S]** What is a time-series database, and when would you use one?

**Q6.7 [S]** What is object storage, and when would you use one?

**Q6.8 [S] (Scenario)** A small team expects moderate traffic but proposes microservices, Kafka, and multiple databases.

Follow-up questions:

- **Q6.8.1:** What architecture would you recommend and why?
- **Q6.8.2:** What would you change?

**Q6.9 [S]** How do you choose from access patterns and consistency needs, and what factors matter?

**Q6.10 [S] (Scenario)** A startup wants microservices from day one.

Follow-up questions:

- **Q6.10.1:** What architecture would you recommend?
- **Q6.10.2:** How would you sequence adoption as traffic grows?

**Q6.11 [L] (Scenario)** You are designing a data model.

Follow-up questions:

- **Q6.11.1:** How would you handle access patterns and consistency?
- **Q6.11.2:** How would you handle schema evolution?

**Q6.12 [L] (Scenario)** You are selecting a data store for a workload.

Follow-up questions:

- **Q6.12.1:** What factors drive the choice?
- **Q6.12.2:** How would you avoid lock-in?

**Q6.13 [A] (Scenario)** You are governing data-store choices across an enterprise.

Follow-up questions:

- **Q6.13.1:** What governance would you put in place?
- **Q6.13.2:** How would you handle teams that resist?

---

## 7. Database Scaling, Replication & Failover

**Q7.1 [S]** What is a read replica, and how does it work?

**Q7.2 [S]** What is primary-replica replication, and how does it work?

**Q7.3 [S]** What is partitioning, and what is sharding?

**Q7.4 [S]** What is denormalization, and when would you use it?

**Q7.5 [S]** What is a materialized view, and how does it work?

**Q7.6 [S]** What is connection pooling, and why is it important?

**Q7.7 [S] (Scenario)** A write-heavy system outgrows one database.

Follow-up questions:

- **Q7.7.1:** How would you choose a partition key and migrate without downtime?
- **Q7.7.2:** What would you change?

**Q7.8 [S] (Scenario)** A database read replica returns stale data immediately after a successful write.

Follow-up questions:

- **Q7.8.1:** How would you meet read-after-write expectations?
- **Q7.8.2:** What would you fix?

**Q7.9 [S]** What is synchronous replication, asynchronous replication, and replication lag?

**Q7.10 [S]** What is automatic failover, and how does it work?

**Q7.11 [S]** What is conflict resolution, and how would you implement it?

**Q7.12 [S]** What is a data-loss window, and how would you minimize it?

**Q7.13 [S] (Scenario)** An active-passive regional failover succeeds, but recent writes are missing.

Follow-up questions:

- **Q7.13.1:** How would you analyze RPO, replication lag, and promotion rules?
- **Q7.13.2:** What would you change?

**Q7.14 [S]** What is range partitioning, hash partitioning, directory partitioning, and consistent hashing?

**Q7.15 [S]** What is rebalancing, and how would you implement it?

**Q7.16 [L] (Scenario)** You are designing database scaling.

Follow-up questions:

- **Q7.16.1:** How would you handle partition keys and sharding?
- **Q7.16.2:** How would you test the design?

**Q7.17 [L] (Scenario)** You are designing replication and failover.

Follow-up questions:

- **Q7.17.1:** How would you handle synchronization and lag?
- **Q7.17.2:** How would you test failover?

**Q7.18 [A] (Scenario)** You are governing database scaling and replication across an enterprise.

Follow-up questions:

- **Q7.18.1:** What governance would you put in place?
- **Q7.18.2:** How would you measure effectiveness?

---

## 8. Caching

**Q8.1 [M]** What is cache-aside, and how does it work?

**Q8.2 [M]** What is read-through, and what is write-through?

**Q8.3 [S]** What is write-behind, and what are the trade-offs?

**Q8.4 [S]** What is TTL selection, and how would you choose one?

**Q8.5 [S]** What is cache invalidation, and why is it difficult?

**Q8.6 [S]** What is cache stampede prevention, and how would you implement it?

**Q8.7 [S]** What is a local cache, and what is a distributed cache?

**Q8.8 [S] (Scenario)** Cache hit rate suddenly falls and the database becomes overloaded.

Follow-up questions:

- **Q8.8.1:** How would you stabilize the system and find the cause?
- **Q8.8.2:** What would you fix?

**Q8.9 [S] (Scenario)** A global cache improves latency but serves stale authorization data.

Follow-up questions:

- **Q8.9.1:** Which data should not be cached, and how would you control staleness?
- **Q8.9.2:** What would you change?

**Q8.10 [S]** What is a multi-level cache, negative caching, hot-key protection, cache warming, and stale-while-revalidate?

**Q8.11 [S]** What is cache consistency, and how would you implement it?

**Q8.12 [S] (Scenario)** A cache is used for session state but sessions are lost during failover.

Follow-up questions:

- **Q8.12.1:** How would you redesign session management?
- **Q8.12.2:** What would you change?

**Q8.13 [L] (Scenario)** You are designing caching.

Follow-up questions:

- **Q8.13.1:** How would you handle invalidation and multi-level cache?
- **Q8.13.2:** How would you test the design?

**Q8.14 [L] (Scenario)** You are designing advanced caching.

Follow-up questions:

- **Q8.14.1:** How would you handle hot keys and negative caching?
- **Q8.14.2:** How would you handle cold-start?

**Q8.15 [A] (Scenario)** You are governing caching across an enterprise.

Follow-up questions:

- **Q8.15.1:** What standards would you set?
- **Q8.15.2:** How would you measure effectiveness?

---

## 9. Messaging, Streams & Distributed Workflows

**Q9.1 [M]** What is a queue, and what is publish-subscribe?

**Q9.2 [M]** What is an event stream, and what is a work queue?

**Q9.3 [S]** What is a consumer group, and how does it work?

**Q9.4 [S]** What are delivery semantics, and what is at-most-once and at-least-once?

**Q9.5 [S]** What is ordering, and how would you guarantee it?

**Q9.6 [S]** What is a dead-letter queue, and when would you use one?

**Q9.7 [S]** What is backpressure, and how would you implement it?

**Q9.8 [S] (Scenario)** Messages accumulate even though consumers are running.

Follow-up questions:

- **Q9.8.1:** How would you inspect partition balance, poison messages, downstream latency, and acknowledgements?
- **Q9.8.2:** What would you change?

**Q9.9 [S] (Scenario)** A broker redelivers messages and duplicate financial side effects occur.

Follow-up questions:

- **Q9.9.1:** How would you make consumers idempotent?
- **Q9.9.2:** What would you implement?

**Q9.10 [S]** What is at-most-once delivery, at-least-once delivery, and exactly-once delivery?

**Q9.11 [S]** What is an idempotent consumer, ordering by partition key, replay, and poison-message handling?

**Q9.12 [S]** What is a local transaction, two-phase commit, and its trade-offs?

**Q9.13 [S]** What is the Saga pattern, and how does it work?

**Q9.14 [S]** What is the Transactional Outbox pattern, and how does it work?

**Q9.15 [S]** What is an Inbox, deduplication, and a compensating action?

**Q9.16 [S] (Scenario)** A payment workflow commits an order but fails before publishing its event.

Follow-up questions:

- **Q9.16.1:** How would you make the state transition recoverable?
- **Q9.16.2:** What would you implement?

**Q9.17 [L] (Scenario)** You are designing messaging.

Follow-up questions:

- **Q9.17.1:** How would you handle ordering, delivery, and backpressure?
- **Q9.17.2:** How would you handle poison messages?

**Q9.18 [L] (Scenario)** You are designing distributed workflows.

Follow-up questions:

- **Q9.18.1:** How would you handle consistency and compensation?
- **Q9.18.2:** How would you sequence adoption?

**Q9.19 [L] (Scenario)** You are designing message-processing guarantees.

Follow-up questions:

- **Q9.19.1:** How would you handle duplicates and ordering?
- **Q9.19.2:** How would you test the design?

**Q9.20 [A] (Scenario)** You are governing messaging and workflows across an enterprise.

Follow-up questions:

- **Q9.20.1:** What governance would you put in place?
- **Q9.20.2:** How would you measure effectiveness?

---

## 10. Traffic Management & Resilience

**Q10.1 [M]** What is Layer 4 load balancing, and what is Layer 7 load balancing?

**Q10.2 [M]** What are load-balancing algorithms, and how do they work?

**Q10.3 [S]** What is service discovery, and how does it work?

**Q10.4 [S]** What is an API gateway, and how does it differ from a load balancer?

**Q10.5 [S]** What is a reverse proxy, and how does it work?

**Q10.6 [S] (Scenario)** A load balancer uses round-robin, but one server is slower.

Follow-up questions:

- **Q10.6.1:** How would you detect and handle it?
- **Q10.6.2:** What would you change?

**Q10.7 [M]** What is a timeout budget, and how would you set one?

**Q10.8 [M]** What is exponential backoff, and what is jitter?

**Q10.9 [S]** What is a circuit breaker, and how does it work?

**Q10.10 [S]** What is bulkhead isolation, and when would you use it?

**Q10.11 [S]** What is load shedding, and how does it differ from graceful degradation?

**Q10.12 [S]** What is a fallback, and when would you use one?

**Q10.13 [S]** How do you avoid a retry storm, and what factors matter?

**Q10.14 [S] (Scenario)** A dependency is slow but not failing.

Follow-up questions:

- **Q10.14.1:** How would timeout, retry, and circuit breaker policies interact?
- **Q10.14.2:** What would you change?

**Q10.15 [S] (Scenario)** A retry policy turns a brief dependency outage into a system-wide failure.

Follow-up questions:

- **Q10.15.1:** How would you redesign timeout and retry budgets?
- **Q10.15.2:** What would you change?

**Q10.16 [S] (Scenario)** A service passes health checks but cannot complete requests because its connection pool is exhausted.

Follow-up questions:

- **Q10.16.1:** What should health checks and telemetry expose?
- **Q10.16.2:** What would you fix?

**Q10.17 [L] (Scenario)** You are designing traffic management.

Follow-up questions:

- **Q10.17.1:** What algorithms and gateway patterns would you standardize?
- **Q10.17.2:** How would you handle global distribution?

**Q10.18 [L] (Scenario)** You are designing failure-aware systems.

Follow-up questions:

- **Q10.18.1:** What resilience patterns would you standardize?
- **Q10.18.2:** How would you test them?

**Q10.19 [L] (Scenario)** You are designing resilience.

Follow-up questions:

- **Q10.19.1:** How would you compose timeout, retry, and circuit breaker?
- **Q10.19.2:** How would you handle dependency degradation?

**Q10.20 [A] (Scenario)** You are governing traffic management and resilience across an enterprise.

Follow-up questions:

- **Q10.20.1:** What governance would you put in place?
- **Q10.20.2:** How would you measure effectiveness?

---

## 11. Consistency, Transactions & Message Guarantees

**Q11.1 [S]** What is strong consistency, and what is eventual consistency?

**Q11.2 [S]** What is read-after-write consistency, and how would you implement it?

**Q11.3 [S]** What is optimistic concurrency, and how does it work?

**Q11.4 [S]** What is conflict detection, and how would you handle it?

**Q11.5 [S]** What is an idempotent write, and why is it important?

**Q11.6 [S] (Scenario)** A system requires immediate consistency for writes but eventual consistency for reads.

Follow-up questions:

- **Q11.6.1:** How would you design it?
- **Q11.6.2:** What trade-offs would you explain?

**Q11.7 [S]** What is the CAP theorem, and what does it actually say?

**Q11.8 [S]** What is PACELC, and how does it extend CAP reasoning?

**Q11.9 [S]** What are consistency models, and how do they differ?

**Q11.10 [S]** What are quorum reads and writes, and how do they work?

**Q11.11 [S]** What is leader-based replication, leader election, and consensus?

**Q11.12 [S]** What is split-brain prevention, and how would you implement it?

**Q11.13 [S]** What are leases, and what are clock assumptions?

**Q11.14 [S] (Scenario)** A system requires high availability but strong consistency.

Follow-up questions:

- **Q11.14.1:** How would you resolve the trade-off?
- **Q11.14.2:** What would you recommend?

**Q11.15 [S] (Scenario)** A financial system requires strong consistency for balances but high availability for reads.

Follow-up questions:

- **Q11.15.1:** How would you design it?
- **Q11.15.2:** What would you change?

**Q11.16 [L] (Scenario)** You are designing for consistency.

Follow-up questions:

- **Q11.16.1:** How would you map business invariants to consistency requirements?
- **Q11.16.2:** How would you handle conflicts?

**Q11.17 [L] (Scenario)** You are designing for distributed trade-offs.

Follow-up questions:

- **Q11.17.1:** How would you balance availability and consistency?
- **Q11.17.2:** How would you test the design?

**Q11.18 [L] (Scenario)** You are leading distributed consistency decisions.

Follow-up questions:

- **Q11.18.1:** How would you handle human reconciliation and compensation?
- **Q11.18.2:** How would you handle conflict-free operations?

**Q11.19 [A] (Scenario)** You are governing consistency across an enterprise.

Follow-up questions:

- **Q11.19.1:** What governance would you put in place?
- **Q11.19.2:** How would you measure effectiveness?

---

## 12. Partitioning & Hot-Key Design

**Q12.1 [S]** What is range partitioning, hash partitioning, and directory partitioning?

**Q12.2 [S]** What is consistent hashing, and how does it work?

**Q12.3 [S]** What is rebalancing, and how would you implement it?

**Q12.4 [S]** What is a hot key, and what is a hot partition?

**Q12.5 [S]** What is a cross-partition query, and how would you handle it?

**Q12.6 [S] (Scenario)** One customer generates most traffic and overloads a single shard.

Follow-up questions:

- **Q12.6.1:** How would you handle the hot tenant without harming isolation?
- **Q12.6.2:** What would you change?

**Q12.7 [S] (Scenario)** A distributed rate limiter allows bursts above the global limit.

Follow-up questions:

- **Q12.7.1:** Which accuracy, availability, and latency trade-offs would you consider?
- **Q12.7.2:** What would you change?

**Q12.8 [L] (Scenario)** You are designing partitioning.

Follow-up questions:

- **Q12.8.1:** How would you choose partition keys and handle hot partitions?
- **Q12.8.2:** How would you handle resharding?

**Q12.9 [A] (Scenario)** You are governing partitioning across an enterprise.

Follow-up questions:

- **Q12.9.1:** What standards would you set?
- **Q12.9.2:** How would you measure effectiveness?

---

## 13. Failure Domains & Multi-Region Design

**Q13.1 [S]** What is active-passive, and what is active-active?

**Q13.2 [S]** What is geo-routing, and how does it work?

**Q13.3 [S]** What is regional data ownership, and how would you implement it?

**Q13.4 [S]** What is cross-region replication, and how does it work?

**Q13.5 [S]** What is RTO, and what is RPO?

**Q13.6 [S] (Scenario)** The business requests active-active multi-region operation.

Follow-up questions:

- **Q13.6.1:** What requirements would justify its consistency, cost, and operational complexity?
- **Q13.6.2:** What would you recommend?

**Q13.7 [S] (Scenario)** A system has a single database that all services depend on.

Follow-up questions:

- **Q13.7.1:** How would you eliminate the single point of failure?
- **Q13.7.2:** What would you change?

**Q13.8 [S] (Scenario)** A workload requires 99.99% availability but its database is single-region.

Follow-up questions:

- **Q13.8.1:** Which failure modes and costs must be addressed?
- **Q13.8.2:** What would you recommend?

**Q13.9 [S]** How do you remove single points of failure, and what is a cell-based architecture?

**Q13.10 [S]** How do you reduce blast radius, and how do you design graceful degradation by feature priority?

**Q13.11 [S]** How do you test disaster recovery?

**Q13.12 [L] (Scenario)** You are designing failure domains.

Follow-up questions:

- **Q13.12.1:** How would you eliminate single points of failure?
- **Q13.12.2:** How would you test the design?

**Q13.13 [L] (Scenario)** You are designing multi-region systems.

Follow-up questions:

- **Q13.13.1:** How would you handle traffic failover and data replication?
- **Q13.13.2:** How would you handle regional isolation?

**Q13.14 [L] (Scenario)** You are designing multi-region continuity.

Follow-up questions:

- **Q13.14.1:** How would you handle regulatory constraints?
- **Q13.14.2:** How would you test the design?

**Q13.15 [A] (Scenario)** You are governing failure domains and multi-region across an enterprise.

Follow-up questions:

- **Q13.15.1:** What governance would you put in place?
- **Q13.15.2:** How would you handle regulated workloads?

---

## 14. Security, Abuse & Tenant Isolation

**Q14.1 [S]** What is a trust boundary, and how would you define one?

**Q14.2 [S]** What is authentication, and what is authorization?

**Q14.3 [S]** What is encryption in transit, and what is encryption at rest?

**Q14.4 [S]** What is secret management, and how would you implement it?

**Q14.5 [S]** What is input validation, and why is it important?

**Q14.6 [S]** What is abuse prevention, and how would you implement it?

**Q14.7 [S]** What is audit logging, and why is it important?

**Q14.8 [S] (Scenario)** An attacker creates many expensive requests while staying below a simple per-IP limit.

Follow-up questions:

- **Q14.8.1:** How would you design layered abuse controls?
- **Q14.8.2:** What would you implement?

**Q14.9 [S] (Scenario)** A tenant can infer another tenant's identifiers and timing information.

Follow-up questions:

- **Q14.9.1:** How would you strengthen isolation and prevent information leakage?
- **Q14.9.2:** What would you change?

**Q14.10 [S]** What is threat modeling, and how would you perform it?

**Q14.11 [S]** What is least privilege, and what is zero trust?

**Q14.12 [S]** What is tenant isolation, and how would you implement it?

**Q14.13 [S]** What is key rotation, and how would you automate it?

**Q14.14 [S]** What is DDoS, application abuse, privacy, and data residency?

**Q14.15 [S] (Scenario)** A signing key is compromised.

Follow-up questions:

- **Q14.15.1:** How would rotation, revocation, token lifetime, and incident response work?
- **Q14.15.2:** What would you do?

**Q14.16 [S] (Scenario)** A public upload service is used to distribute malware.

Follow-up questions:

- **Q14.16.1:** Which validation, scanning, isolation, and delivery controls are required?
- **Q14.16.2:** What would you implement?

**Q14.17 [S] (Scenario)** A system must retain audit history for seven years while supporting deletion requests.

Follow-up questions:

- **Q14.17.1:** How would you reconcile the requirements?
- **Q14.17.2:** What would you recommend?

**Q14.18 [L] (Scenario)** You are designing security.

Follow-up questions:

- **Q14.18.1:** How would you handle trust boundaries and tenant isolation?
- **Q14.18.2:** How would you handle abuse prevention?

**Q14.19 [L] (Scenario)** You are designing advanced security.

Follow-up questions:

- **Q14.19.1:** How would you handle threat modeling and zero trust?
- **Q14.19.2:** How would you handle incident response?

**Q14.20 [A] (Scenario)** You are governing security across an enterprise.

Follow-up questions:

- **Q14.20.1:** What governance would you put in place?
- **Q14.20.2:** How would you handle regulated workloads?

---

## 15. Observability, Operability & Troubleshooting

**Q15.1 [J]** What is a log, what is a metric, what is a trace, and what is an alert?

**Q15.2 [M]** What is structured logging, and why is it important?

**Q15.3 [M]** What are golden signals?

**Q15.4 [S]** What is a correlation ID, and how does it help?

**Q15.5 [S]** What is distributed tracing, and how does it work?

**Q15.6 [S] (Scenario)** P99 latency triples while average latency remains stable.

Follow-up questions:

- **Q15.6.1:** Which queues, dependencies, resource pools, and traces would you inspect?
- **Q15.6.2:** What would you fix?

**Q15.7 [S]** What is a service-level indicator, and what is a service-level objective?

**Q15.8 [S]** What is a runbook, and why is it important?

**Q15.9 [S] (Scenario)** A system has logs but no traces.

Follow-up questions:

- **Q15.9.1:** How would you diagnose a latency issue?
- **Q15.9.2:** What would you add?

**Q15.10 [S] (Scenario)** Memory grows slowly for days and resets after deployment.

Follow-up questions:

- **Q15.10.1:** How would you distinguish leaks, caches, queues, and expected retention?
- **Q15.10.2:** What would you investigate?

**Q15.11 [S]** What is latency decomposition, CPU saturation, memory saturation, thread saturation, connection saturation, and queue saturation?

**Q15.12 [S]** What is replication lag, a cache-miss storm, dependency failure, regional failure, and configuration drift?

**Q15.13 [S]** What is actionable telemetry, high-cardinality observability cost, incident response, post-incident learning, safe production diagnostics, and dependency criticality mapping?

**Q15.14 [L] (Scenario)** You are designing observability.

Follow-up questions:

- **Q15.14.1:** What telemetry, sampling, and alerting would you standardize?
- **Q15.14.2:** How would you balance cost against diagnostic value?

**Q15.15 [L] (Scenario)** You are designing for operability.

Follow-up questions:

- **Q15.15.1:** How would you handle runbooks and incident response?
- **Q15.15.2:** How would you measure effectiveness?

**Q15.16 [L] (Scenario)** You are troubleshooting production systems.

Follow-up questions:

- **Q15.16.1:** How would you organize the investigation?
- **Q15.16.2:** How would you prevent recurrence?

**Q15.17 [A] (Scenario)** You are governing observability and operability across an enterprise.

Follow-up questions:

- **Q15.17.1:** What governance would you put in place?
- **Q15.17.2:** How would you measure effectiveness?

---

## 16. Rate Limiting & Unique ID Generation

**Q16.1 [S]** What is a token bucket, and how does it work?

**Q16.2 [S]** What is a leaky bucket, and how does it work?

**Q16.3 [S]** What is a fixed window, and what is a sliding window?

**Q16.4 [S]** What is a distributed counter, and how would you implement it?

**Q16.5 [S]** What is fairness, and what is burst handling?

**Q16.6 [S] (Scenario)** A distributed rate limiter allows bursts above the global limit.

Follow-up questions:

- **Q16.6.1:** Which accuracy, availability, and latency trade-offs would you consider?
- **Q16.6.2:** What would you change?

**Q16.7 [S]** What is a database sequence, and what is a UUID?

**Q16.8 [S]** What is a time-ordered distributed ID, and how does it work?

**Q16.9 [S]** What are the trade-offs of collision, ordering, and information leak?

**Q16.10 [S] (Scenario)** A URL-shortening service must generate compact unique keys at high throughput.

Follow-up questions:

- **Q16.10.1:** Which ID strategies would you compare?
- **Q16.10.2:** What would you recommend?

**Q16.11 [L] (Scenario)** You are designing a rate limiter.

Follow-up questions:

- **Q16.11.1:** How would you handle distributed counters?
- **Q16.11.2:** How would you test the limiter?

**Q16.12 [L] (Scenario)** You are designing a unique ID generator.

Follow-up questions:

- **Q16.12.1:** How would you handle collisions and ordering?
- **Q16.12.2:** How would you handle clock issues?

**Q16.13 [A] (Scenario)** You are governing rate limiting and ID generation across an enterprise.

Follow-up questions:

- **Q16.13.1:** What governance would you put in place?
- **Q16.13.2:** How would you measure effectiveness?

---

## 17. Real-Time Systems

**Q17.1 [S]** What is a WebSocket, and what is a persistent connection?

**Q17.2 [S]** What is fan-out, and how does it work?

**Q17.3 [S]** What is presence, and how would you implement it?

**Q17.4 [S]** What is connection state, and what is reconnect?

**Q17.5 [S]** What is message ordering, and what is delivery?

**Q17.6 [S] (Scenario)** A chat system must support millions of persistent connections.

Follow-up questions:

- **Q17.6.1:** How would you partition connections, route messages, and handle reconnects?
- **Q17.6.2:** What would you design?

**Q17.7 [L] (Scenario)** You are designing real-time systems.

Follow-up questions:

- **Q17.7.1:** How would you handle fan-out and presence?
- **Q17.7.2:** How would you handle regional failover?

**Q17.8 [A] (Scenario)** You are governing real-time systems across an enterprise.

Follow-up questions:

- **Q17.8.1:** What standards would you set?
- **Q17.8.2:** How would you measure effectiveness?

---

## 18. Deployment & Schema Evolution

**Q18.1 [S]** What is a rolling deployment, what is blue-green, and what is canary?

**Q18.2 [S]** What is expand-and-contract migration, and how does it work?

**Q18.3 [S]** What is a feature flag, and how does it separate deployment from release?

**Q18.4 [S]** What is a backward-compatible API change, and what is a backward-compatible event change?

**Q18.5 [S]** What are rollback constraints, and how would you handle them?

**Q18.6 [S] (Scenario)** A canary deployment works alone but fails when old and new versions communicate.

Follow-up questions:

- **Q18.6.1:** Which contract and schema assumptions would you examine?
- **Q18.6.2:** What would you fix?

**Q18.7 [L] (Scenario)** You are designing deployment and schema evolution.

Follow-up questions:

- **Q18.7.1:** How would you handle backward compatibility and rollback?
- **Q18.7.2:** How would you test the design?

**Q18.8 [A] (Scenario)** You are governing deployment across an enterprise.

Follow-up questions:

- **Q18.8.1:** What governance would you put in place?
- **Q18.8.2:** How would you handle regulated workloads?

---

## 19. Cost Engineering & Performance

**Q19.1 [S]** What are compute costs, storage costs, bandwidth costs, and observability costs?

**Q19.2 [S]** What is a managed service, what is self-hosted, and what are the trade-offs?

**Q19.3 [S]** What is performance per cost, and how would you measure it?

**Q19.4 [S]** What is capacity optimization, and what is retention optimization?

**Q19.5 [S] (Scenario)** Infrastructure cost doubles every six months while traffic grows slowly.

Follow-up questions:

- **Q19.5.1:** How would you locate architectural cost drivers?
- **Q19.5.2:** What would you change?

**Q19.6 [S]** What is tail latency, a percentile, an end-to-end latency budget, queueing, and saturation?

**Q19.7 [S]** What is batching, request coalescing, backpressure, admission control, and async processing?

**Q19.8 [S] (Scenario)** CPU is low, but request throughput stops increasing as instances are added.

Follow-up questions:

- **Q19.8.1:** How would you find the actual bottleneck?
- **Q19.8.2:** What would you change?

**Q19.9 [L] (Scenario)** You are engineering cost.

Follow-up questions:

- **Q19.9.1:** How would you handle architectural cost drivers?
- **Q19.9.2:** How would you measure effectiveness?

**Q19.10 [L] (Scenario)** You are designing for performance.

Follow-up questions:

- **Q19.10.1:** How would you handle latency budgets and backpressure?
- **Q19.10.2:** How would you test the design?

**Q19.11 [A] (Scenario)** You are governing cost and performance across an enterprise.

Follow-up questions:

- **Q19.11.1:** What standards would you set?
- **Q19.11.2:** How would you handle teams that resist?

---

## 20. Architecture Evolution, Governance & Platform

**Q20.1 [S]** What is a modular monolith, and what is a distributed service?

**Q20.2 [S]** What is a strangler migration, and how does it work?

**Q20.3 [S]** What is a reversible decision, and why is it important?

**Q20.4 [S]** How do you avoid premature distribution?

**Q20.5 [S]** How do you replace bottlenecks incrementally?

**Q20.6 [S] (Scenario)** A successful monolith now has independent team and scaling bottlenecks.

Follow-up questions:

- **Q20.6.1:** How would you decide what to extract first?
- **Q20.6.2:** What would you recommend?

**Q20.7 [S]** What is a paved road, what are reusable capabilities, a security baseline, a reliability baseline, an architecture fitness function, contract governance, and schema governance?

**Q20.8 [S] (Scenario)** Teams use different databases and messaging systems for similar workloads.

Follow-up questions:

- **Q20.8.1:** Where would you standardize without blocking legitimate needs?
- **Q20.8.2:** What would you recommend?

**Q20.9 [S]** What is an architecture decision record, SLO guardrails, security guardrails, cost guardrails, technology lifecycle management, and a build-versus-buy decision?

**Q20.10 [S] (Scenario)** A central team approves every architecture change.

Follow-up questions:

- **Q20.10.1:** How would you move to guardrails?
- **Q20.10.2:** What would you change?

**Q20.11 [S]** What is a business capability, a bounded context, team ownership, Conway's Law, data ownership, and deployment ownership?

**Q20.12 [S] (Scenario)** A system spans dozens of services, but every release requires coordinated deployment.

Follow-up questions:

- **Q20.12.1:** How would you reduce contract and data coupling?
- **Q20.12.2:** What would you change?

**Q20.13 [S]** What is event-driven architecture, request-response, batch processing, and streaming?

**Q20.14 [S] (Scenario)** A startup wants microservices from day one.

Follow-up questions:

- **Q20.13.1:** What architecture would you recommend?
- **Q20.13.2:** How would you sequence adoption?

**Q20.15 [S]** What is an operational store, an analytical platform, master data, reference data, a data contract, data governance, privacy, residency, retention, and deletion?

**Q20.16 [S] (Scenario)** A company needs real-time analytics on operational data.

Follow-up questions:

- **Q20.16.1:** How would you design the data platform?
- **Q20.16.2:** How would you handle governance?

**Q20.17 [S]** What is API integration, event integration, stream integration, batch integration, a gateway boundary, a service-mesh boundary, workflow orchestration, external partner integration, compatibility, and lifecycle management?

**Q20.18 [S] (Scenario)** A critical vendor dependency has no reliable SLA.

Follow-up questions:

- **Q20.18.1:** How would you isolate it and design degraded operation?
- **Q20.18.2:** What would you recommend?

**Q20.19 [S]** What is identity, a trust boundary, central policy, local enforcement, tenant isolation, secret management, key management, audit, and incident containment?

**Q20.20 [S] (Scenario)** Security wants centralized controls while teams need autonomy.

Follow-up questions:

- **Q20.20.1:** Which boundaries provide both?
- **Q20.20.2:** What would you design?

**Q20.21 [S]** What are compute standards, orchestration standards, an observability platform, deployment automation, a configuration and secrets platform, and self-service developer workflows?

**Q20.22 [S] (Scenario)** A proposed shared platform could reduce duplication but become a central bottleneck.

Follow-up questions:

- **Q20.22.1:** How would you design ownership and self-service boundaries?
- **Q20.22.2:** What would you recommend?

**Q20.23 [S]** What is current-state dependency mapping, incremental extraction, coexistence, data migration, a rollback strategy, and risk-based sequencing?

**Q20.24 [S] (Scenario)** You must modernize a system while features continue shipping weekly.

Follow-up questions:

- **Q20.24.1:** How would you sequence architecture, data, deployment, and rollback changes?
- **Q20.24.2:** What would you do?

**Q20.25 [L] (Scenario)** You are leading architecture evolution.

Follow-up questions:

- **Q20.25.1:** How would you decide what to extract?
- **Q20.25.2:** How would you sequence the change?

**Q20.26 [L] (Scenario)** You are designing platform governance.

Follow-up questions:

- **Q20.26.1:** How would you balance standardization against autonomy?
- **Q20.26.2:** How would you handle exceptions?

**Q20.27 [L] (Scenario)** You are selecting an architecture style.

Follow-up questions:

- **Q20.27.1:** How would you choose the simplest sufficient style?
- **Q20.27.2:** What signals tell you to change?

**Q20.28 [L] (Scenario)** You are designing an enterprise data strategy.

Follow-up questions:

- **Q20.28.1:** How would you handle operational and analytical workloads?
- **Q20.28.2:** How would you handle governance?

**Q20.29 [L] (Scenario)** You are designing integration architecture.

Follow-up questions:

- **Q20.29.1:** How would you handle partner integration and SLA gaps?
- **Q20.29.2:** How would you test the design?

**Q20.30 [L] (Scenario)** You are designing security architecture.

Follow-up questions:

- **Q20.30.1:** How would you handle central policy and local enforcement?
- **Q20.30.2:** How would you handle incident containment?

**Q20.31 [L] (Scenario)** You are designing platform architecture.

Follow-up questions:

- **Q20.31.1:** How would you handle compute, orchestration, and observability standards?
- **Q20.31.2:** How would you handle self-service workflows?

**Q20.32 [L] (Scenario)** You are planning a modernization.

Follow-up questions:

- **Q20.32.1:** How would you sequence architecture, data, deployment, and rollback changes?
- **Q20.32.2:** How would you measure progress?

**Q20.33 [L] (Scenario)** You are designing architecture governance.

Follow-up questions:

- **Q20.33.1:** How would you move from manual approvals to guardrails?
- **Q20.33.2:** How would you handle technology lifecycle?

**Q20.34 [L] (Scenario)** You are leading requirements and trade-offs.

Follow-up questions:

- **Q20.34.1:** How would you convert business goals into measurable quality attributes?
- **Q20.34.2:** How would you challenge unrealistic guarantees?

**Q20.35 [A] (Scenario)** You are governing architecture outcomes across an enterprise.

Follow-up questions:

- **Q20.35.1:** How would you measure architecture outcomes?
- **Q20.35.2:** How would you handle regulated workloads?

**Q20.36 [A] (Scenario)** You are governing architecture evolution across an enterprise.

Follow-up questions:

- **Q20.36.1:** What governance would you put in place?
- **Q20.36.2:** How would you handle legacy systems?

**Q20.37 [A] (Scenario)** You are governing architecture styles and platform choices across an enterprise.

Follow-up questions:

- **Q20.37.1:** What standards would you set?
- **Q20.37.2:** How would you handle teams that resist?

**Q20.38 [A] (Scenario)** You are governing enterprise data strategy across an enterprise.

Follow-up questions:

- **Q20.38.1:** What would you standardize?
- **Q20.38.2:** How would you handle regulated workloads?

**Q20.39 [A] (Scenario)** You are governing integration architecture across an enterprise.

Follow-up questions:

- **Q20.39.1:** What governance would you put in place?
- **Q20.39.2:** How would you measure effectiveness?

**Q20.40 [A] (Scenario)** You are governing security architecture across an enterprise.

Follow-up questions:

- **Q20.40.1:** What standards would you set?
- **Q20.40.2:** How would you handle teams that resist?

**Q20.41 [A] (Scenario)** You are governing platform architecture across an enterprise.

Follow-up questions:

- **Q20.41.1:** What governance would you put in place?
- **Q20.41.2:** How would you measure effectiveness?

**Q20.42 [A] (Scenario)** You are governing modernization across an enterprise.

Follow-up questions:

- **Q20.42.1:** What standards would you set?
- **Q20.42.2:** How would you handle teams that cannot move at the same pace?

**Q20.43 [A] (Scenario)** You are governing architecture across an enterprise.

Follow-up questions:

- **Q20.43.1:** What governance would you put in place?
- **Q20.43.2:** How would you measure effectiveness?

**Q20.44 [A] (Scenario)** You are governing trade-offs across an enterprise.

Follow-up questions:

- **Q20.44.1:** What would you standardize?
- **Q20.44.2:** How would you handle teams that resist?

**Q20.45 [A] (Scenario)** You are governing capacity across an enterprise.

Follow-up questions:

- **Q20.45.1:** What standards would you set?
- **Q20.45.2:** How would you handle regulated workloads?

---

## 21. ASP.NET Core & .NET-Specific Concerns

**Q21.1 [M]** What is a stateless Web API, and why is it important?

**Q21.2 [M]** What is `IHttpClientFactory`, and why would you use it?

**Q21.3 [S]** What is output caching, and what is distributed caching?

**Q21.4 [S]** What is a background service, and when would you use one?

**Q21.5 [S]** What are health checks, and how do they work?

**Q21.6 [S]** What is rate-limiting middleware, and how does it work?

**Q21.7 [S]** What is `ProblemDetails`, and why would you use it?

**Q21.8 [S]** What is OpenTelemetry, and how does it integrate?

**Q21.9 [S] (Scenario)** An ASP.NET Core service creates a new `HttpClient` per request.

Follow-up questions:

- **Q21.9.1:** What connection and resource issues can client reuse prevent?
- **Q21.9.2:** What would you change?

**Q21.10 [S]** What is async I/O, and what is cancellation propagation?

**Q21.11 [S]** What is thread-pool starvation, and how would you diagnose it?

**Q21.12 [S]** What is `HttpClient` connection management, and how would you implement it?

**Q21.13 [S]** What is memory profiling, allocation profiling, GC behavior under load, runtime counters, traces, and dumps?

**Q21.14 [S] (Scenario)** A .NET service has high tail latency.

Follow-up questions:

- **Q21.14.1:** How would you diagnose?
- **Q21.14.2:** What would you change?

**Q21.15 [L] (Scenario)** You are designing an ASP.NET Core service.

Follow-up questions:

- **Q21.15.1:** What would you standardize for HTTP clients, health checks, and caching?
- **Q21.15.2:** How would you handle resilience?

**Q21.16 [L] (Scenario)** You are designing .NET performance.

Follow-up questions:

- **Q21.16.1:** How would you handle async I/O, connection management, and GC?
- **Q21.16.2:** How would you test the design?

**Q21.17 [A] (Scenario)** You are standardizing ASP.NET Core and .NET across an enterprise.

Follow-up questions:

- **Q21.17.1:** What would you enforce, and what would you recommend?
- **Q21.17.2:** How would you handle teams that resist?

---

## 22. Code Reading & Debugging

For each snippet: state what the code does, identify what is wrong or risky, and propose the fix.

**Q22.1 [S] (Code)** What is wrong with this HTTP client usage?

```csharp
public async Task<Data> GetDataAsync()
{
    using var client = new HttpClient();
    return await client.GetFromJsonAsync<Data>(url);
}
```

Follow-up questions:

- **Q22.1.1:** What connection and resource issue does this cause?

**Q22.2 [S] (Code)** What is missing from this call?

```csharp
var response = await _httpClient.GetAsync(url);
```

Follow-up questions:

- **Q22.2.1:** What resilience pattern is missing?

**Q22.3 [S] (Code)** What is missing from this call?

```csharp
var response = await _httpClient.GetAsync(url);
response.EnsureSuccessStatusCode();
```

Follow-up questions:

- **Q22.3.1:** What resilience pattern is missing?

**Q22.4 [S] (Code)** What is missing from this method?

```csharp
public async Task<Data> GetDataAsync()
{
    return await _httpClient.GetFromJsonAsync<Data>(url);
}
```

Follow-up questions:

- **Q22.4.1:** What lifecycle control is missing?

**Q22.5 [S] (Code)** What is wrong with this handler?

```csharp
public async Task ProcessPaymentAsync(Payment payment)
{
    await _db.SaveAsync(payment);
    await _queue.EnqueueAsync(new PaymentEvent(payment.Id));
}
```

Follow-up questions:

- **Q22.5.1:** What failure window exists?

**Q22.6 [S] (Code)** What is wrong with this logging?

```csharp
_logger.LogInformation("Processing order");
// No correlation ID
```

Follow-up questions:

- **Q22.6.1:** What observability is missing?

**Q22.7 [S] (Code)** What is missing from this application?

```csharp
app.MapGet("/", () => "Hello");
// No /health endpoint
```

Follow-up questions:

- **Q22.7.1:** What operational risk exists?

**Q22.8 [S] (Code)** What is missing from this endpoint?

```csharp
app.MapPost("/api/orders", (Order order) => { });
```

Follow-up questions:

- **Q22.8.1:** What resilience pattern is missing?

**Q22.9 [S] (Code)** What is wrong with this connection handling?

```csharp
public SqlConnection GetConnection()
{
    return new SqlConnection(connectionString);
}
```

Follow-up questions:

- **Q22.9.1:** What connection risk exists?

**Q22.10 [S] (Code)** What is wrong with this operation?

```csharp
public async Task<Product> GetProductAsync(int id)
{
    return await _db.Products.FindAsync(id);
}
```

Follow-up questions:

- **Q22.10.1:** What caching opportunity is missed?

**Q22.11 [S] (Code)** What is wrong with this operation?

```csharp
public async Task<List<Order>> GetOrdersAsync()
{
    return await _db.Orders.ToListAsync();
}
```

Follow-up questions:

- **Q22.11.1:** What pagination risk exists?

**Q22.12 [S] (Code)** What is wrong with this retry loop?

```csharp
for (int i = 0; i < 3; i++)
{
    try { return await _client.CallAsync(); }
    catch { }
}
```

Follow-up questions:

- **Q22.12.1:** What amplification risk does this create?

**Q22.13 [S] (Code)** What is missing from this external call?

```csharp
public async Task CallAsync()
{
    await _httpClient.GetAsync(url);
}
```

Follow-up questions:

- **Q22.13.1:** What isolation pattern is missing?

**Q22.14 [S] (Code)** What is missing from this external call?

```csharp
public async Task CallExternalAsync()
{
    await _httpClient.GetAsync(externalUrl);
}
```

Follow-up questions:

- **Q22.14.1:** What isolation pattern is missing?

**Q22.15 [S] (Code)** What is missing from this endpoint?

```csharp
app.MapPost("/api/orders", async (Order order) =>
{
    await _processor.ProcessAsync(order);
});
```

Follow-up questions:

- **Q22.15.1:** What overload protection is missing?

**Q22.16 [S] (Code)** What is missing from this operation?

```csharp
public async Task<Data> GetDataAsync()
{
    return await _externalService.GetAsync();
}
```

Follow-up questions:

- **Q22.16.1:** What degradation strategy is missing?

**Q22.17 [S] (Code)** What is wrong with this logging?

```csharp
Console.WriteLine("Order processed");
```

Follow-up questions:

- **Q22.17.1:** What structured logging is missing?

**Q22.18 [S] (Code)** What is wrong with this operation?

```csharp
public async Task<Order> GetOrderAsync(int id)
{
    return await _db.Orders.FindAsync(id);
}
```

Follow-up questions:

- **Q22.18.1:** What observability is missing?

**Q22.19 [S] (Code)** What is wrong with this endpoint?

```csharp
app.MapPost("/api/orders", (Order order) =>
{
    _db.Orders.Add(order);
    _db.SaveChanges();
});
```

Follow-up questions:

- **Q22.19.1:** What validation is missing?

**Q22.20 [S] (Code)** What is wrong with this endpoint?

```csharp
app.MapGet("/api/orders/{id}", (int id) =>
{
    return _db.Orders.Find(id);
});
```

Follow-up questions:

- **Q22.20.1:** What security control is missing?

**Q22.21 [S] (Code)** What is wrong with this configuration?

```csharp
var connectionString = "Server=...;Password=secret123;";
```

Follow-up questions:

- **Q22.21.1:** What should be used instead?

**Q22.22 [S] (Code)** What is wrong with this update?

```csharp
var order = await _db.Orders.FindAsync(id);
order.Status = "Shipped";
await _db.SaveChangesAsync();
```

Follow-up questions:

- **Q22.22.1:** What concurrency problem is present?

**Q22.23 [S] (Code)** What is wrong with this endpoint?

```csharp
app.MapPost("/api/payments", (Payment payment) =>
{
    _db.Payments.Add(payment);
    _db.SaveChanges();
});
```

Follow-up questions:

- **Q22.23.1:** What idempotency control is missing?

**Q22.24 [S] (Code)** What is wrong with this loop?

```csharp
public async Task ProcessAsync()
{
    while (true)
    {
        var message = await _queue.DequeueAsync();
        await _handler.HandleAsync(message);
    }
}
```

Follow-up questions:

- **Q22.24.1:** What backpressure is missing?

**Q22.25 [S] (Code)** What is missing from this call?

```csharp
var result = await _service.CallAsync();
```

Follow-up questions:

- **Q22.25.1:** What timeout budget is missing?

---

## 23. Scenario-Based Interviews

Long-form scenarios for a 20–40 minute interview conversation. Each opens with a realistic situation; follow-ups explore diagnosis, trade-offs, and prevention.

**Q23.1 [S] (Scenario)** You are asked to design a new system with no traffic estimates.

*Short alternative (optional):* "Tell me how you'd start when the product brief has no numbers."

Follow-up questions:

- **Q23.1.1:** Which questions and assumptions would you establish before drawing components?
- **Q23.1.2:** What would you do first?
- **Q23.1.3:** How would you keep the design changeable as assumptions change?

**Q23.2 [S] (Scenario)** A product requires both sub-100 ms reads and immediately consistent global writes.

Follow-up questions:

- **Q23.2.1:** How would you expose and resolve the trade-off?
- **Q23.2.2:** What would you recommend?
- **Q23.2.3:** How would you measure whether the choice was right?

**Q23.3 [S] (Scenario)** A small team expects moderate traffic but proposes microservices, Kafka, and multiple databases.

Follow-up questions:

- **Q23.3.1:** What architecture would you recommend and why?
- **Q23.3.2:** What would you change?
- **Q23.3.3:** How would you sequence adoption as traffic grows?

**Q23.4 [S] (Scenario)** A feed can be generated on write or on read.

Follow-up questions:

- **Q23.4.1:** How would celebrity accounts, freshness, storage, and read latency affect the choice?
- **Q23.4.2:** What would you recommend?
- **Q23.4.3:** How would you handle a mixed approach?

**Q23.5 [S] (Scenario)** A file-sharing system needs large uploads, resumability, and global downloads.

Follow-up questions:

- **Q23.5.1:** How would you separate metadata, object storage, and transfer paths?
- **Q23.5.2:** What would you design?
- **Q23.5.3:** How would you handle global distribution?

**Q23.6 [S] (Scenario)** A reporting query joins data owned by several services.

Follow-up questions:

- **Q23.6.1:** Would you use runtime fan-out, replication, CDC, or an analytical store?
- **Q23.6.2:** What would you recommend?
- **Q23.6.3:** How would you handle eventual consistency?

**Q23.7 [S] (Scenario)** A write API may be retried by clients, proxies, and workers.

Follow-up questions:

- **Q23.7.1:** How would you design idempotency and response recovery?
- **Q23.7.2:** What would you implement?
- **Q23.7.3:** How would you test idempotency?

**Q23.8 [S] (Scenario)** A system must retain audit history for seven years while supporting deletion requests.

Follow-up questions:

- **Q23.8.1:** How would you reconcile the requirements?
- **Q23.8.2:** What would you recommend?
- **Q23.8.3:** How would you prove compliance?

**Q23.9 [S] (Scenario)** P99 latency triples while average latency remains stable.

Follow-up questions:

- **Q23.9.1:** Which queues, dependencies, resource pools, and traces would you inspect?
- **Q23.9.2:** What would you fix?
- **Q23.9.3:** How would you prevent recurrence?

**Q23.10 [S] (Scenario)** CPU is low, but request throughput stops increasing as instances are added.

Follow-up questions:

- **Q23.10.1:** How would you find the actual bottleneck?
- **Q23.10.2:** What would you change?
- **Q23.10.3:** How would you prevent recurrence?

**Q23.11 [S] (Scenario)** A database read replica returns stale data immediately after a successful write.

Follow-up questions:

- **Q23.11.1:** How would you meet read-after-write expectations?
- **Q23.11.2:** What would you fix?
- **Q23.11.3:** How would you prevent recurrence?

**Q23.12 [S] (Scenario)** Cache hit rate suddenly falls and the database becomes overloaded.

Follow-up questions:

- **Q23.12.1:** How would you stabilize the system and find the cause?
- **Q23.12.2:** What would you change?
- **Q23.12.3:** How would you prevent recurrence?

**Q23.13 [S] (Scenario)** A retry policy turns a brief dependency outage into a system-wide failure.

Follow-up questions:

- **Q23.13.1:** How would you redesign timeout and retry budgets?
- **Q23.13.2:** What would you change?
- **Q23.13.3:** How would you prevent recurrence?

**Q23.14 [S] (Scenario)** A service passes health checks but cannot complete requests because its connection pool is exhausted.

Follow-up questions:

- **Q23.14.1:** What should health checks and telemetry expose?
- **Q23.14.2:** What would you fix?
- **Q23.14.3:** How would you prevent recurrence?

**Q23.15 [S] (Scenario)** Messages accumulate even though consumers are running.

Follow-up questions:

- **Q23.15.1:** How would you inspect partition balance, poison messages, downstream latency, and acknowledgements?
- **Q23.15.2:** What would you change?
- **Q23.15.3:** How would you prevent recurrence?

**Q23.16 [S] (Scenario)** An active-passive regional failover succeeds, but recent writes are missing.

Follow-up questions:

- **Q23.16.1:** How would you analyze RPO, replication lag, and promotion rules?
- **Q23.16.2:** What would you change?
- **Q23.16.3:** How would you prevent recurrence?

**Q23.17 [S] (Scenario)** A canary deployment works alone but fails when old and new versions communicate.

Follow-up questions:

- **Q23.17.1:** Which contract and schema assumptions would you examine?
- **Q23.17.2:** What would you fix?
- **Q23.17.3:** How would you prevent recurrence?

**Q23.18 [S] (Scenario)** Memory grows slowly for days and resets after deployment.

Follow-up questions:

- **Q23.18.1:** How would you distinguish leaks, caches, queues, and expected retention?
- **Q23.18.2:** What would you investigate?
- **Q23.18.3:** How would you prevent recurrence?

**Q23.19 [S] (Scenario)** One customer generates most traffic and overloads a single shard.

Follow-up questions:

- **Q23.19.1:** How would you handle the hot tenant without harming isolation?
- **Q23.19.2:** What would you change?
- **Q23.19.3:** How would you prevent recurrence?

**Q23.20 [S] (Scenario)** A distributed rate limiter allows bursts above the global limit.

Follow-up questions:

- **Q23.20.1:** Which accuracy, availability, and latency trade-offs would you consider?
- **Q23.20.2:** What would you change?
- **Q23.20.3:** How would you measure effectiveness?

**Q23.21 [S] (Scenario)** A URL-shortening service must generate compact unique keys at high throughput.

Follow-up questions:

- **Q23.21.1:** Which ID strategies would you compare?
- **Q23.21.2:** What would you recommend?
- **Q23.21.3:** How would you handle hot keys?

**Q23.22 [S] (Scenario)** A chat system must support millions of persistent connections.

Follow-up questions:

- **Q23.22.1:** How would you partition connections, route messages, and handle reconnects?
- **Q23.22.2:** What would you design?
- **Q23.22.3:** How would you handle regional failover?

**Q23.23 [S] (Scenario)** A notification platform sends email, SMS, and push with different provider limits.

Follow-up questions:

- **Q23.23.1:** How would you design queues, retries, prioritization, and deduplication?
- **Q23.23.2:** What would you implement?
- **Q23.23.3:** How would you handle provider outages?

**Q23.24 [S] (Scenario)** A write-heavy system outgrows one database.

Follow-up questions:

- **Q23.24.1:** How would you choose a partition key and migrate without downtime?
- **Q23.24.2:** What would you change?
- **Q23.24.3:** How would you verify correctness during the migration?

**Q23.25 [S] (Scenario)** A global cache improves latency but serves stale authorization data.

Follow-up questions:

- **Q23.25.1:** Which data should not be cached, and how would you control staleness?
- **Q23.25.2:** What would you change?
- **Q23.25.3:** How would you prevent recurrence?

**Q23.26 [S] (Scenario)** A search autocomplete service needs low latency and frequent updates.

Follow-up questions:

- **Q23.26.1:** How would you balance index freshness, memory, and ranking quality?
- **Q23.26.2:** What would you design?
- **Q23.26.3:** How would you handle hot queries?

**Q23.27 [S] (Scenario)** A payment workflow commits an order but fails before publishing its event.

Follow-up questions:

- **Q23.27.1:** How would you make the state transition recoverable?
- **Q23.27.2:** What would you implement?
- **Q23.27.3:** How would you prevent recurrence?

**Q23.28 [S] (Scenario)** A broker redelivers messages and duplicate financial side effects occur.

Follow-up questions:

- **Q23.28.1:** How would you make consumers idempotent?
- **Q23.28.2:** What would you implement?
- **Q23.28.3:** How would you audit for prior duplicates?

**Q23.29 [S] (Scenario)** An attacker creates many expensive requests while staying below a simple per-IP limit.

Follow-up questions:

- **Q23.29.1:** How would you design layered abuse controls?
- **Q23.29.2:** What would you implement?
- **Q23.29.3:** How would you measure effectiveness?

**Q23.30 [S] (Scenario)** A tenant can infer another tenant's identifiers and timing information.

Follow-up questions:

- **Q23.30.1:** How would you strengthen isolation and prevent information leakage?
- **Q23.30.2:** What would you change?
- **Q23.30.3:** How would you test for information leakage?

**Q23.31 [S] (Scenario)** A signing key is compromised.

Follow-up questions:

- **Q23.31.1:** How would rotation, revocation, token lifetime, and incident response work?
- **Q23.31.2:** What would you do?
- **Q23.31.3:** How would you prevent recurrence?

**Q23.32 [S] (Scenario)** A public upload service is used to distribute malware.

Follow-up questions:

- **Q23.32.1:** Which validation, scanning, isolation, and delivery controls are required?
- **Q23.32.2:** What would you implement?
- **Q23.32.3:** How would you handle already-distributed files?

**Q23.33 [S] (Scenario)** A successful monolith now has independent team and scaling bottlenecks.

Follow-up questions:

- **Q23.33.1:** How would you decide what to extract first?
- **Q23.33.2:** What would you recommend?
- **Q23.33.3:** How would you measure success?

**Q23.34 [S] (Scenario)** A system spans dozens of services, but every release requires coordinated deployment.

Follow-up questions:

- **Q23.34.1:** How would you reduce contract and data coupling?
- **Q23.34.2:** What would you change?
- **Q23.34.3:** How would you measure progress?

**Q23.35 [S] (Scenario)** The business requests active-active multi-region operation.

Follow-up questions:

- **Q23.35.1:** What requirements would justify its consistency, cost, and operational complexity?
- **Q23.35.2:** What would you recommend?
- **Q23.35.3:** How would you sequence adoption?

**Q23.36 [S] (Scenario)** A critical vendor dependency has no reliable SLA.

Follow-up questions:

- **Q23.36.1:** How would you isolate it and design degraded operation?
- **Q23.36.2:** What would you recommend?
- **Q23.36.3:** How would you test the design?

**Q23.37 [S] (Scenario)** Infrastructure cost doubles every six months while traffic grows slowly.

Follow-up questions:

- **Q23.37.1:** How would you locate architectural cost drivers?
- **Q23.37.2:** What would you change?
- **Q23.37.3:** How would you prevent recurrence?

**Q23.38 [S] (Scenario)** Teams use different databases and messaging systems for similar workloads.

Follow-up questions:

- **Q23.38.1:** Where would you standardize without blocking legitimate needs?
- **Q23.38.2:** What would you recommend?
- **Q23.38.3:** How would you govern exceptions?

**Q23.39 [S] (Scenario)** A proposed shared platform could reduce duplication but become a central bottleneck.

Follow-up questions:

- **Q23.39.1:** How would you design ownership and self-service boundaries?
- **Q23.39.2:** What would you recommend?
- **Q23.39.3:** How would you measure effectiveness?

**Q23.40 [S] (Scenario)** You must modernize a system while features continue shipping weekly.

Follow-up questions:

- **Q23.40.1:** How would you sequence architecture, data, deployment, and rollback changes?
- **Q23.40.2:** What would you do?
- **Q23.40.3:** How would you measure progress?

**Q23.41 [L] (Scenario)** A workload requires 99.99% availability, but its database is single-region.

Follow-up questions:

- **Q23.41.1:** Which failure modes and costs must be addressed?
- **Q23.41.2:** What would you recommend?
- **Q23.41.3:** How would you sequence the change?

**Q23.42 [L] (Scenario)** The business requests a 10x traffic spike be handled without a major redesign.

Follow-up questions:

- **Q23.42.1:** How would you design for it?
- **Q23.42.2:** What would you prioritize?
- **Q23.42.3:** How would you test the design?

**Q23.43 [L] (Scenario)** A legacy system has accumulated architectural debt, and incremental change has stalled.

Follow-up questions:

- **Q23.43.1:** How would you sequence architecture, data, deployment, and rollback changes?
- **Q23.43.2:** How would you keep the system shippable throughout?
- **Q23.43.3:** How would you measure progress?

**Q23.44 [L] (Scenario)** You are designing a global platform that must serve users on every continent.

Follow-up questions:

- **Q23.44.1:** How would you handle latency, data residency, and failover?
- **Q23.44.2:** What would you recommend?
- **Q23.44.3:** How would you measure effectiveness?

**Q23.45 [L] (Scenario)** You are leading a requirements and trade-off conversation with a product owner who wants unrealistic guarantees.

Follow-up questions:

- **Q23.45.1:** How would you convert business goals into measurable quality attributes?
- **Q23.45.2:** How would you challenge unrealistic guarantees?
- **Q23.45.3:** How would you document assumptions and decisions?

**Q23.46 [A] (Scenario)** You are governing system design across an enterprise with many teams, legacy systems, and regulatory obligations.

Follow-up questions:

- **Q23.46.1:** What would you standardize, and what would you leave to teams?
- **Q23.46.2:** How would you handle regulated workloads?
- **Q23.46.3:** How would you measure whether the standards are succeeding?
- **Q23.46.4:** How would you evolve the standards over time without breaking teams?

**Q23.47 [A] (Scenario)** You are choosing between a modular monolith and microservices for a new enterprise platform.

Follow-up questions:

- **Q23.47.1:** What evidence would you require?
- **Q23.47.2:** What alternatives would you evaluate?
- **Q23.47.3:** How would you sequence adoption if microservices are chosen?
- **Q23.47.4:** How would you measure whether the choice was right?

**Q23.48 [A] (Scenario)** You are designing enterprise-wide data, integration, and platform architecture together.

Follow-up questions:

- **Q23.48.1:** How would you handle operational, analytical, and streaming workloads?
- **Q23.48.2:** How would you handle platform standardization while preserving team autonomy?
- **Q23.48.3:** How would you handle governance across all three domains?
- **Q23.48.4:** How would you measure success?

**Q23.49 [A] (Scenario)** You are designing a multi-region architecture for a regulated enterprise with data residency requirements.

Follow-up questions:

- **Q23.49.1:** How would you handle routing, replication, and consistency?
- **Q23.49.2:** How would you handle failover, disaster recovery, and compliance?
- **Q23.49.3:** How would you sequence adoption?
- **Q23.49.4:** How would you measure success?

**Q23.50 [A] (Scenario)** You are governing cost, performance, and reliability across a global enterprise with conflicting stakeholder incentives.

Follow-up questions:

- **Q23.50.1:** How would you balance architectural outcomes?
- **Q23.50.2:** How would you handle teams that resist?
- **Q23.50.3:** How would you measure effectiveness?

---

*End of question bank.*