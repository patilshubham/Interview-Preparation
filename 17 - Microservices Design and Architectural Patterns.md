# Microservices Design and Architectural Patterns

## 1. Prerequisites

- Microservice characteristics and trade-offs
- Distributed-system fundamentals
  - Network latency and partial failure
  - Concurrency and eventual consistency
  - Message delivery and ordering
- Domain-Driven Design basics
  - Business capabilities and bounded contexts
- HTTP, REST, gRPC, and asynchronous messaging basics
- Database transactions and isolation
- Containers, service discovery, and load balancing
- Authentication, authorization, and TLS basics
- ASP.NET Core, EF Core, and dependency injection fundamentals

## 2. Beginner

- Pattern fundamentals
  - Pattern intent, context, forces, and consequences
  - Pattern versus implementation technology
  - Pattern versus architecture style
  - Patterns as trade-offs, not mandatory templates
- Service decomposition patterns
  - Decompose by business capability
  - Decompose by subdomain or bounded context
  - Service ownership by one team
  - Avoiding service-per-table and service-per-entity designs
- Database per Service
  - Independent data ownership
  - Local transaction boundary
  - No direct access to another service's tables
  - Data duplication when necessary
- Synchronous communication patterns
  - Request-response
  - API Gateway
  - Backend for Frontend
  - Service discovery
- Asynchronous communication patterns
  - Queue-based messaging
  - Publish-subscribe
  - Domain and integration events
  - Competing Consumers
- Basic resilience patterns
  - Timeout
  - Retry with backoff and jitter
  - Circuit Breaker
  - Bulkhead
  - Fallback and graceful degradation
- Basic consistency patterns
  - Local ACID transaction
  - Eventual consistency between services
  - Idempotent operations
- Basic observability patterns
  - Centralized logs
  - Correlation IDs
  - Distributed tracing
  - Health checks
- Migration patterns
  - Strangler Fig
  - Anti-Corruption Layer
  - Incremental extraction from a monolith
- Common anti-patterns
  - Shared database as permanent integration
  - Distributed monolith
  - Long chains of synchronous calls
  - Chatty services
  - Shared domain-model package
  - Microservice per technical layer

## 3. Intermediate

- Boundary patterns
  - Bounded Context
  - Anti-Corruption Layer
  - Published Language
  - Open Host Service
  - Shared Kernel trade-offs
- Edge and client patterns
  - API Gateway
  - Backend for Frontend
  - Gateway Aggregation
  - Gateway Routing
  - Gateway Offloading
  - API Gateway versus reverse proxy
- Service communication patterns
  - Synchronous request-response
  - Asynchronous Request-Reply
  - Publish-subscribe
  - Competing Consumers
  - Request aggregation
  - Choreography versus orchestration
- Data consistency patterns
  - Saga
  - Saga choreography
  - Saga orchestration
  - Compensating Transaction
  - Transactional Outbox
  - Inbox and deduplication
  - Idempotent Consumer
- Query patterns across services
  - API Composition
  - CQRS read model
  - Materialized View
  - Data replication through events
  - Change Data Capture
- Messaging reliability patterns
  - Retry queues
  - Dead-Letter Queue
  - Poison-message handling
  - Message expiration
  - Idempotency keys
  - Correlation and causation IDs
- Resilience patterns
  - Timeout budgets
  - Retry ownership
  - Circuit Breaker state
  - Bulkhead isolation
  - Rate Limiting
  - Load Shedding
  - Backpressure
  - Cache fallback
- Deployment and runtime patterns
  - Service Instance per Container
  - Sidecar
  - Ambassador or outbound proxy
  - Service Registry
  - Health-check endpoint
  - Externalized Configuration
- Security patterns
  - Edge authentication
  - Token relay
  - Service-to-service identity
  - Gateway authorization versus service authorization
  - Secrets and certificate management
- Observability patterns
  - Log Aggregation
  - Distributed Tracing
  - Application Metrics
  - Audit Logging
  - Deployment correlation
- Testing patterns
  - Consumer-driven contract testing
  - Component testing
  - Service virtualization
  - Test data isolation
