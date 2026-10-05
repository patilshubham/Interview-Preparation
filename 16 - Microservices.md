# Microservices — Complete Interview Questions

Practical questions only. No repetition. Levels: **J** Junior · **M** Mid · **S** Senior · **L** Lead · **A** Architect. Follow-ups indented where they naturally occur in a real interview.

---

## 1. Prerequisites & Distributed-System Fundamentals

- **(J)** What is a distributed system?
  - How does it differ from a single-process application?
- **(J)** What is network latency?
  - Why does it matter?
- **(J)** What is partial failure?
  - Give an example.
- **(M)** What is concurrency in a distributed system?
  - How does it differ from single-machine concurrency?
- **(M)** What is data consistency?
  - Why is it harder across services?
- **(S)** What is the fallacies of distributed computing?
  - Which one causes the most production incidents?
- **(S)** How would you explain partial failure to a developer new to distributed systems?
  - What assumptions would you correct?
- **(L)** How would you prepare a team for distributed-system complexity?
  - What would you teach first?

---

## 2. Microservice Definition & Characteristics

- **(J)** What is a microservice?
  - What makes it "micro"?
- **(J)** What is business capability ownership?
  - Why does it matter?
- **(M)** What is independent deployment?
  - Why is it important?
- **(M)** What is autonomous change?
  - How does it differ from independent deployment?
- **(S)** What is an explicit service contract?
  - Why is it necessary?
- **(S)** What is independent data ownership?
  - What problems does shared data cause?
- **(S)** What characteristics distinguish microservices from a distributed monolith?
  - How would you recognize one?
- **(L)** How do you define a microservice for an organization?
  - What criteria would you set?
- **(A)** How would you govern microservice definition across teams?

---

## 3. Reasons to Use Microservices

- **(J)** Why would a team choose microservices?
- **(M)** How do microservices enable independent team delivery?
- **(M)** What is targeted scaling?
  - How does it differ from scaling a monolith?
- **(S)** What is fault isolation?
  - How does it work?
- **(S)** What is technology autonomy?
  - What are the trade-offs?
- **(S)** What is release autonomy?
  - What does it require?
- **(S)** A team proposes splitting a CRUD application into 30 services.
  - What evidence would you require before approving the split?
- **(L)** How would you evaluate whether microservices are justified?
  - What factors matter?
- **(A)** How would you decide between microservices and a modular monolith at enterprise level?

---

## 4. Costs of Microservices

- **(J)** What is network complexity?
  - Why does it increase?
- **(M)** What is operational complexity?
  - How does it grow with service count?
- **(M)** What is eventual consistency?
  - Why does it complicate business logic?
- **(S)** Why is testing harder with microservices?
  - What makes debugging harder?
- **(S)** What is deployment overhead?
  - What is observability overhead?
- **(S)** Hundreds of small services create excessive operational cost.
  - How would you identify candidates to consolidate?
- **(L)** How would you manage the costs of microservices?
  - What would you standardize?
- **(A)** How would you balance microservice benefits against organizational cost?

---

## 5. Microservices vs Alternatives

- **(J)** What is a monolith?
  - What is a modular monolith?
- **(M)** What is service-oriented architecture?
  - How does it differ from microservices?
- **(S)** When should you choose a modular monolith instead of microservices?
  - What factors matter?
- **(S)** When would you choose SOA over microservices?
  - What are the trade-offs?
- **(S)** A company wants microservices to make teams faster, but all releases still require a central coordination meeting.
  - What organizational and technical coupling would you address?
- **(L)** How would you choose between monolith, modular monolith, and microservices?
- **(A)** How would you govern architecture choice across an enterprise?

---

## 6. Choosing Service Boundaries

- **(J)** What is a business capability?
  - How would you identify one?
- **(M)** What is a bounded context?
  - How does it help define boundaries?
- **(M)** What is high cohesion?
  - What is loose coupling?
- **(S)** How do you avoid service-per-table designs?
  - What problems do they cause?
- **(S)** How do you avoid service-per-entity designs?
  - What would you do instead?
- **(S)** How do you find transactional boundaries?
  - What would you look for?
- **(S)** Two services frequently require the same transaction and are always deployed together.
  - Would you merge them or change their interaction?
- **(S)** A modular monolith must support independently scaling one business capability.
  - Would you extract a service, and what boundary and migration plan would you use?
- **(L)** How would you discover service boundaries?
  - What techniques would you use?
- **(A)** How would you govern service boundaries across an enterprise?

---

## 7. Service Ownership

- **(J)** Who owns a service?
  - What does ownership include?
- **(M)** What is code ownership?
  - What is data ownership?
- **(M)** What is deployment ownership?
  - What is production ownership?
- **(S)** What is an independent release lifecycle?
  - What enables it?
- **(S)** What is build-it-run-it responsibility?
  - Why does it matter?
- **(S)** A company wants microservices to make teams faster, but all releases still require a central coordination meeting.
  - What organizational and technical coupling would you address?
- **(S)** Teams can choose any language and infrastructure, but incidents are difficult to support.
  - Where would you standardize and where would you preserve autonomy?
- **(L)** How would you define service ownership?
  - What would you require?
- **(A)** How would you govern ownership across an enterprise?

---

## 8. Communication Basics

- **(J)** What is synchronous request-response?
  - What is asynchronous messaging?
- **(M)** What is an API contract?
  - Why is it important?
- **(S)** When should services communicate synchronously?
  - When should they communicate asynchronously?
- **(S)** What is the difference between a command and an event?
  - When would you use each?
- **(S)** How would you decide between REST and gRPC for service-to-service communication?
  - What factors matter?
- **(S)** A team wants gRPC for every interaction.
  - Which browser, compatibility, debugging, latency, and coupling factors would you evaluate?
- **(S)** Checkout calls five services synchronously and latency rises sharply during peak traffic.
  - How would you find and remove the main sources of latency and availability coupling?
