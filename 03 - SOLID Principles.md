# SOLID Principles

## 1. Prerequisites

- Object-oriented programming fundamentals
  - Encapsulation
  - Abstraction
  - Inheritance
  - Polymorphism
- Relevant C# building blocks
  - Classes and objects
  - Interfaces and abstract classes
  - Access modifiers
  - Virtual, abstract, override, new, and sealed members
  - Generics and delegates
- Type relationships
  - Composition
  - Inheritance
  - Dependency
  - Is-a versus has-a relationships
- Cohesion, coupling, and separation of concerns
- Method and type contracts
  - Preconditions
  - Postconditions
  - Invariants
- Composition over inheritance
- Dependency injection fundamentals
  - Constructor injection
- Unit-testing fundamentals
  - Test doubles
  - Stubs, fakes, mocks, and spies
- Basic refactoring and code smells

## 2. Beginner

- Purpose and scope of SOLID
- SOLID as design guidance, not rigid rules
- Single Responsibility Principle
  - Reason to change
  - Actor or stakeholder ownership
  - Separating business logic, persistence, presentation, and infrastructure
  - God classes
  - Extract Class refactoring
- Open/Closed Principle
  - Open for extension
  - Closed for modification
  - Abstraction and polymorphism
  - Strategy pattern
  - Replacing growing conditional logic
- Liskov Substitution Principle
  - Substitutability
  - Base-type contracts
  - Behavior-preserving overrides
  - Unsupported-operation violations
  - Rectangle-square problem
- Interface Segregation Principle
  - Client-specific interfaces
  - Fat-interface problems
  - Interface splitting
- Dependency Inversion Principle
  - High-level and low-level modules
  - Depending on abstractions
  - Inversion of control
  - Dependency injection
- Basic C# SOLID implementations
  - Interfaces
  - Abstract base classes
  - Constructor injection
  - Composition

## 3. Intermediate

- Finding responsibility boundaries
  - Responsibility versus class size or method count
  - Business, application, and infrastructure responsibilities
  - Orchestration versus domain behavior
  - Change frequency and reasons for change
- Practical OCP techniques
  - Strategy pattern
  - Decorator pattern
  - Factory Method pattern
  - Replacing conditional logic with polymorphism
  - Avoiding speculative extension points
- Liskov Substitution contracts
  - Preconditions cannot be strengthened
  - Postconditions cannot be weakened
  - Invariants must be preserved
  - Exceptions, nullability, and side effects
  - Mutable collection contracts
  - Async and cancellation behavior
- Practical interface design
  - Consumer-owned interfaces
  - Cohesive role interfaces
  - Interface versus abstract class versus delegate
  - Avoiding interface-per-class designs
  - Avoiding interface fragmentation
- Dependency inversion in .NET
  - `Microsoft.Extensions.DependencyInjection`
  - Composition roots and service registration
  - Service lifetimes
  - Captive and circular dependencies
  - Constructor over-injection
  - Service locator anti-pattern
- Testability and refactoring
  - Dependency seams
  - Testing through public contracts
  - Avoiding excessive mocking
  - Extract Interface
  - Extract Class
  - Replace Conditional with Polymorphism
  - Replace Inheritance with Delegation
- Common SOLID violations
  - God object
  - Shotgun surgery
  - Divergent change
  - Refused bequest
  - Leaky abstractions

## 4. Advanced

- Interactions and tradeoffs between SOLID principles
  - OCP and DIP
  - LSP and ISP
  - Simplicity versus extensibility
  - Abstraction versus indirection
- Behavioral subtyping in C#
  - Variance and substitutability
  - Mutable collection substitutability
  - Array covariance hazards in C#
  - Resource ownership and disposal contracts
- Stable extension and public API contracts
  - Backward-compatible interface evolution
  - Additive versus breaking changes
  - Default interface member tradeoffs
- Architectural dependency direction
  - Policy-mechanism separation
  - Ports and adapters
  - Clean Architecture dependency rule
  - Framework isolation
  - Persistence ignorance
- Cross-cutting concerns with decorators and middleware
  - Logging and metrics
  - Caching
  - Retry and timeout policies
  - Authorization
