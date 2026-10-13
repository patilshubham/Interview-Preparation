# Microservices — Interview Question Bank

**Purpose:** A curated interview bank covering distributed-system fundamentals, microservice boundaries, communication, data ownership, consistency, resilience, security, observability, deployment, operational ownership, platform engineering, and architecture governance. It is intended for software engineers, senior engineers, technical leads, and software architects.

**How to use:** Difficulty markers indicate expected depth: [J] Junior · [M] Mid-level · [S] Senior · [L] Lead · [A] Architect. Scenario questions test application and engineering judgment; code questions test diagnosis and code review. Use the discussion bullets as optional probes, not as a checklist that every candidate must exhaust. The bank concentrates on microservices architecture; language-specific .NET, DDD, OAuth, messaging, and observability details can be studied alongside their dedicated banks.

## Table of Contents

1. [Distributed-System Fundamentals](#1-distributed-system-fundamentals)
2. [Choosing an Architecture](#2-choosing-an-architecture)
3. [Service Boundaries, Ownership, and Decomposition](#3-service-boundaries-ownership-and-decomposition)
4. [Communication and API Design](#4-communication-and-api-design)
5. [Data Ownership and Read Architecture](#5-data-ownership-and-read-architecture)
6. [Consistency, Workflows, and Distributed Transactions](#6-consistency-workflows-and-distributed-transactions)
7. [Messaging and Delivery Semantics](#7-messaging-and-delivery-semantics)
8. [Resilience and Cascading-Failure Prevention](#8-resilience-and-cascading-failure-prevention)
9. [Service Discovery, Networking, and Traffic Management](#9-service-discovery-networking-and-traffic-management)
10. [API and Event Evolution](#10-api-and-event-evolution)
11. [Security Architecture](#11-security-architecture)
12. [Observability](#12-observability)
13. [Testing Strategy](#13-testing-strategy)
14. [Deployment and Container Orchestration](#14-deployment-and-container-orchestration)
15. [Performance and Scalability](#15-performance-and-scalability)
16. [Production Troubleshooting](#16-production-troubleshooting)
17. [Reliability Engineering and Operational Ownership](#17-reliability-engineering-and-operational-ownership)
18. [Platform Engineering and Enterprise Governance](#18-platform-engineering-and-enterprise-governance)
19. [Migration and Evolutionary Architecture](#19-migration-and-evolutionary-architecture)
20. [.NET and ASP.NET Core Production Concerns](#20-net-and-aspnet-core-production-concerns)
21. [Cost and Complexity Management](#21-cost-and-complexity-management)
22. [Code Reading and Debugging](#22-code-reading-and-debugging)
23. [Scenario-Based Interviews](#23-scenario-based-interviews)

---

## 1. Distributed-System Fundamentals

### Q1.1 [J] — Distributed Systems

**What is a distributed system, and how does it differ from a single-process application?**

- What changes when components communicate over a network rather than through in-process calls?
- Discuss latency, partial failure, independent deployment, and state coordination.

### Q1.2 [J] — Network Latency and Failure

**Why can a remote call fail or become slow even when both services are running?**

- Distinguish DNS, connection establishment, network, server processing, and response-transfer delays.
- Explain why a timeout does not prove that the remote operation failed to complete.

### Q1.3 [M] — Partial Failure

**What is partial failure, and how should a system behave when one dependency fails while the rest remain healthy?**

- Use a concrete example involving a checkout, payment, inventory, or notification service.
- Discuss timeouts, degraded functionality, retries, and whether a request should fail fast or continue.

### Q1.4 [M] — Concurrency and Ordering

**What makes concurrency and ordering difficult across services compared with concurrency within one process?**

- Consider simultaneous commands, delayed messages, retries, and clocks that are not perfectly synchronized.
- Explain why timestamps alone may not establish a reliable global order.

### Q1.5 [S] — Fallacies of Distributed Computing

**Which assumptions about networks and remote systems are unsafe, and how have you seen one affect production?**

- Discuss assumptions such as reliable networks, zero latency, unlimited bandwidth, and a single administrator.
- Ask the candidate to connect one assumption to a design or operational mitigation.

### Q1.6 [L] (Scenario) — Preparing a Team for Distributed Complexity

**Scenario:** A team experienced with a single application is preparing to split it into independently deployed services.

**Question:** What concepts and engineering practices would you introduce first, and how would you sequence adoption?

- Which risks can be reduced through design and which require operational readiness?
- What would you teach through exercises or failure simulations rather than documentation alone?

---

## 2. Choosing an Architecture

### Q2.1 [J] — Monolith and Modular Monolith

**What is the difference between a monolith, a modular monolith, and a microservices architecture?**

- Distinguish deployment topology from internal modularity and dependency direction.
- Explain why a monolith can have strong module boundaries and a microservices system can still be tightly coupled.

### Q2.2 [M] — Microservice Benefits

**What problems can microservices solve, and under what conditions are those benefits likely to materialize?**

- Consider independent releases, targeted scaling, fault isolation, and team autonomy.
- Identify the organizational, domain, and platform capabilities required to realize those benefits.

### Q2.3 [M] — Microservice Costs

**What recurring costs does a microservices architecture introduce that may be hidden in a monolith?**

- Consider network calls, data duplication, distributed troubleshooting, platform operations, and integration testing.
- Explain why service count alone is a poor measure of architectural quality.

### Q2.4 [S] — SOA and Microservices

**How does service-oriented architecture compare with microservices, and when might a broader enterprise SOA approach be appropriate?**

- Discuss service granularity, integration infrastructure, governance, autonomy, and legacy interoperability without assuming every SOA implementation uses an ESB.
- Identify the actual constraints that should drive the choice.

### Q2.5 [S] (Scenario) — Over-Decomposition

**Scenario:** A team proposes splitting a straightforward CRUD application into 30 services, citing scalability and modern architecture as the main reasons.

**Question:** What evidence would you require before approving the proposal, and what alternative would you recommend if the evidence is weak?

- Examine distinct scaling profiles, independent change rates, domain boundaries, team structure, and operational readiness.
- What measurable outcome would justify extraction, and how would you reverse or revise the decision if it underperformed?

### Q2.6 [S] — Architecture Decision Records

**How would you document and revisit a decision to use a modular monolith or microservices?**

- Include context, constraints, alternatives, expected benefits, risks, and measurable validation criteria.
- Explain what evidence or changed conditions would trigger reconsideration.

### Q2.7 [L] (Scenario) — Architecture Choice Across Teams

**Scenario:** Several product teams request microservices, but their domains, delivery needs, and operational maturity differ.

**Question:** How would you evaluate the proposals consistently without imposing one architecture on every team?

- Define a small set of decision criteria and non-negotiable constraints.
- Explain how you would make exceptions explicit and review whether the expected benefits were achieved.

### Q2.8 [A] — Architecture Portfolio

**How would you manage an enterprise portfolio containing modular monoliths, microservices, and legacy systems at the same time?**

- Discuss interoperability, lifecycle management, strategic capabilities, and avoiding migration for its own sake.
- What evidence would prompt investment, consolidation, or retirement?

---

## 3. Service Boundaries, Ownership, and Decomposition

### Q3.1 [J] — Business Capability

**What is a business capability, and how can it help identify a potential service boundary?**

- Give an example and distinguish a capability from a database table, entity, or technical layer.

### Q3.2 [M] — Bounded Context and Cohesion

**How do bounded contexts, high cohesion, and loose coupling inform service decomposition?**

- Explain why the same business term may mean different things in different contexts.
- Discuss how language, invariants, workflows, and change patterns help validate a boundary.

### Q3.3 [S] — Transactional and Temporal Coupling

**How would you recognize transactional, temporal, deployment, and data coupling between services?**

- Which kinds of coupling are acceptable, and which indicate that a boundary may be wrong?
- Why is frequent synchronous communication not, by itself, sufficient evidence that two services should merge?

### Q3.4 [S] — Service-per-Entity Anti-Pattern

**Why are service-per-table and service-per-entity designs often problematic, and how would you redesign one?**

- Consider business ownership, invariant enforcement, chatty APIs, and cross-service workflows.
- Describe the evidence you would use to decide whether to merge services or alter their interaction.

### Q3.5 [S] — Shared Domain Libraries

**When does a shared library create harmful coupling between services, and when is reuse appropriate?**

- Distinguish stable technical libraries from shared mutable domain models that force coordinated changes.
- Discuss versioning, compatibility, and the cost of duplicating small pieces of code deliberately.

### Q3.6 [S] (Scenario) — Two Services Always Change Together

**Scenario:** Two services frequently require the same business transaction, share internal models, and are almost always deployed together.

**Question:** How would you determine whether to merge them, redesign the workflow, or keep them separate?

- Examine invariant ownership, change history, failure modes, independent scaling, and team boundaries.
- What low-risk experiment would you run before committing to a merge?

### Q3.7 [L] (Scenario) — Discovering Boundaries in a Complex Domain

**Scenario:** A legacy system has unclear domain boundaries and years of accumulated cross-module dependencies.

**Question:** How would you discover and validate candidate service boundaries before extracting production workloads?

- Consider domain workshops, event-storming-style analysis, dependency maps, change-history analysis, and production traces.
- What indicators would show that a boundary is too broad, too narrow, or not yet understood?

### Q3.8 [A] — Boundary Drift

**How would you detect and address service boundaries that deteriorate over time?**

- Discuss dependency and contract analysis, shared-database access, coordinated deployments, and business ownership.
- Explain how architecture fitness functions or service reviews could help without turning governance into a manual approval bottleneck.

---

## 4. Communication and API Design

### Q4.1 [J] — Synchronous and Asynchronous Communication

**What is the difference between synchronous request-response and asynchronous messaging?**

- Compare response expectations, temporal coupling, latency, failure handling, and workflow complexity.

### Q4.2 [M] — Choosing a Communication Style

**How would you decide whether a service interaction should be synchronous or asynchronous?**

- Consider whether the caller needs an immediate decision, whether the operation can continue in the background, and the consequences of delayed results.
- Explain why asynchronous messaging does not automatically make a workflow more reliable or simpler.

### Q4.3 [S] — REST and gRPC

**How would you choose between REST/HTTP APIs and gRPC for service-to-service communication?**

- Consider client compatibility, browser access, streaming, schema/tooling, observability, latency, and operational support.
- Avoid assuming that one protocol is universally faster or more appropriate.

### Q4.4 [S] — API Contracts and Errors

**What should a robust service API contract define beyond its request and response shapes?**

- Discuss status codes, error structure, authentication and authorization, timeouts, idempotency, pagination, limits, and compatibility guarantees.
- How would you make errors actionable without leaking internal implementation details?

### Q4.5 [S] — Timeouts and Cancellation

**How should deadlines, timeouts, and cancellation propagate across a chain of remote calls?**

- Distinguish a caller abandoning a request from the downstream operation definitely not having happened.
- Explain how per-dependency budgets fit within an end-to-end latency budget.

### Q4.6 [S] — Idempotent API Operations

**How would you design an operation that clients, gateways, or network libraries may retry?**

- Explain idempotency keys, request identity, result replay, retention, concurrent duplicate requests, and key reuse with a different payload.
- Discuss what the client should receive when the original operation is still in progress or its outcome is unknown.

### Q4.7 [S] (Scenario) — Chatty Checkout

**Scenario:** Checkout makes sequential calls to five services, and p95 latency and timeout rates rise during peak traffic.

**Question:** How would you identify the dominant latency and availability costs, then reduce them without weakening required business guarantees?

- How would traces, dependency metrics, and a latency budget guide the investigation?
- Consider parallelizable reads, aggregation, caching, asynchronous work, and which decisions truly require synchronous answers.

### Q4.8 [L] — Communication Standards

**Which communication rules should a platform standardize, and which choices should remain service-specific?**

- Consider contract formats, authentication, timeouts, error conventions, telemetry, compatibility, and approved resilience defaults.
- How would you handle a legitimate exception without creating a permanent unsupported path?

---

## 5. Data Ownership and Read Architecture

### Q5.1 [J] — Database per Service

**What does database-per-service mean, and does it require a physically separate database server for every service?**

- Distinguish logical ownership and access boundaries from physical infrastructure isolation.
- Explain why a shared database server can still host independently owned schemas, while direct cross-service table access undermines autonomy.

### Q5.2 [M] — Data Ownership

**How would you decide which service owns a business fact or entity?**

- Consider who enforces its invariants, who is allowed to change it, and which capability is authoritative.
- Explain the difference between owning data and maintaining a read-only projection of it.

### Q5.3 [S] — Data Duplication

**When is duplicating data across services appropriate, and how would you manage freshness and correction?**

- Discuss eventual consistency, event contracts, replay/rebuild, versioning, and deletion propagation.
- When should a consumer query the owner instead of maintaining a local projection?

### Q5.4 [S] (Scenario) — Customer Data Needed by Many Services

**Scenario:** Order, billing, support, and notification services all need some customer information, but their freshness and availability requirements differ.

**Question:** How would you choose between synchronous reads, replicated projections, events, and shared storage?

- Separate authoritative writes from read requirements; identify sensitive fields and acceptable staleness.
- Explain how changes, deletion, outages, and schema evolution would be handled.

### Q5.5 [S] (Scenario) — Cross-Service Reporting

**Scenario:** A reporting endpoint needs data owned by ten services and is becoming slow and fragile because it fans out to all of them at request time.

**Question:** How would you redesign the query path while keeping data ownership clear?

- Compare a reporting store, materialized view, change-data-capture pipeline, and event-fed projection.
- How would you handle lag, reconciliation, lineage, and reporting queries that need a consistent point-in-time view?

### Q5.6 [S] — Data Retention and Deletion

**How would you implement retention, privacy-driven deletion, and auditability when data has been replicated across services?**

- Consider ownership, downstream inventory, backups, derived data, legal holds, and proof of completion.
- How would you prevent a deleted record from being recreated by delayed events or replay?

### Q5.7 [L] — Data Architecture Across a System

**How would you define data ownership and cross-service read patterns for a growing service landscape?**

- Establish rules for authoritative writes, projections, schema ownership, data classification, and operational responsibility.
- What signals would tell you the organization is creating too many competing sources of truth?

---

## 6. Consistency, Workflows, and Distributed Transactions

### Q6.1 [J] — ACID Boundaries

**What does a local ACID transaction guarantee, and why does that guarantee not automatically extend across microservices?**

- Explain the limits of a database transaction when another service owns its own datastore.

### Q6.2 [M] — Eventual Consistency

**What is eventual consistency, and how do you determine whether a business process can tolerate it?**

- Identify the invariant that must hold immediately versus facts that may converge later.
- Discuss user-visible states, stale reads, reconciliation, and support procedures.

### Q6.3 [S] — Saga Pattern

**What is a Saga, and how does it coordinate a business workflow across services?**

- Explain local transactions, forward actions, compensation, timeouts, retries, and terminal states.
- Why is compensation a new business action rather than a true rollback of history?

### Q6.4 [S] — Choreography and Orchestration

**How do Saga choreography and orchestration differ, and what factors would drive your choice?**

- Consider coupling, visibility, branching, workflow ownership, operational debugging, and the risk of a central orchestrator becoming a bottleneck.

### Q6.5 [S] — Transactional Outbox

**How does the Transactional Outbox pattern prevent a database update and its corresponding event from diverging?**

- Explain the local transaction, relay/publisher, duplicate publication, ordering, retention, and operational recovery.
- Compare polling and log-based/CDC approaches at a high level.

### Q6.6 [S] — Inbox and Idempotent Consumers

**How would you make a consumer safe when the same message can be delivered more than once?**

- Discuss deduplication keys, atomic persistence of deduplication state and business changes, and the retention period for that state.
- What changes if the consumer calls an external payment or fulfillment provider?

### Q6.7 [S] (Scenario) — Payment May Be Charged Twice

**Scenario:** A payment request times out after the provider may have completed it. The client retries, and some customers are charged twice.

**Question:** How would you design the API, persistence, provider integration, and reconciliation process to make retries safe?

- How would you distinguish “failed,” “succeeded,” and “outcome unknown”?
- How would you find and remediate existing duplicates without issuing unsafe compensating refunds automatically?

### Q6.8 [L] (Scenario) — Cross-Service Checkout Workflow

**Scenario:** Checkout spans order, inventory, payment, and shipping services. Some steps can fail after earlier steps have succeeded.

**Question:** Design the workflow, including business invariants, state transitions, retries, compensation, and manual recovery.

- Which decisions require synchronous confirmation, and which can be eventual?
- What happens if compensation fails or a downstream service remains unavailable for an extended period?
- What operational views and audit records are required?

---

## 7. Messaging and Delivery Semantics

### Q7.1 [M] — Queue and Publish-Subscribe

**What is the difference between a work queue and a publish-subscribe model?**

- Explain how multiple consumers, independent subscriptions, and competing consumers affect delivery and processing.

### Q7.2 [S] — Delivery Guarantees

**What do at-most-once and at-least-once delivery mean, and what practical guarantees can a broker provide?**

- Distinguish broker delivery semantics from end-to-end business-effect semantics.
- Explain why “exactly once” must be scoped to a particular boundary and transaction model.

### Q7.3 [S] — Ordering and Partitioning

**What ordering guarantees does a messaging system provide, and how do partitioning and parallelism affect them?**

- Discuss ordering by key, concurrent handlers, retries, rebalances, and hot partitions.
- When is per-entity ordering sufficient, and when is a global order genuinely required?

### Q7.4 [S] — Poison Messages and Dead-Letter Queues

**How should a consumer handle messages that repeatedly fail processing?**

- Distinguish transient failures, invalid messages, business rejections, and code defects.
- Discuss retry limits, dead-letter inspection, replay safety, alerting, and avoiding silent data loss.

### Q7.5 [S] (Scenario) — Growing Queue Backlog

**Scenario:** A queue backlog grows for hours, but consumer instances appear healthy and their process-level health checks pass.

**Question:** How would you diagnose whether the bottleneck is arrival rate, processing throughput, partitioning, poison messages, or a downstream dependency?

- Which age-of-oldest-message, lag, retry, concurrency, processing-time, and dependency metrics would you examine?
- How would you scale safely without overloading downstream systems or violating ordering requirements?

### Q7.6 [S] (Scenario) — Outbox Publisher Cannot Keep Up

**Scenario:** An outbox table grows continuously because publication throughput is below the application write rate.

**Question:** How would you scale the relay while preserving the required ordering and recovery guarantees?

- Examine indexing, polling/CDC strategy, claim/lease behavior, batching, partitioning, and publisher concurrency.
- How would you prove that throughput increased without losing or reordering business-critical events?

### Q7.7 [L] — Event Contract Ownership

**How should a producer design events for multiple independently deployed consumers?**

- Distinguish domain events from integration events and internal implementation details.
- Discuss consumer needs, schema compatibility, sensitive data, event retention, replay, and change ownership.

---

## 8. Resilience and Cascading-Failure Prevention

### Q8.1 [S] — Timeout Budgets

**How would you choose timeouts for a service call chain, and how do they relate to an end-to-end latency objective?**

- Consider the remaining deadline at each hop, connection acquisition, server processing, and cancellation.
- Why can arbitrary, identical timeouts at every layer worsen behavior?

### Q8.2 [S] — Retry Policy

**When should a remote operation be retried, and when can retrying make an incident worse?**

- Consider transient versus permanent errors, exponential backoff, jitter, retry budgets, idempotency, and server-provided guidance such as `Retry-After`.
- Explain how retries at several layers multiply attempts.

### Q8.3 [S] — Circuit Breaker and Bulkhead

**What do circuit breakers and bulkheads protect against, and how do their responsibilities differ?**

- Discuss failure thresholds, half-open recovery, isolation by dependency or workload, and avoiding one shared pool for unrelated operations.
- What are the risks of poorly tuned breakers or overly fragmented bulkheads?

### Q8.4 [S] — Backpressure and Load Shedding

**What is backpressure, and when should a system reject or shed work rather than queue it indefinitely?**

- Discuss bounded queues, admission control, rate limiting, concurrency limits, and prioritization.
- Explain how overload response should preserve critical operations and provide useful client feedback.

### Q8.5 [S] — Graceful Degradation

**How would you design graceful degradation when a non-critical dependency is unavailable?**

- Distinguish safe fallbacks from silently incorrect business results.
- Consider stale cache data, partial responses, user-visible uncertainty, and recovery when the dependency returns.

### Q8.6 [S] (Scenario) — A Slow Dependency Exhausts Resources

**Scenario:** One slow downstream service causes request queues, connection pools, and worker capacity to saturate across several upstream services.

**Question:** Explain the propagation mechanism and propose a layered mitigation.

- Which containment measures would you apply first during the incident?
- How would you combine timeouts, concurrency limits, circuit breakers, load shedding, and retry changes without amplifying load?
- How would you test the failure mode after recovery?

### Q8.7 [L] — Resilience Strategy

**How would you define and validate resilience requirements for a service landscape?**

- Specify approved defaults and cases requiring workload-specific tuning.
- Discuss fault injection, dependency failure tests, saturation tests, recovery time, and measurable service outcomes.

---

## 9. Service Discovery, Networking, and Traffic Management

### Q9.1 [S] — Service Discovery and Load Balancing

**How do service discovery and load balancing work, and where can each occur in the request path?**

- Compare client-side discovery, platform/service discovery, and server-side proxies or load balancers.
- Discuss health information, endpoint changes, connection reuse, and load distribution.

### Q9.2 [S] — API Gateway, Reverse Proxy, and Service Mesh

**How do an API gateway, reverse proxy, and service mesh differ, and what responsibilities should each own?**

- Consider north-south versus east-west traffic, authentication, routing, policy, telemetry, and operational complexity.
- Identify risks of duplicating policy across multiple layers.

### Q9.3 [S] — DNS and Connection Lifetimes

**Why might a long-running client continue to reach an old endpoint after DNS or service endpoints change?**

- Discuss DNS caching, connection pools, keep-alive, endpoint discovery, and connection lifetime.
- How would you diagnose whether the stale destination is caused by DNS resolution, a pooled connection, or an intermediate proxy?

### Q9.4 [S] — TLS and Connection Reuse

**What do TLS termination, certificate validation, and connection reuse mean for service-to-service communication?**

- Discuss where encryption begins and ends, trust between hops, certificate rotation, and the implications of HTTP/2 or gRPC.

### Q9.5 [S] — Network Policy and Egress

**How would you control service-to-service network access and outbound calls to external systems?**

- Consider default-deny policies, egress restrictions, DNS controls, proxying, private endpoints, and operational observability.
- Explain why network reachability should not substitute for application-layer authorization.

### Q9.6 [L] — Traffic Management Standards

**Which traffic-management controls should be standardized across a platform, and when would you allow exceptions?**

- Consider routing, timeouts, retries, TLS, connection limits, rate limiting, and progressive delivery.
- How would you diagnose a regression caused by a platform proxy or mesh rather than application code?

---

## 10. API and Event Evolution

### Q10.1 [M] — Backward Compatibility

**What makes an API or event change backward-compatible, and why is adding an optional field not always harmless?**

- Consider generated clients, strict deserializers, null/default semantics, enum evolution, field renaming, and validation rules.

### Q10.2 [S] — Tolerant Readers and Compatibility

**How should producers and consumers handle additive contract changes without masking invalid data?**

- Discuss explicit schema evolution rules, unknown fields, required versus optional fields, and compatibility tests.
- Explain why “be liberal in what you accept” can be unsafe when validation and security depend on exact input semantics.

### Q10.3 [S] — Expand-and-Contract

**How would you use an expand-and-contract strategy to evolve an API, event schema, or database schema while old and new versions run simultaneously?**

- Include deployment order, dual-read/write risks, backfill, consumer migration, and removal criteria.

### Q10.4 [S] (Scenario) — Incompatible Event During Canary Deployment

**Scenario:** A canary release publishes a changed event that an older consumer cannot parse. The producer is healthy, but downstream processing stops.

**Question:** How would you restore service and make future deployments contract-safe?

- What do you roll back, and what might be unsafe to roll back after publishing data?
- How would producer/consumer compatibility tests and deployment sequencing prevent recurrence?

### Q10.5 [S] — Deprecation

**How would you retire an API version or event field when consumer ownership and upgrade schedules differ?**

- Discuss consumer inventories, usage telemetry, migration support, published deadlines, and exceptions.
- What evidence is sufficient to declare the old contract unused?

### Q10.6 [A] — Contract Governance

**How would you govern API and event compatibility across many teams without forcing synchronized releases?**

- Identify machine-enforceable checks, schema registries/catalogs where useful, ownership metadata, and exception processes.
- How would you measure whether governance reduces integration incidents rather than merely increasing process?

---

## 11. Security Architecture

### Q11.1 [M] — OAuth, OIDC, and JWTs

**What roles do OAuth 2.0, OpenID Connect, and JWTs play in a microservices security design?**

- Distinguish authorization delegation, authentication/identity, and token format; a JWT is not inherently trustworthy merely because it is signed.

### Q11.2 [S] — Token Validation

**What must an API validate before accepting an access token?**

- Discuss signature and allowed algorithms, issuer, audience, expiry/not-before, key discovery and rotation, scopes/roles, and application-specific authorization.
- Explain why decoding a JWT is not equivalent to validating it.

### Q11.3 [S] — User Delegation and Service Identity

**When should a service act using a user's delegated identity, and when should it use its own service identity?**

- Consider least privilege, downstream authorization, audit attribution, token exchange/on-behalf-of flows, and avoiding indiscriminate forwarding of browser tokens.

### Q11.4 [S] — Authorization Boundaries

**Why must each service enforce authorization rather than relying only on a gateway?**

- Discuss direct internal access, confused-deputy risks, tenant isolation, object-level authorization, and service-to-service permissions.

### Q11.5 [S] — Zero Trust and mTLS

**What does zero-trust communication mean for microservices, and what does mutual TLS provide or fail to provide?**

- Distinguish transport-level peer identity from application-level permission to perform an action.
- Discuss certificate issuance, rotation, workload identity, and legacy exceptions.

### Q11.6 [S] — Secrets and Supply Chain

**How would you manage secrets, certificates, dependencies, and container images throughout a service lifecycle?**

- Consider secret stores, short-lived credentials, rotation, least privilege, SBOMs, vulnerability response, image provenance/signing, and build pipeline protection.

### Q11.7 [S] (Scenario) — Browser Tokens Must Not Reach Internal Services

**Scenario:** A security requirement states that browser-held access tokens must not be forwarded to internal APIs.

**Question:** Design an appropriate browser, backend-for-frontend (BFF) or gateway, and service-identity flow that preserves user authorization and auditability.

- Where are user sessions and tokens stored, and how are CSRF and session theft addressed?
- How does an internal service know which user action is authorized without trusting arbitrary forwarded headers?

### Q11.8 [S] (Scenario) — SSRF and Internal Metadata

**Scenario:** A service accepts a URL and can be manipulated into calling internal management or cloud metadata endpoints.

**Question:** How would you mitigate server-side request forgery and verify that the controls are effective?

- Consider destination allowlists, DNS resolution/rebinding, redirects, IP-range restrictions, egress controls, and URL parsing edge cases.
- How would you prevent the mitigation from being bypassed by alternate address formats or redirect chains?

### Q11.9 [A] — Enterprise Security Governance

**How would you establish security baselines for identity, data protection, authorization, audit, and incident containment while allowing domain teams to own their policies?**

- Separate mandatory guardrails from implementation choices, and explain how exceptions are time-bounded and reviewed.
- What evidence demonstrates effective protection rather than checkbox compliance?

---

## 12. Observability

### Q12.1 [J] — Logs, Metrics, and Traces

**What questions are logs, metrics, and distributed traces each best suited to answer?**

- Explain why they complement one another and what a dashboard does beyond displaying raw measurements.

### Q12.2 [M] — Correlation and Trace Context

**What is the difference between a correlation ID, a trace ID, and a span ID?**

- Explain context propagation across HTTP and messaging, and when a business correlation identifier is still useful.

### Q12.3 [S] — OpenTelemetry

**What does OpenTelemetry provide, and how would you use it to instrument a microservice system?**

- Discuss instrumentation, context propagation, exporters/collectors, semantic conventions, sampling, and correlating telemetry signals.
- How would you avoid exposing secrets or personal data through attributes and baggage?

### Q12.4 [S] — Alerting and SLOs

**How would you choose service-level indicators (SLIs), service-level objectives (SLOs), and alerts for a user-facing service?**

- Distinguish user-visible symptoms from internal causes and discuss error budgets and alert fatigue.
- How would a queue-driven service's indicators differ from a synchronous API's indicators?

### Q12.5 [S] — Cardinality and Sampling

**Why can high-cardinality metrics become expensive, and what trade-offs arise from trace sampling?**

- Discuss labels such as user IDs or request IDs, tail versus head sampling at a conceptual level, and the risk of losing rare failure evidence.

### Q12.6 [S] (Scenario) — Traces Stop at the Broker

**Scenario:** An HTTP trace ends when a service publishes a message; the consumer's processing appears as an unrelated trace.

**Question:** How would you diagnose and repair context propagation across the messaging boundary?

- Check producer and consumer instrumentation, message headers, propagation format, and broker/client support.
- How would you handle batching, fan-out, retries, and untrusted externally supplied trace context?

### Q12.7 [L] — Observability Platform

**How would you standardize telemetry across teams while controlling cost and preserving diagnostic value?**

- Consider naming conventions, baseline instrumentation, retention tiers, sampling, access controls, and ownership of dashboards and alerts.
- What measurements would show that observability is improving incident diagnosis?

---

## 13. Testing Strategy

### Q13.1 [M] — Test Levels

**How do unit, component, integration, contract, and end-to-end tests differ in a microservices system?**

- For each level, identify what it proves and which failures it cannot reliably detect.
- Why is maximizing end-to-end test count often less effective than building a balanced test portfolio?

### Q13.2 [S] — Consumer-Driven Contract Testing

**How do consumer-driven contract tests reduce integration risk, and what should they not be expected to prove?**

- Discuss provider verification, realistic consumer expectations, schema compatibility, and test ownership.
- Which behavior still needs integration or end-to-end testing?

### Q13.3 [S] — Asynchronous Workflow Testing

**How would you test eventual consistency, redelivery, duplicate messages, out-of-order delivery, and compensation?**

- Consider controllable clocks where relevant, deterministic test harnesses, state assertions, and avoiding arbitrary fixed sleeps.
- How would you test recovery after a process crashes between persistence and acknowledgement?

### Q13.4 [S] — Test Environments and Dependencies

**How would you keep service tests reliable when they depend on brokers, databases, identity providers, and external systems?**

- Compare containers, test doubles, emulators, shared environments, and provider contract tests.
- Explain how to avoid tests that pass only because a dependency happens to be in a particular state.

### Q13.5 [L] — Test Strategy Across Teams

**How would you balance test speed, confidence, and ownership across a large service landscape?**

- Identify minimum checks for every change and additional gates justified by risk.
- How would you measure flaky tests, escaped defects, feedback time, and test-suite maintenance cost?

---

## 14. Deployment and Container Orchestration

### Q14.1 [J] — Images and Immutable Deployments

**What is a container image, and why should a release promote an immutable artifact across environments?**

- Distinguish the versioned artifact from environment-specific configuration and secrets.

### Q14.2 [M] — Probes and Health

**How do startup, liveness, and readiness probes differ, and what should each prove?**

- Explain why liveness should generally detect a process that needs restarting, while readiness determines whether it should receive traffic.
- What are the consequences of making liveness depend on every downstream dependency?

### Q14.3 [S] — Resource Requests and Limits

**How do container resource requests and limits affect scheduling, throttling, memory pressure, and restarts?**

- Discuss why low CPU utilization does not rule out blocked requests, memory problems, connection exhaustion, or downstream waits.

### Q14.4 [S] — Progressive Delivery

**How do rolling, blue-green, and canary deployments differ, and what signals should determine whether to proceed or stop?**

- Consider blast radius, representative traffic, automated health criteria, database/event compatibility, and rollback safety.

### Q14.5 [S] — Graceful Shutdown

**How should a service shut down while handling HTTP requests, consuming messages, or running background jobs?**

- Discuss stopping intake, draining in-flight work, cancellation, message acknowledgement, termination grace periods, and idempotent recovery.

### Q14.6 [S] — Deployment and Database Compatibility

**How would you deploy a database change while old and new application versions run simultaneously?**

- Explain expand-and-contract, backfills, dual-write hazards, verification, and when rollback is no longer safe.

### Q14.7 [L] (Scenario) — Low-CPU Pod Restarts

**Scenario:** Pods restart repeatedly during traffic spikes, even though CPU remains low.

**Question:** How would you determine whether the cause is memory pressure, probe configuration, thread-pool starvation, blocked I/O, connection exhaustion, or a downstream dependency?

- Which Kubernetes events, container metrics, runtime diagnostics, traces, and application logs would you collect first?
- How would you validate the fix under representative load?

### Q14.8 [A] — Deployment Platform Standards

**What deployment capabilities should a platform provide by default, and where should teams retain control?**

- Consider artifact provenance, secret injection, policy checks, progressive delivery, rollback, environment parity, and audit trails.
- How would you support a team whose workload cannot safely use the default rollout strategy?

---

## 15. Performance and Scalability

### Q15.1 [M] — Horizontal Scaling and Statelessness

**What makes a service horizontally scalable, and why is statelessness helpful but not sufficient?**

- Consider local session state, shared databases, caches, rate limits, and downstream capacity.

### Q15.2 [S] — Chatty Calls and Aggregation

**How would you reduce the performance cost of chatty service interactions without creating an excessively coupled aggregation layer?**

- Compare batching, parallel requests, tailored read models, API composition, and domain-boundary changes.
- Explain when caching is useful and when it can conceal an ownership or query-design problem.

### Q15.3 [S] — Caching and Invalidation

**How would you define cache ownership, freshness requirements, invalidation, and behavior during cache or source-data outages?**

- Discuss TTLs, event-driven invalidation, cache stampedes, stale reads, and correctness-sensitive decisions.
- How would you measure whether caching improves end-to-end outcomes rather than only one component's latency?

### Q15.4 [S] — Connection and Serialization Costs

**How can connection pooling, payload size, serialization, and protocol choice affect service latency and throughput?**

- Identify measurements that distinguish CPU, network, allocation, and connection-acquisition costs.
- Why should protocol changes follow profiling rather than assumptions about raw benchmark performance?

### Q15.5 [S] — Queue Lag and Hot Partitions

**How do queue lag, consumer throughput, partition count, and skewed keys interact?**

- Explain why adding consumers may not improve throughput when a single key or partition is the bottleneck.

### Q15.6 [S] (Scenario) — Hot Inventory Key

**Scenario:** A flash sale overloads one inventory key while most service instances and partitions remain underused.

**Question:** How would you address contention while preserving inventory correctness?

- Consider per-key serialization, reservation/lease approaches, partitioning strategy, admission control, and product-level business constraints.
- What would you measure to confirm that the hot key—not general capacity—is the bottleneck?

### Q15.7 [S] (Scenario) — Scaling Stops Helping

**Scenario:** Autoscaling adds service replicas, but throughput does not improve because all replicas share a constrained database.

**Question:** How would you find the true bottleneck and improve capacity without simply shifting overload elsewhere?

- Examine connection pools, query plans, lock contention, I/O, cache hit rate, and per-operation database cost.
- When would read replicas, caching, query redesign, partitioning, or business-level throttling be appropriate?

### Q15.8 [L] — Performance Engineering

**How would you prioritize performance work across a service landscape?**

- Use user-visible latency/throughput objectives, traces, load tests, capacity models, and cost per transaction.
- Explain how you would verify improvements and avoid optimizing a local component while worsening overall system performance.

---

## 16. Production Troubleshooting

### Q16.1 [S] — Latency Decomposition

**A user-facing request is slow. How would you decompose latency across the service, network, database, queue, and downstream dependencies?**

- Explain how traces and percentile distributions complement averages and logs.
- How would you detect queueing delay and distinguish it from slow execution?

### Q16.2 [S] — Resource Exhaustion

**How would you distinguish CPU saturation, memory pressure, thread-pool starvation, connection-pool exhaustion, and downstream blocking?**

- Identify the first metrics and runtime/container diagnostics you would collect for each hypothesis.
- How would you avoid changing multiple variables before establishing a causal explanation?

### Q16.3 [S] — Intermittent Failures

**How would you investigate an intermittent production failure that cannot be reproduced consistently in a test environment?**

- Consider deployment/version correlation, traffic patterns, dependency health, traces, sampling gaps, configuration drift, and clock-related evidence.
- What evidence would you preserve before mitigation changes alter the symptoms?

### Q16.4 [S] — Configuration Drift

**How would you detect and diagnose configuration drift between environments or service replicas?**

- Discuss configuration provenance, secret/version rotation, deployment manifests, feature flags, and safe comparison of sensitive values.

### Q16.5 [L] (Scenario) — Coordinating a Production Investigation

**Scenario:** A severe incident spans several teams, no single service owns the full failure, and stakeholders want frequent updates.

**Question:** How would you organize mitigation, investigation, communication, and recovery?

- Separate incident command from technical investigation and assign explicit workstreams.
- How would you state impact and uncertainty, record decisions, and avoid premature root-cause claims?
- What would a useful follow-up review and action-tracking process look like?

### Q16.6 [A] — Troubleshooting Capability

**How would you build a repeatable production troubleshooting capability across an organization?**

- Consider telemetry standards, runbooks, service ownership, safe diagnostics, incident exercises, and access controls.
- Which measures—such as time to detect, mitigate, or restore—would help identify improvement without incentivizing superficial closure?

---

## 17. Reliability Engineering and Operational Ownership

### Q17.1 [S] — SLOs and Error Budgets

**What are an SLI, an SLO, and an error budget, and how should they influence engineering decisions?**

- Explain the relationship between user-visible reliability, release risk, and investment in reliability work.
- How would you choose indicators for a message-driven workflow rather than a request-response API?

### Q17.2 [S] — Capacity and Dependency Criticality

**How would you plan capacity and classify dependency criticality for a service?**

- Consider peak demand, growth, saturation, recovery capacity, shared dependencies, and the effect of correlated failures.

### Q17.3 [S] — Failure-Mode and Chaos Testing

**How do failure-mode analysis, resilience testing, and chaos experiments differ, and how would you use them safely?**

- Discuss hypothesis, blast-radius limits, abort conditions, representative environments, and evidence of recovery.

### Q17.4 [S] — Disaster Recovery

**What are recovery time objective (RTO) and recovery point objective (RPO), and how do they shape a disaster-recovery design?**

- Consider data replication, dependency recovery order, regional routing, consistency, and the operational cost of active-active designs.
- How would you prove recovery objectives through exercises rather than relying on the documented plan?

### Q17.5 [S] — Build It, Run It

**What does operational ownership mean for a service-owning team, and what support should a central platform or SRE team provide?**

- Discuss on-call readiness, alerts, runbooks, incident follow-through, capacity, security patches, and lifecycle ownership.
- Explain why assigning on-call duty without adequate access, training, or platform support is not meaningful ownership.

### Q17.6 [S] — Post-Incident Learning

**How would you run a blameless incident review that produces durable improvements rather than a list of generic action items?**

- Distinguish contributing conditions from individual blame and identify actions with owners, deadlines, and verification criteria.
- How would you address systemic patterns that span several services or teams?

### Q17.7 [L] — Reliability Governance

**How would you define minimum reliability requirements for services with different business criticality levels?**

- Consider tiering, SLOs, recovery testing, dependency mapping, support hours, and exceptions.
- How would you avoid imposing expensive high-availability designs on low-criticality workloads?

---

## 18. Platform Engineering and Enterprise Governance

### Q18.1 [M] — Service Catalog and Dependencies

**What information should a service catalog contain to make a service landscape operable?**

- Consider owner, purpose, criticality, data classification, APIs/events, dependencies, SLOs, runbooks, and lifecycle status.

### Q18.2 [S] — Paved Roads and Self-Service

**What are a service template, a paved road, and a self-service platform capability, and how do they differ from rigid central control?**

- Consider golden-path defaults, escape hatches, developer feedback, and platform product thinking.
- How would you keep generated templates maintained as standards evolve?

### Q18.3 [S] — Central Capabilities Without Runtime Coupling

**How can an organization centralize identity, telemetry, deployment, or secrets capabilities without making every service depend on one central runtime component?**

- Distinguish central standards/control planes from runtime dependencies and shared failure domains.
- When is a centralized service justified, and what resilience and ownership requirements follow?

### Q18.4 [S] — Autonomy and Standardization

**Which technology choices should teams own, and which standards should be mandatory across the organization?**

- Consider security, supportability, observability, deployment, contracts, cost, and language/runtime diversity.
- What criteria justify a deviation, and how should unsupported technologies be phased out?

### Q18.5 [L] (Scenario) — Teams Move Fast but Incidents Are Hard to Support

**Scenario:** Teams can choose any language and infrastructure, but operational practices vary widely and cross-team incidents are slow to resolve.

**Question:** Design a governance and platform response that improves supportability without eliminating useful autonomy.

- Which capabilities would you offer as defaults, and which requirements would you enforce?
- How would you measure developer lead time, platform adoption, incident resolution, and exception burden?

### Q18.6 [A] — Governance That Does Not Block Delivery

**How would you govern service contracts, security, reliability, cost, and lifecycle while preserving team ownership?**

- Explain how automated policy checks, architecture decision records, risk-based reviews, and time-bounded exceptions fit together.
- How would you detect rules that are no longer useful or that teams routinely bypass?

### Q18.7 [A] — Enterprise Landscape Strategy

**How would you decide which capabilities should become independently owned services, shared platform capabilities, or remain inside a product application?**

- Consider domain boundaries, internal platform consumers, differentiation, operational criticality, and the cost of shared runtime dependencies.
- How would you prevent a service catalog from turning into an incentive to create more services?

---

## 19. Migration and Evolutionary Architecture

### Q19.1 [S] — Strangler Migration

**What is the Strangler pattern, and when is it safer than a full rewrite?**

- Discuss routing, incremental replacement, coexistence, data ownership, observability, and retiring legacy paths.

### Q19.2 [S] — Anti-Corruption Layer

**What problem does an Anti-Corruption Layer solve when integrating a new service with a legacy system?**

- Explain how it protects the new domain model and where it can become unnecessary translation complexity.

### Q19.3 [S] — Data Migration and Synchronization

**How would you move data ownership from a shared database to a service-owned datastore while the system remains live?**

- Discuss source-of-truth transition, backfill, CDC or dual-write risks, reconciliation, read/write cutover, and rollback constraints.
- How would you prevent writes from diverging during coexistence?

### Q19.4 [S] (Scenario) — Weekly Releases During Migration

**Scenario:** A large monolith must be decomposed while product features continue to ship weekly.

**Question:** Propose an incremental migration plan that maintains delivery and limits data and release risk.

- How would you choose the first extraction and sequence boundary, contract, traffic, and data changes?
- What conditions would stop the migration or trigger a change in approach?

### Q19.5 [L] — Evolutionary Architecture

**How would you keep an architecture changeable as service boundaries and business requirements evolve?**

- Consider fitness functions, dependency rules, contract tests, architecture decision records, telemetry, and explicit deprecation plans.
- How would you identify a service that should be merged back into another service?

### Q19.6 [A] — Enterprise Migration Portfolio

**How would you coordinate migrations across business units with different risks, regulatory constraints, and delivery capacity?**

- Discuss sequencing by business value and risk, shared dependencies, funding, target-state flexibility, and measurable exit criteria.
- How would you prevent a multi-year migration from becoming a goal in itself?

---

## 20. .NET and ASP.NET Core Production Concerns

### Q20.1 [S] — Controllers and Minimal APIs

**How would you choose between controllers and Minimal APIs in ASP.NET Core, and which concerns should remain independent of the endpoint style?**

- Consider validation, authorization, error handling, versioning, endpoint grouping, testability, and consistency across a large API.

### Q20.2 [S] — Problem Details

**How would you use `ProblemDetails` to produce consistent API errors without exposing internal details?**

- Discuss stable error codes, trace/correlation references, validation failures, and mapping exceptions to appropriate HTTP responses.

### Q20.3 [S] — `IHttpClientFactory` and Connection Lifetime

**How should an ASP.NET Core service manage `HttpClient` instances, connection pooling, and DNS changes?**

- Compare factory-created clients with long-lived clients using an appropriate pooled connection lifetime.
- Discuss why creating and disposing a client for each request can create connection churn and port-exhaustion risk.

### Q20.4 [S] — HTTP Resilience

**How would you configure resilience for an outbound HTTP client, and how would you decide which operations may be retried?**

- Consider total and per-attempt timeouts, retryable errors, backoff/jitter, circuit breaking, concurrency limits, cancellation, and idempotency.
- Why can stacking several retry handlers create surprising retry amplification?

### Q20.5 [S] — Health Checks

**How would you implement separate liveness and readiness endpoints in ASP.NET Core, and which dependency checks belong in each?**

- Discuss startup completion, critical dependencies, probe frequency, failure behavior, and the risk of restarting every replica during a shared dependency outage.

### Q20.6 [S] — Cancellation and Graceful Shutdown

**How should cancellation tokens flow from an incoming request through database, HTTP, and background operations?**

- Distinguish request cancellation from business cancellation and explain where work should continue durably after the client disconnects.
- How should a `BackgroundService` stop intake and finish or safely abandon in-flight work?

### Q20.7 [S] — Thread-Pool Starvation

**How would you recognize and diagnose thread-pool starvation in an ASP.NET Core service?**

- Consider synchronous-over-asynchronous calls, blocking I/O, thread-pool counters, request queueing, stack traces, and dependency latency.
- Explain why raising thread-pool minimums may hide symptoms rather than fix the cause.

### Q20.8 [L] — Reusable Service Implementation

**What implementation conventions would you standardize across ASP.NET Core microservices, and what would you leave to individual services?**

- Consider HTTP clients, health endpoints, structured errors, telemetry, security middleware, configuration validation, and background-worker lifecycle.
- How would you version shared libraries and templates without forcing coordinated deployments?

---

## 21. Cost and Complexity Management

### Q21.1 [S] — Cost per Service

**How would you measure the real cost of operating a microservice beyond its infrastructure bill?**

- Consider on-call effort, build/deployment pipelines, observability storage, security maintenance, network/data transfer, and cognitive load.

### Q21.2 [S] — FinOps and Allocation

**How would you make cost visible and actionable across services and teams?**

- Discuss unit economics, tagging/allocation, shared platform costs, capacity utilization, and avoiding incentives that discourage necessary reliability or security work.

### Q21.3 [S] (Scenario) — Hundreds of Small Services

**Scenario:** An organization has hundreds of small services, overlapping ownership, and high operational cost.

**Question:** How would you identify consolidation candidates and validate that consolidation improves the system?**

- Use change coupling, traffic, ownership, deployment history, operational burden, and domain cohesion—not low request volume alone.
- What migration, rollback, and success measures would you require?

### Q21.4 [L] — Service Lifecycle

**What lifecycle states should a service pass through, from proposal and onboarding to deprecation and retirement?**

- Consider an explicit owner, support model, security posture, SLO, dependencies, adoption evidence, and consumer migration.

### Q21.5 [A] — Complexity Budget

**How would you decide where independent deployment and scaling justify additional operational complexity, and where you would consolidate?**

- Compare measurable autonomy or performance gains with duplicated infrastructure, failure modes, and staffing requirements.
- How would you revisit the decision as usage, teams, and business priorities change?

---

## 22. Code Reading and Debugging

For each snippet, ask the candidate to explain the behavior, identify concrete risks, and propose a focused correction. Do not assume every omitted concern is a defect: the candidate should distinguish an actual bug from a context-dependent improvement.

### Q22.1 [S] (Code) — `HttpClient` Lifetime

**What operational risk is introduced by creating and disposing an `HttpClient` for every request?**

```csharp
public async Task<Order?> GetOrderAsync(Guid id)
{
    using var client = new HttpClient();
    return await client.GetFromJsonAsync<Order>($"http://orders/{id}");
}
```

- Explain the effect on connection pooling and port usage under high request rates.
- Show how you would instead manage the client and configure connection lifetime where DNS changes matter.

### Q22.2 [S] (Code) — Cancellation and Response Handling

**What would you review before considering this outbound HTTP call production-ready?**

```csharp
var response = await _httpClient.GetAsync(url);
response.EnsureSuccessStatusCode();
```

- Discuss cancellation/deadline propagation, response-body handling, disposal, timeout policy, error mapping, and telemetry.
- Do not assume retries are always required; what evidence and operation semantics should determine the resilience policy?

### Q22.3 [S] (Code) — Unsafe Retry of a Payment Request

**What is unsafe about this retry implementation, and what conditions would a correct policy need to handle?**

```csharp
public async Task<HttpResponseMessage> CreatePaymentAsync(
    PaymentRequest request, CancellationToken cancellationToken)
{
    for (var attempt = 0; attempt < 3; attempt++)
    {
        try
        {
            return await _httpClient.PostAsJsonAsync(
                "/payments", request, cancellationToken);
        }
        catch (HttpRequestException) when (attempt < 2)
        {
            // Retry immediately.
        }
    }

    throw new HttpRequestException("Payment request failed after retries.");
}
```

- Explain why a transport exception does not prove that the payment was not created.
- Discuss idempotency keys, retryable status codes/exceptions, backoff, jitter, timeout budgets, and outcome reconciliation.

### Q22.4 [S] (Code) — Cancellation in an Endpoint

**What is missing if the underlying service supports cancellation but the endpoint does not pass the request's cancellation token?**

```csharp
[HttpGet]
public async Task<IActionResult> Get(CancellationToken cancellationToken)
{
    var data = await _service.GetDataAsync();
    return Ok(data);
}
```

- How would you pass cancellation through database and HTTP calls?
- When should work continue after the client disconnects because it represents a durable business command?

### Q22.5 [S] (Code) — SQL Parameterization and Data Ownership

**What security and architectural risks exist in this query pattern?**

```csharp
public Task<Order?> GetOrderAsync(string id)
{
    return _dbContext.Orders
        .FromSqlRaw($"SELECT * FROM Orders WHERE Id = '{id}'")
        .FirstOrDefaultAsync();
}
```

- Explain SQL injection risk and how a parameterized query or normal LINQ query changes it.
- Separately discuss whether this service is authorized to query the table directly or bypass another service's data ownership.

### Q22.6 [S] (Code) — Liveness Depends on the Database

**Why can this liveness check make a dependency outage worse?**

```csharp
app.MapHealthChecks("/health/live", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("db")
});
```

- Explain how an orchestrator may react when every replica fails liveness because a shared database is unavailable.
- Propose separate liveness and readiness semantics appropriate to the workload.

### Q22.7 [S] (Code) — Database Update and Event Publication

**What failure windows exist when an event is published before the database transaction commits?**

```csharp
public async Task Handle(PlaceOrderCommand command)
{
    var order = new Order(command.Items);
    _dbContext.Orders.Add(order);
    await _eventPublisher.PublishAsync(new OrderPlacedEvent(order.Id));
    await _dbContext.SaveChangesAsync();
}
```

- What happens if publication succeeds but the database save fails, or the save succeeds but publication fails?
- How would a Transactional Outbox change the design?

### Q22.8 [S] (Code) — Duplicate Event Handling

**What could happen if this handler processes the same event twice, and what must be atomic for deduplication to work?**

```csharp
public async Task Handle(PaymentReceivedEvent evt)
{
    var order = await _repository.GetByIdAsync(evt.OrderId);
    order.MarkAsPaid();
    await _repository.SaveAsync(order);
}
```

- Consider state-transition validation, duplicate event IDs, concurrent delivery, and any side effects emitted by `MarkAsPaid`.
- How does broker acknowledgement timing affect the design?

### Q22.9 [S] (Code) — Serial Fan-Out

**What latency and availability coupling does this sequence create, and how would you decide whether to parallelize or redesign it?**

```csharp
var customer = await _customerService.GetAsync(id);
var orders = await _orderService.GetAsync(id);
var payments = await _paymentService.GetAsync(id);
var shipments = await _shipmentService.GetAsync(id);
```

- Which calls are truly independent, and which require data from earlier calls?
- Discuss partial responses, aggregation, a dedicated read model, and the load implications of parallel fan-out.

### Q22.10 [S] (Code) — Blocking on Async Work

**What risks arise from synchronously waiting on an asynchronous operation in a request handler?**

```csharp
public IActionResult Get()
{
    var result = _service.GetDataAsync().Result;
    return Ok(result);
}
```

- Explain thread-pool starvation and context-related deadlock risk where applicable.
- How would you trace whether blocking is the cause of an observed production incident?

### Q22.11 [S] (Code) — Shared Domain Model

**How could this shared library couple otherwise independent services?**

```csharp
public class Customer
{
    public Guid Id { get; set; }
    public string Name { get; set; } = "";
    public List<Order> Orders { get; set; } = new();
}
```

- Discuss domain model versioning, release coordination, and hidden ownership assumptions.
- Which shared contracts or technical abstractions might be appropriate instead?

### Q22.12 [S] (Code) — Operationally Useful Logging

**The following is valid structured logging. What additional context would make it more useful in production, and what must not be logged?**

```csharp
_logger.LogInformation("Processing order {OrderId}", orderId);
```

- Consider trace/span context, event meaning, outcome, elapsed time, and service/operation context supplied by instrumentation.
- Explain why request IDs or user identifiers can create cardinality, privacy, and security concerns when used carelessly.

### Q22.13 [S] (Code) — Background Worker Shutdown

**What happens if the host requests shutdown while this worker is running, and how would you fix it?**

```csharp
public sealed class Worker : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (true)
        {
            await ProcessAsync();
        }
    }
}
```

- Explain cancellation, the possibility of a tight loop, and what happens if `ProcessAsync` never completes.
- How would you stop intake, propagate cancellation, and safely recover unfinished work?

### Q22.14 [S] (Code) — Message Failure and Acknowledgement

**What delivery and data-loss behavior depends on the omitted message acknowledgement policy?**

```csharp
public async Task Handle(Message message)
{
    await _processor.ProcessAsync(message);
}
```

- Explain the difference between acknowledging before processing and acknowledging after a durable outcome.
- How should retry limits, poison messages, idempotency, and dead-lettering be implemented for the chosen broker?

### Q22.15 [S] (Code) — Secrets in Configuration

**What risks arise from embedding production credentials in source code, and how should the application obtain and rotate them?**

```csharp
var connectionString =
    "Server=prod;Database=Orders;User Id=app;Password=replace-me";
```

- Discuss source history, build logs, least-privileged identities, secret stores, rotation, and safe local development.

### Q22.16 [S] (Code) — Transaction Across a Remote Service

**What consistency and resource risks exist in this transaction boundary?**

```csharp
await using var transaction =
    await _db.Database.BeginTransactionAsync(cancellationToken);

await _orderRepository.SaveAsync(order, cancellationToken);
await _inventoryService.ReserveAsync(order.Items, cancellationToken);
await transaction.CommitAsync(cancellationToken);
```

- Explain why the local database transaction does not automatically include the inventory service's transaction.
- Discuss long-held locks, timeout/unknown outcomes, a Saga or reservation workflow, and recovery when inventory reservation succeeds but the local commit fails.

---

## 23. Scenario-Based Interviews

These longer scenarios are intended for a 20–40 minute discussion. Use them as integrated exercises rather than repeating every topic question. Ask candidates to state assumptions, identify the evidence they need, compare alternatives, and describe how they would validate the result.

### Q23.1 [S] (Scenario) — Checkout Latency and Availability

**Scenario:** Checkout calls five services synchronously. Its p95 latency rises sharply at peak, and one downstream outage causes a disproportionate number of failed orders.

**Question:** Diagnose the latency and availability coupling, then propose an incremental redesign.

- Which traces, metrics, and load tests would establish the dominant bottlenecks?
- Which operations can be parallelized, cached, made asynchronous, or represented by a read model?
- Which business decisions must remain synchronous, and how would you measure the improvement?

### Q23.2 [S] (Scenario) — Duplicate Payments

**Scenario:** A gateway retries requests after timeouts, and the payment provider sometimes completes the operation even though the caller receives no response.

**Question:** Design end-to-end idempotency, response replay, reconciliation, and remediation for existing duplicates.

- How would the API, local database, provider, and client coordinate a stable operation identity?
- What would happen when the operation is in progress or the outcome remains unknown?

### Q23.3 [S] (Scenario) — Shared Database Blocks Releases

**Scenario:** Several services read and write the same database tables. Schema changes require coordinated deployments, and no team can confidently identify the authoritative owner of each field.

**Question:** Plan an incremental migration to explicit data ownership without a risky big-bang cutover.

- How would you discover dependencies and select the first ownership boundary?
- How would you handle backfill, synchronization, read/write cutover, reconciliation, and rollback?
- What measures would demonstrate improved deployment independence?

### Q23.4 [S] (Scenario) — Reporting Across Many Services

**Scenario:** A customer dashboard performs runtime calls to ten services. Slow dependencies cause partial failures and variable response times.

**Question:** Design a query architecture with predictable latency while preserving the authoritative ownership of source data.

- Compare materialized views, event-fed projections, CDC, and request-time composition.
- How would you expose freshness, rebuild projections, repair drift, and delete replicated personal data?

### Q23.5 [S] (Scenario) — Queue Backlog and Healthy Consumers

**Scenario:** A queue's oldest message is several hours old. Consumers are running and reporting healthy status, but throughput is below the incoming event rate.

**Question:** Diagnose the bottleneck and propose a safe recovery plan.

- Which arrival, completion, retry, processing-time, partition, and dependency metrics do you need?
- How would you distinguish a poison-message loop from insufficient capacity or downstream throttling?
- How would you drain the backlog without overloading dependencies or violating ordering requirements?

### Q23.6 [S] (Scenario) — Canary Breaks Older Consumers

**Scenario:** A canary release changes an integration event, and older consumers fail after the event is published. Rolling the producer back would not remove the already-published messages.

**Question:** Restore service and design a safer event-evolution and deployment approach.

- What immediate steps protect queued messages and consumer progress?
- How would expand-and-contract, compatibility testing, and consumer inventories reduce recurrence?

### Q23.7 [S] (Scenario) — A Hot Inventory Partition

**Scenario:** A flash sale concentrates writes on one product key. Increasing consumer or service replicas does not improve throughput and risks overselling inventory.

**Question:** Design a scaling strategy that preserves the inventory invariant.

- Which measurements distinguish key skew from general resource saturation?
- Compare serialization by key, reservation models, admission control, and changes to the data/partitioning strategy.

### Q23.8 [L] (Scenario) — Monolith Migration Across Teams

**Scenario:** A large monolith is being migrated by several teams while product features must continue shipping weekly. The database is shared, domain boundaries are unclear, and leadership expects measurable progress each quarter.

**Question:** Propose a phased migration strategy that maintains a shippable system and controls data, delivery, and organizational risk.

- How would you choose the first extraction and define measurable exit criteria?
- How would you handle shared data, contracts, routing, coexistence, and rollback?
- Which measures reflect business value and reduced coupling rather than merely counting new services?

### Q23.9 [L] (Scenario) — Platform for Autonomous Teams

**Scenario:** An enterprise wants teams to release independently, but its services have inconsistent deployment, secrets, telemetry, security, and support practices.

**Question:** Design a platform and governance model that improves safety without turning every release into a central approval process.

- Which paved-road capabilities and mandatory guardrails would you build first?
- How would you handle legitimate exceptions and teams with legacy constraints?
- How would you measure developer experience, change lead time, reliability, adoption, and platform cost?

### Q23.10 [L] (Scenario) — Service Landscape Has Grown Too Far

**Scenario:** Hundreds of small services exist, several teams own tightly coupled clusters, incidents cross many boundaries, and operating cost is increasing faster than product demand.

**Question:** Decide which services to keep, merge, split differently, or retire.

- What dependency, deployment, change-history, workload, and ownership evidence would you collect?
- How would you avoid consolidating services that have genuinely different scaling or security requirements?
- What migration and rollback criteria would reduce the risk of consolidation?

### Q23.11 [A] (Scenario) — Multi-Region and Regulatory Boundaries

**Scenario:** A platform serves several regions with different data-residency obligations. Some workflows require low latency, while selected business operations cannot tolerate lost committed transactions.

**Question:** Design the regional topology, data placement, consistency model, and failover strategy.

- How do RTO/RPO, residency, replication lag, conflict resolution, and traffic routing shape the design?
- Which capabilities should be globally standardized and which must remain region-specific?
- How would you prove that failover and regulatory controls work under realistic failure conditions?

### Q23.12 [A] (Scenario) — Is Microservices the Right Long-Term Choice?

**Scenario:** An organization proposes microservices for a new platform, but the product domain and team structure are still evolving and the operational platform is immature.

**Question:** Build a defensible architecture recommendation, including alternatives and an adoption sequence if microservices are selected.

- What evidence would justify a modular monolith, selective extraction, or independently deployed services?
- Which capabilities must exist before service count grows, and how would you stage investment?
- What outcomes and review points would allow the organization to change direction?
