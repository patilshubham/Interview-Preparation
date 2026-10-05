# System Design — Complete Interview Questions

Practical questions only. No repetition. Levels: **J** Junior · **M** Mid · **S** Senior · **L** Lead · **A** Architect. Follow-ups indented where they naturally occur in a real interview.

---

## 1. Prerequisites & Fundamentals

- **(J)** What is a data structure?
  - What is algorithmic complexity?
- **(J)** What is Big-O notation?
  - Why does it matter?
- **(J)** What is DNS?
  - How does DNS resolution work?
- **(J)** What is TCP?
  - What is TLS?
- **(J)** What is HTTP?
  - What is a proxy?
- **(M)** What is a load balancer?
  - How does it work?
- **(M)** What is a relational database?
  - What is an index?
- **(M)** What is a transaction?
  - What is ACID?
- **(M)** What is replication?
  - How does it work?
- **(S)** What is a process?
  - What is a thread?
- **(S)** What is concurrency?
  - What is parallelism?
- **(S)** What is network latency?
  - What is partial failure?
- **(S)** What is a distributed system?
  - Why are they hard?
- **(S)** What is a clock?
  - Why is ordering hard in distributed systems?
- **(S)** What is back-of-the-envelope arithmetic?
  - How would you estimate QPS?

---

## 2. System Design Interview Process

- **(J)** How do you approach a system design interview?
  - What is your framework?
- **(J)** What are functional requirements?
  - What are non-functional requirements?
- **(M)** How do you define scope?
  - What are assumptions?
- **(M)** How do you estimate scale?
  - What factors matter?
- **(S)** How do you design APIs?
  - How do you design data models?
- **(S)** How do you draw a high-level architecture?
  - What components do you include?
- **(S)** How do you find bottlenecks?
  - What would you optimize first?
- **(S)** You are asked to design a new system with no traffic estimates.
  - Which questions and assumptions would you establish before drawing components?
- **(L)** How do you lead a system design discussion?
- **(A)** How do you govern system design across an enterprise?

---

## 3. Core Quality Attributes

- **(J)** What is scalability?
  - What is availability?
- **(J)** What is reliability?
  - What is durability?
- **(M)** What is consistency?
  - What is latency?
- **(M)** What is throughput?
  - How does it differ from latency?
- **(S)** What is maintainability?
  - What is security?
- **(S)** What is cost?
  - How does it affect design?
- **(S)** A product requires both sub-100 ms reads and immediately consistent global writes.
  - How would you expose and resolve the trade-off?
- **(L)** How do you prioritize quality attributes?
- **(A)** How do you govern quality attributes across an enterprise?

---

## 4. Workload Characteristics

- **(J)** What is read-heavy?
  - What is write-heavy?
- **(J)** What is peak traffic?
  - What is average traffic?
- **(M)** What is request-response?
  - What is asynchronous work?
- **(M)** What is batch processing?
  - What is real-time processing?
- **(S)** A workload is read-heavy with occasional writes.
  - How would you design for it?
- **(S)** A workload is write-heavy with high throughput.
  - How would you design for it?
- **(L)** How do you characterize a workload?
- **(A)** How do you govern workload analysis across an enterprise?

---

## 5. Scaling Fundamentals

- **(J)** What is vertical scaling?
  - What is horizontal scaling?
- **(J)** What is a stateless service?
  - What is a stateful service?
- **(M)** What is scale up?
  - What is scale out?
- **(M)** Why are stateless services easier to scale?
  - What challenges do stateful services introduce?
- **(S)** A service is stateful and cannot scale horizontally.
  - How would you redesign it?
- **(S)** CPU is low, but request throughput stops increasing as instances are added.
  - How would you find the actual bottleneck?
- **(L)** How would you design a scaling strategy?
- **(A)** How would you govern scaling across an enterprise?

---

## 6. Core Building Blocks

- **(J)** What is a client?
  - What is an edge layer?
- **(J)** What is a CDN?
  - What is a load balancer?
- **(M)** What is an application server?
  - What is a cache?
- **(M)** What is a database?
  - What is object storage?
- **(S)** What is a message queue?
  - When would you use one?
- **(S)** A system has no caching layer.
  - What problems does this cause?
- **(S)** A system has no load balancer.
  - What problems does this cause?
- **(L)** How would you design a building-block architecture?
- **(A)** How would you govern building blocks across an enterprise?

---

## 7. Data Fundamentals

- **(J)** What is structured data?
  - What is unstructured data?
- **(J)** What is an access pattern?
  - Why does it matter?
- **(M)** What is a primary key?
  - What is an index?
- **(M)** What is a transaction?
  - What are its properties?
- **(S)** What is data retention?
  - How would you enforce it?
- **(S)** A reporting query joins data owned by several services.
  - Would you use runtime fan-out, replication, CDC, or an analytical store?
- **(L)** How would you design a data model?
- **(A)** How would you govern data across an enterprise?

---

## 8. API Fundamentals

- **(J)** What is a REST resource?
  - What are HTTP semantics?
- **(J)** What is a request contract?
  - What is a response contract?
- **(M)** What is pagination?
  - What is offset pagination?
  - What is cursor pagination?
- **(M)** What is idempotency?
  - Why does it matter?
- **(S)** What is API versioning?
  - How would you implement it?
- **(S)** What is an error response?
  - How would you design one?
- **(S)** A write API may be retried by clients, proxies, and workers.
  - How would you design idempotency and response recovery?
- **(L)** How would you design an API?
- **(A)** How would you govern APIs across an enterprise?

---

## 9. Failure-Aware Design

- **(J)** What is redundancy?
  - Why is it important?
- **(J)** What is a health check?
  - How does it work?
- **(M)** What is a timeout?
  - Why must remote calls have timeouts?
- **(M)** What is a retry?
  - When should a failed operation be retried?
- **(S)** What is graceful degradation?
  - How would you implement it?
- **(S)** A retry policy turns a brief dependency outage into a system-wide failure.
  - How would you redesign timeout and retry budgets?
