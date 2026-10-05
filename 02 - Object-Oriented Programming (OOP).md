# Object-Oriented Programming — Complete Interview Questions

Practical questions only. No repetition. Levels: **J** Junior · **M** Mid · **S** Senior · **L** Lead · **A** Architect. Follow-ups indented where they naturally occur in a real interview.

---

## 1. OOP Fundamentals

- **(J)** What is object-oriented programming, and what problems does it solve?
  - What does it not solve well?
  - When would you choose a procedural or functional approach instead?
- **(J)** What is the difference between a class and an object?
- **(J)** What are state, behavior, and identity?
  - Which of the three is optional, and when?
- **(J)** What are the four pillars of OOP?
  - Give a real example of each from a system you've worked on.
- **(M)** Difference between encapsulation and abstraction?
  - Can you have one without the other?
  - Give an example where encapsulation without abstraction causes pain.
- **(M)** Difference between inheritance and composition?
  - When would you pick one over the other?
  - What signals tell you inheritance is wrong?
- **(M)** What is polymorphism, and how does C# implement it?
  - What are the two kinds of polymorphism?
  - How does each resolve at runtime?
- **(M)** Difference between method overloading and method overriding?
  - Which is compile-time and which is runtime?
- **(M)** Difference between association, aggregation, and composition?
  - How do lifetimes differ between them?
- **(M)** Difference between an is-a and a has-a relationship?
  - Where does is-a break down in real systems?

---

## 2. Encapsulation & Abstraction

- **(J)** What is encapsulation? Why does it matter?
- **(M)** What are access modifiers, and when would you use each?
  - What's the difference between `internal`, `private`, and `protected`?
- **(M)** What is an invariant? How do you protect one?
- **(S)** How do you design a class so it can never enter an invalid state?
  - What if deserialization bypasses the constructor?
  - What if an ORM needs to set properties?
- **(S)** Why do mutable collections exposed via properties break encapsulation?
  - How would you expose a collection safely?
  - What about a mutable object member?
- **(S)** What is a leaky abstraction? Give an example.
  - How would you detect one in code review?
  - When is a "leaky" abstraction acceptable?
- **(S)** What is the difference between hiding implementation details and hiding behavior?
  - Which breaks encapsulation more often in practice?
- **(S)** What is a god object? What problems does it cause?
  - How would you recognize one before it's too late?
- **(S)** What is an anemic domain model?
  - When is it appropriate?
  - When is it a smell?
- **(L)** How would you decide whether a class has too many responsibilities?
- **(A)** How do you balance encapsulation against framework and ORM requirements that force public setters?

---

## 3. Inheritance & Polymorphism

- **(J)** What is inheritance? When is it appropriate?
- **(M)** What is the difference between a base class and a derived class?
- **(M)** What is method overriding? What does `virtual` enable?
- **(M)** Difference between `virtual`, `abstract`, `override`, `sealed`, and `new`?
  - What happens when `new` is called through a base reference?
  - When is `sealed` the right call?
- **(S)** What is the fragile base class problem?
  - How would you detect it?
  - How would you fix it without a rewrite?
- **(S)** What does "compile-time type vs runtime type" mean?
  - How does it affect method dispatch?
- **(S)** What is the Liskov Substitution Principle?
  - Give an example of a violation.
  - How would you detect a violation without reading the base class?
- **(S)** Can a derived class strengthen preconditions? Weaken postconditions?
  - What about throwing a more general exception?
  - What about returning null when the base never does?
- **(S)** Why is calling a virtual method from a constructor dangerous?
  - What's the state of the derived object at that point?
  - How would you restructure it?
- **(S)** What is the constructor execution order in an inheritance chain?
- **(L)** When would you choose composition over inheritance?
- **(L)** What signals tell you a deep inheritance hierarchy is time to refactor?
- **(A)** How do you modernize a deep inheritance hierarchy incrementally without a rewrite?

---

## 4. Type Conversion & Pattern Matching

- **(J)** What is upcasting? What is downcasting?
- **(M)** Difference between `is`, `as`, and an explicit cast?
  - When would you use each?
  - What does each cost?
- **(M)** Why is a downcast often a design smell?
  - When is it legitimate?
- **(S)** How does pattern matching replace type checks?
  - What does it change about the design?
  - When would you still prefer polymorphism?