- **(L)** How would you design a communication architecture?
  - What standards would you set?
- **(A)** How would you govern communication patterns across an enterprise?

---

## 9. Data Ownership

- **(J)** What is database per service?
  - Why does it matter?
- **(M)** Why should services not directly access another service's tables?
  - What problems does it cause?
- **(S)** When is data duplication appropriate?
  - How would you manage it?
- **(S)** How do you decide which service owns a piece of data?
  - What factors matter?
- **(S)** Multiple services need customer data.
  - Would you use synchronous calls, replicated data, events, or a shared database?
- **(S)** A shared database prevents independent deployments.
  - How would you separate ownership without a high-risk big-bang migration?
- **(S)** A reporting endpoint needs data owned by ten services.
  - How would you design the query path without runtime fan-out?
- **(L)** How would you design a data ownership architecture?
- **(A)** How would you govern data across an enterprise?

---

## 10. Basic Operational Needs

- **(J)** What is externalized configuration?
  - Why is it important?
- **(J)** What is a health check?
  - What is structured logging?
- **(M)** What is a metric?
  - What is tracing?
- **(S)** What should an effective microservice alert measure?
  - How would you avoid alert fatigue?
- **(S)** What are logs, metrics, and distributed traces each best suited for?
- **(S)** A service is healthy according to its liveness probe but cannot reach its database.
  - How should liveness and readiness differ?
- **(S)** Distributed traces stop at the message broker.
  - How would you preserve trace context through asynchronous processing?
- **(L)** How would you design observability for a microservice?
- **(A)** How would you build a platform observability strategy?

---

## 11. Basic Deployment Model

- **(J)** What is a container image?
  - Why are immutable deployments preferred?
- **(M)** What is environment-specific configuration?
  - How would you manage it?
- **(M)** What is horizontal scaling?
  - How does it work?
- **(S)** What is a rolling deployment?
  - How does it work?
- **(S)** What are readiness, liveness, and startup probes?
  - How do they differ?
- **(S)** Pods repeatedly restart during traffic spikes even though CPU is low.
  - How would you investigate memory limits, probes, thread pools, and downstream waits?
- **(L)** How would you design a deployment pipeline for microservices?
- **(A)** How would you govern deployment across an enterprise?

---

## 12. Service Decomposition

- **(S)** What is decomposition by business capability?
  - How would you do it?
- **(S)** What is a bounded context?
  - How does it guide decomposition?
- **(S)** What is team ownership?
  - How does it influence boundaries?
- **(S)** What is the Strangler pattern?
  - When would you use it?
- **(S)** What is a nanoservice?
  - Why is it a problem?
- **(S)** What is a distributed monolith?
  - How would you recognize one?
- **(S)** How would you avoid creating a distributed monolith?
  - What would you check?
- **(S)** A large monolith must migrate to microservices.
  - How would you sequence decomposition?
- **(L)** How would you lead a service decomposition?
- **(A)** How would you govern decomposition across an enterprise?

---

## 13. Synchronous Communication

- **(S)** What is REST?
  - What is gRPC?
- **(S)** What is request-response latency?
  - How does it cause availability coupling?
- **(S)** What is API versioning?
  - What is backward compatibility?
- **(S)** What is a timeout?
  - What is cancellation propagation?
- **(S)** What is idempotency?
  - How would you implement it?
- **(S)** What is a standard error contract?
  - Why is it important?
- **(S)** A public operation may be retried by clients and gateways.
  - How would you design idempotency and response replay?
- **(S)** A service continues calling an old IP after another service is redeployed.
  - How would you investigate DNS caching and connection lifetime?
- **(S)** An ASP.NET Core service develops socket exhaustion under load.
  - What `HttpClient` usage and connection settings would you inspect?
- **(L)** How would you design synchronous communication?
- **(A)** How would you govern API contracts across an enterprise?

---

## 14. Asynchronous Communication

- **(S)** What is a command?
  - What is an event?
- **(S)** What is a queue?
  - What is publish-subscribe?
- **(S)** What is event-driven integration?
  - How does it work?
- **(S)** What is a message schema?
  - How would you version it?
- **(S)** What is consumer independence?
  - Why does it matter?
- **(S)** A service emits very detailed internal events consumed by many teams.
  - How would you redesign event ownership and contracts?
- **(S)** A queue backlog grows for hours while consumers appear healthy.
  - Which throughput, partitioning, poison-message, and dependency metrics would you inspect?
- **(S)** An outbox publisher cannot keep up with writes.
  - How would you scale publication while preserving required ordering?
- **(L)** How would you design asynchronous communication?
- **(A)** How would you govern event contracts across an enterprise?

---

## 15. Data & Consistency

- **(S)** What is a local ACID transaction?
  - What can it cover?
- **(S)** What is eventual consistency?
  - When is it acceptable?
- **(S)** What is the Saga pattern?
  - How does it work?
- **(S)** What is choreography?
  - What is orchestration?
  - How do they differ?
- **(S)** What is the Transactional Outbox?
  - How would you implement it?
- **(S)** What is an idempotent consumer?
  - What is the Inbox pattern?
- **(S)** What is a read model?
  - When would you use one?
- **(S)** The business asks for exactly-once processing across services.
  - How would you translate that request into achievable guarantees?
- **(S)** A retry policy causes some customers to be charged twice.
  - What failed in the API and client design, and how would you make retries safe?
- **(L)** How would you design consistency across services?
- **(A)** How would you govern data consistency across an enterprise?

---

## 16. Resilience Patterns

- **(S)** What is a timeout?
  - Why must every remote call have one?
- **(S)** What is a retry with exponential backoff?
  - What is jitter?
  - Why is jitter important?
- **(S)** What is a circuit breaker?
  - How does it work?
- **(S)** What is a bulkhead?
  - When would you use one?
