# Microservices Design & Architectural Patterns — Complete Interview Questions

Practical questions only. No repetition. Levels: **J** Junior · **M** Mid · **S** Senior · **L** Lead · **A** Architect. Follow-ups indented where they naturally occur in a real interview.

---

## 1. Prerequisites & Pattern Fundamentals

- **(J)** What is a design pattern?
  - What is an architectural pattern?
- **(J)** What is the intent of a pattern?
  - What are context and forces?
- **(M)** What are consequences of a pattern?
  - Why do they matter?
- **(M)** How does a pattern differ from an implementation technology?
  - Give an example.
- **(M)** How does a pattern differ from an architecture style?
  - How do they relate?
- **(S)** Why are patterns trade-offs rather than mandatory templates?
  - How would you evaluate one?
- **(S)** What is the difference between a pattern and an anti-pattern?
  - Give an example of each.
- **(L)** How would you decide whether to apply a pattern?
  - What evidence would you require?
- **(A)** How would you govern pattern adoption across an enterprise?

---

## 2. Service Decomposition Patterns

- **(J)** What is decomposition by business capability?
  - How would you identify one?
- **(J)** What is decomposition by subdomain?
  - What is a bounded context?
- **(M)** Why should a service be owned by one team?
  - What problems does shared ownership cause?
- **(M)** How do you avoid service-per-table designs?
  - What problems do they cause?
- **(S)** How do you avoid service-per-entity designs?
  - What would you do instead?
- **(S)** What is a distributed monolith?
  - How would you recognize one?
- **(S)** What are signs that services should merge?
  - What are signs they should split?
- **(S)** Two proposed services always change together, share one transaction, and call each other frequently.
  - Should they be merged?
  - What would you recommend?
- **(L)** How would you lead service decomposition?
  - What techniques would you use?
- **(A)** How would you govern decomposition across an enterprise?

---

## 3. Database per Service

- **(J)** What is the Database per Service pattern?
  - Why does it matter?
- **(M)** What is independent data ownership?
  - What problems does shared data cause?
- **(M)** What is a local transaction boundary?
  - Why is it important?
- **(S)** Why should services not directly access another service's tables?
  - What would you do instead?
- **(S)** When is data duplication appropriate?
  - How would you manage it?
- **(S)** Two services share a database and require coordinated deployments.
  - How would you separate ownership incrementally?
  - What would you do first?
- **(S)** A shared database prevents independent deployments.
  - How would you separate ownership without a high-risk big-bang migration?
- **(L)** How would you design data ownership?
  - What would you standardize?
- **(A)** How would you govern data across an enterprise?

---

## 4. Synchronous Communication Patterns

- **(J)** What is request-response?
  - When would you use it?
- **(J)** What is an API Gateway?
  - What responsibilities does it have?
- **(M)** What is a Backend for Frontend?
  - When would you use one?
- **(M)** What is service discovery?
  - How does it work?
- **(S)** What is Gateway Aggregation?
  - When is it useful or harmful?
- **(S)** What is Gateway Routing?
  - What is Gateway Offloading?
- **(S)** How does an API Gateway differ from a reverse proxy?
  - What about a load balancer?
- **(S)** One request synchronously calls eight services, and availability declines.
  - How would aggregation, data replication, asynchronous work, or boundary changes help?
- **(S)** A Gateway Aggregation endpoint waits for one slow optional service.
  - How would deadlines, partial responses, and fallbacks work?
- **(L)** How would you design the edge layer?
  - What would you centralize?
- **(A)** How would you govern edge patterns across an enterprise?

---

## 5. Asynchronous Communication Patterns

- **(J)** What is queue-based messaging?
  - What is publish-subscribe?
- **(J)** What is a domain event?
  - What is an integration event?
- **(M)** What is a Competing Consumer?
  - When would you use one?
- **(M)** What is asynchronous Request-Reply?
  - How does it work?
- **(S)** What is request aggregation?
  - When would you use it?
- **(S)** What is choreography?
  - What is orchestration?
  - How do they differ?
- **(S)** A choreography-based workflow forms an event cycle that no team understands.
  - When would you introduce an orchestrator?
- **(S)** A central orchestrator has become a business-logic god service.
  - Which decisions should move back to participating services?
- **(L)** How would you design asynchronous communication?
  - What standards would you set?
- **(A)** How would you govern messaging patterns across an enterprise?

---

## 6. Basic Resilience Patterns

- **(J)** What is a timeout?
  - Why is it important?
- **(J)** What is a retry?
  - What is backoff?
  - What is jitter?
- **(M)** What is a Circuit Breaker?
  - How does it work?
- **(M)** What is a Bulkhead?
  - When would you use one?
- **(S)** What is fallback?
  - What is graceful degradation?
- **(S)** How do Timeout, Retry, Circuit Breaker, and Bulkhead differ?
  - When would you use each?
- **(S)** Why can retries make an outage worse?
  - What would you do?
- **(S)** Retries exist in the client, gateway, service mesh, and service code, causing a traffic storm.
  - Where should retry ownership live?
- **(S)** A Circuit Breaker opens because of caller timeouts even though the dependency still completes work.
  - How would timeout and cancellation semantics change?
- **(L)** How would you design a resilience strategy?
- **(A)** How would you govern resilience across an enterprise?

---

## 7. Basic Consistency Patterns

- **(J)** What is a local ACID transaction?
  - What can it cover?
- **(J)** What is eventual consistency?
  - When is it acceptable?
- **(M)** What is an idempotent operation?
  - Why is it important?
- **(S)** What is the difference between strong and eventual consistency?
  - How would you choose?
- **(S)** An order is committed to the database, but the event announcing it is never published.
  - Which pattern closes this failure window?
- **(L)** How would you design consistency across services?
- **(A)** How would you govern consistency trade-offs?

---

## 8. Basic Observability Patterns

- **(J)** What is centralized logging?
  - Why is it important?
- **(J)** What is a correlation ID?
  - How would you use one?
- **(M)** What is distributed tracing?
  - How does it work?
- **(M)** What is a health check?
  - How does it support orchestration?
- **(S)** How do correlation and causation IDs differ?
  - When would you use each?
- **(S)** Distributed traces end at the broker.
  - How would correlation and causation context cross asynchronous boundaries?
- **(L)** How would you design observability?
  - What would you standardize?
- **(A)** How would you govern observability across an enterprise?

---

## 9. Migration Patterns

- **(J)** What is the Strangler Fig pattern?
  - How does it work?
- **(J)** What is an Anti-Corruption Layer?
  - Why would you use one?
- **(M)** What is incremental extraction from a monolith?
  - How would you sequence it?
- **(S)** What is Branch by Abstraction?
  - When would you use it?
- **(S)** A legacy monolith must be decomposed while features continue shipping.
  - How would Strangler Fig, Anti-Corruption Layer, and data migration work together?
- **(L)** How would you design a migration?
  - What would you sequence?
- **(A)** How would you govern migration across an enterprise?

