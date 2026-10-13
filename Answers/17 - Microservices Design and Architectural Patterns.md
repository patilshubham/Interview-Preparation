# Microservices Design & Architectural Patterns — Interview Question Bank

**Purpose:** A curated, interview-ready question bank covering microservices design patterns, architectural patterns, and the practical engineering decisions required to apply, combine, and remove them in real systems for software engineers, senior engineers, technical leads, and software architects. Questions are organized by topic, progress from fundamentals to architect-level reasoning, and include realistic scenario-based questions with structured follow-ups. Main questions are independently understandable; follow-ups explore depth, trade-offs, failure modes, and production implications.

**How to use:** Levels indicate the depth of reasoning expected — [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Questions marked **(Scenario)** describe a realistic engineering situation. Questions marked **(Code)** include a snippet to read and critique. Short alternatives are optional, more conversational ways to open the same topic. This bank focuses on microservices design patterns and their composition; general microservices concepts, DDD, messaging platforms, and .NET/ASP.NET Core topics have separate banks, though cross-references are noted where useful.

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

**Q1.1 [J]** What is a design pattern, and what is an architectural pattern?

**Q1.2 [J]** What is the intent of a pattern, and what are its context and forces?

**Q1.3 [M]** What are the consequences of a pattern, and why do they matter?

**Q1.4 [M]** How does a pattern differ from an implementation technology? Give an example.

**Q1.5 [M]** How does a pattern differ from an architecture style, and how do they relate?

**Q1.6 [S]** Why are patterns trade-offs rather than mandatory templates, and how would you evaluate one?

**Q1.7 [S]** What is the difference between a pattern and an anti-pattern? Give an example of each.

**Q1.8 [L] (Scenario)** A team wants to apply a pattern they read about to a service that may not need it.

- **Q1.8.1:** How would you decide whether to apply the pattern?
- **Q1.8.2:** What evidence would you require before approving adoption?

**Q1.9 [A] (Scenario)** You are governing pattern adoption across an enterprise.

- **Q1.9.1:** What governance would you put in place without blocking teams?
- **Q1.9.2:** How would you handle teams that use patterns inconsistently?

---

## 2. Service Decomposition Patterns

**Q2.1 [J]** What is decomposition by business capability, and how would you identify one?

**Q2.2 [J]** What is decomposition by subdomain, and what is a bounded context?

**Q2.3 [M]** Why should a service be owned by one team, and what problems does shared ownership cause?

**Q2.4 [M]** How do you avoid service-per-table designs, and what problems do they cause?

**Q2.5 [S]** How do you avoid service-per-entity designs, and what would you do instead?

**Q2.6 [S]** What is a distributed monolith, and how would you recognize one?

**Q2.7 [S]** What are signs that services should merge, and what are signs they should split?

**Q2.8 [S] (Scenario)** Two proposed services always change together, share one transaction, and call each other frequently.

- **Q2.8.1:** Should they be merged?
- **Q2.8.2:** What would you recommend, and what evidence would you collect first?

**Q2.9 [L] (Scenario)** You are leading service decomposition for a complex system.

- **Q2.9.1:** What techniques would you use?
- **Q2.9.2:** How would you validate the boundaries before committing?

**Q2.10 [A] (Scenario)** You are governing decomposition across an enterprise.

- **Q2.10.1:** What standards would you set?
- **Q2.10.2:** How would you detect decomposition that has gone too far?

---

## 3. Database-per-Service & Data Ownership

**Q3.1 [J]** What is the Database-per-Service pattern, and why does it matter?

**Q3.2 [M]** What is independent data ownership, and what problems does shared data cause?

**Q3.3 [M]** What is a local transaction boundary, and why is it important?

**Q3.4 [S]** Why should services not directly access another service's tables, and what would you do instead?

**Q3.5 [S]** When is data duplication appropriate, and how would you manage it?

**Q3.6 [S] (Scenario)** Two services share a database and require coordinated deployments.

- **Q3.6.1:** How would you separate ownership incrementally?
- **Q3.6.2:** What would you do first?

**Q3.7 [S] (Scenario)** A shared database prevents independent deployments.

- **Q3.7.1:** How would you separate ownership without a high-risk big-bang migration?
- **Q3.7.2:** How would you sequence the migration?

**Q3.8 [L] (Scenario)** You are designing data ownership across a platform.

- **Q3.8.1:** What would you standardize?
- **Q3.8.2:** How would you handle cross-service reads and reporting?

**Q3.9 [A] (Scenario)** You are governing data across an enterprise.

- **Q3.9.1:** What governance would you put in place?
- **Q3.9.2:** How would you handle teams that share data in ways that violate the standards?

---

## 4. Synchronous Communication & Edge Patterns

**Q4.1 [J]** What is request-response, and when would you use it?

**Q4.2 [J]** What is an API Gateway, and what responsibilities does it have?

**Q4.3 [M]** What is a Backend for Frontend, and when would you use one?

**Q4.4 [M]** What is service discovery, and how does it work?

**Q4.5 [S]** What is Gateway Aggregation, and when is it useful versus harmful?

**Q4.6 [S]** What is Gateway Routing, and what is Gateway Offloading?

**Q4.7 [S]** How does an API Gateway differ from a reverse proxy, and what about a load balancer?

**Q4.8 [S] (Scenario)** One request synchronously calls eight services, and availability declines.

- **Q4.8.1:** How would aggregation, data replication, asynchronous work, or boundary changes help?
- **Q4.8.2:** What would you change?

**Q4.9 [S] (Scenario)** A Gateway Aggregation endpoint waits for one slow optional service.

- **Q4.9.1:** How would deadlines, partial responses, and fallbacks work?
- **Q4.9.2:** What would you design?

**Q4.10 [L] (Scenario)** You are designing the edge layer for a platform.

- **Q4.10.1:** What would you centralize at the edge, and what would you leave in services?
- **Q4.10.2:** How would you keep the edge from becoming a bottleneck?

**Q4.11 [A] (Scenario)** You are governing edge patterns across an enterprise.

- **Q4.11.1:** What would you standardize, and what would you leave to teams?
- **Q4.11.2:** How would you handle teams that want different edge patterns?

---

## 5. Asynchronous Communication & Messaging Patterns

**Q5.1 [J]** What is queue-based messaging, and what is publish-subscribe?

**Q5.2 [J]** What is a domain event, and what is an integration event?

**Q5.3 [M]** What is a Competing Consumer, and when would you use one?

**Q5.4 [M]** What is asynchronous Request-Reply, and how does it work?

**Q5.5 [S]** What is request aggregation, and when would you use it?

**Q5.6 [S]** What is choreography, what is orchestration, and how do they differ?

**Q5.7 [S] (Scenario)** A choreography-based workflow forms an event cycle that no team understands.

- **Q5.7.1:** When would you introduce an orchestrator?
- **Q5.7.2:** What would you change?

**Q5.8 [S] (Scenario)** A central orchestrator has become a business-logic god service.

- **Q5.8.1:** Which decisions should move back to participating services?
- **Q5.8.2:** How would you rebalance responsibilities?

**Q5.9 [L] (Scenario)** You are designing asynchronous communication for a system.

- **Q5.9.1:** What standards would you set?
- **Q5.9.2:** How would you handle ordering, delivery, and schema evolution?

**Q5.10 [A] (Scenario)** You are governing messaging patterns across an enterprise.

- **Q5.10.1:** What governance would you put in place?
- **Q5.10.2:** How would you measure compliance?

---

## 6. Resilience Patterns

**Q6.1 [J]** What is a timeout, and why is it important?

**Q6.2 [J]** What is a retry, what is backoff, and what is jitter?

**Q6.3 [M]** What is a Circuit Breaker, and how does it work?

**Q6.4 [M]** What is a Bulkhead, and when would you use one?

**Q6.5 [S]** What is fallback, and what is graceful degradation?

**Q6.6 [S]** How do Timeout, Retry, Circuit Breaker, and Bulkhead differ, and when would you use each?

**Q6.7 [S]** Why can retries make an outage worse, and what would you do about it?

**Q6.8 [S] (Scenario)** Retries exist in the client, gateway, service mesh, and service code, causing a traffic storm.

- **Q6.8.1:** Where should retry ownership live?
- **Q6.8.2:** How would you fix the amplification?

**Q6.9 [S] (Scenario)** A Circuit Breaker opens because of caller timeouts even though the dependency still completes work.

- **Q6.9.1:** How would timeout and cancellation semantics change?
- **Q6.9.2:** What would you fix?

**Q6.10 [S]** What is an end-to-end timeout budget, and how would you set one?

**Q6.11 [S]** What is retry amplification, and how would you prevent it?

**Q6.12 [S]** What is Circuit Breaker placement, and where should it be?

**Q6.13 [S]** What is Bulkhead capacity, and how would you size it?

**Q6.14 [S]** What is Queue-Based Load Leveling, and when would you use it?

**Q6.15 [S]** What are adaptive concurrency limits?

**Q6.16 [S]** What is graceful degradation by feature priority, and how would you implement it?

**Q6.17 [S]** What is backpressure, and how would you implement it?

**Q6.18 [S]** What is rate limiting, and what is load shedding?

**Q6.19 [S] (Scenario)** Queue producers overwhelm consumers until storage and processing lag become unsafe.

- **Q6.19.1:** How would backpressure and load shedding apply?
- **Q6.19.2:** What would you change?

**Q6.20 [S] (Scenario)** A Service Mesh retry duplicates non-idempotent operations.

- **Q6.20.1:** Which policy belongs in application-aware code instead?
- **Q6.20.2:** What would you change?

**Q6.21 [S] (Scenario)** A noncritical recommendation service outage prevents checkout.

- **Q6.21.1:** How would Bulkhead and graceful-degradation patterns isolate it?
- **Q6.21.2:** What would you change?

**Q6.22 [L] (Scenario)** You are composing resilience patterns across a system.

- **Q6.22.1:** How would you decide which patterns live where?
- **Q6.22.2:** How would you test the composition?

**Q6.23 [A] (Scenario)** You are governing resilience across an enterprise.

- **Q6.23.1:** What would you enforce, and what would you recommend?
- **Q6.23.2:** How would you measure effectiveness?

---

## 7. Consistency, Saga & Workflow Patterns

**Q7.1 [J]** What is a local ACID transaction, and what can it cover?

**Q7.2 [J]** What is eventual consistency, and when is it acceptable?

**Q7.3 [M]** What is an idempotent operation, and why is it important?

**Q7.4 [S]** What is the difference between strong and eventual consistency, and how would you choose?

**Q7.5 [S] (Scenario)** An order is committed to the database, but the event announcing it is never published.

- **Q7.5.1:** Which pattern closes this failure window?
- **Q7.5.2:** How would you implement it?

**Q7.6 [S]** What is a Saga, and how does it work?

**Q7.7 [S]** What is Saga choreography, and what is Saga orchestration?

**Q7.8 [S]** What is a Compensating Transaction, and when would you use one?

**Q7.9 [S]** What is the Transactional Outbox, and how would you implement it?

**Q7.10 [S]** What is an Inbox, and what is deduplication?

**Q7.11 [S]** What is an Idempotent Consumer, and how would you implement one?

**Q7.12 [S] (Scenario)** Checkout spans order, inventory, payment, and shipping services.

- **Q7.12.1:** Would you use Saga choreography or orchestration, and what owns workflow state?
- **Q7.12.2:** What would you choose, and why?

**Q7.13 [S] (Scenario)** Payment succeeds, but inventory reservation fails.

- **Q7.13.1:** What compensation is valid?
- **Q7.13.2:** Which actions may require manual recovery?

**Q7.14 [S] (Scenario)** A Saga times out while one participant is still processing.

- **Q7.14.1:** How would you handle late responses and duplicate compensation?
- **Q7.14.2:** What would you change?

**Q7.15 [S] (Scenario)** The business asks for an immediate rollback across five services.

- **Q7.15.1:** How would you distinguish technical rollback from compensating business actions?
- **Q7.15.2:** What would you recommend?

**Q7.16 [S] (Scenario)** A long-running onboarding process takes days and includes human approval.

- **Q7.16.1:** How would a Process Manager persist state and resume safely?
- **Q7.16.2:** What would you design?

**Q7.17 [S]** What is workflow state ownership, and why does it matter?

**Q7.18 [S]** What are forward actions, and what are compensations?

**Q7.19 [S]** What is business failure, and what is technical failure, and how would you handle each?

**Q7.20 [S]** How would you handle timeouts and stuck workflows?

**Q7.21 [S]** How would you handle concurrent and duplicate responses?

**Q7.22 [S]** What are manual recovery paths, and when are they needed?

**Q7.23 [S]** What is Saga observability, and what would you monitor?

**Q7.24 [L] (Scenario)** You are designing a Saga for a complex workflow.

- **Q7.24.1:** How would you choose choreography versus orchestration?
- **Q7.24.2:** How would you design compensation and recovery?

**Q7.25 [A] (Scenario)** You are governing Saga patterns across an enterprise.

- **Q7.25.1:** What conventions would you standardize?
- **Q7.25.2:** How would you measure operational health?

---

## 8. Transactional Messaging & Delivery Semantics

**Q8.1 [S]** What is the dual-write failure window, and how would you close it?

**Q8.2 [S]** What is Outbox storage, and what is an Outbox relay?

**Q8.3 [S]** What is a Polling Publisher, and what is transaction-log tailing?

**Q8.4 [S]** What is an Inbox processing transaction?

**Q8.5 [S]** What are retention and cleanup, and how would you manage them?

**Q8.6 [S]** What is publication ordering, and when does it matter?

**Q8.7 [S] (Scenario)** An Outbox publisher crashes after sending a message but before marking it published.

- **Q8.7.1:** What duplicate behavior must the consumer handle?
- **Q8.7.2:** What would you change?

**Q8.8 [S] (Scenario)** The message broker is unavailable after a local transaction commits.

- **Q8.8.1:** How should the service continue and recover?
- **Q8.8.2:** What would you implement?

**Q8.9 [S] (Scenario)** An Outbox table grows continuously and publishing falls behind.

- **Q8.9.1:** How would you address indexing, polling, batching, retention, and ordering?
- **Q8.9.2:** What would you change?

**Q8.10 [S]** What is at-most-once delivery, and what is at-least-once delivery?

**Q8.11 [S]** What are the practical limits of exactly-once claims?

**Q8.12 [S]** What is deduplication scope, and what is deduplication retention?

**Q8.13 [S]** What is an idempotent side effect, and how would you implement one?

**Q8.14 [S]** What is message ordering by partition key, and when would you use it?

**Q8.15 [S] (Scenario)** Messages for the same account arrive out of order.

- **Q8.15.1:** How would partitioning, sequence numbers, and business rules shape the solution?
- **Q8.15.2:** What would you change?

**Q8.16 [S] (Scenario)** A broker redelivers a payment event, and a customer is charged twice.

- **Q8.16.1:** How would Inbox, idempotency keys, and business constraints protect the operation?
- **Q8.16.2:** What would you change?

**Q8.17 [L] (Scenario)** You are designing transactional messaging across a system.

- **Q8.17.1:** How would you handle publication, ordering, and failure?
- **Q8.17.2:** What would you standardize?

**Q8.18 [A] (Scenario)** You are governing transactional messaging across an enterprise.

- **Q8.18.1:** What standards would you set?
- **Q8.18.2:** How would you audit adherence?

**Q8.19 [S]** What is a retry queue, and what is a Dead-Letter Queue?

**Q8.20 [S]** What is poison-message handling, and how would you implement it?

**Q8.21 [S]** What is message expiration?

**Q8.22 [S]** What is an idempotency key, and how would you use one?

**Q8.23 [S]** What is a correlation ID, and what is a causation ID?

**Q8.24 [S] (Scenario)** A poison message fails every retry and blocks its partition.

- **Q8.24.1:** How would retry queues, dead-letter handling, and operator workflows work?
- **Q8.24.2:** What would you implement?

**Q8.25 [S] (Scenario)** A Dead-Letter Queue contains sensitive payloads and broad operator access.

- **Q8.25.1:** How would retention, encryption, redaction, and authorization apply?
- **Q8.25.2:** What would you change?

**Q8.26 [L] (Scenario)** You are designing messaging reliability across a platform.

- **Q8.26.1:** What patterns would you standardize?
- **Q8.26.2:** How would you measure effectiveness?

**Q8.27 [A] (Scenario)** You are governing messaging across an enterprise.

- **Q8.27.1:** What would you enforce, and what would you recommend?
- **Q8.27.2:** How would you handle teams that resist?

---

## 9. Event-Driven Architecture, Event Sourcing & CQRS

**Q9.1 [S]** What is Event Notification, and what is Event-Carried State Transfer, and how do they differ?

**Q9.2 [S]** What is an eventual-consistency read model, and how would you build one?

**Q9.3 [S]** What is event schema evolution, and how would you manage it?

**Q9.4 [S]** What is event replay, and when would you use it?

**Q9.5 [S]** How would you avoid event chains becoming hidden orchestration?

**Q9.6 [S] (Scenario)** Event-Carried State Transfer produces large payloads and high broker cost.

- **Q9.6.1:** How would you choose the minimum stable contract?
- **Q9.6.2:** What would you change?

**Q9.7 [S] (Scenario)** A materialized view misses one event and remains silently incorrect.

- **Q9.7.1:** How would you detect, replay, or rebuild it?
- **Q9.7.2:** What would you change?

**Q9.8 [S]** What is Event Sourcing, and how does it differ from state storage?

**Q9.9 [S]** What is aggregate rehydration, and what is a snapshot?

**Q9.10 [S]** What is event upcasting, and what is versioning?

**Q9.11 [S]** What is projection rebuilding, and when would you use it?

**Q9.12 [S]** What is the audit benefit of Event Sourcing, and what is temporal query?

**Q9.13 [S]** What are the operational and modeling costs of Event Sourcing?

**Q9.14 [S]** What is the difference between Event Sourcing and Domain Events, and how do they relate?

**Q9.15 [S] (Scenario)** Teams want Event Sourcing mainly for audit history.

- **Q9.15.1:** What simpler alternatives should be evaluated first?
- **Q9.15.2:** What would you recommend?

**Q9.16 [S]** What is CQRS, and how does it work?

**Q9.17 [S]** What is independent read optimization, and how would you implement it?

**Q9.18 [S]** What is a stale read model, and how would you handle it?

**Q9.19 [S]** What is a read-model rebuild, and when would you need it?

**Q9.20 [S]** What is CQRS without Event Sourcing, and when would you use it?

**Q9.21 [S]** When is CRUD simpler, and what factors matter?

**Q9.22 [S] (Scenario)** A CQRS read model is fast but several minutes stale during peak load.

- **Q9.22.1:** How would you balance freshness, throughput, and user expectations?
- **Q9.22.2:** What would you change?

**Q9.23 [S] (Scenario)** A bounded context is simple CRUD.

- **Q9.23.1:** Should it adopt CQRS, Event Sourcing, and a message broker?
- **Q9.23.2:** What would you recommend?

**Q9.24 [L] (Scenario)** You are designing event-driven architecture across a system.

- **Q9.24.1:** How would you balance event notification against state transfer?
- **Q9.24.2:** How would you keep event chains understandable?

**Q9.25 [L] (Scenario)** You are designing Event Sourcing for a domain.

- **Q9.25.1:** How would you handle projections, snapshots, and schema evolution?
- **Q9.25.2:** How would you keep the design operable?

**Q9.26 [L] (Scenario)** You are designing CQRS for a complex domain.

- **Q9.26.1:** How would you separate command and query paths?
- **Q9.26.2:** How would you handle consistency between the two?

**Q9.27 [A] (Scenario)** You are governing Event Sourcing and CQRS adoption.

- **Q9.27.1:** Where would you allow them, and where would you discourage them?
- **Q9.27.2:** How would you measure whether they are helping?

**Q9.28 [A] (Scenario)** You are governing event-driven patterns across an enterprise.

- **Q9.28.1:** What governance would you put in place?
- **Q9.28.2:** How would you handle teams that resist?

---

## 10. Cross-Service Query & Data Patterns

**Q10.1 [S]** What is API Composition, and when would you use it?

**Q10.2 [S]** What is a CQRS read model, and how does it work?

**Q10.3 [S]** What is a Materialized View, and when would you use one?

**Q10.4 [S]** What is data replication through events?

**Q10.5 [S]** What is Change Data Capture, and how does it work?

**Q10.6 [S] (Scenario)** A reporting page needs data from twelve services.

- **Q10.6.1:** Would you choose API Composition, CQRS projections, CDC, or an analytical store?
- **Q10.6.2:** What would you choose, and why?

**Q10.7 [S] (Scenario)** A materialized view misses one event and remains silently incorrect.

- **Q10.7.1:** How would you detect, replay, or rebuild it?
- **Q10.7.2:** What would you change?

**Q10.8 [S] (Scenario)** A CQRS read model is fast but several minutes stale during peak load.

- **Q10.8.1:** How would you balance freshness, throughput, and user expectations?
- **Q10.8.2:** What would you change?

**Q10.9 [L] (Scenario)** You are designing cross-service queries across a system.

- **Q10.9.1:** When would you use API composition versus a read model versus CDC?
- **Q10.9.2:** How would you handle eventual consistency?

**Q10.10 [A] (Scenario)** You are governing query patterns across an enterprise.

- **Q10.10.1:** What standards would you set?
- **Q10.10.2:** How would you measure compliance?

---

## 11. Observability Patterns

**Q11.1 [J]** What is centralized logging, and why is it important?

**Q11.2 [J]** What is a correlation ID, and how would you use one?

**Q11.3 [M]** What is distributed tracing, and how does it work?

**Q11.4 [M]** What is a health check, and how does it support orchestration?

**Q11.5 [S]** How do correlation and causation IDs differ, and when would you use each?

**Q11.6 [S] (Scenario)** Distributed traces end at the broker.

- **Q11.6.1:** How would correlation and causation context cross asynchronous boundaries?
- **Q11.6.2:** What would you change?

**Q11.7 [S]** What is log aggregation, and why is it important?

**Q11.8 [S]** What are application metrics, and what would you measure?

**Q11.9 [S]** What is audit logging, and how does it differ from operational logging?

**Q11.10 [S]** What is deployment correlation, and why is it important?

**Q11.11 [L] (Scenario)** You are designing observability across a system.

- **Q11.11.1:** What would you standardize across logs, metrics, and traces?
- **Q11.11.2:** How would you keep the design consistent across services?

**Q11.12 [A] (Scenario)** You are governing observability across an enterprise.

- **Q11.12.1:** What would you enforce, and what would you recommend?
- **Q11.12.2:** How would you measure effectiveness?

---

## 12. Security Patterns

**Q12.1 [S]** What is edge authentication, and where should it happen?

**Q12.2 [S]** What is token relay, and when would you use it?

**Q12.3 [S]** What is service-to-service identity, and how would you implement it?

**Q12.4 [S]** What is Gateway authorization versus service authorization, and where should each happen?

**Q12.5 [S]** What is secret management, and what is certificate management?

**Q12.6 [S] (Scenario)** A valid user token is blindly forwarded through every service.

- **Q12.6.1:** How would audience, scope, delegation, and service identity be enforced?
- **Q12.6.2:** What would you change?

**Q12.7 [S] (Scenario)** An API Gateway authorizes requests, but an internal service can be called directly.

- **Q12.7.1:** Where must authorization be enforced?
- **Q12.7.2:** What would you change?

**Q12.8 [S] (Scenario)** A tenant filter is missing in one consumer and cross-tenant data is updated.

- **Q12.8.1:** Which defense-in-depth controls belong in message, application, and database layers?
- **Q12.8.2:** What would you change?

**Q12.9 [S]** What is zero-trust service identity?

**Q12.10 [S]** What is Backend for Frontend for browser security?

**Q12.11 [S]** What is a Policy Decision Point, and what is a Policy Enforcement Point?

**Q12.12 [S]** What is tenant isolation?

**Q12.13 [S]** What is audit-event design?

**Q12.14 [S] (Scenario)** A Backend for Frontend stores browser tokens insecurely.

- **Q12.14.1:** How would secure cookies and server-side token handling change the design?
- **Q12.14.2:** What would you change?

**Q12.15 [L] (Scenario)** You are designing security architecture patterns across a system.

- **Q12.15.1:** How would you balance central policy against domain-owned authorization?
- **Q12.15.2:** How would you design incident containment?

**Q12.16 [A] (Scenario)** You are governing security across an enterprise.

- **Q12.16.1:** What governance would you put in place?
- **Q12.16.2:** How would you measure effectiveness?

---

## 13. Deployment, Runtime & Service Mesh Patterns

**Q13.1 [S]** What is Service Instance per Container, and when would you use it?

**Q13.2 [S]** What is a Sidecar, and what is an Ambassador?

**Q13.3 [S]** What is a Service Registry, and how does it work?

**Q13.4 [S]** What is a health-check endpoint, and how does it support orchestration?

**Q13.5 [S]** What is externalized configuration, and why is it important?

**Q13.6 [S] (Scenario)** A Service Mesh adds measurable latency to every call.

- **Q13.6.1:** What security and operational value would justify keeping it?
- **Q13.6.2:** What would you recommend?

**Q13.7 [S] (Scenario)** A proposed Service Mesh duplicates gateway and application resilience behavior.

- **Q13.7.1:** How would you assign clear responsibilities?
- **Q13.7.2:** What would you do?

**Q13.8 [S]** What is traffic policy, and what is mutual TLS?

**Q13.9 [S]** What is observability at the transport layer?

**Q13.10 [S]** What is application resilience, and what is mesh resilience, and how do they differ?

**Q13.11 [S]** What are the added latency and operational complexity of a Service Mesh?

**Q13.12 [S]** What is the difference between a Service Mesh and an API Gateway?

**Q13.13 [L] (Scenario)** You are deciding whether to adopt a Service Mesh.

- **Q13.13.1:** What evidence would justify adoption?
- **Q13.13.2:** What alternatives would you evaluate?

**Q13.14 [L] (Scenario)** You are designing runtime patterns across a platform.

- **Q13.14.1:** What would you standardize across sidecars, service registry, and configuration?
- **Q13.14.2:** How would you balance runtime capabilities against team autonomy?

**Q13.15 [A] (Scenario)** You are governing deployment and runtime patterns across an enterprise.

- **Q13.15.1:** What governance would you put in place?
- **Q13.15.2:** How would you measure effectiveness?

---

## 14. Cell-Based, Multi-Tenant & Boundary Patterns

**Q14.1 [S]** What is a cell, and what is an isolated workload cell?

**Q14.2 [S]** What is blast-radius reduction, and how do cells help?

**Q14.3 [S]** What is cell routing, and how would you implement it?

**Q14.4 [S]** What is capacity and rebalancing, and how would you handle it?

**Q14.5 [S]** What are shared control-plane risks?

**Q14.6 [S] (Scenario)** One noisy tenant exhausts shared service capacity.

- **Q14.6.1:** Would quotas, bulkheads, or cell isolation provide the right boundary?
- **Q14.6.2:** What would you choose?

**Q14.7 [S]** What is a shared service with tenant partitioning?

**Q14.8 [S]** What are tenant-isolated services, and what are cells?

**Q14.9 [S]** What are noisy-neighbor controls?

**Q14.10 [S]** What is tenant-aware routing?

**Q14.11 [S]** What is data-isolation enforcement?

**Q14.12 [S]** What is a Bounded Context, and how does it guide boundaries?

**Q14.13 [S]** What is an Anti-Corruption Layer, and when would you use one?

**Q14.14 [S]** What is a Published Language, and what is an Open Host Service?

**Q14.15 [S]** What is a Shared Kernel, and what are the trade-offs?

**Q14.16 [S] (Scenario)** Sales and Support use different meanings of `Customer`.

- **Q14.16.1:** How would bounded contexts and an Anti-Corruption Layer prevent one shared model?
- **Q14.16.2:** What would you design?

**Q14.17 [S] (Scenario)** A frequently changing vendor API leaks through several services.

- **Q14.17.1:** Where should translation and compatibility logic live?
- **Q14.17.2:** What would you change?

**Q14.18 [L] (Scenario)** You are designing cell-based architecture for a platform.

- **Q14.18.1:** How would you partition cells and route traffic?
- **Q14.18.2:** How would you handle rebalancing and shared control planes?

**Q14.19 [L] (Scenario)** You are designing multi-tenant patterns across a platform.

- **Q14.19.1:** Where would you use shared services versus isolated services versus cells?
- **Q14.19.2:** How would you enforce tenant isolation?

**Q14.20 [A] (Scenario)** You are governing boundaries and multi-tenancy across an enterprise.

- **Q14.20.1:** What governance would you put in place?
- **Q14.20.2:** How would you measure effectiveness?

---

## 15. Migration & Modernization Patterns

**Q15.1 [J]** What is the Strangler Fig pattern, and how does it work?

**Q15.2 [J]** What is an Anti-Corruption Layer, and why would you use one?

**Q15.3 [M]** What is incremental extraction from a monolith, and how would you sequence it?

**Q15.4 [S]** What is Branch by Abstraction, and when would you use it?

**Q15.5 [S] (Scenario)** A legacy monolith must be decomposed while features continue shipping.

- **Q15.5.1:** How would Strangler Fig, Anti-Corruption Layer, and data migration work together?
- **Q15.5.2:** What would you do first?

**Q15.6 [S]** What is Strangler routing?

**Q15.7 [S]** What is data synchronization during coexistence?

**Q15.8 [S]** How would you recombine incorrectly split services?

**Q15.9 [S] (Scenario)** A modular monolith needs independent scaling for one capability.

- **Q15.9.1:** What evidence and migration pattern justify extracting it?
- **Q15.9.2:** What would you recommend?

**Q15.10 [L] (Scenario)** You are designing a migration architecture across a system.

- **Q15.10.1:** How would you sequence the phases?
- **Q15.10.2:** How would you measure progress and risk?

**Q15.11 [L] (Scenario)** You are planning an evolutionary modernization across a platform.

- **Q15.11.1:** How would you sequence boundaries, data movement, contracts, and rollback?
- **Q15.11.2:** How would you keep the system shippable throughout?

**Q15.12 [A] (Scenario)** You are governing modernization across an enterprise.

- **Q15.12.1:** What governance would you put in place?
- **Q15.12.2:** How would you handle teams that cannot move at the same pace?

---

## 16. Anti-Patterns & Boundary Quality

**Q16.1 [J]** What is a distributed monolith, and why is it a problem?

**Q16.2 [M]** What is a long chain of synchronous calls, and why is it dangerous?

**Q16.3 [M]** What are chatty services, and how would you fix them?

**Q16.4 [S]** What is a shared database as permanent integration, and what problems does it cause?

**Q16.5 [S]** What is a shared domain-model package, and what coupling does it create?

**Q16.6 [S]** What is a microservice per technical layer, and why is it an anti-pattern?

**Q16.7 [S] (Scenario)** A service only forwards requests and owns no data or behavior.

- **Q16.7.1:** What evidence would justify keeping it?
- **Q16.7.2:** What would you recommend?

**Q16.8 [S] (Scenario)** Several services share the same NuGet package containing domain entities.

- **Q16.8.1:** What coupling does this create, and what should be shared instead?
- **Q16.8.2:** What would you change?

**Q16.9 [S]** What is business capability alignment, and what is language alignment?

**Q16.10 [S]** What is data ownership, and what is transaction ownership?

**Q16.11 [S]** What is team ownership, and what is deployment ownership?

**Q16.12 [S]** What is change coupling, and how would you measure it?

**Q16.13 [S] (Scenario)** Two proposed services always change together, share one transaction, and call each other frequently.

- **Q16.13.1:** Should they be merged?
- **Q16.13.2:** What would you recommend?

**Q16.14 [L] (Scenario)** You are evaluating boundary quality across a system.

- **Q16.14.1:** What would you look for?
- **Q16.14.2:** How would you intervene when boundaries are poor?

**Q16.15 [L] (Scenario)** You are identifying and fixing anti-patterns across a codebase.

- **Q16.15.1:** How would you prioritize what to fix?
- **Q16.15.2:** How would you measure improvement?

**Q16.16 [A] (Scenario)** You are preventing anti-patterns across an enterprise.

- **Q16.16.1:** What governance would you put in place?
- **Q16.16.2:** How would you handle teams that resist?

---

## 17. Performance, Scalability & Cost

**Q17.1 [S]** What are chatty communications, and how would you reduce them?

**Q17.2 [S]** What is fan-out, and what is tail latency?

**Q17.3 [S]** What is a hot partition, and how would you handle one?

**Q17.4 [S]** What is queue lag, and how would you reduce it?

**Q17.5 [S]** What is cache invalidation?

**Q17.6 [S]** What is serialization cost, and what is payload cost?

**Q17.7 [S]** What are connection-pool limits?

**Q17.8 [S] (Scenario)** A celebrity user creates a hot partition in an event stream.

- **Q17.8.1:** How would keys, sharding, and workload isolation change?
- **Q17.8.2:** What would you change?

**Q17.9 [S] (Scenario)** A global Gateway becomes the bottleneck and a single failure domain.

- **Q17.9.1:** How would you partition and deploy the edge layer?
- **Q17.9.2:** What would you change?

**Q17.10 [S] (Scenario)** Competing consumers increase throughput but break per-customer ordering.

- **Q17.10.1:** How would you partition work safely?
- **Q17.10.2:** What would you change?

**Q17.11 [S]** What is infrastructure cost, and what is operational cost?

**Q17.12 [S]** What is cognitive complexity, and how would you measure it?

**Q17.13 [S]** What is incident diagnosis cost?

**Q17.14 [S]** What is delivery autonomy gained?

**Q17.15 [S]** What does evidence before standardization mean?

**Q17.16 [S] (Scenario)** Operational cost is rising faster than product value.

- **Q17.16.1:** How would you identify patterns and services to simplify or consolidate?
- **Q17.16.2:** What would you do?

**Q17.17 [S] (Scenario)** A company has hundreds of services but every release requires coordination.

- **Q17.17.1:** Which boundary, contract, and data patterns would you revisit?
- **Q17.17.2:** What would you change?

**Q17.18 [L] (Scenario)** You are optimizing performance across a platform.

- **Q17.18.1:** How would you identify the biggest bottlenecks?
- **Q17.18.2:** How would you sequence the optimizations?

**Q17.19 [L] (Scenario)** You are evaluating pattern cost across a system.

- **Q17.19.1:** How would you weigh the cost of each pattern against its value?
- **Q17.19.2:** How would you communicate that trade-off?

**Q17.20 [A] (Scenario)** You are governing pattern adoption based on cost across an enterprise.

- **Q17.20.1:** What criteria would you use?
- **Q17.20.2:** How would you handle teams that want to adopt costly patterns?

**Q17.21 [A] (Scenario)** You are governing performance across an enterprise.

- **Q17.21.1:** What standards would you set?
- **Q17.21.2:** How would you measure effectiveness?

---

## 18. .NET Implementations

**Q18.1 [S] (Scenario)** How would you implement an API Gateway or BFF with YARP?

- **Q18.1.1:** What would you configure?
- **Q18.1.2:** When would YARP be appropriate versus another gateway?

**Q18.2 [S]** How does `IHttpClientFactory` support resilience handlers?

**Q18.3 [S] (Scenario)** How would you implement a background service message consumer?

- **Q18.3.1:** What would you handle?
- **Q18.3.2:** How should it create DI scopes?

**Q18.4 [S] (Scenario)** How would you implement an Outbox with EF Core?

- **Q18.4.1:** What would you ensure about atomicity?
- **Q18.4.2:** How would you handle publication and cleanup?

**Q18.5 [S]** How does OpenTelemetry propagate trace context through HTTP and messaging?

**Q18.6 [S]** How do health checks support orchestration?

**Q18.7 [S]** What should `ProblemDetails` standardize?

**Q18.8 [S]** When should a .NET team use a messaging framework instead of building consumers directly?

**Q18.9 [S]** How should cancellation and timeout budgets propagate through .NET services?

**Q18.10 [L] (Scenario)** You are standardizing .NET microservice implementation across a platform.

- **Q18.10.1:** What would you standardize across HTTP clients, health checks, and messaging?
- **Q18.10.2:** How would you handle teams that need to deviate?

**Q18.11 [A] (Scenario)** You are governing .NET patterns across a platform.

- **Q18.11.1:** What would you enforce, and what would you recommend?
- **Q18.11.2:** How would you measure effectiveness?

---

## 19. Pattern Selection & Architecture-Style Decisions

**Q19.1 [S]** When would you use a local transaction, and when would you use a Saga?

**Q19.2 [S]** When would you use orchestration, and when would you use choreography?

**Q19.3 [S]** When would you use Event Notification, and when would you use Event-Carried State Transfer?

**Q19.4 [S]** When would you use human reconciliation, and when would you use automatic compensation?

**Q19.5 [S]** How do simplicity and debuggability affect the choice?

**Q19.6 [S] (Scenario)** Checkout spans order, inventory, payment, and shipping services.

- **Q19.6.1:** Would you use Saga choreography or orchestration, and what owns workflow state?
- **Q19.6.2:** What would you choose?

**Q19.7 [S] (Scenario)** A choreography-based workflow forms an event cycle that no team understands.

- **Q19.7.1:** When would you introduce an orchestrator?
- **Q19.7.2:** What would you recommend?

**Q19.8 [S]** When would you use a synchronous API versus asynchronous messaging versus an event stream versus batch transfer versus Change Data Capture?

**Q19.9 [S]** What are latency, availability, and coupling trade-offs, and how would you evaluate them?

**Q19.10 [S] (Scenario)** One request synchronously calls eight services, and availability declines.

- **Q19.10.1:** How would aggregation, data replication, asynchronous work, or boundary changes help?
- **Q19.10.2:** What would you change?

**Q19.11 [S]** When would you use API Composition, a materialized view, CQRS, Event Sourcing, or a shared analytical platform?

**Q19.12 [S]** What are freshness and ownership trade-offs?

**Q19.13 [S] (Scenario)** A reporting page needs data from twelve services.

- **Q19.13.1:** Would you choose API Composition, CQRS projections, CDC, or an analytical store?
- **Q19.13.2:** What would you choose?

**Q19.14 [S] (Scenario)** Teams want Event Sourcing mainly for audit history.

- **Q19.14.1:** What simpler alternatives should be evaluated first?
- **Q19.14.2:** What would you recommend?

**Q19.15 [S]** When would you choose a modular monolith versus microservices?

**Q19.16 [S]** When would you choose request-response versus event-driven architecture?

**Q19.17 [S]** When is CQRS justified, and when is Event Sourcing justified?

**Q19.18 [S]** When would you use cell-based architecture?

**Q19.19 [S] (Scenario)** A modular monolith needs independent scaling for one capability.

- **Q19.19.1:** What evidence and migration pattern justify extracting it?
- **Q19.19.2:** What would you recommend?

**Q19.20 [S] (Scenario)** A company has hundreds of services but every release requires coordination.

- **Q19.20.1:** Which boundary, contract, and data patterns would you revisit?
- **Q19.20.2:** What would you do?

**Q19.21 [L] (Scenario)** You are making architecture-style decisions for a system.

- **Q19.21.1:** How would you document the decisions and trade-offs?
- **Q19.21.2:** How would you handle disagreement within the team?

**Q19.22 [A] (Scenario)** You are governing architecture style across an enterprise.

- **Q19.22.1:** What governance would you put in place?
- **Q19.22.2:** How would you handle teams that resist the guidance?

---

## 20. Enterprise Architecture, Governance & Outcomes

**Q20.1 [S]** What is a business capability, and what is a bounded context?

**Q20.2 [S]** What is team ownership, and how does Conway's Law apply?

**Q20.3 [S]** What is data ownership, and what is dependency direction?

**Q20.4 [S]** What is an external-system Anti-Corruption Layer?

**Q20.5 [S] (Scenario)** Sales and Support use different meanings of `Customer`.

- **Q20.5.1:** How would bounded contexts and an Anti-Corruption Layer prevent one shared model?
- **Q20.5.2:** What would you design?

**Q20.6 [S]** What is API Gateway topology, and what is BFF topology?

**Q20.7 [S]** What are synchronous standards, and what are asynchronous standards?

**Q20.8 [S]** What is an event backbone, and what is schema governance?

**Q20.9 [S]** What is a workflow orchestration platform?

**Q20.10 [S]** What is partner integration?

**Q20.11 [S] (Scenario)** A global Gateway becomes the bottleneck and a single failure domain.

- **Q20.11.1:** How would you partition and deploy the edge layer?
- **Q20.11.2:** What would you change?

**Q20.12 [S]** What is a contract compatibility policy?

**Q20.13 [S]** What is a pattern reference implementation?

**Q20.14 [S]** What is an architecture decision record?

**Q20.15 [S]** What are reliability guardrails, and what are security guardrails?

**Q20.16 [S]** What is exception ownership, and what is lifecycle ownership?

**Q20.17 [S] (Scenario)** Platform teams want one mandatory Saga framework for all workflows.

- **Q20.17.1:** Which complexity and recovery requirements justify an exception?
- **Q20.17.2:** What would you recommend?

**Q20.18 [S]** What is capability-first extraction?

**Q20.19 [S]** What is Strangler Fig rollout?

**Q20.20 [S]** What is data ownership transition?

**Q20.21 [S]** What is coexistence, and what is rollback?

**Q20.22 [S]** How would you prevent a distributed monolith during migration?

**Q20.23 [S]** What is team autonomy, and how would you measure it?

**Q20.24 [S]** What is change lead time, and how would you measure it?

**Q20.25 [S]** What is reliability, and what is blast radius?

**Q20.26 [S]** What is operability, security, and cost in the context of architecture outcomes?

**Q20.27 [S]** How do you measure whether a microservices pattern improved the system?

**Q20.28 [S] (Scenario)** Operational cost is rising faster than product value.

- **Q20.28.1:** How would you identify patterns and services to simplify or consolidate?
- **Q20.28.2:** What would you do?

**Q20.29 [L] (Scenario)** You are designing an enterprise boundary map.

- **Q20.29.1:** How would you map domains, teams, data, and dependencies?
- **Q20.29.2:** How would you sequence adoption?

**Q20.30 [L] (Scenario)** You are designing integration architecture across a platform.

- **Q20.30.1:** How would you standardize synchronous and asynchronous integration?
- **Q20.30.2:** How would you handle teams with different integration needs?

**Q20.31 [L] (Scenario)** You are designing data and consistency architecture across a system.

- **Q20.31.1:** How would you handle cross-service reporting and consistency?
- **Q20.31.2:** How would you manage data lifecycle and deletion?

**Q20.32 [L] (Scenario)** You are designing reliability architecture across a platform.

- **Q20.32.1:** How would you design timeout budgets, retry ownership, bulkheads, and cells?
- **Q20.32.2:** How would you handle multi-region failure?

**Q20.33 [L] (Scenario)** You are designing security architecture across a system.

- **Q20.33.1:** How would you design edge identity, service identity, and tenant isolation?
- **Q20.33.2:** How would you balance central policy against local enforcement?

**Q20.34 [L] (Scenario)** You are designing platform architecture across a platform.

- **Q20.34.1:** How would you design service discovery, traffic management, messaging, and observability as platform capabilities?
- **Q20.34.2:** How would you govern platform adoption?

**Q20.35 [L] (Scenario)** You are governing patterns across an enterprise.

- **Q20.35.1:** What governance would you put in place?
- **Q20.35.2:** How would you balance consistency against team autonomy?

**Q20.36 [L] (Scenario)** You are designing a migration architecture for a large system.

- **Q20.36.1:** How would you sequence capability extraction and data movement?
- **Q20.36.2:** How would you prevent a distributed monolith during migration?

**Q20.37 [L] (Scenario)** You are defining architecture outcomes across a platform.

- **Q20.37.1:** What outcomes would you measure?
- **Q20.37.2:** How would you avoid vanity metrics?

**Q20.38 [A] (Scenario)** You are measuring architecture success across an enterprise.

- **Q20.38.1:** What outcomes would you measure?
- **Q20.38.2:** How would you handle teams that resist measurement?

**Q20.39 [A] (Scenario)** You are building a governance model across an enterprise.

- **Q20.39.1:** What would you standardize, and what would you leave to teams?
- **Q20.39.2:** How would you evolve the model over time?

---

## 21. Code Reading & Debugging

For each snippet: state what the code does, identify what is wrong or risky, and propose the fix.

**Q21.1 [S] (Code)** What is wrong with this code, and how would you fix it?

```csharp
public async Task Handle(PlaceOrderCommand command)
{
    var order = new Order(command.Items);
    _dbContext.Orders.Add(order);
    await _dbContext.SaveChangesAsync();
    await _eventPublisher.PublishAsync(new OrderPlacedEvent(order.Id));
}
```

- **Q21.1.1:** Which pattern closes the failure window?

**Q21.2 [S] (Code)** What is wrong with this consumer?

```csharp
public async Task Handle(PaymentReceivedEvent evt)
{
    var order = await _repository.GetByIdAsync(evt.OrderId);
    order.MarkAsPaid();
    await _repository.SaveAsync(order);
}
```

- **Q21.2.1:** What happens if the message is redelivered?

**Q21.3 [S] (Code)** What is wrong with this Outbox publisher?

```csharp
public async Task PublishOutboxAsync()
{
    var messages = await _db.Outbox.Where(m => !m.Published).ToListAsync();
    foreach (var message in messages)
    {
        await _broker.PublishAsync(message);
        message.Published = true;
        await _db.SaveChangesAsync();
    }
}
```

- **Q21.3.1:** What duplicate behavior must the consumer handle?

**Q21.4 [S] (Code)** What is wrong with this interaction pattern?

```csharp
var customer = await _customerService.GetAsync(id);
var orders = await _orderService.GetAsync(id);
var payments = await _paymentService.GetAsync(id);
var shipments = await _shipmentService.GetAsync(id);
```

- **Q21.4.1:** What availability coupling does this create?

**Q21.5 [S] (Code)** What is wrong with this retry?

```csharp
for (int i = 0; i < 5; i++)
{
    try { await _client.GetAsync(url); break; }
    catch { await Task.Delay(1000); }
}
```

- **Q21.5.1:** What amplification risk does this create?

**Q21.6 [S] (Code)** What is missing from this Circuit Breaker?

```csharp
if (_failureCount > 5)
    throw new CircuitBreakerOpenException();
```

- **Q21.6.1:** What state is missing?

**Q21.7 [S] (Code)** What is wrong with this aggregation?

```csharp
public async Task<OrderView> GetOrderAsync(Guid id)
{
    var order = await _orderService.GetAsync(id);
    var customer = await _customerService.GetAsync(order.CustomerId);
    var payments = await _paymentService.GetAsync(id);
    return new OrderView(order, customer, payments);
}
```

- **Q21.7.1:** What resilience patterns are missing?

**Q21.8 [S] (Code)** What is wrong with this Saga?

```csharp
public async Task Handle(PlaceOrderCommand command)
{
    await _orderService.CreateAsync(command);
    await _inventoryService.ReserveAsync(command);
    await _paymentService.ChargeAsync(command);
}
```

- **Q21.8.1:** What compensation is missing?

**Q21.9 [S] (Code)** What problem does this choreography create?

```csharp
public async Task Handle(OrderPlacedEvent evt)
{
    await _inventoryService.ReserveAsync(evt.OrderId);
    await _eventPublisher.PublishAsync(new InventoryReservedEvent(evt.OrderId));
}
```

- **Q21.9.1:** When does this become problematic?

**Q21.10 [S] (Code)** What is wrong with this event?

```csharp
public class OrderPlacedIntegrationEvent
{
    public Order Order { get; set; }
    public List<OrderLine> Lines { get; set; }
}
```

- **Q21.10.1:** What coupling does this introduce?

**Q21.11 [S] (Code)** What is wrong with this cross-service query?

```csharp
var orders = await _dbContext.Orders
    .Join(_dbContext.Customers, o => o.CustomerId, c => c.Id, (o, c) => new { o, c })
    .ToListAsync();
```

- **Q21.11.1:** What ownership boundary is being violated?

**Q21.12 [S] (Code)** What is wrong with this mesh retry?

```yaml
retries:
  attempts: 3
  perTryTimeout: 2s
```

- **Q21.12.1:** What application-level behavior does it assume?

**Q21.13 [S] (Code)** What is missing from this DLQ handler?

```csharp
public async Task HandlePoisonMessage(Message message)
{
    await _dlq.SendAsync(message);
}
```

- **Q21.13.1:** What security and operational concerns are missing?

**Q21.14 [S] (Code)** What is wrong with this read-model handler?

```csharp
public async Task Handle(OrderUpdatedEvent evt)
{
    var projection = await _readDb.Orders.FindAsync(evt.OrderId);
    projection.Status = evt.Status;
    await _readDb.SaveChangesAsync();
}
```

- **Q21.14.1:** What happens when an event is missed?

**Q21.15 [S] (Code)** What is missing from this log?

```csharp
public async Task Handle(OrderPlacedEvent evt)
{
    _logger.LogInformation("Processing order {OrderId}", evt.OrderId);
    await _eventPublisher.PublishAsync(new InventoryReservedEvent(evt.OrderId));
}
```

- **Q21.15.1:** What context is missing?

**Q21.16 [S] (Code)** What is wrong with this consumer?

```csharp
public async Task Handle(OrderPlacedEvent evt)
{
    var order = await _db.Orders.FindAsync(evt.OrderId);
    order.Status = OrderStatus.Confirmed;
    await _db.SaveChangesAsync();
}
```

- **Q21.16.1:** What defense-in-depth control is missing?

**Q21.17 [S] (Code)** What is wrong with this order view?

```csharp
public async Task<OrderView> GetOrderAsync(Guid id)
{
    var order = await _orderService.GetAsync(id);
    var recommendations = await _recommendationService.GetAsync(id);
    return new OrderView(order, recommendations);
}
```

- **Q21.17.1:** What happens if recommendations are down?

**Q21.18 [S] (Code)** What is wrong with this consumer loop?

```csharp
while (true)
{
    var message = await _queue.ReceiveAsync();
    await _processor.ProcessAsync(message);
}
```

- **Q21.18.1:** What backpressure mechanism is missing?

**Q21.19 [S] (Code)** What is wrong with this query?

```csharp
public async Task<IActionResult> GetOrder(Guid id)
{
    var order = await _commandDb.Orders.FindAsync(id);
    return Ok(order);
}
```

- **Q21.19.1:** What pattern is missing?

**Q21.20 [S] (Code)** What is wrong with this mapping?

```csharp
public async Task<Customer> GetCustomerAsync(Guid id)
{
    var vendorCustomer = await _vendorClient.GetAsync(id);
    return new Customer
    {
        Id = vendorCustomer.CustomerId,
        Name = vendorCustomer.FullName,
        Email = vendorCustomer.EmailAddress
    };
}
```

- **Q21.20.1:** What pattern is missing, and why does it matter?

---

## 22. Scenario-Based Interviews

Long-form scenarios for a 20–40 minute interview conversation. Each opens with a realistic situation; follow-ups explore diagnosis, trade-offs, and prevention.

**Q22.1 [S] (Scenario)** An order is committed to the database, but the integration event announcing it is never published.

*Short alternative (optional):* "Tell me how you've closed the dual-write failure window."

- **Q22.1.1:** How would you investigate?
- **Q22.1.2:** What pattern would you apply?
- **Q22.1.3:** How would you prevent recurrence?

**Q22.2 [S] (Scenario)** Customers are charged twice when payment events are processed.

- **Q22.2.1:** How would you investigate?
- **Q22.2.2:** What pattern would you apply?
- **Q22.2.3:** How would you prevent recurrence?

**Q22.3 [S] (Scenario)** A long-running workflow remains in progress indefinitely after one participant becomes unavailable.

- **Q22.3.1:** How would you diagnose?
- **Q22.3.2:** What would you add?
- **Q22.3.3:** How would you recover?

**Q22.4 [S] (Scenario)** A retry policy causes a traffic storm during an outage.

- **Q22.4.1:** How would you investigate?
- **Q22.4.2:** Where should retry ownership live?
- **Q22.4.3:** How would you prevent recurrence?

**Q22.5 [S] (Scenario)** Multiple services share tables in one database, and no team can change the schema without coordinating with everyone else.

- **Q22.5.1:** How would you untangle the coupling?
- **Q22.5.2:** What pattern would you apply?
- **Q22.5.3:** How would you migrate?

**Q22.6 [S] (Scenario)** Services must always be deployed together, and teams cannot release independently.

- **Q22.6.1:** How would you diagnose?
- **Q22.6.2:** What pattern would you apply?
- **Q22.6.3:** How would you fix?

**Q22.7 [S] (Scenario)** One key overloads a partition in an event stream while the rest of the system is underused.

- **Q22.7.1:** How would you diagnose?
- **Q22.7.2:** What pattern would you apply?
- **Q22.7.3:** How would you prevent recurrence?

**Q22.8 [S] (Scenario)** A materialized view misses one event and remains silently incorrect.

- **Q22.8.1:** How would you detect the issue?
- **Q22.8.2:** What pattern would you apply?
- **Q22.8.3:** How would you prevent recurrence?

**Q22.9 [S] (Scenario)** A Dead-Letter Queue grows continuously and contains sensitive payloads with broad operator access.

- **Q22.9.1:** How would you investigate?
- **Q22.9.2:** What pattern would you apply?
- **Q22.9.3:** How would you prevent recurrence?

**Q22.10 [S] (Scenario)** A gateway becomes a bottleneck and a single failure domain for the entire system.

- **Q22.10.1:** How would you diagnose?
- **Q22.10.2:** What pattern would you apply?
- **Q22.10.3:** How would you fix?

**Q22.11 [S] (Scenario)** A tenant can access another tenant's data.

- **Q22.11.1:** How would you investigate?
- **Q22.11.2:** What pattern would you apply?
- **Q22.11.3:** How would you prevent recurrence?

**Q22.12 [S] (Scenario)** An event schema change breaks downstream consumers while a canary deployment is running.

- **Q22.12.1:** How would you detect the break?
- **Q22.12.2:** What pattern would you apply?
- **Q22.12.3:** How would you prevent recurrence?

**Q22.13 [S] (Scenario)** One tenant exhausts shared service capacity during peak hours.

- **Q22.13.1:** How would you diagnose?
- **Q22.13.2:** What pattern would you apply?
- **Q22.13.3:** How would you prevent recurrence?

**Q22.14 [S] (Scenario)** A gateway aggregation endpoint times out because one optional dependency is slow.

- **Q22.14.1:** How would you investigate?
- **Q22.14.2:** What pattern would you apply?
- **Q22.14.3:** How would you fix?

**Q22.15 [S] (Scenario)** A service mesh adds latency and cost, and the team is questioning its value.

- **Q22.15.1:** How would you evaluate the trade-off?
- **Q22.15.2:** What pattern would you apply?
- **Q22.15.3:** What would you recommend?

**Q22.16 [S] (Scenario)** A team applies every pattern to a simple CRUD service, and the codebase becomes unreadable.

- **Q22.16.1:** How would you simplify?
- **Q22.16.2:** What would you remove?
- **Q22.16.3:** How would you prevent recurrence?

**Q22.17 [S] (Scenario)** Every release across the estate requires coordination between teams.

- **Q22.17.1:** How would you diagnose the coupling?
- **Q22.17.2:** What patterns would you apply?
- **Q22.17.3:** How would you measure progress?

**Q22.18 [L] (Scenario)** A monolith must be decomposed while features continue shipping weekly.

- **Q22.18.1:** How would you identify boundaries?
- **Q22.18.2:** What patterns would you apply?
- **Q22.18.3:** How would you sequence the work?

**Q22.19 [L] (Scenario)** A modular monolith needs independent scaling for one capability.

- **Q22.19.1:** What evidence and migration pattern justify extracting it?
- **Q22.19.2:** What would you recommend?
- **Q22.19.3:** How would you sequence adoption?

**Q22.20 [L] (Scenario)** Teams want Event Sourcing mainly for audit history.

- **Q22.20.1:** What simpler alternatives should be evaluated first?
- **Q22.20.2:** What would you recommend?
- **Q22.20.3:** How would you handle pushback?

**Q22.21 [L] (Scenario)** A proposed Service Mesh duplicates gateway and application resilience behavior.

- **Q22.21.1:** How would you assign clear responsibilities?
- **Q22.21.2:** What would you do?
- **Q22.21.3:** How would you measure the result?

**Q22.22 [L] (Scenario)** An active-active multi-region system accepts conflicting writes.

- **Q22.22.1:** Which domain invariants and conflict patterns determine the design?
- **Q22.22.2:** What would you design?
- **Q22.22.3:** How would you test it?

**Q22.23 [L] (Scenario)** Platform teams want one mandatory Saga framework for all workflows.

- **Q22.23.1:** Which complexity and recovery requirements justify an exception?
- **Q22.23.2:** What would you recommend?
- **Q22.23.3:** How would you govern exceptions?

**Q22.24 [L] (Scenario)** Operational cost is rising faster than product value.

- **Q22.24.1:** How would you identify patterns and services to simplify or consolidate?
- **Q22.24.2:** What would you do?
- **Q22.24.3:** How would you measure success?

**Q22.25 [L] (Scenario)** A company has hundreds of services but every release requires coordination.

- **Q22.25.1:** Which boundary, contract, and data patterns would you revisit?
- **Q22.25.2:** What would you do?
- **Q22.25.3:** How would you measure progress?

**Q22.26 [A] (Scenario)** You are governing microservices design patterns across an enterprise with many teams, legacy systems, and regulatory obligations.

- **Q22.26.1:** What would you standardize, and what would you leave to teams?
- **Q22.26.2:** How would you handle regulated applications?
- **Q22.26.3:** How would you measure whether the patterns are succeeding?
- **Q22.26.4:** How would you evolve the standards over time without breaking teams?

**Q22.27 [A] (Scenario)** You are designing an enterprise boundary map and integration architecture across many systems.

- **Q22.27.1:** How would you map domains, teams, data, and dependencies?
- **Q22.27.2:** How would you sequence adoption?
- **Q22.27.3:** How would you balance central governance against domain autonomy?

**Q22.28 [A] (Scenario)** You are designing reliability and security architecture across a multi-region platform.

- **Q22.28.1:** How would you handle failover, consistency, and blast radius?
- **Q22.28.2:** How would you design tenant isolation and audit?
- **Q22.28.3:** How would you measure effectiveness?

**Q22.29 [A] (Scenario)** You are building a platform enablement strategy for microservice teams across an enterprise.

- **Q22.29.1:** What would the platform provide, and what would it require?
- **Q22.29.2:** How would you balance standardization against team autonomy?
- **Q22.29.3:** How would you measure the platform's value?

**Q22.30 [A] (Scenario)** You are deciding whether microservices patterns are the right architectural style for a new platform.

- **Q22.30.1:** What evidence would you require?
- **Q22.30.2:** What alternatives would you evaluate?
- **Q22.30.3:** How would you sequence adoption if microservices are chosen?
- **Q22.30.4:** How would you measure whether the choice was right?

---

*End of question bank.*