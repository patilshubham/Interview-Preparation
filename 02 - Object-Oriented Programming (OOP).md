# Object-Oriented Programming (OOP)

## 1. Prerequisites

- Basic C# syntax and type system
- Variables, control flow, and operators
- Methods, parameters, and return values
- Namespaces and assemblies
- Basic collections and exception handling

## 2. Beginner

- Classes and objects
  - State, behavior, and identity
  - Fields, properties, and methods
  - Constructors and object initialization
  - Instance and static members
- Encapsulation
  - Access modifiers
  - Properties and controlled state changes
  - Protecting object invariants
- Abstraction
  - Interfaces
  - Abstract classes and members
  - Hiding implementation details
- Inheritance
  - Base and derived classes
  - Is-a relationships
  - Member inheritance and reuse
- Polymorphism
  - Method overloading
  - Method overriding
  - Runtime polymorphism
- Object relationships
  - Association
  - Aggregation
  - Composition
  - Dependency
  - Is-a versus has-a
- C# object fundamentals
  - `object` as the base type
  - Reference types versus value types
  - Reference assignment and object mutation
  - `null` and nullable reference types

## 3. Intermediate

- C# inheritance and method dispatch
  - `virtual`, `abstract`, `override`, and `sealed`
  - Method hiding with `new`
  - `base` member access
  - Compile-time type versus runtime type
  - Overload resolution versus runtime dispatch
  - Constructor execution order in an inheritance chain
  - Risks of calling virtual members from a constructor
- Type conversion
  - Upcasting and downcasting
  - `is` and `as`
  - Pattern matching
- Interface design
  - Interface versus abstract class
  - Multiple interface implementation
  - Explicit interface implementation
  - Small, cohesive interfaces
- Composition and delegation
  - Composition over inheritance
  - Replacing inheritance used only for code reuse
- Object equality
  - Reference equality versus value equality
  - `Equals` and `GetHashCode`
  - Equality operators
  - Records and value-based equality
- Immutability
  - Read-only state
  - Immutable objects and records
  - Defensive copying
- Generics in object-oriented design
  - Generic classes and interfaces
  - Generic constraints
  - Covariance and contravariance
- Delegates and events
  - Delegates as behavior abstractions
  - Events and the publisher-subscriber model
  - Event subscription lifetime
- Object lifetime and resources
  - Garbage-collected memory
  - `IDisposable` and `using`
  - Ownership of disposable dependencies
- Object-oriented design quality
  - Cohesion and coupling
  - Separation of concerns
  - Dependency injection
  - Composition roots
- SOLID principles in object-oriented design
  - Single Responsibility Principle
  - Open/Closed Principle
  - Liskov Substitution Principle
  - Interface Segregation Principle
  - Dependency Inversion Principle
- Common object-oriented patterns
  - Factory
  - Strategy
  - Decorator
  - Adapter
  - Observer
- Testability
  - Testing through public behavior
  - Stubs, fakes, and mocks
  - Avoiding implementation-coupled tests

## 4. Advanced

- Behavioral subtyping
  - Preconditions, postconditions, and invariants
  - Substitutable exception and nullability behavior
  - Side-effect and mutability contracts
- Robust object API design
  - Valid-by-construction objects
  - Encapsulated collections
  - Command-query separation
  - Fluent APIs and method chaining trade-offs
- Interface and inheritance evolution
  - Default interface members
  - Covariant return types
  - Fragile base class problem
  - Backward-compatible contract changes
- Advanced equality design
  - Equality across inheritance hierarchies
  - Immutable keys in dictionaries and sets
  - Equality consistency and hash-code stability
- C# type and performance trade-offs
  - Class versus struct versus record
  - Boxing and unboxing
  - Allocation and garbage-collection pressure
  - Virtual and interface dispatch costs
  - Measuring before optimizing abstractions
- Resource and memory failure modes
  - Dispose pattern
  - Finalizers and safe handles
  - Event-handler memory leaks
  - Object retention and GC roots