---

## 10. Common Anti-Patterns

- **(J)** What is a distributed monolith?
  - Why is it a problem?
- **(M)** What is a long chain of synchronous calls?
  - Why is it dangerous?
- **(M)** What are chatty services?
  - How would you fix them?
- **(S)** What is a shared database as permanent integration?
  - What problems does it cause?
- **(S)** What is a shared domain-model package?
  - What coupling does it create?
- **(S)** What is a microservice per technical layer?
  - Why is it an anti-pattern?
- **(S)** A service only forwards requests and owns no data or behavior.
  - What evidence would justify keeping it?
- **(S)** Several services share the same NuGet package containing domain entities.
  - What coupling does this create, and what should be shared instead?
- **(L)** How would you identify and fix anti-patterns?
- **(A)** How would you prevent anti-patterns across an enterprise?

---

## 11. Boundary Patterns

- **(S)** What is a Bounded Context?
  - How does it guide boundaries?
- **(S)** What is an Anti-Corruption Layer?
  - When would you use one?
- **(S)** What is a Published Language?
  - What is an Open Host Service?
- **(S)** What is a Shared Kernel?
  - What are the trade-offs?
- **(S)** Sales and Support use different meanings of `Customer`.
  - How would bounded contexts and an Anti-Corruption Layer prevent one shared model?
- **(S)** A frequently changing vendor API leaks through several services.
  - Where should translation and compatibility logic live?
- **(L)** How would you design boundaries?
  - What patterns would you use?
- **(A)** How would you govern boundaries across an enterprise?

---

## 12. Edge & Client Patterns

- **(S)** What is an API Gateway?
  - What responsibilities belong in it?
- **(S)** What is a Backend for Frontend?
  - When would you use one?
- **(S)** What is Gateway Aggregation?
  - When is it harmful?
- **(S)** What is Gateway Routing?
  - What is Gateway Offloading?
- **(S)** How does an API Gateway differ from a reverse proxy?
  - What about a load balancer?
- **(S)** A global Gateway becomes the bottleneck and a single failure domain.
  - How would you partition and deploy the edge layer?
- **(S)** A Backend for Frontend stores browser tokens insecurely.
  - How would secure cookies and server-side token handling change the design?
- **(L)** How would you design edge architecture?
- **(A)** How would you govern edge patterns?

---

## 13. Service Communication Patterns

- **(S)** What is synchronous request-response?
  - When would you use it?
- **(S)** What is asynchronous Request-Reply?
  - How does it work?
- **(S)** What is publish-subscribe?
  - What is a Competing Consumer?
- **(S)** What is request aggregation?
  - When would you use it?
- **(S)** What is choreography?
  - What is orchestration?
- **(S)** How do choreography and orchestration differ?
  - When would you use each?
- **(S)** A Proxy hides a remote call behind a repository-like interface, so callers assume local performance.
  - How would you expose latency and failure semantics?
- **(L)** How would you design service communication?
- **(A)** How would you govern communication across an enterprise?

---

## 14. Data Consistency Patterns

- **(S)** What is a Saga?
  - How does it work?
- **(S)** What is Saga choreography?
  - What is Saga orchestration?
- **(S)** What is a Compensating Transaction?
  - When would you use one?
- **(S)** What is the Transactional Outbox?
  - How would you implement it?
- **(S)** What is an Inbox?
  - What is deduplication?
- **(S)** What is an Idempotent Consumer?
  - How would you implement one?
- **(S)** Checkout spans order, inventory, payment, and shipping services.
  - Would you use Saga choreography or orchestration, and what owns workflow state?
- **(S)** Payment succeeds, but inventory reservation fails.
  - What compensation is valid, and which actions may require manual recovery?
- **(S)** A Saga times out while one participant is still processing.
  - How would you handle late responses and duplicate compensation?
- **(S)** The business asks for an immediate rollback across five services.
  - How would you distinguish technical rollback from compensating business actions?
- **(S)** A long-running onboarding process takes days and includes human approval.
  - How would a Process Manager persist state and resume safely?
- **(L)** How would you design consistency patterns?
- **(A)** How would you govern consistency across an enterprise?

---

## 15. Query Patterns Across Services

- **(S)** What is API Composition?
  - When would you use it?
- **(S)** What is a CQRS read model?
  - How does it work?
- **(S)** What is a Materialized View?
  - When would you use one?
- **(S)** What is data replication through events?
- **(S)** What is Change Data Capture?
  - How does it work?
- **(S)** A reporting page needs data from twelve services.
  - Would you choose API Composition, CQRS projections, CDC, or an analytical store?
  - What would you choose?
- **(S)** A materialized view misses one event and remains silently incorrect.
  - How would you detect, replay, or rebuild it?
- **(S)** A CQRS read model is fast but several minutes stale during peak load.
  - How would you balance freshness, throughput, and user expectations?
- **(L)** How would you design cross-service queries?
- **(A)** How would you govern query patterns across an enterprise?

---

## 16. Messaging Reliability Patterns

- **(S)** What is a retry queue?
  - What is a Dead-Letter Queue?
- **(S)** What is poison-message handling?
  - How would you implement it?
- **(S)** What is message expiration?
- **(S)** What is an idempotency key?
  - How would you use one?
- **(S)** What is a correlation ID?
  - What is a causation ID?
- **(S)** A poison message fails every retry and blocks its partition.
  - How would retry queues, dead-letter handling, and operator workflows work?
- **(S)** An Outbox table grows continuously and publishing falls behind.
  - How would you address indexing, polling, batching, retention, and ordering?
- **(S)** A Dead-Letter Queue contains sensitive payloads and broad operator access.
  - How would retention, encryption, redaction, and authorization apply?
- **(L)** How would you design messaging reliability?
- **(A)** How would you govern messaging across an enterprise?

---

## 17. Advanced Resilience Patterns

- **(S)** What is a timeout budget?
  - Why does each layer need one?
- **(S)** What is retry ownership?
  - How would you assign it?
- **(S)** What is Circuit Breaker state?
  - How would you monitor it?
- **(S)** What is Bulkhead isolation?
- **(S)** What is rate limiting?
  - What is load shedding?
- **(S)** What is backpressure?
  - How would you implement it?
- **(S)** What is cache fallback?
- **(S)** Queue producers overwhelm consumers until storage and processing lag become unsafe.
  - How would backpressure and load shedding apply?
- **(S)** A Service Mesh retry duplicates non-idempotent operations.
  - Which policy belongs in application-aware code instead?
- **(S)** A noncritical recommendation service outage prevents checkout.
  - How would Bulkhead and graceful-degradation patterns isolate it?
- **(L)** How would you compose resilience patterns?
- **(A)** How would you govern resilience across an enterprise?

---

## 18. Deployment & Runtime Patterns

- **(S)** What is Service Instance per Container?
  - When would you use it?
- **(S)** What is a Sidecar?
  - What is an Ambassador?
- **(S)** What is a Service Registry?
  - How does it work?
