# Domain-Driven Design (DDD)

## 1. Prerequisites

- Object-oriented programming and SOLID principles
- Encapsulation, composition, and dependency inversion
- C# classes, interfaces, records, and value equality
- Dependency injection and layered application structure
- Relational database and transaction fundamentals
  - Atomicity and consistency
  - Isolation and concurrency conflicts
- Basic API and asynchronous messaging concepts
- Unit and integration testing fundamentals

## 2. Beginner

- Purpose and scope of Domain-Driven Design
  - Managing complex business domains
  - Aligning software models with business language
  - When DDD adds value
  - When CRUD is sufficient
- Domain knowledge
  - Domain
  - Subdomains
  - Core, supporting, and generic subdomains
  - Business rules and invariants
- Ubiquitous Language
  - Shared language between domain experts and developers
  - Language reflected in code and tests
  - Resolving ambiguous or conflicting terms
- Domain model
  - Behavior and rules, not only data
  - Valid state and controlled state transitions
  - Model evolution as understanding improves
- Bounded Context
  - Explicit model boundary
  - One term having different meanings in different contexts
  - Ownership of model and data
- Entity
  - Identity and lifecycle
  - Equality by identity
  - Behavior and invariant protection
- Value Object
  - Equality by value
  - Immutability
  - Validation at creation
  - Replacing primitive obsession
- Aggregate and Aggregate Root
  - Consistency boundary
  - Entry point for state changes
  - Invariants enforced inside the aggregate
  - Referencing other aggregates by identity
- Domain Service
  - Domain behavior that does not naturally belong to one entity or value object
- Repository
  - Collection-like access to aggregate roots
  - Persistence abstraction for domain use cases
- Domain Event
  - Meaningful fact that occurred in the domain
  - Past-tense domain language
- Application, domain, and infrastructure responsibilities

## 3. Intermediate

- Strategic design
  - Problem space versus solution space
  - Subdomain versus bounded context
  - Discovering boundaries through language and business capability
  - Context maps
  - Upstream and downstream relationships
  - Anti-Corruption Layer
  - Shared Kernel trade-offs
  - Published Language and Open Host Service
- Entity design
  - Stable identity
  - Encapsulated state changes
  - Factory methods and valid construction
  - Lifecycle transitions
- Value Object design in C#
  - Records versus custom classes or structs
  - Structural equality
  - Immutability and defensive copying
  - Value-object validation
- Aggregate design
  - Choosing the aggregate root
  - Transactional invariants
  - Small aggregate boundaries
  - Avoiding direct modification of child entities
  - Cross-aggregate references by ID
- Domain behavior
  - Rich domain model versus anemic domain model
  - Domain Service versus Entity behavior
  - Domain Service versus Application Service
  - Policies and specifications for reusable business rules
- Application layer
  - Use-case orchestration
  - Loading and saving aggregates
  - Transaction boundaries
  - Calling external systems through abstractions
  - Keeping business decisions in the domain model
- Repository and Unit of Work
  - Repository per aggregate root
  - Specific versus generic repositories
  - Query needs outside aggregate repositories
  - Unit of Work responsibility
- Domain Events and Integration Events
  - In-process domain events
  - Cross-boundary integration events
  - Domain event versus integration event
  - Side effects outside aggregates
- Persistence with EF Core
  - Persistence ignorance as a practical goal
  - Mapping private fields and constructors
  - Owned or complex types for value objects
  - Aggregate mapping and navigation control
  - `DbContext` as Unit of Work
  - Repository abstraction trade-offs with EF Core
- Testing domain models
  - Invariant and behavior tests
  - Value-object equality tests
  - Aggregate tests without infrastructure
  - Application tests with persistence boundaries

## 4. Advanced

- Aggregate boundary trade-offs
  - Invariants versus transaction size
  - Consistency versus availability
  - Contention and hot aggregates
  - Large aggregate loading costs
  - Splitting aggregates safely
- Consistency across aggregates
  - Eventual consistency
  - Optimistic concurrency
  - Version tokens and conflict handling
  - Compensating business actions
- Reliable event publication
  - Event dispatch before versus after persistence
  - Database commit and message publication failure window
  - Transactional Outbox
  - Inbox and deduplication
  - Idempotent message consumers
- Long-running business processes
  - Process Managers and Sagas
  - Workflow state
  - Timeouts and compensation
  - Business failure versus technical failure
- CQRS
  - Separate command and query models
  - Read models outside aggregate repositories
  - When CQRS is useful
  - Operational and consistency costs
  - DDD without CQRS
- Event Sourcing
  - Events as the source of state
  - Aggregate rehydration
  - Snapshots
  - Event schema evolution
  - Auditability and temporal queries
  - When event sourcing is unjustified
  - Event sourcing versus domain events