- **(S)** A downcast works in tests but throws `InvalidCastException` in production. What's happening?
  - How would you remove the unsafe assumption?
  - How would you prevent it structurally?

---

## 5. Interface Design

- **(M)** Difference between an interface and an abstract class?
  - When would you pick one over the other?
- **(M)** When should you create an interface?
  - What's the cost of an interface for every class?
- **(S)** What are small, cohesive interfaces? Why do they matter?
  - How would you split a ten-method interface?
  - What if implementers use only three methods?
- **(S)** What is explicit interface implementation? When is it useful?
- **(S)** What is the Interface Segregation Principle?
  - Give an example of a violation and the fix.
- **(S)** Does C# support multiple inheritance? How do interfaces differ?
- **(S)** What are default interface members?
  - When would you use one vs a new interface?
  - What are the limitations?
- **(L)** How would you evolve a public interface without breaking implementers?
- **(A)** A public SDK needs stable extension points. How would you choose between interfaces, abstract classes, delegates, and composition?

---

## 6. Composition, Delegation & Behavior

- **(M)** What is composition over inheritance?
  - Give an example where it improves the design.
- **(S)** What is delegation? How does it differ from composition?
- **(S)** When would you replace an inheritance relationship with delegation?
  - How would you preserve behavior during the refactor?
- **(S)** How do you represent behavior in OOP — interface, abstract class, or delegate?
  - What does each cost?
  - Which is easiest to test?
- **(S)** What is a strategy pattern? How does it relate to composition?
- **(S)** What is a decorator pattern? When would you use one over inheritance?
- **(S)** What is an adapter pattern? When is it the right call?
- **(L)** How would you design a system where behavior varies by composition rather than by subclassing?

---

## 7. Equality & Immutability

- **(J)** Difference between reference equality and value equality?
- **(M)** What is the `Equals`/`GetHashCode` contract?
  - What happens if you break it?
- **(M)** When would you override `Equals` and `GetHashCode`?
  - What about `==` and `!=`?
- **(S)** Why are mutable dictionary keys dangerous?
  - How would you detect this in production?
- **(S)** How do you define equality across an inheritance hierarchy?
  - What's the contract for symmetric equality?
- **(S)** What makes a type immutable?
  - What about a type holding a collection?
  - What about a type holding another mutable object?
- **(S)** What is defensive copying? When is it necessary?
  - What's the performance cost?
- **(S)** How do records change equality semantics?
  - What about a record with a list member?
- **(L)** When would you deliberately make a type not value-equal?

---

## 8. Generics in Object-Oriented Design

- **(M)** What are generic classes and interfaces?
  - Why are they better than `object`?
- **(M)** What are generic constraints?
  - When would you add one?
- **(S)** What is covariance and contravariance?
  - Why can't `IList<T>` be covariant?
  - Give an example of each in the BCL.
- **(S)** How do generic constraints affect substitutability?
- **(S)** When would you use a generic type vs an interface vs a base class?
- **(A)** How do you design a generic abstraction that survives evolution without breaking consumers?

---

## 9. Delegates, Events & the Observer Model

- **(M)** What is a delegate? How does it differ from an interface?
  - When would you use each?
- **(M)** What is the observer pattern?
  - How does C#'s `event` implement it?
- **(S)** Difference between `event` and a public delegate field?
- **(S)** How can event subscriptions cause memory leaks?
  - How would you find the leak?
  - How would you fix it?
  - What about `WeakEventManager` or weak references?
- **(S)** How do you handle a handler that throws in a multicast delegate?
  - What about an `async void` handler?
- **(S)** What's the lifetime contract between a publisher and its subscribers?
  - How would you design a system that doesn't leak by construction?
- **(L)** When would you use `IObservable<T>` or channels instead of events?

---

## 10. Object Lifetime & Resources

- **(M)** What is `IDisposable`? What does `using` do?
- **(M)** What is the difference between disposal and finalization?
- **(S)** What is the dispose pattern?
  - Why call `GC.SuppressFinalize`?
- **(S)** If a disposable is passed into a method, who owns it?
  - How would you document ownership?
- **(S)** What is a captive dependency? How does it manifest?
- **(S)** What happens if a singleton captures a scoped disposable?
  - What's the symptom in production?
