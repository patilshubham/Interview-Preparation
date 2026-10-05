# System Design

## 1. Prerequisites

- Data structures and algorithmic complexity
- Networking fundamentals
  - DNS, TCP, TLS, HTTP, proxies, and load balancers
- Database fundamentals
  - Relational modeling
  - Indexes and transactions
  - Replication basics
- Operating-system and concurrency fundamentals
  - Processes, threads, memory, and I/O
- API design fundamentals
- Authentication and authorization basics
- Distributed-system fundamentals
  - Network latency
  - Partial failure
  - Concurrency
  - Clocks and ordering
- Basic cloud, container, and deployment concepts
- Back-of-the-envelope arithmetic

## 2. Beginner

- System-design interview process
  - Clarifying functional requirements
  - Identifying non-functional requirements
  - Defining scope and assumptions
  - Estimating scale
  - Designing APIs and data models
  - Drawing the high-level architecture
  - Finding bottlenecks
  - Explaining trade-offs
- Core quality attributes
  - Scalability
  - Availability
  - Reliability
  - Durability
  - Consistency
  - Latency
  - Throughput
  - Maintainability
  - Security
  - Cost
- Workload characteristics
  - Read-heavy versus write-heavy
  - Peak versus average traffic
  - Request-response versus asynchronous work
  - Batch versus real-time processing
- Scaling fundamentals
  - Vertical versus horizontal scaling
  - Stateless versus stateful services
  - Scale up versus scale out
- Core building blocks
  - Clients and edge layer
  - DNS
  - Content Delivery Network
  - Load balancer
  - Application server
  - Cache
  - Database
  - Object storage
  - Message queue
- Data fundamentals
  - Structured versus unstructured data
  - Access patterns
  - Primary keys and indexes
  - Transactions
  - Data retention
- API fundamentals
  - REST resources and HTTP semantics
  - Request and response contracts
  - Pagination
  - Idempotency
  - Versioning
  - Error responses
- Failure-aware design
  - Redundancy
  - Health checks
  - Timeouts
  - Retries
  - Graceful degradation
- Basic observability
  - Logs
  - Metrics
  - Traces
  - Alerts

## 3. Intermediate

- Capacity estimation
  - Requests per second
  - Concurrent requests
  - Storage growth
  - Bandwidth
  - Cache size
  - Peak-load headroom
  - Read and write ratios
- API and protocol choices
  - REST versus gRPC versus GraphQL
  - HTTP request-response versus WebSocket
  - Synchronous versus asynchronous APIs
  - Cursor versus offset pagination
  - Idempotency keys
  - Rate limiting
  - Backward-compatible contract changes
- Data-store selection
  - Relational databases
  - Key-value stores
  - Document databases
  - Wide-column stores
  - Search engines
  - Time-series databases
  - Object storage
  - Choosing from access patterns and consistency needs
- Database scaling
  - Read replicas
  - Primary-replica replication
  - Partitioning and sharding
  - Denormalization
  - Materialized views
  - Connection pooling
- Caching
  - Cache-aside
  - Read-through and write-through
  - Write-behind trade-offs
  - TTL selection
  - Cache invalidation
  - Cache stampede prevention
  - Local versus distributed cache
- Messaging and streams
  - Queue versus publish-subscribe
  - Event stream versus work queue
  - Consumer groups
  - Delivery semantics
  - Ordering
  - Dead-letter queues
  - Backpressure
- Traffic management
  - Layer 4 versus Layer 7 load balancing
  - Load-balancing algorithms
  - Service discovery
  - API gateways
  - Reverse proxies
- Resilience patterns
  - Timeout budgets
  - Exponential backoff and jitter
  - Circuit breakers
  - Bulkheads
  - Load shedding
  - Fallbacks
  - Avoiding retry storms
- Data consistency
  - Strong versus eventual consistency
  - Read-after-write consistency
  - Optimistic concurrency
  - Conflict detection
  - Idempotent writes
- Security design
  - Trust boundaries
  - Authentication and authorization
  - Encryption in transit and at rest
  - Secret management
  - Input validation
  - Abuse prevention
  - Audit logging
- Observability and operations
  - Structured logging
  - Golden signals
  - Correlation IDs
  - Distributed tracing
  - Service-level indicators and objectives
  - Runbooks
- ASP.NET Core building blocks
  - Stateless Web APIs
  - `IHttpClientFactory`
  - Output and distributed caching
  - Background services
  - Health checks
  - Rate-limiting middleware
  - `ProblemDetails`
  - OpenTelemetry

## 4. Advanced