- **(S)** What is a health-check endpoint?
  - How does it support orchestration?
- **(S)** What is externalized configuration?
  - Why is it important?
- **(S)** A Service Mesh adds measurable latency to every call.
  - What security and operational value would justify keeping it?
- **(S)** A proposed Service Mesh duplicates gateway and application resilience behavior.
  - How would you assign clear responsibilities?
- **(L)** How would you design runtime patterns?
- **(A)** How would you govern deployment patterns?

---

## 19. Security Patterns

- **(S)** What is edge authentication?
  - Where should it happen?
- **(S)** What is token relay?
  - When would you use it?
- **(S)** What is service-to-service identity?
  - How would you implement it?
- **(S)** What is Gateway authorization versus service authorization?
  - Where should each happen?
- **(S)** What is secret management?
  - What is certificate management?
- **(S)** A valid user token is blindly forwarded through every service.
  - How would audience, scope, delegation, and service identity be enforced?
- **(S)** An API Gateway authorizes requests, but an internal service can be called directly.
  - Where must authorization be enforced?
- **(S)** A tenant filter is missing in one consumer and cross-tenant data is updated.
  - Which defense-in-depth controls belong in message, application, and database layers?
- **(L)** How would you design security patterns?
- **(A)** How would you govern security across an enterprise?

---

## 20. Observability Patterns

- **(S)** What is log aggregation?
  - Why is it important?
- **(S)** What is distributed tracing?
  - How does it work?
- **(S)** What are application metrics?
  - What would you measure?
- **(S)** What is audit logging?
  - How does it differ from operational logging?
- **(S)** What is deployment correlation?
  - Why is it important?
- **(S)** Distributed traces end at the broker.
  - How would correlation and causation context cross asynchronous boundaries?
- **(L)** How would you design observability patterns?
- **(A)** How would you govern observability across an enterprise?

---

## 21. Testing Patterns

- **(S)** What is consumer-driven contract testing?
  - How does it work?
- **(S)** What is component testing?
  - When would you use it?
- **(S)** What is service virtualization?
  - When would you use it?
- **(S)** What is test data isolation?
  - How would you implement it?
- **(S)** How would you test eventual consistency?
  - How would you test message redelivery?
- **(S)** How do consumer-driven contract tests reduce integration risk?
- **(L)** How would you design a testing strategy?
- **(A)** How would you govern testing across an enterprise?

---

## 22. .NET Implementations

- **(S)** How would you implement an API Gateway or BFF with YARP?
  - What would you configure?
- **(S)** How does `IHttpClientFactory` support resilience handlers?
- **(S)** How would you implement a background service message consumer?
  - What would you handle?
- **(S)** How would you implement an Outbox with EF Core?
  - What would you ensure?
- **(S)** How does OpenTelemetry propagate trace context?
  - Through HTTP?
  - Through messaging?
- **(S)** How do health checks support orchestration?
- **(S)** What should `ProblemDetails` standardize?
- **(S)** How would you implement an Outbox atomically with EF Core?
- **(S)** How should an ASP.NET Core message consumer create dependency-injection scopes?
- **(S)** When would YARP be appropriate for an API Gateway?
- **(S)** How should cancellation and timeout budgets propagate through .NET services?
- **(S)** When should a .NET team use a messaging framework instead of building consumers directly?
- **(L)** How would you standardize .NET microservice implementation?
- **(A)** How would you govern .NET patterns across a platform?

---

## 23. Saga Design

- **(S)** What is workflow state ownership?
  - Why does it matter?
- **(S)** What are forward actions?
  - What are compensations?
- **(S)** What is business failure?
  - What is technical failure?
- **(S)** How would you handle timeouts?
  - What about stuck workflows?
- **(S)** How would you handle concurrent and duplicate responses?
- **(S)** What are manual recovery paths?
  - When are they needed?
- **(S)** What is Saga observability?
  - What would you monitor?
- **(S)** Payment succeeds, but inventory reservation fails.
  - What compensation is valid, and which actions may require manual recovery?
- **(S)** A Saga times out while one participant is still processing.
  - How would you handle late responses and duplicate compensation?
- **(S)** A long-running onboarding process takes days and includes human approval.
  - How would a Process Manager persist state and resume safely?
- **(L)** How would you design a Saga?
- **(A)** How would you govern Saga patterns across an enterprise?

---

## 24. Transactional Messaging

- **(S)** What is the dual-write failure window?
  - How would you close it?
- **(S)** What is Outbox storage?
  - What is an Outbox relay?
- **(S)** What is a Polling Publisher?
  - What is transaction-log tailing?
- **(S)** What is an Inbox processing transaction?
- **(S)** What are retention and cleanup?
  - How would you manage them?
- **(S)** What is publication ordering?
  - When does it matter?
- **(S)** An Outbox publisher crashes after sending a message but before marking it published.
  - What duplicate behavior must the consumer handle?
- **(S)** The message broker is unavailable after a local transaction commits.
  - How should the service continue and recover?
- **(L)** How would you design transactional messaging?
- **(A)** How would you govern transactional messaging?

---

## 25. Delivery Semantics

- **(S)** What is at-most-once delivery?
  - What is at-least-once delivery?
- **(S)** What are the practical limits of exactly-once claims?
- **(S)** What is deduplication scope?
  - What is deduplication retention?
- **(S)** What is an idempotent side effect?
  - How would you implement one?
- **(S)** What is message ordering by partition key?
  - When would you use it?
- **(S)** Messages for the same account arrive out of order.
  - How would partitioning, sequence numbers, and business rules shape the solution?
- **(S)** A broker redelivers a payment event and a customer is charged twice.
  - How would Inbox, idempotency keys, and business constraints protect the operation?
- **(L)** How would you design delivery semantics?
- **(A)** How would you govern delivery across an enterprise?

---

## 26. Event-Driven Architecture Patterns

- **(S)** What is Event Notification?
  - What is Event-Carried State Transfer?
  - How do they differ?
- **(S)** What is an eventual-consistency read model?
  - How would you build one?
- **(S)** What is event schema evolution?
  - How would you manage it?
- **(S)** What is event replay?
  - When would you use it?
- **(S)** How would you avoid event chains as hidden orchestration?
- **(S)** Event-Carried State Transfer produces large payloads and high broker cost.
  - How would you choose the minimum stable contract?
- **(S)** A materialized view misses one event and remains silently incorrect.
  - How would you detect, replay, or rebuild it?
- **(L)** How would you design event-driven architecture?
- **(A)** How would you govern event-driven patterns across an enterprise?

---

## 27. Event Sourcing

- **(S)** What is Event Sourcing?
  - How does it differ from state storage?
- **(S)** What is aggregate rehydration?
  - What is a snapshot?
- **(S)** What is event upcasting?
  - What is versioning?
- **(S)** What is projection rebuilding?
  - When would you use it?
- **(S)** What is audit benefit?
  - What is temporal query?