- **(S)** What is `SafeHandle` and why is it preferred over a finalizer?
- **(S)** A service intermittently throws `ObjectDisposedException`. How would you trace ownership and lifetime?
- **(L)** What's your rule for ownership of disposable resources?

---

## 11. Design Quality: Cohesion, Coupling, Separation of Concerns

- **(M)** What is cohesion? What is coupling?
  - How does each affect maintainability?
- **(M)** What is separation of concerns?
  - How would you detect a violation?
- **(S)** What's the difference between low coupling and no coupling?
  - When is coupling actually good?
- **(S)** What is dependency injection?
  - How does it improve testability?
  - What does it not solve?
- **(S)** What is a composition root?
  - Why does it matter?
- **(S)** A service has 15 constructor dependencies. What does this indicate?
  - How would you choose new responsibility boundaries?
- **(L)** How do you measure cohesion and coupling in practice?
- **(A)** How do you keep a domain model pure when frameworks and ORMs push for leaks?

---

## 12. SOLID Principles

- **(M)** What does the Single Responsibility Principle mean?
  - What is a "responsibility"?
  - How would you find multiple responsibilities in a class?
- **(M)** What does the Open/Closed Principle mean?
  - How do you extend behavior without modifying code?
  - When is it over-applied?
- **(M)** What does the Liskov Substitution Principle mean?
  - Give an example of a violation.
  - How would you detect one without reading the base class?
- **(M)** What does the Interface Segregation Principle mean?
  - How would you apply it to a bloated interface?
- **(M)** What does the Dependency Inversion Principle mean?
  - How does it relate to dependency injection?
  - What's the difference between inverting and injecting?
- **(S)** Which SOLID principle is violated most often in real codebases, and why?
- **(S)** When does applying SOLID make a system worse?
- **(L)** How do you teach SOLID without it becoming dogma?

---

## 13. Design Patterns

- **(M)** What is the factory pattern? When would you use it?
- **(M)** What is the strategy pattern? When would you use it?
- **(M)** What is the decorator pattern? When would you use it?
- **(M)** What is the adapter pattern? When would you use it?
- **(M)** What is the observer pattern? When would you use it?
- **(S)** What is the difference between strategy and state?
  - How do you choose?
- **(S)** What is the difference between factory and factory method?
  - What about abstract factory?
- **(S)** What is the difference between a facade and an adapter?
- **(S)** What is the repository pattern? When does it help?
  - When does it hurt?
- **(S)** What is the unit of work pattern? What problem does it solve?
- **(S)** What is the specification pattern? When would you use one?
- **(S)** A teammate proposes a design pattern for every problem. Where is this wrong?
- **(L)** Which patterns have you used, and what problem did each solve?
  - Which patterns have you removed, and why?

---

## 14. Testability

- **(M)** Why does OOP design affect testability?
- **(S)** What makes a class easy to test?
  - What makes it hard?
- **(S)** Difference between a stub, a fake, and a mock?
  - When would you use each?
- **(S)** What is an implementation-coupled test?
  - How would you detect one?
  - How would you fix a suite that breaks on every refactor?
- **(S)** A test suite mocks nearly every method and breaks after internal refactoring. What does this reveal?
  - How would you restructure the object boundaries?
- **(S)** How would you test a class that depends on `DateTime.UtcNow`?
  - What about `Guid.NewGuid()`?
  - What about the file system?
- **(S)** How would you test a class that has a private method with complex logic?
  - Would you make it public?
  - What's the alternative?
- **(L)** What's your rule for when a class should be testable vs when tests should go through a public API?

---

## 15. Behavioral Subtyping (Advanced)

- **(S)** What are preconditions and postconditions?
  - How do they interact with inheritance?
- **(S)** Can a derived class strengthen a precondition?
  - What about weaken a postcondition?
- **(S)** Can a derived class throw a more general exception than the base?
  - What about a more specific one?
- **(S)** What is an invariant in an inheritance hierarchy?
  - Who is responsible for maintaining it?
- **(S)** What does substitutability require beyond method signatures?
  - What about side effects?
  - What about nullability?
- **(A)** How would you enforce behavioral subtyping across a large codebase?

---

## 16. Robust API Design

- **(S)** What is "valid by construction"?
  - How would you apply it to a domain entity?
  - What about a DTO?
- **(S)** What is Command-Query Separation?
  - When would you violate it deliberately?