- Distributed-system trade-offs
  - CAP theorem
  - PACELC
  - Consistency models
  - Quorum reads and writes
  - Leader-based replication
  - Leader election and consensus at a conceptual level
  - Split-brain prevention
  - Leases and clock assumptions
- Partitioning at scale
  - Range, hash, and directory partitioning
  - Consistent hashing
  - Rebalancing
  - Hot keys and hot partitions
  - Cross-partition queries
- Replication and failover
  - Synchronous versus asynchronous replication
  - Replication lag
  - Automatic failover
  - Conflict resolution
  - Data-loss windows
- Distributed workflows
  - Local transactions
  - Two-phase commit trade-offs
  - Saga pattern
  - Transactional Outbox
  - Inbox and deduplication
  - Compensating actions
- Message-processing guarantees
  - At-most-once and at-least-once delivery
  - Practical limits of exactly-once claims
  - Idempotent consumers
  - Ordering by partition key
  - Replay and poison-message handling
- Advanced performance design
  - Tail latency and percentiles
  - End-to-end latency budgets
  - Queueing and saturation
  - Batching
  - Request coalescing
  - Backpressure
  - Admission control
  - Async processing
- Advanced caching
  - Multi-level caches
  - Cache consistency
  - Negative caching
  - Hot-key protection
  - Cache warming
  - Stale-while-revalidate
- Rate-limiter design
  - Token bucket
  - Leaky bucket
  - Fixed and sliding windows
  - Distributed counters
  - Fairness and burst handling
- Unique ID generation
  - Database sequences
  - UUIDs
  - Time-ordered distributed IDs
  - Collision, ordering, and information-leak trade-offs
- Real-time systems
  - WebSockets and persistent connections
  - Fan-out
  - Presence
  - Connection state and reconnects
  - Message ordering and delivery
- Multi-region design
  - Active-passive versus active-active
  - Geo-routing
  - Regional data ownership
  - Cross-region replication
  - RTO and RPO
- Deployment and schema evolution
  - Rolling, blue-green, and canary releases
  - Expand-and-contract migrations
  - Feature flags
  - Backward-compatible APIs and events
  - Rollback constraints
- Advanced security
  - Threat modeling
  - Least privilege and zero trust
  - Tenant isolation
  - Key rotation
  - DDoS and application abuse
  - Privacy and data residency
- Production troubleshooting
  - Latency decomposition
  - CPU, memory, thread, connection, and queue saturation
  - Replication lag
  - Cache-miss storms
  - Dependency and regional failures
  - Configuration drift

## 5. Expert / Senior

- Requirements and trade-off leadership
  - Converting business goals into measurable quality attributes
  - Identifying the dominant constraint
  - Challenging unrealistic guarantees
  - Documenting assumptions and decisions
- Capacity and reliability engineering
  - Traffic forecasting
  - Capacity headroom
  - SLOs and error budgets
  - Little's Law for concurrency reasoning
  - Failure-mode and effects analysis
  - Chaos and resilience testing
- Failure-domain design
  - Removing single points of failure
  - Cell-based or shard-isolated architectures
  - Blast-radius reduction
  - Graceful degradation by feature priority
  - Disaster recovery testing
- Data architecture
  - Operational versus analytical workloads
  - Data ownership and lineage
  - Change Data Capture
  - Stream and batch processing
  - Retention, archival, and deletion
  - Data migration at scale
- Distributed consistency decisions
  - Mapping business invariants to consistency requirements
  - Conflict-free operations where possible
  - Human reconciliation and compensation
  - Availability versus correctness trade-offs
- Architecture evolution
  - Modular monolith versus distributed services
  - Strangler migrations
  - Reversible decisions
  - Avoiding premature distribution
  - Replacing bottlenecks incrementally
- Operability
  - Actionable telemetry
  - High-cardinality observability costs
  - Incident response and post-incident learning
  - Safe diagnostics in production
  - Dependency criticality mapping
- Cost engineering
  - Compute, storage, bandwidth, and observability costs
  - Managed service versus self-hosted trade-offs
  - Performance per cost
  - Capacity and retention optimization
- Platform and governance
  - Paved roads and reusable capabilities
  - Security and reliability baselines
  - Architecture fitness functions
  - Contract and schema governance
- .NET performance and reliability
  - Async I/O and cancellation propagation
  - Thread-pool starvation
  - `HttpClient` connection management
  - Memory and allocation profiling
  - GC behavior under load
  - Runtime counters, traces, and dumps

## 6. Senior / Architect