- **(S)** A service passes health checks but cannot complete requests because its connection pool is exhausted.
  - What should health checks and telemetry expose?
- **(L)** How would you design failure-aware systems?
- **(A)** How would you govern resilience across an enterprise?

---

## 10. Basic Observability

- **(J)** What is a log?
  - What is a metric?
- **(J)** What is a trace?
  - What is an alert?
- **(M)** What is structured logging?
  - Why is it important?
- **(M)** What are golden signals?
  - What are they?
- **(S)** What is a correlation ID?
  - How does it help?
- **(S)** What is distributed tracing?
  - How does it work?
- **(S)** P99 latency triples while average latency remains stable.
  - Which queues, dependencies, resource pools, and traces would you inspect?
- **(L)** How would you design observability?
- **(A)** How would you govern observability across an enterprise?

---

## 11. Capacity Estimation

- **(M)** What is requests per second?
  - How would you estimate it?
- **(M)** What is concurrent requests?
  - How would you estimate it?
- **(S)** What is storage growth?
  - How would you estimate it?
- **(S)** What is bandwidth?
  - How would you estimate it?
- **(S)** What is cache size?
  - How would you estimate it?
- **(S)** What is peak-load headroom?
  - Why is it important?
- **(S)** What is read and write ratio?
  - How does it affect design?
- **(S)** You are asked to design a system with 1 million daily active users.
  - How would you estimate QPS, storage, and bandwidth?
- **(L)** How would you lead capacity planning?
- **(A)** How would you govern capacity across an enterprise?

---

## 12. API & Protocol Choices

- **(M)** What is REST?
  - What is gRPC?
  - What is GraphQL?
- **(M)** When would you choose each?
  - What factors matter?
- **(S)** What is HTTP request-response?
  - What is WebSocket?
- **(S)** What is a synchronous API?
  - What is an asynchronous API?
- **(S)** What is cursor pagination?
  - What is offset pagination?
  - How do they compare?
- **(S)** What is an idempotency key?
  - How does it make retries safe?
- **(S)** What is rate limiting?
  - How would you implement it?
- **(S)** What is a backward-compatible contract change?
  - How would you implement it?
- **(S)** A client needs real-time updates from a server.
  - Would you use WebSockets, SSE, or polling?
- **(L)** How would you choose an API protocol?
- **(A)** How would you govern API protocols across an enterprise?

---

## 13. Data-Store Selection

- **(M)** What is a relational database?
  - When would you use one?
- **(M)** What is a key-value store?
  - When would you use one?
- **(S)** What is a document database?
  - When would you use one?
- **(S)** What is a wide-column store?
  - When would you use one?
- **(S)** What is a search engine?
  - When would you use one?
- **(S)** What is a time-series database?
  - When would you use one?
- **(S)** What is object storage?
  - When would you use one?
- **(S)** A small team expects moderate traffic but proposes microservices, Kafka, and multiple databases.
  - What architecture would you recommend and why?
- **(S)** How do you choose from access patterns and consistency needs?
  - What factors matter?
- **(L)** How would you select a data store?
- **(A)** How would you govern data-store choices across an enterprise?

---

## 14. Database Scaling

- **(S)** What is a read replica?
  - How does it work?
- **(S)** What is primary-replica replication?
  - How does it work?
- **(S)** What is partitioning?
  - What is sharding?
- **(S)** What is denormalization?
  - When would you use it?
- **(S)** What is a materialized view?
  - How does it work?
- **(S)** What is connection pooling?
  - Why is it important?
- **(S)** A write-heavy system outgrows one database.
  - How would you choose a partition key and migrate without downtime?
- **(S)** A database read replica returns stale data immediately after a successful write.
  - How would you meet read-after-write expectations?
- **(L)** How would you design database scaling?
- **(A)** How would you govern database scaling across an enterprise?

---

## 15. Caching

- **(M)** What is cache-aside?
  - How does it work?
- **(M)** What is read-through?
  - What is write-through?
- **(S)** What is write-behind?
  - What are the trade-offs?
- **(S)** What is TTL selection?
  - How would you choose one?
- **(S)** What is cache invalidation?
  - Why is it difficult?
- **(S)** What is cache stampede prevention?
  - How would you implement it?
- **(S)** What is a local cache?
  - What is a distributed cache?
- **(S)** Cache hit rate suddenly falls and the database becomes overloaded.
  - How would you stabilize the system and find the cause?
- **(S)** A global cache improves latency but serves stale authorization data.
  - Which data should not be cached, and how would you control staleness?
- **(L)** How would you design caching?
- **(A)** How would you govern caching across an enterprise?

---

## 16. Messaging & Streams

- **(M)** What is a queue?
  - What is publish-subscribe?
- **(M)** What is an event stream?
  - What is a work queue?
- **(S)** What is a consumer group?
  - How does it work?
- **(S)** What are delivery semantics?
  - What is at-most-once?
  - What is at-least-once?
- **(S)** What is ordering?
  - How would you guarantee it?
- **(S)** What is a dead-letter queue?
  - When would you use one?
- **(S)** What is backpressure?
  - How would you implement it?
- **(S)** Messages accumulate even though consumers are running.
  - How would you inspect partition balance, poison messages, downstream latency, and acknowledgements?
- **(S)** A broker redelivers messages and duplicate financial side effects occur.
  - How would you make consumers idempotent?
- **(L)** How would you design messaging?
- **(A)** How would you govern messaging across an enterprise?

---

## 17. Traffic Management

- **(M)** What is Layer 4 load balancing?
  - What is Layer 7 load balancing?
- **(M)** What are load-balancing algorithms?
  - How do they work?
- **(S)** What is service discovery?
  - How does it work?
- **(S)** What is an API gateway?
  - How does it differ from a load balancer?
- **(S)** What is a reverse proxy?
  - How does it work?
- **(S)** A load balancer uses round-robin but one server is slower.
  - How would you detect and handle it?
- **(L)** How would you design traffic management?
- **(A)** How would you govern traffic management across an enterprise?

---

## 18. Resilience Patterns

- **(M)** What is a timeout budget?
  - How would you set one?
