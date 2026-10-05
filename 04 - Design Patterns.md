# Design Patterns

## 1. Prerequisites

- Object-oriented programming
  - Encapsulation, abstraction, inheritance, and polymorphism
- Interfaces, abstract classes, delegates, and generics in C#
- SOLID principles
- Composition over inheritance
- Cohesion and coupling
- Dependency injection fundamentals
- Unit-testing and refactoring basics
- Basic UML class and sequence diagrams

## 2. Beginner

- Design-pattern fundamentals
  - Reusable design concept versus reusable code
  - Intent, problem, context, forces, and consequences
  - Pattern versus algorithm
  - Pattern versus framework or library
  - Pattern versus architecture
  - Patterns as vocabulary, not mandatory templates
- Pattern categories
  - Creational
  - Structural
  - Behavioral
- Pattern-selection mindset
  - Start from the problem and change pressure
  - Prefer the simplest sufficient design
  - Understand costs and alternatives
  - Avoid speculative abstraction
- Strategy
  - Interchangeable behavior
  - Composition instead of conditional selection
  - Runtime versus configuration-time selection
  - C# interface versus delegate implementation
- Factory
  - Centralized object creation
  - Hiding construction details
  - Simple Factory versus Factory Method
  - Factory versus direct construction
- Adapter
  - Translating an incompatible interface
  - Wrapping external or legacy APIs
  - Object adapters through composition
- Decorator
  - Adding behavior without changing the wrapped type
  - Multiple composable behaviors
  - Decorator order
  - Logging, caching, validation, and resilience examples
- Observer
  - Publisher-subscriber relationships
  - C# events and delegates
  - Subscription lifetime
  - Observer versus message broker
- Singleton
  - One instance and global access
  - Thread-safe initialization
  - Singleton pattern versus singleton DI lifetime
  - Global-state and testability risks
- Recognizing common pattern smells
  - Growing conditional logic
  - Construction scattered across callers
  - Tight coupling to external APIs
  - Cross-cutting code duplicated across services
  - Overuse of inheritance

## 3. Intermediate

- Creational patterns
  - Factory Method
    - Subclass- or implementation-controlled creation
    - Factory Method versus Simple Factory
  - Abstract Factory
    - Creating compatible families of objects
    - Product-family consistency
    - Abstract Factory versus Factory Method
  - Builder
    - Stepwise construction
    - Complex optional configuration
    - Validation before object creation
    - Builder versus object initializer
  - Singleton implementation choices
    - Static initialization
    - `Lazy<T>`
    - DI container ownership
- Structural patterns
  - Facade
    - Simplified entry point to a subsystem
    - Facade without hiding necessary capabilities
  - Proxy
    - Access control, lazy loading, remote access, or caching
    - Proxy versus Decorator
  - Composite
    - Uniform treatment of individual and grouped objects
    - Tree structures
    - Leaf and composite invariants
  - Adapter, Facade, and Decorator comparison
- Behavioral patterns
  - State
    - Behavior based on explicit state
    - Valid state transitions
    - State versus Strategy
  - Command
    - Request represented as an object
    - Queuing, retrying, logging, and undo
    - Delegates as lightweight commands
  - Chain of Responsibility
    - Ordered processing pipeline
    - Short-circuiting
    - Error and result propagation
  - Template Method
    - Fixed algorithm with overridable steps
    - Template Method versus Strategy
  - Mediator
    - Coordinating interactions without direct peer coupling
    - Mediator versus direct collaboration
  - Iterator
    - Traversal separated from collection representation
    - `IEnumerable<T>`, `IEnumerator<T>`, and `yield return`
- Idiomatic C# implementations
  - Delegates and lambdas for Strategy and Command
  - Events for Observer
  - `IEnumerable<T>` for Iterator
  - Generic decorators
  - Records for immutable commands and events
  - Pattern matching as an alternative to polymorphism
- .NET framework examples
  - ASP.NET Core middleware as Chain of Responsibility
  - HTTP delegating handlers as Decorators
  - Dependency injection as composition infrastructure
  - `ILogger` providers as Strategy-like implementations
  - Streams as Decorators
- Pattern comparisons
  - Strategy versus State
  - Decorator versus Proxy
  - Adapter versus Facade
  - Template Method versus Strategy
  - Factory Method versus Abstract Factory
  - Builder versus Factory
  - Observer versus publish-subscribe
  - Dependency injection versus Service Locator
- Testing patterned designs
  - Testing behavior through public contracts
  - Replacing collaborators at boundaries
  - Testing decorator order
  - Testing state transitions
  - Avoiding tests tied to pattern structure

## 4. Advanced

