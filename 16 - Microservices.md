# Microservices

## 1. Prerequisites

- HTTP, REST, status codes, headers, and JSON
- Networking basics
  - DNS, TCP, TLS, proxies, and load balancing
- ASP.NET Core Web API fundamentals
  - Dependency injection
  - Configuration and logging
  - Async request handling
- Database fundamentals
  - Transactions, isolation, indexing, and concurrency
- Messaging fundamentals
  - Queues, topics, producers, and consumers
- Container and cloud fundamentals
- Authentication and authorization basics
- Distributed-system fundamentals
  - Network latency
  - Partial failure
  - Concurrency
  - Data consistency

## 2. Beginner

- Microservice definition and core characteristics
  - Business capability ownership
  - Independent deployment
  - Autonomous change
  - Explicit service contracts
  - Independent data ownership
- Reasons to use microservices
  - Independent team delivery
  - Targeted scaling
  - Fault isolation
  - Technology and release autonomy
- Costs of microservices
  - Network and operational complexity
  - Eventual consistency
  - Harder testing and debugging
  - Deployment and observability overhead
- Microservices versus alternatives
  - Monolith
  - Modular monolith
  - Service-oriented architecture
- Choosing service boundaries
  - Business capabilities
  - Domain-Driven Design and bounded contexts
  - High cohesion and loose coupling
  - Avoiding service-per-table and service-per-entity designs
- Service ownership
  - Code, data, deployment, and production responsibility
  - Independent release lifecycle
- Communication basics
  - Synchronous request-response
  - Asynchronous messaging
  - API contracts
- Data ownership
  - Database per service
  - No direct access to another service's tables
  - Data duplication when appropriate
- Basic operational needs
  - Externalized configuration
  - Health checks
  - Structured logging
  - Metrics and tracing
- Basic deployment model
  - Container images
  - Immutable deployments
  - Environment-specific configuration
  - Horizontal scaling

## 3. Intermediate

- Service decomposition
  - Decomposition by business capability
  - Bounded contexts and team ownership
  - Finding transactional boundaries
  - Avoiding nanoservices and distributed monoliths
  - Strangler pattern for incremental extraction
- Synchronous communication
  - REST versus gRPC
  - Request-response latency and availability coupling
  - API versioning and backward compatibility
  - Timeouts and cancellation propagation
  - Idempotent operations
  - Standard error contracts
- Asynchronous communication
  - Commands versus events
  - Queues versus publish-subscribe
  - Event-driven integration
  - Message schemas and versioning
  - Consumer independence
- Data and consistency
  - Local ACID transactions
  - Eventual consistency between services
  - Saga pattern
  - Choreography versus orchestration
  - Transactional Outbox
  - Idempotent consumers and Inbox pattern
  - Read models for cross-service queries
- Resilience patterns
  - Timeouts
  - Retries with exponential backoff and jitter
  - Circuit breakers
  - Bulkheads
  - Rate limiting
  - Fallback and graceful degradation
  - Avoiding retries for non-transient or non-idempotent operations
- Service discovery and traffic management
  - Client-side versus server-side discovery
  - Load balancing
  - API gateway responsibilities
  - Reverse proxies
- Security
  - OAuth 2.0 and OpenID Connect
  - JWT and token validation
  - Service-to-service identity
  - Least privilege
  - Secret and certificate management
  - Authorization at each service boundary
- Observability
  - Structured and centralized logs
  - Metrics and dashboards
  - Distributed tracing
  - Correlation and trace IDs
  - OpenTelemetry
  - Service-level indicators and objectives
- Testing strategy
  - Unit and integration tests
  - Component tests
  - Consumer-driven contract tests
  - End-to-end tests for critical journeys
  - Test environments and dependency isolation
- ASP.NET Core implementation
  - Controllers or Minimal APIs
  - `ProblemDetails` error responses
  - `IHttpClientFactory`
  - Resilience handlers
  - Health checks
  - Background services and message consumers
  - Graceful cancellation and shutdown
  - OpenTelemetry instrumentation
- Container orchestration essentials
  - Readiness, liveness, and startup probes
  - Resource requests and limits
  - Rolling deployments
  - Autoscaling basics

## 4. Advanced

- Distributed-system guarantees
  - Strong versus eventual consistency
  - CAP and PACELC trade-offs
  - Availability during network partitions
  - Clock and ordering limitations
- Message delivery semantics
  - At-most-once delivery
  - At-least-once delivery
  - Practical limits of exactly-once claims
  - Idempotency keys and deduplication
  - Message ordering and partitioning
  - Poison messages and dead-letter queues
- Distributed transactions
  - Why two-phase commit is usually avoided
  - Saga state and compensation
  - Outbox relay failure handling
  - Retry-safe side effects
  - Business versus technical rollback
- Cascading-failure prevention
  - End-to-end latency budgets
  - Retry amplification
  - Backpressure and load shedding
  - Queue-based load leveling
  - Thundering-herd prevention
  - Dependency isolation