- **(S)** What is rate limiting?
  - What is fallback?
  - What is graceful degradation?
- **(S)** When should a request be retried?
  - When should it not be?
- **(S)** One slow dependency exhausts request threads and connections across several services.
  - Which timeout, bulkhead, and load-shedding changes would you make?
- **(S)** A retry policy causes some customers to be charged twice.
  - What failed in the API and client design, and how would you make retries safe?
- **(L)** How would you design a resilience strategy?
- **(A)** How would you govern resilience across an enterprise?

---

## 17. Service Discovery & Traffic Management

- **(S)** What is client-side service discovery?
  - What is server-side service discovery?
- **(S)** What is load balancing?
  - How does it work?
- **(S)** What is an API gateway?
  - What responsibilities does it have?
- **(S)** What is a reverse proxy?
  - How does it differ from a gateway?
- **(S)** What is the difference between an API gateway and a service mesh?
  - When would you use each?
- **(S)** A service continues calling an old IP after another service is redeployed.
  - How would you investigate DNS caching and connection lifetime?
- **(L)** How would you design service discovery and traffic management?
- **(A)** How would you govern traffic management across an enterprise?

---

## 18. Security

- **(S)** What is OAuth 2.0?
  - What is OpenID Connect?
- **(S)** What is a JWT?
  - How would you validate it?
- **(S)** What is service-to-service identity?
  - How would you implement it?
- **(S)** What is least privilege?
  - How would you apply it?
- **(S)** What is secret management?
  - What is certificate management?
- **(S)** What is authorization at each service boundary?
  - Why is it important?
- **(S)** Security requires browser tokens never to reach internal services.
  - How would you design gateway, BFF, and service identity flows?
- **(S)** How would you secure service-to-service communication?
  - What would you use?
- **(L)** How would you design security for microservices?
- **(A)** How would you govern security across an enterprise?

---

## 19. Observability

- **(S)** What is structured logging?
  - What is centralized logging?
- **(S)** What is a metric?
  - What is a dashboard?
- **(S)** What is distributed tracing?
  - How does it work?
- **(S)** What is a correlation ID?
  - What is a trace ID?
- **(S)** What is OpenTelemetry?
  - What does it provide?
- **(S)** What is a service-level indicator?
  - What is a service-level objective?
- **(S)** Distributed traces stop at the message broker.
  - How would you preserve trace context through asynchronous processing?
- **(S)** A service is healthy according to its liveness probe but cannot reach its database.
  - How should liveness and readiness differ?
- **(L)** How would you design observability for microservices?
- **(A)** How would you govern observability across an enterprise?

---

## 20. Testing Strategy

- **(S)** What is a unit test?
  - What is an integration test?
- **(S)** What is a component test?
  - What is a contract test?
- **(S)** What is a consumer-driven contract test?
  - How does it reduce integration risk?
- **(S)** What is an end-to-end test?
  - When would you use one?
- **(S)** What is a test environment?
  - How would you isolate dependencies?
- **(S)** How would you test eventual consistency?
  - How would you test message redelivery?
- **(S)** How do consumer-driven contract tests reduce integration risk?
  - What would you cover?
- **(L)** How would you design a testing strategy for microservices?
- **(A)** How would you govern testing across an enterprise?

---

## 21. ASP.NET Core Implementation

- **(S)** What is a controller?
  - What is a Minimal API?
- **(S)** What is `ProblemDetails`?
  - Why is it important?
- **(S)** What is `IHttpClientFactory`?
  - Why should you use it?
- **(S)** What is a resilience handler?
  - How would you implement one?
- **(S)** What is a health check?
  - How does it support orchestration?
- **(S)** What is a background service?
  - How should it handle graceful shutdown?
- **(S)** How should cancellation tokens propagate?
  - What would you check?
- **(S)** How would you diagnose thread-pool starvation?
  - What would you look for?
- **(S)** An ASP.NET Core service develops socket exhaustion under load.
  - What `HttpClient` usage and connection settings would you inspect?
- **(L)** How would you implement a microservice in ASP.NET Core?
- **(A)** How would you standardize ASP.NET Core microservice implementation?

---

## 22. Container Orchestration Essentials

- **(S)** What is a readiness probe?
  - What is a liveness probe?
  - What is a startup probe?
- **(S)** What is a resource request?
  - What is a resource limit?
- **(S)** What is a rolling deployment?
  - How does it work?
- **(S)** What is autoscaling?
  - How does it work?
- **(S)** Pods repeatedly restart during traffic spikes even though CPU is low.
  - How would you investigate memory limits, probes, thread pools, and downstream waits?
- **(S)** A service is healthy according to its liveness probe but cannot reach its database.
  - How should liveness and readiness differ?
- **(L)** How would you design orchestration for microservices?
- **(A)** How would you govern orchestration across an enterprise?

---

## 23. Distributed-System Guarantees

- **(S)** What is strong consistency?
  - What is eventual consistency?
- **(S)** What is CAP theorem?
  - What is PACELC?
- **(S)** What is availability during network partitions?
- **(S)** What are clock limitations?
  - What are ordering limitations?
- **(S)** The business asks for exactly-once processing across services.
  - How would you translate that request into achievable guarantees?
- **(S)** A process requires immediate consistency across geographically distributed services.
  - How would you challenge or reshape the requirement?
- **(L)** How would you reason about distributed-system guarantees?
- **(A)** How would you govern consistency trade-offs across an enterprise?

---

## 24. Message Delivery Semantics

- **(S)** What is at-most-once delivery?
  - What is at-least-once delivery?
- **(S)** What are the practical limits of exactly-once?
  - Why is it difficult?
- **(S)** What is an idempotency key?
  - How would you use one?
- **(S)** What is deduplication?
  - How would you implement it?
- **(S)** What is message ordering?
  - What is partitioning?
- **(S)** What is a poison message?
  - What is a dead-letter queue?