- **(M)** What is exponential backoff?
  - What is jitter?
- **(S)** What is a circuit breaker?
  - How does it work?
- **(S)** What is bulkhead isolation?
  - When would you use it?
- **(S)** What is load shedding?
  - How does it differ from graceful degradation?
- **(S)** What is a fallback?
  - When would you use one?
- **(S)** How do you avoid a retry storm?
  - What factors matter?
- **(S)** A dependency is slow but not failing.
  - How would timeout, retry, and circuit breaker policies interact?
- **(L)** How would you design resilience?
- **(A)** How would you govern resilience across an enterprise?

---

## 19. Data Consistency

- **(S)** What is strong consistency?
  - What is eventual consistency?
- **(S)** What is read-after-write consistency?
  - How would you implement it?
- **(S)** What is optimistic concurrency?
  - How does it work?
- **(S)** What is conflict detection?
  - How would you handle it?
- **(S)** What is an idempotent write?
  - Why is it important?
- **(S)** A system requires immediate consistency for writes but eventual consistency for reads.
  - How would you design it?
- **(L)** How would you design for consistency?
- **(A)** How would you govern consistency across an enterprise?

---

## 20. Security Design

- **(S)** What is a trust boundary?
  - How would you define one?
- **(S)** What is authentication?
  - What is authorization?
- **(S)** What is encryption in transit?
  - What is encryption at rest?
- **(S)** What is secret management?
  - How would you implement it?
- **(S)** What is input validation?
  - Why is it important?
- **(S)** What is abuse prevention?
  - How would you implement it?
- **(S)** What is audit logging?
  - Why is it important?
- **(S)** An attacker creates many expensive requests while staying below a simple per-IP limit.
  - How would you design layered abuse controls?
- **(S)** A tenant can infer another tenant's identifiers and timing information.
  - How would you strengthen isolation and prevent information leakage?
- **(L)** How would you design security?
- **(A)** How would you govern security across an enterprise?

---

## 21. Observability & Operations

- **(S)** What is structured logging?
  - Why is it important?
- **(S)** What are golden signals?
  - What are they?
- **(S)** What is a correlation ID?
  - How does it work?
- **(S)** What is distributed tracing?
  - How does it work?
- **(S)** What is a service-level indicator?
  - What is a service-level objective?
- **(S)** What is a runbook?
  - Why is it important?
- **(S)** A system has logs but no traces.
  - How would you diagnose a latency issue?
- **(L)** How would you design observability?
- **(A)** How would you govern observability across an enterprise?

---

## 22. ASP.NET Core Building Blocks

- **(M)** What is a stateless Web API?
  - Why is it important?
- **(M)** What is `IHttpClientFactory`?
  - Why would you use it?
- **(S)** What is output caching?
  - What is distributed caching?
- **(S)** What is a background service?
  - When would you use one?
- **(S)** What are health checks?
  - How do they work?
- **(S)** What is rate-limiting middleware?
  - How does it work?
- **(S)** What is `ProblemDetails`?
  - Why would you use it?
- **(S)** What is OpenTelemetry?
  - How does it integrate?
- **(S)** An ASP.NET Core service creates a new `HttpClient` per request.
  - What connection and resource issues can client reuse prevent?
- **(L)** How would you design an ASP.NET Core service?
- **(A)** How would you standardize ASP.NET Core across an enterprise?

---

## 23. Distributed-System Trade-offs

- **(S)** What is the CAP theorem?
  - What does it actually say?
- **(S)** What is PACELC?
  - How does it extend CAP reasoning?
- **(S)** What are consistency models?
  - How do they differ?
- **(S)** What are quorum reads and writes?
  - How do they work?
- **(S)** What is leader-based replication?
  - How does it work?
- **(S)** What is leader election?
  - What is consensus?
- **(S)** What is split-brain prevention?
  - How would you implement it?
- **(S)** What are leases?
  - What are clock assumptions?
- **(S)** A system requires high availability but strong consistency.
  - How would you resolve the trade-off?
- **(L)** How would you design for distributed trade-offs?
- **(A)** How would you govern distributed trade-offs across an enterprise?

---

## 24. Partitioning at Scale

- **(S)** What is range partitioning?
  - What is hash partitioning?
  - What is directory partitioning?
- **(S)** What is consistent hashing?
  - How does it work?
- **(S)** What is rebalancing?
  - How would you implement it?
- **(S)** What is a hot key?
  - What is a hot partition?
- **(S)** What is a cross-partition query?
  - How would you handle it?
- **(S)** One customer generates most traffic and overloads a single shard.
  - How would you handle the hot tenant without harming isolation?
- **(L)** How would you design partitioning?
- **(A)** How would you govern partitioning across an enterprise?

---

## 25. Replication & Failover

- **(S)** What is synchronous replication?
  - What is asynchronous replication?
- **(S)** What is replication lag?
  - How does it affect users?
- **(S)** What is automatic failover?
  - How does it work?
- **(S)** What is conflict resolution?
  - How would you implement it?
- **(S)** What is a data-loss window?
  - How would you minimize it?
- **(S)** An active-passive regional failover succeeds, but recent writes are missing.
  - How would you analyze RPO, replication lag, and promotion rules?
- **(L)** How would you design replication and failover?
- **(A)** How would you govern replication across an enterprise?

---

## 26. Distributed Workflows

- **(S)** What is a local transaction?
  - What is two-phase commit?
- **(S)** What are the trade-offs of two-phase commit?
  - When would you use it?
- **(S)** What is the Saga pattern?
  - How does it work?
- **(S)** What is the Transactional Outbox pattern?
  - How does it work?
- **(S)** What is an Inbox?
  - What is deduplication?
- **(S)** What is a compensating action?
  - How does it work?
- **(S)** A payment workflow commits an order but fails before publishing its event.
  - How would you make the state transition recoverable?
- **(L)** How would you design distributed workflows?
- **(A)** How would you govern workflows across an enterprise?

---

## 27. Message-Processing Guarantees

- **(S)** What is at-most-once delivery?
  - What is at-least-once delivery?