- Advanced API and event evolution
  - Additive contract changes
  - Tolerant readers
  - Consumer compatibility testing
  - Expand-and-contract database changes
  - Event schema versioning
  - Deprecation and migration windows
- Performance and scalability
  - Chatty service calls
  - Batching and aggregation
  - Caching and invalidation
  - Connection pooling and socket exhaustion
  - Queue lag and consumer throughput
  - Hot partitions and uneven load
  - Serialization cost and payload size
  - Horizontal scaling and statelessness
- Production networking
  - DNS changes and stale connections
  - TLS termination
  - Connection reuse
  - HTTP/2 and gRPC considerations
  - Transient network failures
- Deployment reliability
  - Rolling, blue-green, and canary releases
  - Graceful shutdown and request draining
  - Backward-compatible database deployment
  - Feature flags
  - Rollback constraints
- Advanced observability
  - Trace context propagation through HTTP and messaging
  - Sampling trade-offs
  - High-cardinality metric risks
  - RED and USE methods
  - Queue and dependency telemetry
  - Log, metric, and trace correlation
- Security hardening
  - Zero-trust service communication
  - Mutual TLS
  - Token audience and scope validation
  - Key and certificate rotation
  - SSRF and unsafe outbound requests
  - Supply-chain and container-image security
- Production troubleshooting
  - Latency decomposition across dependencies
  - Cascading timeout diagnosis
  - Memory, CPU, thread-pool, and connection-pool exhaustion
  - Message backlog and consumer failure diagnosis
  - Configuration drift
  - Intermittent failure analysis

## 5. Expert / Senior

- Service-boundary quality
  - Business capability, data, team, and change ownership
  - Temporal and transactional coupling
  - Signs that services should merge or split
  - Avoiding shared libraries that couple domain models
- Consistency and business workflow design
  - Identifying true business invariants
  - Reservation and confirmation models
  - Compensation and manual recovery
  - Designing for duplicate and out-of-order messages
- Data architecture
  - Cross-service reporting and analytical data
  - Change Data Capture
  - Materialized views
  - Cache ownership and invalidation
  - Data retention and deletion across services
- Reliability engineering
  - SLOs, error budgets, and alerting
  - Capacity planning
  - Dependency criticality
  - Failure-mode analysis
  - Chaos and resilience testing
  - Disaster recovery objectives
- Operational ownership
  - Build-it-run-it responsibility
  - Runbooks and incident response
  - Safe production diagnostics
  - Post-incident learning
- Platform engineering
  - Standard service templates and paved roads
  - Central capabilities without runtime coupling
  - Deployment, identity, telemetry, and secret-management standards
  - Self-service environments
- Cost and complexity management
  - Infrastructure and observability cost
  - Network and data-transfer cost
  - Operational burden per service
  - FinOps-aware scaling decisions
- Evolutionary architecture
  - Architecture fitness functions
  - Dependency and contract governance
  - Incremental service extraction
  - Recombining incorrectly split services
- .NET production concerns
  - Thread-pool starvation and blocking calls
  - `HttpClient` lifetime and connection management
  - Async and cancellation propagation
  - Hosted-service lifecycle
  - Memory and allocation profiling
  - OpenTelemetry and runtime diagnostics

## 6. Senior / Architect

- Deciding whether microservices are justified
  - Domain and organizational complexity
  - Team autonomy needs
  - Independent scaling and release requirements
  - Operational maturity
  - Modular monolith as the default alternative
- Enterprise service landscape
  - Domain and bounded-context map
  - Team ownership and Conway's Law
  - Service catalog and dependency visibility
  - Avoiding uncontrolled service proliferation
- Integration architecture
  - Synchronous versus asynchronous interaction standards
  - API gateway versus service mesh responsibilities
  - Event backbone and schema governance
  - Workflow orchestration boundaries
  - External partner integration
- Data and consistency architecture
  - Service-owned operational data
  - Enterprise reporting and analytics
  - Data replication and lineage
  - Consistency requirements by business capability
  - Privacy, retention, and deletion obligations
- Security architecture
  - Identity provider and trust boundaries
  - User delegation versus service identity
  - Zero-trust networking
  - Central policy with local enforcement
  - Tenant isolation
  - Auditability and incident containment
- Platform and deployment architecture
  - Container orchestration and workload standards
  - Multi-region and disaster-recovery strategy
  - Progressive delivery
  - Central observability
  - Configuration and secret distribution
- Migration architecture
  - Strangler migration from a monolith
  - Extracting by business capability
  - Anti-Corruption Layers
  - Data migration and synchronization
  - Rollback and coexistence strategy
- Governance without blocking autonomy
  - Contract and compatibility policies
  - SLO and security baselines
  - Technology standardization boundaries
  - Architecture decision records
  - Cost and service-lifecycle reviews

## 7. Scenario-Based Interview Questions

### Debugging and Production Failures