- **(S)** A queue backlog grows for hours while consumers appear healthy.
  - Which throughput, partitioning, poison-message, and dependency metrics would you inspect?
- **(S)** A message broker redelivers a payment event and the customer is charged twice.
  - How would you make processing safe?
- **(L)** How would you design message delivery?
- **(A)** How would you govern message delivery across an enterprise?

---

## 25. Distributed Transactions

- **(S)** Why is two-phase commit usually avoided?
  - What problems does it cause?
- **(S)** What is Saga state?
  - What is compensation?
- **(S)** What is an outbox relay?
  - How would you handle failure?
- **(S)** What are retry-safe side effects?
  - How would you design them?
- **(S)** What is business rollback?
  - What is technical rollback?
- **(S)** A checkout process spans five services.
  - How would you design consistency?
- **(S)** A retry policy causes some customers to be charged twice.
  - What failed in the API and client design, and how would you make retries safe?
- **(L)** How would you design distributed transactions?
- **(A)** How would you govern transactional consistency across an enterprise?

---

## 26. Cascading-Failure Prevention

- **(S)** What is an end-to-end latency budget?
  - Why does it matter?
- **(S)** What is retry amplification?
  - How would you prevent it?
- **(S)** What is backpressure?
  - What is load shedding?
- **(S)** What is queue-based load leveling?
- **(S)** What is a thundering herd?
  - How would you prevent it?
- **(S)** What is dependency isolation?
  - How would you implement it?
- **(S)** One slow dependency exhausts request threads and connections across several services.
  - Which timeout, bulkhead, and load-shedding changes would you make?
- **(S)** A retry policy causes some customers to be charged twice.
  - What failed in the API and client design, and how would you make retries safe?
- **(L)** How would you prevent cascading failures?
- **(A)** How would you govern cascading-failure prevention?

---

## 27. Advanced API & Event Evolution

- **(S)** What is an additive contract change?
  - Why is it safer?
- **(S)** What is a tolerant reader?
  - Why is it important?
- **(S)** What is consumer compatibility testing?
- **(S)** What is expand-and-contract?
  - How would you apply it to events?
- **(S)** What is event schema versioning?
- **(S)** What is a deprecation window?
  - How would you manage it?
- **(S)** A canary deployment works until it publishes an event old consumers cannot parse.
  - How would you make deployments contract-safe?
- **(S)** An integration event schema must change while old consumers remain deployed.
  - How would you evolve the contract?
- **(L)** How would you design API and event evolution?
- **(A)** How would you govern contract evolution across an enterprise?

---

## 28. Performance & Scalability

- **(S)** What are chatty service calls?
  - How would you reduce them?
- **(S)** What is batching?
  - What is aggregation?
- **(S)** What is caching?
  - What is invalidation?
- **(S)** What is connection pooling?
  - What is socket exhaustion?
- **(S)** What is queue lag?
  - What is consumer throughput?
- **(S)** What is a hot partition?
  - How would you handle one?
- **(S)** What is serialization cost?
  - What is payload size?
- **(S)** What is horizontal scaling?
  - What is statelessness?
- **(S)** A flash sale overloads one inventory key while the rest of the system is underused.
  - How would you handle contention and hot partitioning?
- **(S)** Autoscaling adds pods, but throughput does not improve because all instances share one constrained database.
  - What would you change?
- **(S)** A cache reduces latency but occasionally serves invalid business data.
  - How would you define ownership, freshness, and invalidation?
- **(L)** How would you optimize performance across microservices?
- **(A)** How would you govern performance across an enterprise?

---

## 29. Production Networking

- **(S)** What is a DNS change?
  - How can it cause stale connections?
- **(S)** What is TLS termination?
  - How does it work?
- **(S)** What is connection reuse?
  - Why does it matter?
- **(S)** What is HTTP/2?
  - What is gRPC?
  - How do they differ?
- **(S)** What are transient network failures?
  - How would you handle them?
- **(S)** A service continues calling an old IP after another service is redeployed.
  - How would you investigate DNS caching and connection lifetime?
- **(S)** An ASP.NET Core service develops socket exhaustion under load.
  - What `HttpClient` usage and connection settings would you inspect?
- **(L)** How would you design production networking?
- **(A)** How would you govern networking across an enterprise?

---

## 30. Deployment Reliability

- **(S)** What is a rolling release?
  - What is a blue-green release?
  - What is a canary release?
- **(S)** What is graceful shutdown?
  - What is request draining?
- **(S)** What is a backward-compatible database deployment?
- **(S)** What is a feature flag?
  - How would you use one?
- **(S)** What are rollback constraints?
- **(S)** A canary deployment works until it publishes an event old consumers cannot parse.
  - How would you make deployments contract-safe?
- **(S)** A critical service needs regional failover with minimal data loss.
  - How would RTO, RPO, consistency, and traffic routing shape the design?
- **(L)** How would you design deployment reliability?
- **(A)** How would you govern deployment across an enterprise?

---

## 31. Advanced Observability

- **(S)** What is trace context propagation?
  - How does it work through HTTP?
  - How does it work through messaging?
- **(S)** What is sampling?
  - What are the trade-offs?
- **(S)** What is a high-cardinality metric?
  - Why is it risky?
- **(S)** What is the RED method?
  - What is the USE method?
- **(S)** What is queue telemetry?
  - What is dependency telemetry?
- **(S)** What is log, metric, and trace correlation?
- **(S)** Distributed traces stop at the message broker.
  - How would you preserve trace context through asynchronous processing?
- **(L)** How would you design advanced observability?
- **(A)** How would you govern observability across an enterprise?

---

## 32. Security Hardening

- **(S)** What is zero-trust service communication?
  - How would you implement it?
- **(S)** What is mutual TLS?
  - When would you use it?
- **(S)** What is token audience validation?
  - What is scope validation?