- Enterprise architecture boundaries
  - Business capabilities and bounded contexts
  - Team ownership and Conway's Law
  - Data and deployment ownership
  - Avoiding distributed monoliths
- Architecture style selection
  - Modular monolith
  - Microservices
  - Event-driven architecture
  - Request-response services
  - Batch and streaming systems
  - Choosing the simplest sufficient style
- Enterprise data strategy
  - Operational stores
  - Analytical platforms
  - Master and reference data
  - Data contracts and governance
  - Privacy, residency, retention, and deletion
- Integration architecture
  - API, event, stream, and batch integration
  - Gateway and service-mesh boundaries
  - Workflow orchestration
  - External partner integration
  - Compatibility and lifecycle management
- Multi-region and continuity architecture
  - Regional isolation
  - Traffic failover
  - Data replication strategy
  - Disaster recovery
  - Regulatory constraints
- Security architecture
  - Identity and trust boundaries
  - Central policy with local enforcement
  - Tenant isolation
  - Secret and key management
  - Audit and incident containment
- Platform architecture
  - Compute and orchestration standards
  - Observability platform
  - Deployment automation
  - Configuration and secrets platform
  - Self-service developer workflows
- Modernization planning
  - Current-state dependency mapping
  - Incremental extraction and coexistence
  - Data migration
  - Rollback strategy
  - Risk-based sequencing
- Architecture governance
  - Architecture decision records
  - SLO, security, and cost guardrails
  - Technology lifecycle management
  - Build-versus-buy decisions
  - Measuring architecture outcomes

## 7. Scenario-Based Interview Questions

### Requirements and Design Decisions

- You are asked to design a new system with no traffic estimates. Which questions and assumptions would you establish before drawing components?
- A product requires both sub-100 ms reads and immediately consistent global writes. How would you expose and resolve the trade-off?
- A small team expects moderate traffic but proposes microservices, Kafka, and multiple databases. What architecture would you recommend and why?
- A feed can be generated on write or on read. How would celebrity accounts, freshness, storage, and read latency affect the choice?
- A file-sharing system needs large uploads, resumability, and global downloads. How would you separate metadata, object storage, and transfer paths?
- A reporting query joins data owned by several services. Would you use runtime fan-out, replication, CDC, or an analytical store?
- A write API may be retried by clients, proxies, and workers. How would you design idempotency and response recovery?
- A system must retain audit history for seven years while supporting deletion requests. How would you reconcile the requirements?

### Debugging and Production Failures

- P99 latency triples while average latency remains stable. Which queues, dependencies, resource pools, and traces would you inspect?
- CPU is low, but request throughput stops increasing as instances are added. How would you find the actual bottleneck?
- A database read replica returns stale data immediately after a successful write. How would you meet read-after-write expectations?
- Cache hit rate suddenly falls and the database becomes overloaded. How would you stabilize the system and find the cause?
- A retry policy turns a brief dependency outage into a system-wide failure. How would you redesign timeout and retry budgets?
- A service passes health checks but cannot complete requests because its connection pool is exhausted. What should health checks and telemetry expose?
- Messages accumulate even though consumers are running. How would you inspect partition balance, poison messages, downstream latency, and acknowledgements?
- An active-passive regional failover succeeds, but recent writes are missing. How would you analyze RPO, replication lag, and promotion rules?
- A canary deployment works alone but fails when old and new versions communicate. Which contract and schema assumptions would you examine?
- Memory grows slowly for days and resets after deployment. How would you distinguish leaks, caches, queues, and expected retention?

### Performance, Scalability, and Data

- One customer generates most traffic and overloads a single shard. How would you handle the hot tenant without harming isolation?
- A distributed rate limiter allows bursts above the global limit. Which accuracy, availability, and latency trade-offs would you consider?
- A URL-shortening service must generate compact unique keys at high throughput. Which ID strategies would you compare?
- A chat system must support millions of persistent connections. How would you partition connections, route messages, and handle reconnects?
- A notification platform sends email, SMS, and push with different provider limits. How would you design queues, retries, prioritization, and deduplication?
- A write-heavy system outgrows one database. How would you choose a partition key and migrate without downtime?
- A global cache improves latency but serves stale authorization data. Which data should not be cached, and how would you control staleness?
- A search autocomplete service needs low latency and frequent updates. How would you balance index freshness, memory, and ranking quality?

### Failure, Security, and Abuse