- Pattern composition
  - Factory selecting Strategies
  - Decorators around Strategies or repositories
  - Commands processed through a Chain
  - State transitions producing domain events
  - Facades over multiple adapters
- Dependency-injection integration
  - Composition root
  - Open-generic decorators
  - Multiple implementations
  - Factories and keyed selection
  - Avoiding container leakage
  - Captive dependencies and lifetime mismatches
- Async and concurrent pattern design
  - Async Strategy and Command contracts
  - Cancellation propagation
  - Bounded command processing
  - Thread-safe Observer implementations
  - Async initialization alternatives to Singleton
  - Avoiding locks across awaited work
- Lifecycle and ownership
  - Disposal through decorators and proxies
  - Event unsubscription
  - Factory ownership of created resources
  - Shared versus per-operation instances
  - Object-pool ownership
- Pattern correctness issues
  - Decorators changing observable contract behavior
  - Proxies hiding latency or failure
  - State objects allowing invalid transitions
  - Chains silently swallowing requests
  - Observer reentrancy and handler failures
  - Builders producing invalid partial objects
- Performance implications
  - Indirection and virtual or interface dispatch
  - Allocation from command and decorator objects
  - Reflection-based factory activation
  - Observer fan-out cost
  - Deep middleware or handler pipelines
  - Measuring before removing abstractions
- Security implications
  - Authorization decorators and proxies
  - Avoiding security checks only in clients
  - Validating untrusted commands
  - Preventing unsafe factory type activation
  - Sensitive data in Command or Observer payloads
- Refactoring to patterns
  - Replace Conditional with Polymorphism
  - Replace Constructor with Factory
  - Replace Inheritance with Delegation
  - Introduce Decorator for cross-cutting behavior
  - Introduce Adapter at external boundaries
  - Incremental refactoring with characterization tests
- Refactoring away from patterns
  - Replacing one-implementation interfaces
  - Collapsing pass-through layers
  - Replacing class hierarchies with functions or data
  - Removing premature extension points
- Common anti-patterns
  - Service Locator
  - God Object
  - Singleton as global mutable state
  - Abstractions with no meaningful contract
  - Applying a pattern to every class
  - Excessive Mediator indirection
  - Generic Repository without a useful contract

## 5. Expert / Senior

- Pattern selection by change pressure
  - Stable versus volatile behavior
  - Runtime versus compile-time variation
  - Extension needs versus current simplicity
  - Team comprehension and maintenance cost
- Framework and library extension design
  - Stable extension points
  - Plugin contracts
  - Factories and composition
  - Backward compatibility
  - Default behavior and optional customization
- Enterprise application patterns
  - Repository
  - Unit of Work
  - Specification
  - Identity Map and Change Tracking
  - Data Mapper
  - When an ORM already implements the pattern
- Messaging patterns
  - Command versus Event
  - Competing Consumers
  - Idempotent Consumer
  - Transactional Outbox
  - Inbox and deduplication
  - Process Manager or Saga
- Resilience patterns
  - Retry
  - Timeout
  - Circuit Breaker
  - Bulkhead
  - Rate limiting
  - Fallback and graceful degradation
  - Safe composition and ordering
- Visitor and pattern-matching trade-offs
  - Stable object structure with changing operations
  - Double dispatch
  - Visitor versus switch expressions
  - Extending types versus extending operations
- Pattern impact on operability
  - Traceability through decorators, mediators, and message handlers
  - Correlation across command pipelines
  - Diagnosing hidden control flow
  - Exposing retry and fallback behavior
- Evolution of patterned systems
  - Adding variants without breaking contracts
  - Versioning commands and events
  - Migrating pattern implementations incrementally
  - Preserving behavior while simplifying structure
- Evaluating pattern value
  - Reduced change cost
  - Improved testability
  - Understandable collaboration
  - Runtime and operational overhead
  - Evidence before standardization

## 6. Senior / Architect

- Design patterns versus architectural patterns
  - Object-level collaboration versus system structure
  - Local patterns within architectural boundaries
  - Avoiding pattern-driven architecture
- Architectural pattern selection
  - Layered Architecture
  - Hexagonal or Ports and Adapters
  - Clean Architecture
  - Modular Monolith
  - Event-Driven Architecture
  - CQRS where separate models add value
- Boundary patterns
  - Facade for subsystem entry points
  - Adapter and Anti-Corruption Layer for external systems
  - Repository at persistence boundaries
  - API gateway and Backend for Frontend at system boundaries
- Distributed workflow patterns
  - Synchronous orchestration
  - Event choreography
  - Saga and compensation
  - Outbox and idempotency
  - Trade-offs in consistency and observability
- Cross-cutting platform patterns
  - Middleware and pipelines
  - Decorators
  - Policy-based authorization
  - Resilience handlers
  - Central standards without hidden global behavior
