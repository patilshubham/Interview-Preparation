# Object-Oriented Programming & Design — Interview Question Bank

**Purpose:** A curated interview question bank covering object-oriented programming, object design, and the practical reasoning required to build, evolve, and troubleshoot object models in real systems. Questions progress from fundamentals to architect-level reasoning and use scenarios where they test judgment better than definition-only questions.

**How to use:** Difficulty markers indicate the expected depth: [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. **Scenario** questions describe a realistic engineering situation; **Code** questions ask you to inspect and critique a snippet. Discussion bullets guide the interview without turning every question into a separate numbered follow-up. SOLID principles and architecture governance have their own dedicated question bank; this guide focuses on object design and the decisions those principles influence.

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
26. [Local Objects vs. Distributed Services](#26-local-objects-vs-distributed-services)
27. [Public API & Framework Design](#27-public-api--framework-design)
28. [Code Reading & Debugging](#28-code-reading--debugging)
29. [Scenario-Based Interviews](#29-scenario-based-interviews)

---

## 1. OOP Fundamentals

### Q1.1 [J] — Object-Oriented Programming

**What is object-oriented programming, and what kinds of problems does it solve well?**

- How do objects combine state and behavior, and how can that help manage complexity?
- What kinds of problems can become harder when modeled entirely through interacting objects?
- When might procedural, functional, or data-oriented design be simpler or more effective?

### Q1.2 [J] — Classes and Objects

**What is the difference between a class and an object?**

- What does a class define, and what exists when an instance is created?
- How can two instances of the same class have different state while sharing the same behavior definition?

### Q1.3 [J–M] — State, Behavior, and Identity

**What are state, behavior, and identity in an object, and how do they influence its design?**

- Which of these properties are essential for an entity, and which might be absent or irrelevant for a value object or stateless service?
- How does identity differ from the current state of an object?
- What problems arise when an object's equality semantics do not match the role it plays in the domain?

### Q1.4 [J–M] — The Four OOP Concepts

**What are encapsulation, abstraction, inheritance, and polymorphism, and what practical design problem does each address?**

- Give an example where each concept contributes to a useful design rather than existing only as a language feature.
- How can these concepts be misused—for example, excessive inheritance or abstractions that hide rather than simplify behavior?
- Which OOP concepts are useful even when a design contains little or no inheritance?

### Q1.5 [M] — Encapsulation vs. Abstraction

**How do encapsulation and abstraction differ, and how do they complement each other?**

- Can a type encapsulate its fields while still exposing a confusing or overly detailed API?
- Can an abstraction be useful even when it does not hide every implementation detail?
- Describe a design where inadequate encapsulation or poor abstraction made change difficult.

### Q1.6 [M] — Inheritance vs. Composition

**What is the difference between an *is-a* relationship and a *has-a* relationship, and how should that influence the choice between inheritance and composition?**

- What assumptions must hold for inheritance to be appropriate beyond code reuse?
- What signals suggest that a behavior should be supplied by a collaborator rather than inherited from a base class?
- How do composition and delegation affect testability and the ability to change behavior independently?

### Q1.7 [M] — Polymorphism and Dispatch

**What is polymorphism in C#, and how do overloading, overriding, and interface-based dispatch differ?**

- Which decisions are made at compile time and which depend on the runtime type?
- How can a method call behave differently when an object is accessed through a base-class or interface reference?
- When does polymorphism simplify a design, and when is an explicit switch over a closed set of cases clearer?

### Q1.8 [M] — Object Relationships

**How do association, aggregation, and composition describe relationships between objects, and what do they imply about ownership?**

- How does a reference between two objects differ from a strong ownership relationship?
- When can a composed object outlive its owner, and why is lifetime better understood as a design contract than inferred from a field declaration alone?
- Give examples involving an order and its lines, a service and its dependencies, or a team and its members.

---

## 2. Encapsulation & Abstraction

### Q2.1 [J] — Encapsulation in Practice

**What is encapsulation, and how does it protect an object's correctness as well as hide its implementation?**

- Why should callers request meaningful operations instead of directly manipulating internal state?
- How can encapsulation allow the implementation to change without requiring callers to change?

### Q2.2 [M] — Access Control

**How do C# access modifiers help define an object's public contract and implementation boundary?**

- When would you use `public`, `private`, `protected`, `internal`, `protected internal`, or `private protected`?
- How do assembly boundaries and inheritance affect access?
- Why is making a member public for test convenience often a poor long-term trade-off?

### Q2.3 [M] — Invariants

**What is a class invariant, and how would you keep it true across all supported operations?**

- How should constructors, methods, property setters, and state transitions enforce invariants?
- What is the difference between validating external input and ensuring that a domain object cannot enter an invalid state?
- How would you test invariants at both successful and failing boundaries?

### Q2.4 [S] — Valid Objects and Framework Boundaries

**How would you design a class so every supported creation path produces an object that satisfies its invariants?**

- When should validation happen in a constructor, factory, or domain operation?
- How would you handle deserialization or an ORM that needs to materialize objects without exposing public setters or an unrestricted public constructor?
- Why must you not assume that every serializer invokes the constructor or validates the same invariants?
- How would you revalidate or map data at a boundary without weakening the domain model?

### Q2.5 [S] — Encapsulating Collections and Mutable Members

**Why can exposing a mutable collection through a property break encapsulation, and how would you expose collection data safely?**

- Why is returning `IReadOnlyList<T>` not sufficient if the caller can still access and mutate the underlying collection through another reference?
- How does exposing a mutable object member create a similar but distinct problem?
- When would you use a read-only view, immutable collection, defensive copy, or domain methods such as `AddLine` and `RemoveLine`?
- What performance and memory trade-offs would you evaluate before copying data defensively?

### Q2.6 [S] — Leaky Abstractions

**What is a leaky abstraction, and how would you recognize one during code review?**

- What does it mean when callers must understand internal implementation details to use an abstraction correctly?
- When is exposing an underlying detail acceptable because it is part of the real contract?
- How would you decide whether to improve the abstraction or deliberately make the underlying behavior explicit?

### Q2.7 [S] — Hiding Details vs. Hiding Behavior

**What is the difference between hiding implementation details and hiding behavior?**

- How can an abstraction conceal a surprising side effect, expensive operation, or lifecycle requirement?
- Why can a small, explicit API be safer than a seemingly simple API with hidden behavior?
- Give an example of a design where callers could not predict the consequences of a method call.

### Q2.8 [S] — God Objects and Responsibility Boundaries

**What is a god object, and how would you identify one before it becomes a major maintenance problem?**

- Which signals matter beyond line count, such as unrelated reasons to change, many collaborators, high branching, and broad knowledge of the system?
- How would you identify cohesive responsibility boundaries without splitting every method into a separate class?
- What tests and dependency evidence would you gather before refactoring?

### Q2.9 [S] — Anemic Domain Models

**What is an anemic domain model, and when is it reasonable versus a design smell?**

- When does a data-only model work well, such as for transport DTOs or simple CRUD applications?
- When do duplicated rules in service classes indicate that domain behavior belongs with the state it protects?
- How would you move behavior into a domain model without turning entities into service locators or placing infrastructure logic inside them?

### Q2.10 [L] — Evaluating Responsibility Boundaries

**How would you determine whether a class has too many responsibilities, and what evidence would you collect before splitting it?**

- How do change history, tests, dependency relationships, cohesion, and production behavior help reveal the actual boundaries?
- How would you avoid a split that merely moves complexity into several forwarding classes?
- How would you preserve behavior and migrate callers incrementally?

### Q2.11 [A] — Encapsulation vs. Framework Requirements

**How would you balance strong encapsulation against ORM, serializer, and framework requirements that appear to demand public setters or parameterless constructors?**

- Which framework features can often work with private constructors, backing fields, or constructor binding?
- When would a separate persistence or transport model be worth the mapping cost?
- How would you preserve invariants and test the boundary without making the domain model depend unnecessarily on infrastructure?

---

## 3. Inheritance & Polymorphism

### Q3.1 [J] — Appropriate Inheritance

**What is inheritance in object-oriented programming, and when is it an appropriate relationship rather than just a way to reuse code?**

- What behavioral expectations must a derived type preserve for callers of the base type?
- What warning signs suggest composition would be safer?

### Q3.2 [M] — Overriding and Hiding

**How do `virtual`, `abstract`, `override`, `sealed`, and `new` affect methods in a C# class hierarchy?**

- What happens when a method hidden with `new` is called through a base-class reference?
- How does overriding differ from hiding in runtime dispatch?
- When would sealing a class or override protect an intended design, and when could it unnecessarily constrain consumers?

### Q3.3 [S] — Fragile Base Classes

**What is the fragile base class problem, and how would you recognize it in an existing codebase?**

- How can changes to a base class alter the behavior of derived classes that depend on implementation details?
- How would you reduce the risk without rewriting the entire hierarchy?
- What tests or compatibility checks would you add before evolving a widely used base class?

### Q3.4 [S] — Compile-Time Type vs. Runtime Type

**How do compile-time type and runtime type affect member access and method dispatch?**

- How do virtual methods, hidden members, explicit interface implementations, and casts behave through different references to the same object?
- Why can a successful compile-time check fail at runtime when an unsafe downcast is used?
- How would you make plugin or extension-point contracts safer when the concrete type is outside your control?

### Q3.5 [S] — Virtual Calls During Construction

**Why is calling a virtual method from a constructor risky, and what state can a derived object have when the override runs?**

- Which derived field initializers have run, and which assignments in the derived constructor body have not?
- How can an override expose partially established invariants or call other methods that assume initialization is complete?
- How would you restructure initialization using non-virtual construction logic, factories, or an explicit post-construction operation?

### Q3.6 [L] — Refactoring Deep Inheritance

**What signals indicate that a deep inheritance hierarchy should be refactored, and how would you modernize it incrementally?**

- How would you identify shared behavior that belongs in composition, a collaborator, or a smaller abstraction?
- When are records and pattern matching useful, and when would they incorrectly replace behavioral polymorphism?
- How would characterization tests help preserve behavior during the migration?

---

## 4. Type Conversion & Pattern Matching

### Q4.1 [J] — Upcasting and Downcasting

**What are upcasting and downcasting in C#, and what assumptions does each operation make?**

- Why is an upcast normally safe while a downcast can fail at runtime?
- How does the runtime type determine whether a cast succeeds?

### Q4.2 [M] — `is`, `as`, and Explicit Casts

**How do `is`, `as`, and an explicit cast differ, and when is each the clearest choice?**

- How do they behave when the input is `null` or an incompatible type?
- When would an `is` pattern be preferable to performing a cast after a separate type check?
- Why should performance differences be measured in context rather than assumed from syntax alone?

### Q4.3 [M–S] — Downcasts as a Design Signal

**Why can frequent downcasting indicate a design problem, and when is a downcast legitimate?**

- What might repeated type checks reveal about a missing contract or unclear abstraction boundary?
- When are casts reasonable, such as at a controlled interop boundary or after a validated discriminant?
- How would you replace an unsafe assumption with a capability interface, explicit result, or pattern match?

### Q4.4 [S] — Pattern Matching vs. Polymorphism

**How does pattern matching change the design compared with type checks and polymorphic method calls?**

- When is a switch over a closed set of known variants clearer than adding virtual methods?
- When is behavior likely to vary by subtype in a way that belongs with the type itself?
- How do sealed hierarchies, external plugin types, and adding new cases affect the decision?

### Q4.5 [S] (Scenario) — Unsafe Plugin Cast

A downcast works in tests but throws `InvalidCastException` in production because the concrete type comes from a plugin that your team does not control.

**How would you remove the unsafe assumption and make the extension contract explicit?**

- How would you validate plugin capabilities when loading the plugin?
- How should unknown or unsupported types be handled?
- What contract and integration tests would help plugin authors detect incompatibilities earlier?

---

## 5. Interface Design

### Q5.1 [M] — Interfaces vs. Abstract Classes

**When would you choose an interface over an abstract class, or an abstract class over an interface?**

- Compare contracts, shared implementation, state, multiple interface implementation, testability, and API evolution.
- How do default interface implementations affect—but not eliminate—the difference?
- When is a concrete type with no abstraction the simpler and more maintainable choice?

### Q5.2 [M] — When to Introduce an Interface

**When does an interface provide a useful boundary, and what is the cost of creating one for every class?**

- Which variation, ownership, testing, or independent-evolution requirement justifies the interface?
- Why does an interface with only one implementation not automatically mean the abstraction is unnecessary—or necessary?
- How can redundant one-to-one interfaces increase navigation and indirection without improving flexibility?

### Q5.3 [S] — Cohesive Interfaces

**What makes an interface cohesive, and how would you redesign one with ten members when most implementations use only three?**

- How would you separate distinct capabilities without fragmenting one coherent contract into many trivial interfaces?
- What impact would the change have on existing implementations, consumers, and test doubles?
- How would you evolve the interface if external implementers exist?

### Q5.4 [S] — Explicit Interface Implementation

**What is explicit interface implementation in C#, and when does it improve a design?**

- How can it resolve naming conflicts when a class implements multiple interfaces?
- How does it affect member visibility through the concrete type versus an interface reference?
- What trade-offs arise for discoverability and usability?

### Q5.5 [S] — Multiple Inheritance and Interfaces

**Does C# support multiple inheritance, and how do interface implementation and class inheritance differ?**

- How can a class implement multiple contracts while inheriting implementation and state from only one base class?
- What can default interface members provide, and what state-sharing or conflict problems do they not solve?
- When would composition be a better way to reuse behavior?

### Q5.6 [S] — Default Interface Members

**What are default interface members, and when would you use one rather than introducing a new interface or abstract base class?**

- How can a default implementation help add behavior to an existing interface?
- What are the limitations around state, implementation conflicts, discoverability, and compatibility?
- Why should default interface members not be used as a blanket fix for an interface with poor cohesion?

### Q5.7 [S] — Covariant Return Types

**What is a covariant return type in C#, and when is it useful in an extensible class hierarchy?**

- How can an override return a more specific type while preserving the contract of the base method?
- What language and member-kind restrictions apply?
- When would a factory method or generic contract be clearer than relying on covariant returns?

### Q5.8 [L] — Evolving Public Interfaces

**How would you evolve a public interface without unnecessarily breaking existing implementers?**

- Which changes are source-breaking, binary-breaking, or behaviorally breaking?
- When would a new interface, an adapter, a separate capability interface, or a default interface implementation be appropriate?
- How would you deprecate the old contract and support consumers who cannot upgrade immediately?

### Q5.9 [A] — Stable SDK Extension Points

**You are designing a public SDK that must support third-party extensions across multiple releases. How would you choose between interfaces, abstract classes, delegates, and composition?**

- Which extension points should be stable, and which should remain implementation details?
- How would you prevent consumers from depending on internals that are likely to change?
- How would you test and govern compatibility over time?

---

## 6. Composition, Delegation & Behavior

### Q6.1 [M] — Composition Over Inheritance

**What does “composition over inheritance” mean, and what design problems can it help avoid?**

- How can a class assemble behavior from independent collaborators instead of inheriting a fixed combination of behavior?
- When can composition produce unnecessary indirection or an object graph that is harder to understand?
- Give a concrete example where composition improves a design.

### Q6.2 [S] — Composition vs. Delegation

**What is the difference between composition and delegation?**

- How does composition describe an object's relationships while delegation describes how it forwards or assigns work?
- Can delegation occur without strong ownership of the delegate?
- How would you use these concepts to change behavior without exposing internal collaborators?

### Q6.3 [S] — Refactoring Inheritance to Delegation

**When would you replace inheritance with delegation, and how would you preserve behavior during the refactor?**

- Which inherited methods are actually shared behavior versus accidental reuse?
- How would you introduce the delegate, redirect callers, and remove the old inheritance incrementally?
- What characterization tests would catch differences in dispatch, state, and exception behavior?

### Q6.4 [S] — Representing Variable Behavior

**How would you represent behavior that varies at runtime: an interface, abstract class, delegate, or a composed strategy object?**

- When is a named type easier to understand than a delegate?
- When is a delegate sufficient for a small, stateless behavior?
- How do lifetime, state, discoverability, testing, and API evolution influence the choice?

### Q6.5 [L] — Composable Behavior

**How would you design a system where behavior varies by composition rather than by subclassing?**

- How would you isolate independent policies such as pricing, validation, authorization, or retry behavior?
- How would you prevent combinations of policies from creating invalid or contradictory behavior?
- What would you measure to determine whether the composition model remains simpler than the inheritance hierarchy it replaced?

---

## 7. Equality, Identity & Immutability

### Q7.1 [J] — Reference vs. Value Equality

**What is the difference between reference equality and value equality, and how do you decide which a type should use?**

- How do identity, mutable state, and domain meaning influence the decision?
- How do classes, structs, and records differ in their default equality behavior?

### Q7.2 [M] — Equality and Hashing Contracts

**What must `Equals` and `GetHashCode` guarantee, and how should `==`, `!=`, and `IEquatable<T>` fit into the design?**

- Why must equal values produce equal hash codes, while unequal values are allowed to collide?
- Which equality laws and edge cases would you test?
- What goes wrong when operators, `Equals`, and hash codes represent different notions of equality?

### Q7.3 [S] (Scenario) — Mutable Hash Keys

A type used as a dictionary key has a mutable property included in equality and hashing. Lookups sometimes fail after the property changes.

**Why does this happen, how would you reproduce it, and how would you prevent it structurally?**

- How does a hash-based collection select a bucket, and why can changing a key's hash-relevant state make it unreachable through normal lookup?
- When would you use immutable value keys, stable identity, or a separate key type?
- How would you search for similar hazards in the codebase?

### Q7.4 [S] — Equality Across Inheritance

**How can value equality across an inheritance hierarchy violate symmetry or transitivity?**

- Why can a base instance and a derived instance disagree about equality depending on which implementation runs?
- What options would you consider: sealed types, composition, records, or a carefully designed equality protocol?
- When is inheritance appropriate for behavior but not for value equality?

### Q7.5 [S] — Deep Immutability

**What makes a type immutable, and why is preventing direct property assignment not enough to guarantee deep immutability?**

- What happens when the type holds a mutable collection or another mutable object?
- How can callers retain aliases to internal state even when the public property is read-only?
- When would you use immutable collections, defensive copying, immutable elements, or domain methods that control mutation?

### Q7.6 [S] — Defensive Copying

**What is defensive copying, when is it necessary, and how would you decide whether its cost is justified?**

- How can copying prevent callers from mutating internal state through an alias?
- What is the difference between a shallow copy and a deep copy?
- How would you assess allocation and CPU cost before replacing defensive copies with shared or immutable representations?

### Q7.7 [S] — Record Equality with Collections

**How do records implement equality, and what happens when a record contains a list or another collection?**

- Why does synthesized record equality use the member's equality behavior instead of automatically comparing collection elements structurally?
- If collection contents define value equality, how would you implement consistent equality and hashing?
- Why can mutating collection contents be dangerous when the record is used as a hash key?

### Q7.8 [S] — Modeling Identity Separately from Value

**How would you represent identity separately from value equality in a domain model?**

- When should two entities with identical attributes remain distinct?
- How could a value object represent an identifier without making the whole entity value-equal?
- What consequences does the choice have for collections, persistence, caching, and change tracking?

### Q7.9 [S] — Correct Value Objects

**What does a value object need to get right to behave predictably?**

- How do validation, immutability, equality, hashing, normalization, and serialization interact?
- How would you handle nested values or collections?
- When would a dedicated type be clearer than passing primitive strings, numbers, or tuples throughout the codebase?

### Q7.10 [L] — Deliberately Avoiding Value Equality

**When would you deliberately design a data-heavy type not to have value equality, even though a record makes it easy?**

- How do entity identity, mutable state, lifecycle, ORM tracking, and API compatibility influence the decision?
- When is value equality appropriate despite reference identity?
- How would you explain and document the chosen semantics to consumers?

---

## 8. Generics in Object-Oriented Design

### Q8.1 [M] — Generics vs. `object`

**Why are generic classes and interfaces generally preferable to APIs built around `object`?**

- How do generics improve type safety, API contracts, reuse, and tooling?
- How can they reduce casts and boxing without guaranteeing that every generic operation is allocation-free?

### Q8.2 [M] — Generic Constraints

**What problem do generic constraints solve, and when should a generic abstraction use them?**

- How do base-class, interface, reference-type, value-type, constructor, and unmanaged constraints restrict valid type arguments?
- How do constraints communicate required capabilities to both the compiler and API consumers?
- When would a generic method be less suitable than a non-generic interface or a concrete type?

### Q8.3 [S] — Covariance and Contravariance

**How do covariance and contravariance make generic interfaces more flexible without breaking type safety?**

- Why can `IEnumerable<Derived>` be used as `IEnumerable<Base>`, while `IList<Derived>` cannot be used as `IList<Base>`?
- Give one BCL example of covariance and one of contravariance.
- Why are variance conversions restricted to reference-type arguments?

### Q8.4 [S] — Constraints and Substitutability

**How can generic constraints affect the substitutability and flexibility of an abstraction?**

- What does a constraint guarantee to the implementation, and what does it rule out for callers?
- When can overly restrictive constraints unnecessarily exclude otherwise valid implementations?
- How would you change constraints in a public library without breaking consumers or expanding the contract beyond what the implementation can support?

### Q8.5 [S] — Generics vs. Interfaces vs. Base Classes

**When would you use a generic type, an interface, or a base class to model a family of related objects?**

- When do generic algorithms preserve type information better than runtime polymorphism?
- When does an interface provide a useful capability boundary without requiring a shared base class?
- When is shared implementation through inheritance justified?
- How do runtime behavior, testing, API evolution, and performance affect the choice?

### Q8.6 [A] — Evolvable Generic Abstractions

**How would you design a public generic abstraction that can evolve without unnecessarily breaking consumers?**

- How would you choose the initial constraints, variance annotations, and member set?
- How can adding constraints or changing variance affect existing implementations and call sites?
- How would you support new capabilities without forcing every existing type argument to implement unrelated behavior?

---

## 9. Delegates, Events & the Observer Model

### Q9.1 [M] — Delegates vs. Interfaces

**What is a delegate in C#, and how does a delegate-based callback differ from an interface-based dependency?**

- When is a delegate clearer for a small behavior, callback, or transformation?
- When does an interface better express a cohesive contract with multiple operations or explicit identity?
- What trade-offs arise for state, naming, extensibility, and testing?

### Q9.2 [M] — Observer Pattern and Events

**What is the observer pattern, and how do C# events support it?**

- What are the roles of publisher, subscriber, and notification?
- How do synchronous events differ from asynchronous message delivery or a channel-based producer-consumer design?
- What lifetime, ordering, and error-handling guarantees must the design define explicitly?

### Q9.3 [S] — Events vs. Public Delegate Fields

**What does the `event` keyword add over exposing a public delegate field?**

- Which operations can external code perform on an event compared with a public delegate field?
- How do custom event accessors affect subscription behavior?
- Why does an event declaration not by itself solve subscriber lifetime management or exception isolation?

### Q9.4 [S] (Scenario) — Event-Subscription Memory Leak

A long-lived singleton publishes an event. Short-lived subscribers subscribe during construction but never unsubscribe. After several days, memory usage grows and the invocation list contains thousands of handlers.

**How would you diagnose the leak and redesign subscription ownership?**

- How would a memory dump and GC-root analysis demonstrate that the publisher retains subscriber objects or captured closures?
- Why may a separately written, equivalent-looking lambda fail to unsubscribe the original handler?
- How would a retained delegate or disposable subscription token make unsubscription reliable?
- When would weak-event patterns be justified, and why should explicit lifetime ownership usually be the first option?

### Q9.5 [S] — Exceptions from Event Handlers

**What happens when a handler throws during synchronous multicast delegate invocation, and how would you prevent one subscriber from suppressing later notifications?**

- Why does an uncaught exception stop the ordinary invocation sequence?
- How would you invoke handlers individually with per-subscriber error handling?
- Why are `async void` event handlers harder to supervise, and how would you manage their exceptions?

### Q9.6 [S] — Publisher and Subscriber Lifetimes

**What lifetime contract should exist between a publisher and its subscribers?**

- Who owns the subscription, and what should happen when a subscriber is disposed or a scope ends?
- How should publishers handle duplicate subscriptions, re-entrancy, handler failures, and concurrent subscribe/unsubscribe operations?
- How would you test the contract instead of relying on every consumer to remember an informal convention?

### Q9.7 [L] — Events, Observables, and Channels

**When would you use C# events, `IObservable<T>`, or `Channel<T>` for notifications or streaming data?**

- How do push-based events, observable subscriptions, and asynchronous producer-consumer channels differ in lifetime, buffering, completion, and error signaling?
- When do backpressure, multiple consumers, asynchronous processing, or replay requirements make events insufficient?
- What additional guarantees would a custom pub-sub abstraction need to define?

---

## 10. Object Lifetime, Ownership & Resources

### Q10.1 [M] — Disposal and `using`

**What is `IDisposable`, and what does a `using` statement or declaration guarantee?**

- How does the generated cleanup behave when control exits normally, returns early, or throws?
- Why is deterministic disposal different from garbage collection?
- What ownership contract should a type communicate when it creates or receives a disposable object?

### Q10.2 [M] — Disposal vs. Finalization

**How do disposal and finalization differ, and why should finalizers not be the primary mechanism for releasing resources promptly?**

- What determines when a finalizable object is processed?
- Why can finalizers run much later than expected or not before abrupt process termination?
- What role does `SafeHandle` play for unmanaged handles?

### Q10.3 [S] — The Dispose Pattern

**When does a class need the full dispose pattern, and what roles do `Dispose(bool)` and `GC.SuppressFinalize` play?**

- How does the answer differ for a sealed class that only owns managed `IDisposable` fields versus a base class that directly owns an unmanaged resource?
- Why is `SafeHandle` preferable to writing a finalizer that closes a native handle directly in many designs?
- How would you make cleanup tolerant of repeated calls and partial initialization?

### Q10.4 [S] — Ownership of Passed-In Resources

**If a disposable object is passed into a method, who owns it and who is responsible for disposing it?**

- How would you distinguish borrowing a resource from taking ownership of it?
- How would the contract differ if the method created the resource itself or returned it to the caller?
- How would you document and test ownership transfer so future maintainers do not dispose someone else's resource?

### Q10.5 [S] — Captive Dependencies and Lifetime Mismatch

**What is a captive dependency, and how can dependency-injection lifetimes cause stale state or disposal bugs?**

- Why can a singleton retaining a scoped or transient disposable dependency outlive the intended scope?
- How can container scope validation catch some lifetime errors?
- When does `IServiceScopeFactory` provide a correct solution for a singleton that performs scoped work, and what responsibility does it introduce?

### Q10.6 [S] (Scenario) — `ObjectDisposedException` Across Scopes

A service intermittently throws `ObjectDisposedException` after a dependency is shared across scopes.

**How would you trace the ownership and lifetime error and redesign the dependency graph?**

- How would you inspect scope creation, disposal, retained references, and concurrent use?
- What evidence would distinguish premature disposal from double disposal or use-after-return of a pooled resource?
- How would you test that the corrected ownership contract holds under exceptions and cancellation?

### Q10.7 [S] — Resource Ownership Across Object Graphs

**How would you prevent resource leaks and double disposal in an object graph with shared dependencies?**

- Which component should own each resource, and how should shared resources be exposed to consumers?
- How do DI containers, factories, scopes, and `SafeHandle` change the ownership approach?
- How would you handle a resource that outlives the immediate consumer or is shared across several services?

### Q10.8 [L] — A Team-Wide Ownership Policy

**What ownership rules would you establish for disposable resources across a codebase, and how would you enforce them?**

- How would you standardize creation, transfer, cleanup, and documentation?
- What code review practices, analyzers, and tests can find leaks before production?
- How would the policy address asynchronous disposal, iterators, background workers, and resources managed by DI?

---

## 11. Cohesion, Coupling & Separation of Concerns

### Q11.1 [M] — Cohesion and Coupling

**What are cohesion and coupling, and how do they influence changeability and maintainability?**

- What signals show that a class or module combines unrelated responsibilities?
- Why is the goal not to eliminate every dependency?
- How would you identify coupling that is useful and explicit versus coupling that makes changes risky?

### Q11.2 [M] — Separation of Concerns

**What does separation of concerns mean at the class and module level, and how would you detect a violation?**

- How do unrelated reasons to change indicate that responsibilities may belong in separate components?
- How would you separate persistence, business policy, validation, and external communication without introducing unnecessary layers?

### Q11.3 [S] — Low Coupling vs. No Coupling

**What is the difference between low coupling and no coupling, and when is coupling beneficial?**

- Why is a well-defined dependency on an abstraction often better than duplicating behavior to avoid a reference?
- How can excessive indirection make dependencies harder to discover?
- What dependency information would you inspect during review?

### Q11.4 [S] — Dependency Injection and Its Limits

**How does dependency injection improve flexibility and testability, and what design problems does it not solve?**

- Why can injecting an interface still leave a class difficult to test if the interface is too broad or behavior is tightly coupled?
- How can the composition root keep wiring separate from business behavior?
- When does introducing an abstraction solely for mocking create unnecessary complexity?

### Q11.5 [S] — Composition Root

**What is a composition root, and why should object construction and dependency wiring be concentrated there?**

- How does explicit composition clarify lifetimes and ownership?
- What problems arise when business objects resolve their own dependencies from a service locator?
- How would you keep construction rules understandable in a large application?

### Q11.6 [S] (Scenario) — Fifteen Constructor Dependencies

A service has fifteen constructor dependencies, and every change to its behavior touches the constructor or its collaborators.

**What does this signal about the design, and how would you find better responsibility boundaries?**

- How would you distinguish a genuinely complex orchestration role from a class with unrelated responsibilities?
- How would you split the class while keeping behavior and public callers stable?
- How would you handle tests and DI registrations during the refactor?

### Q11.7 [L] — Evaluating Cohesion and Coupling

**How would you evaluate cohesion and coupling in practice rather than relying on intuition alone?**

- How could change history, dependency graphs, module references, tests, and defect patterns provide evidence?
- Which static metrics can help, and why are they insufficient on their own?
- How would you tell whether a proposed refactor actually improves changeability?

### Q11.8 [A] — Keeping Domain Code Independent

**How would you keep a domain model independent of infrastructure concerns when frameworks and ORMs impose constraints?**

- Which dependencies belong outside the domain model, and how should application code coordinate them?
- When are persistence-friendly compromises reasonable, and when would a separate persistence model be preferable?
- How would you preserve invariants without creating a mapping layer that costs more than it provides?

---

## 12. Design Patterns

### Q12.1 [M] — Factory Pattern

**When does a factory provide meaningful value over calling a constructor directly?**

- How can a factory centralize complex creation, choose among implementations, or enforce creation rules?
- When does a factory merely add another class and obscure a simple constructor?

### Q12.2 [M] — Strategy Pattern

**When would you use the Strategy pattern to represent interchangeable behavior?**

- How does it differ from a growing conditional or a hierarchy of subclasses?
- How would strategies be selected, configured, tested, and replaced at runtime?

### Q12.3 [M] — Decorator Pattern

**When is the Decorator pattern preferable to inheritance for adding behavior around an object?**

- How can decorators layer logging, caching, validation, or retry behavior without changing the wrapped implementation?
- How would you avoid accidental ordering changes, duplicate behavior, or a difficult-to-debug decorator chain?

### Q12.4 [M] — Adapter Pattern

**When is the Adapter pattern the right way to integrate a type whose interface does not match what your application needs?**

- How does an adapter isolate an external API from the rest of the object model?
- What should it do when the external type has different error, ownership, or data semantics?

### Q12.5 [M] — Observer Pattern

**When is the Observer pattern appropriate, and what risks arise as the number and lifetime of observers grow?**

- How do event delivery, ordering, errors, and subscriber lifetime affect the design?
- When would a channel, observable stream, or message broker be more suitable?

### Q12.6 [S] — Strategy vs. State

**How does the Strategy pattern differ from the State pattern?**

- Why does Strategy usually represent a chosen algorithm or policy, while State models behavior that changes with an object's current state?
- How do transitions, shared context, and state lifetime affect the implementation?
- What would make a simple switch clearer than either pattern?

### Q12.7 [S] — Factory Method vs. Abstract Factory

**How do Factory Method and Abstract Factory differ, and what creation problem does each solve?**

- When is a single creation decision sufficient, and when must several related products vary together?
- How do these patterns affect extensibility, testing, and the number of abstractions in the design?

### Q12.8 [S] — Facade vs. Adapter

**What is the difference between a Facade and an Adapter?**

- How does a facade simplify access to a subsystem, while an adapter changes a contract to fit a consumer?
- Can one component serve both purposes, and what should guide the design?

### Q12.9 [S] — Repository Pattern

**When does the Repository pattern improve a design, and when does it create unnecessary abstraction over an ORM?**

- How do aggregate-oriented repository contracts differ from generic CRUD wrappers?
- What query capabilities, tracking behavior, and transaction boundaries might be obscured by a repository?
- How would you decide whether the abstraction provides a real domain boundary or only duplicates EF Core's API?

### Q12.10 [S] — Unit of Work

**What problem does Unit of Work solve, and when does an ORM already provide the needed behavior?**

- How does it coordinate changes within a business transaction?
- Why should the design not imply that a database transaction automatically covers a message broker or external service?
- How would you decide whether an additional unit-of-work abstraction improves the application?

### Q12.11 [S] — Specification Pattern

**When is the Specification pattern useful for expressing reusable business rules or query criteria?**

- How do executable domain rules differ from expressions that must be translated by an ORM provider?
- What happens when a specification cannot be translated to SQL?
- How would you avoid building an overly general specification framework that is harder to use than direct predicates?

### Q12.12 [S] (Scenario) — Patterns Everywhere

A teammate proposes a design pattern for every problem, and the codebase has become difficult to read because small changes require navigating many abstractions.

**How would you decide which patterns add value and which should be removed?**

- What evidence indicates that a pattern is solving a recurring problem rather than adding ceremony?
- How would you simplify the design without losing genuine extension points or testability?
- What team conventions would help patterns serve the problem rather than dictate the solution?

### Q12.13 [L] — Learning from Pattern Choices

**Which patterns have you introduced into a real codebase, what problem did they solve, and how did you validate the benefit?**

- Describe a pattern you later removed or simplified, and why it was no longer appropriate.
- How did the pattern change testing, extension, complexity, or runtime behavior?
- What would you do differently if designing the same capability today?

---

## 13. Testability & Design

### Q13.1 [M] — Object Design and Testability

**How does object-oriented design influence testability?**

- What properties make a class easy to test independently?
- How do global state, hidden dependencies, nondeterministic behavior, and excessive responsibilities make testing harder?
- Why does testability often reveal design problems, but not every dependency need to be mocked?

### Q13.2 [S] — Testing Boundaries

**How would you decide which parts of an object should be tested in isolation and which should be tested through the public API?**

- Why are public-behavior tests generally more resilient to refactoring than tests coupled to private implementation details?
- When would a lower-level unit test still provide useful feedback?
- How would you keep a balance between fast focused tests and higher-level integration tests?

### Q13.3 [S] — Stubs, Fakes, and Mocks

**What is the difference between a stub, a fake, and a mock, and when would you use each?**

- Which test double returns controlled data, which provides a lightweight working implementation, and which verifies interactions?
- Why can mocking every collaborator make tests brittle?
- How would you decide whether to use a real implementation, a fake, or an interaction-based mock?

### Q13.4 [S] — Implementation-Coupled Tests

**What is an implementation-coupled test, and how would you recognize and improve one?**

- Why might a test break whenever private methods or internal class structure changes despite the external behavior remaining correct?
- How would you redesign the tests to focus on observable behavior and meaningful contracts?
- What coverage would you preserve while migrating the suite?

### Q13.5 [S] (Scenario) — A Test Suite That Prevents Refactoring

A test suite mocks nearly every method and breaks after every internal refactor, so developers avoid changing the class.

**What does this reveal about the object boundaries and the tests, and how would you restructure them?**

- Which collaborators represent real external boundaries and which mocks merely mirror implementation details?
- What behavior would you test with real objects or a fake instead?
- How would you introduce the improved tests without losing protection against regressions?

### Q13.6 [S] — Testing Time, Randomness, and the File System

**How would you test a class that depends on the current time, generated identifiers, or the file system?**

- When would you inject `TimeProvider`, a clock abstraction, an identifier generator, or a file-system boundary?
- Which dependencies are worth abstracting, and which are simpler to test through a temporary directory or deterministic fake?
- How would you prevent the tests from becoming a framework of abstractions built solely for mocking?

### Q13.7 [S] — Complex Private Logic

**A private method contains complex business logic. How would you test it without exposing implementation details unnecessarily?**

- When can the method be tested through the public behavior that depends on it?
- When is extracting a cohesive collaborator justified?
- Why should making a method public solely to test it usually be avoided?

### Q13.8 [L] — Testability Standards

**What design and testing conventions would you establish so that code remains testable without requiring every class to be mocked?**

- How would you choose unit, integration, contract, and end-to-end tests?
- What boundaries should be replaceable, and what should remain concrete?
- How would you use test failures and maintenance cost as feedback on the design?

---

## 14. Behavioral Subtyping & Contracts

### Q14.1 [S] — Preconditions and Postconditions

**What are preconditions and postconditions, and how should they behave when a type implements or overrides a contract?**

- What does it mean for an implementation to accept at least the inputs accepted by the base contract and preserve its promised outcomes?
- How do invariants constrain both the base type and derived types?
- How would you document behavior that callers depend on even when the language does not enforce it directly?

### Q14.2 [S] — Strengthening Preconditions and Weakening Guarantees

**Why can strengthening a precondition or weakening a postcondition break substitutability?**

- What happens if a derived implementation rejects input that was valid for the base contract?
- What happens if the derived implementation fails to provide a result or side-effect guarantee that the base type promised?
- How do exceptions fit into behavioral contracts, given that C# does not have checked exceptions in method signatures?

### Q14.3 [S] — Invariants in an Inheritance Hierarchy

**Who is responsible for preserving invariants across a base class and its derived classes?**

- How can a derived implementation invalidate assumptions made by base-class methods?
- Why can exposing mutable protected state increase the risk?
- How would you redesign the base contract to reduce the number of ways derived classes can violate the invariant?

### Q14.4 [S] — Substitutability Beyond Signatures

**What does substitutability require beyond matching method signatures?**

- How can side effects, timing, state changes, nullability, cancellation, and failure behavior affect compatibility?
- Why can an implementation that ignores cancellation or throws after a documented commit point violate the caller's expectations?
- How would you define and test a behavior contract across several implementations?

### Q14.5 [S] (Scenario) — Inconsistent Cancellation Contract

One implementation of an interface ignores `CancellationToken`, while another throws `OperationCanceledException` after committing data even though callers expect cancellation to mean that no change was applied.

**How would you define a substitutable cancellation contract for the interface?**

- What cancellation guarantees can the interface realistically provide, and which operations may be non-cancellable after a commit point?
- How would you distinguish caller cancellation from an operation that has already completed its irreversible side effect?
- How would you enforce the contract with tests across implementations?

### Q14.6 [A] — Enforcing Behavioral Contracts

**How would you enforce behavioral subtyping across a large codebase with many implementations owned by different teams?**

- Which guarantees belong in interface documentation, contract tests, analyzers, or runtime validation?
- How would you detect implementations that match the signature but violate behavioral expectations?
- How would you evolve contracts without silently breaking implementations maintained outside your team?

---

## 15. Robust API Design

### Q15.1 [S] — Valid by Construction

**What does “valid by construction” mean, and how would you apply it to a domain type?**

- How can constructors, factories, value objects, and restricted mutation prevent invalid states?
- How does the approach differ for a domain entity versus a DTO designed to transport untrusted input?
- How would you handle validation failures while retaining useful error information?

### Q15.2 [S] — Command-Query Separation

**What is Command-Query Separation (CQS), and when might you deliberately relax it?**

- Why should a command that changes state generally be distinct from a query that returns information?
- When do convenience, atomicity, or persistence constraints justify a method that both changes state and returns a result?
- How would you make side effects clear to callers regardless of the chosen design?

### Q15.3 [S] — Fluent APIs

**What is a fluent API, and what are its advantages and trade-offs?**

- How do method chaining and staged configuration improve discoverability?
- When can fluent syntax hide mutation, ordering constraints, or invalid intermediate states?
- How could a builder validate that all required configuration is present before producing the final object?

### Q15.4 [S] — Mutable vs. Immutable APIs

**How does choosing a mutable or immutable API affect correctness, usability, concurrency, and performance?**

- What advantages does immutability provide for sharing, equality, caching, and reasoning about state?
- When does mutation improve performance or reflect a natural lifecycle?
- How would you document ownership and avoid accidental aliasing in either design?

### Q15.5 [S] — Designing Against Misuse

**How would you design a class so callers cannot easily misuse it?**

- How can explicit types, restricted mutation, meaningful method names, and state transitions prevent invalid sequences of operations?
- When should the API make invalid states unrepresentable, and when should it validate and return a clear error?
- Give an example of an API you would simplify or redesign to guide callers toward correct usage.

### Q15.6 [S] — Asynchronous API Contracts

**How would you design an asynchronous API that exposes cancellation, timeout, failure, and resource-lifetime behavior clearly?**

- How should cancellation tokens propagate through the call chain?
- How should callers distinguish caller cancellation, timeouts, and domain failures?
- What are the risks of fire-and-forget work or returning tasks whose completion does not represent the full operation?

### Q15.7 [L] — Public Class Design Checklist

**What checklist would you apply before exposing a new public class or API?**

- How would you review invariants, lifecycle, ownership, nullability, mutability, equality, concurrency, and exception behavior?
- What source/binary compatibility and serialization concerns apply?
- How would you validate the API with representative consumers rather than only tests owned by the implementation team?

---

## 16. Contract Evolution & Versioning

### Q16.1 [S] — Compatible Interface Changes

**What makes an interface change source-compatible, binary-compatible, behavior-compatible, or breaking?**

- How do adding a member, changing a signature, tightening nullability expectations, or changing behavior affect different kinds of consumers?
- How can a change appear source-compatible but still break an already compiled implementation?
- What compatibility guarantees would you promise for a public SDK?

### Q16.2 [S] — Default Interface Members and Evolution

**How can default interface members help evolve a public contract, and what problems do they not solve?**

- When might a default implementation preserve compatibility for existing implementers?
- What trade-offs and constraints remain for runtime support, ambiguity, behavior, and discoverability?
- When would a new interface or adapter be safer than adding a default member?

### Q16.3 [S] — Covariant Returns and API Evolution

**How can covariant return types help evolve an inheritance-based API, and what are their limits?**

- When does returning a more specific type preserve the base contract?
- Which member or language restrictions apply?
- When would introducing a factory, generic interface, or separate capability be a better extension mechanism?

### Q16.4 [S] — Fragile Base Classes

**How can a public base class become fragile as the library evolves, and what practices reduce the risk?**

- How can protected virtual members and undocumented call-order assumptions constrain future changes?
- What role do compatibility tests and documented extension contracts play?
- How would you replace an unsafe extension point without breaking all existing derived types at once?

### Q16.5 [S] (Scenario) — New Interface Member Breaks External Implementers

A new member is added to a public interface, and many consumers can no longer compile their implementations.

**How would you evolve the contract safely?**

- When would a default interface implementation help, and what compatibility risks would remain?
- When would a new interface, adapter, or opt-in capability be preferable?
- How would you deprecate the original contract and support external implementers with long migration timelines?

### Q16.6 [L] — Deprecation and Migration Strategy

**How would you deprecate and remove a public type or member while tracking adoption?**

- What roles do obsolete warnings, migration documentation, telemetry where appropriate, and support windows play?
- How would you handle consumers who cannot upgrade within the preferred timeline?
- What evidence would justify removal rather than maintaining the old contract?

### Q16.7 [A] (Scenario) — Long-Lived Public SDK

You own a public SDK with multiple supported versions and external consumers that cannot always upgrade on your schedule.

**How would you govern API evolution without preventing the SDK from improving?**

- How would you define compatibility promises, release policy, deprecation periods, and exceptions for security fixes?
- How would you automate API-diff checks and test real consumer compilation?
- How would you communicate migration guidance and decide when breaking changes are necessary?

---

## 17. Domain Modeling

### Q17.1 [M] — Entity vs. Value Object

**What is an entity, and what is a value object? How do identity and equality differ between them?**

- Why can two entities with identical attributes still represent different things?
- Why should two value objects with equal values normally compare equal?
- How does the distinction influence mutability, persistence, and use as dictionary keys?

### Q17.2 [M–S] — Aggregates and Boundaries

**What is an aggregate in domain-driven design, and what responsibility does an aggregate root have?**

- How do aggregate boundaries define the scope of invariants and consistency?
- Why can an aggregate become problematic if it is too large or too small?
- How should other aggregates reference its entities, and what consistency expectations follow?

### Q17.3 [S] — Choosing Aggregate Boundaries

**How would you choose an aggregate boundary for a domain workflow?**

- Which invariants must be enforced atomically, and which relationships can tolerate eventual consistency?
- How do concurrent updates, transaction size, query patterns, and lifecycle influence the boundary?
- What evidence would tell you that an aggregate should be split or merged?

### Q17.4 [S] — Protecting Domain Invariants

**How would you protect an invariant across an aggregate rather than relying on callers to follow a convention?**

- Which operations should be exposed by the aggregate root?
- How would you handle invalid transitions, concurrency conflicts, and input from untrusted boundaries?
- What belongs inside the domain model versus the application workflow?

### Q17.5 [S] — Domain Services

**What is a domain service, and when does business behavior not belong naturally to a single entity or value object?**

- How can a domain service remain focused on domain behavior rather than become an application service or utility class?
- When does a rule that spans entities require an explicit service or policy object?
- How would you keep repository, network, and framework concerns out of the domain decision itself?

### Q17.6 [S] — Rules Across Multiple Entities

**How would you model a business rule that involves multiple entities or aggregates?**

- Which parts can be handled in one transaction, and which need orchestration or eventual consistency?
- How would you prevent a domain service from bypassing invariants or updating unrelated objects directly?
- What should happen when the rule cannot be satisfied because the underlying state changes concurrently?

### Q17.7 [S] (Scenario) — Modeling Money

You need to model money with an amount and currency, support value equality, and prevent invalid arithmetic across incompatible currencies.

**Would you use a class, struct, record, or another representation, and what invariants would you enforce?**

- How would you represent currency, precision, rounding, and arithmetic rules?
- How should equality and hashing work?
- How would you prevent callers from bypassing validation or accidentally combining different currencies?

### Q17.8 [S] — Modeling Domain States

**How would you model a state machine so invalid states and transitions are difficult to represent and missing behavior is easier to detect?**

- When would you use an enum with explicit transitions, a state pattern, or a hierarchy of closed variants?
- How can switch expressions help identify unhandled known cases, and what exhaustiveness limitations remain for general class hierarchies?
- How would persistence and serialization preserve valid state?

### Q17.9 [L] — Entity vs. Value-Object Guidelines

**What rules would you establish for deciding whether a domain concept should be an entity or a value object?**

- How do identity, lifecycle, replacement, validation, and equality influence the decision?
- How would you prevent primitive obsession without creating a separate type for every trivial value?
- How would you review the distinction as the domain evolves?

---

## 18. Persistence & Object Models

### Q18.1 [S] — Persistence Ignorance

**What does persistence ignorance mean, and when is it valuable for a domain model?**

- How can it keep business rules independent of storage technology?
- Why is absolute persistence ignorance sometimes costly or impractical?
- What compromise would you accept for a simple application versus a domain with complex invariants?

### Q18.2 [S] — ORM Constraints and Object Design

**How do ORM requirements influence object design, and which compromises should you avoid?**

- How can private setters, backing fields, constructor binding, owned value objects, and navigation properties affect mapping?
- Why should an ORM's convenience not automatically dictate the entire domain model?
- How would you test the actual materialization behavior of your chosen ORM?

### Q18.3 [S] — Domain Model vs. Persistence Model

**Should the domain model and persistence model be the same types, and what factors should drive that choice?**

- What are the costs of a separate persistence model, including mapping, duplicate types, and synchronization of contracts?
- What are the costs of mapping the domain types directly, including persistence constraints and accidental leakage?
- When does a separate model provide enough isolation to justify its complexity?

### Q18.4 [S] (Scenario) — ORM vs. Domain Invariants

Your domain model uses private setters, value objects, and no public parameterless constructor. The ORM cannot map it without awkward workarounds.

**What options would you consider, and how would you preserve domain invariants?**

- Which capabilities of the ORM may support private constructors, backing fields, or constructor binding?
- When would a separate persistence model and mapping layer be appropriate?
- How would you prevent deserialization or mapping from bypassing business validation?
- What performance and maintainability evidence would justify the additional mapping cost?

### Q18.5 [S] — Mapping Without Weakening Invariants

**How would you map persisted data into a domain model that has private setters and no public parameterless constructor?**

- When would you use ORM materialization features, factories, or explicit mapping?
- How should invalid or historically inconsistent database records be handled?
- How would you ensure the mapping path cannot create a domain object that ordinary callers are forbidden to construct?

### Q18.6 [S] — When to Separate Persistence Models

**When would you introduce a separate persistence model instead of mapping the domain model directly?**

- How do schema evolution, performance, query shape, multiple storage systems, and complex domain behavior affect the decision?
- What tests keep the mapping correct as the models evolve independently?
- How would you avoid letting mapping code become a second source of business rules?

### Q18.7 [L] — Persistence Conventions

**What rules would you establish for domain models versus persistence models across a codebase?**

- Which kinds of applications benefit from a direct mapping approach, and which need stronger separation?
- How would you govern repository boundaries, transactions, materialization, and schema evolution?
- How would you keep the conventions flexible enough for exceptions supported by evidence?

---

## 19. Thread-Safe Object Design

### Q19.1 [S] — Thread-Safety Contract

**What makes an object thread-safe, and what guarantees should its public contract state?**

- How does method-level thread safety differ from the safety of a sequence of calls?
- Why can a collection be safe for individual operations but unsafe for a multi-step check-then-act operation?
- What should callers know about concurrent reads, updates, disposal, and callbacks?

### Q19.2 [S] — Thread-Safe, Thread-Compatible, and Not Thread-Safe

**How do thread-safe, thread-compatible, and not-thread-safe designs differ?**

- What synchronization must the caller provide for a thread-compatible type?
- How would you document the concurrency contract so that consumers do not infer stronger guarantees than the implementation provides?
- What tests or analyzers might help detect violations, and what can they not prove?

### Q19.3 [S] — Safe Publication

**What is safe publication of an object, and why does it matter when sharing mutable state across threads?**

- How can synchronization establish visibility of writes made before the object is shared?
- Why does making a field `volatile` not make a multi-step object initialization or compound update atomic?
- How can immutable objects, locks, or concurrent collections simplify publication and subsequent access?

### Q19.4 [S] (Scenario) — Unsafe Singleton State

A singleton with mutable state returns inconsistent results under load. Restarting the process temporarily appears to fix the issue.

**How would you confirm the race or state-management defect and choose a safe redesign?**

- What traces, logs, tests, or dump evidence would help distinguish concurrent mutation from stale cached state or an external dependency issue?
- How would you compare immutability, locking, atomic operations, and partitioning the state?
- How could the design prevent unsafe shared state structurally instead of adding isolated locks after each incident?

### Q19.5 [S] (Scenario) — Lock Contention

Many requests contend on one shared mutable object, and throughput is limited by time spent waiting for its lock.

**What options would you consider, and what would you measure before changing the design?**

- How would you determine contention rate, hold duration, and the work performed inside the critical section?
- When would a shorter critical section, immutable snapshot, per-key partitioning, batching, or single-writer design help?
- What correctness and memory trade-offs could each option introduce?

### Q19.6 [S] — Locks vs. Immutable Snapshots

**When would you protect an object with a lock, and when would you publish immutable snapshots for readers?**

- How do read/write ratios, update frequency, allocation cost, and consistency requirements influence the choice?
- How can a snapshot avoid read contention, and what cost does creating or publishing a new version introduce?
- How would you make snapshot replacement atomic and ensure readers see a consistent version?

### Q19.7 [L] — Documenting Thread Safety

**How would you document and test thread-safety guarantees for a public type?**

- What assumptions about re-entrancy, concurrent disposal, callbacks, and returned mutable objects should be stated?
- How would you test the contract under realistic concurrency without treating stress tests as a proof of correctness?
- How would you handle breaking changes to the type's thread-safety guarantees?

---

## 20. Performance & Memory Considerations

### Q20.1 [S] — Choosing Class, Struct, and Record

**How would you choose between a class, struct, record class, and record struct for a performance-sensitive object model?**

- How do identity, equality, mutability, copying, size, lifetime, and API semantics affect the choice?
- Why is there no universal struct-size threshold that makes a value type faster than a class?
- What workload-specific benchmarks would you require before changing the object representation?

### Q20.2 [S] — Boxing in Object-Oriented APIs

**How can boxing arise from object-oriented API design, and how would you reduce it when measurements show it matters?**

- How can value types be boxed when converted to `object` or an interface, or passed through non-generic APIs?
- How can generic constraints and strongly typed interfaces avoid some boxing scenarios?
- Why should an allocation profile guide the optimization rather than assumptions about syntax?

### Q20.3 [S] — Dispatch Performance

**How can virtual and interface dispatch affect performance, and when should the object model be changed because of dispatch overhead?**

- How can devirtualization, inlining, generic specialization, and call-site knowledge affect the cost?
- Why is a virtual or interface call not automatically a bottleneck?
- How would you benchmark a representative workload and weigh a measured gain against readability and extensibility?

### Q20.4 [S] (Scenario) — Millions of Small Objects

A calculation creates millions of small class instances and causes heavy garbage-collection activity.

**How would you investigate the allocation pattern and decide whether to change the object model?**

- Which allocations are temporary, retained, or duplicated unnecessarily?
- When might structs, batching, reduced intermediate objects, pooling, or a data-oriented representation help?
- What risks can pooling or changing reference types to structs introduce?
- What before/after measurements would justify the complexity?

### Q20.5 [S] (Scenario) — Virtual Calls in a Hot Loop

Profiling shows virtual dispatch inside a hot loop, and a proposed refactor would replace the hierarchy with type switches and concrete calls.

**What evidence would you require before approving the change?**

- How much time is actually spent in dispatch versus the called method and surrounding work?
- Would the JIT already devirtualize the call in the deployed runtime and build configuration?
- How would you benchmark the alternatives and account for code size, extensibility, and maintainability?

### Q20.6 [S] — Object Graph Size and Retention

**How can the size and shape of an object graph affect memory pressure, and how would you diagnose retention?**

- How do caches, event handlers, closures, static collections, and shared references keep objects alive?
- How would you distinguish a large but legitimate cache from an unintended retention path?
- What evidence from allocation profiles, heap snapshots, and GC roots would guide the fix?

### Q20.7 [S] — Loading Large Object Graphs

**What are the costs of loading a large object graph, and how would you reduce them without exposing invalid partial objects?**

- How do eager loading, lazy loading, projection, batching, and explicit query models affect allocation and behavior?
- When is partial loading a legitimate API contract, and when does it create an object that callers can misuse?
- How would you preserve domain invariants while limiting the data loaded for a use case?

### Q20.8 [S] — Common Object-Retention Causes

**What object-oriented patterns commonly cause unintended object retention, and how would you detect them?**

- Consider event subscriptions, closures, caches, static references, long-running tasks, and ownership cycles involving unmanaged resources.
- How would you distinguish objects that are allocated frequently from objects that remain reachable too long?
- What prevention rules would you apply to subscriptions, caches, and background work?

### Q20.9 [S] — Finding a GC Root Path

**How would you find the GC-root path for an object retained unexpectedly in a .NET process?**

- What can a heap dump show about object counts, reference paths, and retention roots?
- How would you distinguish a direct static reference from retention through a delegate, cache, or task graph?
- What should you compare across snapshots to prove the suspected retention path caused the growth?

### Q20.10 [S] — Finalizers and Resource Pressure

**When can a finalizer become a performance or reliability problem?**

- How does finalization delay reclamation compared with objects without finalizers?
- What happens when a finalizer blocks or throws?
- Why is deterministic disposal, often using `SafeHandle` for native handles, preferable to relying on finalization for normal cleanup?

### Q20.11 [L] — Readability vs. Performance

**How would you balance readability and extensibility against performance in an object model?**

- What evidence should justify a more complex representation or dispatch strategy?
- How would you document an optimization's measured value and conditions?
- How would you detect when accumulated micro-optimizations have made the design harder to change without improving end-to-end performance?

### Q20.12 [A] — High-Throughput, Low-Latency Object Lifetimes

**How would you design object lifetimes for a system with both high throughput and strict tail-latency requirements?**

- How do allocation patterns, long-lived state, pooling, ownership, concurrency, and GC behavior interact?
- Which optimizations should be driven by production evidence rather than assumed benefit?
- How would you verify the design under representative load and during failure or recovery?

---

## 21. Refactoring Object-Oriented Code

### Q21.1 [S] (Scenario) — Refactoring a God Class

An `Order` class validates input, calculates discounts, persists itself, charges a card, and sends email. It has grown to 2,000 lines, and each change breaks unrelated behavior.

**How would you identify responsibility boundaries and refactor safely?**

- Which tests and production behaviors must be understood before changing the design?
- Which responsibilities belong in the domain model, application orchestration, persistence, payment integration, or notification layer?
- How would you preserve behavior while extracting cohesive collaborators incrementally?
- How would you sequence the work so feature delivery can continue?

### Q21.2 [S] — Conditional Logic vs. Polymorphism

**When would you replace a conditional with polymorphism, and when would that make the design worse?**

- How does the likelihood of new variants versus new operations influence the decision?
- When is a switch over a closed set of variants simpler and safer than a class hierarchy?
- How would you refactor gradually and test that all existing cases still behave correctly?

### Q21.3 [S] — Inheritance to Delegation

**How would you replace an inheritance relationship with delegation while preserving behavior?**

- How would you identify which methods and state are genuinely shared?
- How would you account for virtual dispatch, protected access, constructor behavior, and existing external subclasses?
- What compatibility risks and characterization tests would you address before removing the base class?

### Q21.4 [S] — Encapsulating a Public Collection

**How would you refactor a public mutable collection property into an encapsulated collection API?**

- How would you preserve caller behavior while preventing external mutation from bypassing invariants?
- When would a read-only view, immutable snapshot, or domain-specific collection methods be appropriate?
- How would you migrate callers and test the new ownership contract?

### Q21.5 [S] — Characterization Tests

**What are characterization tests, and why are they useful when refactoring an object model with poorly documented behavior?**

- How do they differ from tests that assert the intended business contract?
- How would you avoid encoding known defects as permanent requirements?
- How can characterization tests support incremental refactoring and safe removal of old code paths?

### Q21.6 [S] — Incremental Inheritance Refactoring

**How would you refactor a deep inheritance hierarchy without a big-bang rewrite?**

- Which tests would capture current behavior, including edge cases and virtual dispatch?
- How would you introduce composed collaborators and migrate callers one capability at a time?
- How would you decide when the old hierarchy can safely be removed?

### Q21.7 [S] — Extract Class

**When is Extract Class the right refactoring, and how can you tell whether the new class has a cohesive responsibility?**

- What signals indicate that a subset of state and behavior belongs together?
- How would you avoid creating a data-only helper that requires constant coordination with its original class?
- What should happen to construction, ownership, and invariants after extraction?

### Q21.8 [S] — Breaking a Dependency Cycle

**How would you break a dependency cycle between two classes without merely moving the cycle into interfaces?**

- How would you identify the direction of policy and the responsibility that should own the contract?
- When would an event, mediator, callback, or application service be appropriate?
- How would you verify that the new dependency graph is simpler and remains acyclic?

### Q21.9 [S] (Scenario) — Inheritance Used Only for Helpers

A class inherits from a base class only to reuse two helper methods, but it also inherits state and behavior that it does not need.

**How would you redesign the relationship?**

- Would you extract a helper, inject a collaborator, use an extension method, or retain inheritance?
- How would you decide whether the helper represents a meaningful domain capability or just a convenient code grouping?
- How would you migrate callers while avoiding an overly generic utility class?

### Q21.10 [S] (Scenario) — Growing Payment-Type Switch

A payment-processing method has a growing switch statement, and new providers are added monthly. Every addition risks changing unrelated code.

**Would you use polymorphism, composition, a strategy registry, or keep the switch? Explain the decision.**

- What signals show that the current design has become costly to change?
- How would you isolate provider-specific behavior and error semantics?
- How would you introduce the new design while preserving existing payment behavior and tests?

### Q21.11 [L] — Legacy Object-Model Modernization

**What is your playbook for modernizing a legacy object model without a full rewrite?**

- How would you prioritize high-risk or high-change areas?
- How would you combine characterization tests, small refactors, dependency boundaries, and incremental replacement?
- Which outcomes would demonstrate improvement beyond the number of classes changed?

---

## 22. Common Design Problems

### Q22.1 [S] — God Objects

**How would you recognize and break apart a god object without creating an equally difficult network of tiny classes?**

- Which responsibilities have distinct reasons to change?
- How would you identify natural state and behavior boundaries?
- What evidence would show that the resulting design is simpler?

### Q22.2 [S] — Deep Inheritance Hierarchies

**Why can a deep inheritance hierarchy make a codebase difficult to change, and what symptoms reveal the problem?**

- How do fragile base classes, protected mutable state, and non-obvious virtual dispatch increase risk?
- When would composition or capability interfaces help?
- How would you refactor without changing behavior all at once?

### Q22.3 [S] — Feature Envy

**What is feature envy, and how would you decide whether behavior belongs in the class that currently implements it or in another object?**

- What evidence shows that a method repeatedly reads another object's data and applies its rules externally?
- When should behavior move, and when would that move violate a clearer separation of responsibilities?

### Q22.4 [S] — Anemic Models

**When is an anemic domain model reasonable, and when does it indicate misplaced business behavior?**

- How do DTOs and simple CRUD applications differ from domains with nontrivial invariants and transitions?
- How would you centralize duplicated rules without pushing infrastructure dependencies into entities?

### Q22.5 [S] — Excessive Indirection

**What is excessive indirection, and how would you distinguish useful abstraction from unnecessary forwarding?**

- How can chains of wrappers and one-method interfaces make control flow harder to understand?
- Which abstractions provide genuine isolation, variation, or ownership?
- How would you simplify safely while preserving extension points that consumers actually use?

### Q22.6 [S] — Premature Abstraction

**What is premature abstraction, and how can you detect it before it becomes expensive to maintain?**

- When should similar code remain duplicated temporarily rather than be generalized prematurely?
- What evidence suggests that two similar implementations represent the same stable concept?
- How would you extract an abstraction after the variation points become clear?

### Q22.7 [S] — Useful vs. Useless Abstractions

**What makes an abstraction useful, and what would make you remove one?**

- Does the abstraction reduce knowledge of implementation details, isolate change, or clarify a contract?
- When does it merely rename an existing type or hide important behavior?
- How would you evaluate its complexity cost and practical benefit?

### Q22.8 [S] (Scenario) — SOLID but Difficult to Understand

A design follows SOLID principles but requires navigating dozens of tiny classes to understand one workflow. New developers take weeks to become productive.

**How would you simplify the design without reverting to an under-engineered monolith?**

- Which abstractions are useful boundaries and which only add forwarding?
- How would you improve naming, workflow visibility, and grouping of cohesive behavior?
- How would you involve the team and evaluate whether onboarding and changeability improve?

### Q22.9 [L] — Detecting Over-Engineering

**How would you identify over-engineering during code review, and what questions would you ask the author?**

- What evidence shows that the design handles hypothetical requirements at the cost of current simplicity?
- How would you distinguish an unnecessary abstraction from an intentional extension point?
- What would you simplify now, and what would you defer until evidence demands it?

---

## 23. Evaluating Object-Oriented Designs

### Q23.1 [S] — Changeability

**What makes an object-oriented design easy to change, and how would you evaluate that before the next requirement arrives?**

- How do cohesive responsibilities, explicit contracts, low accidental coupling, and stable boundaries influence change cost?
- What evidence from past changes and defects would you review?

### Q23.2 [S] — Understandability

**What makes a design understandable to someone new to the codebase?**

- How do naming, explicit control flow, limited indirection, and cohesive types affect comprehension?
- How would you tell whether a class hierarchy or composition graph is helping or hindering understanding?

### Q23.3 [S] — Testability

**What makes an object model testable, and how would you distinguish genuine testability from a design that is merely easy to mock?**

- How do deterministic behavior, clear boundaries, and observable contracts help?
- Why might a class with dozens of injected interfaces still be difficult to test meaningfully?

### Q23.4 [S] — Runtime and Operational Costs

**What runtime and operational costs can an object-oriented abstraction introduce, and how would you evaluate them?**

- Consider allocation, dispatch, indirection, startup work, reflection, resource lifetime, and debugging complexity.
- Which costs should be measured and which are negligible relative to the design benefit?
- How would you make the trade-off explicit in a review?

### Q23.5 [S] — Reviewing a Design Without Running It

**How would you evaluate a proposed design before implementation?**

- What questions would you ask about invariants, lifetime, ownership, concurrency, errors, and expected changes?
- How would you identify untested assumptions and failure paths?
- Which small prototype or experiment would most efficiently validate the riskiest decision?

### Q23.6 [S] — Over- vs. Under-Engineering

**What signals indicate that a design is over-engineered or under-engineered?**

- How do unnecessary indirection, premature generality, duplicated rules, global state, and unclear ownership manifest differently?
- How would you decide which simplifications are safe and which would sacrifice future changeability?

### Q23.7 [L] — Balancing Design Qualities

**How do you balance changeability, understandability, testability, and performance when they conflict?**

- Which constraints are mandatory, and which can be traded off?
- How would you gather evidence and document the chosen trade-off?
- How would you know when a once-reasonable design should be revisited?

### Q23.8 [A] — Evaluating an Object Model at System Scale

**How would you evaluate an object model across a large system rather than one class at a time?**

- How would you inspect dependencies, ownership, domain boundaries, change history, performance, and failure patterns?
- Which measures are useful without becoming vanity metrics?
- How would you prioritize design improvements across teams while continuing to deliver product work?

---

## 24. Limits of OOP & Paradigm Choice

### Q24.1 [S] — Procedural Design

**When is procedural design a better fit than object-oriented design?**

- How do short-lived transformations, simple workflows, data pipelines, and algorithm-heavy operations affect the choice?
- When would introducing stateful objects add more indirection than value?

### Q24.2 [S] — Functional Design

**When is functional design more suitable than an object-heavy design?**

- How do pure functions and immutable data help with reasoning, testing, concurrency, and parallelism?
- When are object identity, encapsulated state transitions, or resource ownership still important?

### Q24.3 [S] — Data-Oriented Design

**When is data-oriented design a better fit than an object-per-entity model?**

- How do data locality, layout, batching, vectorization, and memory access patterns affect performance?
- What complexity and maintainability costs arise when changing representation for throughput?
- How would you benchmark the result and preserve a useful public object model around a data-oriented core?

### Q24.4 [S] — Limits of OOP Mechanisms

**What are the limits of inheritance, interfaces, and encapsulation, and when can they make a system harder to understand?**

- When does a class hierarchy create a fragile base class problem?
- When do interfaces become unnecessary indirection?
- When can encapsulation hide important side effects or lifecycle behavior?

### Q24.5 [S] — Concrete Types vs. Abstraction

**When would you deliberately use simple concrete types instead of introducing an abstraction?**

- What evidence would justify an interface, strategy, factory, or extension point?
- How should expected variation and dependency boundaries affect the decision?
- How can you preserve the option to abstract later without over-designing now?

### Q24.6 [S] (Scenario) — Pipeline vs. Object Model

A high-throughput component might be simpler as a data pipeline than as an object model.

**Would you preserve the object model, move to a pipeline, or mix the two? Explain how you would decide.**

- What does the workload reveal about data locality, ordering, mutable state, and throughput?
- Which domain concepts still benefit from explicit objects and invariants?
- How would you isolate a data-oriented implementation behind a clear contract and prove the performance benefit?

### Q24.7 [S] — When the Model Fights the Domain

**What signals show that an object-oriented model is fighting rather than clarifying the domain?**

- How do repeated downcasts, invalid inheritance relationships, duplicated rules, and awkward state transitions reveal misfit?
- How would you validate whether the issue is the object model itself or unclear domain rules?
- What is the smallest redesign that would clarify the concepts?

### Q24.8 [L] — Knowing When to Stop Abstracting

**How do you decide when to stop abstracting a design?**

- How much anticipated variability justifies an extension point?
- What maintenance cost does another layer add?
- How would you document the current assumption and the evidence that would trigger a future abstraction?

### Q24.9 [L] — Choosing the Primary Paradigm

**How would you choose the primary programming paradigm for a new subsystem?**

- Which aspects of the problem favor objects, pure transformations, explicit data flow, or a mix?
- How do team skills, tooling, operational needs, and performance requirements constrain the choice?
- How would you communicate the rationale and keep the design open to incremental evolution?

### Q24.10 [A] — Evaluating Mixed-Paradigm Design

**How would you assess a design that mixes object-oriented, functional, and data-oriented techniques?**

- Where should each style be used, and what boundaries keep the system coherent?
- How would you avoid translating data between representations unnecessarily?
- What indicators would show that the mix improves the design rather than making it inconsistent?

---

## 25. Dependency Direction & Architectural Boundaries

### Q25.1 [S] — Stable and Volatile Dependencies

**What makes a dependency stable or volatile, and why does dependency direction matter?**

- How can high-level business policy become coupled to infrastructure details?
- When should an abstraction be owned by the consumer rather than the implementation provider?
- How would you reduce the cost of replacing a volatile dependency without creating unnecessary abstraction layers?

### Q25.2 [S] — Consumer-Focused Contracts

**What is a consumer-focused contract, and how does it differ from a provider-focused contract?**

- How can a broad provider API force consumers to depend on capabilities they do not need?
- When are narrow consumer-owned interfaces appropriate?
- What are the risks of creating a separate interface for every call site?

### Q25.3 [S] — Layered Architecture and Dependency Direction

**How should dependencies flow in a layered architecture, and what breaks when the direction is reversed?**

- How do domain, application, infrastructure, and presentation layers relate?
- How can dependency inversion keep business policy independent of implementation details?
- How would you enforce the intended direction through project references and architecture tests?

### Q25.4 [S] — Clean and Hexagonal Architecture

**What problem do Clean Architecture and Hexagonal Architecture attempt to solve, and when are they worth the additional structure?**

- How do ports and adapters isolate policy from infrastructure?
- What costs arise from excessive mapping, indirection, and duplicated models?
- How would you tailor the architecture to a simple service versus a domain-heavy system?

### Q25.5 [S] — Domain and Infrastructure Boundaries

**How would you keep domain code independent of infrastructure concerns while still allowing it to use persistence, messaging, and external services?**

- Which interfaces belong in the domain or application layer, and which implementations belong outside?
- How would you prevent domain objects from becoming service locators or performing I/O in constructors?
- When might a direct dependency be a pragmatic trade-off rather than a meaningful architectural violation?

### Q25.6 [S] — Architecture Tests

**How would you write an architecture test that catches a forbidden dependency or layer violation?**

- Which project, namespace, assembly, or type-level rules should be enforced?
- When would you use a testing library, custom analyzer, or build-level validation?
- How would you handle exceptions and prevent them from silently becoming permanent?

### Q25.7 [S] — Bounded Contexts and Object Models

**What is a bounded context, and how should it influence the object model and shared types?**

- Why can the same business noun have different meanings in different contexts?
- How would you represent those meanings without forcing them into one universal class?
- When are mapping and explicit contracts worth the cost?

### Q25.8 [S] — Anti-Corruption Layers

**What is an anti-corruption layer, and when would you introduce one?**

- How can it isolate an external system's concepts, error behavior, and data model from your own domain?
- What belongs in the translation boundary, and what should remain domain behavior?
- How would you prevent the layer from becoming a large collection of opaque mapping rules?

### Q25.9 [S] (Scenario) — Different Meanings of `Customer`

Two bounded contexts use the term `Customer`, but one models billing identity and the other models sales engagement.

**Should they share a `Customer` class library, even if both contexts run in the same service?**

- Which behavior and data are genuinely shared, and which only have similar names?
- How would you communicate between the contexts without leaking one model into the other?
- When would a shared identifier or contract be appropriate without sharing the entire domain type?

### Q25.10 [L] — Introducing Abstractions

**What rules would you use to decide when a new abstraction is justified?**

- Which forms of variation, testing need, volatility, or ownership justify the abstraction?
- How would you recognize premature generalization?
- How would you evaluate the abstraction after it has been used in real changes?

### Q25.11 [L] — Acyclic Dependency Graphs

**How would you keep a large codebase's project and package dependency graph acyclic?**

- How can cycles reveal misplaced responsibilities or abstractions owned by the wrong layer?
- When would you extract a neutral contract assembly, invert a dependency, or combine projects instead?
- How would architecture checks prevent cycles from reappearing?

### Q25.12 [A] — Governance Across Teams

**How would you govern dependency direction across many teams without turning architecture guidance into a delivery bottleneck?**

- Which rules should be automated, and which require design review?
- How would teams request justified exceptions and document their expiration or follow-up?
- How would you measure whether the rules improve changeability and reduce cross-team coordination?

---

## 26. Local Objects vs. Distributed Services

### Q26.1 [S] — Local Calls vs. Remote Calls

**What fundamental differences separate a local method call from a remote service call?**

- Which failure modes—timeouts, partial failure, serialization, network partitions, retries, and duplicate delivery—are hidden by a local-looking abstraction?
- How do latency and resource consumption change the design?
- What contract should a client understand before treating remote work as an operation on a local object?

### Q26.2 [S] — Fallacies of Distributed Computing

**Which common assumptions about distributed systems are unsafe, and how should they affect object and service design?**

- How do unreliable networks, changing topology, latency, partial failure, and independent deployment affect contracts?
- Why is remote identity or state not equivalent to a local reference?
- Which failure-handling guarantees belong in the service contract and which belong in orchestration?

### Q26.3 [S] — Service Contracts vs. Local Interfaces

**What must a service contract define that a local interface often leaves implicit?**

- How should it express timeouts, cancellation, retries, idempotency, versioning, and error semantics?
- Why must payload evolution and compatibility be considered for independently deployed consumers?
- How would you ensure callers do not mistake a remote operation for an infallible method call?

### Q26.4 [S] — Designing for Partial Failure

**How would you design an object or service that depends on another service which may become unavailable?**

- When are retries, timeouts, circuit breakers, bulkheads, or fallback behavior appropriate?
- How would you avoid retry storms or hiding a serious consistency problem behind stale data?
- What should the API tell the caller when the result is unknown because the remote operation may have completed before timing out?

### Q26.5 [S] — Idempotency Across Service Boundaries

**Why does idempotency matter at a service boundary, and how can an object model support retry-safe behavior?**

- How would you define operation identity and store the outcome associated with an idempotency key?
- What happens if the process crashes after the business effect but before recording the outcome?
- How would you handle reuse of a key with a different request payload?

### Q26.6 [S] — Modeling Uncertain Remote Outcomes

**How should a client represent a remote call that times out even though the operation may have succeeded?**

- Why is a timeout not proof that the server did nothing?
- When would a status query, idempotency key, operation resource, or reconciliation process be needed?
- How would you prevent an API from encouraging unsafe blind retries?

### Q26.7 [S] (Scenario) — Local-Looking Remote Repository

A remote service is hidden behind an interface that looks like a local repository. Callers do not handle timeouts, retries, or partial failure, and production incidents are frequent.

**What failure modes are missing from the contract, and how would you redesign the boundary?**

- Which parts of the local-looking interface hide remote latency, availability, and consistency assumptions?
- What would you expose to callers instead: explicit result types, cancellation and deadline parameters, operation resources, or a service-specific client?
- How would you migrate existing code without introducing retry behavior that duplicates business effects?

### Q26.8 [L] — Rules for Cross-Service Objects

**What rules would you set for modeling objects and contracts across service boundaries?**

- Which types can be shared safely, and which should be service-owned DTOs or schemas?
- How would you manage evolution, observability, idempotency, and ownership?
- How would you prevent local object-model assumptions from leaking into remote contracts?

---

## 27. Public API & Framework Design

### Q27.1 [S] — Stable Extension Points

**What makes an extension point stable, and what makes it fragile?**

- How do protected virtual methods, interfaces, delegates, callbacks, and composition differ as extension mechanisms?
- Why do undocumented call order, mutable protected state, and callbacks under locks make extension points difficult to evolve?
- How would you communicate the guarantees that third-party implementers may rely on?

### Q27.2 [S] — Extensibility Mechanisms

**How would you choose between inheritance, composition, interfaces, and delegates for a framework's extension model?**

- Which mechanism best fits a multi-operation contract, an overridable algorithm, a small callback, or a replaceable collaborator?
- How would you limit accidental coupling between framework internals and consumer implementations?
- What compatibility tests should cover external extensions?

### Q27.3 [S] — Versioning Framework Extension Points

**How would you version a framework's extension points while allowing consumers to upgrade independently?**

- How would you distinguish supported extension points from internal implementation hooks?
- When would a new interface, adapter, default interface member, or parallel extension mechanism be appropriate?
- How would you deprecate an old extension point and validate the migration path?

### Q27.4 [S] — Public vs. Protected Members

**How do public and protected members serve different consumers in a framework, and when would you add a protected virtual member?**

- Why does a protected member create compatibility obligations for derived classes even if it is not callable by ordinary consumers?
- When is adding a protected virtual method helpful, and when does it expose too much implementation detail?
- When would sealing a type or override be justified?

### Q27.5 [S] — Plugin Architecture and Isolation

**How would you design a plugin architecture, and what isolation guarantees does it need?**

- How would you define discovery, capability contracts, version compatibility, and failure handling for plugins?
- What security and reliability risks arise if plugins execute in the same process with full trust?
- When would an out-of-process boundary be worth the operational cost?

### Q27.6 [L] — Framework API Checklist

**What is your checklist for reviewing a framework's public API?**

- How would you assess naming, inheritance constraints, lifecycle, ownership, nullability, exceptions, and thread safety?
- What source/binary compatibility and platform constraints matter?
- How would you detect accidental API growth and test real extension scenarios?

### Q27.7 [A] — Designing a Stable SDK

**You are designing a public SDK with extension points that must survive multiple major releases. How would you choose and govern those extension points?**

- How would you separate stable contracts from implementation details?
- How would you support capabilities without requiring all existing implementations to change immediately?
- Which compatibility tooling, sample extensions, and deprecation policies would you put in place?

---

## 28. Code Reading & Debugging

For each snippet, explain the behavior, identify the violated design assumption or language rule, propose a fix, and discuss when the issue matters in a real system.

### Q28.1 [S] (Code) — Invalid Inheritance Contract

**What is wrong with this hierarchy, and how would you remodel it?**

```csharp
class Bird
{
    public virtual void Fly() { }
}

class Penguin : Bird
{
    public override void Fly() => throw new NotSupportedException();
}
```

- Why is this a behavioral-contract problem rather than merely a missing implementation?
- How could capabilities such as `IFly` or a different hierarchy model flying behavior more accurately?
- How would you migrate without immediately breaking existing callers?

### Q28.2 [S] (Code) — Virtual Call During Construction

**What happens when this code runs, and what is risky about the design?**

```csharp
class Base
{
    public Base() => Initialize();
    public virtual void Initialize() { }
}

class Derived : Base
{
    private int _value;

    public override void Initialize() => _value = 42;
}
```

- What is `_value` when the override begins, and why?
- What would change if the field had a declaration-time initializer versus an assignment in the derived constructor body?
- How would you restructure initialization to avoid exposing partially established state?

### Q28.3 [S] (Code) — Method Hiding

**What does this code print, and why?**

```csharp
class A
{
    public void M() => Console.WriteLine("A");
}

class B : A
{
    public new void M() => Console.WriteLine("B");
}

A a = new B();
a.M();
```

- What would change if `A.M` were virtual and `B.M` overrode it?
- What maintainability risks arise when hiding is used accidentally?

### Q28.4 [S] (Code) — Encapsulation of an Aggregate

**What is wrong with this object from an encapsulation and invariant perspective, and how would you redesign it?**

```csharp
class Order
{
    public Guid Id { get; set; }
    public List<Line> Lines { get; set; } = new();

    public void AddLine(Line line) => Lines.Add(line);

    public decimal Total() => Lines.Sum(line => line.Price);
}
```

- How can callers bypass `AddLine` and mutate the collection directly?
- Which validation and business rules should be enforced by the order?
- How would you expose the lines for reading without exposing unrestricted mutation?

### Q28.5 [S] (Code) — Mutable Hash Key

**What happens in this example, and what equality contract and design principle are relevant?**

```csharp
sealed class Customer : IEquatable<Customer>
{
    public string Name { get; set; } = "";

    public bool Equals(Customer? other) =>
        other is not null && Name == other.Name;

    public override bool Equals(object? obj) =>
        obj is Customer other && Equals(other);

    public override int GetHashCode() => Name.GetHashCode();
}

var set = new HashSet<Customer>();
var customer = new Customer { Name = "Alice" };
set.Add(customer);
customer.Name = "Bob";
Console.WriteLine(set.Contains(customer));
```

- Why can changing the name make lookup fail after insertion?
- Why is consistent `Equals` and `GetHashCode` necessary but not sufficient if the key can mutate?
- How would an immutable key or stable identity prevent this class of bug?

### Q28.6 [S] (Code) — Interface with Unrelated Responsibilities

**What is wrong with this interface, and how would you redesign the contract boundaries?**

```csharp
interface IRepository<T>
{
    T? Get(int id);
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

- Which operations represent repository behavior, transaction coordination, and logging concerns?
- Why might `Find` using an expression tree impose provider-specific assumptions on every implementation?
- How would you split responsibilities without creating an excessive number of interfaces or hiding transaction ownership?

### Q28.7 [S] (Code) — Mixed Responsibilities

**What design problem is suggested by this structure, and how would you refactor it without simply creating a class for every method?**

```csharp
class EmailSender
{
    public void Send(string to, string subject, string body)
    {
        // Send the email.
    }
}

class OrderProcessor
{
    private readonly EmailSender _emailSender;

    public void Process(Order order)
    {
        // Validation, pricing, persistence, payment, and email all happen here.
    }
}
```

- Which behavior belongs in the domain model and which belongs in application orchestration or infrastructure?
- How would you identify cohesive responsibilities and test them independently?
- How would you preserve the workflow and failure behavior during the refactor?

### Q28.8 [S] (Code) — Event Subscription Ownership

**What is wrong with the subscriber's disposal behavior, and how would you make unsubscription safe?**

```csharp
class Publisher
{
    public event EventHandler? Changed;
}

class Subscriber : IDisposable
{
    private readonly Publisher _publisher;

    public Subscriber(Publisher publisher)
    {
        _publisher = publisher;
        _publisher.Changed += Handle;
    }

    private void Handle(object? sender, EventArgs e) { }

    public void Dispose()
    {
        // The handler is never unsubscribed.
    }
}
```

- How can the publisher keep the subscriber alive through the event delegate?
- What should `Dispose` do, and how should repeated disposal be handled?
- What would change if the subscriber used a capturing lambda instead of a named method?
- When would a disposable subscription token improve the API?

---

## 29. Scenario-Based Interviews

These are longer, integrative conversations intended for approximately 20–40 minutes. They deliberately combine several topics; use the discussion points to explore the candidate's reasoning rather than requiring a single prescribed design.

### Q29.1 [S] (Scenario) — Untangling a God Class

An `Order` class validates input, calculates discounts, persists itself, charges a card, and sends email. It is difficult to test, and small changes frequently break unrelated behavior.

**How would you refactor the class incrementally while preserving behavior and continuing to ship features?**

- What evidence would you collect before changing the design, and which characterization tests would you write?
- How would you separate domain rules, application orchestration, persistence, payment integration, and notifications?
- Which invariants should remain inside the domain model, and which operations belong in application services?
- How would you introduce the new collaborators without creating excessive indirection?
- What would you measure to determine whether the refactor improved changeability and reliability?

### Q29.2 [S] (Scenario) — A Hierarchy That Violates Its Contract

A `Penguin` derives from `Bird`, but the base class exposes `Fly()`. The derived implementation throws `NotSupportedException`, and a caller encounters the exception in production.

**How would you diagnose the behavioral-subtyping problem and redesign the model without a big-bang rewrite?**

- Which assumption in the base contract is invalid for the derived type?
- Would you model capabilities with interfaces, composition, or a different hierarchy?
- How would you migrate existing callers that expect every `Bird` to fly?
- What tests and code-review checks would prevent similar invalid inheritance relationships?

### Q29.3 [S] (Scenario) — Partially Initialized Objects

A base-class constructor calls a virtual method. A derived override assumes that all derived state is initialized, leading to intermittent failures after new fields are added.

**How would you explain the initialization sequence and redesign object construction to protect invariants?**

- Which derived field initializers have run before the base constructor body, and which constructor-body assignments have not?
- Why does adding declaration-time initializers sometimes change the observed behavior without fixing the underlying design?
- How would you replace the virtual constructor call with safer initialization and factory patterns?
- How would you locate similar constructor dispatch across the codebase?

### Q29.4 [S] (Scenario) — Event Leak in a Long-Lived Publisher

A singleton publishes an event. Short-lived subscribers attach handlers in their constructors and never unsubscribe. Memory usage grows over days, and the publisher's invocation list contains thousands of entries.

**How would you prove the retention path and redesign the subscription model?**

- What heap-dump evidence would show that the publisher retains the subscribers or captured closures?
- How would you make subscription ownership explicit with stored delegates or disposable tokens?
- If you cannot change the publisher, what options remain, and what limitations do weak-event approaches introduce?
- How would you verify that the fix prevents retention over a representative workload?

### Q29.5 [S] (Scenario) — Mutable Equality Keys

An object is stored in a `HashSet<T>`. After a property changes, `Contains` returns false, even though the object was previously added.

**How would you diagnose the equality and hashing contract, fix the type, and search for the same defect elsewhere?**

- Which properties participate in `Equals` and `GetHashCode`, and why must they remain stable while the object is a key?
- Would you choose immutability, stable identity, or a separate immutable key type?
- How would you test the design with both sets and dictionaries?

### Q29.6 [S] (Scenario) — Mutable Singleton State Under Load

A singleton with mutable state returns inconsistent results under load. Restarting the process temporarily fixes the symptom, but no clear error appears in the logs.

**How would you distinguish a data race from stale cached state or a dependency failure, and how would you redesign the object?**

- What evidence would you gather using concurrency-focused tests, traces, metrics, or a dump?
- How would you compare locking, immutable snapshots, atomic operations, and partitioning state?
- What are the throughput, consistency, and memory trade-offs of each approach?
- How could you make incorrect concurrent access harder to express in the design?

### Q29.7 [S] (Scenario) — Resource Lifetime Across Scopes

A service intermittently throws `ObjectDisposedException` because a dependency is shared across scopes and one consumer disposes it while another still uses it.

**How would you reconstruct the ownership model and fix the lifetime defect?**

- Who created the resource, who owns it, and which scope disposes it?
- How would you distinguish premature disposal from double disposal or use-after-return of a pooled resource?
- Would you use a factory, scoped ownership, reference counting, or a different sharing model?
- How would you test concurrent use, cancellation, and exception paths?

### Q29.8 [S] (Scenario) — Payment Providers and Growing Conditionals

A payment processor has a growing switch statement for provider-specific behavior. Providers have different request contracts, error responses, and retry rules, and changes are increasingly risky.

**How would you decide between keeping the switch, introducing strategies, or using a plugin-style provider model?**

- Which behaviors belong behind a common contract, and which provider-specific differences must remain explicit?
- How would you handle provider selection, configuration, idempotency, timeouts, and errors?
- How would you test each provider without mocking away the behavior that matters?
- How would you introduce the new model without destabilizing existing payment flows?

### Q29.9 [S] (Scenario) — Broad Interface and External Implementers

An interface has ten methods, most implementations use only three, and several implementations are maintained outside your organization.

**How would you improve interface cohesion without forcing all consumers into an unsafe or disruptive migration?**

- Which capabilities should become separate interfaces, and which methods are genuinely part of one cohesive contract?
- How would you use adapters, opt-in capability interfaces, or default interface members where supported?
- How would you test existing external implementers and provide a staged migration plan?

### Q29.10 [S] (Scenario) — Over-Mocked Test Suite

A test suite mocks almost every method and breaks after internal refactoring. Developers avoid changing a class because the mock setup and expected call sequences are difficult to maintain.

**How would you identify whether the main problem is test design, object boundaries, or both?**

- Which mocks correspond to real external boundaries, and which mirror implementation details?
- What behavior should be tested through the public API, and where would a fake or real collaborator be better?
- How would you reduce brittle tests while preserving meaningful regression coverage?
- What evidence would show that the revised suite makes refactoring safer?

### Q29.11 [S] (Scenario) — ORM Conflicts with Domain Invariants

A domain model uses private setters, value objects, and constructors that enforce invariants. The ORM is difficult to configure without exposing setters or creating partially valid objects.

**How would you balance persistence requirements against domain integrity?**

- Which ORM materialization and mapping features could preserve encapsulation?
- When would you introduce a separate persistence model and explicit mapping layer?
- How would you handle legacy persisted records that violate current invariants?
- What performance and maintenance costs would you measure before committing to a separate model?

### Q29.12 [S] (Scenario) — Anemic Model vs. Over-Engineered Domain

A codebase stores entities as DTO-like objects with public setters, and business rules are duplicated across service classes. A proposed refactor adds many tiny domain services and interfaces, making the workflow harder to follow.

**How would you move business behavior to appropriate domain boundaries without over-engineering the model?**

- Which invariants and state transitions naturally belong on entities or value objects?
- Which responsibilities genuinely belong in application services or domain services?
- How would you decide whether an abstraction is cohesive and useful rather than a forwarding layer?
- How would you migrate incrementally with characterization and contract tests?

### Q29.13 [L] (Scenario) — Lock Contention in a Shared Object

Many requests contend on one mutable object. Lock contention limits throughput, but redesigning the object could affect consistency guarantees and memory usage.

**How would you investigate the bottleneck and compare locking, immutability, partitioning, and redesign?**

- What would you measure about lock acquisition, wait duration, hold duration, and work inside the critical section?
- Which operations require atomic consistency, and which can work with snapshots or per-key state?
- How would you test correctness under concurrent updates and verify improvement under representative load?
- How would you introduce the change incrementally and roll back safely if the new model regresses?

### Q29.14 [S] (Scenario) — Unsafe Plugin Type Assumptions

A plugin-based application uses downcasts that succeed in tests but fail in production for third-party implementations.

**How would you redesign the extension contract so unsupported capabilities are detected and handled explicitly?**

- Which capabilities should be declared through interfaces or explicit metadata rather than inferred through concrete types?
- How would you validate plugin versions and required capabilities at load time?
- What should happen when a plugin is unknown or only partially compatible?
- How would you test the loading boundary against missing, malformed, or incompatible plugins?

### Q29.15 [S] (Scenario) — Deserialization Violates Domain Rules

JSON deserialization creates objects that violate constructor invariants, and invalid state reaches business logic.

**How would you establish a safe boundary between deserialized input and the domain model?**

- What does the chosen serializer do with constructors, setters, and required members?
- When would a DTO plus explicit validation and mapping be preferable to direct domain deserialization?
- When would a custom converter be justified, and what risks would it introduce?
- How would you test missing, null, malformed, and inconsistent data?

### Q29.16 [S] (Scenario) — Pattern Overuse

A team applies a design pattern to nearly every problem. The application now has many interfaces, factories, managers, and forwarding classes for workflows that used to be simple.

**How would you simplify the design while retaining abstractions that provide real value?**

- Which layers exist only to forward calls, and which isolate meaningful variation or external dependencies?
- How would you compare the current design with a simpler alternative using real change scenarios?
- How would you make the simplification without replacing over-engineering with a monolithic class?
- What team guidance would help future designs favor the problem over the pattern catalog?

---

*End of question bank.*