- **(S)** What is exactly-once delivery?
  - What are the practical limits?
- **(S)** What is an idempotent consumer?
  - Why is it important?
- **(S)** What is ordering by partition key?
  - How does it work?
- **(S)** What is replay?
  - What is poison-message handling?
- **(S)** A broker delivers duplicate messages during a network partition.
  - How would you ensure exactly-once effects?
- **(L)** How would you design message-processing guarantees?
- **(A)** How would you govern message processing across an enterprise?

---

## 28. Advanced Performance Design

- **(S)** What is tail latency?
  - What is a percentile?
- **(S)** What is an end-to-end latency budget?
  - How would you set one?
- **(S)** What is queueing?
  - What is saturation?
- **(S)** What is batching?
  - When would you use it?
- **(S)** What is request coalescing?
  - How does it work?
- **(S)** What is backpressure?
  - How would you implement it?
- **(S)** What is admission control?
  - How does it work?
- **(S)** What is async processing?
  - When would you use it?
- **(S)** CPU is low, but request throughput stops increasing as instances are added.
  - How would you find the actual bottleneck?
- **(L)** How would you design for performance?
- **(A)** How would you govern performance across an enterprise?

---

## 29. Advanced Caching

- **(S)** What is a multi-level cache?
  - How does it work?
- **(S)** What is cache consistency?
  - How would you implement it?
- **(S)** What is negative caching?
  - When would you use it?
- **(S)** What is hot-key protection?
  - How would you implement it?
- **(S)** What is cache warming?
  - When would you use it?
- **(S)** What is stale-while-revalidate?
  - How does it work?
- **(S)** A cache is used for session state but sessions are lost during failover.
  - How would you redesign session management?
- **(L)** How would you design advanced caching?
- **(A)** How would you govern caching across an enterprise?

---

## 30. Rate-Limiter Design

- **(S)** What is a token bucket?
  - How does it work?
- **(S)** What is a leaky bucket?
  - How does it work?
- **(S)** What is a fixed window?
  - What is a sliding window?
- **(S)** What is a distributed counter?
  - How would you implement it?
- **(S)** What is fairness?
  - What is burst handling?
- **(S)** A distributed rate limiter allows bursts above the global limit.
  - Which accuracy, availability, and latency trade-offs would you consider?
- **(L)** How would you design a rate limiter?
- **(A)** How would you govern rate limiting across an enterprise?

---

## 31. Unique ID Generation

- **(S)** What is a database sequence?
  - What is a UUID?
- **(S)** What is a time-ordered distributed ID?
  - How does it work?
- **(S)** What are the trade-offs of collision?
  - What are the trade-offs of ordering?
  - What are the trade-offs of information leak?
- **(S)** A URL-shortening service must generate compact unique keys at high throughput.
  - Which ID strategies would you compare?
- **(L)** How would you design a unique ID generator?
- **(A)** How would you govern ID generation across an enterprise?

---

## 32. Real-Time Systems

- **(S)** What is a WebSocket?
  - What is a persistent connection?
- **(S)** What is fan-out?
  - How does it work?
- **(S)** What is presence?
  - How would you implement it?
- **(S)** What is connection state?
  - What is reconnect?
- **(S)** What is message ordering?
  - What is delivery?
- **(S)** A chat system must support millions of persistent connections.
  - How would you partition connections, route messages, and handle reconnects?
- **(L)** How would you design real-time systems?
- **(A)** How would you govern real-time systems across an enterprise?

---

## 33. Multi-Region Design

- **(S)** What is active-passive?
  - What is active-active?
- **(S)** What is geo-routing?
  - How does it work?
- **(S)** What is regional data ownership?
  - How would you implement it?
- **(S)** What is cross-region replication?
  - How does it work?
- **(S)** What is RTO?
  - What is RPO?
- **(S)** The business requests active-active multi-region operation.
  - What requirements would justify its consistency, cost, and operational complexity?
- **(L)** How would you design multi-region systems?
- **(A)** How would you govern multi-region across an enterprise?

---

## 34. Deployment & Schema Evolution

- **(S)** What is a rolling deployment?
  - What is blue-green?
  - What is canary?
- **(S)** What is expand-and-contract migration?
  - How does it work?
- **(S)** What is a feature flag?
  - How does it separate deployment from release?
- **(S)** What is a backward-compatible API change?
  - What is a backward-compatible event change?
- **(S)** What are rollback constraints?
  - How would you handle them?
- **(S)** A canary deployment works alone but fails when old and new versions communicate.
  - Which contract and schema assumptions would you examine?
- **(L)** How would you design deployment and schema evolution?
- **(A)** How would you govern deployment across an enterprise?

---

## 35. Advanced Security

- **(S)** What is threat modeling?
  - How would you perform it?
- **(S)** What is least privilege?
  - What is zero trust?
- **(S)** What is tenant isolation?
  - How would you implement it?
- **(S)** What is key rotation?
  - How would you automate it?
- **(S)** What is DDoS?
  - What is application abuse?
- **(S)** What is privacy?
  - What is data residency?
- **(S)** A signing key is compromised.
  - How would rotation, revocation, token lifetime, and incident response work?
- **(S)** A public upload service is used to distribute malware.
  - Which validation, scanning, isolation, and delivery controls are required?
- **(L)** How would you design advanced security?
- **(A)** How would you govern security across an enterprise?

---

## 36. Production Troubleshooting

- **(S)** What is latency decomposition?
  - How would you perform it?
- **(S)** What is CPU saturation?
  - What is memory saturation?
  - What is thread saturation?
  - What is connection saturation?
  - What is queue saturation?
- **(S)** What is replication lag?
  - How would you diagnose it?
- **(S)** What is a cache-miss storm?
  - How would you handle it?
- **(S)** What is a dependency failure?
  - What is a regional failure?
- **(S)** What is configuration drift?
  - How would you detect it?
- **(S)** Memory grows slowly for days and resets after deployment.
  - How would you distinguish leaks, caches, queues, and expected retention?