- **(S)** What is key rotation?
  - What is certificate rotation?
- **(S)** What is SSRF?
  - How would you prevent it?
- **(S)** What is supply-chain security?
  - What is container-image security?
- **(S)** Security requires browser tokens never to reach internal services.
  - How would you design gateway, BFF, and service identity flows?
- **(S)** A service can be tricked into calling internal metadata endpoints.
  - How would you mitigate SSRF?
- **(L)** How would you harden microservice security?
- **(A)** How would you govern security across an enterprise?

---

## 33. Production Troubleshooting

- **(S)** How would you decompose latency across dependencies?
- **(S)** How would you diagnose a cascading timeout?
- **(S)** How would you diagnose memory exhaustion?
  - CPU exhaustion?
  - Thread-pool exhaustion?
  - Connection-pool exhaustion?
- **(S)** How would you diagnose a message backlog?
  - What about consumer failure?
- **(S)** How would you diagnose configuration drift?
- **(S)** How would you analyze an intermittent failure?
- **(S)** Checkout calls five services synchronously and latency rises sharply during peak traffic.
  - How would you find and remove the main sources of latency and availability coupling?
- **(S)** One slow dependency exhausts request threads and connections across several services.
  - Which timeout, bulkhead, and load-shedding changes would you make?
- **(L)** How would you lead a production troubleshooting effort?
- **(A)** How would you build a production troubleshooting capability?

---

## 34. Service-Boundary Quality

- **(S)** What is business capability ownership?
  - What is data ownership?
  - What is team ownership?
  - What is change ownership?
- **(S)** What is temporal coupling?
  - What is transactional coupling?
- **(S)** What are signs that services should merge?
  - What are signs they should split?
- **(S)** What is a shared library that couples domain models?
  - Why is it problematic?
- **(S)** Two services frequently require the same transaction and are always deployed together.
  - Would you merge them or change their interaction?
- **(S)** One user request traverses twelve services.
  - How would you decide whether the issue is boundary design, orchestration, or query architecture?
- **(L)** How would you assess service-boundary quality?
- **(A)** How would you govern service boundaries across an enterprise?

---

## 35. Consistency & Business Workflow Design

- **(S)** What is a true business invariant?
  - How would you identify one?
- **(S)** What is a reservation model?
  - What is a confirmation model?
- **(S)** What is compensation?
  - What is manual recovery?
- **(S)** How would you design for duplicate messages?
  - What about out-of-order messages?
- **(S)** The business asks for exactly-once processing across services.
  - How would you translate that request into achievable guarantees?
- **(L)** How would you design business workflows?
- **(A)** How would you govern workflow design across an enterprise?

---

## 36. Data Architecture

- **(S)** What is cross-service reporting?
  - How would you design it?
- **(S)** What is Change Data Capture?
  - How does it work?
- **(S)** What is a materialized view?
  - When would you use one?
- **(S)** What is cache ownership?
  - What is invalidation?
- **(S)** What is data retention?
  - What is deletion across services?
- **(S)** A reporting endpoint needs data owned by ten services.
  - How would you design the query path without runtime fan-out?
- **(L)** How would you design data architecture?
- **(A)** How would you govern data across an enterprise?

---

## 37. Reliability Engineering

- **(S)** What is an SLO?
  - What is an error budget?
- **(S)** What is capacity planning?
  - How would you do it?
- **(S)** What is dependency criticality?
  - How would you map it?
- **(S)** What is failure-mode analysis?
- **(S)** What is chaos testing?
  - What is resilience testing?
- **(S)** What are disaster-recovery objectives?
  - What is RTO?
  - What is RPO?
- **(S)** A critical service needs regional failover with minimal data loss.
  - How would RTO, RPO, consistency, and traffic routing shape the design?
- **(L)** How would you build reliability engineering?
- **(A)** How would you govern reliability across an enterprise?

---

## 38. Operational Ownership

- **(S)** What is build-it-run-it responsibility?
  - How would you implement it?
- **(S)** What is a runbook?
  - Why is it important?
- **(S)** What is incident response?
  - How would you structure it?
- **(S)** What are safe production diagnostics?
  - What would you avoid?
- **(S)** What is post-incident learning?
  - How would you run a blameless review?
- **(S)** Teams can choose any language and infrastructure, but incidents are difficult to support.
  - Where would you standardize and where would you preserve autonomy?
- **(L)** How would you build operational ownership?
- **(A)** How would you govern operations across an enterprise?

---

## 39. Platform Engineering

- **(S)** What is a service template?
  - What is a paved road?
- **(S)** What are central capabilities without runtime coupling?
- **(S)** What are deployment standards?
  - What are identity standards?
  - What are telemetry standards?
  - What are secret-management standards?
- **(S)** What is a self-service environment?
  - How would you build one?
- **(S)** Teams can choose any language and infrastructure, but incidents are difficult to support.
  - Where would you standardize and where would you preserve autonomy?
- **(L)** How would you build a platform?
- **(A)** How would you govern platform engineering?

---

## 40. Cost & Complexity Management

- **(S)** What is infrastructure cost?
  - What is observability cost?
- **(S)** What is network cost?
  - What is data-transfer cost?
- **(S)** What is operational burden per service?
- **(S)** What is FinOps?
  - How would you apply it?
- **(S)** Hundreds of small services create excessive operational cost.
  - How would you identify candidates to consolidate?
- **(L)** How would you manage cost and complexity?
- **(A)** How would you govern cost across an enterprise?

---

## 41. Evolutionary Architecture

- **(S)** What is an architecture fitness function?
  - How would you implement one?
- **(S)** What is dependency governance?
  - What is contract governance?
- **(S)** What is incremental service extraction?
- **(S)** How would you recombine incorrectly split services?
- **(S)** A shared database prevents independent deployments.
  - How would you separate ownership without a high-risk big-bang migration?