- **(S)** What are operational and modeling costs?
- **(S)** What is the difference between Event Sourcing and Domain Events?
  - How do they relate?
- **(S)** Teams want Event Sourcing mainly for audit history.
  - What simpler alternatives should be evaluated first?
- **(L)** How would you design Event Sourcing?
- **(A)** How would you govern Event Sourcing adoption?

---

## 28. CQRS

- **(S)** What is CQRS?
  - How does it work?
- **(S)** What is independent read optimization?
  - How would you implement it?
- **(S)** What is a stale read model?
  - How would you handle it?
- **(S)** What is read-model rebuild?
  - When would you need it?
- **(S)** What is CQRS without Event Sourcing?
  - When would you use it?
- **(S)** When is CRUD simpler?
  - What factors matter?
- **(S)** A CQRS read model is fast but several minutes stale during peak load.
  - How would you balance freshness, throughput, and user expectations?
- **(S)** A bounded context is simple CRUD.
  - Should it adopt CQRS, Event Sourcing, and a message broker?
- **(L)** How would you design CQRS?
- **(A)** How would you govern CQRS adoption?

---

## 29. Advanced Resilience Composition

- **(S)** What is an end-to-end timeout budget?
  - How would you set one?
- **(S)** What is retry amplification?
  - How would you prevent it?
- **(S)** What is Circuit Breaker placement?
  - Where should it be?
- **(S)** What is Bulkhead capacity?
  - How would you size it?
- **(S)** What is Queue-Based Load Leveling?
  - When would you use it?
- **(S)** What are adaptive concurrency limits?
- **(S)** What is graceful degradation by feature priority?
  - How would you implement it?
- **(S)** Retries exist in the client, gateway, service mesh, and service code, causing a traffic storm.
  - Where should retry ownership live?
- **(S)** A Circuit Breaker opens because of caller timeouts even though the dependency still completes work.
  - How would timeout and cancellation semantics change?
- **(L)** How would you compose resilience patterns?
- **(A)** How would you govern resilience across an enterprise?

---

## 30. Cell-Based Architecture

- **(S)** What is a cell?
  - What is an isolated workload cell?
- **(S)** What is blast-radius reduction?
  - How do cells help?
- **(S)** What is cell routing?
  - How would you implement it?
- **(S)** What is capacity and rebalancing?
  - How would you handle it?
- **(S)** What are shared control-plane risks?
- **(S)** One noisy tenant exhausts shared service capacity.
  - Would quotas, bulkheads, or cell isolation provide the right boundary?
- **(L)** How would you design cell-based architecture?
- **(A)** How would you govern cells across an enterprise?

---

## 31. Service Mesh Pattern

- **(S)** What is traffic policy?
  - What is mutual TLS?
- **(S)** What is observability at the transport layer?
- **(S)** What is application resilience?
  - What is mesh resilience?
  - How do they differ?
- **(S)** What are added latency and operational complexity?
- **(S)** What is the difference between a Service Mesh and an API Gateway?
- **(S)** A Service Mesh adds measurable latency to every call.
  - What security and operational value would justify keeping it?
- **(S)** A proposed Service Mesh duplicates gateway and application resilience behavior.
  - How would you assign clear responsibilities?
- **(L)** How would you decide whether to adopt a Service Mesh?
- **(A)** How would you govern service mesh adoption?

---

## 32. Contract-Evolution Patterns

- **(S)** What is Tolerant Reader?
  - Why is it important?
- **(S)** What is an additive change?
  - Why is it safer?
- **(S)** What is expand-and-contract?
  - How would you apply it?
- **(S)** What is consumer compatibility testing?
- **(S)** What is parallel version support?
  - When would you use it?
- **(S)** What is a deprecation window?
  - How would you manage it?
- **(S)** A canary deployment works until it publishes an event old consumers cannot parse.
  - How would you make deployments contract-safe?
- **(S)** An integration event schema must change while old consumers remain deployed.
  - How would you evolve the contract?
- **(L)** How would you design contract evolution?
- **(A)** How would you govern contracts across an enterprise?

---

## 33. Multi-Tenant Patterns

- **(S)** What is a shared service with tenant partitioning?
- **(S)** What are tenant-isolated services?
  - What are cells?
- **(S)** What are noisy-neighbor controls?
- **(S)** What is tenant-aware routing?
- **(S)** What is data-isolation enforcement?
- **(S)** A tenant filter is missing in one consumer and cross-tenant data is updated.
  - Which defense-in-depth controls belong in message, application, and database layers?
- **(S)** One noisy tenant exhausts shared service capacity.
  - Would quotas, bulkheads, or cell isolation provide the right boundary?
- **(L)** How would you design multi-tenant patterns?
- **(A)** How would you govern multi-tenancy across an enterprise?

---

## 34. Performance & Scalability Implications

- **(S)** What are chatty communications?
  - How would you reduce them?
- **(S)** What is fan-out?
  - What is tail latency?
- **(S)** What is a hot partition?
  - How would you handle one?
- **(S)** What is queue lag?
  - How would you reduce it?
- **(S)** What is cache invalidation?
- **(S)** What is serialization cost?
  - What is payload cost?
- **(S)** What are connection-pool limits?
- **(S)** A celebrity user creates a hot partition in an event stream.
  - How would keys, sharding, and workload isolation change?
- **(S)** A global Gateway becomes the bottleneck and a single failure domain.
  - How would you partition and deploy the edge layer?
- **(S)** Competing consumers increase throughput but break per-customer ordering.
  - How would you partition work safely?
- **(L)** How would you optimize performance across patterns?
- **(A)** How would you govern performance across an enterprise?

---

## 35. Production Troubleshooting

- **(S)** How would you correlate across synchronous and asynchronous hops?
- **(S)** How would you diagnose missing events?
  - What about duplicate events?
- **(S)** How would you diagnose a stuck Saga?
  - What would you check?
- **(S)** How would you diagnose a retry storm?
- **(S)** How would you diagnose a Circuit Breaker stuck open?
- **(S)** How would you diagnose Dead-Letter Queue growth?
- **(S)** How would you diagnose a stale materialized view?
- **(S)** How would you diagnose Gateway bottlenecks?
  - What about service-mesh bottlenecks?
- **(S)** A materialized view misses one event and remains silently incorrect.
  - How would you detect, replay, or rebuild it?
- **(S)** An Outbox table grows continuously and publishing falls behind.
  - How would you address indexing, polling, batching, retention, and ordering?
- **(L)** How would you lead production troubleshooting?
- **(A)** How would you build a troubleshooting capability?

---

## 36. Boundary-Quality Evaluation

- **(S)** What is business capability alignment?
  - What is language alignment?
- **(S)** What is data ownership?
  - What is transaction ownership?
- **(S)** What is team ownership?
  - What is deployment ownership?
- **(S)** What is change coupling?
  - How would you measure it?
- **(S)** What are signs that services should merge?
  - What are signs they should split?
