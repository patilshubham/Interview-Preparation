# Microservices Design & Architectural Patterns — Interview Question Bank

**Purpose:** A curated interview question bank covering microservices design patterns, architectural patterns, and the engineering decisions involved in applying, combining, and retiring them. It progresses from foundational concepts to senior, lead, and architect-level reasoning through conceptual questions, production scenarios, code reviews, and architecture decisions.

**How to use:** Difficulty markers indicate expected reasoning depth: [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Scenario questions assess diagnosis, design, trade-offs, and operational judgment. Code questions assess implementation risks and corrective reasoning. Related topics such as DDD fundamentals, general microservices concepts, messaging platforms, and .NET internals may be covered in separate question banks.

The bank has been consolidated to reduce repeated definitions, near-identical scenarios, and generic governance questions. Cross-cutting topics remain in separate sections when they assess meaningfully different skills—for example, Saga design versus transactional delivery, or data ownership versus cross-service querying.

---

## Table of Contents

1. [Pattern Fundamentals & Selection](#1-pattern-fundamentals--selection)
2. [Service Decomposition Patterns](#2-service-decomposition-patterns)
3. [Database-per-Service & Data Ownership](#3-database-per-service--data-ownership)
4. [Synchronous Communication & Edge Patterns](#4-synchronous-communication--edge-patterns)
5. [Asynchronous Communication & Messaging Patterns](#5-asynchronous-communication--messaging-patterns)
6. [Resilience Patterns](#6-resilience-patterns)
7. [Consistency, Saga & Workflow Patterns](#7-consistency-saga--workflow-patterns)
8. [Transactional Messaging & Delivery Semantics](#8-transactional-messaging--delivery-semantics)
9. [Event-Driven Architecture, Event Sourcing & CQRS](#9-event-driven-architecture-event-sourcing--cqrs)
10. [Cross-Service Query & Data Patterns](#10-cross-service-query--data-patterns)
11. [Observability Patterns](#11-observability-patterns)
12. [Security Patterns](#12-security-patterns)
13. [Deployment, Runtime & Service Mesh Patterns](#13-deployment-runtime--service-mesh-patterns)
14. [Cell-Based, Multi-Tenant & Boundary Patterns](#14-cell-based-multi-tenant--boundary-patterns)
15. [Migration & Modernization Patterns](#15-migration--modernization-patterns)
16. [Anti-Patterns & Boundary Quality](#16-anti-patterns--boundary-quality)
17. [Performance, Scalability & Cost](#17-performance-scalability--cost)
18. [.NET Implementations](#18-net-implementations)
19. [Pattern Selection & Architecture-Style Decisions](#19-pattern-selection--architecture-style-decisions)
20. [Enterprise Architecture, Governance & Outcomes](#20-enterprise-architecture-governance--outcomes)
21. [Code Reading & Debugging](#21-code-reading--debugging)
22. [Scenario-Based Interviews](#22-scenario-based-interviews)

---

## 1. Pattern Fundamentals & Selection

### Q1.1 [J] — Design and Architectural Patterns

**What is the difference between a design pattern and an architectural pattern?**

- What level of a system does each typically address?
- Give an example of each and explain how they can work together.

### Q1.2 [J] — Pattern Context and Intent

**What problem does a pattern solve, and why must its context be understood before applying it?**

- How do context, constraints, and competing forces influence the choice?
- Why can the same pattern be useful in one system and harmful in another?

### Q1.3 [M] — Patterns, Technologies, and Architecture Styles

**How do patterns differ from implementation technologies and architecture styles?**

- Distinguish the intent of a pattern from the technology used to implement it.
- Explain how a pattern can be implemented using different technologies and how an architecture style can employ multiple patterns.

### Q1.4 [M] — Pattern Consequences

**How would you evaluate the benefits, costs, and consequences of introducing a pattern?**

- Consider complexity, latency, reliability, security, operational burden, and team ownership.
- What evidence would justify adoption, and what signals would indicate that the pattern should be simplified or removed?

### Q1.5 [S] — Patterns and Anti-Patterns

**When does a legitimate pattern become an anti-pattern in a particular context?**

- Distinguish a poor implementation from a pattern that is inappropriate for the problem.
- Explain how to identify negative consequences without judging a design solely by its name or popularity.

### Q1.6 [L] (Scenario) — Evaluating Pattern Adoption

**Scenario:** A team proposes introducing Event Sourcing, CQRS, and a workflow framework into an existing application to make it more scalable and maintainable.

**Question:** How would you evaluate the proposal and decide which, if any, of these patterns are justified?

- What business and technical problems must the proposal solve?
- What simpler alternatives and operational costs would you compare?
- How would you validate the decision through a limited rollout or measurable experiment?

### Q1.7 [A] (Scenario) — Enterprise Pattern Governance

**Scenario:** Multiple teams implement the same architectural capability differently, creating inconsistent reliability, security, and operational practices.

**Question:** How would you establish pattern guidance without forcing every service into an identical architecture?

- Which capabilities warrant mandatory standards, reusable implementations, or automated guardrails?
- How would you accommodate justified exceptions, legacy constraints, and different workload requirements?
- How would you assess whether governance improves outcomes rather than merely increasing compliance?

---

## 2. Service Decomposition Patterns

### Q2.1 [J] — Business Capability Decomposition

**What is decomposition by business capability, and how would you identify a suitable service boundary?**

- How do business responsibilities, business processes, and ownership help identify capabilities?
- Why is a business capability not necessarily equivalent to a single entity, table, or CRUD endpoint?

### Q2.2 [J] — Subdomains and Bounded Contexts

**How do domain subdomains and bounded contexts help identify service boundaries?**

- Explain the distinction between a business-domain subdivision and an explicit boundary within which a domain model and its language have consistent meanings.
- Why should a bounded context not automatically be treated as a deployment unit without considering operational and team constraints?

### Q2.3 [M] — Service and Team Ownership

**How does clear team ownership influence service design and independent delivery?**

- Consider code ownership, data ownership, on-call responsibility, and deployment authority.
- How can shared ownership create coordination costs or obscure accountability?

### Q2.4 [M] — Avoiding Fine-Grained Decomposition

**Why can service-per-table and service-per-entity decomposition produce poor architectures?**

- How can excessive service boundaries increase network calls, transaction complexity, and change coordination?
- What evidence would help determine whether related responsibilities belong in one service?

### Q2.5 [S] — Recognizing and Correcting a Distributed Monolith

**What characteristics distinguish independently deployable microservices from a distributed monolith?**

- Consider coordinated releases, synchronous dependency chains, shared transactions, schema coupling, and synchronized version changes.
- How would you distinguish necessary coordination from accidental architectural coupling?

### Q2.6 [S] — When to Merge or Split Services

**What evidence would lead you to merge two existing services or split one service into smaller units?**

- Consider change coupling, business cohesion, scaling profiles, data invariants, team ownership, and operational cost.
- Why are service size, codebase size, and the number of endpoints insufficient decision criteria by themselves?

### Q2.7 [S] (Scenario) — Services That Change Together

**Scenario:** Two services frequently change in the same pull requests, exchange multiple synchronous calls per business operation, and require coordinated updates to maintain a business invariant.

**Question:** How would you determine whether they should be merged, redesigned around a clearer boundary, or remain separate?

- What evidence would you collect from change history, traces, transaction flows, and team responsibilities?
- Which coupling is inherent in the business process, and which is caused by the current design?
- How would you validate a proposed boundary change before committing to a migration?

### Q2.8 [L] (Scenario) — Decomposition of a Complex Domain

**Scenario:** A legacy application contains many business capabilities, shared database tables, and responsibilities spread across several teams. Leadership wants independently releasable services without disrupting ongoing delivery.

**Question:** How would you discover, validate, and sequence service boundaries?

- How would domain analysis, dependency mapping, event-storming-style workshops, and change-history analysis contribute?
- Which capabilities would you extract first, and why?
- How would you account for transaction boundaries, data migration, organizational ownership, and rollback?

---

## 3. Database-per-Service & Data Ownership

### Q3.1 [J] — Database-per-Service

**What is the Database-per-Service pattern, and what does it mean for service autonomy?**

- Does every service require a physically separate database server, or can logical isolation be sufficient?
- What matters about exclusive ownership, access controls, schema management, and independent evolution?

### Q3.2 [M] — Data and Transaction Ownership

**What is the relationship between data ownership, business invariants, and transaction boundaries?**

- Why should the service responsible for an invariant normally own the writes that enforce it?
- How can unclear ownership lead to distributed coordination and inconsistent updates?

### Q3.3 [M] — Shared Database Risks

**When does a shared database become an architectural coupling problem, and when can it be a reasonable transitional or deliberate choice?**

- Distinguish sharing database infrastructure from sharing tables, schemas, write authority, or transaction ownership.
- How can schema changes and direct cross-service queries constrain independent deployment?

### Q3.4 [S] — Cross-Service Data Access

**How should a service obtain data that another service owns without directly accessing that service's private tables?**

- Compare synchronous APIs, published events, local projections, and analytical data stores.
- How would latency, freshness, consistency, failure handling, and data minimization influence the choice?

### Q3.5 [S] — Data Duplication and Replication

**When is duplicating data across services justified, and how would you keep the copies useful and trustworthy?**

- Distinguish authoritative data from replicated state and derived projections.
- How would you address event loss, stale data, schema changes, replay, and deletion requirements?
- When would duplication cost more than querying the source service?

### Q3.6 [S] (Scenario) — Incremental Data Ownership Migration

**Scenario:** Two services use the same database. Both write shared tables, and schema changes require coordination between their teams.

**Question:** How would you move toward clear data ownership without a high-risk big-bang migration?

- How would you identify the authoritative writer and prevent new cross-service dependencies?
- How would you sequence API or event contracts, data migration, dual-running, and cutover?
- How would you detect inconsistent writes and make rollback safe during coexistence?

### Q3.7 [L] (Scenario) — Cross-Service Reporting and Data Governance

**Scenario:** A platform must preserve service-level data ownership while supporting operational dashboards, enterprise reporting, retention rules, and regulatory deletion.

**Question:** How would you design the data architecture and its governance?

- Which data belongs in operational services, projections, and analytical stores?
- How would you define ownership of replicated data, lineage, access, retention, and deletion?
- Which controls should be enforced centrally, and which responsibilities should remain with domain teams?

---

## 4. Synchronous Communication & Edge Patterns

### Q4.1 [J] — Request-Response Communication

**What is synchronous request-response communication, and when is it appropriate between services?**

- Consider immediate results, caller deadlines, dependency availability, and latency.
- What changes when a request requires several downstream services to respond?

### Q4.2 [J] — API Gateway

**What is an API Gateway, and which responsibilities belong at the system edge?**

- Consider routing, authentication, rate limiting, TLS termination, request transformation, and observability.
- Which responsibilities should remain within domain services to avoid turning the gateway into a business-logic layer?

### Q4.3 [M] — Backend for Frontend

**What is the Backend for Frontend (BFF) pattern, and when is it preferable to a shared gateway endpoint?**

- How can different clients benefit from tailored response contracts and aggregation?
- What costs arise from duplicating client-specific logic or maintaining several BFFs?

### Q4.4 [M] — Service Discovery and Routing

**How do service discovery and request routing work, and how do their responsibilities differ?**

- Distinguish discovering available service instances from choosing a destination for a particular request.
- What changes when discovery is provided by a platform, DNS, a registry, or a service mesh?

### Q4.5 [S] — Gateway Routing, Aggregation, and Offloading

**How do Gateway Routing, Gateway Aggregation, and Gateway Offloading differ, and when can each become harmful?**

- How can aggregation reduce client round trips while increasing backend fan-out and tail latency?
- What should be centralized at the edge, and what would create undesirable coupling or a shared failure domain?

### Q4.6 [S] — Gateway, Reverse Proxy, and Load Balancer

**How do an API Gateway, a reverse proxy, and a load balancer differ, and why can their capabilities overlap?**

- Explain the responsibilities each component commonly performs without assuming the terms describe mutually exclusive products.
- How would you decide whether to combine or separate these responsibilities?

### Q4.7 [S] (Scenario) — Excessive Synchronous Fan-Out

**Scenario:** A user request synchronously calls eight downstream services. Latency and failure rates rise during peak traffic, and a single slow dependency sometimes causes the entire request to fail.

**Question:** How would you determine which calls to retain and which interactions to redesign?

- How would traces and latency distributions help identify critical dependencies and tail-latency amplification?
- When would parallel aggregation, replication, caching, asynchronous processing, or a boundary change be appropriate?
- Which responses could safely be partial, and how would deadlines and degradation affect the API contract?

### Q4.8 [L] (Scenario) — Edge Architecture for a Platform

**Scenario:** A platform serves browser applications, mobile clients, partners, and internal services across several regions. Its gateway is becoming a bottleneck and a shared failure domain.

**Question:** How would you design the edge topology and allocate responsibilities?

- How would you decide between a common gateway, client-specific BFFs, regional entry points, and direct internal routing?
- How would you handle capacity, high availability, identity, policy enforcement, and deployment independence?
- What measurements would demonstrate that the chosen topology meets its objectives?

---

## 5. Asynchronous Communication & Messaging Patterns

### Q5.1 [J] — Queue-Based Messaging and Publish-Subscribe

**How do queue-based messaging and publish-subscribe differ, and what workload characteristics suit each?**

- Explain competing consumers, multiple subscribers, message acknowledgement, and delivery expectations.
- How do queue semantics differ from a retained event stream with replay capability?

### Q5.2 [J] — Domain Events and Integration Events

**How do domain events differ from integration events, and how should a service turn internal state changes into external contracts?**

- Consider internal model coupling, transaction boundaries, published business facts, and contract stability.
- Why should internal domain objects not automatically become public integration-event payloads?

### Q5.3 [M] — Competing Consumers

**What is the Competing Consumers pattern, and how does it improve throughput?**

- How do consumer concurrency, partitioning, ordering, and idempotency constrain parallel processing?
- What happens when processing capacity falls behind incoming traffic?

### Q5.4 [M] — Asynchronous Request-Reply

**How does asynchronous Request-Reply work, and when is it more appropriate than a synchronous API?**

- How can a caller obtain a result using a correlation identifier, status resource, callback, or reply channel?
- How would deadlines, cancellation, duplicate requests, and abandoned operations be handled?

### Q5.5 [S] — Asynchronous Aggregation

**How would you design aggregation when results arrive asynchronously from multiple services?**

- How would the system represent pending, partial, failed, and completed results?
- What are the trade-offs between a durable aggregation workflow, a temporary in-memory coordinator, and a materialized read model?

### Q5.6 [S] — Choreography and Orchestration

**How do choreography and orchestration differ when coordinating work across services?**

- Compare coupling, workflow visibility, decision ownership, recovery, and testability.
- When might a workflow move from event choreography to explicit orchestration, or vice versa?

### Q5.7 [S] (Scenario) — Difficult-to-Understand Event Chains

**Scenario:** A workflow is implemented as a long chain of event handlers. Events trigger other events, cycles have emerged, and no team can easily determine why a business process is stuck.

**Question:** How would you make the workflow understandable and recoverable?

- Which causal links, workflow state, business decisions, and failure transitions need to become explicit?
- When would an orchestrator or Process Manager improve the design?
- How would you prevent the orchestrator from becoming a centralized business-logic god service?

### Q5.8 [L] (Scenario) — Asynchronous Integration Standards

**Scenario:** Many teams publish messages using different naming conventions, retry policies, payload formats, and delivery assumptions.

**Question:** How would you establish a reusable asynchronous integration model without forcing every domain into the same workflow implementation?

- Which contract, identity, tracing, versioning, delivery, and security conventions should be shared?
- How would you support ordering requirements, poison-message handling, and consumer recovery?
- Which automated checks and operational metrics would reveal whether the standards work?

---

## 6. Resilience Patterns

### Q6.1 [J] — Timeouts, Retries, Backoff, and Jitter

**What are timeouts, retries, exponential backoff, and jitter, and how do they contribute to resilience?**

- Why should a retry policy distinguish transient failures from permanent failures?
- How can synchronized retries amplify an outage?

### Q6.2 [M] — Circuit Breaker

**How does the Circuit Breaker pattern work, and how does it differ from a timeout?**

- Explain closed, open, and half-open behavior, including the conditions for testing recovery.
- Which failures should count toward opening the breaker, and how would you avoid treating every business error as dependency failure?

### Q6.3 [M] — Bulkhead Isolation

**What is the Bulkhead pattern, and how can it prevent one dependency or workload from exhausting shared resources?**

- Compare isolating connection pools, concurrency limits, worker pools, and deployment resources.
- How would you size and monitor bulkheads to avoid both resource starvation and excessive idle capacity?

### Q6.4 [S] — Fallback and Graceful Degradation

**How do fallback behavior and graceful degradation differ, and when is each appropriate?**

- How would you distinguish safe cached or partial results from misleading or unsafe responses?
- Which business functions must remain available when optional capabilities fail?
- How would you prevent a fallback from hiding a persistent defect or stale data?

### Q6.5 [S] — Composing Resilience Policies

**How would you compose timeouts, retries, circuit breakers, and bulkheads without making failure behavior unpredictable?**

- How do policy placement, ordering, exception classification, and shared resource limits affect the result?
- Which responsibilities belong in application code, a gateway, a service mesh, or a messaging client?

### Q6.6 [S] — End-to-End Timeout Budgets

**How would you design an end-to-end timeout budget for a request that traverses multiple services?**

- How should the total caller deadline constrain downstream deadlines, queue waits, and retries?
- How do cancellation and deadline propagation prevent abandoned work from consuming resources?
- How would you test that the budget is respected under load and partial failure?

### Q6.7 [S] (Scenario) — Retry Amplification

**Scenario:** A client, gateway, service mesh, and application each retry failed requests. During a dependency outage, traffic multiplies and the dependency recovers slowly.

**Question:** How would you identify the sources of retry amplification and redesign the policy?

- How would you calculate the effective maximum attempts across layers?
- Where should retry ownership live for HTTP calls, message processing, and non-idempotent business operations?
- How would backoff, jitter, attempt limits, deadlines, and load shedding interact?

### Q6.8 [S] (Scenario) — Caller Timeout but Continued Downstream Work

**Scenario:** A caller times out and opens its Circuit Breaker, but the downstream service continues processing the original operation. New requests are rejected even though the dependency is completing work.

**Question:** How would you diagnose the behavior and reduce unnecessary work?

- How would you investigate server-side latency, cancellation propagation, queueing, and resource saturation?
- Which operations can safely stop after cancellation, and which may already have committed irreversible effects?
- How would you distinguish genuine dependency failure from an overly aggressive timeout policy?

### Q6.9 [S] — Queue-Based Load Leveling and Backpressure

**What are Queue-Based Load Leveling and backpressure, and how do they address overload differently?**

- When does buffering absorb temporary bursts, and when does it merely defer overload?
- How would producer throttling, bounded queues, consumer scaling, and admission control work together?
- How would you prevent queue age and backlog from exceeding the business deadline?

### Q6.10 [S] — Rate Limiting and Load Shedding

**How do rate limiting, concurrency limiting, admission control, and load shedding differ?**

- Which limits should apply per user, tenant, service, dependency, or system?
- How would you preserve critical operations when capacity is insufficient?
- How would you distinguish intentional rejection from reliability failures in monitoring?

### Q6.11 [S] — Adaptive Concurrency and Capacity Limits

**How can adaptive concurrency limits help a service remain stable under changing load, and what makes them difficult to operate?**

- Which latency, queueing, saturation, and error signals can guide concurrency control?
- How can an incorrect controller oscillate or reduce throughput unnecessarily?
- When is a static limit safer and simpler than an adaptive mechanism?

### Q6.12 [S] (Scenario) — Resilience of an Optional Dependency

**Scenario:** A recommendation service becomes unavailable, causing checkout requests to fail even though recommendations are not required to complete a purchase.

**Question:** How would you preserve checkout availability without compromising essential business invariants?

- Which calls need isolation, bounded deadlines, fallback behavior, or asynchronous execution?
- What should happen if a recommendation result is cached, stale, absent, or inconsistent?
- How would you test degradation and verify that optional failures cannot exhaust checkout capacity?

### Q6.13 [L] (Scenario) — Platform-Wide Resilience Design

**Scenario:** A platform has heterogeneous services, shared dependencies, asynchronous workloads, and several entry points. Teams configure resilience policies independently, resulting in inconsistent failure behavior.

**Question:** How would you design and govern resilience across the platform?

- Which defaults should be standardized, and which policies must remain specific to business semantics?
- How would load tests, failure injection, service-level objectives, and incident data validate the composition?
- How would you measure whether resilience reduces user impact rather than merely increasing retries or masking errors?

---

## 7. Consistency, Saga & Workflow Patterns

### Q7.1 [J] — Local ACID Transactions

**What does a local ACID transaction guarantee, and where does its consistency boundary end in a microservices architecture?**

- Why can a local database transaction protect several related changes without guaranteeing atomic updates across other services?
- When should a business invariant be enforced within one transactional boundary instead of distributed across several services?

### Q7.2 [J] — Eventual Consistency

**What is eventual consistency, and how would you determine whether it is acceptable for a business operation?**

- Which invariants must be enforced immediately, and which results can become visible later?
- How would the user experience handle stale reads, pending operations, or temporarily conflicting views?

### Q7.3 [M] — Idempotent Business Operations

**What makes an operation idempotent, and how does idempotency differ from deduplicating a message?**

- How would you handle repeated commands, duplicate delivery, concurrent requests, and repeated external side effects?
- Why must idempotency be enforced at the boundary where the relevant business effect occurs?

### Q7.4 [S] — Saga Pattern

**What is the Saga pattern, and how does it coordinate a business transaction across services that each commit local transactions?**

- Explain how each step progresses independently and how failures trigger forward recovery, compensation, or manual intervention.
- Why does a Saga not provide the same atomicity and isolation as one ACID transaction?
- Which business invariants must be preserved while the workflow is in progress?

### Q7.5 [S] — Saga Choreography and Orchestration

**When would you choose Saga choreography instead of Saga orchestration, or the reverse?**

- Compare workflow visibility, coupling, testing, decision ownership, and recovery.
- How would the choice change for a short workflow with few participants versus a long-running workflow with many branches?

### Q7.6 [S] — Compensating Transactions

**What is a compensating transaction, and how does it differ from rolling back a database transaction?**

- Which business effects can be reversed, which require a new corrective action, and which cannot be undone?
- How should compensation behave when it is retried, duplicated, delayed, or unsuccessful?
- When should a workflow move to manual reconciliation instead of retrying compensation indefinitely?

### Q7.7 [S] — Workflow State Ownership

**Who should own Saga or Process Manager state, and what information must be persisted to resume a workflow safely?**

- How would state transitions, timeouts, outstanding actions, correlation, and recovery decisions be represented?
- How would the workflow prevent concurrent workers from advancing the same instance inconsistently?
- What distinguishes workflow state from the authoritative domain state owned by participating services?

### Q7.8 [S] (Scenario) — Checkout Across Multiple Services

**Scenario:** Checkout spans order, inventory, payment, and shipping services. Each owns its database, and failures can occur after any participant has committed its local transaction.

**Question:** Design a workflow that preserves the business invariants and supports reliable recovery.

- Which steps are reversible, and which require special handling or manual reconciliation?
- Would orchestration or choreography be more suitable, and where would workflow state live?
- How would the design handle duplicate requests, late responses, participant outages, and compensation failure?

### Q7.9 [S] (Scenario) — Payment Succeeds but Inventory Reservation Fails

**Scenario:** A payment provider confirms a charge, but the inventory service rejects the reservation. The payment response may be delayed, and the client may retry checkout.

**Question:** How would you ensure the order reaches a valid business state without charging the customer twice?

- How would you reconcile payment state with order and inventory state?
- When would you issue a refund or void rather than attempt a technical rollback?
- How would you protect against delayed confirmations, duplicate compensation, and uncertainty about the provider's outcome?

### Q7.10 [S] (Scenario) — Stuck or Concurrent Workflow

**Scenario:** A long-running workflow times out while a participant is still processing. The original response arrives after a compensation has started, and a duplicate event is delivered.

**Question:** How would you prevent conflicting workflow transitions and recover safely?

- How would you use durable state, expected-state checks, versioning or concurrency control, and idempotent actions?
- How would you handle late responses and determine which transitions are still valid?
- What monitoring, escalation, replay, and operator controls are needed for stuck workflows?

### Q7.11 [S] — Business Failures and Technical Failures

**How should a workflow distinguish business rejection from technical failure?**

- Compare a payment decline, insufficient inventory, an expired business deadline, a timeout, and an unavailable dependency.
- Which outcomes require compensation, which permit retry, and which should terminate with a business result?
- How would you prevent technical retries from repeating an operation that the business has already rejected?

### Q7.12 [S] — Workflow Recovery and Observability

**What observability and recovery mechanisms are needed for a production Saga or long-running workflow?**

- Which metrics and records help identify stuck steps, compensation failures, excessive retries, and manual interventions?
- How should operators safely inspect, retry, resume, cancel, or repair an instance?
- How would you preserve auditability without logging sensitive business data unnecessarily?

### Q7.13 [L] (Scenario) — Enterprise Workflow Architecture

**Scenario:** An enterprise has short transactional workflows, multi-day onboarding processes, human approvals, external payment providers, and legacy systems with inconsistent recovery capabilities.

**Question:** How would you choose workflow patterns and define a consistent recovery model across these processes?

- Which workloads need a Saga, a durable Process Manager, a workflow platform, or simple synchronous coordination?
- What conventions should cover state ownership, deadlines, compensation, retries, idempotency, audit, and manual recovery?
- How would you measure workflow completion, recovery success, stuck-instance age, and business impact?

---

## 8. Transactional Messaging & Delivery Semantics

### Q8.1 [S] — The Dual-Write Problem

**What is the dual-write problem, and why can a database update followed by a message publication lose an integration event?**

- Analyze the failure windows before and after the database commit and broker publication.
- Why is simply reversing the order of the two writes insufficient?
- How does a transactional Outbox reduce the risk without requiring a distributed transaction between the database and broker?

### Q8.2 [S] — Outbox Storage and Publishing

**How do Outbox storage and an Outbox relay work together to publish messages reliably?**

- Compare polling publishers and transaction-log tailing.
- How would you handle concurrent publishers, claiming or leasing records, batching, retries, and duplicate publication?
- Which database and broker guarantees does the implementation rely on?

### Q8.3 [S] — Inbox and Idempotent Consumer

**How does an Inbox pattern prevent a consumer from applying the same message effect repeatedly?**

- Why should recording message processing and committing its database effect share an appropriate transaction boundary?
- What changes when the consumer performs an external side effect that cannot participate in that transaction?
- How would deduplication keys and retention periods be chosen?

### Q8.4 [S] — Delivery Guarantees

**What do at-most-once and at-least-once delivery mean, and what guarantees can an application reasonably make about business effects?**

- Why does successful broker publication not necessarily mean successful business processing?
- Under what conditions can an end-to-end exactly-once claim be valid, and what limitations remain across databases, brokers, and external providers?
- How do idempotency, transactions, and deduplication contribute to effectively-once outcomes?

### Q8.5 [S] — Ordering and Partitioning

**How do partitioning, message keys, and consumer concurrency affect message ordering?**

- When is per-key ordering required, and when is global ordering unnecessary or too expensive?
- How would sequence numbers, expected versions, and business rules detect or handle out-of-order events?
- What happens to ordering when consumers retry, rebalance, or send messages to a retry queue?

### Q8.6 [S] — Deduplication and Idempotency Keys

**How would you design idempotency keys and deduplication for a business operation that may be submitted or delivered repeatedly?**

- How should key scope, expiration, concurrent requests, and conflicting payloads be handled?
- Why should a repeated key with a different request body not automatically be treated as the original request?
- What protection is needed when the effect is performed by a payment provider or another external system?

### Q8.7 [S] — Retry Queues, Dead-Letter Queues, and Poison Messages

**How do retry queues, Dead-Letter Queues (DLQs), and poison-message handling differ, and how should they be combined?**

- How would you classify transient failures, permanent failures, and messages that repeatedly fail because of bad data?
- How would you prevent a poison message from blocking unrelated messages that share a partition or processing lane?
- What operator permissions, replay validation, retention, alerting, and audit controls are needed?

### Q8.8 [S] (Scenario) — Publisher Crashes After Sending

**Scenario:** An Outbox relay publishes a message successfully but crashes before recording that publication completed. The next relay instance selects the same Outbox record.

**Question:** How would you ensure reliable recovery without assuming that duplicate publication can be eliminated?

- What delivery behavior should the consumer expect?
- How would stable message identifiers, idempotent consumers, and concurrency-safe relay logic work together?
- What evidence would demonstrate that recovery neither loses the event nor duplicates its business effect?

### Q8.9 [S] (Scenario) — Outbox Backlog and Storage Growth

**Scenario:** The Outbox table grows continuously, publish lag increases, and polling queries become slower as traffic rises.

**Question:** How would you diagnose the bottleneck and make the publishing pipeline sustainable?

- How would indexing, batching, query plans, locking, partitioning, and relay concurrency affect throughput?
- What ordering requirements constrain parallel publication?
- How would you establish safe cleanup and retention without deleting records needed for recovery or audit?

### Q8.10 [S] (Scenario) — Poison Message with Sensitive Data

**Scenario:** A DLQ contains sensitive customer information. A message repeatedly fails processing, the queue grows, and many operators have direct access to its payloads.

**Question:** How would you design secure, auditable failure handling and redrive?

- How would encryption, authorization, payload minimization, redaction, and retention apply?
- What evidence is needed to diagnose the failure without exposing unnecessary sensitive data?
- How would you validate a replay so that correcting the poison message does not repeat an unsafe business effect?

### Q8.11 [S] — Message Metadata and Contract Lifecycle

**How should message metadata support causality, troubleshooting, compatibility, and safe processing?**

- Distinguish message ID, correlation ID, causation ID, trace context, schema version, and business identifier.
- Which metadata belongs in the contract, transport headers, or observability context?
- How would schema evolution and consumer compatibility be verified before deployment?

### Q8.12 [L] (Scenario) — Transactional Messaging Standards

**Scenario:** Multiple teams use different Outbox implementations, retention policies, deduplication mechanisms, and delivery assumptions. Incidents are difficult to diagnose across service boundaries.

**Question:** Which parts of transactional messaging should become shared standards or reusable platform capabilities?

- How would you define minimum requirements for atomic writes, retries, ordering, deduplication, failure handling, and replay?
- Which workload-specific guarantees should remain the responsibility of domain teams?
- How would you measure delivery failures, message age, duplicate effects, recovery time, and operational cost?

---
## 9. Event-Driven Architecture, Event Sourcing & CQRS

### Q9.1 [S] — Event Notification and Event-Carried State Transfer

**How do Event Notification and Event-Carried State Transfer differ, and how does each affect coupling between producers and consumers?**

- Compare small notifications that prompt consumers to retrieve state with events carrying enough data to update local copies.
- How would payload size, producer availability, consumer autonomy, privacy, and contract stability influence the decision?

### Q9.2 [S] — Event Schema Evolution

**How would you evolve an integration-event schema without unexpectedly breaking existing consumers?**

- Explain additive changes, incompatible changes, versioning strategies, consumer compatibility testing, and deployment order.
- How would you handle old events that remain in a retained log or need to be replayed months after publication?

### Q9.3 [S] — Event Replay and Recovery

**What does replaying events mean, and how does replaying an event stream differ from redelivering an individual message?**

- What safeguards are needed before replaying messages that may cause external or irreversible side effects?
- How would offsets, checkpoints, idempotency, consumer versions, and replay boundaries affect recovery?

### Q9.4 [S] — Avoiding Hidden Orchestration

**How can an event-driven system avoid turning an apparently decentralized event chain into an unobservable workflow?**

- Which dependencies and business decisions need explicit ownership?
- When should choreography remain decentralized, and when would a Process Manager or Saga make the workflow clearer?

### Q9.5 [S] — Event-Carried State and Data Contracts

**Scenario:** Event-Carried State Transfer reduces consumer calls but produces large payloads, high broker costs, and frequent changes to published data.

**Question:** How would you redesign the event contract without reintroducing excessive producer coupling or consumer dependence on live queries?

- Which fields are necessary for the supported consumer use cases?
- How would schema stability, payload sensitivity, compatibility, and data ownership affect what is published?
- How would you validate the new contract against actual consumers?

### Q9.6 [S] — Event Sourcing

**What is Event Sourcing, and how does it differ from storing only the current state of an entity?**

- How are events used to reconstruct the authoritative state of an aggregate?
- What capabilities become possible, and what extra complexity arises in event design, concurrency, schema evolution, and operations?
- Why does retaining domain or audit events not automatically make a system event-sourced?

### Q9.7 [S] — Aggregate Rehydration and Snapshots

**How does aggregate rehydration work in Event Sourcing, and when are snapshots justified?**

- What are the trade-offs between replaying the full event history and loading a snapshot plus subsequent events?
- How should snapshot validity, rebuilding, consistency, and schema changes be handled?
- How would you measure whether snapshotting is necessary?

### Q9.8 [S] — Event Upcasting and Versioning

**How would you handle event schema changes in an event-sourced system whose historical events must remain readable?**

- Distinguish versioned event contracts from upcasting historical events into a current in-memory representation.
- How would you manage incompatible historical data, replay, testing, and event-type retirement?

### Q9.9 [S] — Event Sourcing and Audit Requirements

**When does Event Sourcing provide enough value to justify its costs for auditability and historical reconstruction?**

- Compare it with audit tables, immutable audit logs, change history, and database Change Data Capture.
- How would security, retention, privacy obligations, historical correction, and deletion requirements affect the design?
- What additional query or reporting mechanisms might still be required?

### Q9.10 [S] — Command Query Responsibility Segregation

**What is CQRS, and what problem does separating command responsibilities from query responsibilities solve?**

- Distinguish separation at the code or model level from separation into different databases or deployment units.
- How would different validation, read-performance, and consistency requirements influence the design?
- Why can a CRUD application benefit from command/query separation without adopting Event Sourcing?

### Q9.11 [S] — Read Models and Projections

**How are projections and read models built from source data or events, and how should they be maintained?**

- How would you handle idempotent projection updates, ordering, version checks, rebuilds, and schema evolution?
- What controls can detect silent data loss or divergence from authoritative state?
- How would you choose between event-based updates, periodic reconciliation, and full rebuilds?

### Q9.12 [S] — CQRS Consistency and User Experience

**How would you handle a command that succeeds while its corresponding query model remains temporarily stale?**

- How could pending states, version tokens, read-your-writes strategies, or authoritative reads improve the experience?
- What are the latency and complexity costs of stronger read-after-write guarantees?
- How would you establish an acceptable freshness objective and measure actual lag?

### Q9.13 [S] (Scenario) — Stale Materialized View

**Scenario:** A materialized view misses an event and remains incorrect. Normal processing continues, so no obvious error appears, and downstream users trust the displayed data.

**Question:** How would you detect the divergence, restore the view, and prevent silent recurrence?

- Which sequence numbers, checkpoints, reconciliation queries, or domain invariants could reveal missing updates?
- Would you replay from a known offset, rebuild the projection, or repair selected records?
- How would you prevent duplicates and verify that the rebuilt view matches its authoritative source?

### Q9.14 [L] (Scenario) — Choosing Event Sourcing and CQRS

**Scenario:** A business-critical domain needs high-volume reads, complex decision history, auditability, and several downstream projections. The team proposes Event Sourcing and CQRS together.

**Question:** How would you decide whether to adopt either pattern independently or use both?

- Which requirements cannot be met adequately with simpler state storage and audit mechanisms?
- How would you assess aggregate boundaries, projection rebuilding, concurrency, history retention, and operational expertise?
- What evidence from a bounded proof of concept would justify adoption or rejection?

### Q9.15 [A] (Scenario) — Enterprise Event-Driven Architecture

**Scenario:** An enterprise uses events for integration, projections, audit, and long-running workflows. Different teams have different standards for contracts, retention, replay, and ownership.

**Question:** How would you establish governance that preserves the distinct purposes of these event types?

- How would you distinguish integration contracts, event-store records, domain events, and operational messages?
- Which standards should cover schema compatibility, data classification, replay safety, ownership, and observability?
- How would you determine whether event-driven designs are improving decoupling and business outcomes rather than creating hidden dependencies?

---

## 10. Cross-Service Query & Data Patterns

### Q10.1 [S] — API Composition

**What is API Composition, and when is it preferable to maintaining a separate read model?**

- How do live aggregation, fan-out, latency, partial failure, and source-service availability affect the choice?
- What should happen when only some data sources respond successfully?

### Q10.2 [S] — CQRS Read Model and Materialized View

**How do a CQRS read model and a materialized view relate, and what distinguishes them from a simple database query or cache?**

- Consider whether the view is derived, precomputed, independently optimized, or updated asynchronously.
- How would data freshness, ownership, rebuildability, and query patterns determine the appropriate design?

### Q10.3 [S] — Change Data Capture

**What is Change Data Capture (CDC), and when is it appropriate for cross-service data integration or analytical pipelines?**

- Compare CDC with publishing domain events from application code.
- What business meaning may be lost when consuming raw table changes?
- How would you handle transaction-log offsets, schema changes, deletes, ordering, and reprocessing?

### Q10.4 [S] (Scenario) — Reporting Across Many Services

**Scenario:** A reporting page requires data from twelve services. Live aggregation is slow and fragile, but the business does not require every displayed field to reflect the latest committed write.

**Question:** How would you choose between API Composition, an operational read model, CDC, and an analytical store?

- How would query frequency, data volume, freshness requirements, and reporting complexity influence the choice?
- Which service or platform would own the derived data and its transformation logic?
- How would you handle reconciliation, schema changes, and deletion propagation?

### Q10.5 [S] — Data Freshness and Reconciliation

**How would you define and enforce a freshness objective for a cross-service projection?**

- Which timestamps, checkpoints, offsets, or version markers reveal projection lag or missing updates?
- How would you distinguish a temporarily stale view from a permanently divergent one?
- When should the system reconcile incrementally, rebuild fully, or temporarily query authoritative data?

### Q10.6 [L] (Scenario) — Operational and Analytical Data Architecture

**Scenario:** A platform needs low-latency operational views, complex cross-domain reports, audit history, and data available for analytics. Teams disagree about whether all reads should use APIs, CQRS projections, or CDC.

**Question:** Design a data-access architecture that respects service ownership while meeting these distinct needs.

- Which workloads should use live APIs, operational projections, event streams, or an analytical platform?
- How would you address access control, lineage, freshness, retention, deletion, and ownership of replicated data?
- How would you prevent duplicated transformation logic and uncontrolled dependencies on internal schemas?

---

## 11. Observability Patterns

### Q11.1 [J] — Centralized Logging

**What is centralized logging, and why is it important in a distributed system?**

- What should structured logs contain to support diagnosis without exposing secrets or sensitive payloads?
- How do retention, access control, sampling, and log volume affect usefulness and cost?

### Q11.2 [J] — Correlation and Trace Context

**How does correlation information help diagnose a request that passes through multiple services?**

- Distinguish a business or request correlation identifier from distributed trace context.
- How should context propagate across HTTP requests, asynchronous messages, scheduled jobs, and workflow resumption?

### Q11.3 [M] — Distributed Tracing

**How does distributed tracing work, and what can it reveal that ordinary logs and metrics may not?**

- Explain spans, parent-child relationships, context propagation, and trace sampling.
- What can make traces incomplete or misleading when asynchronous processing, retries, or sampling are involved?

### Q11.4 [M] — Health Checks

**How do liveness, readiness, and dependency-health checks differ, and how should deployment platforms use them?**

- Why can making liveness depend on every downstream service cause cascading restarts?
- When should a dependency failure make an instance unready, and when should the service remain available with degraded functionality?

### Q11.5 [S] — Metrics and Service-Level Objectives

**Which metrics would you use to assess the reliability and performance of a microservice?**

- How would latency percentiles, traffic, errors, and saturation support the diagnosis of incidents?
- How do service-level indicators and objectives differ from infrastructure health metrics?
- Why can high request volume or CPU utilization alone provide a misleading picture of system health?

### Q11.6 [S] (Scenario) — Broken Tracing Across Messaging

**Scenario:** HTTP traces are complete until a request publishes a message. The consumer processes the message minutes later, but the resulting logs and traces cannot be linked reliably.

**Question:** How would you restore causal visibility across the asynchronous boundary?

- How should trace context, correlation identifiers, and causation identifiers be propagated?
- How would you represent a long-running workflow without incorrectly treating hours of asynchronous waiting as one continuously executing request?
- How would you verify instrumentation and avoid exposing sensitive message data?

### Q11.7 [S] — Operational Logging and Audit Trails

**How do operational logs differ from security or business audit records, and why should they not be treated as interchangeable?**

- What integrity, access, retention, and evidentiary requirements may apply to audit records?
- How would you prevent diagnostic logging from becoming an uncontrolled store of sensitive data?

### Q11.8 [L] (Scenario) — Platform-Wide Observability

**Scenario:** Teams use inconsistent log fields, metric names, trace propagation, and deployment metadata. Cross-service incidents require manual investigation, and high-cardinality telemetry is increasing cost.

**Question:** How would you create a consistent observability model across the platform?

- What common resource attributes, trace conventions, service identifiers, and deployment metadata should be standardized?
- Which signals should be sampled, aggregated, retained, or treated as audit records?
- How would you measure diagnostic time, signal quality, coverage, and telemetry cost?

---
## 12. Security Patterns

### Q12.1 [S] — Edge Authentication and Token Relay

**How should authentication at the edge interact with downstream service identity and authorization?**

- Distinguish validating an incoming user token from authorizing access to a particular business resource.
- When is token relay appropriate, and when should a service obtain a separate token or use its own workload identity?
- How do audience, scope, delegation, token lifetime, and least privilege constrain forwarding credentials?

### Q12.2 [S] — Service-to-Service Identity

**How would you establish and verify workload identity for service-to-service communication?**

- Compare short-lived credentials, workload identity, mutual TLS, and bearer-token-based access.
- How would authentication and authorization remain meaningful when a request bypasses the API Gateway?
- What controls are required for credential rotation, certificate renewal, and compromised-service containment?

### Q12.3 [S] — Gateway and Domain Authorization

**Which authorization decisions belong at the gateway, and which must be enforced by domain services?**

- Distinguish coarse-grained access controls from decisions that depend on resource ownership, workflow state, or business rules.
- How would you enforce policies when services can be called directly or messages are processed without a user request?
- How would policy enforcement fail safely without making the gateway the sole security boundary?

### Q12.4 [S] — Secret and Certificate Management

**How would you manage secrets, signing keys, and certificates across a microservices platform?**

- How do rotation, expiry, revocation, short-lived credentials, and secret distribution affect availability?
- How would you limit secret exposure in logs, configuration, build pipelines, and diagnostic tools?

### Q12.5 [S] — Zero-Trust Service Security

**What does a zero-trust approach mean for communication between services?**

- How do explicit identity verification, least privilege, network restrictions, and continuous policy enforcement work together?
- Why does operating inside a trusted network not establish that a request is authorized?
- What operational risks arise when identity or policy infrastructure becomes unavailable?

### Q12.6 [S] — Tenant Isolation

**How should tenant isolation be enforced across APIs, messaging, application code, caches, and databases?**

- How would you prevent a tenant identifier supplied by an untrusted caller from being treated as proof of authorization?
- What additional database constraints, row-level controls, namespace boundaries, or separate resources might be justified?
- How would you test for cross-tenant reads, writes, background processing, and cache leakage?

### Q12.7 [S] — Policy Decision and Enforcement Points

**What are a Policy Decision Point (PDP) and a Policy Enforcement Point (PEP), and how can they be used to separate policy from application enforcement?**

- What information does the policy decision require, and where should the enforcement point execute the result?
- How would you handle policy caching, stale decisions, policy-service failure, and conflicting authorization inputs?
- Which decisions should remain within domain logic because they depend on business invariants?

### Q12.8 [S] (Scenario) — Blind Token Forwarding

**Scenario:** A user token is forwarded through several services. Some downstream APIs accept it despite having different audiences and permissions, while others depend on an undocumented gateway authorization check.

**Question:** How would you correct the identity and authorization model?

- How would you distinguish user delegation from a service's own authority?
- Which services should validate which token claims or identities, and how would scopes and audiences be constrained?
- How would you migrate without unintentionally granting new privileges or interrupting legitimate workflows?

### Q12.9 [S] (Scenario) — Browser Security with a BFF

**Scenario:** A browser application stores sensitive access tokens in a location accessible to JavaScript. The team proposes a BFF to reduce direct token exposure.

**Question:** How would the BFF change the browser authentication and session architecture?

- How would secure, HttpOnly, appropriately scoped cookies and server-side token handling work together?
- What protections remain necessary for CSRF, XSS, session fixation, cookie theft, and unauthorized state-changing requests?
- How would session revocation, token renewal, and downstream authorization be handled?

### Q12.10 [L] (Scenario) — Enterprise Security Architecture

**Scenario:** An enterprise platform combines external users, internal workloads, partner integrations, tenant-isolated data, and centrally managed authorization policies.

**Question:** How would you design a layered security model that balances central governance with service-level enforcement?

- Which identity, credential, policy, audit, and incident-response capabilities should be platform services?
- How would domain teams retain responsibility for authorization based on business meaning and resource ownership?
- How would you validate tenant isolation, privilege boundaries, policy changes, and incident containment?

---

## 13. Deployment, Runtime & Service Mesh Patterns

### Q13.1 [S] — Service Instance per Container

**What does the Service Instance per Container pattern provide, and when is it appropriate?**

- How does it support independent deployment, resource isolation, scaling, and failure containment?
- When might a process-per-instance or alternative hosting model be more appropriate?

### Q13.2 [S] — Sidecar and Ambassador Patterns

**How do Sidecar and Ambassador patterns differ, and what responsibilities can they move outside application code?**

- Consider transport security, telemetry, protocol handling, and outbound connectivity.
- What are the deployment, resource, debugging, and configuration costs of adding auxiliary processes?

### Q13.3 [S] — Service Registry and Discovery

**How do service registries and platform-native service discovery work, and what failure modes must be considered?**

- How should stale registrations, unhealthy instances, DNS caching, and instance churn be handled?
- How do registration, discovery, routing, and load balancing differ?

### Q13.4 [S] — Externalized Configuration

**What is externalized configuration, and how should configuration changes be managed across environments?**

- How would you distinguish configuration from secrets and versioned application behavior?
- What happens when configuration is invalid, inconsistent across instances, or changed during a rollout?
- How would validation, staged rollout, rollback, and ownership be designed?

### Q13.5 [S] — Service Mesh and API Gateway

**How does a Service Mesh differ from an API Gateway, and where do their responsibilities overlap?**

- Compare north-south traffic management with east-west service communication.
- Which gateway and mesh responsibilities can be duplicated accidentally?
- How would you decide where authentication, traffic policy, telemetry, retries, and rate limits belong?

### Q13.6 [S] — Application and Mesh Resilience

**Which resilience responsibilities belong in application-aware code, and which can be implemented in a Service Mesh?**

- Why can transport-level retries be unsafe for non-idempotent operations?
- How do business failure semantics, cancellation, deadlines, and retry budgets constrain mesh policies?
- How would you prevent inconsistent or multiplicative policies across layers?

### Q13.7 [S] (Scenario) — Mesh Overhead and Complexity

**Scenario:** A Service Mesh introduces measurable latency and resource overhead, while several security and resilience policies duplicate application or gateway behavior.

**Question:** How would you determine whether to retain, simplify, or remove the mesh?

- Which measured benefits—such as identity enforcement, traffic control, or operational consistency—justify the cost?
- How would you establish a baseline and isolate the mesh's contribution to latency and failures?
- Which simpler alternatives would you evaluate, and how would you migrate without creating inconsistent security or resilience behavior?

### Q13.8 [L] (Scenario) — Runtime Platform Design

**Scenario:** Teams require service discovery, secure communication, standardized telemetry, traffic management, and externalized configuration, but their workloads have different latency and operational requirements.

**Question:** How would you design a runtime platform with useful defaults and controlled flexibility?

- Which capabilities belong in application libraries, sidecars, platform services, gateways, or the orchestration platform?
- How would you establish secure defaults, versioning, compatibility, rollout, and rollback?
- How would you measure overhead, platform reliability, operational effort, and adoption value?

---

## 14. Cell-Based, Multi-Tenant & Boundary Patterns

### Q14.1 [S] — Cell-Based Architecture

**What is cell-based architecture, and how does a cell help limit the impact of failures or overloaded workloads?**

- What constitutes a cell's deployment, data, capacity, and operational boundary?
- Which shared dependencies can undermine the isolation that cells are supposed to provide?

### Q14.2 [S] — Cell Routing and Rebalancing

**How would you route tenants or workloads to cells and rebalance them safely?**

- How would you handle tenant-to-cell mappings, state movement, connection draining, and cell capacity?
- What happens to in-flight requests and long-running workflows during migration?
- How would you prevent the routing layer or control plane from becoming a global single point of failure?

### Q14.3 [S] — Shared, Dedicated, and Cell-Based Tenancy

**How do shared multi-tenant services, dedicated tenant deployments, and cell-based isolation differ?**

- Compare isolation, cost, customization, operational burden, and noisy-neighbor risk.
- When should the tenant's workload profile or regulatory requirements justify stronger isolation?

### Q14.4 [S] — Noisy-Neighbor Controls

**How would you control noisy neighbors in a multi-tenant microservices system?**

- Compare quotas, rate limits, concurrency controls, resource reservation, workload partitioning, and dedicated cells.
- Which signals help distinguish a temporary traffic spike from sustained capacity contention?
- How would you protect critical tenants or operations without creating unfair resource allocation?

### Q14.5 [S] — Shared Control-Plane Risks

**What risks arise when otherwise isolated cells depend on one shared control plane?**

- Consider routing metadata, configuration distribution, identity, deployment orchestration, and management APIs.
- How would you design for control-plane outages, stale configuration, recovery, and safe cell autonomy?

### Q14.6 [S] — Bounded Contexts and Anti-Corruption Layers

**How do Bounded Contexts and Anti-Corruption Layers protect domain models from incompatible concepts or external systems?**

- When should translation occur at an integration boundary rather than inside several domain services?
- What are the maintenance costs of an Anti-Corruption Layer, and when would a simpler adapter be sufficient?

### Q14.7 [S] — Published Language and Open Host Service

**What are Published Language and Open Host Service patterns, and how do they support integration across independently evolving systems?**

- How do explicit stable contracts differ from exposing internal domain models?
- What role do compatibility rules, documentation, versioning, and consumer testing play?

### Q14.8 [S] — Shared Kernel

**What is a Shared Kernel in domain modeling, and what risks does it introduce when used across independently owned services?**

- When can sharing a small, jointly governed domain model be justified?
- How would changes, ownership, release coordination, and backward compatibility be managed?
- When would explicit translation or duplicated representations offer better autonomy?

### Q14.9 [S] (Scenario) — Different Meanings of Customer

**Scenario:** Sales defines a customer around purchasing relationships, while Support defines a customer around cases, contacts, and service history. A shared model is producing conflicting business rules.

**Question:** How would you redesign the boundaries and integration contracts?

- How would you establish each model's authoritative data and responsibilities?
- Where would translation occur, and which facts would cross the boundary?
- How would the design prevent one team's language and lifecycle rules from being imposed on the other?

### Q14.10 [S] (Scenario) — Unstable Vendor API

**Scenario:** Several internal services directly depend on a vendor API whose schemas, terminology, and behavior change frequently.

**Question:** How would you isolate the vendor dependency and protect internal domain models?

- Which transformations, compatibility rules, retries, and vendor-specific error handling belong in the integration boundary?
- How would you handle vendor outages, contract changes, and migration to a replacement provider?
- How would you test that vendor changes do not propagate unexpectedly through the system?

### Q14.11 [L] (Scenario) — Cell-Based Platform Design

**Scenario:** A platform serves many tenants with uneven workload patterns, varying compliance requirements, and a mixture of shared services and stateful workloads.

**Question:** How would you choose cell boundaries, routing, state placement, and isolation levels?

- How would capacity planning, tenant rebalancing, disaster recovery, and cell evacuation work?
- Which global capabilities must remain shared, and how would their failure affect cell autonomy?
- How would you measure blast-radius reduction, tenant fairness, capacity utilization, and operating cost?

### Q14.12 [A] (Scenario) — Enterprise Boundaries and Tenancy Governance

**Scenario:** Multiple products share platform capabilities but differ in their domain models, tenant isolation requirements, and operational constraints.

**Question:** How would you govern domain boundaries and tenancy models without forcing all products into the same physical topology?

- Which boundary, isolation, data-ownership, and integration standards should be mandatory?
- How would exceptions be justified, reviewed, and periodically reassessed?
- How would you measure isolation effectiveness, change autonomy, platform reuse, and operational cost?

---

## 15. Migration & Modernization Patterns

### Q15.1 [J] — Strangler Fig Pattern

**What is the Strangler Fig pattern, and how does it support incremental modernization of a legacy system?**

- How can requests be routed gradually to new implementations while existing functionality continues to operate?
- What determines whether a capability is ready to move behind the new boundary?

### Q15.2 [J] — Anti-Corruption Layer in Modernization

**How can an Anti-Corruption Layer help a new service coexist with a legacy system?**

- How would it translate legacy concepts, data formats, errors, and transaction assumptions?
- When does the layer become a permanent dependency that requires deliberate management rather than temporary migration code?

### Q15.3 [M] — Incremental Capability Extraction

**How would you identify and sequence capabilities for extraction from a monolith?**

- Consider business cohesion, independent scaling, change frequency, dependency direction, data ownership, and team capability.
- Why can extracting the most technically complex or frequently changed component first increase migration risk?

### Q15.4 [S] — Branch by Abstraction

**What is Branch by Abstraction, and how can it support replacing an implementation while production development continues?**

- How would an abstraction enable old and new implementations to coexist during migration?
- What are the risks of maintaining parallel paths, and how would you test equivalence and remove temporary complexity?

### Q15.5 [S] — Strangler Routing and Data Coexistence

**How should request routing, data ownership, and synchronization be coordinated during a Strangler Fig migration?**

- What are the differences between one-way replication, dual reads, dual writes, and a single authoritative writer?
- How would you avoid divergent updates and ambiguous ownership when old and new implementations coexist?
- What rollback constraints arise once writes have reached the new system?

### Q15.6 [S] (Scenario) — Modernizing While Releasing Features

**Scenario:** A legacy monolith must be decomposed while the product continues shipping weekly. Its database contains shared tables, and teams cannot pause feature delivery for a large migration.

**Question:** How would you sequence the migration to reduce coupling and preserve delivery continuity?

- Which seams or capabilities would you extract first, and what evidence would justify that order?
- How would you manage contracts, data movement, compatibility, shadow traffic or staged cutover, and rollback?
- How would you define exit criteria for removing the old implementation rather than operating both indefinitely?

### Q15.7 [S] (Scenario) — A Modular Monolith Needs Independent Scaling

**Scenario:** A modular monolith has clear internal boundaries, but one capability has a substantially different scaling profile and release cadence from the rest of the application.

**Question:** How would you decide whether to extract this capability into a service?

- What evidence from load profiles, deployment history, failure isolation, and organizational ownership would justify the added distributed-systems complexity?
- How would you establish a service contract and data boundary before extraction?
- Which alternatives, such as process isolation or separate worker scaling, should be considered?

### Q15.8 [L] (Scenario) — Enterprise Modernization Roadmap

**Scenario:** A large platform contains legacy systems, partially migrated services, shared data, and teams with different modernization capacity.

**Question:** How would you develop and govern an evolutionary modernization roadmap?

- How would you sequence capability extraction, data migration, contract changes, operational readiness, and decommissioning?
- How would you manage parallel operation, compatibility, rollback, and migration risk?
- Which outcomes—such as reduced change coupling, shorter lead time, improved reliability, or lower operating cost—would demonstrate progress?

---
## 16. Anti-Patterns & Boundary Quality

### Q16.1 [J] — Distributed Monolith

**What is a distributed monolith, and how does it differ from a system of independently deployable services?**

- What evidence would you seek from release history, runtime dependencies, shared transactions, and code ownership?
- Why does deploying code in separate processes not necessarily create meaningful service autonomy?

### Q16.2 [M] — Chatty Services and Synchronous Chains

**What makes service communication excessively chatty, and how can it be improved without hiding architectural problems?**

- Compare request aggregation, coarse-grained APIs, local projections, caching, and boundary changes.
- How would you distinguish unnecessary calls from interactions required to preserve business correctness?

### Q16.3 [S] — Shared Database and Shared Domain Model

**How can shared databases and shared domain-model libraries couple otherwise separate services?**

- Distinguish sharing infrastructure from sharing write ownership or schema assumptions.
- How can a common package containing domain entities force synchronized version changes?
- Which contracts or narrowly scoped shared components are appropriate, and which models should remain service-owned?

### Q16.4 [S] — Technical-Layer Decomposition

**Why can decomposing a system into services for separate technical layers—such as validation, business logic, and persistence—be harmful?**

- How can this arrangement produce remote calls for ordinary internal operations while failing to align with business responsibilities?
- When might a separately deployed technical capability still be justified?

### Q16.5 [S] — Pass-Through Services

**When is a service that primarily forwards requests an unnecessary abstraction, and when is it a legitimate architectural boundary?**

- Consider policy enforcement, protocol translation, aggregation, ownership, security isolation, and independent scaling.
- What evidence would justify retaining it rather than merging it with its caller or target?

### Q16.6 [S] — Boundary Quality and Change Coupling

**How would you measure whether service boundaries align with business responsibilities and independent change?**

- How would change-history analysis, dependency graphs, deployment coordination, incident patterns, and team ownership inform the assessment?
- Why should coupling be evaluated in context instead of assuming that every cross-service dependency is undesirable?

### Q16.7 [S] (Scenario) — Shared Domain Package Causes Coordinated Releases

**Scenario:** Several services share a NuGet package containing domain entities and business rules. A small model change frequently forces coordinated package upgrades and simultaneous releases.

**Question:** How would you decide what to share, what to separate, and how to migrate?

- Which elements are truly shared concepts, and which are different domain representations that only look similar?
- How would explicit contracts, translation layers, and independent model ownership reduce change coupling?
- How would you avoid replacing one oversized package with an equally problematic network dependency?

### Q16.8 [L] (Scenario) — Prioritizing Architectural Remediation

**Scenario:** A platform has many architectural weaknesses: chatty services, shared tables, redundant services, coordinated deployments, and excessive infrastructure.

**Question:** How would you prioritize remediation and decide where consolidation is preferable to further decomposition?

- How would you weigh business impact, incident frequency, change coupling, migration risk, and remediation cost?
- Which improvements should be validated through limited changes before undertaking broader restructuring?
- How would you measure improvement in delivery autonomy, reliability, and operational effort?

### Q16.9 [A] (Scenario) — Preventing Recurring Anti-Patterns

**Scenario:** Several teams independently introduce similar forms of excessive coupling despite published architecture guidance.

**Question:** How would you address the underlying incentives and engineering conditions rather than relying only on architecture reviews?

- Which reference implementations, automated checks, team-topology changes, or platform capabilities could prevent recurrence?
- How would you handle exceptions when the apparent anti-pattern is justified by a real constraint?
- How would you assess whether remediation prevents future problems rather than merely improving diagrams?

---

## 17. Performance, Scalability & Cost

### Q17.1 [S] — Fan-Out and Tail Latency

**How do fan-out and tail latency affect the performance and availability of distributed requests?**

- Why can parallel calls reduce average elapsed time while increasing the chance that at least one dependency is slow or unavailable?
- How would downstream latency percentiles, dependency criticality, and request deadlines influence design?

### Q17.2 [S] — Hot Partitions and Skewed Workloads

**What is a hot partition, and how would you diagnose and address unevenly distributed workload?**

- How can key selection, tenant concentration, partitioning, sharding, and workload isolation affect distribution?
- What trade-offs arise when spreading one logical key across multiple partitions?
- How would you preserve ordering or business invariants while improving throughput?

### Q17.3 [S] — Queue Lag and Consumer Throughput

**How would you diagnose growing message lag, and how would you decide whether to scale consumers or redesign the workload?**

- Consider arrival rate, processing time, downstream bottlenecks, partition count, retries, and poison messages.
- Why may increasing consumer concurrency fail to improve throughput or make the system less stable?
- Which lag measures reflect business urgency rather than only the number of queued messages?

### Q17.4 [S] — Cache Invalidation and Data Freshness

**How would you design caching when data is owned by another service and changes asynchronously?**

- Compare TTL-based expiry, invalidation events, versioned keys, and authoritative reads.
- What happens when invalidation is lost, delayed, or reordered?
- How would correctness requirements determine whether caching is acceptable?

### Q17.5 [S] — Serialization, Payload, and Connection Costs

**How would serialization, network payloads, connection pools, and repeated remote calls affect service performance?**

- How would profiling distinguish CPU costs, allocation pressure, network latency, connection exhaustion, and downstream saturation?
- When are batching or compact payloads worthwhile, and what complexity or coupling might they introduce?
- Why should connection-pool tuning follow evidence rather than assumptions?

### Q17.6 [S] (Scenario) — Hot Tenant in an Event Stream

**Scenario:** One tenant or customer generates a disproportionate share of events for a single partition. Other partitions are underused, and processing lag grows despite additional consumers.

**Question:** How would you improve throughput while preserving required ordering and tenant fairness?

- How would you diagnose key skew, partition limits, consumer utilization, and actual processing bottlenecks?
- Would key redesign, subpartitioning, workload isolation, or dedicated processing lanes be appropriate?
- How would you handle migration, ordering, duplicate processing, and capacity validation?

### Q17.7 [S] — Infrastructure and Cognitive Cost

**How would you evaluate the total cost of a microservices architecture beyond infrastructure expenditure?**

- Consider platform engineering, on-call load, upgrades, incident diagnosis, security controls, developer cognition, and release coordination.
- Which costs should be attributed to an individual service, a shared platform, or a system-wide architectural decision?
- How would you compare these costs with measurable benefits such as delivery autonomy or workload isolation?

### Q17.8 [S] (Scenario) — Hundreds of Services, Coordinated Releases

**Scenario:** A company operates hundreds of services, but most business changes still require multiple teams to coordinate releases. Infrastructure and support costs continue rising.

**Question:** How would you identify the underlying causes and determine whether to refactor boundaries, simplify integration, or consolidate services?

- How would change-coupling data, dependency graphs, deployment history, and incident records guide the investigation?
- Which contract, database, ownership, or platform changes would address the root causes?
- How would you establish a baseline and measure whether the number of services or deployment topology needs to change?

### Q17.9 [L] (Scenario) — Platform Performance Optimization

**Scenario:** A platform has several possible bottlenecks, including an overloaded gateway, slow database queries, synchronous fan-out, queue backlog, and connection-pool exhaustion.

**Question:** How would you diagnose the dominant bottlenecks and prioritize optimization work?

- How would distributed traces, profiling, load testing, capacity models, and controlled experiments support the investigation?
- How would you separate the symptom from the root cause and avoid optimizing a noncritical path?
- Which latency, throughput, reliability, resource, and cost measures would determine success?

### Q17.10 [A] (Scenario) — Architecture Economics

**Scenario:** Leadership wants to standardize several patterns across an enterprise, but their costs and benefits vary significantly between workloads.

**Question:** How would you evaluate pattern adoption using measurable outcomes rather than popularity or assumed scalability?

- How would you compare operational cost, failure isolation, team autonomy, security, complexity, and migration risk?
- Which patterns warrant shared platform investment, and which should remain optional?
- How would you identify patterns that no longer provide enough value and plan their retirement?

---

## 18. .NET Implementations

### Q18.1 [S] (Scenario) — API Gateway or BFF with YARP

**Scenario:** A .NET platform needs a reverse-proxy-based gateway with routing, authentication integration, observability, and selective request transformation.

**Question:** How would you implement and operate the gateway using YARP, and when would another gateway technology be more appropriate?

- Which routing, destination health, configuration, authentication, authorization, rate limiting, and timeout responsibilities need explicit design?
- Which capabilities should remain in domain services rather than proxy configuration?
- How would you test routing behavior, resilience, configuration changes, and deployment failure?

### Q18.2 [S] — HTTP Client Resilience in .NET

**How can `IHttpClientFactory` and resilience handlers support reliable HTTP communication between .NET services?**

- How would you configure timeouts, retries, circuit breaking, and concurrency limits for different dependency semantics?
- Why must retry policies account for HTTP method semantics, idempotency, status codes, and end-to-end deadlines?
- How would handler lifetimes, connection reuse, and DNS changes affect long-running services?

### Q18.3 [S] (Scenario) — Background Message Consumer

**Scenario:** A .NET `BackgroundService` consumes messages and uses scoped repositories and database contexts. Under load, duplicate processing and shutdown-time errors occur.

**Question:** How would you structure the consumer's lifecycle, dependency scopes, concurrency, and acknowledgement behavior?

- How should dependency-injection scopes be created and disposed for each unit of work?
- When should a message be acknowledged, retried, abandoned, or dead-lettered?
- How would cancellation, graceful shutdown, bounded concurrency, and idempotent processing be implemented?

### Q18.4 [S] (Scenario) — Transactional Outbox with EF Core

**Scenario:** A .NET service writes business data using EF Core and publishes integration events. Occasional failures leave committed business changes without corresponding messages.

**Question:** How would you implement the Outbox pattern and operate its relay?

- How would business-state changes and Outbox records participate in the same database transaction?
- How would relay ownership, concurrent workers, retries, duplicate publication, ordering, and cleanup be handled?
- Which parts of the implementation require integration tests against the actual database and broker?

### Q18.5 [S] — OpenTelemetry Context Propagation

**How should OpenTelemetry tracing be configured to propagate context through HTTP calls and asynchronous messaging in .NET?**

- How do instrumentation, activity context, trace propagation, producer/consumer relationships, and baggage differ?
- How would you correlate messages processed in a later execution context without relying on in-memory request state?
- How would sampling, sensitive data, and high-cardinality attributes affect observability design?

### Q18.6 [S] — Health Checks and Orchestration

**How would you implement liveness, readiness, and dependency checks for an ASP.NET Core service?**

- How should the health endpoint reflect startup, shutdown, draining, and temporary dependency failure?
- Why might including every dependency in a liveness check trigger destructive restart loops?
- How would you ensure health endpoints do not expose sensitive information?

### Q18.7 [S] — Problem Details and Error Contracts

**How should ASP.NET Core `ProblemDetails` support consistent API error handling across microservices?**

- What should a public error contract reveal about the failure, and what should it avoid exposing?
- How would error codes, validation details, trace identifiers, and retryability be represented consistently?
- How should gateways preserve useful error semantics while avoiding leakage of internal exception details?

### Q18.8 [S] — Messaging Frameworks vs. Direct Consumers

**When should a .NET team use a messaging framework instead of implementing consumers and publishers directly?**

- How do framework support for retries, Outbox/Inbox integration, delayed delivery, workflow orchestration, and diagnostics affect the decision?
- What lock-in, abstraction, upgrade, and debugging costs must be considered?
- Which guarantees must still be validated rather than assumed because a framework is used?

### Q18.9 [S] — Cancellation and Deadline Propagation

**How should cancellation tokens and timeout budgets propagate through ASP.NET Core endpoints, database operations, HTTP clients, and message handlers?**

- How would you distinguish cancellation by the caller from a timeout or a failure that occurred after an operation committed?
- Why should cancellation not be treated as proof that a remote side effect did not happen?
- How would you test that cancelled work releases resources and preserves business consistency?

### Q18.10 [L] (Scenario) — Standardizing .NET Microservices

**Scenario:** A platform has many .NET services with different HTTP client policies, health endpoints, messaging implementations, error contracts, and tracing conventions.

**Question:** How would you define a maintainable baseline for .NET service implementation?

- Which capabilities belong in reusable libraries, templates, platform configuration, or independent services?
- How would you version and adopt the baseline without tightly coupling every application to one release schedule?
- How would you measure reliability, usability, upgrade burden, and actual adoption value?

---
## 19. Pattern Selection & Architecture-Style Decisions

### Q19.1 [S] — Local Transaction vs. Saga

**When should a business operation remain within one local transaction, and when does it justify a Saga?**

- Which invariants could be protected more simply by maintaining one ownership and transaction boundary?
- How do distributed ownership, long-running processing, compensation, and availability influence the decision?

### Q19.2 [S] — Choreography vs. Orchestration

**What criteria should determine whether a workflow uses choreography, orchestration, or a combination of both?**

- Compare workflow visibility, coupling, decision ownership, branching, recovery, and operational complexity.
- Under what conditions would changing the workflow pattern solve a problem that cannot be adequately addressed by better instrumentation alone?

### Q19.3 [S] — Synchronous API vs. Messaging vs. Batch vs. CDC

**How would you choose between synchronous request-response, asynchronous messaging, retained event streams, batch transfer, and CDC for a particular interaction?**

- How do response-time requirements, data volume, ordering, freshness, replay, and consumer independence affect the choice?
- What security, operational, and data-ownership constraints could disqualify an otherwise attractive option?

### Q19.4 [S] — Event Notification vs. Event-Carried State Transfer

**How would you choose between publishing a notification and publishing an event containing the state consumers need?**

- How do payload size, producer availability, query fan-out, privacy, schema stability, and consumer autonomy influence the design?
- What evidence would show that a more detailed event contract has become unnecessarily broad or tightly coupled to its consumers?

### Q19.5 [S] — API Composition vs. Read Models vs. Analytical Stores

**How would you choose between API Composition, materialized views, CQRS projections, Event Sourcing, and analytical data platforms for different read requirements?**

- Which requirements concern live operational data, historical reconstruction, low-latency queries, or cross-domain analysis?
- How do consistency, freshness, data ownership, replay, and rebuildability affect the decision?
- Why should CQRS and Event Sourcing be considered separately rather than as a mandatory pair?

### Q19.6 [S] — Automatic Compensation vs. Manual Reconciliation

**When should a distributed workflow compensate automatically, retry forward, or require human reconciliation?**

- How do reversibility, business impact, uncertainty about external outcomes, and regulatory obligations affect the decision?
- Which operations cannot be safely repeated or reversed automatically?
- What evidence and controls should govern manual recovery?

### Q19.7 [S] — Modular Monolith vs. Microservices

**When would you choose a modular monolith rather than microservices for a new or evolving platform?**

- Compare independent deployment, scaling, team ownership, fault isolation, distributed coordination, and operational maturity.
- What evidence would justify extracting a module later?
- How would you avoid introducing distributed boundaries before business and ownership boundaries are understood?

### Q19.8 [S] — Cell-Based Architecture

**When is cell-based architecture justified instead of scaling a shared deployment or introducing ordinary tenant-level limits?**

- How do blast-radius requirements, tenant distribution, failure isolation, operational cost, and data partitioning affect the choice?
- Which shared services could still compromise cell-level independence?
- How would you determine whether stronger isolation produces enough benefit to justify state movement and routing complexity?

### Q19.9 [L] (Scenario) — Architecture Decision Records

**Scenario:** Senior engineers disagree about a proposed architecture involving synchronous APIs, events, CQRS, and a workflow framework. Each proposal claims better scalability and maintainability.

**Question:** How would you structure a decision process that produces a defensible, revisitable architecture choice?

- How would you define the problem, constraints, alternatives, assumptions, and measurable success criteria?
- Which parts could be tested through a representative workload or limited proof of concept?
- How would an architecture decision record document consequences, rejected alternatives, and conditions that would trigger reassessment?

### Q19.10 [A] (Scenario) — Selecting an Architecture Style

**Scenario:** An enterprise is deciding whether a new platform should adopt microservices from inception. It has uncertain domain boundaries, a small initial team, substantial regulatory requirements, and anticipated but unproven scaling needs.

**Question:** How would you make the architecture-style decision and define an adoption strategy?

- What evidence is needed regarding independent delivery, scaling, fault isolation, operational capabilities, and domain stability?
- Which simpler alternatives should be evaluated, and what conditions would justify evolving toward microservices?
- How would you minimize irreversible commitments and measure whether the chosen style delivers the expected outcomes?

---

## 20. Enterprise Architecture, Governance & Outcomes

### Q20.1 [S] — Business Capabilities, Teams, and Conway's Law

**How should business capabilities, domain boundaries, team ownership, and Conway's Law influence enterprise service architecture?**

- How can organizational structure reinforce or undermine independently owned services?
- When should team boundaries change to support a better architecture, and when is changing the architecture more practical?
- How would you identify and manage dependencies that cross ownership boundaries?

### Q20.2 [S] — Integration and Contract Governance

**How would you establish standards for synchronous APIs, asynchronous events, partner integrations, and schema evolution?**

- Which standards should be mandatory for security, compatibility, ownership, and observability?
- How would you support different integration requirements without prescribing one transport or contract style for every use case?
- How would compatibility checks, reference implementations, and contract testing support adoption?

### Q20.3 [S] — Architecture Decision Records and Reference Implementations

**How should architecture decision records, reference implementations, and reusable platform capabilities support consistent engineering decisions?**

- How would you distinguish a documented decision from an executable reference implementation?
- How would you version, test, maintain, and retire shared implementations?
- How would you prevent examples and defaults from becoming mandatory frameworks that no longer fit their original context?

### Q20.4 [S] — Guardrails and Exception Ownership

**How would you distinguish architecture guardrails from recommendations, and who should own exceptions?**

- Which security, regulatory, and reliability controls warrant automated enforcement?
- Which design choices should remain with domain teams?
- How should an exception document its rationale, accountable owner, compensating controls, and reassessment date?

### Q20.5 [S] — Measuring Team Autonomy and Delivery Outcomes

**How would you measure whether an architecture actually improves team autonomy and delivery effectiveness?**

- How would you interpret deployment frequency, lead time, change failure rate, recovery time, and dependency coordination together?
- What evidence shows that teams can deliver valuable changes independently rather than simply deploying more frequently?
- How would you prevent the metrics from encouraging risky releases or superficial decentralization?

### Q20.6 [S] (Scenario) — One Mandatory Workflow Framework

**Scenario:** A platform team proposes a single mandatory Saga framework for every business workflow, including simple operations, long-running processes, and workflows that need specialized recovery.

**Question:** How would you decide what the platform should standardize and where exceptions should be permitted?

- Which baseline capabilities provide sufficient value across workflows?
- Which complexity, recovery, compliance, or integration requirements could justify a different implementation?
- How would you govern exceptions without allowing inconsistent reliability and security practices to proliferate?

### Q20.7 [L] (Scenario) — Enterprise Boundary and Dependency Map

**Scenario:** An enterprise contains legacy applications, microservices, shared databases, platform services, and partner integrations. Nobody has a reliable picture of dependencies or ownership.

**Question:** How would you build an actionable architecture map and use it to guide investment?

- How would you map business capabilities, teams, authoritative data, synchronous dependencies, events, and shared failure domains?
- How would you identify high-risk coupling and prioritize boundary changes?
- How would you keep the map current through architecture metadata, automated discovery, and team accountability?

### Q20.8 [L] (Scenario) — Cross-Platform Reliability

**Scenario:** Services have inconsistent timeout budgets, retry policies, overload controls, recovery procedures, and incident ownership. A failure in one shared dependency causes multiple business capabilities to degrade.

**Question:** How would you create a platform-wide reliability strategy?

- Which requirements should be standardized, and which must be tuned to business semantics and workload characteristics?
- How would you design dependency ownership, failure containment, incident response, capacity management, and recovery testing?
- How would you assess reliability improvements using user impact, recovery time, error budgets, and operational cost?

### Q20.9 [L] (Scenario) — Enterprise Security and Data Governance

**Scenario:** Different teams implement identity, authorization, tenant isolation, event access, audit trails, and retention differently across the same enterprise.

**Question:** How would you design a governance model that makes secure and compliant behavior the default?

- Which controls belong in the platform, and which must be implemented by services that understand domain-level authorization?
- How would you manage auditability, data classification, retention, deletion, and regulatory exceptions?
- How would security testing and evidence collection demonstrate that controls are effective at runtime?

### Q20.10 [L] (Scenario) — Modernization Governance

**Scenario:** Several teams are modernizing legacy systems at different speeds. Some services are fully extracted, some share transitional databases, and others depend on temporary compatibility layers.

**Question:** How would you govern modernization so that transitional architecture does not become permanent accidental complexity?

- How would each migration phase define ownership, rollback constraints, compatibility, and exit criteria?
- How would you track unresolved transitional dependencies and decide when to retire old paths?
- Which architecture outcomes would justify continued investment or a change in direction?

### Q20.11 [L] — Evidence-Based Pattern Governance

**How would you determine whether an enterprise pattern standard remains useful as technologies, workloads, and business requirements evolve?**

- What evidence should trigger a review: incidents, implementation cost, exceptions, adoption friction, or declining benefit?
- How would you retire or replace a standard without forcing unnecessary migrations?
- How would you communicate the rationale and transition path to affected teams?

### Q20.12 [A] (Scenario) — Enterprise Architecture Outcomes

**Scenario:** Leadership expects the architecture program to improve delivery speed, resilience, security, and cost, but teams report that platform requirements and additional infrastructure are slowing them down.

**Question:** How would you assess the program and make decisions about the next stage of investment?

- How would you establish measurable baselines and distinguish architecture outcomes from unrelated changes in staffing, workload, or business demand?
- How would you assess team autonomy, reliability, security exposure, operational effort, and total cost together?
- How would you decide which patterns to expand, simplify, replace, or discontinue?

---

## 21. Code Reading & Debugging

For each snippet, ask the candidate to explain the behavior, identify concrete risks, recommend a correction, and describe how they would test the change. Assume that referenced dependencies exist unless a missing dependency or contract is itself part of the problem. Snippets are focused examples rather than complete application files.

### Q21.1 [S] (Code) — Database and Event Dual Write

**The following handler saves an order and publishes an integration event. What failure window exists, and how would you redesign it?**

```csharp
public async Task Handle(
    PlaceOrderCommand command,
    CancellationToken cancellationToken)
{
    var order = new Order(command.Items);

    _dbContext.Orders.Add(order);

    await _dbContext.SaveChangesAsync(cancellationToken);

    await _eventPublisher.PublishAsync(
        new OrderPlacedIntegrationEvent(order.Id),
        cancellationToken);
}
```

- What happens if publication fails after the database commit?
- How would an Outbox make the order change and publication intent atomic?
- How would the relay and consumers handle a crash after the broker accepts a message?

### Q21.2 [S] (Code) — Non-Idempotent Consumer

**The following consumer processes a payment notification. What happens when a message is redelivered, and what protections are required?**

```csharp
public async Task Handle(
    PaymentReceivedEvent message,
    CancellationToken cancellationToken)
{
    var order = await _repository.GetByIdAsync(
        message.OrderId,
        cancellationToken);

    order.MarkAsPaid();

    await _repository.SaveAsync(order, cancellationToken);
}
```

- Is repeating the state transition always harmful, or does the answer depend on the domain operation?
- How would an Inbox or durable message-deduplication mechanism protect processing?
- How would the design avoid applying an unrelated or duplicate payment to the same order?

### Q21.3 [S] (Code) — Concurrent Outbox Publishers

**What failure and concurrency problems can arise in this Outbox publisher, and how would you address them?**

```csharp
public async Task PublishOutboxAsync(
    CancellationToken cancellationToken)
{
    var messages = await _db.Outbox
        .Where(message => !message.Published)
        .ToListAsync(cancellationToken);

    foreach (var message in messages)
    {
        await _broker.PublishAsync(
            message,
            cancellationToken);

        message.Published = true;

        await _db.SaveChangesAsync(cancellationToken);
    }
}
```

- What happens if the process crashes after publication but before saving the published flag?
- What happens if two relay instances select the same messages?
- How would atomic claiming, leasing or locking, batching, stable message IDs, and idempotent consumers improve the design?

### Q21.4 [S] (Code) — Excessive Synchronous Fan-Out

**The following endpoint calls four services sequentially. What are the latency, availability, and resource implications, and how would you redesign it?**

```csharp
var customer = await _customerService.GetAsync(
    id, cancellationToken);

var orders = await _orderService.GetAsync(
    id, cancellationToken);

var payments = await _paymentService.GetAsync(
    id, cancellationToken);

var shipments = await _shipmentService.GetAsync(
    id, cancellationToken);
```

- Which calls can safely execute in parallel, and which have data dependencies?
- How would deadlines, bounded concurrency, partial results, and cancellation affect the design?
- When would a materialized view or changed service boundary be preferable to more sophisticated live aggregation?

### Q21.5 [S] (Code) — Unbounded Retry Semantics

**What is wrong or incomplete about this retry policy, and how would you make the behavior safe for a production dependency?**

```csharp
for (var attempt = 0; attempt < 5; attempt++)
{
    try
    {
        await _client.GetAsync(url, cancellationToken);
        break;
    }
    catch
    {
        await Task.Delay(
            TimeSpan.FromSeconds(1),
            cancellationToken);
    }
}
```

- Which exception and response types are retryable, and what happens when all attempts fail?
- How would exponential backoff, jitter, an end-to-end deadline, and cancellation change the implementation?
- How could caller retries and infrastructure-level retries multiply the total attempt count?

### Q21.6 [S] (Code) — Incomplete Circuit Breaker

**Why is this conditional insufficient to implement a robust Circuit Breaker?**

```csharp
if (_failureCount > 5)
{
    throw new CircuitBreakerOpenException();
}
```

- What state, time window, failure classification, and state-transition logic are missing?
- How should the implementation control half-open probes and concurrent requests?
- Which established library or framework capabilities would you prefer over implementing the state machine from scratch, and why?

### Q21.7 [S] (Code) — Aggregation Without Resilience

**The following endpoint returns an order with its customer and payment data. What should change if one dependency is slow or unavailable?**

```csharp
public async Task<OrderView> GetOrderAsync(
    Guid id,
    CancellationToken cancellationToken)
{
    var order = await _orderService.GetAsync(
        id, cancellationToken);

    var customer = await _customerService.GetAsync(
        order.CustomerId, cancellationToken);

    var payments = await _paymentService.GetAsync(
        id, cancellationToken);

    return new OrderView(order, customer, payments);
}
```

- How would you distinguish required data from optional data and avoid holding the request open unnecessarily?
- Where should independent calls run concurrently, and how should each respect the overall timeout budget?
- When would partial responses be misleading, and when would a precomputed read model be more appropriate?

### Q21.8 [S] (Code) — Fragile Distributed Workflow

**What is missing from this sequence of distributed business operations if later steps can fail?**

```csharp
public async Task Handle(
    PlaceOrderCommand command,
    CancellationToken cancellationToken)
{
    await _orderService.CreateAsync(
        command, cancellationToken);

    await _inventoryService.ReserveAsync(
        command, cancellationToken);

    await _paymentService.ChargeAsync(
        command, cancellationToken);

    await _shippingService.CreateAsync(
        command, cancellationToken);
}
```

- What partial states can remain if any call fails or times out after committing its effect?
- How would durable workflow state, a Saga, idempotent steps, and compensations improve recovery?
- How would the design distinguish a failed operation from an operation whose outcome is unknown?

### Q21.9 [S] (Code) — Unstable Integration Event Contract

**What coupling risks does this event contract introduce, and how would you redesign it?**

```csharp
public sealed class OrderPlacedIntegrationEvent
{
    public Order Order { get; set; } = default!;

    public List<OrderLine> Lines { get; set; } = [];
}
```

- Why can publishing domain entities expose internal invariants, navigation properties, and implementation changes?
- What minimal business facts should the integration contract communicate?
- How would schema versioning, compatibility testing, and data minimization affect the replacement contract?

### Q21.10 [S] (Code) — Cross-Service Database Join

**Assume `Orders` and `Customers` belong to independently owned services. What boundary problem does this query introduce, and what alternatives would you evaluate?**

```csharp
var results = await _dbContext.Orders
    .Join(
        _dbContext.Customers,
        order => order.CustomerId,
        customer => customer.Id,
        (order, customer) => new { order, customer })
    .ToListAsync(cancellationToken);
```

- Why does direct table access couple data ownership and schema changes?
- When would API Composition, replicated data, a materialized view, or an analytical store be appropriate?
- What changes if the two tables are merely modules in one deliberately designed monolith rather than separate service-owned stores?

### Q21.11 [S] (Code) — Tenant Isolation in Message Processing

**Assume a message contains both an order ID and a tenant ID. What security problem exists in this consumer, and how would you fix it?**

```csharp
public async Task Handle(
    OrderPlacedEvent message,
    CancellationToken cancellationToken)
{
    var order = await _db.Orders.FindAsync(
        [message.OrderId],
        cancellationToken);

    order!.Status = OrderStatus.Confirmed;

    await _db.SaveChangesAsync(cancellationToken);
}
```

- Why is the presence of a tenant ID in a message not sufficient to prove authorization?
- How should the consumer verify tenant ownership and enforce tenant-scoped data access?
- Which database controls, authorization checks, message validation, and tests would provide defense in depth?

### Q21.12 [S] (Code) — Consumer Loop Without Bounded Processing

**What operational risks does this consumer loop introduce, and how would you make its execution safe under overload and shutdown?**

```csharp
public async Task ConsumeAsync(
    CancellationToken cancellationToken)
{
    while (true)
    {
        var message = await _queue.ReceiveAsync(
            cancellationToken);

        await _processor.ProcessAsync(
            message,
            cancellationToken);
    }
}
```

- How should cancellation, bounded concurrency, queue prefetch, and graceful shutdown be handled?
- When should a message be acknowledged, retried, or dead-lettered?
- How would you prevent a failing or slow message from exhausting worker capacity or blocking unrelated work?

### Q21.13 [S] (Code) — Insufficient DLQ Handling

**What additional security and operational responsibilities are missing from this poison-message handler?**

```csharp
public async Task HandlePoisonMessage(
    Message message,
    CancellationToken cancellationToken)
{
    await _dlq.SendAsync(
        message,
        cancellationToken);
}
```

- How should the system preserve failure reason, attempt history, message identity, and trace context?
- How would access control, encryption, sensitive-payload handling, retention, and audit be enforced?
- How should the original message's acknowledgement or disposition relate to successful DLQ publication?

### Q21.14 [S] (Code) — Projection Correctness

**What can cause this read-model handler to lose updates or become inconsistent, and how would you make projection processing reliable?**

```csharp
public async Task Handle(
    OrderUpdatedEvent message,
    CancellationToken cancellationToken)
{
    var projection = await _readDb.Orders.FindAsync(
        [message.OrderId],
        cancellationToken);

    projection!.Status = message.Status;

    await _readDb.SaveChangesAsync(cancellationToken);
}
```

- What happens if the projection is missing, the event is duplicated, or an older event arrives after a newer one?
- How could event versions, sequence numbers, idempotency, and conditional updates prevent stale overwrites?
- How would reconciliation or projection rebuilding detect and repair missing events?

### Q21.15 [S] (Code) — Incomplete Distributed Diagnostics

**What context is missing from this handler's logs and outgoing message, and how would you improve traceability?**

```csharp
public async Task Handle(
    OrderPlacedEvent message,
    CancellationToken cancellationToken)
{
    _logger.LogInformation(
        "Processing order {OrderId}",
        message.OrderId);

    await _eventPublisher.PublishAsync(
        new InventoryReservedEvent(message.OrderId),
        cancellationToken);
}
```

- How should trace context, message identity, correlation, and causation be propagated?
- Which properties belong in structured logs or traces, and which should not be recorded because they are sensitive?
- How would the design support investigation when the consumer runs after the original HTTP request has ended?

### Q21.16 [S] (Code) — Unsafe Mesh Retry Configuration

**What must be established before enabling this generic Service Mesh retry policy for a service?**

```yaml
retries:
  attempts: 3
  perTryTimeout: 2s
```

- How do retry semantics differ for idempotent reads and non-idempotent business operations?
- How should retryable conditions, overall deadlines, backoff, request budgets, and cancellation be configured in the actual mesh implementation?
- How would you prevent the mesh from duplicating work already governed by application-level retry or workflow logic?

---

## 22. Scenario-Based Interviews

These scenarios are intended for 20–40 minute discussions. Evaluate the candidate's ability to clarify constraints, diagnose problems, compare alternatives, identify failure modes, and justify a decision. Strong answers should explain what evidence would change their recommendation rather than simply naming patterns.

### Q22.1 [S] (Scenario) — Choosing an Initial Architecture

**Scenario:** A new business platform is expected to grow significantly, but its domain boundaries, workload profile, and team structure are still evolving. The organization proposes starting with microservices, CQRS, Event Sourcing, and an event broker to avoid future redesign.

**Question:** How would you challenge or validate the proposal and select an appropriate initial architecture?

- Which business requirements justify independent deployment, scaling, fault isolation, or historical reconstruction?
- How would you compare a modular monolith with a deliberately limited set of initial services?
- What evidence would justify introducing additional patterns, and which architectural commitments should remain reversible?

### Q22.2 [S] (Scenario) — Diagnosing Architectural Coupling

**Scenario:** A company has many deployed services, but business changes routinely require coordinated pull requests, shared schema updates, and simultaneous releases. Teams report that the architecture increases rather than reduces delivery friction.

**Question:** How would you determine whether the primary problem lies in service boundaries, data ownership, integration contracts, team structure, or deployment practices?

- What evidence would you collect from change history, dependency graphs, release records, and production traces?
- How would you distinguish necessary business coordination from accidental technical coupling?
- Which changes would you prioritize, and how would you measure improvement in independent delivery?

### Q22.3 [L] (Scenario) — Modernization with Competing Constraints

**Scenario:** A legacy platform must support weekly feature delivery while being decomposed into independently deployable services. It has shared tables, undocumented dependencies, and a limited capacity for migration work. A failed migration could interrupt business-critical operations.

**Question:** Develop an incremental modernization strategy with explicit migration and rollback boundaries.

- How would you identify and validate business capabilities for extraction?
- How would the Strangler Fig pattern, Anti-Corruption Layers, contract changes, and data ownership transitions fit together?
- What conditions must be satisfied before cutover, and what would make rollback unsafe?
- How would you prioritize modernization work against feature delivery and demonstrate measurable progress?

### Q22.4 [S] (Scenario) — Evolving Event Contracts Safely

**Scenario:** A team introduces a new event schema and deploys a producer canary. Some consumers fail while others continue operating. Older events remain in the broker, and one consumer uses replay to rebuild its state.

**Question:** How would you investigate the incompatibility and design a safe contract-evolution and deployment strategy?

- How would you determine whether the failure comes from schema incompatibility, assumptions in consumer code, or differences between new and historical events?
- How would compatibility checks, staged producer and consumer deployments, schema versioning, and replay testing interact?
- What rollback, observability, and contract-ownership practices would prevent the same class of incident?

### Q22.5 [L] (Scenario) — Conflicting Writes Across Regions

**Scenario:** An active-active, multi-region platform accepts concurrent updates to the same business entity in different regions. Replication is delayed, and conflicting values can overwrite one another. The business requires both low-latency regional operations and correct enforcement of key invariants.

**Question:** How would you design write ownership, consistency, conflict handling, and regional failure recovery?

- Which invariants require serialization or a single authoritative decision point, and which tolerate concurrent or eventually consistent updates?
- How would you compare single-writer ownership, deterministic conflict resolution, mergeable data structures, and application-level reconciliation?
- How would failover, replication lag, duplicate commands, and recovery after a network partition affect correctness?
- How would you test the design under realistic multi-region failures?

### Q22.6 [S] (Scenario) — Cross-Tenant Data Exposure

**Scenario:** An asynchronous consumer updates a tenant's records using an identifier from a message. A defect in tenant filtering allows data belonging to another tenant to be modified. Investigation reveals that the gateway validates users, but internal messages and background workers rely on application conventions.

**Question:** How would you contain the incident and redesign tenant isolation across synchronous and asynchronous processing?

- How would you investigate the scope of exposure, preserve audit evidence, and prevent further unauthorized operations?
- Which message validation, workload identity, authorization, tenant-scoped repository, and database controls should be added?
- How would you verify that cached data, retries, replay, administrative tools, and recovery procedures respect tenant boundaries?
- Which regression tests and operational controls would demonstrate that the vulnerability is resolved?

### Q22.7 [S] (Scenario) — Cascading Failure Across Shared Dependencies

**Scenario:** Several critical services depend on a shared downstream capability. During peak traffic, its latency rises; clients retry, request queues grow, and otherwise healthy services begin failing. Recovery takes longer than the original outage.

**Question:** How would you diagnose the cascade and redesign the failure boundaries?

- How would you reconstruct the sequence using traces, latency distributions, resource saturation, retry counts, and queue age?
- How would timeout budgets, retry ownership, circuit breakers, bulkheads, and admission control interact?
- When would caching, asynchronous processing, reduced fan-out, or cell isolation provide a more fundamental improvement?
- What failure-injection tests and service-level objectives would validate the new design?

### Q22.8 [L] (Scenario) — Evaluating Service Mesh Adoption

**Scenario:** A platform team proposes a Service Mesh to standardize secure communication, telemetry, and resilience. Some services would benefit from centralized traffic controls, while others have simple communication requirements. Early measurements show additional latency, memory consumption, and operational complexity.

**Question:** How would you determine whether to adopt the mesh broadly, selectively, or not at all?

- Which requirements cannot be met adequately by existing gateway, application, and platform capabilities?
- How would you measure the incremental security and operational benefits against resource overhead and troubleshooting complexity?
- How would you assign responsibility for retries, timeouts, authentication, telemetry, and traffic policy?
- What adoption criteria and exit conditions would justify retaining or removing the mesh?

### Q22.9 [L] (Scenario) — Operational and Analytical Data Architecture

**Scenario:** Different business units need operational dashboards, cross-domain reporting, audit history, and analytical workloads. Data is owned by individual services, freshness requirements differ, and regulatory obligations govern access, retention, and deletion.

**Question:** How would you design the cross-service data architecture while preserving clear ownership?

- How would you divide responsibility between operational APIs, projections, CDC pipelines, event streams, and analytical stores?
- How would you handle reconciliation, data lineage, retention, deletion propagation, and access control?
- Which consistency guarantees are necessary for each workload?
- How would you prevent replicated data from becoming an undocumented alternative source of truth?

### Q22.10 [L] (Scenario) — Long-Running Business Process and Recovery

**Scenario:** A multi-day onboarding process combines external verification, payment, document review, and human approval. Participants fail independently, external outcomes can be uncertain, and operators currently recover incomplete cases through direct database updates.

**Question:** How would you design the workflow so that it can pause, resume, recover, and remain auditable?

- How would you model durable workflow state, timers, expected transitions, and participant ownership?
- When should the process retry forward, compensate, wait for reconciliation, or escalate to a human operator?
- How would idempotency, late responses, concurrency control, and duplicate events affect recovery?
- What operator tools, audit records, alerts, and consistency checks would be required for safe production operation?

### Q22.11 [A] (Scenario) — Patterns Increasing Cost Without Clear Value

**Scenario:** A company has introduced many patterns and shared frameworks across its microservices. Infrastructure costs are rising, upgrades are difficult, and ordinary CRUD changes require extensive abstractions. Teams disagree about whether the platform needs more standardization or architectural simplification.

**Question:** How would you decide which patterns and shared capabilities to retain, simplify, replace, or retire?

- How would you quantify infrastructure cost, implementation complexity, operational burden, upgrade friction, and delivery autonomy?
- Which evidence would distinguish an expensive but necessary capability from complexity introduced without a demonstrated benefit?
- How would you run controlled simplification experiments and manage migration risk?
- How would you establish a feedback mechanism so standards evolve based on measured outcomes?

### Q22.12 [A] (Scenario) — Enterprise Platform Enablement and Governance

**Scenario:** An enterprise has dozens of teams, legacy applications, multiple technology stacks, regulatory requirements, and uneven platform maturity. Leadership wants consistent architecture, but teams are concerned about mandatory frameworks, slow approvals, and reduced autonomy.

**Question:** Design a platform enablement and architecture-governance model that improves outcomes without centralizing every engineering decision.

- Which capabilities should the platform provide as self-service services, libraries, templates, reference implementations, or automated guardrails?
- Which requirements should be non-negotiable, and how should architecture exceptions be justified, approved, and reviewed?
- How would you accommodate legacy constraints, regulated applications, different workload profiles, and teams that cannot adopt standards simultaneously?
- Which measures would demonstrate value across delivery lead time, independent releases, security, reliability, adoption effort, and total cost?
- How would you evolve the platform based on evidence and retire capabilities that no longer provide sufficient benefit?
