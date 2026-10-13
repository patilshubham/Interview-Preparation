# Design Patterns — Interview Question Bank

**Purpose:** A curated, interview-ready question bank covering design patterns, pattern selection, and the practical reasoning required to apply, combine, and remove patterns in real codebases. Questions are organized by topic, progress from fundamentals to architect-level reasoning, and include realistic scenario-based questions with structured follow-ups. Main questions are independently understandable; follow-ups explore depth, trade-offs, failure modes, and production implications.

**How to use:** Levels indicate the depth of reasoning expected — [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Questions marked **(Scenario)** describe a realistic engineering situation. Questions marked **(Code)** include a snippet to read and critique. Short alternatives are optional, more conversational ways to open the same topic. This bank focuses on design patterns and their application; SOLID principles, OOP design, and architectural governance have separate banks.

---

## Table of Contents

1. [Pattern Fundamentals & Selection](#1-pattern-fundamentals--selection)
2. [Creational Patterns](#2-creational-patterns)
3. [Structural Patterns](#3-structural-patterns)
4. [Behavioral Patterns](#4-behavioral-patterns)
5. [Pattern Comparisons & Selection](#5-pattern-comparisons--selection)
6. [C# / .NET Implementation Decisions](#6-c--net-implementation-decisions)
7. [Async, Concurrency, Lifecycle & Ownership](#7-async-concurrency-lifecycle--ownership)
8. [Correctness, Security & Performance](#8-correctness-security--performance)
9. [Refactoring Toward & Away From Patterns](#9-refactoring-toward--away-from-patterns)
10. [Anti-Patterns & Pattern Governance](#10-anti-patterns--pattern-governance)
11. [Enterprise, Messaging, Resilience & Architectural Patterns](#11-enterprise-messaging-resilience--architectural-patterns)
12. [Code Reading & Review](#12-code-reading--review)
13. [Scenario-Based Interviews](#13-scenario-based-interviews)

---

## 1. Pattern Fundamentals & Selection

**Q1.1 [J]** What is a design pattern, and how does it differ from an algorithm, a library, and a framework?

- **Q1.1.1:** What is a design pattern *not*?

**Q1.2 [J]** Why are design patterns useful?

- **Q1.2.1:** What do they give a team beyond the code itself?

**Q1.3 [M]** How do the creational, structural, and behavioral categories differ, and when would each be relevant?

- **Q1.3.1:** Give one example of each and explain what category-specific problem it addresses.

**Q1.4 [M]** How do SOLID principles relate to design patterns?

- **Q1.4.1:** Which patterns directly implement which principles?

**Q1.5 [M]** What are the costs of using a design pattern?

- **Q1.5.1:** When does a pattern hurt more than it helps?

**Q1.6 [M]** How do design patterns differ from architectural patterns, and where does each belong in a system?

**Q1.7 [M]** How do you choose a pattern for a problem?

- **Q1.7.1:** What is your starting point?
- **Q1.7.2:** What evidence do you look for before introducing one?

**Q1.8 [S]** Can multiple patterns solve the same problem?

- **Q1.8.1:** How do you pick between them?

**Q1.9 [S]** What signals tell you a pattern is over-engineering?

- **Q1.9.1:** Give a concrete example from a codebase you have worked on.

**Q1.10 [S]** When does a pattern become an anti-pattern?

- **Q1.10.1:** What changes about the context to make that happen?

**Q1.11 [S]** When would you choose a simpler design over a pattern, even when the pattern is technically "correct"?

**Q1.12 [L]** How do you build a shared vocabulary of patterns on a team without it becoming dogmatic?

**Q1.13 [A]** How do you govern pattern adoption across many teams and services?

---

## 2. Creational Patterns

### Factory Method & Simple Factory

**Q2.1 [J]** What problem does a factory solve, and what does it hide from callers?

**Q2.2 [M]** What is the difference between a Simple Factory and the Factory Method pattern?

- **Q2.2.1:** When would you use each?

**Q2.3 [M]** When is a factory unnecessary, and what does it cost when it is not earning its place?

**Q2.4 [S]** What is the difference between a factory and dependency injection?

- **Q2.4.1:** When would you use each?

**Q2.5 [S] (Scenario)** A payment service contains a growing switch over payment provider names, and new providers arrive monthly. How would you redesign it?

- **Q2.5.1:** Where would selection and construction live after the change?
- **Q2.5.2:** What would you do about the existing tests?
- **Q2.5.3:** What signals tell you to change now versus later?

**Q2.6 [S] (Scenario)** A factory instantiates arbitrary configured types by reflection.

- **Q2.6.1:** What are the risks?
- **Q2.6.2:** How would you make it safe against hostile or malformed configuration?
- **Q2.6.3:** How does this interact with trimming and Native AOT?

**Q2.7 [S]** How do you handle a factory that needs to create objects with different lifetimes?

**Q2.8 [L]** When would you introduce a factory versus constructing directly?

### Abstract Factory

**Q2.9 [M]** What problem does Abstract Factory solve, and when would you use it over Factory Method?

**Q2.10 [M]** What is a product family, and why does consistency across the family matter?

**Q2.11 [S] (Scenario)** A family of related objects — a repository, a unit of work, and a cache — must be created consistently for a given backend, and you have three backends. How would you ensure the family is consistent?

- **Q2.11.1:** What happens when a new product is added to the family?
- **Q2.11.2:** How does Abstract Factory interact with DI in this design?
- **Q2.11.3:** When would you prefer DI over a hand-rolled Abstract Factory?

**Q2.12 [S] (Scenario)** A reflection-based Abstract Factory increases application startup time noticeably. When would compiled factories or source generation be justified?

- **Q2.12.1:** What would you measure to decide?

### Builder

**Q2.13 [M]** What problem does Builder solve, and when would you use one?

**Q2.14 [M]** What is the difference between Builder, a constructor with defaults, and an object initializer?

- **Q2.14.1:** When would you pick each?

**Q2.15 [S] (Scenario)** A report object has many optional settings, and some combinations are invalid. Would you use a Builder, a factory method, or a validated constructor?

- **Q2.15.1:** What invariants must the builder enforce?
- **Q2.15.2:** What happens when a required field is missing at `Build()`?

**Q2.16 [S]** What is a fluent builder, and what are the trade-offs compared to a non-fluent one?

**Q2.17 [S]** How do you handle nested builders, and what do they cost in complexity?

**Q2.18 [S]** How do you make a builder thread-safe?

**Q2.19 [S]** Can a builder produce invalid partial objects?

- **Q2.19.1:** How would you prevent that structurally?

### Singleton

**Q2.20 [M]** What problem does the Singleton pattern solve, and what does it not solve?

**Q2.21 [M]** Why is Singleton often criticized, and what specific problems does it introduce into a codebase?

**Q2.22 [S]** What is the difference between the Singleton pattern and a singleton DI lifetime?

- **Q2.22.1:** Which would you prefer in a modern .NET application, and why?

**Q2.23 [S]** What are the thread-safe ways to implement Singleton in C#?

- **Q2.23.1:** Which would you choose, and what role does `Lazy<T>` play?

**Q2.24 [S] (Scenario)** A singleton cache occasionally corrupts its state under load. How would you separate the lifetime choice from the thread-safety requirement, and what are your options?

- **Q2.24.1:** What would you measure before and after the fix?

**Q2.25 [S] (Scenario)** A Singleton is implemented manually even though the application uses a DI container. Which construction, disposal, testability, and lifetime concerns favor container ownership?

- **Q2.25.1:** What if the class is used before the container starts?

**Q2.26 [S]** How do you test code that depends on a Singleton, and what is the design fix that makes the test straightforward?

**Q2.27 [L]** When is Singleton the right call, and when is it never the right call?

### Prototype

**Q2.28 [M]** What is the Prototype pattern, and when would you use it?

**Q2.29 [S]** What is the difference between shallow and deep cloning, and what goes wrong with a shallow clone?

**Q2.30 [S]** How would you implement a deep clone in C#, and what are the trade-offs of each approach?

**Q2.31 [S]** When is `with` on a record an instance of Prototype?

- **Q2.31.1:** What role does `ICloneable` play, and why is it discouraged?

---

## 3. Structural Patterns

### Adapter

**Q3.1 [J]** What problem does Adapter solve, and what does it hide from callers?

**Q3.2 [M]** What is the difference between Adapter and Facade?

- **Q3.2.1:** Give an example of each.

**Q3.3 [S] (Scenario)** A third-party shipping SDK exposes types and operations that do not match your domain model. How would an Adapter protect the application?

- **Q3.3.1:** What happens when the SDK changes its API?
- **Q3.3.2:** What would you test at the adapter boundary?
- **Q3.3.3:** How does this relate to an Anti-Corruption Layer?

**Q3.4 [S]** What is the cost of an adapter chain, and when is it too much?

### Decorator

**Q3.5 [J]** What problem does Decorator solve, and how does it differ from inheritance?

**Q3.6 [M]** How does Decorator differ from Proxy?

- **Q3.6.1:** Give an example of each.

**Q3.7 [S] (Scenario)** Logging, metrics, caching, retries, and authorization are duplicated across several services. Which behaviors belong in decorators, what order should they run in, and why does order matter?

- **Q3.7.1:** How would you test each decorator independently?
- **Q3.7.2:** How would you enforce order once it is defined?

**Q3.8 [S] (Scenario)** A decorator retries a non-idempotent payment command and creates duplicate charges.

- **Q3.8.1:** Which contract was missing?
- **Q3.8.2:** How would you fix the ordering, and how would you test for it?

**Q3.9 [S] (Scenario)** An authorization decorator is registered inside a caching decorator, and cached data from one user is served to another.

- **Q3.9.1:** How would you reason about the correct order?
- **Q3.9.2:** How would you enforce it going forward?

**Q3.10 [S] (Scenario)** A decorator disposes an inner service it does not own, and later calls on that service throw `ObjectDisposedException`.

- **Q3.10.1:** How would you define the ownership contract across a decorator chain?

**Q3.11 [S]** How is ASP.NET Core middleware a decorator?

- **Q3.11.1:** What about HTTP delegating handlers?
- **Q3.11.2:** What about `Stream` implementations?

**Q3.12 [S]** A decorator must preserve cancellation, exception, and disposal behavior of the inner service.

- **Q3.12.1:** What contract tests would you write?

**Q3.13 [L]** What is your rule for when a cross-cutting concern belongs in a decorator versus somewhere else?

### Facade

**Q3.14 [M]** What problem does Facade solve, and what does it not hide?

**Q3.15 [S] (Scenario)** A subsystem requires calls to six classes in a specific order. Would a Facade help, and what behavior should it own versus not own?

**Q3.16 [S]** What is the difference between a Facade and a Mediator?

- **Q3.16.1:** When would you use each?

**Q3.17 [S]** When does a Facade become a god object, and how would you detect it?

### Proxy

**Q3.18 [M]** What problem does Proxy solve, and how does it differ from Decorator?

**Q3.19 [S] (Scenario)** A Proxy makes a remote call appear local, and callers omit timeouts and cancellation. How would you make latency and failure visible in the contract?

- **Q3.19.1:** What would you change about the interface?

**Q3.20 [S] (Scenario)** A Proxy cache improves reads but returns stale data for security-sensitive operations. Which operations should bypass caching, and how should invalidation work?

- **Q3.20.1:** How would you test specifically for cross-user staleness?

**Q3.21 [S]** Which concerns can a Proxy hide dangerously, and how would you expose them?

**Q3.22 [S]** What is the difference between a Proxy and a lazy-loading wrapper?

- **Q3.22.1:** What about a virtual proxy?

**Q3.23 [S]** How does a Proxy interact with DI and interception frameworks?

### Composite

**Q3.24 [M]** What problem does Composite solve, and when would you use one?

**Q3.25 [S] (Scenario)** A document tree contains files and folders that clients should traverse uniformly. How would Composite model the structure?

- **Q3.25.1:** What are the invariants of the tree?
- **Q3.25.2:** Which operations belong on the composite interface?

**Q3.26 [S] (Scenario)** A Composite recursively traverses a very deep tree and exhausts the stack. How would traversal strategy and Iterator design help?

- **Q3.26.1:** What about an explicit stack?

**Q3.27 [S]** When does Composite make an API harder to use, and what is the trade-off?

**Q3.28 [S]** How would you test a Composite structure, including malformed trees?

### Bridge

**Q3.29 [M]** What problem does Bridge solve, and how does it differ from Adapter?

**Q3.30 [S]** When would you use Bridge instead of inheritance? Give an example.

**Q3.31 [S]** How does Bridge relate to Strategy, and what is the difference?

**Q3.32 [S]** When is Bridge over-engineering?

### Flyweight

**Q3.33 [M]** What problem does Flyweight solve, and what is the intrinsic-versus-extrinsic state distinction?

**Q3.34 [S]** When would you use Flyweight in a C# application?

- **Q3.34.1:** What about string interning as a form of Flyweight?

**Q3.35 [S]** What is the cost of Flyweight, and when would you avoid it?

---

## 4. Behavioral Patterns

### Strategy

**Q4.1 [J]** What problem does Strategy solve, and what does it replace?

**Q4.2 [M]** When would you use Strategy over a conditional, and when would you keep the conditional?

**Q4.3 [S] (Scenario)** A tax calculation has three stable cases and no expected extension. Would Strategy improve the design or add unnecessary indirection?

- **Q4.3.1:** What signals would tell you the abstraction is worth introducing?

**Q4.4 [S]** A strategy has a single stateless method. Would you implement it as an interface, a delegate, a static function, or a class?

- **Q4.4.1:** What is the trade-off between these options?

**Q4.5 [S]** What is the difference between Strategy and State, and how do you tell them apart?

- **Q4.5.1:** Give an example where choosing the wrong one causes pain.

**Q4.6 [S]** How does Strategy relate to Template Method?

- **Q4.6.1:** When would you replace one with the other?

**Q4.7 [S]** When can a C# delegate replace a Strategy class, and when can it not?

**Q4.8 [S]** How would you test a Strategy, and how would you test the selection logic separately?

### State

**Q4.9 [M]** What problem does State solve, and when would you use State instead of an enum?

**Q4.10 [S] (Scenario)** An order behaves differently in Draft, Paid, Shipped, and Cancelled states. When is State better than an enum with a switch?

- **Q4.10.1:** How would you model the transitions?
- **Q4.10.2:** Where does transition validation live?

**Q4.11 [S] (Scenario)** A State object permits transitions that violate business rules.

- **Q4.11.1:** Where should transition validation live?
- **Q4.11.2:** What about concurrency protection?
- **Q4.11.3:** How would you prevent invalid transitions at compile time?

**Q4.12 [S]** How do you test a state machine, especially one with many transitions?

**Q4.13 [S]** How would you persist state across a restart, and what changes for distributed state?

### Command

**Q4.14 [M]** What problem does Command solve, and when would you use one?

**Q4.15 [S] (Scenario)** Operations must be queued, retried, audited, and sometimes undone. How would Command support those requirements?

- **Q4.15.1:** What about idempotency?
- **Q4.15.2:** What about ordering?

**Q4.16 [S] (Scenario)** A command object is allocated for every item in a high-throughput stream, and GC pressure is significant. Would delegates, structs, batching, or pooling improve the design?

- **Q4.16.1:** What would you measure before and after?

**Q4.17 [S]** When is a delegate sufficient instead of a Command object, and when is it not?

**Q4.18 [S]** What is the difference between Command and Event, and why does the distinction matter in a distributed system?

**Q4.19 [S] (Scenario)** A command fails halfway through its work. What are your options for handling the partial state?

- **Q4.19.1:** What about compensation?

**Q4.20 [S]** How do you version a command, and what happens when its schema changes?

### Chain of Responsibility

**Q4.21 [M]** What problem does Chain of Responsibility solve, and when would you use one?

**Q4.22 [S] (Scenario)** Validation rules must run in order and may stop processing. How would you design a chain without hiding failures?

- **Q4.22.1:** What about partial validation?

**Q4.23 [S] (Scenario)** A chain handler forgets to invoke the next handler, and requests disappear without errors.

- **Q4.23.1:** How would you improve pipeline diagnostics?
- **Q4.23.2:** What tests would catch this class of bug?
- **Q4.23.3:** How would you prevent it structurally?

**Q4.24 [S]** How is ASP.NET Core middleware a Chain of Responsibility?

- **Q4.24.1:** What about a message handler pipeline?

**Q4.25 [S]** What is the difference between Chain of Responsibility and Decorator, and when would you use each?

**Q4.26 [S]** How do you handle an exception in the middle of a chain, and what about short-circuiting?

### Template Method

**Q4.27 [M]** What problem does Template Method solve, and when would you use one?

**Q4.28 [S] (Scenario)** A base class defines an algorithm with a few overridable steps, but subclasses are becoming fragile and changes to the base break them.

- **Q4.28.1:** Would Strategy be a better replacement, and what signals tell you?

**Q4.29 [S]** What is the difference between Template Method and Strategy, and how do you choose?

**Q4.30 [S]** How does Template Method interact with LSP, and what are the common violations?

**Q4.31 [S]** How do you prevent a subclass from breaking the template's invariants, and what role does `sealed` play?

### Mediator

**Q4.32 [M]** What problem does Mediator solve, and when would you use one?

**Q4.33 [S] (Scenario)** Dozens of components communicate through one Mediator, and behavior becomes difficult to follow. How would you decide which interactions should become direct?

- **Q4.33.1:** What signals tell you the Mediator is overused?

**Q4.34 [S]** When does Mediator become a god object, and how would you detect it?

**Q4.35 [S]** How do you test a Mediator, especially one with many participants?

**Q4.36 [S]** What is the difference between Mediator and Facade, and when would you use each?

### Observer

**Q4.37 [J]** What problem does Observer solve, and how does C#'s `event` keyword implement it?

**Q4.38 [M]** What is the difference between Observer and publish-subscribe, and what changes when a broker is involved?

**Q4.39 [S] (Scenario)** Event subscribers are never garbage-collected because a long-lived publisher retains them. How would you diagnose it, fix it, and design so it cannot happen?

- **Q4.39.1:** How would you confirm the root path in a memory dump?
- **Q4.39.2:** What role do `WeakEventManager` and weak references play?
- **Q4.39.3:** What if you cannot change the publisher?

**Q4.40 [S] (Scenario)** One Observer handler throws and prevents later handlers from running.

- **Q4.40.1:** How should failure isolation and execution order be defined?
- **Q4.40.2:** What about `async void` handlers?

**Q4.41 [S] (Scenario)** An Observer publishes to thousands of slow subscribers synchronously, and request latency degrades. How would you redesign fan-out, backpressure, and failure isolation?

- **Q4.41.1:** When would you use a message broker instead?

**Q4.42 [S]** What is observer reentrancy, why is it dangerous, and how would you prevent it?

**Q4.43 [S]** How do you handle subscription lifetime in a DI container, and what changes for transient subscribers?

**Q4.44 [L]** When would you use `IObservable<T>` over events, and when would you use `Channel<T>`?

### Iterator

**Q4.45 [M]** What problem does Iterator solve, and how does `IEnumerable<T>` implement it?

**Q4.46 [S]** How does `yield return` implement the Iterator pattern, and what state machine is generated underneath?

**Q4.47 [S]** What is the difference between `IEnumerable<T>` and `IEnumerator<T>`, and why does the distinction matter?

**Q4.48 [S]** When does Iterator have performance implications, and what about multiple enumeration?

**Q4.49 [S]** How would you implement a custom iterator over a tree, and what about making it lazy?

### Visitor

**Q4.50 [S]** What problem does Visitor solve, and when would you use one?

**Q4.51 [S]** What is the difference between Visitor and pattern matching, and when would you prefer each?

**Q4.52 [S]** What is double dispatch, and how does Visitor achieve it in C#?

**Q4.53 [S]** When would Visitor be over-engineering, and what is the alternative?

**Q4.54 [S]** How do you add a new operation to a Visitor hierarchy, and what about adding a new type?

**Q4.55 [L]** C# pattern matching can replace a Visitor hierarchy. How do expected type changes versus operation changes guide the choice?

### Memento

**Q4.56 [M]** What problem does Memento solve, and when would you use one?

**Q4.57 [S]** What is the difference between Memento and Command undo, and when would you use each?

**Q4.58 [S]** How would you implement Memento without exposing internal state?

**Q4.59 [S]** What are the memory concerns with Memento, and how would you bound them?

---

## 5. Pattern Comparisons & Selection

**Q5.1 [M]** Strategy versus State — how do you choose?

- **Q5.1.1:** Give an example where the wrong choice causes pain.

**Q5.2 [M]** Decorator versus Proxy — how do you choose, and how does intent differ between them?

**Q5.3 [M]** Adapter versus Facade — how do you choose?

**Q5.4 [M]** Template Method versus Strategy — how do you choose?

**Q5.5 [M]** Factory Method versus Abstract Factory — how do you choose?

**Q5.6 [M]** Builder versus Factory — how do you choose?

**Q5.7 [M]** Observer versus publish-subscribe — how do you choose?

**Q5.8 [M]** Dependency Injection versus Service Locator — why is one preferred?

**Q5.9 [S]** Chain of Responsibility versus Decorator — how do you choose?

- **Q5.9.1:** What about a pipeline that both processes and transforms?

**Q5.10 [S]** Command versus Event — how do you choose in a distributed system?

**Q5.11 [S]** Repository versus DAO — what is the difference?

**Q5.12 [S]** Mediator versus Facade versus Adapter — how do you choose?

**Q5.13 [S]** How do stability versus volatility of the underlying behavior, compile-time versus runtime variation, expected extension, current simplicity, and team comprehension influence pattern choice?

**Q5.14 [L]** When do you decide that a "which pattern" comparison is not the right framing for the actual problem?

---

## 6. C# / .NET Implementation Decisions

**Q6.1 [M]** How do interfaces, delegates, and abstract classes affect pattern implementation?

**Q6.2 [M]** How does DI support Strategy, Decorator, and Factory patterns?

- **Q6.2.1:** What does DI not solve about these patterns?

**Q6.3 [M]** Why is Service Locator considered an anti-pattern?

- **Q6.3.1:** When might it be acceptable?

**Q6.4 [S]** How do open generics support decorators in .NET DI?

- **Q6.4.1:** What are the limitations?

**Q6.5 [S] (Scenario)** Several `IHandler<T>` implementations must be discovered and decorated through DI. How would you register them without using a Service Locator?

- **Q6.5.1:** How would you control ordering?
- **Q6.5.2:** How would you support keyed selection?

**Q6.6 [S] (Scenario)** An ASP.NET Core middleware component needs scoped dependencies. How would conventional middleware and `IMiddleware` differ, and what are the lifetime implications?

**Q6.7 [S] (Scenario)** A command handler starts background work that outlives its DI scope. How would you redesign task and resource ownership?

- **Q6.7.1:** What about cancellation?
- **Q6.7.2:** What role would a hosted service play?

**Q6.8 [S] (Scenario)** An EF Core application adds a generic Repository and Unit of Work over `DbContext`. What value must those abstractions provide to justify themselves?

- **Q6.8.1:** When do they hurt rather than help?
- **Q6.8.2:** What would you remove?

**Q6.9 [S]** How do records help model commands and events, and what about mutable state within them?

**Q6.10 [S]** When is pattern matching simpler than polymorphism, and when is it worse?

**Q6.11 [S]** How do trimming and Native AOT affect reflection-based factories and proxies?

- **Q6.11.1:** What are the alternatives?

**Q6.12 [S]** How would you test a pipeline of decorators or handlers?

- **Q6.12.1:** What would you assert, and what would you deliberately not assert?

**Q6.13 [S]** How should async and cancellation behavior flow through decorators and handlers, and what contracts must each preserve?

**Q6.14 [S]** How should disposal ownership work in a decorated chain, and what is the rule?

---

## 7. Async, Concurrency, Lifecycle & Ownership

**Q7.1 [S]** How do you design an async Strategy, and what about cancellation?

**Q7.2 [S]** How do you design an async Command, and what about idempotency?

**Q7.3 [S]** How do you design a thread-safe Observer, and what about handler failure isolation?

**Q7.4 [S]** How do you bound command processing, and what happens when the queue fills?

**Q7.5 [S]** What are the alternatives to Singleton for async initialization, and when would you use one?

**Q7.6 [S]** How do you avoid holding locks across awaited work, and what are the failure modes if you do?

**Q7.7 [S]** How do you compose async decorators without leaking `ConfigureAwait` assumptions into every implementation?

**Q7.8 [S]** How do you handle disposal through a decorator chain, and who owns the inner service?

**Q7.9 [S]** How do you handle disposal through a Proxy?

**Q7.10 [S]** How do you handle event unsubscription in an Observer, and what role does `WeakEventManager` play?

**Q7.11 [S]** Who owns resources created by a factory, and how would you document it?

**Q7.12 [S]** When would you use a shared versus per-operation instance, and what drives the choice?

**Q7.13 [S]** How does object-pool ownership interact with these patterns, and what are the risks?

**Q7.14 [S] (Scenario)** An object outlives its DI scope and causes intermittent failures. How would you detect it and prevent it?

**Q7.15 [L]** What is your rule for ownership across patterned designs?

---

## 8. Correctness, Security & Performance

### Correctness

**Q8.1 [S]** How can a decorator change the observable contract behavior of the inner service? Give an example.

**Q8.2 [S]** How can a Proxy hide latency or failure, and how would you expose them?

**Q8.3 [S]** How can a State object allow invalid transitions, and where should validation live?

**Q8.4 [S]** How can a chain silently swallow requests, and how would you prevent it?

**Q8.5 [S]** What is observer reentrancy, and how would you prevent it?

**Q8.6 [S]** How can a builder produce invalid partial objects, and how would you enforce invariants?

**Q8.7 [S]** How can a factory create objects that violate domain invariants, and where should validation live?

**Q8.8 [S]** What happens when a decorator retries a non-idempotent operation, and how would you fix it?

**Q8.9 [S]** What happens when a state machine allows concurrent transitions, and how would you serialize them?

**Q8.10 [L]** What contract tests would you write for a patterned design?

### Security

**Q8.11 [S]** How would you use a decorator for authorization, and what must it not do?

**Q8.12 [S]** Why is client-side authorization insufficient, and where must checks live?

**Q8.13 [S]** How would you validate an untrusted command, and where would validation live?

**Q8.14 [S]** What are the risks of a factory that activates types from configuration, and how would you limit them?

**Q8.15 [S]** What are the risks of sensitive data in Command or Observer payloads, and how would you handle them?

**Q8.16 [S] (Scenario)** A proxy cache returns stale security-sensitive data. Which operations should bypass caching, and how would you test for it?

**Q8.17 [L]** What security rules would you set for patterned designs in your codebase?

### Performance

**Q8.18 [S]** What performance costs do patterns introduce?

- **Q8.18.1:** Consider indirection, allocation, virtual dispatch, and reflection.

**Q8.19 [S] (Scenario)** A request passes through dozens of decorators and mediator behaviors. How would you measure whether the pipeline is a bottleneck?

- **Q8.19.1:** What alternatives exist if it is?

**Q8.20 [S] (Scenario)** A command object is allocated for every item in a high-throughput stream. Would delegates, structs, batching, or pooling improve the design?

- **Q8.20.1:** What would you measure?

**Q8.21 [S] (Scenario)** A reflection-based Abstract Factory increases startup time. When would compiled factories or source generation be justified, and what would you measure?

**Q8.22 [S] (Scenario)** An Observer publishes to thousands of slow subscribers synchronously. How would you redesign fan-out and backpressure?

**Q8.23 [S] (Scenario)** A Composite recursively traverses a very deep tree and exhausts the stack. How would traversal strategy and Iterator design help?

**Q8.24 [L]** How do you balance pattern use against performance?

**Q8.25 [A]** How do you decide when a pattern's cost is worth its benefit at a system scale?

---

## 9. Refactoring Toward & Away From Patterns

### Refactoring Toward Patterns

**Q9.1 [S]** How would you replace a conditional with polymorphism, and when would that be wrong?

**Q9.2 [S]** How would you replace a constructor with a factory?

**Q9.3 [S]** How would you replace inheritance with delegation?

**Q9.4 [S]** How would you introduce a decorator for cross-cutting behavior, and what is the order of changes?

**Q9.5 [S]** How would you introduce an adapter at an external boundary?

**Q9.6 [S]** How would you introduce a strategy without breaking callers?

**Q9.7 [S]** What is branch by abstraction, and how does it help?

**Q9.8 [S]** How do you sequence a pattern refactor safely, and what tests do you need first?

**Q9.9 [S] (Scenario)** A legacy system has no tests. How would you refactor toward a pattern without breaking behavior?

**Q9.10 [L]** What is your playbook for refactoring toward a pattern incrementally?

### Refactoring Away From Patterns

**Q9.11 [S]** When would you replace a single-implementation interface, and what is the cost of leaving it in place?

**Q9.12 [S]** When would you collapse pass-through layers?

**Q9.13 [S]** When would you replace a class hierarchy with functions or data?

**Q9.14 [S]** When would you remove a premature extension point?

**Q9.15 [S] (Scenario)** A pattern-rich codebase requires navigating thirty types for one use case. How would you identify abstractions that no longer pay for themselves?

- **Q9.15.1:** What would you consolidate, and what would you keep?

**Q9.16 [S]** When would you replace a Mediator with direct calls?

**Q9.17 [S]** When would you replace a Repository with direct `DbContext` usage?

**Q9.18 [L]** How do you decide that a pattern is no longer earning its keep?

**Q9.19 [A] (Scenario)** You need to simplify a pattern-heavy codebase without breaking behavior. How would you sequence the work so the system stays shippable?

---

## 10. Anti-Patterns & Pattern Governance

### Anti-Patterns

**Q10.1 [S]** What is the Service Locator anti-pattern, why is it harmful, and what replaces it?

**Q10.2 [S]** What is a god object, and how do patterns sometimes create one?

**Q10.3 [S]** What is Singleton as global mutable state, and why is it dangerous?

**Q10.4 [S]** What is an abstraction with no meaningful contract, and what does one look like in practice?

**Q10.5 [S]** What happens when you apply a pattern to every class in a codebase?

**Q10.6 [S]** What is excessive Mediator indirection, and how would you detect it?

**Q10.7 [S]** What is a generic Repository without a useful contract, and when does it help versus hurt?

**Q10.8 [S]** What is the "pattern for pattern's sake" trap, and how would you detect it in a code review?

**Q10.9 [L]** How would you identify anti-patterns during a code review without turning the review into an ideological debate?

### Governance

**Q10.10 [S]** How do you build a shared vocabulary of patterns on a team without it becoming prescriptive?

**Q10.11 [S]** How do you provide reference implementations without forcing adoption?

**Q10.12 [S]** How do you document pattern decisions?

- **Q10.12.1:** What is an architecture decision record, and what does it capture that documentation usually does not?

**Q10.13 [S]** How do you review pattern use in code review?

**Q10.14 [S]** How do you decide when a pattern should be removed?

**Q10.15 [S] (Scenario)** A team proposes mandating CQRS, Mediator, Repository, and Unit of Work in every service. How would you challenge and scope the standard?

- **Q10.15.1:** What would you standardize, and what would you leave to team discretion?

**Q10.16 [S] (Scenario)** A shared internal framework hides DI, messaging, retries, and logging behind conventions. How would you balance consistency with debuggability?

- **Q10.16.1:** What would you expose, and what would you document?

**Q10.17 [L]** What is your pattern governance model?

**Q10.18 [A]** How do you prevent shared pattern libraries from coupling teams?

---

## 11. Enterprise, Messaging, Resilience & Architectural Patterns

### Enterprise Application Patterns

**Q11.1 [S]** What problem does Repository solve, and when does it add value versus hurt?

**Q11.2 [S]** What problem does Unit of Work solve, and does EF Core already implement it?

**Q11.3 [S]** What is the Specification pattern, and when would you use one?

**Q11.4 [S]** What is Identity Map, and what about Change Tracking?

**Q11.5 [S]** What is Data Mapper, and when would you use one over Active Record?

**Q11.6 [S]** When does an ORM already implement a pattern, and when should you stop abstracting over it?

**Q11.7 [L]** What is your rule for enterprise patterns in a codebase?

### Messaging Patterns

**Q11.8 [S]** What is the difference between Command and Event in a distributed system, and why does the distinction matter?

**Q11.9 [S]** What is Competing Consumers, and what are the trade-offs?

**Q11.10 [S]** What is an Idempotent Consumer, and how would you implement one?

**Q11.11 [S]** What is the Transactional Outbox pattern, and what problem does it solve?

**Q11.12 [S]** What is an Inbox pattern, and what about deduplication?

**Q11.13 [S]** What is a Process Manager or Saga, and when would you use one?

**Q11.14 [S]** What is the difference between orchestration and choreography, and when would you pick each?

**Q11.15 [S] (Scenario)** A workflow spans payment, inventory, and shipping services. Would you use orchestration, choreography, or a Saga?

- **Q11.15.1:** What about failure and compensation?

**Q11.16 [L]** How do you decide which messaging pattern fits a particular workflow?

### Resilience Patterns

**Q11.17 [S]** What problem does Retry solve, and what does it not solve?

**Q11.18 [S]** Why must retry behavior account for idempotency?

**Q11.19 [S]** What is Timeout, and where should it live?

**Q11.20 [S]** What is a Circuit Breaker, what are its states, and what is the half-open state for?

**Q11.21 [S]** What is Bulkhead, and when would you use one?

**Q11.22 [S]** What is Rate Limiting versus Throttling?

**Q11.23 [S]** What is Fallback, and what is graceful degradation?

**Q11.24 [S]** How do you compose these resilience patterns safely, and why does order matter?

**Q11.25 [S] (Scenario)** A resilience pipeline retries at several nested layers and creates a traffic storm during an outage.

- **Q11.25.1:** Where should each policy live?
- **Q11.25.2:** Why does nesting create the amplification problem?
- **Q11.25.3:** How would you prevent duplication across layers?

**Q11.26 [L]** What is your resilience standard for a service, and how do you enforce it?

### Architectural & Boundary Patterns

**Q11.27 [S]** What is the difference between a design pattern and an architectural pattern, and where does each live?

**Q11.28 [S]** What is Layered Architecture?

**Q11.29 [S]** What is Hexagonal or Ports and Adapters?

**Q11.30 [S]** What is Clean Architecture, and what is the dependency rule?

**Q11.31 [S]** What is a Modular Monolith?

**Q11.32 [S]** What is Event-Driven Architecture?

**Q11.33 [S]** What is CQRS, and when does separating read and write models add value?

**Q11.34 [S]** When would you avoid each of these architectural patterns?

**Q11.35 [L]** How do you decide which architectural pattern fits a system?

**Q11.36 [A]** How do you apply design patterns within architectural boundaries without coupling them?

**Q11.37 [S]** How would you use a Facade for a subsystem entry point?

**Q11.38 [S]** How would you use an Adapter or Anti-Corruption Layer for an external system?

**Q11.39 [S]** How would you use a Repository at a persistence boundary, and when would you skip it?

**Q11.40 [S]** What is an API Gateway, and what about a Backend for Frontend?

**Q11.41 [S] (Scenario)** A bounded context must integrate with a frequently changing vendor model. Which boundary and translation patterns would isolate the change?

- **Q11.41.1:** What would you test at the boundary?

**Q11.42 [L]** How do you choose boundary patterns for a system?

### Distributed Workflow Patterns

**Q11.43 [S]** What is synchronous orchestration, and what are the trade-offs?

**Q11.44 [S]** What is event choreography, and what are the trade-offs?

**Q11.45 [S]** What is a Saga, and what is compensation?

**Q11.46 [S]** What is Outbox, and what about idempotency?

**Q11.47 [S]** What are the consistency trade-offs between these distributed workflow patterns?

**Q11.48 [S] (Scenario)** An event-driven system loses traceability because behavior flows through many handlers. Which observability and ownership patterns would you add?

- **Q11.48.1:** How would you correlate events across handlers?
- **Q11.48.2:** What would you change about the design?

**Q11.49 [L]** How do you decide between orchestration and choreography for a workflow?

### Cross-Cutting Platform Patterns

**Q11.50 [S]** What is a middleware pipeline, and what patterns does it use?

**Q11.51 [S]** What is a decorator chain, and when would you prefer one over a middleware pipeline?

**Q11.52 [S]** What is policy-based authorization, and what pattern does it use?

**Q11.53 [S]** What are resilience handlers, and how are they composed?

**Q11.54 [S]** How do you establish central standards without introducing hidden global behavior?

**Q11.55 [L]** What belongs in a shared platform layer, and what does not?

### Evaluating Pattern Value

**Q11.56 [S]** How do you measure whether a pattern reduced the cost of change?

**Q11.57 [S]** How do you measure whether a pattern improved testability?

**Q11.58 [S]** How do you measure whether a pattern made collaboration clearer?

**Q11.59 [S]** How do you measure runtime and operational overhead introduced by a pattern?

**Q11.60 [S]** What evidence would you require before standardizing a pattern across a team or organization?

**Q11.61 [L]** How do you evaluate a pattern-rich design as a whole?

**Q11.62 [A]** How do you govern pattern adoption across an organization without suppressing justified local choices?

---

## 12. Code Reading & Review

For each snippet: state what pattern is present or missing, identify what is wrong or risky, and propose the fix.

**Q12.1 [S] (Code)** What pattern is missing here, and how would you refactor it?

```csharp
public decimal CalculateShipping(Order o, string country) {
    switch (country) {
        case "US": return 5m;
        case "CA": return 7m;
        case "UK": return 8m;
        // 40 more cases added over time
    }
}
```

- **Q12.1.1:** What signals tell you whether to introduce a pattern or leave the switch?

**Q12.2 [S] (Code)** What design problems does this method have, and which patterns would address them?

```csharp
public class OrderService {
    public void Process(Order o) {
        var conn = new SqlConnection(_connStr);
        conn.Open();
        var cmd = new SqlCommand("INSERT ...", conn);
        cmd.ExecuteNonQuery();
        var smtp = new SmtpClient("smtp.example.com");
        smtp.Send(new MailMessage(...));
        var gateway = new StripeClient(_key);
        gateway.Charge(o.Total);
    }
}
```

- **Q12.2.1:** Which dependencies would you invert, and how would you avoid wrapper-only interfaces?

**Q12.3 [S] (Code)** What pattern is at stake here, and how would you decide whether to refactor?

```csharp
public class PaymentProcessor {
    public void Process(Payment p) {
        if (p.Type == "CreditCard") ProcessCreditCard(p);
        else if (p.Type == "PayPal") ProcessPayPal(p);
        else if (p.Type == "ApplePay") ProcessApplePay(p);
        // 20 more, added monthly
    }
}
```

**Q12.4 [S] (Code)** What is the risk in this subscriber class?

```csharp
public class Publisher {
    public event EventHandler E;
}
public class Subscriber : IDisposable {
    public Subscriber(Publisher p) { p.E += Handle; }
    public void Handle(object s, EventArgs e) { }
    public void Dispose() { } // no unsubscribe
}
```

- **Q12.4.1:** What would you change in `Subscriber` to make unsubscription possible?
- **Q12.4.2:** What would you change in `Publisher` to make leaks less likely by construction?

**Q12.5 [S] (Code)** What pattern is missing here, and what is the caller forced to do without it?

```csharp
public class Logger {
    public void Log(string msg) { File.AppendAllText(_path, msg); }
}
public class CachedLogger {
    public void Log(string msg) { if (!_cache.Contains(msg)) _log.Log(msg); }
}
public class RetryingLogger {
    public void Log(string msg) { for (int i = 0; i < 3; i++) try { _log.Log(msg); return; } catch { } }
}
```

*(Three separate loggers; the caller picks one.)*

- **Q12.5.1:** How would you compose these concerns without inheritance?
- **Q12.5.2:** What order would you stack them, and why?

**Q12.6 [S] (Code)** What pattern violations and design problems does this interface have?

```csharp
public interface IRepository<T> {
    T Get(int id);
    void Add(T item);
    void Update(T item);
    void Delete(int id);
    IEnumerable<T> Find(Expression<Func<T, bool>> predicate);
    void Save();
    void BeginTransaction();
    void Commit();
    void Rollback();
}
```

- **Q12.6.1:** Which methods belong together, and which do not?

**Q12.7 [S] (Code)** What pattern is missing, and what invariants is this class failing to protect?

```csharp
public class StateMachine {
    public string State { get; set; }
    public void Transition(string action) {
        if (State == "Draft" && action == "Pay") State = "Paid";
        else if (State == "Paid" && action == "Ship") State = "Shipped";
        // ... 20 more transitions, no validation
    }
}
```

- **Q12.7.1:** How would you prevent invalid transitions structurally?

**Q12.8 [S] (Code)** What design problem does this Singleton introduce, and how would you refactor it?

```csharp
public class Config {
    private static Config _instance;
    public static Config Instance => _instance ??= new Config();
    private Config() { }
    public Dictionary<string, string> Values { get; } = new();
}
```

- **Q12.8.1:** What problems do callers face when they need to test code that depends on this?

**Q12.9 [S] (Code)** What pattern is being attempted here, and what failure mode is missing?

```csharp
public class Handler1 {
    public async Task Handle(Request r) {
        await _h2.Handle(r);
    }
}
public class Handler2 {
    public async Task Handle(Request r) {
        if (r.Skip) return; // no call to next
        await _h3.Handle(r);
    }
}
```

- **Q12.9.1:** How would you make silent short-circuiting visible and testable?

**Q12.10 [S] (Code)** What patterns are being conflated in this interface, and how would you split it?

```csharp
public interface IUserRepository {
    Task<User> GetAsync(int id);
    Task UpdateAsync(User u);
    Task<IReadOnlyList<User>> FindAsync(Expression<Func<User, bool>> p);
    Task SaveChangesAsync();
    Task BeginTransactionAsync();
    Task CommitAsync();
    Task RollbackAsync();
    Task LogAsync(string msg);
    Task AuthenticateAsync(string key);
    Task CacheAsync(User u);
}
```

- **Q12.10.1:** Which responsibilities belong to distinct abstractions?

**Q12.11 [S] (Code)** What pattern would enforce the invariant this class is missing?

```csharp
public class Order {
    public Guid Id { get; }
    public List<Line> Lines { get; } = new();
    public decimal Total { get; private set; }
    public void AddLine(Line l) { Lines.Add(l); Total += l.Price; }
}
```

*(Domain logic is complete, but callers must construct `Order` with a public parameterless constructor — no factory, no validation.)*

- **Q12.11.1:** Where would you put the validation so invalid orders cannot be constructed?

**Q12.12 [S] (Code)** What does this constructor tell you about the class, and what would you do about it?

```csharp
public class NotificationService {
    public NotificationService(
        ICustomerRepo r1, IOrderRepo r2, IEmailSvc e, ISmsSvc s,
        ILogger l, ICache c, IPaymentGateway p, IShippingSvc sh,
        ITaxCalc t, IInventorySvc i, INotifSvc n, IAuditSvc a,
        IMetricsSvc m, IConfig cfg) { }
}
```

- **Q12.12.1:** Would grouping parameters help, or does the class itself need new boundaries?

---

## 13. Scenario-Based Interviews

Long-form scenarios for a 20–40 minute interview conversation. Each opens with a realistic situation; follow-ups explore diagnosis, trade-offs, and prevention.

**Q13.1 [S] (Scenario)** A payment service contains a growing switch over provider names. New providers arrive monthly, and every addition risks breaking existing code.

*Short alternative (optional):* "Tell me how you've handled a growing conditional over external providers."

- **Q13.1.1:** Which pattern would you choose, and where would selection and construction live?
- **Q13.1.2:** What would you do about the existing tests?
- **Q13.1.3:** What signals tell you to change now versus later?
- **Q13.1.4:** How would you sequence the change without stopping delivery?

**Q13.2 [S] (Scenario)** Logging, metrics, caching, retries, and authorization are duplicated across several services.

- **Q13.2.1:** Which behaviors belong in decorators versus elsewhere?
- **Q13.2.2:** What order should they run in, and why does order matter?
- **Q13.2.3:** How would you test each decorator independently?
- **Q13.2.4:** How would you enforce the order once it is defined?

**Q13.3 [S] (Scenario)** A decorator retries a non-idempotent payment command and creates duplicate charges in production.

- **Q13.3.1:** Which contract was missing?
- **Q13.3.2:** How would you fix the ordering?
- **Q13.3.3:** How would you test for this class of bug going forward?

**Q13.4 [S] (Scenario)** An authorization decorator is registered inside a caching decorator, and cached data from one user is served to another.

- **Q13.4.1:** How would you reason about the correct order?
- **Q13.4.2:** How would you enforce it and prevent recurrence?

**Q13.5 [S] (Scenario)** A third-party shipping SDK exposes types and operations that do not match your domain, and the SDK changes its API frequently.

- **Q13.5.1:** How would an Adapter protect the application?
- **Q13.5.2:** What happens when the SDK changes?
- **Q13.5.3:** How would this relate to an Anti-Corruption Layer?
- **Q13.5.4:** What would you test at the boundary?

**Q13.6 [S] (Scenario)** A reflection-based Abstract Factory increases application startup time noticeably.

- **Q13.6.1:** When would compiled factories or source generation be justified?
- **Q13.6.2:** What would you measure before and after?
- **Q13.6.3:** What constraints does Native AOT add?

**Q13.7 [S] (Scenario)** An order behaves differently in Draft, Paid, Shipped, and Cancelled states, and the current implementation is an enum with a switch that has grown unwieldy.

- **Q13.7.1:** When is State better than an enum with a switch?
- **Q13.7.2:** How would you model transitions?
- **Q13.7.3:** Where does transition validation live, and how would you protect against concurrent transitions?
- **Q13.7.4:** How would you test the resulting state machine?

**Q13.8 [S] (Scenario)** Operations must be queued, retried, audited, and sometimes undone.

- **Q13.8.1:** How would Command support these requirements?
- **Q13.8.2:** What about idempotency and ordering?
- **Q13.8.3:** How would you handle a command that fails halfway through?

**Q13.9 [S] (Scenario)** A chain handler forgets to invoke the next handler, and requests disappear without any error being logged.

- **Q13.9.1:** How would you improve pipeline diagnostics?
- **Q13.9.2:** What tests would catch this class of bug?
- **Q13.9.3:** How would you prevent it structurally?

**Q13.10 [S] (Scenario)** Event subscribers are never garbage-collected because a long-lived publisher retains them. Memory grows to several gigabytes over a few days.

- **Q13.10.1:** How would you diagnose it in production?
- **Q13.10.2:** How would you fix it if you can change the publisher?
- **Q13.10.3:** How would you design so it cannot happen by construction?
- **Q13.10.4:** What if you cannot change the publisher?

**Q13.11 [S] (Scenario)** One Observer handler throws and prevents later handlers from running. In a separate incident, an `async void` handler throws and nothing is logged.

- **Q13.11.1:** How should failure isolation and execution order be defined?
- **Q13.11.2:** What is the recovery model for `async void` handlers?
- **Q13.11.3:** How would you test both scenarios?

**Q13.12 [S] (Scenario)** An Observer publishes to thousands of slow subscribers synchronously, and request latency degrades under load.

- **Q13.12.1:** How would you redesign fan-out, backpressure, and failure isolation?
- **Q13.12.2:** When would you use a message broker instead?

**Q13.13 [S] (Scenario)** A request passes through dozens of decorators and mediator behaviors, and profiling shows pipeline overhead is now meaningful.

- **Q13.13.1:** How would you measure whether the pipeline is a bottleneck?
- **Q13.13.2:** What alternatives exist?
- **Q13.13.3:** How would you know when the abstraction cost is no longer justified?

**Q13.14 [S] (Scenario)** A command object is allocated for every item in a high-throughput stream, and GC pressure is significant.

- **Q13.14.1:** Would delegates, structs, batching, or pooling improve the design?
- **Q13.14.2:** What would you measure before and after?

**Q13.15 [S] (Scenario)** A resilience pipeline retries at several nested layers, and during a downstream outage the traffic storm makes recovery worse.

- **Q13.15.1:** Where should each policy live?
- **Q13.15.2:** Why does nesting create the amplification problem?
- **Q13.15.3:** How would you prevent duplication across layers?

**Q13.16 [S] (Scenario)** An event-driven system loses traceability because behavior flows through many handlers, and no one can answer "what happened to order 12345?"

- **Q13.16.1:** Which observability and ownership patterns would you add?
- **Q13.16.2:** How would you correlate events across handlers?
- **Q13.16.3:** What would you change about the design itself?

**Q13.17 [S] (Scenario)** A bounded context must integrate with a frequently changing vendor model.

- **Q13.17.1:** Which boundary and translation patterns would isolate the change?
- **Q13.17.2:** What would you test at the boundary?
- **Q13.17.3:** How would you handle a vendor-driven change without redeploying the whole system?

**Q13.18 [S] (Scenario)** A team proposes mandating CQRS, Mediator, Repository, and Unit of Work in every service.

- **Q13.18.1:** How would you challenge the proposal without being seen as anti-patterns?
- **Q13.18.2:** What would you standardize, and what would you leave to team discretion?
- **Q13.18.3:** How would you measure whether the mandate actually improved the codebase?

**Q13.19 [S] (Scenario)** A shared internal framework hides DI, messaging, retries, and logging behind conventions. Developers cannot easily see what happens at runtime, and debugging incidents is slow.

- **Q13.19.1:** How would you balance consistency with debuggability?
- **Q13.19.2:** What would you expose, and what would you document?
- **Q13.19.3:** What would you change in the framework's design?

**Q13.20 [S] (Scenario)** A pattern-rich codebase requires navigating thirty types for one use case, and new developers take weeks to understand any workflow.

- **Q13.20.1:** How would you identify abstractions that no longer pay for themselves?
- **Q13.20.2:** What would you consolidate, and what would you keep?
- **Q13.20.3:** How would you avoid over-correcting into an under-engineered design?

**Q13.21 [S] (Scenario)** A legacy system has no tests and a heavy use of conditionals where patterns would fit. The team wants to refactor but cannot pause feature work.

- **Q13.21.1:** How would you sequence a refactor toward patterns safely?
- **Q13.21.2:** What tests do you need first?
- **Q13.21.3:** What would you refactor first, and what would you leave alone?

**Q13.22 [L] (Scenario)** A large organization wants to standardize on a small set of patterns across many teams and services.

- **Q13.22.1:** How would you decide which patterns to standardize?
- **Q13.22.2:** How would you roll out the standard without suppressing justified local choices?
- **Q13.22.3:** How would you measure whether the standard is helping?
- **Q13.22.4:** How would you retire a pattern from the standard once it stops earning its place?

---

*End of question bank.*