- **(L)** How would you troubleshoot production systems?
- **(A)** How would you govern troubleshooting across an enterprise?

---

## 37. Requirements & Trade-off Leadership

- **(S)** How do you convert business goals into measurable quality attributes?
- **(S)** How do you identify the dominant constraint?
- **(S)** How do you challenge unrealistic guarantees?
- **(S)** How do you document assumptions and decisions?
- **(S)** A product requires 99.999% availability but has a limited budget.
  - How would you challenge the requirement?
- **(L)** How would you lead requirements and trade-offs?
- **(A)** How would you govern trade-offs across an enterprise?

---

## 38. Capacity & Reliability Engineering

- **(S)** What is traffic forecasting?
  - How would you perform it?
- **(S)** What is capacity headroom?
  - How would you size it?
- **(S)** What are SLOs?
  - What are error budgets?
- **(S)** What is Little's Law?
  - How would you use it?
- **(S)** What is failure-mode and effects analysis?
  - How would you perform it?
- **(S)** What is chaos testing?
  - What is resilience testing?
- **(S)** A system must handle a 10x traffic spike.
  - How would you design for it?
- **(L)** How would you lead capacity planning?
- **(A)** How would you govern capacity across an enterprise?

---

## 39. Failure-Domain Design

- **(S)** How do you remove single points of failure?
- **(S)** What is a cell-based architecture?
  - What is shard-isolated architecture?
- **(S)** How do you reduce blast radius?
- **(S)** How do you design graceful degradation by feature priority?
- **(S)** How do you test disaster recovery?
- **(S)** A system has a single database that all services depend on.
  - How would you eliminate the single point of failure?
- **(L)** How would you design failure domains?
- **(A)** How would you govern failure domains across an enterprise?

---

## 40. Data Architecture

- **(S)** What is an operational workload?
  - What is an analytical workload?
- **(S)** What is data ownership?
  - What is data lineage?
- **(S)** What is Change Data Capture?
  - How does it work?
- **(S)** What is stream processing?
  - What is batch processing?
- **(S)** What is retention?
  - What is archival?
  - What is deletion?
- **(S)** What is data migration at scale?
  - How would you perform it?
- **(S)** A reporting query joins data owned by several services.
  - Would you use runtime fan-out, replication, CDC, or an analytical store?
- **(L)** How would you design data architecture?
- **(A)** How would you govern data architecture across an enterprise?

---

## 41. Distributed Consistency Decisions

- **(S)** How do you map business invariants to consistency requirements?
- **(S)** What is a conflict-free operation?
  - When is it possible?
- **(S)** What is human reconciliation?
  - What is compensation?
- **(S)** How do you make availability versus correctness trade-offs?
- **(S)** A financial system requires strong consistency for balances but high availability for reads.
  - How would you design it?
- **(L)** How would you lead distributed consistency decisions?
- **(A)** How would you govern consistency across an enterprise?

---

## 42. Architecture Evolution

- **(S)** What is a modular monolith?
  - What is a distributed service?
- **(S)** What is a strangler migration?
  - How does it work?
- **(S)** What is a reversible decision?
  - Why is it important?
- **(S)** How do you avoid premature distribution?
- **(S)** How do you replace bottlenecks incrementally?
- **(S)** A successful monolith now has independent team and scaling bottlenecks.
  - How would you decide what to extract first?
- **(L)** How would you lead architecture evolution?
- **(A)** How would you govern architecture evolution across an enterprise?

---

## 43. Operability

- **(S)** What is actionable telemetry?
  - How would you design it?
- **(S)** What are high-cardinality observability costs?
  - How would you control them?
- **(S)** What is incident response?
  - What is post-incident learning?
- **(S)** What is safe diagnostics in production?
  - How would you implement it?
- **(S)** What is dependency criticality mapping?
  - How would you perform it?
- **(S)** A system has logs but no traces.
  - How would you diagnose a latency issue?
- **(L)** How would you design for operability?
- **(A)** How would you govern operability across an enterprise?

---

## 44. Cost Engineering

- **(S)** What are compute costs?
  - What are storage costs?
  - What are bandwidth costs?
  - What are observability costs?
- **(S)** What is a managed service?
  - What is self-hosted?
  - What are the trade-offs?
- **(S)** What is performance per cost?
  - How would you measure it?
- **(S)** What is capacity optimization?
  - What is retention optimization?
- **(S)** Infrastructure cost doubles every six months while traffic grows slowly.
  - How would you locate architectural cost drivers?
- **(L)** How would you engineer cost?
- **(A)** How would you govern cost across an enterprise?

---

## 45. Platform & Governance

- **(S)** What is a paved road?
  - What are reusable capabilities?
- **(S)** What is a security baseline?
  - What is a reliability baseline?
- **(S)** What is an architecture fitness function?
  - How would you implement it?
- **(S)** What is contract governance?
  - What is schema governance?
- **(S)** Teams use different databases and messaging systems for similar workloads.
  - Where would you standardize without blocking legitimate needs?
- **(L)** How would you design platform governance?
- **(A)** How would you govern platforms across an enterprise?

---

## 46. .NET Performance & Reliability

- **(S)** What is async I/O?
  - What is cancellation propagation?
- **(S)** What is thread-pool starvation?
  - How would you diagnose it?
- **(S)** What is `HttpClient` connection management?
  - How would you implement it?
- **(S)** What is memory profiling?
  - What is allocation profiling?
- **(S)** What is GC behavior under load?
  - How would you analyze it?
- **(S)** What are runtime counters?
  - What are traces?
  - What are dumps?
- **(S)** An ASP.NET Core service creates a new `HttpClient` per request.
  - What connection and resource issues can client reuse prevent?
- **(S)** A .NET service has high tail latency.
  - How would you diagnose?
- **(L)** How would you design .NET performance?
- **(A)** How would you govern .NET across an enterprise?

---

## 47. Enterprise Architecture Boundaries

- **(S)** What is a business capability?
  - What is a bounded context?
- **(S)** What is team ownership?
  - What is Conway's Law?
- **(S)** What is data ownership?
  - What is deployment ownership?