- **(S)** Two proposed services always change together, share one transaction, and call each other frequently.
  - Should they be merged?
  - What would you recommend?
- **(S)** A service only forwards requests and owns no data or behavior.
  - What evidence would justify keeping it?
- **(L)** How would you evaluate boundary quality?
- **(A)** How would you govern boundaries across an enterprise?

---

## 37. Workflow-Pattern Selection

- **(S)** When would you use a local transaction?
  - When would you use a Saga?
- **(S)** When would you use orchestration?
  - When would you use choreography?
- **(S)** When would you use Event Notification?
  - When would you use Event-Carried State Transfer?
- **(S)** When would you use human reconciliation?
  - When would you use automatic compensation?
- **(S)** How do simplicity and debuggability affect the choice?
- **(S)** Checkout spans order, inventory, payment, and shipping services.
  - Would you use Saga choreography or orchestration, and what owns workflow state?
- **(S)** A choreography-based workflow forms an event cycle that no team understands.
  - When would you introduce an orchestrator?
- **(L)** How would you select a workflow pattern?
- **(A)** How would you govern workflow patterns across an enterprise?

---

## 38. Integration-Pattern Selection

- **(S)** When would you use a synchronous API?
- **(S)** When would you use asynchronous messaging?
- **(S)** When would you use an event stream?
- **(S)** When would you use batch transfer?
- **(S)** When would you use Change Data Capture?
- **(S)** What are latency, availability, and coupling trade-offs?
  - How would you evaluate them?
- **(S)** One request synchronously calls eight services, and availability declines.
  - How would aggregation, data replication, asynchronous work, or boundary changes help?
- **(L)** How would you select an integration pattern?
- **(A)** How would you govern integration across an enterprise?

---

## 39. Data-Pattern Selection

- **(S)** When would you use API Composition?
- **(S)** When would you use a materialized view?
- **(S)** When would you use CQRS?
- **(S)** When would you use Event Sourcing?
- **(S)** When would you use a shared analytical platform?
- **(S)** What are freshness and ownership trade-offs?
- **(S)** A reporting page needs data from twelve services.
  - Would you choose API Composition, CQRS projections, CDC, or an analytical store?
  - What would you choose?
- **(S)** Teams want Event Sourcing mainly for audit history.
  - What simpler alternatives should be evaluated first?
- **(L)** How would you select a data pattern?
- **(A)** How would you govern data patterns across an enterprise?

---

## 40. Reliability Architecture

- **(S)** What is dependency criticality?
  - How would you map it?
- **(S)** What is failure-domain isolation?
- **(S)** What are SLO-based resilience policies?
- **(S)** What is backpressure across service boundaries?
- **(S)** How would you handle regional failure?
  - What about broker failure?
- **(S)** A noncritical recommendation service outage prevents checkout.
  - How would Bulkhead and graceful-degradation patterns isolate it?
- **(L)** How would you design reliability architecture?
- **(A)** How would you govern reliability across an enterprise?

---

## 41. Pattern Operability

- **(S)** What is explicit workflow state?
  - Why does it matter?
- **(S)** What is trace and message causation?
- **(S)** What is replay and repair tooling?
- **(S)** What are administrative recovery actions?
- **(S)** What are safe production diagnostics?
- **(S)** A long-running onboarding process takes days and includes human approval.
  - How would a Process Manager persist state and resume safely?
- **(L)** How would you design pattern operability?
- **(A)** How would you govern operability across an enterprise?

---

## 42. Security Architecture Patterns

- **(S)** What is zero-trust service identity?
- **(S)** What is Backend for Frontend for browser security?
- **(S)** What is a Policy Decision Point?
  - What is a Policy Enforcement Point?
- **(S)** What is tenant isolation?
- **(S)** What is audit-event design?
- **(S)** A valid user token is blindly forwarded through every service.
  - How would audience, scope, delegation, and service identity be enforced?
- **(S)** An API Gateway authorizes requests, but an internal service can be called directly.
  - Where must authorization be enforced?
- **(S)** A Backend for Frontend stores browser tokens insecurely.
  - How would secure cookies and server-side token handling change the design?
- **(L)** How would you design security architecture patterns?
- **(A)** How would you govern security across an enterprise?

---

## 43. Evolutionary Modernization

- **(S)** What is Strangler routing?
- **(S)** What is data synchronization during coexistence?
- **(S)** What is an Anti-Corruption Layer?
- **(S)** What is Branch by Abstraction?
- **(S)** How would you recombine incorrectly split services?
- **(S)** A legacy monolith must be decomposed while features continue shipping.
  - How would Strangler Fig, Anti-Corruption Layer, and data migration work together?
- **(S)** A modular monolith needs independent scaling for one capability.
  - What evidence and migration pattern justify extracting it?
- **(L)** How would you plan an evolutionary modernization?
- **(A)** How would you govern modernization across an enterprise?

---

## 44. Platform Enablement

- **(S)** What is a shared messaging library?
  - What is a resilience library?
- **(S)** What is a service template?
  - What is a paved road?
- **(S)** When would you use a sidecar?
  - When would you use a service mesh?
- **(S)** What is a contract registry?
  - What is contract testing?
- **(S)** How would you avoid platform-created runtime coupling?
- **(S)** Platform teams want one mandatory Saga framework for all workflows.
  - Which complexity and recovery requirements justify an exception?
- **(S)** A proposed Service Mesh duplicates gateway and application resilience behavior.
  - How would you assign clear responsibilities?
- **(L)** How would you build a platform?
- **(A)** How would you govern platform enablement?

---

## 45. Pattern Cost Evaluation

- **(S)** What is infrastructure cost?
  - What is operational cost?
- **(S)** What is cognitive complexity?
  - How would you measure it?
- **(S)** What is incident diagnosis cost?
- **(S)** What is delivery autonomy gained?
- **(S)** What does evidence before standardization mean?
- **(S)** Operational cost is rising faster than product value.
  - How would you identify patterns and services to simplify or consolidate?
- **(S)** A company has hundreds of services but every release requires coordination.
  - Which boundary, contract, and data patterns would you revisit?
- **(L)** How would you evaluate pattern cost?
- **(A)** How would you govern pattern adoption based on cost?

---

## 46. Architecture-Style Decisions

- **(S)** When would you choose a modular monolith?
  - When would you choose microservices?
- **(S)** When would you choose request-response?
  - When would you choose event-driven architecture?
- **(S)** When would you choose orchestration?
  - When would you choose choreography?
- **(S)** When is CQRS justified?
  - When is Event Sourcing justified?
- **(S)** When would you use cell-based architecture?
- **(S)** A modular monolith needs independent scaling for one capability.
  - What evidence and migration pattern justify extracting it?
- **(S)** A company has hundreds of services but every release requires coordination.
  - Which boundary, contract, and data patterns would you revisit?
- **(L)** How would you make architecture-style decisions?
- **(A)** How would you govern architecture style across an enterprise?

---

## 47. Enterprise Boundary Map