- A payment workflow commits an order but fails before publishing its event. How would you make the state transition recoverable?
- A broker redelivers messages and duplicate financial side effects occur. How would you make consumers idempotent?
- An attacker creates many expensive requests while staying below a simple per-IP limit. How would you design layered abuse controls?
- A tenant can infer another tenant's identifiers and timing information. How would you strengthen isolation and prevent information leakage?
- A signing key is compromised. How would rotation, revocation, token lifetime, and incident response work?
- A public upload service is used to distribute malware. Which validation, scanning, isolation, and delivery controls are required?

### Senior and Architect Decisions

- A successful monolith now has independent team and scaling bottlenecks. How would you decide what to extract first?
- A system spans dozens of services, but every release requires coordinated deployment. How would you reduce contract and data coupling?
- The business requests active-active multi-region operation. What requirements would justify its consistency, cost, and operational complexity?
- A critical vendor dependency has no reliable SLA. How would you isolate it and design degraded operation?
- Infrastructure cost doubles every six months while traffic grows slowly. How would you locate architectural cost drivers?
- Teams use different databases and messaging systems for similar workloads. Where would you standardize without blocking legitimate needs?
- A proposed shared platform could reduce duplication but become a central bottleneck. How would you design ownership and self-service boundaries?
- You must modernize a system while features continue shipping weekly. How would you sequence architecture, data, deployment, and rollback changes?

## 8. Common Interview Questions

### Interview Approach and Fundamentals

- How do you approach an open-ended system-design interview?
- Which questions do you ask before proposing an architecture?
- How do functional and non-functional requirements differ?
- How do you estimate QPS, storage, bandwidth, and concurrency?
- What is the difference between scalability, availability, reliability, and durability?
- What is the difference between latency and throughput?
- How do vertical and horizontal scaling compare?
- Why are stateless services easier to scale?
- How do you identify a system's bottleneck?
- How do you communicate assumptions and trade-offs?

### Data, Caching, and Messaging

- How do you choose between SQL and NoSQL databases?
- How do replication and sharding differ?
- How do you choose a partition key?
- What causes hot partitions?
- What is replication lag, and how does it affect users?
- What is optimistic concurrency control?
- What does the CAP theorem actually say?
- How does PACELC extend CAP reasoning?
- What are quorum reads and writes?
- What caching strategy would you choose and why?
- Why is cache invalidation difficult?
- How do you prevent a cache stampede?
- When should you use a queue, pub-sub system, or event stream?
- What is backpressure?
- How do you handle duplicate and out-of-order messages?
- What problem does the transactional Outbox solve?

### APIs, Reliability, and Security

- When should you choose REST, gRPC, GraphQL, or WebSockets?
- How do offset and cursor pagination compare?
- How do idempotency keys make retries safe?
- How do you evolve APIs and events without breaking consumers?
- Why must remote calls have timeouts?
- When should a failed operation be retried?
- What problems do circuit breakers and bulkheads solve?
- How do you prevent cascading failures?
- How do load shedding and graceful degradation differ?
- What is the difference between an API gateway and a load balancer?
- How do authentication and authorization differ?
- How do you define trust boundaries in a distributed system?
- How would you protect a public API from abuse?
- What should be encrypted, and where should keys be managed?

### Performance and Operations

- Why are P95 and P99 latency important?
- How do CDNs improve latency and reduce origin load?
- How do connection pools affect throughput?
- How would you diagnose high latency with low CPU usage?
- What are the golden signals of service health?
- How do logs, metrics, and traces complement one another?
- What are SLI, SLO, SLA, and error budget?
- What are RTO and RPO?
- How do rolling, blue-green, and canary deployments compare?
- How do you perform backward-compatible database migrations?
- How would you design for a regional outage?
- How do you balance reliability against cost?

### Common Design Exercises

- Design a URL shortener.
- Design a distributed rate limiter.
- Design a notification system.
- Design a file storage and sharing service.
- Design a social news feed.
- Design a real-time chat system.
- Design search autocomplete.
- Design an API gateway.
- Design a metrics and logging platform.
- Design an e-commerce checkout workflow.
- Design a ticket-booking system with limited inventory.
- Design a payment system with retries and reconciliation.
- Design a ride-matching system using location data.
- Design a video upload and streaming platform.
- Design a globally distributed key-value store.

### Senior-Level Questions

- When should a monolith be preferred over distributed services?
- How do you translate business invariants into consistency requirements?
- How do you reduce blast radius?
- How do you choose active-passive versus active-active deployment?
- How do you evolve architecture without a risky rewrite?
- How do you decide whether to build or buy infrastructure?
- How do organizational boundaries influence system architecture?
- How do you establish architecture guardrails without slowing teams?
- How do you measure whether an architecture decision succeeded?