- **(L)** How would you design for evolutionary architecture?
- **(A)** How would you govern architecture evolution across an enterprise?

---

## 42. .NET Production Concerns

- **(S)** What is thread-pool starvation?
  - How would you diagnose it?
- **(S)** What is blocking call?
  - Why is it dangerous?
- **(S)** What is `HttpClient` lifetime?
  - How does it affect connection management?
- **(S)** What is async propagation?
  - What is cancellation propagation?
- **(S)** What is a hosted-service lifecycle?
  - How should it handle shutdown?
- **(S)** What is memory profiling?
  - What is allocation profiling?
- **(S)** What is OpenTelemetry instrumentation?
  - How would you use it?
- **(S)** What is runtime diagnostics?
  - What tools would you use?
- **(S)** An ASP.NET Core service develops socket exhaustion under load.
  - What `HttpClient` usage and connection settings would you inspect?
- **(S)** How would you diagnose thread-pool starvation?
  - What would you look for?
- **(L)** How would you optimize a .NET microservice?
- **(A)** How would you govern .NET production concerns?

---

## 43. Deciding Whether Microservices Are Justified

- **(S)** What is domain complexity?
  - How does it influence the decision?
- **(S)** What is organizational complexity?
  - How does it influence the decision?
- **(S)** What is team autonomy?
  - How does it influence the decision?
- **(S)** What is independent scaling?
  - What is independent release?
- **(S)** What is operational maturity?
  - How does it influence the decision?
- **(S)** When is a modular monolith the default alternative?
- **(S)** A team proposes splitting a CRUD application into 30 services.
  - What evidence would you require before approving the split?
- **(S)** A company wants microservices to make teams faster, but all releases still require a central coordination meeting.
  - What organizational and technical coupling would you address?
- **(L)** How would you decide whether microservices are justified?
- **(A)** How would you govern the decision across an enterprise?

---

## 44. Enterprise Service Landscape

- **(S)** What is a domain map?
  - What is a bounded-context map?
- **(S)** What is team ownership?
  - How does Conway's Law apply?
- **(S)** What is a service catalog?
  - What is dependency visibility?
- **(S)** How would you avoid uncontrolled service proliferation?
- **(S)** Hundreds of small services create excessive operational cost.
  - How would you identify candidates to consolidate?
- **(L)** How would you design an enterprise service landscape?
- **(A)** How would you govern the landscape across an enterprise?

---

## 45. Integration Architecture

- **(S)** What is synchronous interaction?
  - What is asynchronous interaction?
  - When would you use each?
- **(S)** What is an API gateway?
  - What is a service mesh?
  - How do they differ?
- **(S)** What is an event backbone?
  - What is schema governance?
- **(S)** What is workflow orchestration?
- **(S)** What is external partner integration?
- **(S)** One user request traverses twelve services.
  - How would you decide whether the issue is boundary design, orchestration, or query architecture?
- **(L)** How would you design integration architecture?
- **(A)** How would you govern integration across an enterprise?

---

## 46. Data & Consistency Architecture

- **(S)** What is service-owned operational data?
  - Why does it matter?
- **(S)** What is enterprise reporting?
  - How would you design it?
- **(S)** What is data replication?
  - What is data lineage?
- **(S)** What are consistency requirements by business capability?
  - How would you map them?
- **(S)** What is privacy?
  - What is retention?
  - What is deletion?
- **(S)** A reporting endpoint needs data owned by ten services.
  - How would you design the query path without runtime fan-out?
- **(L)** How would you design data and consistency architecture?
- **(A)** How would you govern data across an enterprise?

---

## 47. Security Architecture

- **(S)** What is an identity provider?
  - What is a trust boundary?
- **(S)** What is user delegation?
  - What is service identity?
- **(S)** What is zero-trust networking?
- **(S)** What is central policy?
  - What is local enforcement?
- **(S)** What is tenant isolation?
- **(S)** What is auditability?
  - What is incident containment?
- **(S)** Security requires browser tokens never to reach internal services.
  - How would you design gateway, BFF, and service identity flows?
- **(L)** How would you design security architecture?
- **(A)** How would you govern security across an enterprise?

---

## 48. Platform & Deployment Architecture

- **(S)** What is container orchestration?
  - What are workload standards?
- **(S)** What is multi-region strategy?
  - What is disaster recovery?
- **(S)** What is progressive delivery?
- **(S)** What is central observability?
- **(S)** What is configuration distribution?
  - What is secret distribution?
- **(S)** A critical service needs regional failover with minimal data loss.
  - How would RTO, RPO, consistency, and traffic routing shape the design?
- **(L)** How would you design platform and deployment architecture?
- **(A)** How would you govern platform architecture across an enterprise?

---

## 49. Migration Architecture

- **(S)** What is a Strangler migration?
  - How would you apply it?
- **(S)** How would you extract by business capability?
- **(S)** What is an Anti-Corruption Layer?
  - When would you use one?
- **(S)** What is data migration?
  - What is synchronization?
- **(S)** What is rollback?
  - What is coexistence?
- **(S)** You are migrating a monolith while features continue shipping weekly.
  - How would you sequence boundaries, data movement, contracts, and rollback?
- **(L)** How would you design a migration architecture?
- **(A)** How would you govern migration across an enterprise?

---

## 50. Governance Without Blocking Autonomy

- **(S)** What is a contract policy?
  - What is a compatibility policy?
- **(S)** What is an SLO baseline?
  - What is a security baseline?
- **(S)** What are technology standardization boundaries?
- **(S)** What is an architecture decision record?
- **(S)** What is a cost review?
  - What is a service-lifecycle review?
- **(S)** Teams can choose any language and infrastructure, but incidents are difficult to support.
  - Where would you standardize and where would you preserve autonomy?
- **(L)** How would you govern without blocking autonomy?
- **(A)** How would you build a governance model across an enterprise?

