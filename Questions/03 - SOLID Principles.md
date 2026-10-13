# SOLID Principles & Design — Interview Question Bank

**Purpose:** A curated interview bank covering the SOLID principles and the practical design judgment required to apply them in real codebases. Questions progress from fundamentals to architect-level reasoning and include scenarios involving maintainability, compatibility, testability, performance, and production behavior.

**How to use:** Difficulty levels indicate expected depth: [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. **Scenario** questions describe realistic engineering situations; **Code** questions require candidates to read and critique a snippet. Discussion bullets identify useful areas to explore, not a checklist that every answer must exhaust. SOLID is treated as design guidance, not a set of mechanical rules.

## Table of Contents

1. [SOLID Fundamentals](#1-solid-fundamentals)
2. [Single Responsibility Principle (SRP)](#2-single-responsibility-principle-srp)
3. [Open/Closed Principle (OCP)](#3-openclosed-principle-ocp)
4. [Liskov Substitution Principle (LSP)](#4-liskov-substitution-principle-lsp)
5. [Interface Segregation Principle (ISP)](#5-interface-segregation-principle-isp)
6. [Dependency Inversion Principle (DIP)](#6-dependency-inversion-principle-dip)
7. [SOLID Interactions & Trade-offs](#7-solid-interactions--trade-offs)
8. [Type Choices for SOLID in C#](#8-type-choices-for-solid-in-c)
9. [Dependency Injection & Composition](#9-dependency-injection--composition)
10. [Decorators, Middleware & Cross-Cutting Concerns](#10-decorators-middleware--cross-cutting-concerns)
11. [Contract Evolution & Versioning](#11-contract-evolution--versioning)
12. [Architectural Dependency Direction](#12-architectural-dependency-direction)
13. [SOLID at Module and Service Boundaries](#13-solid-at-module-and-service-boundaries)
14. [Testability & SOLID](#14-testability--solid)
15. [Refactoring Toward SOLID](#15-refactoring-toward-solid)
16. [Over-Application & Limits of SOLID](#16-over-application--limits-of-solid)
17. [Performance & SOLID](#17-performance--solid)
18. [Production Troubleshooting](#18-production-troubleshooting)
19. [Code Reading & Review](#19-code-reading--review)
20. [Scenario-Based Interviews](#20-scenario-based-interviews)

---

## 1. SOLID Fundamentals

### Q1.1 [J] — What SOLID Means

**What does SOLID stand for, and what design problem is each principle intended to help address?**

- Explain each principle in your own words rather than only reciting its name.
- Give a simple example of how a principle can make a change safer or easier.
- What problems does SOLID not solve by itself, such as unclear requirements, poor domain boundaries, or operational failure?

### Q1.2 [J–M] — Principles vs. Rules

**Should SOLID be treated as a set of mandatory rules or as design heuristics?**

- What can go wrong when a team applies each principle mechanically?
- Give an example where a simpler conditional or concrete dependency would be clearer than introducing an abstraction.
- What evidence would make you revisit that decision as the code evolves?

### Q1.3 [M] — Recognizing Design Pressure

**How do you identify when a design is becoming difficult to change, and which SOLID principle—if any—helps explain the problem?**

- What signals would you look for in change history, defects, tests, dependencies, and recurring code review comments?
- How would you distinguish an actual design problem from a class that is simply large or unfamiliar?
- Why should you identify the source of change pressure before choosing a refactoring?

### Q1.4 [S] — Interactions and Trade-offs

**How can two SOLID principles pull a design in different directions, and how would you resolve the trade-off?**

- Give an example involving extensibility versus simplicity, interface segregation versus fragmentation, or dependency inversion versus indirection.
- What criteria would guide the decision: expected change, risk, runtime cost, ownership, or testability?
- How would you document an intentional exception so future developers understand it?

### Q1.5 [L] — Teaching SOLID Without Dogma

**How would you teach SOLID to a team so that it improves design judgment rather than becoming a checklist?**

- Which code-review questions would you emphasize?
- How would you help the team recognize both under-engineering and over-engineering?
- How would you evaluate whether the guidance improves maintainability over time?

---

## 2. Single Responsibility Principle (SRP)

### Q2.1 [J] — One Reason to Change

**What does the Single Responsibility Principle mean, and what does “one reason to change” mean in practice?**

- How do responsibility, method count, and class size differ?
- How can a class with many methods still have one cohesive responsibility, while a small class can have several unrelated ones?
- How do business actors, capabilities, or independent sources of change help identify responsibility boundaries?

### Q2.2 [M] — Finding Responsibility Boundaries

**How would you determine whether a class has more than one responsibility?**

- What signals might indicate divergent change, shotgun surgery, duplicated decisions, or unrelated dependencies?
- How would you use change history and tests to validate your hypothesis?
- When might two activities legitimately belong together because they represent one cohesive policy or invariant?

### Q2.3 [S] — Business Rules vs. Infrastructure

**How would you separate business policy from persistence, presentation, transport, and other infrastructure concerns without scattering one workflow across too many classes?**

- What belongs in a domain object, an application service, and an infrastructure adapter?
- Where should orchestration live when a use case coordinates several domain operations and external systems?
- How would you avoid extracting classes that have no independent responsibility or meaningful contract?

### Q2.4 [S] (Scenario) — Refactoring an Order Processor

An `OrderProcessor` validates orders, calculates discounts, saves to a database, charges a card, writes audit records, and sends email. A change to one concern repeatedly breaks unrelated behavior.

**How would you identify the actual responsibilities and refactor the class incrementally?**

- Which change actors or policies are represented, and which responsibilities should remain together?
- What characterization tests would you add before changing the design?
- How would you handle failure boundaries—for example, payment succeeds but persistence or notification fails?
- If two responsibilities frequently change together, what evidence would support keeping them together?

### Q2.5 [S] — Divergent Change vs. Shotgun Surgery

**How do divergent change and shotgun surgery differ, and what do they reveal about responsibility placement?**

- In divergent change, why might one class be responding to unrelated change drivers?
- In shotgun surgery, why might one logical change require edits across many classes?
- What refactoring would address each problem, and why would simply splitting a class not necessarily solve both?

### Q2.6 [L] — SRP Across a Large System

**How would you establish and maintain useful responsibility boundaries across a large codebase with multiple teams?**

- How would you use domain capabilities, ownership, change patterns, and dependency direction to identify boundaries?
- How would you prevent boundaries from drifting without making the architecture process bureaucratic?
- Which indicators would show that the boundaries are helping teams change the system independently?

---

## 3. Open/Closed Principle (OCP)

### Q3.1 [J] — Open for Extension, Closed for Modification

**What does the Open/Closed Principle mean, and how should it influence the design of code expected to evolve?**

- What does “closed for modification” mean as a design goal rather than an absolute prohibition on editing existing code?
- How can polymorphism, composition, strategies, or configuration support extension?
- Why is it usually impossible or undesirable to anticipate every possible future change?

### Q3.2 [M] — Conditionals vs. Polymorphism

**When should a growing conditional be replaced with polymorphism or a strategy, and when is a `switch` the better design?**

- How do the number and rate of variation, the stability of the cases, and the location of behavior affect the choice?
- Why is a small, stable switch expression not inherently an OCP violation?
- What costs do extra types, registration, and indirection introduce?

### Q3.3 [S] — Avoiding Speculative Extension Points

**What is a speculative extension point, and how is it different from a useful application of OCP?**

- How would you distinguish an evidenced change requirement from a hypothetical future need?
- What signals would you look for in code review, such as unused hooks, generic frameworks with one implementation, or indirection without meaningful variation?
- How can you keep today's design simple while leaving a practical path for likely change?

### Q3.4 [S] (Scenario) — Payment Providers Keep Growing

A payment service contains a switch over provider names. New providers are added regularly, and provider-specific validation, authorization, and error handling increasingly complicate the same method.

**How would you redesign the service, and where should provider selection occur?**

- Which behavior belongs behind a common contract, and which differences should remain explicit?
- How would you register and select providers without hiding runtime selection behind a service locator?
- How would you test provider-specific behavior and the shared workflow?
- What evidence would justify introducing the abstraction now rather than later?

### Q3.5 [S] (Scenario) — Stable Conditional Logic

A tax calculation has three fixed categories and a clear switch expression. A teammate proposes replacing it with separate strategy classes to “follow OCP.”

**Would you accept the change? Explain what would make the abstraction worthwhile or unnecessary.**

- How likely is the set of categories to change, and who owns those changes?
- Does each case contain independent behavior or merely return a constant?
- How would you keep the design open to real variation without adding classes solely to satisfy a principle?

### Q3.6 [L–A] — Stable Extension Points

**When designing a public SDK or framework, how do you decide which parts should be extensible and which should remain closed?**

- How do inheritance hooks, interfaces, delegates, composition, and configuration differ as extension mechanisms?
- How do versioning, compatibility, security, and support obligations constrain public extension points?
- How would you test and document the extension contract so consumer implementations remain valid over time?

---

## 4. Liskov Substitution Principle (LSP)

### Q4.1 [J] — Behavioral Substitutability

**What does the Liskov Substitution Principle require beyond matching method signatures?**

- How do preconditions, postconditions, invariants, side effects, and observable behavior affect substitutability?
- Why should a caller be able to use a subtype without needing unexpected subtype-specific checks?
- How would you tell whether a subtype violates the base contract rather than merely implementing behavior differently?

### Q4.2 [M] — Preconditions, Postconditions, and Exceptions

**How can an override or implementation break a behavioral contract by changing accepted inputs, results, or failure behavior?**

- Why should a subtype not strengthen preconditions or weaken postconditions expected by callers?
- What happens if a subtype unexpectedly returns `null`, silently ignores an operation, or introduces side effects absent from the contract?
- C# does not enforce checked exception declarations. How would you reason about exception behavior as part of a documented contract instead?

### Q4.3 [M–S] — The Rectangle-Square Problem

**Why is the rectangle-square example often used to explain an LSP violation, and what does it teach about modeling inheritance?**

- Which assumptions about independent width and height mutation make the subtype incompatible?
- How could immutable geometry values, a shared abstraction, or composition provide a better model?
- Why should you model the operations clients need rather than rely only on a conceptual “is-a” relationship?

### Q4.4 [S] (Scenario) — Subtype Cannot Support the Base Operation

A `Penguin` derives from `Bird`, but its implementation of `Fly()` throws `NotSupportedException`. Callers that accept any `Bird` unexpectedly fail.

**How would you redesign the hierarchy and migrate existing callers safely?**

- What behavior does the base type promise that the subtype cannot honor?
- Would a capability interface, narrower abstractions, or composition better represent flying and swimming behavior?
- How would you preserve compatibility while moving callers away from the invalid assumption?
- When is `NotSupportedException` legitimate rather than evidence of a broken abstraction?

### Q4.5 [S] (Scenario) — Cached Repository Returns Stale Data

A repository subtype adds caching, but the base contract implies that `Get` returns current data. The cached implementation can return stale values.

**Is the implementation substitutable, and how would you change the design or contract?**

- Is freshness guaranteed by the original contract, or was it only an unstated assumption?
- When should cache behavior be hidden behind an implementation, and when should freshness or consistency be explicit in the API?
- How would you handle callers that cannot tolerate stale data?

### Q4.6 [S] — Nullability, Cancellation, and Mutable Outputs

**How can nullability, cancellation behavior, and mutable collection contracts create LSP violations?**

- What should implementations preserve when a base contract specifies nullability or cancellation expectations?
- Why can throwing `OperationCanceledException` after committing a non-idempotent operation surprise callers, and what contract should define the commit boundary?
- How can a subtype that returns a mutable object or collection introduce behavior inconsistent with the base contract?
- How would you test these behavioral requirements across multiple implementations?

### Q4.7 [S] — Array Covariance as a Runtime Hazard

**How does array covariance in C# illustrate the difference between type compatibility and safe mutation?**

- Why can a `string[]` be assigned to an `object[]` variable but reject assigning a non-string at runtime?
- What exception can occur, and why are generic mutable collections invariant instead?
- What design lesson does this provide for substitutability and writable abstractions?

### Q4.8 [L–A] — Enforcing Behavioral Contracts

**How would you establish and enforce behavioral substitutability across a public hierarchy or SDK?**

- How would you document preconditions, postconditions, nullability, cancellation, consistency, and side effects?
- What contract tests should every implementation satisfy?
- How would you govern consumer-written subclasses when you do not control their source code?

---

## 5. Interface Segregation Principle (ISP)

### Q5.1 [J] — The Interface Segregation Principle

**What does the Interface Segregation Principle say, and what problem does a fat interface create?**

- Why should consumers not be forced to depend on operations they do not need?
- How can unused methods lead to meaningless implementations, exceptions, or difficult test doubles?
- Why is interface size alone not enough to judge cohesion?

### Q5.2 [M] — Cohesive Interfaces and Ownership

**How do you determine whether an interface is cohesive and which consumers should own or depend on it?**

- How can consumer use cases reveal that one interface combines unrelated capabilities?
- Why might a consumer-focused interface differ from a provider's broad interface?
- When does splitting an interface help, and when does it create fragmentation and unnecessary indirection?

### Q5.3 [S] (Scenario) — A Fat Reporting Interface

An `IReportService` requires PDF export, Excel export, printing, scheduling, and email delivery, but most implementations support only a subset of these operations.

**How would you split the contract while keeping the public API usable and evolvable?**

- Which capabilities should be separate interfaces, and which operations naturally belong together?
- How would you migrate existing implementations and consumers incrementally?
- If external consumers implement the interface, how would you avoid an abrupt breaking change?
- How would you keep the design cohesive without creating a separate interface for every method?

### Q5.4 [S] — Interface Fragmentation and Interface-per-Class

**What is the difference between useful interface segregation and interface fragmentation?**

- When is an interface with only one implementation justified by a genuine boundary, variation point, or testing need?
- Why is creating an interface for every class—including DTOs and immutable value objects—not automatically good design?
- What costs can arise from needless interfaces, registrations, mocks, navigation, and versioning?
- How would you simplify an over-fragmented design without removing valuable extension points?

### Q5.5 [S] (Scenario) — A Widely Implemented Interface Must Change

A shared library interface is implemented by twenty services, including external consumers. Adding a new member would break many implementations.

**How would you evolve the contract while reducing the impact on consumers?**

- Would you introduce a new capability interface, an adapter, a versioned interface, or a default interface implementation?
- What are the compatibility benefits and limitations of default interface members?
- How would you track migration and determine when an older contract can be retired?

### Q5.6 [L–A] — Governing Interfaces Across Teams

**How would you manage interface design and evolution across many teams and independently deployed components?**

- What standards would you establish for cohesion, ownership, naming, compatibility, and deprecation?
- How would you identify interfaces that have become too broad or too fragmented?
- How would you balance local consumer needs with organization-wide reuse?

---

## 6. Dependency Inversion Principle (DIP)

### Q6.1 [J] — The Dependency Inversion Principle

**What does the Dependency Inversion Principle say, and how does it distinguish high-level policy from low-level details?**

- What does “depend on abstractions, not concretions” mean in a design with business rules and infrastructure services?
- How can the direction of source-code dependencies differ from the direction of runtime calls?
- Why does an interface by itself not guarantee that a design follows DIP?

### Q6.2 [M] — DIP vs. Dependency Injection vs. Inversion of Control

**How do DIP, dependency injection, and inversion of control differ, and how can they be used independently?**

- How can a program follow DIP while constructing dependencies manually?
- How does a DI container provide dependencies without being the principle itself?
- Can a system use a DI container extensively while still violating DIP, such as when high-level policy depends on infrastructure-specific abstractions?

### Q6.3 [M–S] — When Not to Introduce an Abstraction

**When is depending directly on a concrete type reasonable, and what signals indicate that dependency inversion would provide meaningful value?**

- How do volatility, external side effects, test requirements, ownership, and expected variation affect the decision?
- Why can wrapping a stable, trivial type in a single-method interface add little value?
- How would you avoid introducing abstractions solely to make a class mockable?

### Q6.4 [S] (Scenario) — Business Logic Creates Infrastructure Clients

A controller directly creates a `SqlConnection`, SMTP client, and payment SDK client. Tests cannot run without external infrastructure.

**How would you invert the dependencies while preserving useful separation and avoiding meaningless wrapper interfaces?**

- Which ports should represent application needs, and which details should remain in infrastructure adapters?
- How would you adapt a third-party SDK that exposes only static methods or concrete types?
- How would you test business behavior independently from the database, mail server, and payment provider?
- Which tests would still need real infrastructure to verify integration behavior?

### Q6.5 [S] — Service Locator in Business Logic

**Why is calling `IServiceProvider.GetRequiredService<T>()` from business logic often a design smell, and when can runtime resolution be justified?**

- How does a service locator hide dependencies from constructors, callers, and tests?
- If the implementation genuinely depends on runtime data, when would a factory, keyed strategy registry, or explicit resolver be clearer?
- What would make an abstraction a real runtime selection mechanism rather than a service locator in disguise?

### Q6.6 [S] — Composition Root and Dependency Construction

**What is a composition root, and which responsibilities belong there?**

- Why should application composition and lifetime registration remain separate from business decision-making?
- What belongs in the composition root besides adding registrations—for example, selecting environment-specific adapters and configuring decorators?
- How can you validate the dependency graph without spreading container-specific knowledge through business code?

### Q6.7 [S] (Scenario) — Fourteen Constructor Dependencies

A service has fourteen constructor dependencies, and every change touches its constructor. A teammate proposes grouping them into a single façade to reduce the parameter count.

**How would you determine whether the real problem is constructor noise or incorrect responsibility boundaries?**

- Which dependencies participate in the same cohesive operation, and which indicate unrelated responsibilities?
- When is a parameter object or façade meaningful, and when does it merely hide the original dependency count?
- How would you refactor without breaking callers or losing useful tests?

### Q6.8 [L–A] — Governing Dependency Inversion

**How would you govern DIP across a large system without requiring an interface for every dependency?**

- Where should abstraction boundaries be strongest, such as volatile infrastructure, external systems, and independently owned modules?
- How would you enforce dependency direction through project structure, architecture tests, and code review?
- How would you handle legitimate concrete dependencies and exceptions consistently?

---

## 7. SOLID Interactions & Trade-offs

### Q7.1 [M] — How the Principles Reinforce One Another

**How do SRP, OCP, LSP, ISP, and DIP reinforce one another in a well-designed system?**

- Give an example where separating a responsibility creates a useful abstraction, which then enables safe extension.
- How can a failure to respect LSP undermine the benefits of OCP?
- How can ISP and DIP together reduce unnecessary dependencies on large contracts?

### Q7.2 [S] — Conflicting Design Goals

**Describe a design decision where two SOLID principles appear to conflict, and explain how you would resolve the trade-off.**

- When can SRP lead to excessive class fragmentation, or OCP lead to speculative abstraction?
- When can ISP increase the number of interfaces without improving consumer independence?
- How would expected change, operational cost, performance, and team ownership guide the decision?

### Q7.3 [S] — SRP vs. DRY

**How do SRP and DRY interact, and when should similar code not be consolidated?**

- Why can two pieces of similar-looking code represent different business rules or independent change drivers?
- When does duplication become a maintenance risk rather than a way to preserve independent policies?
- How would you decide whether to extract shared logic or allow the duplication to remain?

### Q7.4 [S] — OCP vs. Simplicity

**When does designing for extension make a solution more complex than the expected change justifies?**

- How would you identify speculative generality, unused hooks, and abstractions with no meaningful variation?
- What evidence would justify introducing a strategy, plugin mechanism, or factory?
- How would you retain a simple design while preserving an affordable path to future change?

### Q7.5 [S] — DIP vs. Runtime Cost

**How would you evaluate an abstraction that introduces additional allocations, dispatch, or indirection on a performance-critical path?**

- Which costs are measurable, and which are likely to be optimized by the compiler or JIT?
- What must profiling show before you remove or specialize the abstraction?
- How would you preserve testability and changeability while simplifying a proven hot path?

### Q7.6 [L–A] — Deciding Which Principle Takes Priority

**When two design principles point toward different choices, how do you decide which one to prioritize and explain that decision to the team?**

- What decision criteria would you use, such as change frequency, risk, comprehension, runtime cost, and ownership?
- What evidence and alternatives would you record?
- How would you revisit the exception if the system's requirements or workload changed?

---

## 8. Type Choices for SOLID in C#

### Q8.1 [M] — Choosing an Abstraction Mechanism

**When would you use an interface, abstract class, delegate, or concrete class to model a dependency or variation point?**

- What does each option provide in terms of contract, shared state, behavior, composition, and extension?
- What are the costs in complexity, versioning, discoverability, and runtime behavior?
- How would you choose the simplest option that accommodates the variation you actually need?

### Q8.2 [S] — Variance and Substitutability

**How do covariance and contravariance relate to substitutability in C#?**

- Why can `IEnumerable<Derived>` be used where `IEnumerable<Base>` is expected, while `IList<Derived>` cannot be used as `IList<Base>`?
- How do producer and consumer positions constrain variance?
- How can variant interfaces make abstractions more flexible without allowing unsafe writes?

### Q8.3 [S] — Generic Constraints vs. Interface-Based Polymorphism

**When would you use a generic constraint instead of passing an interface reference?**

- How does `where T : IOperation` differ from accepting an `IOperation` parameter in terms of API shape and type information?
- How can constrained generics enable value-type implementations to avoid boxing in some cases?
- What trade-offs arise from generic specialization, code size, flexibility, and API complexity?

### Q8.4 [S] — Records, Classes, and Substitutability

**When would you choose a record rather than a class for a domain concept, and how does that choice affect equality and substitutability?**

- How do value equality, entity identity, mutability, and inheritance expectations influence the choice?
- Why can a record containing a mutable reference-type member still have surprising equality or mutation behavior?
- How would you avoid using a record simply because it generates convenient syntax?

### Q8.5 [S] — Structs and Polymorphism

**When would you choose a struct over a class, and what trade-offs arise when the value type is used polymorphically?**

- How do copying, mutability, identity, and expected size influence the choice?
- When can interface conversions box a struct, and how can generic constraints alter the runtime behavior?
- Why should performance be measured rather than inferred solely from whether a type is a struct?

### Q8.6 [S] — `sealed`, OCP, and LSP

**How does sealing a class or override affect extensibility and substitutability?**

- When does sealing prevent unsupported inheritance and protect invariants?
- How can sealing a public extension point break consumers that derive from it?
- How would you decide whether to provide extension through composition or interfaces instead?

### Q8.7 [S–L] — Default Interface Members

**How do default interface members affect interface segregation, versioning, and implementation contracts?**

- How can a default implementation preserve compatibility when adding a member to an existing interface?
- What behavior, ambiguity, or design limitations remain for existing implementers and consumers?
- When would a new capability interface or adapter be safer than extending the original contract?

---

## 9. Dependency Injection & Composition

### Q9.1 [M] — DI Lifetimes and Design Contracts

**What are the transient, scoped, and singleton lifetimes, and how can incorrect lifetime choices violate design expectations?**

- How do creation, reuse, disposal, and thread safety differ across lifetimes?
- What is a captive dependency, and why can injecting a scoped service into a singleton preserve request-specific state too long?
- How would you validate the dependency graph during startup or in tests?

### Q9.2 [S] (Scenario) — Singleton Requires Scoped Work

A singleton orchestrator genuinely needs to perform database operations that require a scoped `DbContext` for each independent job.

**How would you structure the work without retaining a scoped service in the singleton?**

- When is `IServiceScopeFactory` appropriate, and how should the created scope be disposed?
- How would you handle long-running work, cancellation, failures, and retry boundaries?
- When would an explicit factory or separate scoped worker be clearer than resolving services from the container inside the singleton?

### Q9.3 [S] — Disposable Services and the Root Scope

**How does the built-in DI container track disposal, and what can go wrong when disposable transient services are resolved from the root provider?**

- How does disposal differ for services resolved from root and child scopes?
- What retention or delayed-disposal problems can occur when short-lived resources are tracked by the root provider?
- How would you design a factory or scope boundary to make resource ownership explicit?

### Q9.4 [S] (Scenario) — Background Service Lifetime

A `BackgroundService` constructor-injects a scoped repository. The worker processes multiple jobs and occasionally observes stale data or disposed dependencies.

**How would you manage scope creation, disposal, failure, and retries for each unit of work?**

- Why should a hosted service generally not retain a scoped dependency for its entire lifetime?
- How would you scope each iteration or message-processing operation?
- What happens if a job fails halfway through, and how do you make restart and retry behavior safe?

### Q9.5 [S] — Circular Dependencies

**Two application services depend on each other, causing a circular dependency during DI activation. How would you investigate and break the cycle?**

- What responsibility or workflow boundary might the cycle reveal?
- When would extracting a domain service, application workflow, event, or mediator help?
- Why is resolving one service lazily from `IServiceProvider` not necessarily a real solution?
- How would you test that the new dependency graph remains acyclic?

### Q9.6 [S] — Environment-Specific Implementations

**How would you compose environment-specific or feature-flagged implementations without spreading selection logic throughout business classes?**

- When would DI registration be sufficient, and when is runtime selection required?
- How would a factory or strategy registry express a real selection decision?
- How would you test each registration path and handle missing or ambiguous implementations?

### Q9.7 [L–A] — DI Governance

**What DI conventions would you establish for lifetime selection, service discovery, validation, and composition across a large application?**

- How would you prevent singleton-by-convenience, service-locator usage, and circular registrations?
- Which checks would run during startup, in unit tests, and in CI?
- How would you preserve team autonomy without allowing inconsistent lifetime and ownership patterns?

---

## 10. Decorators, Middleware & Cross-Cutting Concerns

### Q10.1 [M] — Decorator Pattern and SOLID

**What is the decorator pattern, and how can it support SRP and OCP?**

- How does a decorator add behavior while preserving the wrapped contract?
- Which concerns are natural candidates, such as metrics, caching, logging, or retries?
- When would decorators introduce unnecessary indirection or obscure the execution flow?

### Q10.2 [S] — Choosing Decorators, Middleware, or Direct Logic

**When should a cross-cutting concern be implemented as a decorator, middleware, or behavior within the service itself?**

- How do the request pipeline, service call boundary, and domain policy affect the choice?
- What are the trade-offs in ordering, observability, testing, error handling, and dependency lifetime?
- When is a concern so central to business correctness that hiding it in infrastructure would be misleading?

### Q10.3 [S] (Scenario) — Ordering a Notification Pipeline

A notification pipeline requires authorization, caching, retries, metrics, and logging. The order of these components affects both correctness and observability.

**How would you structure and order the behaviors, and how would you prove the composition is correct?**

- Why must authorization be enforced before protected data is returned, and how should cache keys and cache contents respect identity and tenant boundaries?
- Where should retries sit relative to metrics and logging if you need to distinguish individual attempts from the overall operation?
- Which operations are safe to retry, and how would idempotency affect the design?
- How would you test each decorator independently and test the combined pipeline?

### Q10.4 [S] — Sync and Async Decorator Contracts

**How would you design a decorator for a dependency whose contract includes synchronous or asynchronous operations?**

- Why should a decorator preserve cancellation, exception, return-value, and disposal semantics?
- When is implementing parallel sync and async APIs justified, and when would it create maintenance burden?
- How would you avoid blocking on asynchronous work inside a synchronous decorator?

### Q10.5 [S] — Decorating Third-Party Types

**How would you add behavior to a sealed third-party type that cannot be modified?**

- When would composition, an adapter, a wrapper, or a decorator be appropriate?
- How would you avoid duplicating the third-party contract or leaking third-party details into application code?
- What would you do if the type has no interface or virtual extension point?

### Q10.6 [L–A] — Cross-Cutting Concern Ownership

**How would you decide which cross-cutting concerns belong in infrastructure, decorators, middleware, or the domain model?**

- How do you distinguish technical policy from business rules that affect outcomes?
- How would you govern extension points so teams can add behavior without changing core code arbitrarily?
- What observability and testing standards would you require for a configurable pipeline?

---

## 11. Contract Evolution & Versioning

### Q11.1 [S] — Compatible Interface Changes

**What makes a change to a public interface source-compatible, binary-compatible, or breaking?**

- Why can adding an abstract member break existing implementations?
- How can default interface members help, and what limitations remain?
- When would you introduce a separate capability interface, versioned interface, or adapter instead?

### Q11.2 [S] — Adapters for Contract Evolution

**How can adapters help evolve a public contract without requiring every consumer to migrate at once?**

- How would an adapter bridge an old interface to a new one or isolate incompatible implementations?
- What risks arise if the adapter cannot faithfully preserve the old semantics?
- How would you test, deprecate, measure adoption, and eventually remove the compatibility layer?

### Q11.3 [S] — Covariant Return Types

**What are covariant return types in C#, and when can they make an override more specific without changing the base contract?**

- What compatibility and usability benefits can they provide for extensible APIs?
- What restrictions apply, and when would a new overload or factory method be clearer?

### Q11.4 [L–A] (Scenario) — Long-Lived Public SDK

You own a public SDK with external consumers. A new feature needs to change an extension contract, but some consumers cannot upgrade for a year or longer.

**How would you evolve the API safely and govern its deprecation?**

- How would you choose between a new interface, an adapter, a default implementation, or a major-version change?
- How would you publish compatibility tests, migration guidance, deprecation policy, and support timelines?
- What evidence would justify retiring the old contract, and how would you account for consumers you cannot observe directly?

---

## 12. Architectural Dependency Direction

### Q12.1 [S] — Dependency Rule and Policy

**What is the dependency rule in Clean or Hexagonal Architecture, and what does it protect?**

- How should source-code dependencies flow between domain policy, application orchestration, and infrastructure details?
- How can runtime calls point outward while compile-time references point toward stable abstractions?
- What becomes difficult when domain code directly depends on frameworks, databases, or external SDKs?

### Q12.2 [S] — Policy vs. Mechanism

**What is policy-mechanism separation, and how does it apply to object and module design?**

- Which decisions express business policy, and which implement the mechanisms used to carry them out?
- How do abstractions and adapters allow mechanisms to change without rewriting policy?
- When can separating them too aggressively obscure a simple workflow?

### Q12.3 [S] — Ports, Adapters, and Persistence Ignorance

**What are ports and adapters, and how do they relate to DIP and persistence ignorance?**

- Who should own an abstraction: the application that needs a capability or the infrastructure implementation that provides it?
- How would you keep domain rules independent of persistence without pretending an ORM imposes no constraints?
- What trade-offs arise when a separate persistence model is introduced?

### Q12.4 [S] (Scenario) — Infrastructure Leaks into a Domain Model

An external API client mixes HTTP transport, retries, authentication, mapping, and domain decisions. Failures are hard to diagnose, and business code depends directly on SDK-specific types.

**How would you separate responsibilities and reverse the dependencies where appropriate?**

- What should the application-facing contract expose, and what should remain hidden in the adapter?
- How would you preserve error semantics, timeouts, cancellation, and retry policy across the boundary?
- How would you test policy independently from the real endpoint while retaining integration tests for the adapter?

### Q12.5 [S] — Different Meanings for the Same Concept

**Two bounded contexts both use a concept named `Customer`, but each has different rules and data. Should they share a class library?**

- How would you determine whether the concepts represent the same domain meaning or only share a label?
- What risks arise from a shared model that forces both contexts to change together?
- How would explicit translation or an anti-corruption layer preserve each context's model?

### Q12.6 [L–A] — Enforcing Dependency Direction

**How would you keep a large codebase's dependency graph acyclic and aligned with its intended architecture?**

- How would you organize assemblies, project references, package boundaries, and ownership?
- Which architecture tests or build checks would detect forbidden dependencies?
- How would you handle legacy cycles and legitimate workflows without creating a central module that depends on everything?

---

## 13. SOLID at Module and Service Boundaries

### Q13.1 [S] — SRP Beyond a Class

**How does SRP apply at the module and service levels, and why is a small service not automatically cohesive?**

- How do business capability, change frequency, ownership, and deployment requirements influence boundaries?
- Why can splitting every responsibility into a separate microservice increase coupling and operational complexity?
- What evidence would justify changing a module boundary or service decomposition?

### Q13.2 [S] (Scenario) — Duplicated Business Rules Across Clients

Business rules are duplicated across an API, a background worker, and a desktop client.

**Where should the high-level policy live, and how would you reduce drift without requiring every client to share the same runtime library?**

- How would you decide which rules belong centrally on a server, in a domain library, or in client-side validation?
- How would you handle clients that cannot use the same library or release on the same schedule?
- How would you keep policy ownership clear and test consistency across implementations?

### Q13.3 [S] (Scenario) — Circular Dependencies in a Modular Monolith

A modular monolith has circular project references between Sales, Billing, and Shipping.

**How would you identify the ownership problem, break the dependency cycle, and prevent it from returning?**

- How would you distinguish a legitimate business workflow from an incorrect compile-time dependency?
- When would you introduce an application-level orchestration service, events, or narrow ports?
- How would you enforce the new boundaries through project structure and architecture tests?

### Q13.4 [S] — Bounded Contexts and Team Ownership

**How do bounded contexts and team ownership influence SOLID decisions at module boundaries?**

- Why might two teams need separate representations of a concept even when the data appears similar?
- How can shared libraries create coordinated-release pressure or blur ownership?
- What would you share—contracts, schemas, utilities, or domain models—and what would you keep local?

### Q13.5 [L–A] — Module, Library, or Service?

**How would you decide whether a capability should become an internal module, shared library, or separately deployed service?**

- How do runtime coupling, deployment cadence, latency, consistency, resilience, and independent ownership affect the decision?
- How would you avoid introducing a distributed system merely to satisfy SRP or eliminate code duplication?
- What operational and governance responsibilities follow from choosing a service boundary?

---

## 14. Testability & SOLID

### Q14.1 [M] — Testability as a Design Signal

**How does SOLID design influence testability, and what does test difficulty reveal about an object's boundaries?**

- How do hidden dependencies, global state, direct I/O, and multiple responsibilities complicate testing?
- Why does making every dependency an interface not guarantee a testable or maintainable design?
- How would you balance isolated unit tests with integration tests that verify real wiring and behavior?

### Q14.2 [S] — Dependency Seams and Doubles

**What is a dependency seam, and how do stubs, fakes, and mocks support tests at that boundary?**

- When should you use a fake implementation rather than a strict interaction mock?
- How can excessive mocking couple tests to method calls rather than observable behavior?
- Which dependencies deserve an abstraction because they are volatile, expensive, nondeterministic, or externally owned?

### Q14.3 [S] (Scenario) — Tests Break After Harmless Refactoring

A test suite mocks nearly every collaborator and breaks after harmless internal refactoring. Developers avoid changing the class because the tests are too brittle.

**What does this reveal about the tests and the design, and how would you restructure both?**

- Which tests should verify public behavior, and which external boundaries still warrant interaction verification?
- Would a smaller set of collaborators improve the object design, or is the number of dependencies a misleading signal?
- How would you migrate incrementally while preserving confidence in existing behavior?

### Q14.4 [S] — Testing LSP Contracts

**How would you test that multiple implementations satisfy the same behavioral contract?**

- How can a shared contract-test suite verify nullability, cancellation, consistency, errors, and state transitions?
- Where should such tests live when implementations are owned by different teams?
- How would you keep tests from requiring identical implementations while still enforcing required behavior?

### Q14.5 [S] — Time, Randomness, and External State

**How would you make a class testable when it depends on the current time, random identifiers, or the file system?**

- When would `TimeProvider`, an injected generator, or a small file-system abstraction be justified?
- When is using a temporary directory or deterministic test data simpler than adding another interface?
- How would you verify that the abstraction provides real value rather than creating indirection solely for unit tests?

### Q14.6 [S] — Testing Through Public Behavior

**When should tests target a class in isolation, and when should they exercise behavior through a public API or broader integration boundary?**

- Which internal details are likely to change without changing the contract?
- How can characterization tests help stabilize legacy behavior before refactoring?
- What balance of unit, integration, contract, and end-to-end tests gives confidence without excessive duplication?

### Q14.7 [L–A] — Test Coverage vs. Design Simplicity

**How would you balance test coverage and design simplicity across a large codebase?**

- Which risks require fast isolated tests, and which require real infrastructure or system-level tests?
- How can test architecture drift toward oversized mocks and unnecessary abstractions?
- What evidence would you use to simplify a test strategy while maintaining defect detection?

---

## 15. Refactoring Toward SOLID

### Q15.1 [S] — Choosing a Refactoring

**How would you choose among Extract Class, Extract Interface, Replace Conditional with Polymorphism, and Replace Inheritance with Delegation?**

- What problem does each refactoring solve, and what problem does it not solve?
- What evidence tells you a refactoring is useful rather than merely stylistic?
- How would you preserve behavior and avoid introducing too many small abstractions?

### Q15.2 [S] — Branch by Abstraction

**What is branch by abstraction, and how can it reduce risk during legacy modernization?**

- How would you introduce a seam around an existing implementation and migrate callers gradually?
- How would you compare the old and new behavior before switching all traffic or callers?
- What cleanup is needed after the transition so the temporary abstraction does not become permanent complexity?

### Q15.3 [S] (Scenario) — Refactoring a Large Untested Class

A legacy 5,000-line class has no reliable tests and changes weekly. The team is afraid to touch it.

**What is the safest sequence for building confidence and extracting responsibilities without stopping delivery?**

- What characterization tests would you write first, and which behavior would remain difficult to characterize?
- How would you identify seams for incremental extraction?
- What changes would you avoid combining in one step?
- How would you use feature flags, adapters, or parallel validation if the behavior has high business risk?

### Q15.4 [S] — Breaking a Dependency Cycle

**How would you remove a dependency cycle between two modules while preserving the workflow that requires both modules to collaborate?**

- Would you introduce a shared abstraction, move orchestration to a higher-level module, or use an event or message?
- How would you determine which module owns the contract?
- What new coupling or complexity could each option create?

### Q15.5 [L–A] — Modernization Without a Big-Bang Rewrite

**What is your playbook for introducing SOLID improvements into a legacy system while continuing feature delivery?**

- How would you prioritize refactoring by business risk, change frequency, defect history, and delivery friction?
- Which quality gates would you add first, and how would you avoid flooding teams with thousands of existing violations?
- How would you measure whether the refactoring improves change lead time, defect rates, and operational reliability?

---

## 16. Over-Application & Limits of SOLID

### Q16.1 [S] — Recognizing Over-Engineering

**What are the signs that SOLID has been over-applied, and how would you distinguish them from a legitimately modular design?**

- What do unnecessary interfaces, multiple layers of forwarding, one-use strategies, and excessive indirection reveal—or fail to reveal—about design quality?
- How would you evaluate whether developers can understand and safely change a workflow?
- What concrete evidence would justify simplifying the design?

### Q16.2 [S] — Premature Extensibility

**How does premature extensibility differ from useful abstraction and speculative generality?**

- When does a framework or extension point encode hypothetical future requirements rather than a demonstrated need?
- How would you leave room for change without supporting scenarios that may never occur?
- What would tell you that a concrete implementation has reached the point where abstraction would be worthwhile?

### Q16.3 [S] (Scenario) — Too Many Types for One Workflow

A design follows SOLID closely but requires navigating thirty types to understand one workflow. Simple changes require editing many files, and onboarding takes weeks.

**How would you simplify the design without swinging toward a large, unstructured class?**

- Which abstractions represent meaningful policies or boundaries, and which merely forward calls?
- How would you combine responsibilities that change for the same reason while keeping volatile concerns separate?
- How would you measure improvement in comprehension and change effort after simplification?

### Q16.4 [S] (Scenario) — Strategy Classes for a Stable Conditional

Removing one stable conditional would require six small strategy classes with no independent behavior.

**Would you introduce those classes or keep the conditional? Explain the decision.**

- What signals would indicate that the variation is likely to grow or needs independent testing?
- How do discoverability, runtime configuration, and maintenance cost influence the choice?
- How would you explain why keeping the conditional is consistent with good design rather than a rejection of OCP?

### Q16.5 [S] — Concrete Dependencies and Switches

**When are concrete dependencies and switch statements appropriate, and when do they become design problems?**

- How do volatility, variation, ownership, and test requirements influence the need for an abstraction?
- When does a switch make a finite set of cases easier to reason about than polymorphism?
- What specific change history or operational requirement would cause you to revisit the design?

### Q16.6 [L–A] — Avoiding Design Dogma

**How would you prevent over-application of SOLID across an organization without discouraging good abstraction?**

- What questions should code reviews ask instead of requiring every class to have an interface?
- How would you teach trade-off reasoning and handle legitimate exceptions to guidance?
- How would you know whether the team's standards are improving code quality or merely increasing the number of types?

---

## 17. Performance & SOLID

### Q17.1 [S] — Measuring Abstraction Costs

**What runtime costs can abstractions introduce, and how would you decide whether they matter?**

- Consider allocation, virtual or interface dispatch, indirection, dependency resolution, and retained object graphs.
- Which costs might the compiler or JIT optimize away, and which can remain measurable?
- Why should you profile the real workload before removing an abstraction for performance reasons?

### Q17.2 [S] (Scenario) — Indirection in a Hot Path

DIP has introduced several layers of interfaces and decorators on a latency-sensitive path. A team suspects the indirection is hurting performance.

**What measurements would you require before changing the design, and which alternatives would you consider?**

- How would you identify dispatch cost separately from I/O, allocation, contention, or downstream latency?
- What would a representative benchmark need to include?
- If the abstraction is costly, how would you specialize the hot path without spreading infrastructure dependencies or undermining testability elsewhere?

### Q17.3 [S] (Scenario) — High Allocation Rate

A calculation creates millions of short-lived objects and causes heavy GC activity.

**How would SOLID influence your optimization choices, and what evidence would justify changing the object model?**

- How would you distinguish allocations that represent useful domain concepts from allocations caused by unnecessary wrappers or repeated transformations?
- When might a value type, pooling, batching, or a more data-oriented representation help—and when could it make the code less safe or more expensive?
- How would you benchmark and validate correctness before accepting a less obvious design?

### Q17.4 [S] — Interface Dispatch in a Hot Loop

**Profiling shows interface dispatch in a hot loop. What evidence would you require before changing the design?**

- How would you determine whether the JIT can devirtualize or inline the call?
- What would you compare: direct calls, generic constrained calls, delegates, or the existing interface design?
- How would you account for code size, maintainability, and specialization costs?

### Q17.5 [S–L] — DI Startup and Resolution Costs

**How can dependency-injection configuration affect startup time, allocation, and resolution overhead in a large application?**

- Which costs occur during registration, provider construction, scope creation, and service resolution?
- How would you measure whether DI is a genuine bottleneck rather than attributing unrelated startup work to it?
- When would simplifying registrations or composition improve performance without weakening the design?

### Q17.6 [L–A] — SOLID Under Strict Latency Requirements

**How would you balance SOLID, readability, and measurable performance requirements in a low-latency system?**

- Which areas would receive more abstraction, and which hot paths might warrant simpler or specialized code?
- How would you document and isolate performance exceptions so they do not spread through the whole design?
- What performance budget and regression checks would you use to ensure the trade-off remains justified?

---

## 18. Production Troubleshooting

### Q18.1 [S] (Scenario) — DI Activation Failure

DI activation fails at startup after a refactor, and the top-level error message does not make the underlying problem obvious.

**How would you diagnose the failure and prevent similar wiring defects?**

- How would you inspect the full exception chain, missing registrations, constructor ambiguity, and lifetime violations?
- What validation could run during startup or in a dedicated composition test?
- How would you ensure validation does not accidentally require connecting to every external dependency during service registration?

### Q18.2 [S] (Scenario) — `ObjectDisposedException` After a Lifetime Change

A service intermittently throws `ObjectDisposedException` after a dependency was shared across scopes.

**How would you trace the ownership and lifetime defect?**

- Which code created the resource, which scope owns it, and which component disposed it?
- How would a dump, logs, or targeted tracing help identify use-after-dispose behavior?
- How would you redesign ownership and test both normal completion and exception paths?

### Q18.3 [S] (Scenario) — Circular DI Registration

A circular dependency causes startup failure after two application services gain new responsibilities.

**What does the cycle reveal about the design, and how would you break it without hiding the problem behind service-locator calls?**

- How would you distinguish a real workflow dependency from an incorrect dependency direction?
- When would moving orchestration to a higher-level component or introducing a narrow event/port help?
- How would you add tests or architecture rules to prevent the cycle from returning?

### Q18.4 [S] (Scenario) — Contract Version Mismatch

A library and its consumer are deployed with incompatible contract versions, causing a runtime failure.

**How would you detect the mismatch before deployment and prevent recurrence?**

- What source- and binary-compatibility tests would be useful?
- How would you manage package versions, release notes, and staged consumer upgrades?
- When would an adapter or compatibility layer be appropriate?

### Q18.5 [S] (Scenario) — Captive Dependency in Production

A captive dependency causes stale request-specific data to appear across requests.

**How would you confirm the lifetime error and correct it?**

- What would DI scope validation detect, and why might it have been missed in the original environment?
- How would you redesign the constructor dependencies or introduce a scoped operation boundary?
- Which isolation tests would prove that data does not cross requests?

### Q18.6 [S] (Scenario) — Incorrect Decorator Ordering

A service pipeline has caching and authorization decorators. A cache key omits tenant identity, and a cache hit can return data before the caller's permissions are checked.

**How would you determine whether the failure comes from decorator order, an incomplete cache key, or both?**

- What ordering guarantees should protect authorization and sensitive output?
- How would you design cache keys and cache contents so one tenant's result cannot be returned to another?
- How would you test pipeline composition and enforce the required order in registration?

### Q18.7 [L] — Startup and Architecture Validation

**Which architecture and dependency checks would you run before production to catch SOLID-related wiring errors?**

- Which checks belong in unit tests, architecture tests, container validation, and integration tests?
- How would you keep validation fast enough to run consistently in CI?
- What kinds of runtime failures cannot be ruled out by startup validation alone?

---

## 19. Code Reading & Review

For each snippet, ask the candidate to explain the behavior, identify the relevant design pressure, propose a proportionate change, and discuss the migration or testing implications. Do not assume every conditional or concrete dependency is automatically a SOLID violation.

### Q19.1 [S] (Code) — Multiple Responsibilities

**What design risks are visible in this class, and how would you decide what to extract?**

```csharp
class OrderProcessor
{
    public void Process(Order order)
    {
        Validate(order);
        var discount = CalculateDiscount(order);
        SaveToDatabase(order);
        ChargeCard(order);
        SendEmail(order);
        LogAudit(order);
    }
}
```

- Which operations represent distinct reasons to change, and which may legitimately belong to one use case?
- How would you test the existing behavior before extraction?
- How would you handle the failure boundary if payment succeeds but a later operation fails?

### Q19.2 [S] (Code) — Conditional Logic and OCP

**Would you refactor this method to follow OCP, or keep the switch? What evidence would guide the decision?**

```csharp
decimal CalculateShipping(Order order, string country) => country switch
{
    "US" => 5m,
    "CA" => 7m,
    "UK" => 8m,
    _ => throw new NotSupportedException($"Unsupported country: {country}")
};
```

- How would you decide whether country-specific behavior is stable data or a growing family of policies?
- What would justify a strategy or provider abstraction?
- How would you handle unknown values without silently returning an incorrect result?

### Q19.3 [S] (Code) — LSP and Unsupported Behavior

**What contract problem does this hierarchy reveal, and how would you remodel it?**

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

- Which assumption does the base type make that the subtype cannot honor?
- Would a capability interface or a different abstraction be appropriate?
- How would you migrate existing callers safely?

### Q19.4 [S] (Code) — A Fat Repository Interface

**Which design problems are present in this interface, and how would you identify cohesive contracts without splitting it mechanically?**

```csharp
interface IRepository<T>
{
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

- Which operations form a coherent persistence contract, and which may belong to a unit of work, transaction abstraction, or logging system?
- Is `IRepository<T>` necessarily a problem for every application, or does its usefulness depend on the persistence model and consumer needs?
- How would you migrate existing implementations without breaking consumers?

### Q19.5 [S] (Code) — Concrete Infrastructure Dependency

**What limits testability or flexibility in this service, and what change would add meaningful value?**

```csharp
class EmailService
{
    public void Send(string to, string body)
    {
        var client = new SmtpClient("smtp.example.com");
        // Configure and send the message.
    }
}
```

- How does direct construction affect the ability to control external effects in tests?
- Would you introduce a mail-sending abstraction, an adapter, or another design, and why?
- How would you retain integration tests for the real transport?

### Q19.6 [S] (Code) — Responsibility Boundaries in Reporting

**What design concerns would you investigate in this class, and when would separating its operations be justified?**

```csharp
class ReportGenerator
{
    public void GeneratePdf(Report report) { }
    public void GenerateExcel(Report report) { }
    public void Print(Report report) { }
    public void Schedule(Report report) { }
    public void Email(Report report) { }
}
```

- Which operations generate a representation of a report, and which orchestrate delivery or scheduling?
- How do independent change drivers and concrete consumer needs guide the split?
- How would you avoid creating an interface for each method without a real capability boundary?

### Q19.7 [S] (Code) — Too Many Dependencies

**Does this constructor indicate a responsibility problem, a collaboration-heavy use case, or simply an overly large dependency list? How would you investigate?**

```csharp
class CustomerService
{
    public CustomerService(
        ICustomerRepo customerRepo,
        IOrderRepo orderRepo,
        IEmailService email,
        ISmsService sms,
        ILogger logger,
        ICache cache,
        IPaymentGateway payment,
        IShippingService shipping,
        ITaxCalculator tax,
        IInventoryService inventory,
        INotificationService notification,
        IAuditService audit,
        IMetricsService metrics,
        IConfig config)
    {
    }
}
```

- Which dependencies are used together, and which may indicate separate responsibilities?
- Would grouping parameters behind a façade improve cohesion, or merely conceal the same complexity?
- How would you refactor incrementally while preserving meaningful tests?

### Q19.8 [S] (Code) — Hidden Construction and DIP

**What makes this design difficult to substitute or test, and what would you change without introducing meaningless wrappers?**

```csharp
class Program
{
    static void Main()
    {
        var service = new OrderService();
        var result = service.Process(order);
    }
}

// OrderService internally constructs SqlConnection, SmtpClient,
// and PaymentClient instances.
```

- Which dependencies are volatile or have external side effects?
- What should the composition root construct, and which interfaces or adapters would represent genuine application needs?
- How would you handle a third-party SDK that exposes only a static API?

### Q19.9 [S] (Code) — Cache Changes Observable Semantics

**What contract is at risk, and how would you decide whether the cache belongs behind the same abstraction?**

```csharp
class CachedUserRepository : IUserRepository
{
    public User Get(int id)
    {
        if (_cache.TryGet(id, out var user))
            return user;

        var result = _inner.Get(id);
        _cache.Set(id, result, TimeSpan.FromHours(1));
        return result;
    }
}

// Assume the documented contract promises fresh data on each Get call.
```

- Why can freshness be a behavioral contract rather than an implementation detail?
- How could you change the contract or offer separate cached and fresh operations?
- How would you test invalidation and consistency requirements?

### Q19.10 [S] (Code) — Mixed Responsibilities in a Notification Interface

**Which methods belong together, which may need separate capabilities, and how would you evolve the contract?**

```csharp
interface INotificationSender
{
    void Send(Notification notification);
    Task SendAsync(Notification notification, CancellationToken ct);
    void SendBulk(IEnumerable<Notification> notifications);
    void Schedule(Notification notification, DateTimeOffset when);
    void Cancel(int id);
    void Retry(int id);
    void Log(string message);
    void Authenticate(string key);
}
```

- Which methods represent sending, scheduling, retry orchestration, logging, or credential management?
- Are sync, async, bulk, and scheduled operations necessarily separate interfaces, or could some be cohesive parts of one contract?
- How would you migrate consumers and external implementers safely?

### Q19.11 [S] (Code) — Growing Payment Switch

**Would you introduce a payment-provider abstraction here, and where would provider selection belong?**

```csharp
class PaymentProcessor
{
    public void Process(Payment payment)
    {
        switch (payment.Type)
        {
            case "CreditCard": /* process card */ break;
            case "PayPal": /* process PayPal */ break;
            case "ApplePay": /* process Apple Pay */ break;
            case "GooglePay": /* process Google Pay */ break;
            default: throw new NotSupportedException();
        }
    }
}
```

- Which provider-specific behavior is likely to change independently?
- How would you register providers, validate unsupported payment types, and preserve the shared workflow?
- What would make keeping the switch a reasonable choice?

---

## 20. Scenario-Based Interviews

These scenarios are intended for 20–40 minute discussions. Start with the main problem, ask the candidate to reason from evidence, and use the discussion points to explore trade-offs, migration, verification, and prevention. Avoid asking every follow-up mechanically; select the ones that best reveal the candidate's reasoning.

### Q20.1 [S] (Scenario) — The Order God Class

An `OrderProcessor` validates orders, calculates discounts, persists records, charges cards, sends email, and writes audit logs. It is around 2,000 lines long, changes every week, and unrelated edits frequently cause regressions.

**How would you identify its true responsibilities and refactor it incrementally while continuing delivery?**

- What evidence from change history and tests would you gather before splitting the class?
- Which responsibilities should become separate components, and which may need to stay together because they enforce a cohesive policy?
- How would you handle failure and consistency when external payment succeeds but a later operation fails?
- Which characterization and integration tests would you add first?
- How would you sequence the migration and measure whether it reduced regression risk?

### Q20.2 [S] (Scenario) — A Subtype Violates Its Contract

A `Penguin` inherits from `Bird`, but calling `Fly()` throws `NotSupportedException`. The defect appears in production because callers assume every `Bird` can fly.

**How would you correct the model and migrate existing consumers?**

- What assumption in the base contract makes the subtype unsafe?
- Would a `IFlyable` capability, a narrower hierarchy, or composition provide the clearest model?
- How would you deal with existing code that relies on the old base type?
- What contract tests and review guidance would prevent similar violations?

### Q20.3 [S] (Scenario) — A Public Interface Cannot Evolve Safely

A shared library interface is implemented by multiple services and external consumers. Adding a required member would break many implementations, but the new capability is needed.

**How would you evolve the contract and manage adoption over time?**

- Would you add a capability interface, default implementation, adapter, or new versioned contract?
- What behavioral and compatibility risks remain for each option?
- How would you track adoption, deprecate the old contract, and support consumers with long release cycles?

### Q20.4 [S] (Scenario) — Shared State Breaks Under Load

A singleton contains mutable state. Under load, users intermittently receive inconsistent results; restarting the process temporarily hides the symptoms.

**How would you prove whether the problem is unsafe shared state, cache invalidation, a lifetime error, or another concurrency issue?**

- What trace, dump, or targeted instrumentation would you collect?
- When would immutability, locking, partitioning, or redesign be appropriate?
- How would you prevent the problem structurally and test the fix under concurrent access?

### Q20.5 [S] (Scenario) — Too Many Interfaces

A team introduces an interface for every class, including DTOs and immutable value objects. The codebase now has hundreds of single-implementation interfaces and requires many files to understand one workflow.

**How would you distinguish valuable boundaries from unnecessary abstraction and simplify the design safely?**

- Which interfaces represent actual variation, external dependencies, consumer-owned contracts, or useful test seams?
- Which are only mirroring a concrete type without adding flexibility or protecting a boundary?
- How would you remove unnecessary indirection without breaking callers or deleting genuinely useful contracts?

### Q20.6 [S] (Scenario) — A Remote Dependency Looks Local

A remote service is hidden behind an interface that looks like a local repository. Callers assume calls are fast and reliable, and they do not consider timeouts, partial failure, or cancellation.

**How would you redesign the boundary so remote behavior is represented honestly without coupling the entire application to transport details?**

- Which failure, latency, consistency, and cancellation semantics need to be explicit?
- How would you separate application policy from HTTP or messaging implementation details?
- What would you do with existing callers of the local-looking interface?
- How would you test compatibility and failure handling during the transition?

### Q20.7 [S] (Scenario) — Mock-Heavy Tests Block Refactoring

Tests mock nearly every collaborator and break after harmless implementation changes. Developers avoid making improvements because the test suite is brittle.

**How would you redesign the tests and the underlying object boundaries without losing confidence in behavior?**

- Which tests are coupled to implementation details rather than observable contracts?
- What should remain mocked, and what could use a fake or a real integration dependency?
- Would reducing the number of collaborators improve cohesion, or is the number itself misleading?
- How would you migrate tests incrementally while retaining coverage of important failure cases?

### Q20.8 [S] (Scenario) — ORM Requirements vs. Domain Invariants

The domain model has private setters, value objects, and no public parameterless constructors. The ORM cannot map it without adding workarounds that risk weakening the invariants.

**What options would you evaluate, and how would you preserve the domain model's correctness?**

- Can the ORM map the required members through supported constructors, backing fields, or configuration without making the domain API public and mutable?
- When would a separate persistence model be justified, and what mapping and maintenance cost would it introduce?
- How would you handle invalid or legacy persisted data during materialization?
- What performance measurements would guide the choice between direct mapping and a separate model?

### Q20.9 [S] (Scenario) — Business Logic Is Duplicated Across Applications

Business rules are duplicated across an API, background worker, and desktop client. Each implementation has drifted, and fixes do not reach every consumer at the same time.

**How would you determine which rules should have a single authoritative owner and reduce drift without forcing every application into the same deployment model?**

- Which rules must be enforced on a server boundary, and which client-side checks exist mainly for usability?
- When would a shared library help, and when would versioned service contracts or generated clients be safer?
- How would you test and monitor consistency while consumers migrate at different rates?

### Q20.10 [S] (Scenario) — Circular Modules

A modular monolith has circular project dependencies between Sales, Billing, and Shipping. The cycle is partly caused by services calling each other to coordinate a business workflow.

**How would you determine ownership and remove the compile-time cycle without breaking the workflow?**

- What should own the orchestration, and which module should define each contract?
- When would a higher-level application service, event, or port be appropriate?
- How would you prevent another cycle through a shared “common” module?
- Which architecture tests would keep the dependency graph acyclic?

### Q20.11 [S] (Scenario) — Decorator Pipeline Leaks Data

A notification pipeline has authorization, caching, retries, metrics, and logging decorators. Under certain requests, one tenant receives data cached for another tenant.

**How would you identify whether the failure comes from ordering, cache-key design, or a broken contract, and how would you prevent recurrence?**

- How should authorization, tenant context, cache lookup, and protected response handling interact?
- What must a cache key include, and what data should never be shared across security boundaries?
- How would you test the composed pipeline rather than only the individual decorators?
- How would you encode required ordering in configuration or registration so it cannot be changed accidentally?

### Q20.12 [S] (Scenario) — SOLID Principles Become Dogma

A team requires every class to have an interface, every conditional to become polymorphism, and each method to have its own class. Simple changes now require editing many files, and onboarding is slow.

**How would you reset the team's design standards without swinging toward an unstructured codebase?**

- Which abstractions would you keep, remove, or defer until real variation appears?
- How would you frame code-review guidance around change pressure, cohesion, ownership, and evidence rather than a checklist?
- How would you help the team identify both over-engineering and under-engineering?
- How would you measure whether the simplification improves comprehension, delivery lead time, and defect rates?

### Q20.13 [L] (Scenario) — Modernizing a Legacy System Under Delivery Pressure

A legacy system violates several SOLID principles. Leadership wants a rewrite, but product delivery cannot stop and the team has limited test coverage.

**How would you plan a modernization program that reduces risk incrementally rather than starting a big-bang rewrite?**

- How would you establish characterization tests, identify high-risk change areas, and prioritize boundaries for extraction?
- Which improvements would you deliver first, and what would you intentionally leave alone?
- How would you budget modernization alongside product commitments and communicate the trade-offs to leadership?
- Which metrics would show progress in change lead time, production defects, release confidence, and operational reliability?

### Q20.14 [A] (Scenario) — Public SDK Extension Governance

You are designing a public SDK with extension points used by consumers across multiple major versions. Consumer implementations sometimes violate the intended behavioral contract, while changes to the SDK risk breaking their code.

**How would you design, version, document, and govern extension points that must remain usable over many years?**

- How would you choose between interfaces, abstract classes, delegates, and composition?
- How would you document and test behavioral contracts so consumer-written implementations remain substitutable?
- How would you evolve contracts, deprecate old extension points, and provide adapters or compatibility tests?
- What checks and support policies would prevent accidental breaking changes while still allowing the SDK to evolve?

---

*End of question bank.*