- **(S)** How do you avoid a distributed monolith?
- **(S)** A system spans dozens of services, but every release requires coordinated deployment.
  - How would you reduce contract and data coupling?
- **(L)** How would you design enterprise architecture boundaries?
- **(A)** How would you govern enterprise architecture across an enterprise?

---

## 48. Architecture Style Selection

- **(S)** What is a modular monolith?
  - When would you choose it?
- **(S)** What are microservices?
  - When would you choose them?
- **(S)** What is event-driven architecture?
  - When would you choose it?
- **(S)** What is request-response?
  - When would you choose it?
- **(S)** What is batch processing?
  - What is streaming?
- **(S)** How do you choose the simplest sufficient style?
- **(S)** A startup wants microservices from day one.
  - What architecture would you recommend?
- **(L)** How would you select an architecture style?
- **(A)** How would you govern architecture styles across an enterprise?

---

## 49. Enterprise Data Strategy

- **(S)** What is an operational store?
  - What is an analytical platform?
- **(S)** What is master data?
  - What is reference data?
- **(S)** What is a data contract?
  - What is data governance?
- **(S)** What is privacy?
  - What is residency?
  - What is retention?
  - What is deletion?
- **(S)** A company needs real-time analytics on operational data.
  - How would you design the data platform?
- **(L)** How would you design an enterprise data strategy?
- **(A)** How would you govern data across an enterprise?

---

## 50. Integration Architecture

- **(S)** What is API integration?
  - What is event integration?
  - What is stream integration?
  - What is batch integration?
- **(S)** What is a gateway boundary?
  - What is a service-mesh boundary?
- **(S)** What is workflow orchestration?
  - How does it work?
- **(S)** What is external partner integration?
  - How would you design it?
- **(S)** What is compatibility?
  - What is lifecycle management?
- **(S)** A critical vendor dependency has no reliable SLA.
  - How would you isolate it and design degraded operation?
- **(L)** How would you design integration architecture?
- **(A)** How would you govern integration across an enterprise?

---

## 51. Multi-Region & Continuity Architecture

- **(S)** What is regional isolation?
  - How would you implement it?
- **(S)** What is traffic failover?
  - How does it work?
- **(S)** What is data replication strategy?
  - How would you design it?
- **(S)** What is disaster recovery?
  - How would you test it?
- **(S)** What are regulatory constraints?
  - How do they affect design?
- **(S)** A workload requires 99.99% availability but its database is single-region.
  - Which failure modes and costs must be addressed?
- **(L)** How would you design multi-region continuity?
- **(A)** How would you govern continuity across an enterprise?

---

## 52. Security Architecture

- **(S)** What is identity?
  - What is a trust boundary?
- **(S)** What is central policy?
  - What is local enforcement?
- **(S)** What is tenant isolation?
  - How would you implement it?
- **(S)** What is secret management?
  - What is key management?
- **(S)** What is audit?
  - What is incident containment?
- **(S)** Security wants centralized controls while teams need autonomy.
  - Which boundaries provide both?
- **(L)** How would you design security architecture?
- **(A)** How would you govern security architecture across an enterprise?

---

## 53. Platform Architecture

- **(S)** What are compute standards?
  - What are orchestration standards?
- **(S)** What is an observability platform?
  - How would you design it?
- **(S)** What is deployment automation?
  - How would you implement it?
- **(S)** What is a configuration and secrets platform?
  - How would you design it?
- **(S)** What are self-service developer workflows?
  - How would you implement them?
- **(S)** A proposed shared platform could reduce duplication but become a central bottleneck.
  - How would you design ownership and self-service boundaries?
- **(L)** How would you design platform architecture?
- **(A)** How would you govern platform architecture across an enterprise?

---

## 54. Modernization Planning

- **(S)** What is current-state dependency mapping?
  - How would you perform it?
- **(S)** What is incremental extraction?
  - What is coexistence?
- **(S)** What is data migration?
  - How would you perform it?
- **(S)** What is a rollback strategy?
  - How would you design it?
- **(S)** What is risk-based sequencing?
  - How would you implement it?
- **(S)** You must modernize a system while features continue shipping weekly.
  - How would you sequence architecture, data, deployment, and rollback changes?
- **(L)** How would you plan a modernization?
- **(A)** How would you govern modernization across an enterprise?

---

## 55. Architecture Governance

- **(S)** What is an architecture decision record?
  - How would you use one?
- **(S)** What are SLO guardrails?
  - What are security guardrails?
  - What are cost guardrails?
- **(S)** What is technology lifecycle management?
  - How would you implement it?
- **(S)** What is a build-versus-buy decision?
  - How would you make it?
- **(S)** How do you measure architecture outcomes?
- **(S)** A central team approves every architecture change.
  - How would you move to guardrails?
- **(L)** How would you design architecture governance?
- **(A)** How would you govern architecture across an enterprise?

---

## 56. Scenario-Based Questions — Requirements & Design Decisions

**S1. No Traffic Estimates**
You are asked to design a new system with no traffic estimates.
- Which questions and assumptions would you establish before drawing components?
- What would you do first?

**S2. Sub-100ms Reads and Consistent Global Writes**
A product requires both sub-100 ms reads and immediately consistent global writes.
- How would you expose and resolve the trade-off?
- What would you recommend?

**S3. Over-Engineered Small Team**
A small team expects moderate traffic but proposes microservices, Kafka, and multiple databases.
- What architecture would you recommend and why?
- What would you change?

**S4. Feed Generation on Write or Read**
A feed can be generated on write or on read.
- How would celebrity accounts, freshness, storage, and read latency affect the choice?
- What would you recommend?

**S5. File Sharing with Large Uploads**
A file-sharing system needs large uploads, resumability, and global downloads.
- How would you separate metadata, object storage, and transfer paths?
- What would you design?

**S6. Reporting Query Across Services**
A reporting query joins data owned by several services.
- Would you use runtime fan-out, replication, CDC, or an analytical store?
- What would you recommend?

**S7. Retryable Write API**
A write API may be retried by clients, proxies, and workers.
- How would you design idempotency and response recovery?
- What would you implement?