- Checkout calls five services synchronously and latency rises sharply during peak traffic. How would you find and remove the main sources of latency and availability coupling?
- A retry policy causes some customers to be charged twice. What failed in the API and client design, and how would you make retries safe?
- One slow dependency exhausts request threads and connections across several services. Which timeout, bulkhead, and load-shedding changes would you make?
- A service is healthy according to its liveness probe but cannot reach its database. How should liveness and readiness differ?
- Pods repeatedly restart during traffic spikes even though CPU is low. How would you investigate memory limits, probes, thread pools, and downstream waits?
- An ASP.NET Core service develops socket exhaustion under load. What `HttpClient` usage and connection settings would you inspect?
- A service continues calling an old IP after another service is redeployed. How would you investigate DNS caching and connection lifetime?
- A queue backlog grows for hours while consumers appear healthy. Which throughput, partitioning, poison-message, and dependency metrics would you inspect?
- Distributed traces stop at the message broker. How would you preserve trace context through asynchronous processing?

### Design and Trade-off Decisions

- A team proposes splitting a CRUD application into 30 services. What evidence would you require before approving the split?
- Two services frequently require the same transaction and are always deployed together. Would you merge them or change their interaction?
- Multiple services need customer data. Would you use synchronous calls, replicated data, events, or a shared database?
- A public operation may be retried by clients and gateways. How would you design idempotency and response replay?
- A reporting endpoint needs data owned by ten services. How would you design the query path without runtime fan-out?
- A team wants gRPC for every interaction. Which browser, compatibility, debugging, latency, and coupling factors would you evaluate?
- A service emits very detailed internal events consumed by many teams. How would you redesign event ownership and contracts?

### Performance, Scalability, and Reliability

- A flash sale overloads one inventory key while the rest of the system is underused. How would you handle contention and hot partitioning?
- Autoscaling adds pods, but throughput does not improve because all instances share one constrained database. What would you change?
- A cache reduces latency but occasionally serves invalid business data. How would you define ownership, freshness, and invalidation?
- A canary deployment works until it publishes an event old consumers cannot parse. How would you make deployments contract-safe?
- An outbox publisher cannot keep up with writes. How would you scale publication while preserving required ordering?

### Senior and Architect Decisions

- A modular monolith must support independently scaling one business capability. Would you extract a service, and what boundary and migration plan would you use?
- A company wants microservices to make teams faster, but all releases still require a central coordination meeting. What organizational and technical coupling would you address?
- A shared database prevents independent deployments. How would you separate ownership without a high-risk big-bang migration?
- One user request traverses twelve services. How would you decide whether the issue is boundary design, orchestration, or query architecture?
- Security requires browser tokens never to reach internal services. How would you design gateway, BFF, and service identity flows?
- The business asks for exactly-once processing across services. How would you translate that request into achievable guarantees?
- Hundreds of small services create excessive operational cost. How would you identify candidates to consolidate?
- A critical service needs regional failover with minimal data loss. How would RTO, RPO, consistency, and traffic routing shape the design?
- You are migrating a monolith while features continue shipping weekly. How would you sequence boundaries, data movement, contracts, and rollback?
- Teams can choose any language and infrastructure, but incidents are difficult to support. Where would you standardize and where would you preserve autonomy?

## 8. Common Interview Questions

### Fundamentals

- What is a microservice?
- What characteristics distinguish microservices from a distributed monolith?
- What are the main benefits and costs of microservices?
- When should you choose a modular monolith instead?
- How do microservices differ from SOA?
- How do you determine service boundaries?
- How large should a microservice be?
- Why should a service own its data?
- Why is a shared database between services risky?
- What does independent deployability require?

### Communication and Data

- When should services communicate synchronously or asynchronously?
- How do REST and gRPC compare for service-to-service communication?
- What is the difference between a command and an event?
- What is eventual consistency?
- How do you maintain consistency across services?
- How do you decide which service owns a piece of data?

### Resilience, Security, and Operations

- Why must every remote call have a timeout?
- When should a request be retried?
- What is the difference between liveness and readiness checks?
- How do service discovery and load balancing work?
- How do you secure service-to-service communication?
- How do OAuth 2.0 and OpenID Connect fit into microservices?
- How do you manage secrets and certificate rotation?
- What are logs, metrics, and distributed traces each best suited for?
- What should an effective microservice alert measure?

### ASP.NET Core and Testing

- Why should ASP.NET Core services use `IHttpClientFactory`?
- How do you implement timeouts, retries, and circuit breakers in .NET services?
- How should cancellation tokens propagate across HTTP, database, and messaging operations?
- How do ASP.NET Core health checks support orchestration probes?
- How should background message consumers handle graceful shutdown?
- How would you diagnose thread-pool starvation in a .NET service?
- What should unit, integration, contract, component, and end-to-end tests cover?
- How do consumer-driven contract tests reduce integration risk?
- How do you test eventual consistency and message redelivery?

### Senior-Level Questions

- How do you avoid creating a distributed monolith?
- How do you design a service for independent deployment?
- How do SLOs and error budgets influence service design?
- How would you migrate a monolith to microservices incrementally?
- How do you design for regional outages and disaster recovery?
- How do you control microservice platform and observability costs?
- When should two microservices be merged?
- How do team structure and Conway's Law affect the architecture?
- How do you balance team autonomy with platform and security standards?