- **(S)** What is a business capability?
  - What is a bounded context?
- **(S)** What is team ownership?
  - How does Conway's Law apply?
- **(S)** What is data ownership?
  - What is dependency direction?
- **(S)** What is an external-system Anti-Corruption Layer?
- **(S)** Sales and Support use different meanings of `Customer`.
  - How would bounded contexts and an Anti-Corruption Layer prevent one shared model?
- **(L)** How would you design an enterprise boundary map?
- **(A)** How would you govern boundaries across an enterprise?

---

## 48. Integration Architecture

- **(S)** What is API Gateway topology?
  - What is BFF topology?
- **(S)** What are synchronous standards?
  - What are asynchronous standards?
- **(S)** What is an event backbone?
  - What is schema governance?
- **(S)** What is a workflow orchestration platform?
- **(S)** What is partner integration?
- **(S)** A global Gateway becomes the bottleneck and a single failure domain.
  - How would you partition and deploy the edge layer?
- **(L)** How would you design integration architecture?
- **(A)** How would you govern integration across an enterprise?

---

## 49. Data & Consistency Architecture

- **(S)** What is Database per Service?
- **(S)** What is a local transaction?
- **(S)** What is Outbox?
  - What is idempotency?
- **(S)** What is a Saga?
  - What is compensation?
- **(S)** What is cross-service reporting?
  - How would you design it?
- **(S)** What is an analytical data platform?
- **(S)** A reporting page needs data from twelve services.
  - Would you choose API Composition, CQRS projections, CDC, or an analytical store?
  - What would you choose?
- **(L)** How would you design data and consistency architecture?
- **(A)** How would you govern data across an enterprise?

---

## 50. Reliability Architecture (Senior)

- **(S)** What are timeouts and retry budgets?
- **(S)** What are bulkheads and cells?
- **(S)** What is load shedding?
  - What is graceful degradation?
- **(S)** What are multi-region failure patterns?
- **(S)** What are disaster-recovery workflows?
- **(S)** An active-active multi-region system accepts conflicting writes.
  - Which domain invariants and conflict patterns determine the design?
- **(L)** How would you design reliability architecture?
- **(A)** How would you govern reliability across an enterprise?

---

## 51. Security Architecture (Senior)

- **(S)** What is edge identity?
  - What is service identity?
- **(S)** What is zero-trust networking?
- **(S)** What is token exchange?
  - What is delegation?
- **(S)** What is tenant isolation?
- **(S)** What is central policy with local enforcement?
- **(S)** A valid user token is blindly forwarded through every service.
  - How would audience, scope, delegation, and service identity be enforced?
- **(S)** An API Gateway authorizes requests, but an internal service can be called directly.
  - Where must authorization be enforced?
- **(L)** How would you design security architecture?
- **(A)** How would you govern security across an enterprise?

---

## 52. Platform Architecture

- **(S)** What is service discovery?
  - What is traffic management?
- **(S)** What is a messaging platform?
- **(S)** What is an observability platform?
- **(S)** What is configuration distribution?
  - What is secret distribution?
- **(S)** What are service mesh adoption criteria?
- **(S)** A Service Mesh adds measurable latency to every call.
  - What security and operational value would justify keeping it?
- **(L)** How would you design platform architecture?
- **(A)** How would you govern platform architecture?

---

## 53. Governance

- **(S)** What is a contract compatibility policy?
- **(S)** What is a pattern reference implementation?
- **(S)** What is an architecture decision record?
- **(S)** What are reliability guardrails?
  - What are security guardrails?
- **(S)** What is exception ownership?
  - What is lifecycle ownership?
- **(S)** Platform teams want one mandatory Saga framework for all workflows.
  - Which complexity and recovery requirements justify an exception?
- **(L)** How would you govern patterns across an enterprise?
- **(A)** How would you build a governance model?

---

## 54. Migration Architecture

- **(S)** What is capability-first extraction?
- **(S)** What is Strangler Fig rollout?
- **(S)** What is data ownership transition?
- **(S)** What is coexistence?
  - What is rollback?
- **(S)** How would you prevent a distributed monolith during migration?
- **(S)** A legacy monolith must be decomposed while features continue shipping.
  - How would Strangler Fig, Anti-Corruption Layer, and data migration work together?
- **(L)** How would you design a migration architecture?
- **(A)** How would you govern migration across an enterprise?

---

## 55. Architecture Outcomes

- **(S)** What is team autonomy?
  - How would you measure it?
- **(S)** What is change lead time?
  - How would you measure it?
- **(S)** What is reliability?
  - What is blast radius?
- **(S)** What is operability?
- **(S)** What is security?
- **(S)** What is cost?
- **(S)** How do you measure whether a microservices pattern improved the system?
- **(S)** Operational cost is rising faster than product value.
  - How would you identify patterns and services to simplify or consolidate?
- **(L)** How would you define architecture outcomes?
- **(A)** How would you measure architecture success?

---

## 56. Scenario-Based Questions — Data Consistency & Messaging Failures

**S1. Missing Event After Commit**
An order is committed to the database, but the event announcing it is never published.
- Which pattern closes this failure window?
- How would you implement it?

**S2. Duplicate Payment**
A broker redelivers a payment event and a customer is charged twice.
- How would Inbox, idempotency keys, and business constraints protect the operation?
- What would you change?

**S3. Outbox Publisher Crash**
An Outbox publisher crashes after sending a message but before marking it published.
- What duplicate behavior must the consumer handle?
- How would you fix it?

**S4. Out-of-Order Messages**
Messages for the same account arrive out of order.
- How would partitioning, sequence numbers, and business rules shape the solution?
- What would you change?

**S5. Poison Message**
A poison message fails every retry and blocks its partition.
- How would retry queues, dead-letter handling, and operator workflows work?
- What would you implement?

**S6. Outbox Backlog**
An Outbox table grows continuously and publishing falls behind.
- How would you address indexing, polling, batching, retention, and ordering?
- What would you change?

**S7. Stale Materialized View**
A materialized view misses one event and remains silently incorrect.
- How would you detect, replay, or rebuild it?
- What would you change?

**S8. Broker Unavailable**
The message broker is unavailable after a local transaction commits.
- How should the service continue and recover?
- What would you implement?

---

## 57. Scenario-Based Questions — Workflow & Saga Decisions

**S9. Checkout Saga Choice**
Checkout spans order, inventory, payment, and shipping services.
- Would you use Saga choreography or orchestration, and what owns workflow state?
- What would you choose?

**S10. Partial Failure Compensation**
Payment succeeds, but inventory reservation fails.
- What compensation is valid, and which actions may require manual recovery?
- What would you design?

**S11. Saga Timeout**
A Saga times out while one participant is still processing.
- How would you handle late responses and duplicate compensation?
- What would you change?

**S12. Event Cycle in Choreography**
A choreography-based workflow forms an event cycle that no team understands.
- When would you introduce an orchestrator?
- What would you recommend?