- Bounded-context integration
  - Synchronous APIs versus asynchronous events
  - Translation at context boundaries
  - Contract ownership and versioning
  - Avoiding shared domain models
  - Handling partial failure
- Performance and persistence
  - N+1 queries and accidental graph loading
  - Command-side versus query-side optimization
  - Projection-based reads
  - EF Core tracking and transaction scope
  - Avoiding chatty aggregate persistence
- Domain model troubleshooting
  - Invariants enforced only in controllers
  - Public setters and persistence leakage
  - God aggregates
  - Generic repository limitations
  - Domain Events used as hidden control flow
  - Excessive abstraction around simple rules
- Security-relevant domain rules
  - Authorization policy versus business invariant
  - Tenant ownership as a domain boundary
  - Preventing state changes outside aggregate rules

## 5. Expert / Senior

- Collaborative domain discovery
  - Domain expert collaboration
  - Event Storming
  - Commands, events, policies, and hotspots
  - Modeling uncertainty explicitly
- Boundary design
  - Language, ownership, change cadence, and consistency needs
  - Business capability boundaries
  - Avoiding boundaries based only on tables or technical layers
  - Evolving bounded contexts as the domain changes
- Core-domain strategy
  - Identifying differentiating business capability
  - Concentrating design effort on the core domain
  - Buying or simplifying generic subdomains
- Distributed business invariants
  - Deciding which invariants require immediate consistency
  - Redesigning impossible cross-service transactions
  - Reservation, confirmation, and compensation models
- Integration contract evolution
  - Backward-compatible APIs and events
  - Tolerant consumers
  - Event versioning
  - Replay and migration implications
- Legacy modernization
  - Identifying implicit domain boundaries
  - Characterization tests
  - Anti-Corruption Layers around legacy models
  - Incremental extraction into modules
  - Strangler migration
- Domain model quality
  - Model usefulness over pattern compliance
  - Behavior-rich models without artificial complexity
  - Recognizing accidental complexity
  - Choosing transaction scripts for simple use cases
- Testing strategy
  - Domain behavior tests
  - Application and persistence integration tests
  - Contract tests between contexts
  - Message idempotency and failure-path tests
- Production operability
  - Correlation and causation across domain events
  - Observability for long-running processes
  - Safe retries and poison-message handling
  - Diagnosing concurrency conflicts

## 6. Senior / Architect

- Strategic architecture
  - Enterprise context map
  - Bounded-context ownership by teams
  - Conway's Law and communication boundaries
  - Governance of shared language and contracts
- Deployment-boundary decisions
  - Bounded context versus deployable service
  - Modular monolith versus microservices
  - Independent deployment versus operational cost
  - Avoiding distributed monoliths
- Data ownership
  - Database ownership per bounded context
  - Cross-context reporting
  - Data duplication and eventual consistency
  - Avoiding cross-service table access
- Integration architecture
  - API, event, and batch integration choices
  - Anti-Corruption Layers at external boundaries
  - Message ordering, duplication, and delivery guarantees
  - Contract schemas and compatibility governance
- Consistency architecture
  - Local ACID transactions
  - Outbox and idempotent consumers
  - Sagas and compensation
  - Business acceptance of eventual consistency
- DDD with .NET architecture
  - ASP.NET Core endpoints and application use cases
  - Domain model independent of web and persistence frameworks
  - EF Core aggregate persistence
  - Background workers and message handlers
  - Vertical Slice Architecture with domain boundaries
- Security and tenancy boundaries
  - Authentication outside the domain model
  - Authorization at application and domain boundaries
  - Tenant data ownership and isolation
  - Auditable domain decisions
- Evolution and governance
  - Architecture decision records
  - Boundary and dependency tests
  - Contract testing in CI
  - Incremental modernization roadmap
  - Measuring whether DDD reduces change cost

## 7. Scenario-Based Interview Questions

### Modeling and Design Decisions

- An `Order` contains lines, discounts, payment status, shipment state, and customer details. Which concepts belong in the aggregate, and which should be separate?
- Sales and Support use the word `Customer` differently. Should they share one model, and how would you define the boundary?
- A `Money` type is represented by decimal values throughout the codebase. How would you model currency, rounding, equality, and validation?
- A business rule requires data from an external credit service before an order can be approved. Where should the rule and external call live?
- A domain service contains most business logic while entities expose only getters and setters. How would you decide whether the model is anemic?
- A team creates one aggregate per database table. What questions would you ask to find the real consistency boundaries?
- A simple administration screen uses aggregates, repositories, factories, specifications, and domain events. What would you remove?
- A rule spans two candidate aggregate roots. Would you merge them, use eventual consistency, or redesign the invariant?

### Debugging and Production Failures

