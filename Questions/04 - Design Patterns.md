# Design Patterns — Interview Question Bank

**Purpose:** A curated, interview-ready question bank covering design patterns, pattern selection, and the practical reasoning required to apply, combine, and remove patterns in real codebases. Questions are organized by topic and progress from fundamentals to architect-level reasoning. Each main question is independently understandable, with focused discussion bullets and realistic scenarios where they add interview value. This bank focuses on design patterns and their application; SOLID principles, OOP design, and architectural governance have separate banks.

**How to use:** Levels indicate the depth of reasoning expected — [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Scenario questions separate the situation from the task. Code-review questions include a snippet to analyze. Follow-up discussion points are bullets unless a distinct question warrants its own heading.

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

### Q1.1 [J] — Defining Design Patterns

**Question:** What is a design pattern, and how does it differ from an algorithm, a library, a framework, and an architectural pattern?

- What does a pattern describe, and what does it leave to the implementation?

### Q1.2 [J] — Team Benefits

**Question:** What benefits can design patterns provide to a team beyond the immediate code structure?

### Q1.3 [M] — Pattern Categories

**Question:** How do creational, structural, and behavioral patterns differ? Give an example of each and explain the problem it addresses.

### Q1.4 [M] — Patterns and Design Principles

**Question:** How do design patterns relate to principles such as SOLID, and why does a pattern not automatically make a design good?

### Q1.5 [M] — Pattern Costs

**Question:** What costs can a pattern introduce in exchange for flexibility or reuse?

- Consider extra types, indirection, allocations, debugging complexity, and the cost of learning the abstraction.

### Q1.6 [M] — Deciding Whether a Pattern Is Needed

**Question:** How do you decide whether a problem needs a pattern, a small refactoring, or no change at all?

- What evidence would you look for before introducing one?
- What signals suggest that the abstraction is premature or over-engineered?

### Q1.7 [S] — Choosing Between Patterns

**Question:** When several patterns could address the same problem, what criteria guide your choice?

### Q1.8 [S] — When Patterns Become Anti-Patterns

**Question:** When can a pattern become an anti-pattern even if its original implementation was reasonable?

### Q1.9 [L] — Team Vocabulary Without Dogma

**Question:** How do you build a shared team vocabulary around patterns without turning it into dogma?

### Q1.10 [A] — Organization-Wide Pattern Governance

**Question:** How would you govern pattern adoption across multiple teams while allowing justified local variation?

---

## 2. Creational Patterns

**Factory Method and Simple Factory**

### Q2.1 [J] — Factory Purpose and Construction Boundaries

**Question:** What problem does a factory solve, and what construction details should it hide from its callers?

### Q2.2 [M] — Simple Factory vs. Factory Method

**Question:** What is commonly called a Simple Factory, and how does it differ from the GoF Factory Method pattern?

- When is a selection method sufficient, and when does subclass-controlled creation justify Factory Method?

### Q2.3 [M] — When to Avoid a Factory

**Question:** When is a factory unnecessary, and what complexity can an unneeded factory create?

### Q2.4 [S] — Factory vs. Dependency Injection

**Question:** How does a factory differ from dependency injection, and when would you use both?

### Q2.5 [S] — Provider Selection

**Scenario:** A payment service selects a provider using a growing switch, and new providers are added frequently.

**Question:** How would you design selection and construction without making every change ripple through the application?

- Where should provider selection live, and what should remain the responsibility of DI?
- How would you test provider selection separately from each provider implementation?
- What signals would justify the refactor now rather than later?

### Q2.6 [S] — Safe Reflection-Based Construction

**Scenario:** A factory instantiates arbitrary type names from configuration using reflection.

**Question:** How would you constrain the design and protect it from malformed or untrusted configuration?

- What allow-listing, validation, and error handling would you add?
- What concerns arise with trimming and Native AOT?

### Q2.7 [S] — Factory Product Lifetime and Ownership

**Question:** How should a factory handle products with different lifetime or disposal requirements?

### Q2.8 [L] — Direct Construction vs. Factory

**Question:** What decision rule do you use for direct construction versus a factory abstraction?

**Abstract Factory**

### Q2.9 [M] — Abstract Factory vs. Factory Method

**Question:** What problem does Abstract Factory solve, and how does it differ from Factory Method?

### Q2.10 [M] — Consistent Product Families

**Question:** What is a product family, and when is it important to create related products consistently?

### Q2.11 [S] — Consistent Backend Product Families

**Scenario:** Several backend implementations require compatible repository, transaction, and cache components.

**Question:** How would you prevent components from different backends being mixed accidentally?

- What is the cost of adding a new product type to the family?
- Would DI registrations, keyed services, or an explicit Abstract Factory be the clearest choice here, and why?

### Q2.12 [S] — Compiled and Generated Factory Creation

**Question:** When does a reflection-based Abstract Factory become worth replacing with explicit, compiled, or source-generated creation?

- Which measurements would justify the extra implementation complexity?

**Builder**

### Q2.13 [M] — Builder — Purpose and Use

**Question:** What problem does Builder solve, and which object-construction problems do not need one?

### Q2.14 [M] — Builder vs. Constructors and Initializers

**Question:** How would you choose between a Builder, a constructor with optional parameters, an object initializer, and a named factory method?

### Q2.15 [S] — Builder Validation and Required Fields

**Scenario:** A report configuration has many optional settings, but some combinations are invalid.

**Question:** How would you decide where validation and construction should occur?

- Which invariants must hold when the final object is returned?
- What should happen when required data is missing at `Build()`?

### Q2.16 [S] — Fluent vs. Non-Fluent Builders

**Question:** What are the trade-offs of a fluent Builder compared with a non-fluent Builder?

### Q2.17 [S] — Nested Builder Complexity

**Question:** When do nested builders improve clarity, and when do they make construction harder to follow?

### Q2.18 [S] — Builder Thread Safety

**Question:** Should a Builder be thread-safe? How does the answer change if it is mutable, reusable, or shared?

### Q2.19 [S] — Preventing Invalid Intermediate States

**Question:** How can a Builder expose invalid intermediate states, and how could you make invalid construction harder or impossible?

**Singleton**

### Q2.20 [M] — Singleton Guarantees and Limits

**Question:** What does the Singleton pattern guarantee, and what does it not guarantee about the object's state or behavior?

### Q2.21 [M] — Singleton Coupling and Testability

**Question:** Why can Singleton make tests, parallel execution, and application evolution harder?

### Q2.22 [S] — Singleton Class vs. DI Lifetime

**Question:** What is the difference between a Singleton pattern implemented by a class and a singleton lifetime managed by a DI container?

- In a typical .NET application, what are the benefits of letting the container own construction and disposal?

### Q2.23 [S] — Thread-Safe Singleton Implementations

**Question:** What are thread-safe Singleton implementation options in C#, and when is `Lazy<T>` useful?

### Q2.24 [S] — Singleton Cache Thread Safety

**Scenario:** A shared cache is registered as a singleton and corrupts its state under load.

**Question:** How would you separate lifetime, thread safety, and cache-consistency concerns while diagnosing the bug?

- Which load tests and state-level metrics would help verify the fix?

### Q2.25 [S] — Testing Singleton Dependencies

**Question:** How would you test code that depends on a Singleton, and what design change usually makes those tests easier?

### Q2.26 [L] — Shared Instance vs. Global Access

**Question:** When is a single shared instance appropriate, and when is global access to that instance unjustified?

**Prototype**

### Q2.27 [M] — Prototype and Cloning

**Question:** What problem does Prototype solve, and when is cloning preferable to constructing a new object from scratch?

### Q2.28 [S] — Shallow vs. Deep Copying

**Question:** What is the difference between shallow and deep copying, especially when objects contain mutable reference-type members?

### Q2.29 [S] — Cloning Approaches in C#

**Question:** What are the trade-offs among explicit copy constructors, domain-specific clone methods, serialization-based copying, and other cloning approaches in C#?

### Q2.30 [S] — Record Copying and Prototype

**Question:** When does a record `with` expression resemble Prototype, and what copying semantics should callers not assume?

- Why can `ICloneable` be ambiguous for API consumers?

---

## 3. Structural Patterns

**Adapter**

### Q3.1 [J] — Adapter — Purpose and Use

**Question:** What problem does Adapter solve, and what should it translate or hide from callers?

### Q3.2 [M] — Adapter vs. Facade

**Question:** How does Adapter differ from Facade?

### Q3.3 [S] — Adapting a Third-Party SDK

**Scenario:** A third-party shipping SDK has types, error codes, and operations that do not match the application's domain.

**Question:** How would you isolate the SDK behind an Adapter?

- What would you test at the boundary?
- How would the design contain a breaking SDK change?
- When is a more substantial Anti-Corruption Layer warranted?

### Q3.4 [S] — Adapter Chain Complexity

**Question:** When do multiple adapters form a useful boundary, and when does an adapter chain become needless indirection?

**Decorator**

### Q3.5 [J] — Decorator vs. Inheritance

**Question:** What problem does Decorator solve, and how does it add behavior without relying on inheritance?

### Q3.6 [M] — Decorator vs. Proxy

**Question:** How does Decorator differ in intent from Proxy?

### Q3.7 [S] — Composing Cross-Cutting Concerns

**Scenario:** Logging, metrics, caching, retries, and authorization are repeated around several services.

**Question:** Which concerns suit decorators, where might they belong elsewhere, and how would you define their order?

- How would you test each decorator independently and verify the composed chain?
- How could the application enforce important ordering constraints?

### Q3.8 [S] — Retrying Non-Idempotent Commands

**Scenario:** A retry decorator repeats a non-idempotent payment command, leading to duplicate charges.

**Question:** How would you redesign the retry contract and verify the fix?

### Q3.9 [S] — Authorization and Cache Isolation

**Scenario:** A cache can return data before an authorization check has run, causing one user's data to be served to another.

**Question:** How would you redesign the boundary and cache key/invalidation rules?

### Q3.10 [S] — Preserving Decorated Contracts

**Question:** What does a decorator need to preserve about cancellation, exceptions, return values, timing, and disposal behavior of the wrapped component?

### Q3.11 [S] — Middleware, Handlers and Stream Wrappers

**Question:** In what sense are ASP.NET Core middleware, `DelegatingHandler`, and stream wrappers decorator-like, and where do their composition models differ?

### Q3.12 [L] — Decorator vs. Other Cross-Cutting Mechanisms

**Question:** What is your decision rule for implementing a cross-cutting concern as a decorator rather than middleware, an explicit application service, or platform configuration?

**Facade**

### Q3.13 [M] — Facade — Purpose and Use

**Question:** What problem does Facade solve, and what should it not try to hide?

### Q3.14 [S] — Facade for Multi-Step Workflows

**Scenario:** A workflow requires calling six subsystem classes in a particular order.

**Question:** How would you decide whether a Facade is useful, and which workflow rules should it own?

### Q3.15 [S] — Facade vs. Mediator

**Question:** How does Facade differ from Mediator?

### Q3.16 [S] — Detecting a God Facade

**Question:** What signs indicate that a Facade has become a god object?

**Proxy**

### Q3.17 [M] — Proxy — Purpose and Use

**Question:** What problem does Proxy solve, and which kinds of indirection can it provide?

### Q3.18 [S] — Remote Proxy Failure Semantics

**Scenario:** A Proxy makes a remote service look like a local object, so callers forget timeouts and cancellation.

**Question:** How would you make latency and failure visible in the API contract?

### Q3.19 [S] — Proxy Transparency and Hidden Semantics

**Question:** Which concerns can a Proxy safely abstract, and which hidden semantics can mislead callers?

### Q3.20 [S] — Lazy Proxy vs. Remote Proxy

**Question:** How does a lazy-loading or virtual proxy differ from a remote proxy, and what costs can each hide?

### Q3.21 [S] — Proxy, DI and Interception

**Question:** How do DI containers and interception frameworks affect proxy creation, debugging, and runtime behavior?

**Composite**

### Q3.22 [M] — Composite — Selection and Trade-offs

**Question:** What problem does Composite solve, and when is uniform treatment of individual objects and groups useful?

### Q3.23 [S] — Composite Tree Invariants

**Scenario:** A document tree contains files and folders that clients must traverse uniformly.

**Question:** What invariants should the structure preserve, and which operations belong on the shared interface?

### Q3.24 [S] — Iterative Traversal of Deep Trees

**Question:** How would you traverse a very deep Composite tree without risking call-stack exhaustion?

- When would an explicit stack or a lazy Iterator be appropriate?

### Q3.25 [S] — Composite API Trade-offs

**Question:** When can Composite make an API ambiguous or force leaf nodes to implement meaningless operations?

### Q3.26 [S] — Testing Composite Invariants

**Question:** How would you test tree invariants, cycles, malformed structures, and traversal order?

**Bridge**

### Q3.27 [M] — Bridge vs. Adapter

**Question:** What problem does Bridge solve, and how does it differ from Adapter?

### Q3.28 [S] — Bridge vs. Inheritance

**Question:** When would Bridge be preferable to a growing inheritance hierarchy? Give a concrete example.

### Q3.29 [S] — Bridge vs. Strategy

**Question:** How does Bridge relate to Strategy, and what different kinds of variation do they address?

### Q3.30 [S] — Avoiding Bridge Over-Engineering

**Question:** What signals suggest Bridge is adding more abstractions than the problem warrants?

**Flyweight**

### Q3.31 [M] — Flyweight and State Sharing

**Question:** What problem does Flyweight solve, and what is the distinction between intrinsic and extrinsic state?

### Q3.32 [S] — Flyweight and Memory Profiling

**Question:** What would make Flyweight useful in a memory-intensive C# application, and how would you prove it is worthwhile?

### Q3.33 [S] — String Interning and Flyweight Risks

**Question:** In what limited sense is string interning Flyweight-like, and what risks make indiscriminate interning inappropriate?

---

## 4. Behavioral Patterns

**Strategy**

### Q4.1 [J] — Strategy Purpose and Use

**Question:** What problem does Strategy solve, and what kinds of conditionals or behavior variation can it replace?

### Q4.2 [M] — When to Keep a Conditional

**Question:** When should a conditional remain instead of being replaced with Strategy?

### Q4.3 [S] — Strategy vs. Conditional Logic

**Scenario:** A tax calculation has three stable cases, and no new cases are expected.

**Question:** Would you introduce Strategy or keep a simple conditional? What evidence could change your decision?

### Q4.4 [S] — Strategy Interface vs. Delegate

**Question:** How do you choose among an interface, a delegate, a static method, and a class for a strategy with one operation?

### Q4.5 [S] — Strategy vs. State

**Question:** How does Strategy differ from State, and what maintenance problems result from confusing the two?

### Q4.6 [S] — Strategy vs. Template Method

**Question:** How does Strategy differ from Template Method, and when would you replace one with the other?

### Q4.7 [S] — Testing Strategies and Selection

**Question:** How would you test strategy implementations separately from the mechanism that selects a strategy?

**State**

### Q4.8 [M] — State Purpose and Use

**Question:** What problem does State solve, and when might an enum plus a switch be simpler and clearer?

### Q4.9 [S] — Order State Modeling

**Scenario:** An order behaves differently in Draft, Paid, Shipped, and Cancelled states, and the switch implementation is becoming hard to maintain.

**Question:** How would you model legal transitions and state-specific behavior?

- Where should transition rules and business validation live?
- How would you protect transitions against concurrent updates?

### Q4.10 [S] — State-Machine Testing

**Question:** What would you test in a state machine with many allowed and disallowed transitions?

### Q4.11 [S] — Persisting State Across Restarts

**Question:** How would you persist state-machine state across process restarts, and what changes when multiple instances can process the same entity?

### Q4.12 [S] — Type-State vs. Runtime State Machines

**Question:** Can a state machine encode every legal transition at compile time in C#? What trade-offs arise between type-state designs and runtime state machines?

**Command**

### Q4.13 [M] — Command Purpose and Use

**Question:** What problem does Command solve, and what does representing an operation as an object enable?

### Q4.14 [S] — Command for Auditable Operations

**Scenario:** Operations must be queued, audited, retried, and sometimes undone.

**Question:** How could Command help, and which requirements need additional mechanisms?

- How would you define idempotency and ordering?
- How would you handle work that fails after partially changing state?

### Q4.15 [S] — Command vs. Event

**Question:** What is the difference between Command and Event, and why does the distinction matter in distributed systems?

### Q4.16 [S] — Command Object vs. Delegate

**Question:** When is a delegate sufficient instead of a Command object, and what capabilities might the object representation add?

### Q4.17 [S] — Command Schema Evolution

**Question:** How should command schemas evolve when commands are persisted, queued, or exchanged across service boundaries?

**Chain of Responsibility**

### Q4.18 [M] — Chain of Responsibility Purpose and Use

**Question:** What problem does Chain of Responsibility solve, and how does it decide whether processing continues?

### Q4.19 [S] — Validation Pipeline Semantics

**Scenario:** Validation handlers must run in order and may stop processing.

**Question:** How would you model success, validation failures, unexpected exceptions, and partial validation results?

### Q4.20 [S] — Chain Short-Circuiting and Diagnostics

**Scenario:** A handler forgets to invoke the next handler, and requests disappear silently.

**Question:** How would you make the behavior observable, testable, and harder to implement incorrectly?

### Q4.21 [S] — ASP.NET Core Middleware and Chains

**Question:** How is ASP.NET Core middleware a Chain of Responsibility, and how does middleware differ from a simple list of handlers?

### Q4.22 [S] — Chain of Responsibility vs. Decorator

**Question:** How does Chain of Responsibility differ from Decorator when every component wraps the next one?

### Q4.23 [S] — Chain Exceptions and Short-Circuiting

**Question:** How should a chain handle exceptions and short-circuiting without obscuring expected behavior?

**Template Method**

### Q4.24 [M] — Template Method Purpose and Inheritance

**Question:** What problem does Template Method solve, and why does it rely on inheritance?

### Q4.25 [S] — Template Method vs. Composition

**Scenario:** A base class defines an algorithm with overridable steps, but changes to the base repeatedly break subclasses.

**Question:** How would you decide whether to retain Template Method or move variation into composed strategies?

### Q4.26 [S] — Protecting Template Method Invariants

**Question:** How can a subclass violate assumptions made by a Template Method, and how can the design protect its invariants?

- What can `sealed` protect, and what does it not solve by itself?

**Mediator**

### Q4.27 [M] — Mediator Purpose and Coupling

**Question:** What problem does Mediator solve, and how does it reduce direct coupling between participants?

### Q4.28 [S] — Mediator Complexity and Direct Calls

**Scenario:** Many components communicate through one Mediator, and behavior is now difficult to trace.

**Question:** How would you decide which interactions should remain mediated and which should become direct?

### Q4.29 [S] — Mediator vs. Facade

**Question:** How does Mediator differ from Facade, and how can either turn into a god object?

### Q4.30 [S] — Testing Mediator Participants

**Question:** How would you test a Mediator with many participants without coupling tests to irrelevant implementation details?

**Observer and Publish-Subscribe**

### Q4.31 [J] — C# Events and Observer

**Question:** What problem does Observer solve, and how do C# events support this pattern?

### Q4.32 [M] — Observer vs. Brokered Publish-Subscribe

**Question:** How does in-process Observer differ from publish-subscribe through a broker?

### Q4.33 [S] — Diagnosing Event Subscription Leaks

**Scenario:** A long-lived publisher retains short-lived subscribers, causing a memory leak.

**Question:** How would you diagnose the reference path and redesign subscription lifetime?

- What would you look for in a memory dump?
- When are weak-event mechanisms or weak references useful, and what do they fail to solve?
- What if the publisher is third-party code that cannot be changed?

### Q4.34 [S] — Observer Failure Isolation

**Scenario:** One event handler throws and prevents later handlers from running.

**Question:** How should the system define execution order, failure isolation, and reporting?

- Why are `async void` event handlers especially difficult to supervise?

### Q4.35 [S] — Observer Fan-Out and Backpressure

**Scenario:** Thousands of slow subscribers run synchronously and degrade request latency.

**Question:** How would you redesign fan-out, backpressure, and failure isolation?

### Q4.36 [S] — Observer Reentrancy

**Question:** What is observer reentrancy, and how can reentrant callbacks corrupt state or cause unexpected recursion?

### Q4.37 [S] — Subscription Lifetime in DI

**Question:** How should subscription lifetime interact with DI scopes and transient subscribers?

### Q4.38 [L] — Events vs. IObservable<T> vs. Channel<T>

**Question:** When would you choose C# events, `IObservable<T>`, `Channel<T>`, or a message broker?

**Iterator**

### Q4.39 [M] — Iterator and Enumeration Interfaces

**Question:** What problem does Iterator solve, and how do `IEnumerable<T>` and `IEnumerator<T>` divide responsibilities?

### Q4.40 [S] — The State Machine Behind yield return

**Question:** How does `yield return` implement an iterator state machine, and what implications follow for deferred execution and exceptions?

### Q4.41 [S] — Lazy Enumeration Pitfalls

**Question:** What performance and correctness problems can arise from lazy enumeration, repeated enumeration, or enumerating a changing collection?

### Q4.42 [S] — Lazy Tree Traversal

**Question:** How would you expose lazy traversal over a tree while controlling resource lifetime and traversal order?

**Visitor**

### Q4.43 [S] — Visitor and Type/Operation Changes

**Question:** What problem does Visitor solve, and what trade-off does it make when adding new operations versus adding new element types?

### Q4.44 [S] — Double Dispatch in C#

**Question:** How does double dispatch work in a conventional C# Visitor implementation?

### Q4.45 [S] — Pattern Matching vs. Visitor

**Question:** When would pattern matching or a switch expression be simpler than Visitor, and when would it become harder to maintain?

### Q4.46 [S] — When Visitor Is Over-Engineering

**Question:** When is Visitor over-engineering, and what alternatives would you consider?

### Q4.47 [L] — Choosing Between Visitor and Pattern Matching

**Question:** How do expected changes to the type hierarchy, operations, and plugin model influence the choice between Visitor and pattern matching?

**Memento**

### Q4.48 [M] — Memento Purpose and Use

**Question:** What problem does Memento solve, and how does it support snapshots or undo?

### Q4.49 [S] — Encapsulating Memento State

**Question:** How can Memento preserve encapsulation without exposing an object's internal mutable state?

### Q4.50 [S] — Memento vs. Command-Based Undo

**Question:** How does Memento differ from Command-based undo, and when might combining the two make sense?

### Q4.51 [S] — Bounding Snapshot Memory

**Question:** How would you bound snapshot memory use and handle snapshots containing large or mutable object graphs?

---

## 5. Pattern Comparisons & Selection

### Q5.1 [M] — Strategy vs. State

**Question:** Strategy versus State: what distinguishes replaceable behavior from behavior driven by an object's current state?

### Q5.2 [M] — Decorator vs. Proxy

**Question:** Decorator versus Proxy: how do intent, lifecycle, and caller expectations influence the choice?

### Q5.3 [M] — Adapter vs. Facade

**Question:** Adapter versus Facade: are you translating an incompatible interface or simplifying a subsystem?

### Q5.4 [M] — Template Method vs. Strategy

**Question:** Template Method versus Strategy: how do inheritance and composition affect flexibility and testability?

### Q5.5 [M] — Factory Method vs. Abstract Factory

**Question:** Factory Method versus Abstract Factory: are you selecting one product or creating a compatible family?

### Q5.6 [M] — Builder vs. Factory

**Question:** Builder versus Factory: are you assembling a complex configuration or choosing which product to create?

### Q5.7 [M] — Observer vs. Publish-Subscribe

**Question:** Observer versus publish-subscribe: what changes when communication is asynchronous, brokered, or cross-process?

### Q5.8 [M] — Dependency Injection vs. Service Locator

**Question:** Dependency Injection versus Service Locator: why does making dependencies explicit usually improve comprehension and testing?

### Q5.9 [S] — Chain of Responsibility vs. Decorator

**Question:** Chain of Responsibility versus Decorator: what changes when a stage may decline or stop processing rather than always delegating?

### Q5.10 [S] — Command vs. Event

**Question:** Command versus Event: how do intent, ownership, and expected response differ?

### Q5.11 [S] — Repository vs. DAO

**Question:** Repository versus DAO: what abstractions do they represent, and why do real implementations often overlap?

### Q5.12 [S] — Mediator vs. Facade vs. Adapter

**Question:** Mediator versus Facade versus Adapter: how do you distinguish coordination, simplification, and interface translation?

### Q5.13 [S] — Criteria for Pattern Selection

**Question:** How do volatility, runtime versus compile-time choice, extension needs, operational constraints, and team comprehension influence pattern selection?

### Q5.14 [L] — When Pattern Comparison Is the Wrong Frame

**Question:** When is choosing among patterns the wrong framing because the underlying problem needs a simpler API, better domain model, or different architecture?

---

## 6. C# / .NET Implementation Decisions

### Q6.1 [M] — Interfaces, Delegates and Abstract Classes

**Question:** How do interfaces, abstract classes, delegates, and function types shape the implementation of patterns in C#?

### Q6.2 [M] — DI for Strategy, Decorator and Factory

**Question:** How can the .NET DI container support Strategy, Decorator, and Factory, and what design work does DI not do for you?

### Q6.3 [S] — Service Locator Trade-offs

**Question:** Why is Service Locator usually discouraged, and are there narrow cases where runtime resolution is justified?

### Q6.4 [S] — Open Generic Decorators in .NET DI

**Question:** How can open-generic registrations support generic handlers or decorators in .NET DI, and what limitations should you verify for the container or third-party library in use?

### Q6.5 [S] — Handler Discovery, Selection and Decoration

**Scenario:** Several `IHandler<T>` implementations must be registered, selected, and decorated.

**Question:** How would you compose them without hiding dependencies behind a Service Locator?

- How would you define and test ordering?
- When would keyed services or an explicit resolver be appropriate?

### Q6.6 [S] — Middleware Activation and Scoped Dependencies

**Scenario:** ASP.NET Core middleware needs scoped dependencies.

**Question:** How do conventional middleware and `IMiddleware` differ in activation and lifetime behavior?

### Q6.7 [S] — Records for Commands and Events

**Question:** How can records model commands, events, or value-like messages, and what risks remain if their members reference mutable objects?

### Q6.8 [S] — Pattern Matching vs. Polymorphism

**Question:** When is pattern matching preferable to polymorphism in C#, and what kinds of future changes make either choice expensive?

### Q6.9 [S] — Reflection, Trimming and Native AOT

**Question:** How do trimming and Native AOT affect reflection-based factories and dynamic proxies, and what alternatives could preserve predictable deployment behavior?

### Q6.10 [S] — Testing a Composed Pipeline

**Question:** How would you test a decorator or handler pipeline at the unit, composition, and integration levels without asserting irrelevant implementation details?

### Q6.11 [S] — Async and Cancellation Contracts

**Question:** What async and cancellation contracts must decorators and handlers preserve, including token forwarding and exception behavior?

### Q6.12 [S] — Disposal Ownership in Decorator Chains

**Question:** How should disposal responsibility be defined across a decorated chain, and why should wrappers generally avoid disposing dependencies they do not own?

---

## 7. Async, Concurrency, Lifecycle & Ownership

### Q7.1 [S] — Asynchronous Strategy and Command

**Question:** How would you design an asynchronous Strategy or Command, and how should cancellation and failure be represented?

### Q7.2 [S] — Bounded Command Processing

**Question:** How would you bound queued command processing, and what should happen when the queue is full or consumers fall behind?

### Q7.3 [S] — Thread-Safe Observer Delivery

**Question:** How can shared Observer state be made thread-safe, and what are the trade-offs of sequential, concurrent, and queued handler execution?

### Q7.4 [S] — Locks Across Awaited Work

**Question:** What risks arise from holding locks while awaiting work, and how can you coordinate asynchronous state changes safely?

### Q7.5 [S] — Async Initialization Without Singleton

**Question:** What are alternatives to an async-initializing Singleton, and how would you choose among eager startup initialization, `Lazy<T>`, `Lazy<Task<T>>`, and an explicit initialization service?

### Q7.6 [S] — Asynchronous Decorator Composition

**Question:** How would you compose asynchronous decorators without changing cancellation, exception, or result semantics?

### Q7.7 [S] — Factory Resource Ownership

**Question:** How should factory-created resources be owned, disposed, and documented when callers may or may not own the returned object?

### Q7.8 [S] — Shared vs. Per-Operation Instances

**Question:** When would you share an instance versus create one per operation, and which requirements determine the lifetime?

### Q7.9 [S] — Object Pooling and Reset Requirements

**Question:** What are the risks of object pooling, and how must pooled objects be reset before reuse?

### Q7.10 [S] — Background Work and Scoped Lifetimes

**Scenario:** A background task retains a scoped service after the request scope has ended.

**Question:** How would you diagnose the failure and redesign task ownership?

- When should work move to a hosted service or durable queue?
- How should cancellation and shutdown be handled?

### Q7.11 [S] — Proxy and Decorator Disposal

**Question:** How should disposal work through a Proxy or Decorator, and what changes if the wrapper owns the inner object versus merely receiving it from DI?

### Q7.12 [L] — Explicit Lifetime and Ownership Rules

**Question:** What rules do you use to make lifetime, concurrency, and ownership explicit in pattern-based designs?

---

## 8. Correctness, Security & Performance

**Correctness and Contracts**

### Q8.1 [S] — Decorator Contract Preservation

**Question:** How can a Decorator change the observable contract of the service it wraps, even if its method signatures are unchanged?

### Q8.2 [S] — Proxy Latency and Failure Semantics

**Question:** How can a Proxy conceal important latency or failure semantics, and how should its API expose them?

### Q8.3 [S] — Factory and Builder Domain Invariants

**Question:** How can a factory or Builder create an object that violates domain invariants, and where should those invariants be enforced?

### Q8.4 [S] — Valid and Concurrent State Transitions

**Question:** What guarantees should a State machine provide for invalid and concurrent transitions?

### Q8.5 [S] — Preventing Dropped Work in a Chain

**Question:** How can a chain silently drop work, and what contracts, telemetry, and tests reduce that risk?

### Q8.6 [S] — Contract Tests for Patterned Designs

**Question:** What contract tests are most valuable for a pattern implementation, and how do they differ from tests that merely mirror its structure?

**Security**

### Q8.7 [S] — Authorization Decorators

**Question:** How can a Decorator enforce authorization, and why must authorization still be applied at a trusted server-side boundary?

### Q8.8 [S] — Command and Boundary Validation

**Question:** What validation belongs at an untrusted command or external integration boundary, and what validation must still be enforced by the domain model?

### Q8.9 [S] — Safe Reflection-Based Type Activation

**Question:** What are the risks of activating configured type names through reflection, and how would you constrain allowed types and inputs?

### Q8.10 [S] — Sensitive Command and Event Payloads

**Question:** How should sensitive information be handled in Command objects, event payloads, logs, retries, and persisted messages?

### Q8.11 [S] — Cache Isolation for Security-Sensitive Data

**Scenario:** A Proxy or Decorator cache returns security-sensitive data that may belong to another user or tenant.

**Question:** How would you verify authorization, partition the cache, and test isolation?

### Q8.12 [L] — Security Standards for Patterned Designs

**Question:** Which security rules would you encode in design guidance or automated checks for patterns used across your codebase?

**Performance**

### Q8.13 [S] — Runtime Costs of Patterns

**Question:** Which runtime costs can patterns introduce, and how would you distinguish measurable overhead from premature optimization?

- Consider indirection, allocations, virtual dispatch, reflection, startup cost, and observability overhead.

### Q8.14 [S] — Measuring Pipeline Overhead

**Scenario:** A request passes through dozens of decorators and mediator behaviors.

**Question:** How would you use profiling and representative load tests to determine whether the pipeline is a bottleneck?

### Q8.15 [S] — Command Allocation and GC Pressure

**Scenario:** A Command object is allocated for every item in a high-throughput stream.

**Question:** When would delegates, structs, batching, or pooling be worth evaluating?

- Which throughput, allocation, latency, and complexity measures would you compare?

### Q8.16 [S] — Measuring Pattern Value

**Question:** How would you establish whether a pattern improved changeability, testability, or collaboration rather than simply increasing the number of types?

### Q8.17 [L] — Pattern Cost at System Scale

**Question:** How do you evaluate a pattern's cost and benefit at system scale, including operational and cognitive costs?

---

## 9. Refactoring Toward & Away From Patterns

**Refactoring Toward Patterns**

### Q9.1 [S] — Conditional-to-Polymorphism Refactoring

**Question:** How would you replace a conditional with polymorphism or Strategy, and what signs tell you to retain the conditional?

### Q9.2 [S] — Introducing a Factory Safely

**Question:** How would you introduce a factory when construction is scattered across a codebase, while avoiding a factory that simply forwards to a constructor?

### Q9.3 [S] — Replacing Inheritance with Composition

**Question:** How would you replace a fragile inheritance hierarchy with composition or delegation without changing observable behavior?

### Q9.4 [S] — Introducing a Decorator Incrementally

**Question:** How would you introduce a Decorator for cross-cutting behavior, including registration order and rollout safety?

### Q9.5 [S] — Adapting an External Boundary

**Question:** How would you introduce an Adapter at an external boundary while preserving the application's existing domain contract?

### Q9.6 [S] — Branch by Abstraction

**Question:** What is branch by abstraction, and how can it support an incremental pattern refactor?

### Q9.7 [S] — Safe Refactoring with Limited Tests

**Scenario:** A legacy system has little test coverage, and feature work cannot stop.

**Question:** How would you establish confidence and refactor toward a pattern incrementally?

- Which characterization, contract, integration, or end-to-end tests would you add first?
- How would you choose a safe first seam and limit the size of each change?

**Refactoring Away From Patterns**

### Q9.8 [S] — Removing Unnecessary Interfaces

**Question:** When is a single-implementation interface a useful boundary, and when would you collapse it?

### Q9.9 [S] — Collapsing Pass-Through Layers

**Question:** When should pass-through layers, redundant factories, or forwarding methods be removed?

### Q9.10 [S] — Replacing Hierarchies with Functions or Data

**Question:** When would functions, data, or pattern matching be simpler than a class hierarchy?

### Q9.11 [S] — Removing Premature Extension Points

**Question:** When should a premature extension point be removed, even if future extension is conceivable?

### Q9.12 [S] — Simplifying a Pattern-Heavy Design

**Scenario:** A pattern-heavy codebase requires navigating thirty types for a single use case.

**Question:** How would you identify which abstractions no longer pay for themselves and simplify without losing meaningful boundaries?

- What would you consolidate, and what would you preserve?

### Q9.13 [S] — Mediator or Repository Simplification

**Question:** When would you replace a Mediator with direct calls or a Repository with direct `DbContext` usage?

### Q9.14 [L] — When a Pattern Stops Paying for Itself

**Question:** What evidence tells you that a pattern has stopped reducing the cost of change?

---

## 10. Anti-Patterns & Pattern Governance

**Anti-Patterns**

### Q10.1 [S] — Service Locator as an Anti-Pattern

**Question:** Why is Service Locator often an anti-pattern, and how does explicit dependency injection improve the design?

### Q10.2 [S] — Singleton as Global Mutable State

**Question:** How can Singleton become global mutable state, and why is this dangerous under tests, concurrency, and multiple tenants?

### Q10.3 [S] — Abstractions Without Meaningful Contracts

**Question:** What is an abstraction without a meaningful contract, and how can you identify one during code review?

### Q10.4 [S] — Applying Patterns Everywhere

**Question:** What happens when a pattern is applied to every class or use case regardless of the problem?

### Q10.5 [S] — Constructive Pattern Code Review

**Question:** How do you review pattern use without turning code review into an ideological debate about preferred styles?

**Governance**

### Q10.6 [S] — Documenting Pattern Decisions

**Question:** How should a team document a pattern decision, including context, alternatives, trade-offs, and conditions for revisiting it?

- What should an Architecture Decision Record capture that implementation documentation may not?

### Q10.7 [S] — Pattern Standardization and Exceptions

**Scenario:** A team proposes requiring CQRS, Mediator, Repository, and Unit of Work in every service.

**Question:** How would you evaluate the proposal, define any standard, and leave room for simpler cases?

### Q10.8 [S] — Framework Transparency and Debuggability

**Scenario:** A shared framework hides DI, messaging, retries, and logging behind conventions, making production incidents hard to diagnose.

**Question:** How would you balance consistency, explicitness, and debuggability?

### Q10.9 [L] — Pattern Governance Model

**Question:** What would your pattern governance model include: guidance, reference implementations, review, measurement, exceptions, and retirement?

### Q10.10 [A] — Avoiding Coupling Through Shared Pattern Libraries

**Question:** How would you prevent shared pattern libraries from coupling teams to the same internal abstractions or release cadence?

---

## 11. Enterprise, Messaging, Resilience & Architectural Patterns

**Enterprise Application Patterns**

### Q11.1 [S] — Repository Value and Trade-offs

**Question:** What problem does Repository solve, and when does it add value versus duplicate the capabilities of an ORM?

### Q11.2 [S] — Unit of Work and EF Core

**Question:** What problem does Unit of Work solve, and which Unit of Work responsibilities does EF Core's `DbContext` already provide?

### Q11.3 [S] — Specification Pattern

**Question:** What is the Specification pattern, and when does it clarify reusable domain queries versus obscure ordinary query composition?

### Q11.4 [S] — Identity Map and Change Tracking

**Question:** What is Identity Map, and how does it relate to identity resolution and change tracking in an ORM?

### Q11.5 [S] — Data Mapper vs. Active Record

**Question:** What is Data Mapper, and how does it differ from Active Record?

### Q11.6 [S] — Choosing Repository and Query Abstractions

**Question:** How would you decide whether to use a generic Repository, a domain-specific Repository, direct `DbContext` usage, or a query-oriented abstraction?

### Q11.7 [S] — Repository Value over DbContext

**Scenario:** An EF Core application adds a generic Repository and Unit of Work over `DbContext`, but callers still need ORM-specific query features.

**Question:** What value must the abstractions provide to justify their maintenance cost?

- Which parts would you keep, redesign, or remove?

### Q11.8 [L] — Enterprise Pattern Selection

**Question:** What is your decision rule for adopting enterprise application patterns rather than wrapping capabilities the platform already provides?

---

**Messaging Patterns**

### Q11.9 [S] — Competing Consumers

**Question:** What are Competing Consumers, and what trade-offs arise around throughput, ordering, concurrency, and duplicate processing?

### Q11.10 [S] — Idempotent Consumer

**Question:** What is an Idempotent Consumer, and how would you implement deduplication without introducing a race condition?

### Q11.11 [S] — Transactional Outbox

**Question:** What problem does the Transactional Outbox solve, and which failure window remains for the publisher?

### Q11.12 [S] — Inbox and Deduplication

**Question:** What is an Inbox or deduplication pattern, and how does it complement the Outbox?

### Q11.13 [S] — Command and Event Schema Evolution

**Question:** How would you evolve a command or event schema that is persisted or consumed by independently deployed services?

**Resilience Patterns**

### Q11.14 [S] — Retry Safety and Failure Classification

**Question:** What does Retry solve, and why is it unsafe without idempotency and a clear failure classification?

### Q11.15 [S] — Timeouts, Cancellation and Deadlines

**Question:** Where should timeouts live, and how should they interact with caller cancellation and an overall request deadline?

### Q11.16 [S] — Circuit Breaker States

**Question:** What does a Circuit Breaker do, and why are closed, open, and half-open states useful?

### Q11.17 [S] — Bulkhead Isolation

**Question:** What does Bulkhead isolate, and how does it differ from rate limiting?

### Q11.18 [S] — Rate Limiting and Throttling

**Question:** How do rate limiting and throttling differ in common usage, and why should the exact contract be documented?

### Q11.19 [S] — Fallback and Graceful Degradation

**Question:** What makes a fallback safe, and when can graceful degradation return misleading or dangerous results?

### Q11.20 [S] — Composing Resilience Policies

**Question:** How do you compose timeout, retry, circuit breaker, bulkhead, and fallback policies, and why can their order change behavior?

### Q11.21 [S] — Retry Amplification During Outages

**Scenario:** Multiple service layers retry the same downstream call. During an outage, attempts multiply and prolong recovery.

**Question:** How would you locate policy ownership, calculate amplification, and establish a consistent retry budget?

- What role should jitter, deadlines, circuit breakers, and telemetry play?

### Q11.22 [L] — Service Resilience Standards

**Question:** What resilience standards would you establish for services, and how would you enforce them without hiding runtime behavior?

---

**Architectural & Boundary Patterns**

### Q11.23 [S] — Design Patterns vs. Architectural Patterns

**Question:** How do design patterns differ from architectural patterns such as Layered Architecture, Hexagonal Architecture, Clean Architecture, and Event-Driven Architecture?

### Q11.24 [S] — Dependency Direction in Hexagonal and Clean Architecture

**Question:** What is the core dependency rule in Hexagonal or Clean Architecture, and how can boundary adapters keep infrastructure details out of domain code?

### Q11.25 [S] — Modular Monolith Boundaries

**Question:** What is a Modular Monolith, and how can module boundaries reduce coupling without introducing network distribution?

### Q11.26 [S] — CQRS and Read/Write Separation

**Question:** What is CQRS, and when does separating read and write models justify the added complexity?

### Q11.27 [S] — Choosing Monolith, Modular Monolith or Microservices

**Question:** How would you choose between a monolith, Modular Monolith, and microservices for a particular problem rather than choosing by fashion?

### Q11.28 [S] — Facade as a Subsystem Entry Point

**Question:** How can a Facade provide a subsystem entry point without becoming a god object?

### Q11.29 [S] — Adapter and Anti-Corruption Layer

**Question:** How can an Adapter or Anti-Corruption Layer isolate a frequently changing external system from a domain model?

### Q11.30 [S] — Repository vs. Direct ORM Usage

**Question:** When should a Repository sit at a persistence boundary, and when is direct ORM use clearer?

### Q11.31 [S] — API Gateway vs. Backend for Frontend

**Question:** What is an API Gateway, and how does a Backend for Frontend differ in purpose and ownership?

### Q11.32 [S] — Vendor Model Isolation

**Scenario:** A bounded context integrates with a vendor whose data model changes frequently.

**Question:** How would you isolate the change, test the boundary, and make vendor-specific concepts visible without leaking them across the domain?

- What would you do if a vendor change requires configuration updates but not a full application redeployment?

### Q11.33 [L] — Selecting Boundary Patterns

**Question:** How do you select boundary patterns for a system based on change rate, ownership, failure mode, and operational constraints?

**Distributed Workflow Patterns**

### Q11.34 [S] — Saga and Process Manager

**Question:** What is a Saga or Process Manager, and how does it coordinate a multi-step business workflow?

### Q11.35 [S] — Orchestration vs. Choreography

**Question:** How do orchestration and choreography differ, and what are their effects on traceability, coupling, and recovery?

### Q11.36 [S] — Distributed Workflow Selection

**Scenario:** A workflow spans payment, inventory, and shipping services.

**Question:** How would you choose between orchestration, choreography, and a Saga, and define compensation for partial failure?

### Q11.37 [S] — Consistency and Delivery Guarantees

**Question:** What consistency and delivery guarantees can a distributed workflow realistically provide, and what should consumers assume about duplicates and ordering?

### Q11.38 [S] — Tracing Event-Driven Workflows

**Scenario:** An event-driven system cannot answer what happened to a particular order because behavior crosses many handlers.

**Question:** Which correlation, tracing, audit, and ownership mechanisms would you add?

- How would you correlate commands, events, retries, and workflow steps?
- What design simplifications might improve traceability in addition to better telemetry?

**Cross-Cutting Platform Patterns**

### Q11.39 [S] — Middleware, Decorator and Handler Pipelines

**Question:** What pattern roles do middleware pipelines, decorator chains, and message-handler pipelines play, and when is each the clearest composition model?

### Q11.40 [S] — Policy-Based Authorization

**Question:** How does policy-based authorization separate policy definition from enforcement, and where must enforcement occur?

### Q11.41 [S] — Visible Resilience-Handler Composition

**Question:** How should resilience handlers be composed and configured so policy ownership remains visible to developers?

### Q11.42 [S] — Shared Platform Layer Boundaries

**Question:** What belongs in a shared platform layer, and what should remain explicit within an application or domain?

### Q11.43 [S] — Framework Consistency and Transparency

**Question:** How can a shared internal framework provide consistency without concealing dependency injection, messaging, retries, or logging behavior?

### Q11.44 [L] — Measuring Shared-Library Coupling

**Question:** How would you measure whether a shared pattern library reduces repeated work or instead couples teams to a common release cycle?

---

**Evaluating Pattern Value**

### Q11.45 [S] — Measuring Cost of Change

**Question:** How would you measure whether a pattern reduced the cost of change rather than merely increasing the number of types?

- What before-and-after indicators would you gather?

### Q11.46 [S] — Measuring Testability Improvements

**Question:** How would you assess whether a pattern improved testability without making tests depend on implementation details?

### Q11.47 [S] — Measuring Collaboration and Shared Understanding

**Question:** How can you tell whether a pattern improved collaboration and shared understanding across a team?

### Q11.48 [S] — Measuring Runtime and Operational Overhead

**Question:** How would you measure runtime and operational overhead introduced by a pattern in a production service?

### Q11.49 [S] — Evidence for Standardization

**Question:** What evidence would you require before standardizing a pattern across a team or organization?

### Q11.50 [L] — Evaluating a Pattern-Rich Design

**Question:** How do you evaluate a pattern-rich design as a whole, balancing maintainability, comprehension, runtime cost, and operational behavior?

### Q11.51 [A] — Organization-Wide Pattern Governance

**Question:** How would you govern pattern adoption across an organization without suppressing justified local choices?

---

## 12. Code Reading & Review

For each snippet: state what pattern or design pressure is present, identify what is risky, and propose the smallest justified fix. A pattern is not automatically required merely because a conditional or class exists.

### Q12.1 [S] — Conditional Logic and Strategy

**Question:** What design risk does this method create, and what evidence would justify a Strategy or factory? What would you keep simple?

```csharp
public decimal CalculateShipping(Order order, string country)
{
    switch (country)
    {
        case "US": return 5m;
        case "CA": return 7m;
        case "UK": return 8m;
        default: throw new NotSupportedException($"Unsupported country: {country}");
    }
}
```

- How would the design change if pricing rules were configured per market or changed frequently?

### Q12.2 [S] — Dependency and Ownership Boundaries

**Question:** What responsibilities and ownership assumptions are mixed together here? Which dependencies, if any, deserve abstractions with useful contracts?

```csharp
public class OrderService
{
    public void Process(Order order)
    {
        using var connection = new SqlConnection(_connectionString);
        connection.Open();
        using var command = new SqlCommand("INSERT ...", connection);
        command.ExecuteNonQuery();

        using var message = new MailMessage(/* ... */);
        using var smtp = new SmtpClient("smtp.example.com");
        smtp.Send(message);

        var gateway = new StripeClient(_apiKey);
        gateway.Charge(order.Total);
    }
}
```

- How would you separate persistence, notification, and payment integration without creating wrapper-only interfaces?
- Which failure and transaction boundaries need explicit treatment?

### Q12.3 [S] — Payment Provider Selection

**Question:** The list of payment providers is growing. How would you decide whether to use Strategy, a factory, both, or keep the conditional?

```csharp
public class PaymentProcessor
{
    public void Process(Payment payment)
    {
        if (payment.Type == "CreditCard") ProcessCreditCard(payment);
        else if (payment.Type == "PayPal") ProcessPayPal(payment);
        else if (payment.Type == "ApplePay") ProcessApplePay(payment);
        else throw new NotSupportedException(payment.Type);
    }
}
```

### Q12.4 [S] — Event Subscription Ownership

**Question:** What lifetime risk does this subscription create, and how would you make the ownership explicit?

```csharp
public sealed class Subscriber : IDisposable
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
        // Subscription cleanup is missing.
    }
}
```

- When is storing the publisher reference appropriate?
- What are the trade-offs of explicit subscription tokens, weak-event approaches, or publisher-owned subscriptions?

### Q12.5 [S] — Composing Logger Behaviors

**Question:** How would you compose logging behavior without making the caller choose among unrelated logger implementations? What should you reconsider before adding retries to logging?

```csharp
public interface ILogger
{
    void Log(string message);
}

public sealed class FileLogger : ILogger { /* ... */ }
public sealed class CachedLogger : ILogger { /* ... */ }
public sealed class RetryingLogger : ILogger { /* ... */ }
```

- Which behavior belongs in a Decorator, and which may be unsafe or meaningless for logging?
- How would you verify the composition order?

### Q12.6 [S] — Repository Abstraction Boundaries

**Question:** What concerns are conflated in this abstraction, and how would you redesign it without assuming every method needs its own interface?

```csharp
public interface IRepository<T>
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
}
```

- Which responsibilities might already be adequately handled by an ORM or application transaction boundary?

### Q12.7 [S] — State-Machine Invariants

**Question:** What invariants does this state machine fail to enforce, and which parts would you address with a domain model, state machine, or concurrency control?

```csharp
public sealed class OrderStateMachine
{
    public string State { get; set; } = "Draft";

    public void Transition(string action)
    {
        if (State == "Draft" && action == "Pay") State = "Paid";
        else if (State == "Paid" && action == "Ship") State = "Shipped";
        // Other transitions and invalid actions are not handled.
    }
}
```

### Q12.8 [S] — Singleton Testability and Concurrency

**Question:** What are the testability and concurrency risks of this Singleton, and how would you replace global access without losing the required lifetime?

```csharp
public sealed class AppConfig
{
    private static AppConfig? _instance;
    public static AppConfig Instance => _instance ??= new AppConfig();

    private AppConfig() { }

    public Dictionary<string, string> Values { get; } = new();
}
```

### Q12.9 [S] — Intentional Short-Circuiting

**Question:** Is this chain's early return necessarily a bug? How would you make deliberate short-circuiting distinguishable from a handler accidentally dropping the request?

```csharp
public sealed class FirstHandler
{
    public Task HandleAsync(Request request) => _next.HandleAsync(request);
}

public sealed class SecondHandler
{
    public Task HandleAsync(Request request)
    {
        if (request.Skip) return Task.CompletedTask;
        return _next.HandleAsync(request);
    }
}
```

### Q12.10 [S] — Mixed Service Responsibilities

**Question:** Which responsibilities should be separated here, and which are merely cross-cutting behaviors that could be composed around a focused application service?

```csharp
public interface IUserService
{
    Task<User?> GetAsync(int id);
    Task UpdateAsync(User user);
    Task<IReadOnlyList<User>> FindAsync(Expression<Func<User, bool>> predicate);
    Task SaveChangesAsync();
    Task BeginTransactionAsync();
    Task CommitAsync();
    Task RollbackAsync();
    Task LogAsync(string message);
    Task AuthenticateAsync(string key);
    Task CacheAsync(User user);
}
```

### Q12.11 [S] — Protecting Domain Invariants

**Question:** What invariant might this domain model fail to preserve, and how could you make invalid state harder to represent?

```csharp
public sealed class Order
{
    public Guid Id { get; }
    public List<OrderLine> Lines { get; } = new();
    public decimal Total { get; private set; }

    public void AddLine(OrderLine line)
    {
        Lines.Add(line);
        Total += line.Price;
    }
}
```

- Would a factory solve the full problem, or must the aggregate also control later mutations?

### Q12.12 [S] — Constructor Dependency Count

**Question:** This constructor has many dependencies. What hypotheses would you investigate before deciding to split the class or group parameters into another object?

```csharp
public sealed class NotificationService
{
    public NotificationService(
        ICustomerRepository customers,
        IOrderRepository orders,
        IEmailSender email,
        ISmsSender sms,
        ILogger<NotificationService> logger,
        ICache cache,
        IPaymentGateway payments,
        IShippingService shipping,
        ITaxCalculator tax,
        IInventoryService inventory,
        IAuditWriter audit,
        IMetrics metrics,
        IOptions<NotificationOptions> options)
    {
        // ...
    }
}
```

- When does parameter grouping hide a responsibility problem rather than solve it?

---

## 13. Scenario-Based Interviews

Long-form scenarios for a 20–40 minute interview conversation. Each starts with a realistic engineering situation; follow-ups explore diagnosis, trade-offs, verification, and prevention.

### Q13.1 [S] — Payment Provider Refactoring

**Scenario:** A payment service's provider-selection conditional grows every month.

**Question:** How would you evolve the design without stopping delivery?

- Would you use Strategy, a factory, or both, and where would selection live?
- How would you establish regression coverage before changing the implementation?
- What signals would tell you to postpone the refactor?

### Q13.2 [S] — Cross-Cutting Concern Composition

**Scenario:** Authorization, caching, logging, metrics, and retries are duplicated across several services.

**Question:** How would you decide which concerns belong in Decorators, middleware, explicit application logic, or platform configuration?

- Which ordering rules are security- or correctness-critical?
- How would you test the composed pipeline, not only individual components?

### Q13.3 [S] — Vendor SDK Isolation

**Scenario:** An external SDK changes frequently and leaks vendor-specific types throughout a bounded context.

**Question:** How would you introduce an Adapter or Anti-Corruption Layer incrementally?

- What belongs in contract tests at the external boundary?
- How would you prevent vendor-specific error handling and identifiers from spreading?

### Q13.4 [S] — Concurrent Order State Transitions

**Scenario:** An order state model contains Draft, Paid, Shipped, and Cancelled states, but invalid transitions and concurrent updates occur in production.

**Question:** How would you redesign and verify the state machine?

- Where do transition rules belong?
- How do optimistic concurrency, locking, or serialization affect the design?
- Which transition and race-condition tests would you prioritize?

### Q13.5 [S] — Distributed Workflow and Compensation

**Scenario:** A workflow must queue, retry, audit, and sometimes compensate operations across payment, inventory, and shipping.

**Question:** How would you combine Command, idempotency, messaging, and Saga/Process Manager concepts?

- What state must be persisted, and where?
- What happens after a partial failure or duplicate message?

### Q13.6 [S] — Diagnosing Observer Subscription Leaks

**Scenario:** Long-lived publishers retain short-lived event subscribers, and memory increases over several days.

**Question:** How would you diagnose the leak and redesign subscription ownership?

- What would you inspect in a heap or memory dump?
- What options are available if the publisher cannot be modified?

### Q13.7 [S] — Observer Fan-Out and Backpressure

**Scenario:** Thousands of slow in-process observers make request latency unpredictable.

**Question:** How would you decide between synchronous events, queued processing, `Channel<T>`, and a message broker?

- How will backpressure, ordering, retry, and subscriber failure be handled?

### Q13.8 [S] — Retry Amplification During Outages

**Scenario:** Nested retry policies amplify traffic during a downstream outage.

**Question:** How would you establish policy ownership, retry budgets, timeouts, and circuit-breaker behavior?

- How would you measure whether the new policy improves recovery instead of merely increasing success-rate metrics during normal operation?

### Q13.9 [S] — Measuring Pipeline Overhead

**Scenario:** A pipeline of decorators and mediator behaviors is measurable in a high-throughput service.

**Question:** How would you determine whether the abstraction is worth its runtime cost and what to optimize first?

- Which benchmarks and production measurements would you compare?
- What would you simplify if the cost is material?

### Q13.10 [S] — Simplifying a Pattern-Heavy Legacy Service

**Scenario:** A legacy service has few tests and a pattern-heavy design. The team wants to simplify it while maintaining feature delivery.

**Question:** How would you decide what to consolidate and how to sequence the work safely?

- What characterization tests or seams would you add first?
- How would you avoid replacing over-engineering with a large, untestable conditional?

### Q13.11 [L] — Organization-Wide Pattern Standardization

**Scenario:** An organization wants a small set of standard patterns across many teams and services.

**Question:** How would you choose what to standardize, roll it out, measure its value, and retire standards that stop helping?

- Which parts belong in paved roads or reference implementations, and which should remain advisory?
- How would teams request exceptions and demonstrate that a local alternative is justified?

---

*End of question bank.*