---

## 51. Scenario-Based Questions — Debugging & Production Failures

**S1. Synchronous Checkout Latency**
Checkout calls five services synchronously and latency rises sharply during peak traffic.
- How would you find and remove the main sources of latency and availability coupling?
- What would you change?

**S2. Duplicate Charges from Retry**
A retry policy causes some customers to be charged twice.
- What failed in the API and client design, and how would you make retries safe?
- What would you change?

**S3. Thread and Connection Exhaustion**
One slow dependency exhausts request threads and connections across several services.
- Which timeout, bulkhead, and load-shedding changes would you make?
- What would you change?

**S4. Liveness vs Readiness**
A service is healthy according to its liveness probe but cannot reach its database.
- How should liveness and readiness differ?
- What would you change?

**S5. Pod Restarts with Low CPU**
Pods repeatedly restart during traffic spikes even though CPU is low.
- How would you investigate memory limits, probes, thread pools, and downstream waits?
- What would you fix?

**S6. Socket Exhaustion**
An ASP.NET Core service develops socket exhaustion under load.
- What `HttpClient` usage and connection settings would you inspect?
- What would you change?

**S7. Stale DNS Endpoint**
A service continues calling an old IP after another service is redeployed.
- How would you investigate DNS caching and connection lifetime?
- What would you fix?

**S8. Queue Backlog**
A queue backlog grows for hours while consumers appear healthy.
- Which throughput, partitioning, poison-message, and dependency metrics would you inspect?
- What would you fix?

**S9. Trace Context Lost**
Distributed traces stop at the message broker.
- How would you preserve trace context through asynchronous processing?
- What would you change?

---

## 52. Scenario-Based Questions — Design & Trade-Off Decisions

**S10. 30-Service Split**
A team proposes splitting a CRUD application into 30 services.
- What evidence would you require before approving the split?
- What would you recommend?

**S11. Coupled Services**
Two services frequently require the same transaction and are always deployed together.
- Would you merge them or change their interaction?
- What would you choose?

**S12. Multiple Services Need Customer Data**
Multiple services need customer data.
- Would you use synchronous calls, replicated data, events, or a shared database?
- What would you design?

**S13. Idempotent Public Operation**
A public operation may be retried by clients and gateways.
- How would you design idempotency and response replay?
- What would you implement?

**S14. Cross-Service Reporting**
A reporting endpoint needs data owned by ten services.
- How would you design the query path without runtime fan-out?
- What would you build?

**S15. gRPC for Everything**
A team wants gRPC for every interaction.
- Which browser, compatibility, debugging, latency, and coupling factors would you evaluate?
- What would you recommend?

**S16. Event Ownership**
A service emits very detailed internal events consumed by many teams.
- How would you redesign event ownership and contracts?
- What would you change?

---

## 53. Scenario-Based Questions — Performance, Scalability & Reliability

**S17. Flash Sale Hot Key**
A flash sale overloads one inventory key while the rest of the system is underused.
- How would you handle contention and hot partitioning?
- What would you change?

**S18. Autoscaling Without Throughput**
Autoscaling adds pods, but throughput does not improve because all instances share one constrained database.
- What would you change?
- What would you measure?

**S19. Cache Serves Invalid Data**
A cache reduces latency but occasionally serves invalid business data.
- How would you define ownership, freshness, and invalidation?
- What would you change?

**S20. Canary with Event Break**
A canary deployment works until it publishes an event old consumers cannot parse.
- How would you make deployments contract-safe?
- What would you change?

**S21. Outbox Publisher Backlog**
An outbox publisher cannot keep up with writes.
- How would you scale publication while preserving required ordering?
- What would you change?

---

## 54. Scenario-Based Questions — Senior & Architect Decisions

**S22. Extract One Capability**
A modular monolith must support independently scaling one business capability.
- Would you extract a service, and what boundary and migration plan would you use?
- What would you do first?

**S23. Central Coordination Meeting**
A company wants microservices to make teams faster, but all releases still require a central coordination meeting.
- What organizational and technical coupling would you address?
- What would you change?

**S24. Shared Database Migration**
A shared database prevents independent deployments.
- How would you separate ownership without a high-risk big-bang migration?
- What would you do?

**S25. Twelve-Service Request**
One user request traverses twelve services.
- How would you decide whether the issue is boundary design, orchestration, or query architecture?
- What would you change?

**S26. Browser Tokens Must Not Reach Internal Services**
Security requires browser tokens never to reach internal services.
- How would you design gateway, BFF, and service identity flows?
- What would you change?

**S27. Exactly-Once Processing**
The business asks for exactly-once processing across services.
- How would you translate that request into achievable guarantees?
- What would you recommend?

**S28. Consolidation Candidates**
Hundreds of small services create excessive operational cost.
- How would you identify candidates to consolidate?
- What would you do?

**S29. Regional Failover**
A critical service needs regional failover with minimal data loss.
- How would RTO, RPO, consistency, and traffic routing shape the design?
- What would you design?

**S30. Monolith Migration with Weekly Shipping**
You are migrating a monolith while features continue shipping weekly.
- How would you sequence boundaries, data movement, contracts, and rollback?
- What would you do?

**S31. Standardization vs Autonomy**
Teams can choose any language and infrastructure, but incidents are difficult to support.
- Where would you standardize and where would you preserve autonomy?
- What would you recommend?

---

## 55. Code Reading & Debugging

Read each snippet. What is wrong, and how would you fix it?

**(S)** HttpClient per request
```csharp
public async Task<Order> GetOrderAsync(Guid id)
{
    using var client = new HttpClient();
    return await client.GetFromJsonAsync<Order>($"http://orders/{id}");
}
```

**(S)** No timeout
```csharp
var response = await _httpClient.GetAsync(url);
```