- .NET implementations
  - ASP.NET Core gateway or YARP
  - `IHttpClientFactory` and resilience handlers
  - Background services and message consumers
  - EF Core transaction with Outbox records
  - OpenTelemetry trace propagation
  - Health checks and `ProblemDetails`

## 4. Advanced

- Saga design
  - Workflow state ownership
  - Forward actions and compensations
  - Business versus technical failure
  - Timeouts and stuck workflows
  - Concurrent and duplicate responses
  - Manual recovery paths
  - Saga observability
- Transactional messaging
  - Dual-write failure window
  - Outbox storage and relay
  - Polling Publisher
  - Transaction-log tailing
  - Inbox processing transaction
  - Retention and cleanup
  - Publication ordering
- Delivery semantics
  - At-most-once
  - At-least-once
  - Practical limits of exactly-once claims
  - Deduplication scope and retention
  - Idempotent side effects
  - Message ordering by partition key
- Event-driven architecture patterns
  - Event Notification
  - Event-Carried State Transfer
  - Eventual-consistency read models
  - Event schema evolution
  - Event replay
  - Avoiding event chains as hidden orchestration
- Event Sourcing
  - Event stream as source of state
  - Aggregate rehydration
  - Snapshots
  - Event upcasting and versioning
  - Projection rebuilding
  - Audit and temporal-query benefits
  - Operational and modeling costs
  - Event Sourcing versus Domain Events
- CQRS
  - Command and query model separation
  - Independent read optimization
  - Stale read models
  - Read-model rebuilds
  - CQRS without Event Sourcing
  - When CRUD is simpler
- Advanced resilience composition
  - End-to-end timeout budgets
  - Retry amplification
  - Circuit Breaker placement
  - Bulkhead capacity
  - Queue-based Load Leveling
  - Adaptive concurrency limits
  - Graceful degradation by feature priority
- Cell-Based Architecture
  - Isolated customer or workload cells
  - Blast-radius reduction
  - Cell routing
  - Capacity and rebalancing
  - Shared control-plane risks
- Service Mesh pattern
  - Traffic policy and mutual TLS
  - Observability at the transport layer
  - Application versus mesh resilience
  - Added latency and operational complexity
  - Service Mesh versus API Gateway
- Contract-evolution patterns
  - Tolerant Reader
  - Additive API and event changes
  - Expand-and-contract migration
  - Consumer compatibility testing
  - Parallel version support
  - Deprecation windows
- Multi-tenant patterns
  - Shared service with tenant partitioning
  - Tenant-isolated services or cells
  - Noisy-neighbor controls
  - Tenant-aware routing
  - Data-isolation enforcement
- Performance and scalability implications
  - Chatty communication
  - Fan-out and tail latency
  - Hot partitions
  - Queue lag
  - Cache invalidation
  - Serialization and payload cost
  - Connection-pool limits
- Production troubleshooting
  - Correlation across synchronous and asynchronous hops
  - Missing or duplicate events
  - Stuck sagas
  - Retry storms
  - Circuit breakers stuck open
  - Dead-letter queue growth
  - Stale materialized views
  - Gateway and service-mesh bottlenecks

## 5. Expert / Senior

- Boundary-quality evaluation
  - Business capability and language
  - Data and transaction ownership
  - Team and deployment ownership
  - Change coupling
  - Signs that services should merge or split
- Workflow-pattern selection
  - Local transaction versus Saga
  - Orchestration versus choreography
  - Event notification versus state transfer
  - Human reconciliation versus automatic compensation
  - Simplicity and debuggability
- Integration-pattern selection
  - Synchronous API
  - Asynchronous messaging
  - Event stream
  - Batch transfer
  - Change Data Capture
  - Latency, availability, and coupling trade-offs
- Data-pattern selection
  - API Composition
  - Materialized views
  - CQRS
  - Event Sourcing
  - Shared analytical platform
  - Freshness and ownership trade-offs
- Reliability architecture
  - Dependency criticality
  - Failure-domain isolation
  - SLO-based resilience policies
  - Backpressure across service boundaries
  - Regional and broker failure handling