- Thread-safe object design
  - Mutable shared state
  - Immutability and safe publication
  - Synchronization ownership
  - Thread-safe public contracts
- Refactoring object-oriented code
  - Extract Class
  - Replace Conditional with Polymorphism
  - Replace Inheritance with Delegation
  - Encapsulate Collection
  - Preserve behavior with characterization tests
- Common object-oriented design problems
  - God objects
  - Deep inheritance hierarchies
  - Fragile base classes
  - Feature envy
  - Anemic versus behavior-rich domain models
  - Excessive indirection and abstraction

## 5. Expert / Senior

- Domain modeling
  - Entities and identity
  - Value objects
  - Aggregate boundaries and invariants
  - Domain services when behavior does not belong to one object
- Designing stable abstractions
  - Stable versus volatile dependencies
  - Leaky and incorrect abstractions
  - Consumer-focused contracts
  - Avoiding premature abstraction
- Public contract evolution
  - Source and binary compatibility
  - Semantic versioning
  - Deprecation and migration strategies
  - Adapters for contract changes
- Object ownership and lifecycle boundaries
  - Resource ownership
  - Shared versus isolated mutable state
  - Async and cancellation contracts
- Persistence and object models
  - Persistence ignorance
  - ORM constraints on encapsulation
  - Domain models versus persistence models
- Refactoring legacy object models
  - Characterization tests
  - Breaking dependency cycles
  - Flattening inheritance hierarchies
  - Incremental responsibility extraction
- Evaluating object-oriented designs
  - Changeability
  - Understandability
  - Testability
  - Runtime and operational cost
- Limits of object-oriented programming
  - Object-oriented versus procedural design
  - Object-oriented versus functional design
  - Data-oriented design for performance-critical code
  - Choosing simple concrete types when abstraction adds no value

## 6. Senior / Architect

- Mapping object models to architectural boundaries
  - Modules and bounded contexts
  - Business rules versus application orchestration
  - Team ownership and change boundaries
- Dependency direction
  - Layered architecture
  - Clean and Hexagonal Architecture
  - Keeping domain code independent of infrastructure
- Architecture-level coupling
  - Acyclic module dependencies
  - Shared models across modules or services
  - Anti-corruption layers for external models
- Public API and framework design
  - Stable extension points
  - Compatibility and versioning
  - Composition versus inheritance for extensibility
- Local objects versus distributed services
  - Remote calls are not local method calls
  - Service contracts and failure semantics
  - Avoiding shared object models across service boundaries
- Large-scale object lifecycle and performance
  - Object graph size and memory pressure
  - Concurrency and ownership boundaries
  - Profiling allocation-heavy hot paths
- Choosing the right paradigm
  - When OOP fits the domain
  - When functional or data-oriented approaches fit better
  - Combining paradigms without unnecessary complexity
- Architectural governance
  - Dependency rules and architecture tests
  - Reviewing abstractions and inheritance hierarchies
  - Incremental modernization of legacy systems

## 7. Scenario-Based Interview Questions

### Design Decisions

- An `Order` class validates input, calculates discounts, saves itself, charges a card, and sends email. How would you redesign its responsibilities?
- A payment service has a growing `switch` for payment types. New providers are added frequently. Would you use polymorphism, composition, or keep the conditional?
- A class inherits from another class only to reuse two helper methods. What would you change and why?
- A `Penguin` derives from `Bird`, but `Fly()` throws `NotSupportedException`. How would you remodel the types?
- An interface contains ten methods, but most implementations use only three. How would you redesign the contract?
- A service has 15 constructor dependencies. What might this indicate, and how would you choose new responsibility boundaries?
- A team creates an interface for every class, including DTOs and value objects. Which interfaces would you keep?
- You must model money, including currency and equality. Would you choose a class, struct, or record, and what invariants would you enforce?
- Several objects expose mutable collections directly. What failures can this cause, and how would you redesign their APIs?

### Debugging and Production Failures