- Pattern governance
  - Shared vocabulary
  - Reference implementations
  - Decision records
  - Pattern usage based on context
  - Reviewing complexity and removal opportunities
- Legacy modernization
  - Finding accidental patterns and coupling
  - Adapters around legacy systems
  - Strangler migration
  - Incremental responsibility extraction
  - Replacing inheritance-heavy frameworks
- Organizational considerations
  - Team familiarity
  - Ownership of shared abstractions
  - Library versioning
  - Avoiding central-framework bottlenecks
- Architecture quality
  - Changeability
  - Reliability
  - Security
  - Performance
  - Operability
  - Simplicity

## 7. Scenario-Based Interview Questions

### Pattern Selection and Refactoring

- A payment service contains a growing `switch` for payment providers added every month. Which pattern would you choose, and where would selection and construction live?
- A tax calculation has three stable cases and no expected extension. Would Strategy improve the design or add unnecessary indirection?
- Logging, metrics, caching, retries, and authorization are duplicated across services. Which behaviors belong in decorators, middleware, or the services themselves?
- A third-party shipping SDK exposes types and operations that do not match the domain. How would an Adapter protect the application?
- A subsystem requires calls to six classes in a specific order. Would a Facade help, and what behavior should it own?
- A report object has many optional settings and invalid combinations. Would you use a Builder, factory method, or validated constructor?
- A document tree contains files and folders that clients should traverse uniformly. How would Composite model the structure and invariants?
- An order behaves differently in Draft, Paid, Shipped, and Cancelled states. When is State better than an enum with a switch?
- Validation rules must run in order and may stop processing. How would you design a Chain of Responsibility without hiding failures?
- Operations must be queued, retried, audited, and sometimes undone. How would Command support those requirements?
- A base class defines an algorithm with a few overridable steps, but subclasses are becoming fragile. Would Strategy be a better replacement for Template Method?
- Dozens of components communicate through one Mediator, making behavior difficult to follow. How would you decide which interactions should become direct?

### Debugging and Production Failures

- A decorator retries a non-idempotent payment command and creates duplicate charges. Which contracts and ordering decisions were missed?
- Authentication passes when an authorization decorator is registered outside a caching decorator, leaking cached data. How would you reason about decorator order?
- A singleton cache occasionally corrupts state under load. How would you separate lifetime choice from thread-safety requirements?
- Event subscribers are never garbage-collected because a long-lived publisher retains them. How would you diagnose and fix the Observer lifecycle?
- One Observer handler throws and prevents later handlers from running. How should failure isolation and execution order be defined?
- A Proxy makes a remote call appear local, and callers omit timeouts and cancellation. How would you make latency and failure visible in the contract?
- A Chain handler forgets to invoke the next handler, and requests disappear without errors. How would you improve pipeline diagnostics and tests?
- A factory uses reflection to instantiate arbitrary configured types and fails only after trimming. How would you redesign activation for safety and compatibility?
- A State object permits transitions that violate business rules. Where should transition validation and concurrency protection live?
- A decorator disposes an inner service it does not own. How would you define ownership across the chain?

### Performance and Scalability

- A request passes through dozens of decorators and mediator behaviors. How would you measure whether the abstraction pipeline is a real bottleneck?
- A command object is allocated for every item in a high-throughput stream. Would delegates, structs, batching, or pooling improve the design?
- An Observer publishes to thousands of slow subscribers synchronously. How would you redesign fan-out, backpressure, and failure isolation?
- A reflection-based abstract factory increases startup time. When would compiled factories or source generation be justified?
- A Proxy cache improves reads but returns stale security-sensitive data. Which operations should bypass caching, and how should invalidation work?
- A Composite recursively traverses a very deep tree and exhausts the stack. How would traversal strategy and Iterator design help?
- A resilience pipeline retries at several nested layers and creates a traffic storm. Where should timeout, retry, and circuit-breaker policies live?

### C# and .NET Implementation Decisions

- A strategy has one stateless method. Would you implement it as an interface, delegate, static function, or class?
- Several `IHandler<T>` implementations must be discovered and decorated through DI. How would you register them without using Service Locator?
- An ASP.NET Core middleware component needs scoped dependencies. How would conventional middleware and `IMiddleware` differ?
- A command handler starts background work that outlives its DI scope. How would you redesign task and resource ownership?
- An EF Core application adds a generic Repository and Unit of Work over `DbContext`. What value must those abstractions provide to justify themselves?
- C# pattern matching can replace a State or Visitor hierarchy. How would expected type and operation changes guide the choice?
- A Singleton is implemented manually even though the application uses DI. Which construction, disposal, testability, and lifetime concerns favor container ownership?
- A Decorator must preserve cancellation, exception, and disposal behavior. Which contract tests would you write?