- Pattern operability
  - Explicit workflow state
  - Trace and message causation
  - Replay and repair tooling
  - Administrative recovery actions
  - Safe production diagnostics
- Security architecture patterns
  - Zero-trust service identity
  - Backend for Frontend for browser security
  - Policy Decision and Enforcement Points
  - Tenant isolation
  - Audit-event design
- Evolutionary modernization
  - Strangler routing
  - Data synchronization during coexistence
  - Anti-Corruption Layers
  - Branch by Abstraction
  - Recombining incorrectly split services
- Platform enablement
  - Shared messaging and resilience libraries
  - Service templates and paved roads
  - Sidecars and service mesh where justified
  - Contract registry and testing
  - Avoiding platform-created runtime coupling
- Pattern cost evaluation
  - Infrastructure and operational cost
  - Cognitive complexity
  - Incident diagnosis cost
  - Delivery autonomy gained
  - Evidence before standardization

## 6. Senior / Architect

- Architecture-style decisions
  - Modular Monolith versus Microservices
  - Request-response versus Event-Driven Architecture
  - Orchestration versus choreography
  - CQRS and Event Sourcing only where justified
  - Cell-based architecture for blast-radius control
- Enterprise boundary map
  - Business capabilities and bounded contexts
  - Team ownership and Conway's Law
  - Data ownership
  - Dependency direction
  - External-system Anti-Corruption Layers
- Integration architecture
  - API Gateway and BFF topology
  - Synchronous and asynchronous standards
  - Event backbone and schema governance
  - Workflow orchestration platform
  - Partner integration
- Data and consistency architecture
  - Database per service
  - Local transactions
  - Outbox and idempotency
  - Sagas and compensation
  - Cross-service reporting
  - Analytical data platform
- Reliability architecture
  - Timeouts and retry budgets
  - Bulkheads and cells
  - Load shedding and graceful degradation
  - Multi-region failure patterns
  - Disaster-recovery workflows
- Security architecture
  - Edge and service identity
  - Zero-trust networking
  - Token exchange or delegation
  - Tenant isolation
  - Central policy with local enforcement
- Platform architecture
  - Service discovery and traffic management
  - Messaging platform
  - Observability platform
  - Configuration and secret distribution
  - Service mesh adoption criteria
- Governance
  - Contract compatibility policy
  - Pattern reference implementations
  - Architecture decision records
  - Reliability and security guardrails
  - Exception and lifecycle ownership
- Migration architecture
  - Capability-first extraction
  - Strangler Fig rollout
  - Data ownership transition
  - Coexistence and rollback
  - Distributed-monolith prevention
- Architecture outcomes
  - Team autonomy
  - Change lead time
  - Reliability and blast radius
  - Operability
  - Security
  - Cost

## 7. Scenario-Based Interview Questions

### Data Consistency and Messaging Failures

- An order is committed to the database, but the event announcing it is never published. Which pattern closes this failure window?
- A broker redelivers a payment event and a customer is charged twice. How would Inbox, idempotency keys, and business constraints protect the operation?
- An Outbox publisher crashes after sending a message but before marking it published. What duplicate behavior must the consumer handle?
- Messages for the same account arrive out of order. How would partitioning, sequence numbers, and business rules shape the solution?
- A poison message fails every retry and blocks its partition. How would retry queues, dead-letter handling, and operator workflows work?
- An Outbox table grows continuously and publishing falls behind. How would you address indexing, polling, batching, retention, and ordering?
- A materialized view misses one event and remains silently incorrect. How would you detect, replay, or rebuild it?
- The message broker is unavailable after a local transaction commits. How should the service continue and recover?

### Workflow and Saga Decisions

- Checkout spans order, inventory, payment, and shipping services. Would you use Saga choreography or orchestration, and what owns workflow state?
- Payment succeeds, but inventory reservation fails. What compensation is valid, and which actions may require manual recovery?
- A Saga times out while one participant is still processing. How would you handle late responses and duplicate compensation?
- A choreography-based workflow forms an event cycle that no team understands. When would you introduce an orchestrator?
- A central orchestrator has become a business-logic god service. Which decisions should move back to participating services?
- The business asks for an immediate rollback across five services. How would you distinguish technical rollback from compensating business actions?
- A long-running onboarding process takes days and includes human approval. How would a Process Manager persist state and resume safely?