- A derived method is never called through a base-class reference because the developer used `new` instead of `override`. How would you diagnose and fix it?
- A base constructor calls a virtual method that a derived class overrides, and the derived class's fields are still null. Why does this happen, and how would you restructure initialization?
- An object stored in a `HashSet<T>` can no longer be found after one of its properties changes. What contract was broken?
- Memory usage grows because short-lived subscribers remain attached to a long-lived publisher. How would you identify and fix the issue?
- A singleton object with mutable state returns inconsistent results under load. How would you make the design safe?
- A service intermittently throws `ObjectDisposedException` after a dependency is shared across scopes. How would you trace ownership and lifetime?
- A downcast works in tests but throws `InvalidCastException` in production. How would you remove the unsafe assumption?
- JSON deserialization creates objects that violate constructor invariants. How would you preserve valid object state?
- A new member added to a public interface breaks many implementations. How would you evolve the contract safely?

### Performance and Scalability

- A calculation creates millions of small class instances and causes heavy GC activity. When would structs or pooling help, and what trade-offs would you evaluate?
- Profiling shows virtual dispatch inside a hot loop. What evidence would you require before changing the object model?
- A large object graph is expensive to load and serialize. How would you reduce the cost without exposing invalid partial objects?
- Many requests contend on one shared mutable object. Would you use locking, immutability, partitioning, or redesign ownership?

### Senior and Architect Decisions

- You are designing a public SDK. How would you choose between inheritance-based extension points, interfaces, delegates, and composition?
- A legacy system has a deep inheritance hierarchy where changes to a base class break unrelated features. How would you modernize it incrementally?
- Two bounded contexts use different meanings for `Customer`. Should they share one class library model?
- A remote service is hidden behind an interface that looks like a local repository. Which latency and failure concerns must the contract expose?
- A test suite mocks nearly every method and breaks after internal refactoring. What does this reveal about the tests and object boundaries?
- A design follows many OOP principles but requires navigating dozens of tiny classes for one workflow. How would you simplify it?
- A high-throughput component would be simpler and faster as a data transformation pipeline. Would you keep the object model or use another paradigm?
- What would you do if domain purity conflicts with ORM, serialization, or framework requirements?

## 8. Common Interview Questions

### Fundamentals

- What is object-oriented programming, and what problems does it solve?
- What is the difference between a class and an object?
- What are state, behavior, and identity?
- What are the four pillars of OOP?
- What is the difference between encapsulation and abstraction?
- What is the difference between inheritance and composition?
- What is polymorphism, and how does C# implement it?
- What is the difference between method overloading and method overriding?
- What is the difference between association, aggregation, and composition?
- What is the difference between an is-a and a has-a relationship?

### C# and .NET

- What is the difference between an interface and an abstract class?
- When should you use a class, struct, or record?
- What is the difference between reference equality and value equality?
- What rules must `Equals` and `GetHashCode` follow?
- What do `virtual`, `abstract`, `override`, `sealed`, and `new` mean?
- What is the difference between compile-time and runtime types?
- In what order do base and derived constructors run?
- Why is it risky to call a virtual method from a constructor?
- What happens during upcasting and downcasting?
- Does C# support multiple inheritance, and how do interfaces differ from it?
- What are covariance and contravariance?
- What are boxing and unboxing?
- Why and when should a type implement `IDisposable`?
- How do delegates differ from interfaces for representing behavior?
- How do events work, and how can event subscriptions cause memory leaks?

### Design and Trade-offs

- Why is composition often preferred over inheritance?
- When is inheritance the right design choice?
- How do cohesion and coupling affect maintainability?
- How does dependency injection improve object-oriented design?
- What makes an object immutable, and when is immutability useful?
- How do you design a class so it cannot enter an invalid state?
- How can a subclass violate its base-class contract?
- Which design patterns have you used, and what problem did each solve?
- What are the risks of deep inheritance hierarchies?
- What is the difference between an entity and a value object?
- What are the signs of a god object or an anemic domain model?
- How would you refactor tightly coupled object-oriented code?
- When can interfaces and design patterns become over-engineering?
- What limitations does OOP have, and when would you choose another paradigm?