**(S)** Retry without idempotency
```csharp
for (int i = 0; i < 3; i++)
{
    try { return await _httpClient.PostAsJsonAsync("/payments", request); }
    catch { /* retry */ }
}
```

**(S)** Missing cancellation
```csharp
[HttpGet]
public async Task<IActionResult> Get()
{
    var data = await _service.GetDataAsync();
    return Ok(data);
}
```

**(S)** Shared database access
```csharp
public class OrderService
{
    public async Task<Order> GetOrderAsync(Guid id)
    {
        return await _dbContext.Orders
            .FromSqlRaw($"SELECT * FROM Orders WHERE Id = '{id}'")
            .FirstOrDefaultAsync();
    }
}
```

**(S)** Liveness probe checks database
```csharp
app.MapHealthChecks("/health/live", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("db")
});
```

**(S)** Event published before commit
```csharp
public async Task Handle(PlaceOrderCommand command)
{
    var order = new Order(command.Items);
    _dbContext.Orders.Add(order);
    await _eventPublisher.PublishAsync(new OrderPlacedEvent(order.Id));
    await _dbContext.SaveChangesAsync();
}
```

**(S)** No idempotency on consumer
```csharp
public async Task Handle(PaymentReceivedEvent evt)
{
    var order = await _repository.GetByIdAsync(evt.OrderId);
    order.MarkAsPaid();
    await _repository.SaveAsync(order);
}
```

**(S)** Synchronous fan-out
```csharp
var customer = await _customerService.GetAsync(id);
var orders = await _orderService.GetAsync(id);
var payments = await _paymentService.GetAsync(id);
var shipments = await _shipmentService.GetAsync(id);
```

**(S)** Blocking call in async
```csharp
public IActionResult Get()
{
    var result = _service.GetDataAsync().Result;
    return Ok(result);
}
```

**(S)** No circuit breaker
```csharp
var response = await _httpClient.GetAsync(url);
response.EnsureSuccessStatusCode();
```

**(S)** Shared library with domain models
```csharp
// Shared project referenced by all services
public class Customer
{
    public Guid Id { get; set; }
    public string Name { get; set; }
    public List<Order> Orders { get; set; }
}
```

**(S)** Missing correlation ID
```csharp
_logger.LogInformation("Processing order {OrderId}", orderId);
```

**(S)** No graceful shutdown
```csharp
public class Worker : BackgroundService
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

**(S)** Synchronous call in message handler
```csharp
public async Task Handle(OrderPlacedEvent evt)
{
    var inventory = await _inventoryService.GetAsync(evt.ProductId);
    // ...
}
```

**(S)** No dead-letter handling
```csharp
public async Task Handle(Message message)
{
    await _processor.ProcessAsync(message);
}
```

**(S)** Configuration in code
```csharp
var connectionString = "Server=prod;Database=Orders;User=sa;Password=pass123";
```

**(S)** No health check for dependencies
```csharp
app.MapHealthChecks("/health");
```

**(S)** Retry with no backoff
```csharp
for (int i = 0; i < 10; i++)
{
    try { await _client.GetAsync(url); break; }
    catch { }
}
```

**(S)** Shared transaction across services
```csharp
using var transaction = await _db.Database.BeginTransactionAsync();
await _orderRepository.SaveAsync(order);
await _inventoryService.ReserveAsync(order.Items);
await transaction.CommitAsync();
```

---

## 56. Real-World Scenario Scripts

**S32. The Latency Spike**
Checkout latency spikes during peak traffic.
- How would you investigate?
- What would you measure?
- What would you fix?

**S33. The Duplicate Payment**
Some customers are charged twice.
- How would you investigate?
- What would you fix?
- How would you prevent?

**S34. The Queue Backlog**
Messages pile up for hours.
- How would you diagnose?
- What would you change?
- How would you prevent?

**S35. The Cascading Failure**
One slow service brings down the system.
- How would you investigate?
- What would you change?
- How would you prevent?

**S36. The Shared Database**
Multiple services access the same tables.
- How would you untangle?
- What would you change?
- How would you migrate?

**S37. The Distributed Monolith**
Services are tightly coupled and must deploy together.
- How would you diagnose?
- What would you change?
- How would you prevent?

**S38. The Monolith Migration**
A monolith must be decomposed.
- How would you identify boundaries?
- What would you migrate first?
- How would you validate?

**S39. The Contract Break**
An API change breaks downstream consumers.
- How would you detect?
- What would you change?
- How would you prevent?

**S40. The Regional Outage**
A region fails and traffic must move.
- How would you handle state?
- How would you handle data?
- How would you verify recovery?

**S41. The Security Breach**
A service is compromised.
- How would you contain?
- What would you investigate?
- How would you prevent?

**S42. The Cost Explosion**
Infrastructure costs grow faster than traffic.
- How would you analyze?
- What would you change?
- How would you govern?

**S43. The Observability Gap**
You cannot trace a request across services.
- What would you add?
- How would you propagate it?
- How would you visualize it?

**S44. The Testing Gap**
Services pass their own tests but fail in production.
- How would you investigate?
- What would you add?
- How would you prevent?

**S45. The Deployment Failure**
A new version deploys but breaks consumers.
- How would you recover?
- What would you change?
- How would you prevent?

**S46. The Performance Problem**
Throughput plateaus while CPU is low.
- How would you diagnose?
- What would you optimize?
- How would you redesign?

**S47. The Data Consistency Problem**
Services have inconsistent data.
- How would you investigate?
- What would you fix?
- How would you prevent?

**S48. The Operational Burden**
Hundreds of services are difficult to operate.
- How would you assess?
- What would you consolidate?
- How would you standardize?

**S49. The Team Autonomy Problem**
Teams cannot deploy independently.
- How would you diagnose?
- What would you change?
- How would you measure progress?

**S50. The Architecture Decision**
A team wants to adopt microservices.
- What evidence would you require?
- What would you recommend?
- How would you sequence adoption?

---