### Communication and Resilience Failures

- One request synchronously calls eight services, and availability declines. How would aggregation, data replication, asynchronous work, or boundary changes help?
- Retries exist in the client, gateway, service mesh, and service code, causing a traffic storm. Where should retry ownership live?
- A Circuit Breaker opens because of caller timeouts even though the dependency still completes work. How would timeout and cancellation semantics change?
- A noncritical recommendation service outage prevents checkout. How would Bulkhead and graceful-degradation patterns isolate it?
- A Gateway Aggregation endpoint waits for one slow optional service. How would deadlines, partial responses, and fallbacks work?
- A Proxy hides a remote call behind a repository-like interface, so callers assume local performance. How would you expose latency and failure semantics?
- Queue producers overwhelm consumers until storage and processing lag become unsafe. How would backpressure and load shedding apply?
- A Service Mesh retry duplicates non-idempotent operations. Which policy belongs in application-aware code instead?

### Boundary and Data-Architecture Decisions

- Two services share a database and require coordinated deployments. How would you separate ownership incrementally?
- Two proposed services always change together, share one transaction, and call each other frequently. Should they be merged?
- A reporting page needs data from twelve services. Would you choose API Composition, CQRS projections, CDC, or an analytical store?
- Several services share the same NuGet package containing domain entities. What coupling does this create, and what should be shared instead?
- Sales and Support use different meanings of `Customer`. How would bounded contexts and an Anti-Corruption Layer prevent one shared model?
- A service only forwards requests and owns no data or behavior. What evidence would justify keeping it?
- A bounded context is simple CRUD. Should it adopt CQRS, Event Sourcing, and a message broker?
- A frequently changing vendor API leaks through several services. Where should translation and compatibility logic live?

### Performance and Scalability

- A celebrity user creates a hot partition in an event stream. How would keys, sharding, and workload isolation change?
- A global Gateway becomes the bottleneck and a single failure domain. How would you partition and deploy the edge layer?
- One noisy tenant exhausts shared service capacity. Would quotas, bulkheads, or cell isolation provide the right boundary?
- A CQRS read model is fast but several minutes stale during peak load. How would you balance freshness, throughput, and user expectations?
- Event-Carried State Transfer produces large payloads and high broker cost. How would you choose the minimum stable contract?
- A service mesh adds measurable latency to every call. What security and operational value would justify keeping it?
- Competing consumers increase throughput but break per-customer ordering. How would you partition work safely?

### Security and Production Operations

- A valid user token is blindly forwarded through every service. How would audience, scope, delegation, and service identity be enforced?
- An API Gateway authorizes requests, but an internal service can be called directly. Where must authorization be enforced?
- A Backend for Frontend stores browser tokens insecurely. How would secure cookies and server-side token handling change the design?
- Distributed traces end at the broker. How would correlation and causation context cross asynchronous boundaries?
- A Dead-Letter Queue contains sensitive payloads and broad operator access. How would retention, encryption, redaction, and authorization apply?
- A tenant filter is missing in one consumer and cross-tenant data is updated. Which defense-in-depth controls belong in message, application, and database layers?

### Senior and Architect Decisions

- A modular monolith needs independent scaling for one capability. What evidence and migration pattern justify extracting it?
- A company has hundreds of services but every release requires coordination. Which boundary, contract, and data patterns would you revisit?
- Teams want Event Sourcing mainly for audit history. What simpler alternatives should be evaluated first?
- A proposed Service Mesh duplicates gateway and application resilience behavior. How would you assign clear responsibilities?
- An active-active multi-region system accepts conflicting writes. Which domain invariants and conflict patterns determine the design?
- A legacy monolith must be decomposed while features continue shipping. How would Strangler Fig, Anti-Corruption Layer, and data migration work together?
- Platform teams want one mandatory Saga framework for all workflows. Which complexity and recovery requirements justify an exception?
- Operational cost is rising faster than product value. How would you identify patterns and services to simplify or consolidate?