**S8. Audit History and Deletion Requests**
A system must retain audit history for seven years while supporting deletion requests.
- How would you reconcile the requirements?
- What would you recommend?

---

## 57. Scenario-Based Questions — Debugging & Production Failures

**S9. P99 Latency Triples**
P99 latency triples while average latency remains stable.
- Which queues, dependencies, resource pools, and traces would you inspect?
- What would you fix?

**S10. Low CPU But No Throughput Increase**
CPU is low, but request throughput stops increasing as instances are added.
- How would you find the actual bottleneck?
- What would you change?

**S11. Stale Read Replica**
A database read replica returns stale data immediately after a successful write.
- How would you meet read-after-write expectations?
- What would you fix?

**S12. Cache Hit Rate Falls**
Cache hit rate suddenly falls and the database becomes overloaded.
- How would you stabilize the system and find the cause?
- What would you change?

**S13. Retry Storm**
A retry policy turns a brief dependency outage into a system-wide failure.
- How would you redesign timeout and retry budgets?
- What would you change?

**S14. Health Check Passes But Connection Pool Exhausted**
A service passes health checks but cannot complete requests because its connection pool is exhausted.
- What should health checks and telemetry expose?
- What would you fix?

**S15. Messages Accumulate**
Messages accumulate even though consumers are running.
- How would you inspect partition balance, poison messages, downstream latency, and acknowledgements?
- What would you change?

**S16. Failover Loses Recent Writes**
An active-passive regional failover succeeds, but recent writes are missing.
- How would you analyze RPO, replication lag, and promotion rules?
- What would you change?

**S17. Canary Fails in Mixed Version**
A canary deployment works alone but fails when old and new versions communicate.
- Which contract and schema assumptions would you examine?
- What would you fix?

**S18. Memory Grows for Days**
Memory grows slowly for days and resets after deployment.
- How would you distinguish leaks, caches, queues, and expected retention?
- What would you investigate?

---

## 58. Scenario-Based Questions — Performance, Scalability & Data

**S19. Hot Tenant Overloads a Shard**
One customer generates most traffic and overloads a single shard.
- How would you handle the hot tenant without harming isolation?
- What would you change?

**S20. Rate Limiter Burst**
A distributed rate limiter allows bursts above the global limit.
- Which accuracy, availability, and latency trade-offs would you consider?
- What would you change?

**S21. URL Shortener ID Generation**
A URL-shortening service must generate compact unique keys at high throughput.
- Which ID strategies would you compare?
- What would you recommend?

**S22. Chat with Millions of Connections**
A chat system must support millions of persistent connections.
- How would you partition connections, route messages, and handle reconnects?
- What would you design?

**S23. Notification Platform Provider Limits**
A notification platform sends email, SMS, and push with different provider limits.
- How would you design queues, retries, prioritization, and deduplication?
- What would you implement?

**S24. Write-Heavy System Outgrows Database**
A write-heavy system outgrows one database.
- How would you choose a partition key and migrate without downtime?
- What would you change?

**S25. Global Cache Serves Stale Authorization**
A global cache improves latency but serves stale authorization data.
- Which data should not be cached, and how would you control staleness?
- What would you change?

**S26. Search Autocomplete Freshness**
A search autocomplete service needs low latency and frequent updates.
- How would you balance index freshness, memory, and ranking quality?
- What would you design?

---

## 59. Scenario-Based Questions — Failure, Security & Abuse

**S27. Order Committed But Event Lost**
A payment workflow commits an order but fails before publishing its event.
- How would you make the state transition recoverable?
- What would you implement?

**S28. Duplicate Financial Side Effects**
A broker redelivers messages and duplicate financial side effects occur.
- How would you make consumers idempotent?
- What would you implement?

**S29. Attacker Below Per-IP Limit**
An attacker creates many expensive requests while staying below a simple per-IP limit.
- How would you design layered abuse controls?
- What would you implement?

**S30. Tenant Information Leakage**
A tenant can infer another tenant's identifiers and timing information.
- How would you strengthen isolation and prevent information leakage?
- What would you change?

**S31. Signing Key Compromised**
A signing key is compromised.
- How would rotation, revocation, token lifetime, and incident response work?
- What would you do?

**S32. Public Upload Service Used for Malware**
A public upload service is used to distribute malware.
- Which validation, scanning, isolation, and delivery controls are required?
- What would you implement?

---

## 60. Scenario-Based Questions — Senior & Architect Decisions

**S33. Extracting from a Monolith**
A successful monolith now has independent team and scaling bottlenecks.
- How would you decide what to extract first?
- What would you recommend?

**S34. Coordinated Deployment Across Dozens of Services**
A system spans dozens of services, but every release requires coordinated deployment.
- How would you reduce contract and data coupling?
- What would you change?

**S35. Active-Active Multi-Region Justification**
The business requests active-active multi-region operation.
- What requirements would justify its consistency, cost, and operational complexity?
- What would you recommend?

**S36. Vendor Dependency Without SLA**
A critical vendor dependency has no reliable SLA.
- How would you isolate it and design degraded operation?
- What would you recommend?

**S37. Cost Doubles Every Six Months**
Infrastructure cost doubles every six months while traffic grows slowly.
- How would you locate architectural cost drivers?
- What would you change?

**S38. Teams Use Different Databases and Messaging**
Teams use different databases and messaging systems for similar workloads.
- Where would you standardize without blocking legitimate needs?
- What would you recommend?

**S39. Shared Platform Becomes a Bottleneck**
A proposed shared platform could reduce duplication but become a central bottleneck.
- How would you design ownership and self-service boundaries?
- What would you recommend?

**S40. Modernize While Shipping Weekly**
You must modernize a system while features continue shipping weekly.
- How would you sequence architecture, data, deployment, and rollback changes?
- What would you do?

---

## 61. Code Reading & Debugging

Read each snippet. What is wrong, and how would you fix it?

**(S)** New `HttpClient` per request
```csharp
public async Task<Data> GetDataAsync()
{
    using var client = new HttpClient();
    return await client.GetFromJsonAsync<Data>(url);
}
```