### Senior and Architect Decisions

- A team proposes mandating CQRS, Mediator, Repository, and Unit of Work in every service. How would you challenge and scope the standard?
- A shared internal framework hides all dependency injection, messaging, retries, and logging behind conventions. How would you balance consistency with debuggability?
- A legacy system uses deep Template Method hierarchies. How would you migrate toward composition without a risky rewrite?
- A workflow spans payment, inventory, and shipping services. Would you use orchestration, choreography, or a Saga Process Manager?
- A bounded context must integrate with a frequently changing vendor model. Which boundary and translation patterns would isolate the change?
- An event-driven system loses traceability because behavior flows through many handlers. Which observability and ownership patterns would you add?
- Teams copy different versions of the same resilience patterns. What should become a shared platform capability, and what should remain service-specific?
- A pattern-rich codebase requires navigating 30 types for one use case. How would you identify and remove abstractions that no longer pay for themselves?

## 8. Common Interview Questions

### Fundamentals

- What is a design pattern?
- Why are design patterns useful?
- What are the drawbacks of design patterns?
- What are creational, structural, and behavioral patterns?
- How does a pattern differ from an algorithm, framework, and architecture?
- How do SOLID principles relate to design patterns?
- Why is composition often preferred over inheritance?
- When does a design pattern become over-engineering?
- How do you choose an appropriate pattern?
- Can multiple patterns solve the same problem?

### Creational Patterns

- What problem does Factory Method solve?
- How do Simple Factory, Factory Method, and Abstract Factory differ?
- When is Abstract Factory preferable to dependency injection alone?
- What problem does Builder solve?
- How does Builder differ from a constructor, object initializer, and Factory?
- What problem does Singleton solve?
- Why is Singleton often criticized?
- How do static initialization and `Lazy<T>` provide thread-safe singleton construction?
- How does a singleton DI lifetime differ from the Singleton pattern?
- Who should own disposal of objects created by a factory?

### Structural Patterns

- What problem does Adapter solve?
- How do Adapter and Facade differ?
- What problem does Decorator solve?
- How do Decorator and inheritance differ?
- How do Decorator and Proxy differ?
- What problem does Facade solve?
- What problem does Proxy solve?
- Which concerns can a Proxy hide dangerously?
- What problem does Composite solve?
- Where does .NET use the Decorator pattern?
- How does decorator ordering affect behavior?

### Behavioral Patterns

- What problem does Strategy solve?
- How do Strategy and State differ?
- How do Strategy and Template Method differ?
- When can a C# delegate replace a Strategy class?
- What problem does Observer solve?
- How do Observer and publish-subscribe differ?
- How do C# events implement Observer?
- What memory-leak risk exists with events?
- What problem does Command solve?
- When is a delegate sufficient instead of a Command object?
- What problem does Chain of Responsibility solve?
- How is ASP.NET Core middleware a Chain of Responsibility?
- What problem does Mediator solve?
- How can Mediator be overused?
- How does `IEnumerable<T>` implement Iterator concepts?
- When is Visitor preferable to pattern matching?

### Enterprise and Distributed Patterns

- What are Repository and Unit of Work intended to abstract?
- Does EF Core already implement Repository and Unit of Work concepts?
- When does a generic Repository reduce rather than add value?
- What is the Specification pattern?
- How do Retry, Timeout, Circuit Breaker, and Bulkhead differ?
- Why must retry behavior account for idempotency?
- How does CQRS relate to design patterns and architecture?

### C# and .NET Questions

- How do interfaces, delegates, and abstract classes affect pattern implementation?
- How does dependency injection support Strategy, Decorator, and Factory?
- Why is Service Locator considered an anti-pattern?
- How do open generics support decorators in .NET DI?
- How should async and cancellation behavior flow through decorators and handlers?
- How should disposal ownership work in a decorated chain?
- How do records help model commands and events?
- When is pattern matching simpler than polymorphism?
- How do trimming and Native AOT affect reflection-based factories and proxies?
- How would you test a pipeline of decorators or handlers?

### Senior-Level Questions

- How do you evaluate whether a pattern reduced change cost?
- How do design patterns differ from architectural patterns?
- How do you design stable extension points for a framework or plugin system?
- How do you refactor an inheritance-heavy system toward composition?
- How do you prevent shared pattern libraries from coupling teams?
- How do you make hidden control flow observable in mediator and event-driven systems?
- When should a pattern be removed from an existing design?
- How do performance, security, and operability affect pattern choice?
- Which patterns have you rejected in production, and what simpler design replaced them?