- Advanced .NET dependency injection
  - Scope creation and disposal
  - Scoped dependencies in background services
  - Multiple implementations and factories
  - Open-generic registrations
- Performance implications
  - Indirection, allocation, and reflection costs
  - DI startup and resolution costs
  - Measuring before removing abstractions
- Incremental SOLID refactoring in legacy code
  - Characterization tests
  - Dependency isolation
  - Small responsibility extractions

## 5. Expert / Senior

- Designing useful abstractions
  - Stable abstractions
  - Volatile dependency boundaries
  - Leaky and wrong abstractions
  - Premature abstraction
- Contract evolution
  - Semantic versioning
  - Backward compatibility
  - Versioned interfaces and adapters
  - Deprecation strategies
- SOLID at module and service boundaries
  - Module responsibility and cohesion
  - API behavioral contracts
  - Dependency cycles
  - Change-coupling analysis
- Evaluating design quality
  - Ease of change
  - Testability
  - Understandability
  - Runtime and operational cost
- Recognizing over-application
  - Interface-per-class designs
  - Excessive indirection
  - Too many tiny types
  - Premature extensibility
  - Mock-heavy architectures
- Limits of SOLID
  - Principles as heuristics rather than goals
  - Conflicts between principles
  - Simplicity and concrete dependencies when appropriate

## 6. Senior / Architect

- Architectural responsibility boundaries
  - Domain and business-policy isolation
  - Modules and bounded contexts
  - Service and team ownership
- Architectural dependency management
  - Acyclic module dependencies
  - Framework and infrastructure boundaries
  - External-system adapters
  - Vendor replacement boundaries
- Applying SOLID in common architectures
  - Layered architecture
  - Clean and Hexagonal Architecture
  - Modular monoliths and microservices
- Composition-root design
  - Application startup and module registration
  - Environment-specific composition
  - Dependency-graph validation
- Cross-cutting concern placement
  - Authentication
  - Authorization
  - Validation
  - Logging
  - Observability
  - Caching
  - Transactions
  - Resilience
- Public API and module contract governance
  - Backward compatibility
  - Versioning and deprecation
  - Consumer impact
- Legacy-system modernization
  - Characterization tests
  - Branch by abstraction
  - Adapters and facades
  - Incremental responsibility extraction
  - Dependency-cycle removal
- Design governance
  - Principle-based reviews
  - Automated architecture tests
  - Documented exceptions and tradeoffs
- Production troubleshooting
  - DI activation failures
  - Lifetime, scope, and disposal defects
  - Circular dependencies
  - Contract-version mismatches
- Architectural decision-making
  - Quality attributes and change scenarios
  - Cost of abstraction and operational complexity
  - Choosing where SOLID adds value

## 7. Scenario-Based Interview Questions

### Code Review and Refactoring Scenarios

- An `OrderProcessor` validates an order, calculates discounts, saves it, charges a card, writes audit logs, and sends email. Which responsibilities and change actors are present, and how would you refactor it?
- A payment service contains a growing `switch` over payment-provider names. New providers arrive monthly. How would you redesign it, and where would provider selection belong?
- A stable tax calculation has three fixed categories represented by a `switch` expression. Would you replace it with polymorphism? Justify the tradeoff.
- A `Penguin` inherits from `Bird`, but its `Fly()` method throws `NotSupportedException`. How would you remodel the hierarchy?
- A repository subtype adds caching and may return stale data although the base contract implies current data. Is it substitutable, and how should the contract or design change?
- An `IReportService` requires PDF export, Excel export, printing, scheduling, and email delivery. Most implementations support only two operations. How would you redesign the interfaces?
- A controller directly creates `SqlConnection`, `SmtpClient`, and a payment SDK client. How would you invert these dependencies without creating meaningless wrappers?
- A service has 14 constructor dependencies. Would parameter grouping solve the problem, or does the class need different responsibility boundaries?
- A team adds an interface for every class, including immutable value objects and DTOs. Which abstractions would you keep or remove, and why?

### C# and .NET Runtime Scenarios