**S13. God Orchestrator**
A central orchestrator has become a business-logic god service.
- Which decisions should move back to participating services?
- What would you change?

**S14. Immediate Rollback Request**
The business asks for an immediate rollback across five services.
- How would you distinguish technical rollback from compensating business actions?
- What would you recommend?

**S15. Long-Running Human Workflow**
A long-running onboarding process takes days and includes human approval.
- How would a Process Manager persist state and resume safely?
- What would you design?

---

## 58. Scenario-Based Questions — Communication & Resilience Failures

**S16. Synchronous Fan-Out**
One request synchronously calls eight services, and availability declines.
- How would aggregation, data replication, asynchronous work, or boundary changes help?
- What would you change?

**S17. Retry Storm**
Retries exist in the client, gateway, service mesh, and service code, causing a traffic storm.
- Where should retry ownership live?
- What would you change?

**S18. Circuit Breaker Misfire**
A Circuit Breaker opens because of caller timeouts even though the dependency still completes work.
- How would timeout and cancellation semantics change?
- What would you fix?

**S19. Noncritical Service Blocks Checkout**
A noncritical recommendation service outage prevents checkout.
- How would Bulkhead and graceful-degradation patterns isolate it?
- What would you change?

**S20. Slow Optional Service in Aggregation**
A Gateway Aggregation endpoint waits for one slow optional service.
- How would deadlines, partial responses, and fallbacks work?
- What would you design?

**S21. Hidden Remote Call in Repository**
A Proxy hides a remote call behind a repository-like interface, so callers assume local performance.
- How would you expose latency and failure semantics?
- What would you change?

**S22. Queue Backpressure**
Queue producers overwhelm consumers until storage and processing lag become unsafe.
- How would backpressure and load shedding apply?
- What would you change?

**S23. Mesh Retry Duplicates**
A Service Mesh retry duplicates non-idempotent operations.
- Which policy belongs in application-aware code instead?
- What would you change?

---

## 59. Scenario-Based Questions — Boundary & Data-Architecture Decisions

**S24. Shared Database Requires Coordination**
Two services share a database and require coordinated deployments.
- How would you separate ownership incrementally?
- What would you do first?

**S25. Merge or Split Decision**
Two proposed services always change together, share one transaction, and call each other frequently.
- Should they be merged?
- What would you recommend?

**S26. Cross-Service Reporting**
A reporting page needs data from twelve services.
- Would you choose API Composition, CQRS projections, CDC, or an analytical store?
- What would you choose?

**S27. Shared Domain Entities**
Several services share the same NuGet package containing domain entities.
- What coupling does this create, and what should be shared instead?
- What would you change?

**S28. Different Customer Meanings**
Sales and Support use different meanings of `Customer`.
- How would bounded contexts and an Anti-Corruption Layer prevent one shared model?
- What would you design?

**S29. Pass-Through Service**
A service only forwards requests and owns no data or behavior.
- What evidence would justify keeping it?
- What would you recommend?

**S30. Simple CRUD Context**
A bounded context is simple CRUD.
- Should it adopt CQRS, Event Sourcing, and a message broker?
- What would you recommend?

**S31. Vendor API Leakage**
A frequently changing vendor API leaks through several services.
- Where should translation and compatibility logic live?
- What would you change?

---

## 60. Scenario-Based Questions — Performance & Scalability

**S32. Hot Partition from Celebrity**
A celebrity user creates a hot partition in an event stream.
- How would keys, sharding, and workload isolation change?
- What would you change?

**S33. Global Gateway Bottleneck**
A global Gateway becomes the bottleneck and a single failure domain.
- How would you partition and deploy the edge layer?
- What would you change?

**S34. Noisy Neighbor Tenant**
One noisy tenant exhausts shared service capacity.
- Would quotas, bulkheads, or cell isolation provide the right boundary?
- What would you choose?

**S35. Stale Read Model Under Load**
A CQRS read model is fast but several minutes stale during peak load.
- How would you balance freshness, throughput, and user expectations?
- What would you change?

**S36. Large Event Payloads**
Event-Carried State Transfer produces large payloads and high broker cost.
- How would you choose the minimum stable contract?
- What would you change?

**S37. Service Mesh Latency**
A service mesh adds measurable latency to every call.
- What security and operational value would justify keeping it?
- What would you recommend?

**S38. Ordering vs Throughput**
Competing consumers increase throughput but break per-customer ordering.
- How would you partition work safely?
- What would you change?

---

## 61. Scenario-Based Questions — Security & Production Operations

**S39. Token Forwarding**
A valid user token is blindly forwarded through every service.
- How would audience, scope, delegation, and service identity be enforced?
- What would you change?

**S40. Gateway-Only Authorization**
An API Gateway authorizes requests, but an internal service can be called directly.
- Where must authorization be enforced?
- What would you change?

**S41. Insecure BFF Storage**
A Backend for Frontend stores browser tokens insecurely.
- How would secure cookies and server-side token handling change the design?
- What would you change?

**S42. Traces End at Broker**
Distributed traces end at the broker.
- How would correlation and causation context cross asynchronous boundaries?
- What would you change?

**S43. DLQ Sensitive Payloads**
A Dead-Letter Queue contains sensitive payloads and broad operator access.
- How would retention, encryption, redaction, and authorization apply?
- What would you change?

**S44. Missing Tenant Filter**
A tenant filter is missing in one consumer and cross-tenant data is updated.
- Which defense-in-depth controls belong in message, application, and database layers?
- What would you change?

---

## 62. Scenario-Based Questions — Senior & Architect Decisions

**S45. Extract One Capability**
A modular monolith needs independent scaling for one capability.
- What evidence and migration pattern justify extracting it?
- What would you recommend?

**S46. Coordination Required for Every Release**
A company has hundreds of services but every release requires coordination.
- Which boundary, contract, and data patterns would you revisit?
- What would you do?

**S47. Event Sourcing for Audit**
Teams want Event Sourcing mainly for audit history.
- What simpler alternatives should be evaluated first?
- What would you recommend?

**S48. Mesh Duplicates Resilience**
A proposed Service Mesh duplicates gateway and application resilience behavior.
- How would you assign clear responsibilities?
- What would you do?

**S49. Active-Active Conflicts**
An active-active multi-region system accepts conflicting writes.
- Which domain invariants and conflict patterns determine the design?
- What would you design?

**S50. Legacy Migration with Weekly Shipping**
A legacy monolith must be decomposed while features continue shipping.
- How would Strangler Fig, Anti-Corruption Layer, and data migration work together?
- What would you do?

**S51. Mandatory Saga Framework**
Platform teams want one mandatory Saga framework for all workflows.
- Which complexity and recovery requirements justify an exception?
- What would you recommend?

**S52. Cost vs Value**
Operational cost is rising faster than product value.
- How would you identify patterns and services to simplify or consolidate?
- What would you do?

---

## 63. Code Reading & Debugging

Read each snippet. What is wrong, and how would you fix it?