**(S)** No timeout
```csharp
var response = await _httpClient.GetAsync(url);
```

**(S)** No retry policy
```csharp
var response = await _httpClient.GetAsync(url);
response.EnsureSuccessStatusCode();
```

**(S)** No cancellation token
```csharp
public async Task<Data> GetDataAsync()
{
    return await _httpClient.GetFromJsonAsync<Data>(url);
}
```

**(S)** No idempotency
```csharp
public async Task ProcessPaymentAsync(Payment payment)
{
    await _db.SaveAsync(payment);
    await _queue.EnqueueAsync(new PaymentEvent(payment.Id));
}
```

**(S)** No distributed tracing
```csharp
_logger.LogInformation("Processing order");
// No correlation ID
```

**(S)** No health check
```csharp
app.MapGet("/", () => "Hello");
// No /health endpoint
```

**(S)** No rate limiting
```csharp
app.MapPost("/api/orders", (Order order) => { });
```

**(S)** No connection pooling
```csharp
public SqlConnection GetConnection()
{
    return new SqlConnection(connectionString);
}
```

**(S)** No cache
```csharp
public async Task<Product> GetProductAsync(int id)
{
    return await _db.Products.FindAsync(id);
}
```

**(S)** No pagination
```csharp
public async Task<List<Order>> GetOrdersAsync()
{
    return await _db.Orders.ToListAsync();
}
```

**(S)** No retry with backoff
```csharp
for (int i = 0; i < 3; i++)
{
    try { return await _client.CallAsync(); }
    catch { }
}
```

**(S)** No circuit breaker
```csharp
public async Task CallAsync()
{
    await _httpClient.GetAsync(url);
}
```

**(S)** No bulkhead isolation
```csharp
public async Task CallExternalAsync()
{
    await _httpClient.GetAsync(externalUrl);
}
```

**(S)** No load shedding
```csharp
app.MapPost("/api/orders", async (Order order) =>
{
    await _processor.ProcessAsync(order);
});
```

**(S)** No graceful degradation
```csharp
public async Task<Data> GetDataAsync()
{
    return await _externalService.GetAsync();
}
```

**(S)** No structured logging
```csharp
Console.WriteLine("Order processed");
```

**(S)** No correlation ID
```csharp
public async Task<Order> GetOrderAsync(int id)
{
    return await _db.Orders.FindAsync(id);
}
```

**(S)** No input validation
```csharp
app.MapPost("/api/orders", (Order order) =>
{
    _db.Orders.Add(order);
    _db.SaveChanges();
});
```

**(S)** No authorization
```csharp
app.MapGet("/api/orders/{id}", (int id) =>
{
    return _db.Orders.Find(id);
});
```

**(S)** Secret in code
```csharp
var connectionString = "Server=...;Password=secret123;";
```

**(S)** No optimistic concurrency
```csharp
var order = await _db.Orders.FindAsync(id);
order.Status = "Shipped";
await _db.SaveChangesAsync();
```

**(S)** No idempotency key
```csharp
app.MapPost("/api/payments", (Payment payment) =>
{
    _db.Payments.Add(payment);
    _db.SaveChanges();
});
```

**(S)** No backpressure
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

**(S)** No timeout budget
```csharp
var result = await _service.CallAsync();
```

---

## 62. Real-World Scenario Scripts

**S41. The P99 Latency Spike**
P99 latency triples while average latency remains stable.
- How would you investigate?
- What would you fix?
- How would you prevent recurrence?

**S42. The Low CPU Bottleneck**
CPU is low, but throughput stops increasing as instances are added.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S43. The Stale Read**
A read replica returns stale data after a write.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S44. The Cache Miss Storm**
Cache hit rate falls and the database overloads.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S45. The Retry Storm**
A retry policy turns a brief outage into a system-wide failure.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S46. The Health Check Blind Spot**
A service passes health checks but cannot complete requests.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S47. The Message Backlog**
Messages accumulate even though consumers are running.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S48. The Failover Data Loss**
An active-passive failover succeeds but recent writes are missing.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S49. The Canary Contract Failure**
A canary works alone but fails when old and new versions communicate.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S50. The Memory Leak**
Memory grows for days and resets after deployment.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S51. The Hot Tenant**
One customer overloads a single shard.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S52. The Rate Limiter Burst**
A distributed rate limiter allows bursts above the global limit.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S53. The Duplicate Payment**
A broker redelivers messages and duplicate payments occur.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S54. The Lost Event**
A payment workflow commits an order but fails before publishing its event.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S55. The Abuse Below Threshold**
An attacker creates expensive requests below per-IP limits.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S56. The Tenant Leak**
A tenant can infer another tenant's data.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S57. The Compromised Signing Key**
A signing key is compromised.
- How would you respond?
- What would you fix?
- How would you prevent recurrence?

**S58. The Malware Upload**
A public upload service is used to distribute malware.
- How would you respond?
- What would you fix?
- How would you prevent recurrence?

**S59. The Monolith Extraction**
A successful monolith has scaling bottlenecks.
- How would you decide what to extract first?
- What would you do?
- How would you measure success?

**S60. The Multi-Region Decision**
The business requests active-active multi-region.
- How would you evaluate?
- What would you recommend?
- What would you consider?

**S61. The Vendor Dependency**
A critical vendor has no reliable SLA.
- How would you evaluate?
- What would you recommend?
- What would you consider?

**S62. The Cost Growth**
Infrastructure cost doubles every six months.
- How would you diagnose?
- What would you fix?
- How would you prevent recurrence?

**S63. The Standardization Decision**
Teams use different databases and messaging systems.
- How would you evaluate?
- What would you recommend?
- What would you consider?

**S64. The Shared Platform Bottleneck**
A shared platform could reduce duplication but become a bottleneck.
- How would you evaluate?
- What would you recommend?
- What would you consider?

**S65. The Modernization While Shipping**
You must modernize while shipping weekly.
- How would you plan?
- What would you do first?
- How would you measure success?