- A singleton service receives a scoped `DbContext` through constructor injection. What failure modes can occur, and how would you correct the lifetime design?
- A `BackgroundService` directly injects a scoped repository. How should scopes and disposal be handled for each iteration?
- Business code calls `IServiceProvider.GetRequiredService<T>()` based on runtime conditions. How would you replace this service-locator design?
- Two application services depend on each other, causing a circular DI registration. What responsibility or workflow problem might this reveal, and how would you break the cycle?
- One implementation ignores `CancellationToken`; another throws `OperationCanceledException` after committing data. How would you define a substitutable cancellation contract?
- A notification pipeline requires logging, retry, metrics, authorization, and caching. How would decorators or middleware preserve SRP and ordering requirements?
- Unit tests mock every collaborator and fail after harmless internal refactoring. What does this indicate about test boundaries and the design?

### Architecture and Tradeoff Scenarios

- Business rules are duplicated across an API, a background worker, and a desktop client. Where should the high-level policy live, and which dependencies should point toward it?
- A modular monolith has circular project references between Sales, Billing, and Shipping. How would you identify ownership boundaries and reverse the dependencies?
- A company splits every responsibility into a separate microservice to follow SRP. What operational and coupling problems could result?
- A shared library interface is implemented by 20 services, and adding one member breaks all of them. How would ISP, contract versioning, and adapters reduce the impact?
- An external API client mixes transport, retries, authentication, mapping, and domain decisions. How would you separate these responsibilities and preserve failure semantics?
- A legacy 5,000-line class has no tests and changes weekly. What is the safest sequence for characterization testing and incremental extraction?
- A design follows all five principles but requires navigating 30 types to understand one workflow. How would you simplify it?
- Removing a conditional would require six tiny strategy classes with no independent behavior. Which design is clearer and easier to change?
- DIP introduces indirection on a performance-critical path. What measurements and alternatives would guide the decision?

## 8. Common Interview Questions

### Core Principles and Design Judgment

- Explain each SOLID principle with a real example and a common violation.
- What does "one reason to change" mean in the Single Responsibility Principle?
- How do business actors help identify class responsibilities?
- Can a large class satisfy SRP, and can a small class violate it?
- Does the Open/Closed Principle mean existing code must never be modified?
- When is polymorphism preferable to conditional logic?
- When is a `switch` expression compatible with OCP?
- What makes a subtype behaviorally substitutable for its base type?
- How do preconditions, postconditions, and invariants affect LSP?
- Why does throwing `NotSupportedException` from an implemented interface member often indicate an LSP violation?
- How is Interface Segregation different from simply creating small interfaces?
- Who should own an interface: its consumer or its implementation?
- What is the difference between DIP, dependency injection, and inversion of control?
- Can depending on an interface still violate DIP?
- When is depending directly on a concrete type appropriate?
- How does composition reduce the risks associated with inheritance?
- Which SOLID principles reinforce one another, and where can they conflict?
- What are common signs that SOLID has been over-applied?

### C# and .NET Questions

- When should a C# design use an interface, an abstract class, a delegate, or a concrete class?
- How do covariance and contravariance relate to LSP?
- How can nullability, mutable collections, exceptions, and side effects break LSP?
- What behavioral guarantees should async and cancellable implementations preserve?
- What belongs in a .NET composition root?
- How do transient, scoped, and singleton lifetimes affect dependency design?
- What is a captive dependency, and why is it dangerous?
- Why is injecting `IServiceProvider` into business logic usually a design smell?
- What does constructor over-injection reveal about a class?
- When are decorators preferable to adding logging, caching, retries, or authorization directly to a service?
- Why can excessive mocking indicate poor responsibility boundaries?

### Architecture and Tradeoff Questions

- How does DIP shape dependency direction in Clean or Hexagonal Architecture?
- How do SOLID principles apply at module and service boundaries?
- Is a microservice automatically compliant with SRP because it is small?
- How should stable abstractions be selected around databases, message brokers, and external APIs?
- How do semantic versioning and backward compatibility affect OCP and LSP?
- When can aggressive reuse and DRY refactoring conflict with SRP?
- How would you introduce SOLID principles into legacy code without a large rewrite?
- What performance and complexity costs can abstractions introduce?
- When should simplicity take precedence over a theoretically more SOLID design?