- **(S)** What is a fluent API? What are the trade-offs?
  - When would you avoid one?
- **(S)** What is the difference between a mutable and an immutable API?
  - How does the choice affect the consumer?
- **(S)** How would you design a class so callers can't misuse it?
  - Give a concrete example.
- **(L)** What's your API design checklist for a new public class?

---

## 17. Evolution of Interfaces & Hierarchies

- **(S)** What is a backward-compatible change to an interface?
  - What about a breaking change?
- **(S)** How do default interface members help versioning?
  - What are their limits?
- **(S)** What is a covariant return type? When would you use one?
- **(S)** What is the fragile base class problem, and how do you avoid it?
- **(S)** A new member is added to a public interface and breaks many implementers. How would you evolve the contract safely?
- **(L)** What's your deprecation strategy for a public type?
  - How do you track adoption?
- **(A)** How do you evolve a public SDK across multiple versions without breaking consumers?

---

## 18. Advanced Equality & Identity

- **(S)** How do you model identity separately from value equality?
- **(S)** How do you define equality for a type that participates in an inheritance hierarchy?
  - What about hash code stability?
- **(S)** Why are immutable keys preferred in dictionaries and sets?
  - What breaks with mutable keys?
- **(S)** What is the interaction between `Equals`, `GetHashCode`, and `IEquatable<T>`?
- **(S)** What does a value object need for correctness?
  - What about a shared reference across services?
- **(L)** What's your rule for value objects vs entities in a domain model?

---

## 19. Type & Performance Trade-offs

- **(S)** Class vs struct vs record — when would you pick each?
  - How does the choice affect the object model?
- **(S)** What is boxing? How does it affect OOP design?
- **(S)** How do virtual and interface dispatch affect performance?
  - When would you measure before changing the object model?
- **(S)** A calculation creates millions of small class instances and causes heavy GC. What are your options?
  - When would structs or pooling help?
  - What trade-offs would you evaluate?
- **(S)** Profiling shows virtual dispatch inside a hot loop. What evidence would you require before changing the design?
- **(L)** How do you balance readability against performance in an object model?

---

## 20. Resource & Memory Failure Modes

- **(S)** What are common causes of object retention in OOP code?
  - Event handlers, caches, static collections, closures
- **(S)** How would you find the GC root path for a retained object?
- **(S)** A short-lived subscriber stays attached to a long-lived publisher. How would you identify and fix it?
- **(S)** What is a finalizer? When is it a problem?
- **(S)** What happens if a finalizer blocks?
- **(S)** How do you avoid resource leaks in an object graph with shared dependencies?

---

## 21. Thread-Safe Object Design

- **(S)** What is a thread-safe object?
  - What contract must it publish?
- **(S)** Difference between thread-safe, thread-compatible, and not-thread-safe?
  - How would you document each?
- **(S)** What is safe publication?
  - What does the memory model require?
- **(S)** A singleton with mutable state returns inconsistent results under load. How would you make it safe?
  - Immutability? Locking? Partitioning?
  - What are the trade-offs?
- **(S)** Many requests contend on one shared mutable object. How would you reduce contention?
- **(S)** What is the difference between a lock and an immutable snapshot?
  - When would you pick each?
- **(L)** How would you document thread-safety on a public type?

---

## 22. Refactoring OOP Code

- **(S)** How would you refactor an `Order` class that validates, calculates, persists, charges, and emails?
  - What are the new responsibilities?
  - How do you preserve behavior during the refactor?
- **(S)** How would you replace a conditional with polymorphism?
  - When would that be wrong?
- **(S)** How would you replace inheritance with delegation?
- **(S)** How would you encapsulate a collection that's currently exposed?
- **(S)** What are characterization tests? Why are they useful in refactoring?
- **(S)** How would you refactor a deep inheritance hierarchy incrementally?
- **(S)** What is Extract Class? When would you apply it?
- **(S)** How would you break a dependency cycle between two classes?
- **(S)** A class inherits only to reuse two helper methods. What would you change?
- **(S)** A `Penguin` derives from `Bird` but `Fly()` throws. How would you remodel?
- **(S)** A growing switch handles payment types. Would you use polymorphism, composition, or keep the switch?
  - What signals tell you to change?
- **(L)** What's your playbook for modernizing a legacy object model without a rewrite?

---

## 23. Common Design Problems