## 8. Common Interview Questions

### Fundamentals and Boundaries

- What is a microservices design pattern?
- How does a design pattern differ from an architectural pattern?
- How do you identify a microservice boundary?
- What is decomposition by business capability?
- How do bounded contexts relate to service boundaries?
- Does every bounded context need to be a microservice?
- What is a distributed monolith?
- What are common signs of incorrectly split services?
- Why is a service-per-table design problematic?
- Why is a shared domain-model library risky?

### Edge and Communication Patterns

- What responsibilities belong in an API Gateway?
- How does an API Gateway differ from a load balancer and reverse proxy?
- What is the Backend for Frontend pattern?
- When is Gateway Aggregation useful or harmful?
- How do synchronous and asynchronous communication differ?
- What is asynchronous Request-Reply?
- What is the Competing Consumers pattern?
- How do choreography and orchestration differ?
- How does a Service Mesh differ from an API Gateway?
- What are Sidecar and Ambassador patterns?
- When does synchronous request chaining become dangerous?

### Data and Consistency Patterns

- Why should each service own its data?
- What is the Database per Service pattern?
- How do you query data owned by several services?
- How do API Composition and Materialized View differ?
- What is CQRS, and when is it useful?
- Does CQRS require Event Sourcing?
- What is Event Sourcing?
- How do Event Sourcing and Domain Events differ?
- What is Event-Carried State Transfer?
- What is Change Data Capture?
- What is a Saga?
- How do Saga choreography and orchestration differ?
- What is a Compensating Transaction?
- Why is two-phase commit usually avoided in microservices?
- What problem does the Transactional Outbox solve?
- How do Outbox and CDC relate?
- What are Inbox and Idempotent Consumer patterns?

### Messaging and Resilience Patterns

- Why is exactly-once delivery difficult?
- How do at-most-once and at-least-once delivery differ?
- How do you handle duplicate messages?
- How do you preserve ordering when it is required?
- What is a Dead-Letter Queue?
- How should poison messages be handled?
- What is backpressure?
- What is Queue-Based Load Leveling?
- How do Timeout, Retry, Circuit Breaker, and Bulkhead differ?
- Why can retries make an outage worse?
- How do rate limiting and load shedding differ?
- What is graceful degradation?
- Where should resilience policies be applied?

### Migration, Security, and Observability

- What is the Strangler Fig pattern?
- What problem does an Anti-Corruption Layer solve?
- How do you migrate data ownership out of a monolith?
- What is consumer-driven contract testing?
- How do Tolerant Reader and additive changes support compatibility?
- How do correlation and causation IDs differ?
- How does distributed tracing work across messages?
- Where should authentication and authorization occur?
- How do service identity and user delegation differ?
- What security benefits and costs can a Service Mesh provide?
- What is Cell-Based Architecture?
- How do cells reduce blast radius?

### .NET and Implementation Questions

- How would you implement an Outbox atomically with EF Core?
- How should an ASP.NET Core message consumer create dependency-injection scopes?
- How does `IHttpClientFactory` support resilience handlers?
- How should cancellation and timeout budgets propagate through .NET services?
- How does OpenTelemetry propagate trace context through HTTP and messaging?
- When would YARP be appropriate for an API Gateway or BFF?
- How do health checks support service discovery and orchestration?
- What should `ProblemDetails` standardize across services?
- When should a .NET team use a messaging framework instead of building consumers directly?

### Senior-Level Questions

- How do you choose choreography versus orchestration for a workflow?
- How do you decide whether Event Sourcing is justified?
- How do you make eventual consistency understandable to users and operators?
- How do you design manual recovery for failed distributed workflows?
- How do you prevent a platform library or service mesh from creating hidden coupling?
- How do you evolve API and event contracts independently?
- How do you design multi-region workflows when writes can conflict?
- How do you measure whether a microservices pattern improved the system?
- When should an existing distributed pattern be removed or simplified?