- Two users update the same aggregate and one silently overwrites the other. How would you detect and handle the conflict?
- The database transaction commits, but the integration event is never published. How would you close the failure window?
- A message broker redelivers a payment event and the customer is charged twice. How would you make processing safe?
- An event handler fails after completing one of several side effects. How would you design retries and compensation?
- Loading one aggregate produces hundreds of SQL queries. How would you diagnose its boundary and EF Core mapping?
- A domain event handler changes another aggregate inside the original transaction and creates deadlocks. What would you reconsider?
- EF Core materializes an entity in a state its public API would never allow. How would you protect invariants without preventing persistence?
- A repository returns partially initialized aggregates for performance. What correctness risks does this create, and what alternatives would you consider?
- A long-running saga remains stuck after one service becomes unavailable. What state, timeout, retry, and recovery information is required?

### Integration, Performance, and Scalability

- Inventory becomes a highly contended aggregate during a flash sale. How would you reduce contention without allowing overselling?
- A large aggregate takes seconds to load for every command. How would you decide whether to split it or optimize persistence?
- A reporting screen joins data from five bounded contexts. Should it call every service synchronously, share a database, or build a read model?
- Two services share the same domain assembly to avoid duplication. What coupling and deployment problems can result?
- One request makes synchronous calls through six bounded contexts. How would you redesign the interaction and failure handling?
- An integration event schema must change while old consumers remain deployed. How would you evolve the contract?
- An outbox table grows quickly and publishing falls behind. How would you investigate throughput, ordering, retention, and retries?
- A process requires immediate consistency across geographically distributed services. How would you challenge or reshape the requirement?

### Senior and Architect Decisions

- A company wants one microservice per bounded context. What evidence would you require before making each context independently deployable?
- A legacy monolith has one shared database and unclear domain boundaries. What migration sequence would you choose?
- Multiple teams modify a shared `Customer` library and block one another. How would you use context mapping and ownership to reduce coupling?
- A vendor model leaks into the core domain and changes frequently. Where would you place translation and compatibility logic?
- A core workflow needs complete audit history. How would you choose among audit records, domain events, and event sourcing?
- A business requests zero duplicate processing, zero lost events, and immediate global consistency. How would you explain and design for the real guarantees available?
- A bounded context has only straightforward CRUD behavior. Would you use a rich domain model there?
- Teams use DDD terminology but still organize code by controllers, services, and repositories across the entire system. What would you change first?
- Authorization rules differ by bounded context and include business state. Which checks belong at the edge, application layer, and domain model?

## 8. Common Interview Questions

### Fundamentals

- What is Domain-Driven Design, and when is it useful?
- When is DDD unnecessary?
- What is Ubiquitous Language?
- What is a domain model?
- What are core, supporting, and generic subdomains?
- What is a Bounded Context?
- What is the difference between a subdomain and a Bounded Context?
- What is an Entity?
- What is a Value Object?
- How do Entity and Value Object equality differ?
- What is an Aggregate, and what is an Aggregate Root?
- What is a domain invariant?
- What is a Repository?
- What is a Domain Service?
- What is a Domain Event?

### Tactical Design and .NET

- How do you choose an aggregate boundary?
- Why should aggregates usually reference other aggregates by ID?
- Why should repositories normally operate on aggregate roots?
- What is the difference between a Domain Service and an Application Service?
- What is the difference between a Domain Event and an Integration Event?
- How do you enforce valid construction and state transitions in C#?
- When would you use a C# record for a Value Object?
- How do you map encapsulated aggregates with EF Core?
- Is a repository abstraction always necessary when using EF Core?
- How does `DbContext` relate to Repository and Unit of Work patterns?
- What is an anemic domain model, and is it always wrong?
- How do you test aggregate invariants?

### Architecture and Trade-offs

- Is DDD an architecture?
- How does DDD relate to Clean Architecture or Hexagonal Architecture?
- Does each Bounded Context need to be a microservice?
- What is a Context Map?
- What problem does an Anti-Corruption Layer solve?
- When is a Shared Kernel appropriate, and what risks does it introduce?
- How should bounded contexts communicate?
- How do you maintain consistency across aggregates?
- What is eventual consistency, and when is it acceptable?
- What problem does the transactional Outbox solve?
- How do idempotent consumers handle duplicate messages?
- What is the role of a Saga or Process Manager?
- How do CQRS and DDD relate?
- How do Event Sourcing and DDD relate?
- What is the difference between Domain Events and Event Sourcing?
- What are the main costs and risks of applying DDD?

### Senior-Level Questions

- How do you discover effective bounded contexts?
- How do business capability, language, team ownership, and data ownership influence boundaries?
- How do you identify and invest in the core domain?
- How would you split an oversized aggregate?
- How would you handle a business invariant that spans services?
- How do you evolve API and event contracts between bounded contexts?
- How would you introduce DDD into a legacy system incrementally?
- How do you prevent a distributed monolith?
- How do you balance domain purity with EF Core and framework constraints?
- How do you determine whether a DDD model is improving the system?