**(S)** Dual write without Outbox
```csharp
public async Task Handle(PlaceOrderCommand command)
{
    var order = new Order(command.Items);
    _dbContext.Orders.Add(order);
    await _dbContext.SaveChangesAsync();
    await _eventPublisher.PublishAsync(new OrderPlacedEvent(order.Id));
}
```

**(S)** Consumer without idempotency
```csharp
public async Task Handle(PaymentReceivedEvent evt)
{
    var order = await _repository.GetByIdAsync(evt.OrderId);
    order.MarkAsPaid();
    await _repository.SaveAsync(order);
}
```

**(S)** Outbox without deduplication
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

**(S)** Synchronous fan-out
```csharp
var customer = await _customerService.GetAsync(id);
var orders = await _orderService.GetAsync(id);
var payments = await _paymentService.GetAsync(id);
var shipments = await _shipmentService.GetAsync(id);
```

**(S)** Retry without jitter
```csharp
for (int i = 0; i < 5; i++)
{
    try { await _client.GetAsync(url); break; }
    catch { await Task.Delay(1000); }
}
```

**(S)** Circuit breaker without half-open
```csharp
if (_failureCount > 5)
    throw new CircuitBreakerOpenException();
```

**(S)** Gateway aggregation without timeout
```csharp
public async Task<OrderView> GetOrderAsync(Guid id)
{
    var order = await _orderService.GetAsync(id);
    var customer = await _customerService.GetAsync(order.CustomerId);
    var payments = await _paymentService.GetAsync(id);
    return new OrderView(order, customer, payments);
}
```

**(S)** Saga without compensation
```csharp
public async Task Handle(PlaceOrderCommand command)
{
    await _orderService.CreateAsync(command);
    await _inventoryService.ReserveAsync(command);
    await _paymentService.ChargeAsync(command);
}
```

**(S)** Choreography with implicit workflow
```csharp
public async Task Handle(OrderPlacedEvent evt)
{
    await _inventoryService.ReserveAsync(evt.OrderId);
    await _eventPublisher.PublishAsync(new InventoryReservedEvent(evt.OrderId));
}
```

**(S)** Event with internal domain types
```csharp
public class OrderPlacedIntegrationEvent
{
    public Order Order { get; set; }
    public List<OrderLine> Lines { get; set; }
}
```

**(S)** Shared database with cross-service join
```csharp
var orders = await _dbContext.Orders
    .Join(_dbContext.Customers, o => o.CustomerId, c => c.Id, (o, c) => new { o, c })
    .ToListAsync();
```

**(S)** Service mesh retry without idempotency
```yaml
retries:
  attempts: 3
  perTryTimeout: 2s
```

**(S)** DLQ without redaction
```csharp
public async Task HandlePoisonMessage(Message message)
{
    await _dlq.SendAsync(message);
}
```

**(S)** Read model without rebuild
```csharp
public async Task Handle(OrderUpdatedEvent evt)
{
    var projection = await _readDb.Orders.FindAsync(evt.OrderId);
    projection.Status = evt.Status;
    await _readDb.SaveChangesAsync();
}
```

**(S)** Missing causation ID
```csharp
public async Task Handle(OrderPlacedEvent evt)
{
    _logger.LogInformation("Processing order {OrderId}", evt.OrderId);
    await _eventPublisher.PublishAsync(new InventoryReservedEvent(evt.OrderId));
}
```

**(S)** Tenant filter missing in consumer
```csharp
public async Task Handle(OrderPlacedEvent evt)
{
    var order = await _db.Orders.FindAsync(evt.OrderId);
    order.Status = OrderStatus.Confirmed;
    await _db.SaveChangesAsync();
}
```

**(S)** Bulkhead missing for optional service
```csharp
public async Task<OrderView> GetOrderAsync(Guid id)
{
    var order = await _orderService.GetAsync(id);
    var recommendations = await _recommendationService.GetAsync(id);
    return new OrderView(order, recommendations);
}
```

**(S)** Backpressure missing
```csharp
while (true)
{
    var message = await _queue.ReceiveAsync();
    await _processor.ProcessAsync(message);
}
```

**(S)** CQRS without eventual consistency handling
```csharp
public async Task<IActionResult> GetOrder(Guid id)
{
    var order = await _commandDb.Orders.FindAsync(id);
    return Ok(order);
}
```

**(S)** Anti-corruption layer missing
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

---

## 64. Real-World Scenario Scripts

**S53. The Missing Event**
An order is committed but the integration event is never published.
- How would you investigate?
- What pattern would you apply?
- How would you prevent recurrence?

**S54. The Duplicate Charge**
Customers are charged twice.
- How would you investigate?
- What pattern would you apply?
- How would you prevent recurrence?

**S55. The Stuck Saga**
A long-running process remains in progress indefinitely.
- How would you diagnose?
- What would you add?
- How would you recover?

**S56. The Retry Storm**
A retry policy causes a traffic storm.
- How would you investigate?
- Where should retry ownership live?
- How would you prevent recurrence?

**S57. The Shared Database**
Multiple services share tables.
- How would you untangle?
- What pattern would you apply?
- How would you migrate?

**S58. The Distributed Monolith**
Services must deploy together.
- How would you diagnose?
- What pattern would you apply?
- How would you fix?

**S59. The Hot Partition**
One key overloads a partition.
- How would you diagnose?
- What pattern would you apply?
- How would you prevent?

**S60. The Stale Read Model**
A read model is incorrect.
- How would you detect?
- What pattern would you apply?
- How would you prevent?

**S61. The DLQ Growth**
A dead-letter queue grows continuously.
- How would you investigate?
- What pattern would you apply?
- How would you prevent?

**S62. The Gateway Bottleneck**
A gateway becomes a bottleneck.
- How would you diagnose?
- What pattern would you apply?
- How would you fix?

**S63. The Tenant Leak**
One tenant accesses another's data.
- How would you investigate?
- What pattern would you apply?
- How would you prevent?

**S64. The Event Schema Break**
An event change breaks consumers.
- How would you detect?
- What pattern would you apply?
- How would you prevent?

**S65. The Noisy Neighbor**
One tenant exhausts shared capacity.
- How would you diagnose?
- What pattern would you apply?
- How would you prevent?

**S66. The Slow Aggregation**
A gateway aggregation endpoint times out.
- How would you investigate?
- What pattern would you apply?
- How would you fix?

**S67. The Service Mesh Cost**
A service mesh adds latency and cost.
- How would you evaluate?
- What pattern would you apply?
- What would you recommend?

**S68. The Pattern Overload**
A team applies every pattern to a simple CRUD service.
- How would you simplify?
- What would you remove?
- How would you prevent?

**S69. The Coordination Problem**
Every release requires coordination.
- How would you diagnose?
- What patterns would you apply?
- How would you measure progress?

**S70. The Migration Decision**
A monolith must be decomposed.
- How would you identify boundaries?
- What patterns would you apply?
- How would you sequence?

---