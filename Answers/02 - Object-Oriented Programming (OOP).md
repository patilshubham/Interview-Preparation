# Object-Oriented Programming & Design — Interview Question Bank

**Purpose:** A curated, interview-ready question bank covering object-oriented programming, object design, and the practical reasoning required to build, evolve, and troubleshoot object models in real systems. Questions are organized by topic, progress from fundamentals to architect-level reasoning, and include realistic scenario-based questions with structured follow-ups. Main questions are independently understandable; follow-ups explore depth, trade-offs, failure modes, and production implications.

**How to use:** Levels indicate the depth of reasoning expected — [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Questions marked **(Scenario)** describe a realistic engineering situation. Questions marked **(Code)** include a snippet to read and critique. Short alternatives are optional, more conversational ways to open the same topic. SOLID principles and architectural governance have their own dedicated bank; questions here focus on the object design that SOLID and architecture constrain.

---

## Table of Contents

1. [OOP Fundamentals](#1-oop-fundamentals)
2. [Encapsulation & Abstraction](#2-encapsulation--abstraction)
3. [Inheritance & Polymorphism](#3-inheritance--polymorphism)
4. [Type Conversion & Pattern Matching](#4-type-conversion--pattern-matching)
5. [Interface Design](#5-interface-design)
6. [Composition, Delegation & Behavior](#6-composition-delegation--behavior)
7. [Equality, Identity & Immutability](#7-equality-identity--immutability)
8. [Generics in Object-Oriented Design](#8-generics-in-object-oriented-design)
9. [Delegates, Events & the Observer Model](#9-delegates-events--the-observer-model)
10. [Object Lifetime, Ownership & Resources](#10-object-lifetime-ownership--resources)
11. [Cohesion, Coupling & Separation of Concerns](#11-cohesion-coupling--separation-of-concerns)
12. [Design Patterns](#12-design-patterns)
13. [Testability & Design](#13-testability--design)
14. [Behavioral Subtyping & Contracts](#14-behavioral-subtyping--contracts)
15. [Robust API Design](#15-robust-api-design)
16. [Contract Evolution & Versioning](#16-contract-evolution--versioning)
17. [Domain Modeling](#17-domain-modeling)
18. [Persistence & Object Models](#18-persistence--object-models)
19. [Thread-Safe Object Design](#19-thread-safe-object-design)
20. [Performance & Memory Considerations](#20-performance--memory-considerations)
21. [Refactoring Object-Oriented Code](#21-refactoring-object-oriented-code)
22. [Common Design Problems](#22-common-design-problems)
23. [Evaluating Object-Oriented Designs](#23-evaluating-object-oriented-designs)
24. [Limits of OOP & Paradigm Choice](#24-limits-of-oop--paradigm-choice)
25. [Dependency Direction & Architectural Boundaries](#25-dependency-direction--architectural-boundaries)
26. [Local Objects vs Distributed Services](#26-local-objects-vs-distributed-services)
27. [Public API & Framework Design](#27-public-api--framework-design)
28. [Code Reading & Debugging](#28-code-reading--debugging)
29. [Scenario-Based Interviews](#29-scenario-based-interviews)

---

## 1. OOP Fundamentals

**Q1.1 [J]** What is object-oriented programming, and what kinds of problems does it solve well?

- **Q1.1.1:** What kinds of problems does OOP not solve well?
- **Q1.1.2:** When would you choose a procedural or functional approach instead?

**Q1.2 [J]** What is the difference between a class and an object?

**Q1.3 [J–M]** What are state, behavior, and identity in an object, and how do they relate to each other?

- **Q1.3.1:** Which of the three is optional depending on the kind of object, and when?

**Q1.4 [J–M]** What are the four pillars of object-oriented programming, and what does each one actually achieve in a design?

- **Q1.4.1:** Give an example of each pillar from a system you have worked on.

**Q1.5 [M]** What is the difference between encapsulation and abstraction, and how do they depend on each other?

- **Q1.5.1:** Can you have one without the other? Give an example.
- **Q1.5.2:** Describe a case where encapsulation without abstraction causes maintenance pain.

**Q1.6 [M]** What is the difference between inheritance and composition, and when would you pick one over the other?

- **Q1.6.1:** What signals in a design tell you inheritance is the wrong choice?

**Q1.7 [M]** What is polymorphism, and how does C# implement it?

- **Q1.7.1:** What are the two kinds of polymorphism, and how does each resolve at runtime?
- **Q1.7.2:** What is the difference between method overloading and method overriding?

**Q1.8 [M]** What is the difference between association, aggregation, and composition?

- **Q1.8.1:** How do object lifetimes differ between these relationships?

**Q1.9 [M]** What is the difference between an is-a relationship and a has-a relationship, and how do they map to inheritance and composition?

- **Q1.9.1:** Where does an is-a relationship break down in a real system?

---

## 2. Encapsulation & Abstraction

**Q2.1 [J]** What is encapsulation, and why does it matter?

**Q2.2 [M]** What are access modifiers in C#, and when would you use each?

- **Q2.2.1:** What is the difference between `internal`, `private`, and `protected`?

**Q2.3 [M]** What is an invariant in a class, and how do you protect one?

**Q2.4 [S]** How would you design a class so it can never enter an invalid state?

- **Q2.4.1:** What do you do when deserialization bypasses the constructor?
- **Q2.4.2:** What do you do when an ORM needs to set properties that should be private?

**Q2.5 [S]** Why do mutable collections exposed through properties break encapsulation, and how would you expose a collection safely?

- **Q2.5.1:** What about a mutable object member — how is that different from a collection?
- **Q2.5.2:** What is defensive copying, and when is it worth the performance cost?

**Q2.6 [S]** What is a leaky abstraction, and how would you recognize one during code review?

- **Q2.6.1:** When is a leaky abstraction acceptable?

**Q2.7 [S]** What is the difference between hiding implementation details and hiding behavior?

- **Q2.7.1:** Which one breaks encapsulation more often in practice, and why?

**Q2.8 [S]** What is a god object, and what problems does it cause?

- **Q2.8.1:** How would you recognize one before it becomes a problem?

**Q2.9 [S]** What is an anemic domain model, and when is it appropriate versus when is it a design smell?

**Q2.10 [L]** How would you decide whether a class has too many responsibilities, and what evidence would you collect?

**Q2.11 [A]** How do you balance encapsulation against framework and ORM requirements that force you to expose public setters or parameterless constructors?

---

## 3. Inheritance & Polymorphism

**Q3.1 [J]** What is inheritance, and when is it appropriate?

**Q3.2 [M]** What is the difference between a base class and a derived class?

**Q3.3 [M]** What is method overriding, and what does the `virtual` keyword enable?

**Q3.4 [M]** What is the difference between `virtual`, `abstract`, `override`, `sealed`, and `new` in C#?

- **Q3.4.1:** What happens when a method hidden with `new` is called through a base class reference?
- **Q3.4.2:** When is `sealed` the right call for a class or method?

**Q3.5 [S]** What is the fragile base class problem, and how would you detect it in a codebase?

- **Q3.5.1:** How would you fix a fragile base class without rewriting the hierarchy?

**Q3.6 [S]** What does compile-time type versus runtime type mean, and how does it affect method dispatch?

**Q3.7 [S]** Why is calling a virtual method from a constructor dangerous?

- **Q3.7.1:** What is the state of the derived object when the base constructor calls the overridden method?
- **Q3.7.2:** How would you restructure initialization to avoid this problem?

**Q3.8 [S]** What is the constructor execution order in an inheritance chain?

**Q3.9 [L]** What signals tell you a deep inheritance hierarchy needs to be refactored?

- **Q3.9.1:** How would you modernize it incrementally without a rewrite?

---

## 4. Type Conversion & Pattern Matching

**Q4.1 [J]** What is upcasting, and what is downcasting?

**Q4.2 [M]** What is the difference between `is`, `as`, and an explicit cast in C#, and when would you use each?

- **Q4.2.1:** What does each of these operations cost at runtime?

**Q4.3 [M]** Why is a downcast often a design smell?

- **Q4.3.1:** When is a downcast legitimate?

**Q4.4 [S]** How does pattern matching replace type checks, and what does it change about the design?

- **Q4.4.1:** When would you still prefer polymorphism over pattern matching?

**Q4.5 [S] (Scenario)** A downcast that works in tests throws `InvalidCastException` in production when the type comes from a plugin. How would you remove the unsafe assumption and prevent it structurally?

---

## 5. Interface Design

**Q5.1 [M]** What is the difference between an interface and an abstract class, and when would you choose one over the other?

**Q5.2 [M]** When should you create an interface, and what is the cost of creating one for every class?

**Q5.3 [S]** What are small, cohesive interfaces, and why do they matter?

- **Q5.3.1:** How would you split an interface with ten methods when most implementers use only three?

**Q5.4 [S]** What is explicit interface implementation in C#, and when is it useful?

**Q5.5 [S]** Does C# support multiple inheritance, and how do interfaces differ from class inheritance in this regard?

**Q5.6 [S]** What are default interface members in C#, and when would you use one instead of creating a new interface?

- **Q5.6.1:** What are the limitations of default interface members?

**Q5.7 [S]** What is a covariant return type in C#, and when would you use one?

**Q5.8 [L]** How would you evolve a public interface without breaking existing implementers?

- **Q5.8.1:** What is a backward-compatible change to an interface, and what counts as a breaking change?
- **Q5.8.2:** How do default interface members help with versioning, and when are they not enough?
- **Q5.8.3:** A new member is added to a public interface and breaks external implementers. How would you evolve the contract safely?

**Q5.9 [A]** A public SDK needs stable extension points. How would you choose between interfaces, abstract classes, delegates, and composition?

---

## 6. Composition, Delegation & Behavior

**Q6.1 [M]** What is composition over inheritance, and what does it improve about a design?

- **Q6.1.1:** Give an example where composition improves a design you have worked with.

**Q6.2 [S]** What is delegation, and how does it differ from composition?

**Q6.3 [S]** When would you replace an inheritance relationship with delegation, and how would you preserve behavior during the refactor?

**Q6.4 [S]** How do you represent behavior in an object-oriented design — interface, abstract class, or delegate?

- **Q6.4.1:** What does each option cost in terms of complexity and testability?

**Q6.5 [L]** How would you design a system where behavior varies by composition rather than by subclassing?

---

## 7. Equality, Identity & Immutability

**Q7.1 [J]** What is the difference between reference equality and value equality?

**Q7.2 [M]** What is the `Equals`/`GetHashCode` contract, and what happens if you break it?

- **Q7.2.1:** When would you override `Equals` and `GetHashCode`, and what about `==` and `!=`?
- **Q7.2.2:** What is the interaction between `Equals`, `GetHashCode`, and `IEquatable<T>`?

**Q7.3 [S] (Scenario)** A type used as a dictionary key has a mutable property included in `GetHashCode`. Lookups intermittently fail for keys that are present. What is happening, how would you detect it in production, and how would you prevent it structurally?

**Q7.4 [S]** How do you define equality across an inheritance hierarchy while keeping the contract symmetric?

**Q7.5 [S]** What makes a type immutable?

- **Q7.5.1:** What about a type that holds a collection?
- **Q7.5.2:** What about a type that holds another mutable object?

**Q7.6 [S]** What is defensive copying, and when is it necessary?

- **Q7.6.1:** What is the performance cost, and how would you decide it is worth paying?

**Q7.7 [S]** How do records change equality semantics in C#?

- **Q7.7.1:** What happens with a record that contains a list member?

**Q7.8 [S]** How would you model identity separately from value equality in a domain model?

**Q7.9 [S]** What does a value object need for correctness?

**Q7.10 [L]** When would you deliberately make a type not value-equal, even when a record makes it easy?

---

## 8. Generics in Object-Oriented Design

**Q8.1 [M]** What are generic classes and interfaces, and why are they better than using `object`?

**Q8.2 [M]** What are generic constraints, and when would you add one?

**Q8.3 [S]** What is covariance and contravariance in C# generics?

- **Q8.3.1:** Why can't `IList<T>` be covariant?
- **Q8.3.2:** Give an example of covariance and contravariance from the BCL.

**Q8.4 [S]** How do generic constraints affect substitutability?

**Q8.5 [S]** When would you use a generic type versus an interface versus a base class?

**Q8.6 [A]** How do you design a generic abstraction that survives evolution without breaking consumers?

---

## 9. Delegates, Events & the Observer Model

**Q9.1 [M]** What is a delegate in C#, and how does it differ from an interface?

- **Q9.1.1:** When would you use a delegate instead of an interface?

**Q9.2 [M]** What is the observer pattern, and how does C#'s `event` keyword implement it?

**Q9.3 [S]** What is the difference between an `event` and a public delegate field?

**Q9.4 [S] (Scenario)** A long-lived singleton publishes an event, and short-lived subscribers subscribe on construction without unsubscribing. After a few days, memory has grown to several gigabytes. How would you find the leak in production, and how would you fix it?

- **Q9.4.1:** What are `WeakEventManager` and weak references, and when would you reach for them?
- **Q9.4.2:** How would you design an event system that does not leak by construction?

**Q9.5 [S]** How do you handle a handler that throws an exception inside a multicast delegate?

- **Q9.5.1:** What happens when an `async void` event handler throws?

**Q9.6 [S]** What is the lifetime contract between a publisher and its subscribers?

**Q9.7 [L]** When would you use `IObservable<T>` or channels instead of events?

---

## 10. Object Lifetime, Ownership & Resources

**Q10.1 [M]** What is `IDisposable`, and what does the `using` statement do?

**Q10.2 [M]** What is the difference between disposal and finalization?

**Q10.3 [S]** What is the dispose pattern, and why call `GC.SuppressFinalize`?

**Q10.4 [S]** If a disposable object is passed into a method, who owns it and who is responsible for disposing it?

- **Q10.4.1:** How would you document ownership so the next maintainer cannot get it wrong?

**Q10.5 [S]** What is a captive dependency, and how does it manifest in production?

**Q10.6 [S]** What happens if a singleton captures a scoped disposable dependency, and what is the symptom?

**Q10.7 [S]** What is `SafeHandle`, and why is it preferred over a finalizer?

**Q10.8 [S] (Scenario)** A service intermittently throws `ObjectDisposedException` after a dependency is shared across scopes. How would you trace the ownership model, and what is the correct design?

**Q10.9 [S]** What is the ownership model for a dependency that outlives its consumer?

**Q10.10 [S]** How do you avoid resource leaks in an object graph with shared dependencies?

**Q10.11 [L]** What is your rule for ownership of disposable resources across a codebase, and how do you enforce it in review?

---

## 11. Cohesion, Coupling & Separation of Concerns

**Q11.1 [M]** What is cohesion and what is coupling, and how does each affect maintainability?

**Q11.2 [M]** What is separation of concerns, and how would you detect a violation?

**Q11.3 [S]** What is the difference between low coupling and no coupling?

- **Q11.3.1:** When is coupling actually good?

**Q11.4 [S]** What is dependency injection, and how does it improve testability?

- **Q11.4.1:** What does dependency injection not solve?

**Q11.5 [S]** What is a composition root, and why does it matter?

**Q11.6 [S] (Scenario)** A service has fifteen constructor dependencies, and every change touches the constructor. What does this indicate about the design?

- **Q11.6.1:** How would you identify new responsibility boundaries?
- **Q11.6.2:** How would you split the class without breaking existing callers?

**Q11.7 [L]** How do you measure cohesion and coupling in practice rather than relying on intuition?

**Q11.8 [A]** How do you keep a domain model pure when frameworks and ORMs push for leaks?

---

## 12. Design Patterns

**Q12.1 [M]** What is the factory pattern, and when would you use it?

**Q12.2 [M]** What is the strategy pattern, and when would you use it?

**Q12.3 [M]** What is the decorator pattern, and when would you use it instead of inheritance?

**Q12.4 [M]** What is the adapter pattern, and when is it the right call?

**Q12.5 [M]** What is the observer pattern, and when would you use it?

**Q12.6 [S]** What is the difference between the strategy pattern and the state pattern?

**Q12.7 [S]** What is the difference between the factory method pattern and the abstract factory pattern?

**Q12.8 [S]** What is the difference between a facade and an adapter?

**Q12.9 [S]** What is the repository pattern, and when does it help versus when does it hurt?

**Q12.10 [S]** What is the unit of work pattern, and what problem does it solve?

**Q12.11 [S]** What is the specification pattern, and when would you use one?

**Q12.12 [S] (Scenario)** A teammate proposes a design pattern for every problem, and the codebase becomes unreadable. How would you push back, and what conventions would you establish?

**Q12.13 [L]** Which patterns have you used, and what problem did each solve?

- **Q12.13.1:** Which patterns have you removed from a codebase, and why?

---

## 13. Testability & Design

**Q13.1 [M]** Why does object-oriented design affect testability?

**Q13.2 [S]** What makes a class easy to test, and what makes it hard?

**Q13.3 [S]** What is the difference between a stub, a fake, and a mock, and when would you use each?

**Q13.4 [S]** What is an implementation-coupled test, and how would you detect one?

- **Q13.4.1:** How would you fix a test suite that breaks on every internal refactoring?

**Q13.5 [S] (Scenario)** A test suite mocks nearly every method and breaks after any internal refactoring, and developers avoid touching the class as a result. What does this reveal about the object boundaries, and how would you restructure them?

**Q13.6 [S]** How would you test a class that depends on `DateTime.UtcNow`?

- **Q13.6.1:** What about `Guid.NewGuid()`?
- **Q13.6.2:** What about the file system?

**Q13.7 [S]** How would you test a class that has a private method containing complex logic?

- **Q13.7.1:** Would you make the method public? What alternatives do you have?

**Q13.8 [L]** What is your rule for when a class should be testable in isolation versus when tests should go through a public API?

---

## 14. Behavioral Subtyping & Contracts

**Q14.1 [S]** What are preconditions and postconditions, and how do they interact with inheritance?

**Q14.2 [S]** Can a derived class strengthen a precondition or weaken a postcondition?

- **Q14.2.1:** What about throwing a more general exception than the base declares, or a more specific one?

**Q14.3 [S]** What is an invariant in an inheritance hierarchy, and who is responsible for maintaining it?

**Q14.4 [S]** What does substitutability require beyond matching method signatures?

- **Q14.4.1:** What about side effects?
- **Q14.4.2:** What about nullability?

**Q14.5 [S] (Scenario)** One implementation of an interface ignores `CancellationToken`, and another throws `OperationCanceledException` after committing data. How would you define a substitutable cancellation contract?

- **Q14.5.1:** How would you enforce and test it?

**Q14.6 [A]** How would you enforce behavioral subtyping across a large codebase?

---

## 15. Robust API Design

**Q15.1 [S]** What does "valid by construction" mean, and how would you apply it to a domain entity?

- **Q15.1.1:** How does that differ from applying it to a DTO?

**Q15.2 [S]** What is Command-Query Separation, and when would you violate it deliberately?

**Q15.3 [S]** What is a fluent API, and what are its trade-offs?

- **Q15.3.1:** When would you avoid designing a fluent API?

**Q15.4 [S]** What is the difference between a mutable and an immutable API, and how does the choice affect consumers?

**Q15.5 [S]** How would you design a class so callers cannot misuse it?

- **Q15.5.1:** Give a concrete example from your experience.

**Q15.6 [S]** How do you design async contracts for a class, and how does cancellation affect the design?

**Q15.7 [L]** What is your API design checklist for a new public class?

---

## 16. Contract Evolution & Versioning

**Q16.1 [S]** What is a backward-compatible change to an interface, and what counts as a breaking change?

**Q16.2 [S]** How do default interface members help versioning?

- **Q16.2.1:** What are their limitations, both at runtime and for consumers?

**Q16.3 [S]** What is a covariant return type in C#, and when would you use one?

**Q16.4 [S]** What is the fragile base class problem, and how do you avoid it?

**Q16.5 [S] (Scenario)** A new member is added to a public interface and breaks many implementers, some of them external. How would you evolve the contract safely?

- **Q16.5.1:** What role would default interface members, a new interface, or an adapter play in your plan?

**Q16.6 [L]** What is your deprecation and migration strategy for a public type, and how do you track adoption?

**Q16.7 [A] (Scenario)** You own a public SDK across multiple versions with external consumers. How do you evolve it without breaking consumers who cannot upgrade on your schedule?

---

## 17. Domain Modeling

**Q17.1 [M]** What is an entity and what is a value object, and how do they differ in identity and equality?

**Q17.2 [M]** What is an aggregate, and what are aggregate boundaries?

**Q17.3 [S]** How do you choose an aggregate boundary?

- **Q17.3.1:** What happens if an aggregate is too large?
- **Q17.3.2:** What happens if it is too small?

**Q17.4 [S]** What is an invariant in a domain model, and how would you protect it across an aggregate?

**Q17.5 [S]** What is a domain service, and when does behavior not belong to a single object?

**Q17.6 [S]** How would you model a domain where a rule spans multiple entities?

**Q17.7 [S] (Scenario)** You need to model money with a currency and value equality. Would you use a class, struct, or record, and what invariants would you enforce?

**Q17.8 [S]** How would you model a state machine so that adding a new state is caught at compile time?

**Q17.9 [L]** What is your rule for distinguishing value objects from entities in a domain model?

---

## 18. Persistence & Object Models

**Q18.1 [S]** What is persistence ignorance, and why is it valuable?

**Q18.2 [S]** How do ORMs constrain object design, and what do they force you to expose?

**Q18.3 [S]** Should the domain model be the same as the persistence model?

- **Q18.3.1:** What are the trade-offs of using a separate persistence model?

**Q18.4 [S] (Scenario)** Your domain model uses private setters, value objects, and no parameterless constructors, and the ORM cannot map it without hacks. What are your options?

- **Q18.4.1:** How would you preserve invariants when deserializing?
- **Q18.4.2:** How would you map between domain and persistence models, and what does it cost in performance?

**Q18.5 [S]** How would you map a domain model with private setters and no parameterless constructor without weakening the invariants?

**Q18.6 [S]** When would you introduce a separate persistence model instead of mapping the domain model directly?

**Q18.7 [L]** What is your rule for domain models versus persistence models in a codebase?

---

## 19. Thread-Safe Object Design

**Q19.1 [S]** What is a thread-safe object, and what contract must it publish?

**Q19.2 [S]** What is the difference between thread-safe, thread-compatible, and not-thread-safe, and how would you document each?

**Q19.3 [S]** What is safe publication, and what does the memory model require?

**Q19.4 [S] (Scenario)** A singleton with mutable state returns inconsistent results under load, and restarting fixes it temporarily. What is happening, and how would you make it safe?

- **Q19.4.1:** What are the trade-offs between immutability, locking, and partitioning for this case?
- **Q19.4.2:** How would you prevent this structurally rather than fixing the instance?

**Q19.5 [S] (Scenario)** Many requests contend on one shared mutable object, and throughput is limited by lock contention. What are your options, and what would you measure before choosing?

**Q19.6 [S]** What is the difference between using a lock and using an immutable snapshot, and when would you choose each?

**Q19.7 [L]** How would you document thread-safety guarantees on a public type?

---

## 20. Performance & Memory Considerations

**Q20.1 [S]** When would you choose a class, a struct, or a record in C#?

- **Q20.1.1:** How does the choice affect the object model?

**Q20.2 [S]** What is boxing, and how does it affect object-oriented design?

**Q20.3 [S]** How do virtual and interface dispatch affect performance?

- **Q20.3.1:** When would you measure before changing the object model?

**Q20.4 [S] (Scenario)** A calculation creates millions of small class instances and causes heavy garbage collection. What are your options?

- **Q20.4.1:** When would structs or pooling help?
- **Q20.4.2:** What trade-offs would you evaluate?

**Q20.5 [S] (Scenario)** Profiling shows virtual dispatch inside a hot loop. What evidence would you require before changing the design?

**Q20.6 [S]** How does object graph size affect memory pressure, and how would you detect a problem?

**Q20.7 [S]** What is the cost of loading a large object graph, and how would you reduce it without exposing invalid partial objects?

**Q20.8 [S]** What are the common causes of object retention in object-oriented code?

- **Q20.8.1:** Consider event handlers, caches, static collections, and closures.

**Q20.9 [S]** How would you find the GC root path for a retained object?

**Q20.10 [S]** What is a finalizer, and when is it a problem?

- **Q20.10.1:** What happens if a finalizer blocks?

**Q20.11 [L]** How do you balance readability against performance in an object model?

**Q20.12 [A]** How do you design object lifetimes for a system that requires both high throughput and low latency?

---

## 21. Refactoring Object-Oriented Code

**Q21.1 [S] (Scenario)** An `Order` class validates input, calculates discounts, persists itself, charges a card, and sends email. How would you refactor it?

- **Q21.1.1:** What are the new responsibilities?
- **Q21.1.2:** What tests do you need before starting?
- **Q21.1.3:** How do you preserve behavior during the refactor?

**Q21.2 [S]** How would you replace a conditional with polymorphism, and when would that be the wrong choice?

**Q21.3 [S]** How would you replace inheritance with delegation while preserving behavior?

**Q21.4 [S]** How would you encapsulate a collection that is currently exposed as a public property?

**Q21.5 [S]** What are characterization tests, and why are they useful during refactoring?

**Q21.6 [S]** How would you refactor a deep inheritance hierarchy incrementally?

**Q21.7 [S]** What is Extract Class, and when would you apply it?

**Q21.8 [S]** How would you break a dependency cycle between two classes?

**Q21.9 [S] (Scenario)** A class inherits from a base class only to reuse two helper methods. What would you change?

**Q21.10 [S] (Scenario)** A growing switch statement handles payment types, and new providers are added frequently. Would you use polymorphism, composition, or keep the switch?

- **Q21.10.1:** What signals tell you it is time to change the design?

**Q21.11 [L]** What is your playbook for modernizing a legacy object model without a full rewrite?

---

## 22. Common Design Problems

**Q22.1 [S]** What is a god object, and how would you break one apart?

**Q22.2 [S]** What is a deep inheritance hierarchy, and why is it a problem?

**Q22.3 [S]** What is feature envy, and how would you fix it?

**Q22.4 [S]** What is an anemic domain model, and when is it acceptable?

**Q22.5 [S]** What is excessive indirection, and how would you detect it?

**Q22.6 [S]** What is premature abstraction, and how would you detect it?

**Q22.7 [S]** What is the difference between a useful abstraction and a useless one?

**Q22.8 [S] (Scenario)** A design follows SOLID but requires navigating dozens of tiny classes for one workflow, and new developers take weeks to onboard. How would you simplify it without over-correcting into an under-engineered design?

**Q22.9 [L]** How would you identify over-engineering during a code review, and what questions would you ask the author?

---

## 23. Evaluating Object-Oriented Designs

**Q23.1 [S]** What makes a design changeable?

**Q23.2 [S]** What makes a design understandable?

**Q23.3 [S]** What makes a design testable?

**Q23.4 [S]** What is the runtime and operational cost of an abstraction?

**Q23.5 [S]** How would you evaluate a design without running it?

- **Q23.5.1:** What questions would you ask the author?

**Q23.6 [S]** What are the signals of an over-engineered design, and what are the signals of an under-engineered one?

**Q23.7 [L]** How do you balance changeability, understandability, and performance in a design?

**Q23.8 [A]** How do you evaluate an object model across a large system?

---

## 24. Limits of OOP & Paradigm Choice

**Q24.1 [S]** When is procedural design better than object-oriented design?

**Q24.2 [S]** When is functional design better than object-oriented design?

**Q24.3 [S]** When is data-oriented design a better fit?

**Q24.4 [S]** What are the limits of inheritance, interfaces, and encapsulation?

**Q24.5 [S]** When would you choose simple concrete types over abstraction?

**Q24.6 [S] (Scenario)** A high-throughput component would be simpler as a data pipeline than as an object model. Would you keep the object model, and how would you decide?

**Q24.7 [S]** What are the signs that an object-oriented model is fighting the domain?

**Q24.8 [L]** How do you decide when to stop abstracting?

**Q24.9 [L]** How do you choose the primary paradigm for a new system?

**Q24.10 [A]** How do you evaluate a mixed-paradigm design?

---

## 25. Dependency Direction & Architectural Boundaries

**Q25.1 [S]** What is the difference between a stable dependency and a volatile one, and why does the direction of dependencies matter?

**Q25.2 [S]** What is a consumer-focused contract, and how does it differ from a provider-focused one?

**Q25.3 [S]** What is a layered architecture, and what is the direction of dependencies between layers?

- **Q25.3.1:** What breaks if you reverse the direction of a dependency?

**Q25.4 [S]** What is Clean Architecture or Hexagonal Architecture, and what problem does it solve?

**Q25.5 [S]** How do you keep domain code independent of infrastructure concerns?

**Q25.6 [S]** What is an architecture test, and how would you write one that catches a layer violation?

**Q25.7 [S]** What is a bounded context, and how does it relate to an object model?

**Q25.8 [S]** What is an anti-corruption layer, and when would you use one?

**Q25.9 [S]** Two bounded contexts use different meanings for `Customer`. Should they share a class library?

- **Q25.9.1:** What if they are in the same service?

**Q25.10 [L]** What is your rule for introducing a new abstraction?

**Q25.11 [L]** How do you keep a large codebase's dependency graph acyclic?

**Q25.12 [A]** How do you govern dependency direction across many teams and services?

---

## 26. Local Objects vs Distributed Services

**Q26.1 [S]** What are the fundamental differences between a local method call and a remote call?

- **Q26.1.1:** Which failure modes does a local abstraction hide that a remote call must expose?

**Q26.2 [S]** What are the fallacies of distributed computing, and how does each affect object design?

**Q26.3 [S]** What is a service contract, and what must it include that a local interface does not?

**Q26.4 [S]** How do you design for partial failure?

**Q26.5 [S]** What is idempotency, and why does it matter at a service boundary?

**Q26.6 [S]** How do you model a remote call that could time out, and what does the caller do?

**Q26.7 [S] (Scenario)** A remote service is hidden behind an interface that looks like a local repository, and callers do not handle timeouts or retries. What failure modes are missing from the contract, and how would you redesign it?

- **Q26.7.1:** What would you share with callers instead of a local-looking repository interface?

**Q26.8 [L]** What rules do you set for modeling objects and contracts across service boundaries?

---

## 27. Public API & Framework Design

**Q27.1 [S]** What makes a stable extension point, and what makes one unstable?

**Q27.2 [S]** Inheritance versus composition for extensibility — how would you choose?

- **Q27.2.1:** What about interfaces?
- **Q27.2.2:** What about delegates?

**Q27.3 [S]** How do you version a framework's extension points?

**Q27.4 [S]** What is the difference between a public and a protected member in a framework?

- **Q27.4.1:** When would you add a protected virtual member?
- **Q27.4.2:** When would you seal a type?

**Q27.5 [S]** How do you design a plugin architecture, and what is the isolation model?

**Q27.6 [L]** What is your checklist for a framework's public API?

**Q27.7 [A]** You are designing a public SDK. How do you choose extension points that will remain stable across versions?

---

## 28. Code Reading & Debugging

For each snippet: state what the code does, identify what is wrong or risky, and propose the fix.

**Q28.1 [S] (Code)** What is wrong with this hierarchy, and how would you remodel it?

```csharp
class Bird { public virtual void Fly() { } }
class Penguin : Bird { public override void Fly() => throw new NotSupportedException(); }
```

- **Q28.1.1:** How would you evolve the design without breaking existing callers?

**Q28.2 [S] (Code)** What happens when this code runs, and what is the underlying problem?

```csharp
class Base { public Base() { Initialize(); } public virtual void Initialize() { } }
class Derived : Base { private int _value; public override void Initialize() { _value = 42; } }
```

- **Q28.2.1:** What is the state of `_value` when `Initialize` runs?
- **Q28.2.2:** How would you restructure the initialization?

**Q28.3 [S] (Code)** What does this code print, and why?

```csharp
class A { public void M() => Console.WriteLine("A"); }
class B : A { public new void M() => Console.WriteLine("B"); }
A a = new B();
a.M();
```

- **Q28.3.1:** What would change if `M` were `virtual` in `A` and `override` in `B`?

**Q28.4 [S] (Code)** What is wrong with this class from an encapsulation standpoint, and how would you fix it?

```csharp
class Order {
    public Guid Id { get; set; }
    public List<Line> Lines { get; set; } = new();
    public void AddLine(Line l) => Lines.Add(l);
    public decimal Total() => Lines.Sum(l => l.Price);
}
```

- **Q28.4.1:** How would you expose the lines safely if consumers need to read them?

**Q28.5 [S] (Code)** What contract is being broken here, and what does the output show?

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

- **Q28.5.1:** How would you detect other instances of this bug in a codebase?
- **Q28.5.2:** What is the design rule that prevents it?

**Q28.6 [S] (Code)** What is wrong with this interface, and how would you redesign it?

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

- **Q28.6.1:** Which methods belong together, and which don't?

**Q28.7 [S] (Code)** What is wrong with this code, and how would you fix it?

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

**Q28.8 [S] (Code)** What is the risk in this subscriber class, and how would you fix it?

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

- **Q28.8.1:** What would you change in `Subscriber` to make unsubscription possible and safe?
- **Q28.8.2:** What would you change in `Publisher` to make leaks less likely by construction?

---

## 29. Scenario-Based Interviews

Long-form scenarios for a 20–40 minute interview conversation. Each opens with a realistic situation; follow-ups explore diagnosis, trade-offs, and prevention.

**Q29.1 [S] (Scenario)** An `Order` class validates input, calculates discounts, persists itself, charges a card, and sends email. It is 2,000 lines and every change breaks something.

*Short alternative (optional):* "Tell me about the worst god class you've had to work with — how did you take it apart?"

- **Q29.1.1:** How would you identify the responsibilities?
- **Q29.1.2:** How would you split them?
- **Q29.1.3:** How do you preserve behavior during the refactor?
- **Q29.1.4:** What tests do you need before you start?
- **Q29.1.5:** How do you sequence the change without stopping delivery?

**Q29.2 [S] (Scenario)** A `Penguin` derives from `Bird`, but `Fly()` throws `NotSupportedException`. Callers are surprised, and the bug was found in production.

- **Q29.2.1:** What's the design flaw?
- **Q29.2.2:** How would you remodel the types?
- **Q29.2.3:** What about a `Duck` that swims, or a `Sparrow` that flies?
- **Q29.2.4:** How would you evolve this without breaking existing callers?
- **Q29.2.5:** What would you add to the code review process to catch this class of issue earlier?

**Q29.3 [S] (Scenario)** A base class constructor calls a virtual method that a derived class overrides. The derived class's fields are still null when the override runs, and the application throws intermittently in production.

- **Q29.3.1:** Why does this happen?
- **Q29.3.2:** How would you restructure initialization?
- **Q29.3.3:** What is the general rule?
- **Q29.3.4:** How would you detect this pattern across a codebase?

**Q29.4 [S] (Scenario)** A singleton publishes an event, and transient subscribers subscribe on construction and never unsubscribe. Memory reaches 4 GB after a few days, and the invocation list holds tens of thousands of entries.

- **Q29.4.1:** Why does this leak?
- **Q29.4.2:** How would you find it in production — what dump analysis shows the root path?
- **Q29.4.3:** How would you fix it if you can change the publisher?
- **Q29.4.4:** How would you design an event system that does not leak by construction?
- **Q29.4.5:** What if you cannot change the publisher?

**Q29.5 [S] (Scenario)** An object is stored in a `HashSet<T>`. After a property changes, `Contains` returns false. The object is still there, but unreachable.

- **Q29.5.1:** What contract was broken?
- **Q29.5.2:** How would you fix it?
- **Q29.5.3:** How would you detect other instances of this bug in a codebase?
- **Q29.5.4:** What is the design rule that prevents it?

**Q29.6 [S] (Scenario)** A singleton with mutable state returns inconsistent results under load, and restarting the process fixes it temporarily.

- **Q29.6.1:** What is happening?
- **Q29.6.2:** How would you confirm the diagnosis?
- **Q29.6.3:** What are your options for making it safe, and what are the trade-offs?
- **Q29.6.4:** How would you prevent it structurally rather than fixing the instance?

**Q29.7 [S] (Scenario)** A service intermittently throws `ObjectDisposedException` after a dependency is shared across scopes.

- **Q29.7.1:** What is the ownership model here?
- **Q29.7.2:** How would you trace it?
- **Q29.7.3:** What is the correct design?
- **Q29.7.4:** How would you prevent it in the future?

**Q29.8 [S] (Scenario)** A payment service has a growing switch for payment types, and new providers are added monthly. Every addition risks breaking existing code.

- **Q29.8.1:** Would you use polymorphism, composition, or keep the switch?
- **Q29.8.2:** What signals tell you to change now versus later?
- **Q29.8.3:** How would you introduce the change safely?
- **Q29.8.4:** What about the existing tests?

**Q29.9 [S] (Scenario)** An interface has ten methods, but most implementations use only three, and consumers mock the whole interface in tests.

- **Q29.9.1:** What's wrong with the design?
- **Q29.9.2:** How would you split it?
- **Q29.9.3:** How would you migrate existing implementations?
- **Q29.9.4:** What if it's a public interface with external implementers?

**Q29.10 [S] (Scenario)** A service has fifteen constructor dependencies, and every change touches the constructor.

- **Q29.10.1:** What does this indicate about the design?
- **Q29.10.2:** How would you identify new responsibility boundaries?
- **Q29.10.3:** How would you split the class without breaking callers?
- **Q29.10.4:** How would you handle the tests during the change?

**Q29.11 [S] (Scenario)** A team creates an interface for every class, including DTOs and value objects. There are 500 interfaces, each with a single implementation.

- **Q29.11.1:** Which interfaces would you keep, and which would you delete?
- **Q29.11.2:** What is the cost of the current approach beyond visual noise?
- **Q29.11.3:** How would you introduce the change without a mass refactor?

**Q29.12 [S] (Scenario)** A remote service is hidden behind an interface that looks like a local repository, and callers do not handle timeouts or retries. Production incidents are frequent.

- **Q29.12.1:** What failure modes are missing from the contract?
- **Q29.12.2:** How would you redesign the interface so callers are forced to consider those failures?
- **Q29.12.3:** What would you share with callers instead of a local-looking repository interface?
- **Q29.12.4:** What about existing code that already uses the local-looking interface?

**Q29.13 [S] (Scenario)** A test suite mocks nearly every method and breaks after any internal refactoring. Developers avoid touching the class.

- **Q29.13.1:** What does this reveal about test boundaries and about the design?
- **Q29.13.2:** How would you restructure the object boundaries?
- **Q29.13.3:** What tests would you keep, and what would you replace?
- **Q29.13.4:** How would you migrate without losing coverage during the transition?

**Q29.14 [S] (Scenario)** The domain model uses private setters, value objects, and no parameterless constructors. The ORM cannot map it without hacks.

- **Q29.14.1:** What are your options?
- **Q29.14.2:** Would you add a separate persistence model, and what does that cost?
- **Q29.14.3:** How would you map between the two?
- **Q29.14.4:** What about performance, and where would you measure?

**Q29.15 [S] (Scenario)** All business logic lives in service classes. Domain objects are DTOs with public getters and setters, and every rule is duplicated.

- **Q29.15.1:** What's wrong with this arrangement?
- **Q29.15.2:** How would you move behavior into the domain?
- **Q29.15.3:** What are the risks of the migration?
- **Q29.15.4:** When would an anemic model actually be acceptable?

**Q29.16 [S] (Scenario)** A deep inheritance hierarchy spans many layers, and changes to a base class break unrelated features.

- **Q29.16.1:** How would you diagnose the problem?
- **Q29.16.2:** How would you modernize incrementally?
- **Q29.16.3:** What would you replace inheritance with?
- **Q29.16.4:** How would you keep behavior the same throughout the refactor?

**Q29.17 [S] (Scenario)** A design follows SOLID but requires navigating dozens of tiny classes for one workflow, and new developers take weeks to understand it.

- **Q29.17.1:** What's wrong?
- **Q29.17.2:** How would you simplify it?
- **Q29.17.3:** What would you keep?
- **Q29.17.4:** How would you avoid over-correcting into an under-engineered design?

**Q29.18 [S] (Scenario)** Many requests contend on one shared mutable object, and throughput is limited by lock contention.

- **Q29.18.1:** What are your options?
- **Q29.18.2:** How would you decide between locking, immutability, partitioning, and redesign?
- **Q29.18.3:** What would you measure to know whether the change helped?
- **Q29.18.4:** How would you introduce the change without destabilizing the system?

**Q29.19 [S] (Scenario)** A downcast works in tests but throws `InvalidCastException` in production. The type comes from a plugin that is not under your control.

- **Q29.19.1:** How would you remove the unsafe assumption?
- **Q29.19.2:** How would you make the contract explicit so plugin authors must express their intent?
- **Q29.19.3:** How would you handle unknown types at runtime?
- **Q29.19.4:** What would you change in the plugin loading and validation process?

**Q29.20 [S] (Scenario)** JSON deserialization creates objects that violate constructor invariants, and invalid state leaks into the domain.

- **Q29.20.1:** How would you preserve valid state across deserialization?
- **Q29.20.2:** What role would a DTO layer play?
- **Q29.20.3:** What role would a custom converter play?
- **Q29.20.4:** What tests would you write to lock down the boundary?

**Q29.21 [S] (Scenario)** A new member is added to a public interface and breaks many implementers, some of them external.

- **Q29.21.1:** How would you evolve the contract safely?
- **Q29.21.2:** What would default interface members give you, and what would they not?
- **Q29.21.3:** When would a new interface be preferable to evolving the existing one?
- **Q29.21.4:** How would you deprecate the old one while external implementers may take a year or more to migrate?

**Q29.22 [S] (Scenario)** A teammate proposes a design pattern for every problem, and the codebase has become unreadable as a result.

- **Q29.22.1:** Where is this approach wrong?
- **Q29.22.2:** How would you push back without being seen as anti-patterns?
- **Q29.22.3:** What patterns would you keep, and what would you simplify?
- **Q29.22.4:** How would you establish a convention that survives past your current team?

---

*End of question bank.*