- **(S)** What is a god object? How would you break one apart?
- **(S)** What is a deep inheritance hierarchy? Why is it a problem?
- **(S)** What is a fragile base class?
- **(S)** What is feature envy? How would you fix it?
- **(S)** What is an anemic domain model? When is it OK?
- **(S)** What is excessive indirection? How would you detect it?
- **(S)** What is premature abstraction? Give an example.
- **(S)** What is the difference between a useful and a useless abstraction?
- **(S)** A design follows SOLID but requires navigating dozens of tiny classes for one workflow. How would you simplify it?
- **(L)** How would you identify over-engineering in a code review?

---

## 24. Domain Modeling

- **(M)** What is an entity? What is a value object?
  - How do they differ in identity and equality?
- **(M)** What is an aggregate? What are aggregate boundaries?
- **(S)** How do you choose an aggregate boundary?
  - What happens if the aggregate is too large?
  - Too small?
- **(S)** What is an invariant in a domain model?
  - How would you protect it across an aggregate?
- **(S)** What is a domain service?
  - When does behavior not belong to a single object?
- **(S)** How would you model a domain where a rule spans multiple entities?
- **(S)** You must model money with currency and equality. Class, struct, or record?
  - What invariants would you enforce?
- **(S)** How would you model a state machine so adding a new state is caught at compile time?
- **(L)** How do you keep a domain model pure when ORMs and frameworks push for leaks?

---

## 25. Stable Abstractions & Dependency Direction

- **(S)** What is the difference between a stable and a volatile dependency?
  - Why does direction matter?
- **(S)** What is a leaky abstraction?
  - How would you fix one?
  - When is a leak acceptable?
- **(S)** What is a consumer-focused contract?
  - How does it differ from a provider-focused one?
- **(S)** What is premature abstraction?
  - How would you detect it?
- **(S)** What is a layered architecture?
  - What's the direction of dependencies?
- **(S)** What is Clean or Hexagonal architecture?
  - What problem does it solve?
- **(S)** How do you keep domain code independent of infrastructure?
- **(L)** What's your rule for introducing a new abstraction?
- **(A)** How do you govern dependency direction across many teams and services?

---

## 26. Contract Evolution & Versioning

- **(S)** Difference between source and binary compatibility?
- **(S)** What is semantic versioning?
  - What counts as a breaking change?
- **(S)** How would you deprecate a public method?
  - How do you track adoption?
- **(S)** What is an adapter for a contract change? When would you use one?
- **(S)** How do you evolve an abstract base class without breaking subclasses?
- **(S)** What's the difference between adding a virtual member and adding an abstract member?
- **(L)** What's your deprecation and migration policy for a public type?

---

## 27. Ownership & Lifecycle Boundaries

- **(S)** What is resource ownership?
  - How do you decide who disposes what?
- **(S)** What is shared mutable state? Why is it dangerous?
- **(S)** What is the difference between isolated and shared state?
  - When would you pick each?
- **(S)** How do you design async contracts for a class?
  - What about cancellation?
- **(S)** What's the ownership model for a dependency that outlives its consumer?
- **(L)** What's your rule for ownership across service boundaries?

---

## 28. Persistence & Object Models

- **(S)** What is persistence ignorance?
  - Why is it valuable?
- **(S)** How do ORMs constrain object design?
  - What do they force you to expose?
- **(S)** Should the domain model be the same as the persistence model?
  - What are the trade-offs?
- **(S)** How would you preserve invariants when deserializing?
  - What if the ORM needs a parameterless constructor?
- **(S)** How would you map a domain model with private setters?
- **(S)** When would you use a separate persistence model?
- **(L)** What's your rule for domain vs persistence models in a codebase?

---

## 29. Evaluating OOP Designs

- **(S)** What makes a design changeable?
- **(S)** What makes a design understandable?
- **(S)** What makes a design testable?
- **(S)** What is the runtime and operational cost of an abstraction?
- **(S)** How would you evaluate a design without running it?
  - What questions would you ask the author?
- **(S)** What are the signals of an over-engineered design?
  - What about an under-engineered one?
- **(L)** How do you balance changeability, understandability, and performance?
- **(A)** How do you evaluate an object model across a large system?

---

## 30. Limits of OOP

- **(S)** When is procedural design better than OOP?
- **(S)** When is functional design better than OOP?
- **(S)** When is data-oriented design better?
- **(S)** What are the limits of inheritance?
  - What about interfaces?
  - What about encapsulation?
- **(S)** When would you choose simple concrete types over abstraction?
- **(S)** A high-throughput component would be simpler as a data pipeline. Would you keep the object model?
- **(L)** How do you decide when to stop abstracting?
- **(A)** How do you choose between paradigms for a system?

---

## 31. Mapping Object Models to Architecture

- **(S)** What is a bounded context?
  - How does it relate to an object model?
- **(S)** What is a module? What is a change boundary?
- **(S)** How do you separate business rules from application orchestration?
  - Where do they belong?
- **(S)** How do team ownership boundaries influence object design?
- **(S)** What is an anti-corruption layer?
  - When would you use one?
- **(S)** What is a shared model across modules? What are the risks?
- **(S)** Two bounded contexts use different meanings for `Customer`. Should they share a class library?
  - What if they're in the same service?
- **(S)** How do you keep a module's internals from leaking into another module?
- **(L)** How do you enforce module boundaries in a codebase?

---

## 32. Dependency Direction & Architecture

- **(S)** What is the direction of dependencies in a layered architecture?
  - What breaks if you reverse it?
- **(S)** What is the difference between abstract and concrete dependencies?
  - Where should each live?
- **(S)** What is the composition root?
  - What belongs there?
- **(S)** What is dependency inversion?
  - How does it differ from dependency injection?
- **(S)** What is an architecture test?
  - How would you write one that catches a layer violation?
- **(L)** How do you keep a large codebase's dependency graph acyclic?
- **(A)** How do you govern dependency direction across many teams?

---

## 33. Coupling at the Architecture Level

- **(S)** What is architectural coupling?
  - What makes it worse than class-level coupling?
- **(S)** What is a shared kernel? When is it appropriate?
- **(S)** What is the difference between a shared library and a shared service?
  - What are the coupling trade-offs?
- **(S)** What is a remote call? How does it differ from a local method call?
  - What failure modes are missing from a local abstraction?
- **(S)** Why should you not share object models across service boundaries?
  - What would you share instead?
- **(S)** A remote service is hidden behind an interface that looks like a local repository. What concerns must the contract expose?
- **(L)** How do you decide what becomes a shared library vs a shared service?
- **(A)** How do you design a system where local objects and distributed services coexist without leaking abstractions?

---

## 34. Public API & Framework Design

- **(S)** What makes a stable extension point?
  - What makes one unstable?
- **(S)** Inheritance vs composition for extensibility — how would you choose?
  - What about interfaces?
  - What about delegates?
- **(S)** How do you version a framework's extension points?
- **(S)** What's the difference between a public and a protected member in a framework?
  - When would you add a protected virtual?
  - When would you seal a type?
- **(S)** How do you design a plugin architecture?
  - What's the isolation model?
- **(L)** What's your checklist for a framework's public API?
- **(A)** You're designing a public SDK. How do you choose extension points?

---

## 35. Local Objects vs Distributed Services

- **(S)** What are the fundamental differences between a local method call and a remote call?
  - Which failure modes does a local abstraction hide?
- **(S)** What is the fallacies of distributed computing?
  - How does each affect object design?
- **(S)** What is a service contract?
  - What must it include that a local interface doesn't?
- **(S)** How do you design for partial failure?
- **(S)** What is idempotency? Why does it matter at a boundary?
- **(S)** How do you model a remote call that could time out?
  - What does the caller do?
- **(L)** What rules do you set for modeling across service boundaries?

---

## 36. Large-Scale Lifecycle & Performance

- **(S)** How does object graph size affect memory pressure?
  - How would you detect it?
- **(S)** What is the cost of a large object graph load?
  - How would you reduce it without exposing invalid partial objects?
- **(S)** How do ownership boundaries affect concurrency?
- **(S)** How would you profile an allocation-heavy hot path in an OO design?
- **(S)** Many requests contend on one shared mutable object. What are your options?
  - Locking, immutability, partitioning, redesign?
- **(S)** What's the difference between latency and throughput pressure on an object model?
- **(A)** How do you design object lifetimes for a system with high throughput and low latency?

---

## 37. Paradigm Choice

- **(S)** When is OOP the right paradigm?
  - When is it wrong?
- **(S)** When is functional programming a better fit?
  - What does it offer that OOP doesn't?
- **(S)** When is data-oriented design a better fit?
  - What does it offer?
- **(S)** Can you combine paradigms in one system?
  - How do you avoid unnecessary complexity?
- **(S)** What are the signs that an OO model is fighting the domain?
- **(L)** How do you decide the primary paradigm for a new system?
- **(A)** How do you evaluate a mixed-paradigm design?

---

## 38. Architectural Governance

- **(S)** What are dependency rules?
  - How do you enforce them?
- **(S)** What is an architecture test?
  - What should it cover?
- **(S)** How do you review an abstraction before it's merged?
- **(S)** How do you review an inheritance hierarchy?
- **(S)** How do you handle a legacy system that violates every rule?
- **(S)** How do you modernize a legacy object model incrementally?
  - What are the first steps?
  - What are the risks?
- **(L)** What governance do you put around public abstractions?
- **(A)** How do you balance consistency and team autonomy in a large org?

---

## 39. Code Reading & Debugging

Read each snippet. What's wrong, and how would you fix it?

**(S)**
```csharp
class Bird { public virtual void Fly() { } }
class Penguin : Bird { public override void Fly() => throw new NotSupportedException(); }
```

**(S)**
```csharp
class Base { public Base() { Initialize(); } public virtual void Initialize() { } }
class Derived : Base { private int _value; public override void Initialize() { _value = 42; } }
```

**(S)**
```csharp
class A { public void M() => Console.WriteLine("A"); }
class B : A { public new void M() => Console.WriteLine("B"); }
A a = new B();
a.M();
```

**(S)**
```csharp
class Order {
    public Guid Id { get; set; }
    public List<Line> Lines { get; set; } = new();
    public void AddLine(Line l) => Lines.Add(l);
    public decimal Total() => Lines.Sum(l => l.Price);
}
```

**(S)**
```csharp
class Customer {
    public string Name { get; set; }
    public override int GetHashCode() => Name.GetHashCode();
}
var set = new HashSet<Customer>();
var c = new Customer { Name = "Alice" };
set.Add(c);
c.Name = "Bob";
Console.WriteLine(set.Contains(c));
```

**(S)**
```csharp
interface IRepository<T> {
    T Get(int id);
    void Add(T item);
    void Update(T item);
    void Delete(int id);
    IEnumerable<T> Find(Expression<Func<T, bool>> predicate);
    void Save();
    void BeginTransaction();
    void Commit();
    void Rollback();
    void Log(string message);
}
```

**(S)**
```csharp
class EmailSender {
    public void Send(string to, string subject, string body) { /* ... */ }
}
class OrderProcessor {
    private readonly EmailSender _email;
    public void Process(Order o) {
        // validation, calculation, persistence, email — all in one method
    }
}
```

**(S)**
```csharp
class Publisher {
    public event EventHandler E;
}
class Subscriber : IDisposable {
    public Subscriber(Publisher p) { p.E += Handle; }
    public void Handle(object s, EventArgs e) { }
    public void Dispose() { }
}
```

---

## 40. Real-World Scenario Scripts

**S1. The God Object**
An `Order` class validates input, calculates discounts, persists itself, charges a card, and sends email. It's 2,000 lines and every change breaks something.
- How would you identify the responsibilities?
- How would you split them?
- How do you preserve behavior during the refactor?
- What tests do you need first?
- How do you sequence the change without stopping delivery?

**S2. The Penguin Problem**
`Penguin` derives from `Bird` but `Fly()` throws `NotSupportedException`. Callers are surprised.
- What's the design flaw?
- How would you remodel the types?
- What about a `Duck` that swims?
- What about a `Sparrow` that flies?
- How would you evolve this without breaking existing callers?

**S3. The Constructor Virtual Call**
A base constructor calls a virtual method that a derived class overrides. The derived class's fields are still null. Production throws intermittently.
- Why does this happen?
- How would you restructure initialization?
- What's the general rule?
- How would you detect this in a codebase?

**S4. The Event Leak**
A singleton publishes an event. Transient subscribers subscribe on construction and never unsubscribe. Memory is 4 GB after a few days.
- Why?
- How would you find it in production?
- How would you fix it?
- How would you design an event system that doesn't leak by construction?
- What if you can't change the publisher?

**S5. The Mutable Key**
An object is stored in a `HashSet<T>`. After a property changes, `Contains` returns false. The object is still there but unreachable.
- What contract was broken?
- How would you fix it?
- How would you detect other instances of this bug?
- What's the design rule?

**S6. The Shared State Under Load**
A singleton with mutable state returns inconsistent results under load. Restarting fixes it temporarily.
- What's happening?
- How would you confirm?
- What are your options for making it safe?
- What are the trade-offs?
- How would you prevent it structurally?

**S7. The ObjectDisposedException**
A service intermittently throws `ObjectDisposedException` after a dependency is shared across scopes.
- What's the ownership model here?
- How would you trace it?
- What's the correct design?
- How would you prevent it in the future?

**S8. The Growing Switch**
A payment service has a growing switch for payment types. New providers are added frequently. Every addition risks breaking existing code.
- Would you use polymorphism, composition, or keep the switch?
- What signals tell you to change?
- How would you introduce the change safely?
- What about the existing tests?

**S9. The Bloated Interface**
An interface has ten methods but most implementations use only three. Consumers mock the whole interface in tests.
- What's wrong with the design?
- How would you split it?
- How would you migrate existing implementations?
- What if it's a public interface?

**S10. The 15 Dependencies**
A service has 15 constructor dependencies. Every change touches the constructor.
- What does this indicate?
- How would you identify new responsibility boundaries?
- How would you split the class?
- How would you handle the tests?

**S11. The Interface for Everything**
A team creates an interface for every class, including DTOs and value objects. There are 500 interfaces with one implementation each.
- Which interfaces would you keep?
- Which would you delete?
- What's the cost of the current approach?
- How would you introduce the change?

**S12. The Remote Repository**
A remote service is hidden behind an interface that looks like a local repository. Callers don't handle timeouts or retries. Production incidents are frequent.
- What failure modes are missing from the contract?
- How would you redesign the interface?
- How would you educate callers?
- What about existing code?

**S13. The Mocked-to-Death Test Suite**
A test suite mocks nearly every method and breaks after any internal refactoring. Developers avoid touching the class.
- What does this reveal?
- How would you restructure the object boundaries?
- What tests would you keep?
- How would you migrate?

**S14. The Pure Domain vs the ORM**
The domain model uses private setters, value objects, and no parameterless constructors. The ORM can't map it without hacks.
- What are your options?
- Would you add a separate persistence model?
- How would you map between them?
- What about performance?

**S15. The Anemic Domain Model**
All the business logic is in service classes. Domain objects are DTOs with public getters and setters. Every rule is duplicated.
- What's wrong?
- How would you move behavior into the domain?
- What are the risks of the migration?
- When would an anemic model be acceptable?

**S16. The Deep Hierarchy**
A deep inheritance hierarchy spans many layers. Changes to a base class break unrelated features.
- How would you diagnose the problem?
- How would you modernize incrementally?
- What would you replace inheritance with?
- How would you keep behavior the same?

**S17. The Over-Engineered Design**
A design follows SOLID but requires navigating dozens of tiny classes for one workflow. New developers take weeks to understand it.
- What's wrong?
- How would you simplify it?
- What would you keep?
- How would you avoid over-correcting?

**S18. The Contended Singleton**
Many requests contend on one shared mutable object. Throughput is limited by lock contention.
- What are your options?
- How would you decide between locking, immutability, partitioning, and redesign?
- What would you measure?
- How would you introduce the change?

**S19. The Downcast That Fails in Production**
A downcast works in tests but throws `InvalidCastException` in production. The type comes from a plugin.
- How would you remove the unsafe assumption?
- What would you do differently?
- How would you make the contract explicit?
- How would you handle unknown types?

**S20. The Invariant-Violating Deserialization**
JSON deserialization creates objects that violate constructor invariants. Invalid state leaks into the domain.
- How would you preserve valid state?
- What about a DTO layer?
- What about a custom converter?
- What tests would you write?

**S21. The Public Interface Break**
A new member is added to a public interface and breaks many implementers. Some are external.
- How would you evolve the contract safely?
- What about default interface members?
- What about a new interface?
- How would you deprecate the old one?

**S22. The Misused Pattern**
A teammate proposes a design pattern for every problem. The codebase is unreadable.
- Where is this wrong?
- How would you push back?
- What patterns would you keep?
- How would you establish a convention?

---