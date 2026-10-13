# SOLID Principles & Design — Interview Question Bank

**Purpose:** A curated, interview-ready question bank covering the SOLID principles and their practical application in real codebases. Questions are organized by topic, progress from fundamentals to architect-level reasoning, and include realistic scenario-based questions with structured follow-ups. Main questions are independently understandable; follow-ups explore depth, trade-offs, failure modes, and production implications.

**How to use:** Levels indicate the depth of reasoning expected — [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Questions marked **(Scenario)** describe a realistic engineering situation. Questions marked **(Code)** include a snippet to read and critique. Short alternatives are optional, more conversational ways to open the same topic.

---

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

**Q1.1 [J]** What does SOLID stand for, and what problem was each principle introduced to address?

- **Q1.1.1:** Which principle is the hardest to apply correctly in practice, and why?
- **Q1.1.2:** Which one is most often misunderstood or reduced to a slogan?

**Q1.2 [J–M]** Is SOLID a set of rules or a set of guidelines?

- **Q1.2.1:** What happens in a codebase when a team treats them as rules rather than heuristics?
- **Q1.2.2:** Give an example of a situation where following a SOLID principle literally would make the design worse.

**Q1.3 [M]** What problem was SOLID originally introduced to solve, and what problem does it not solve?

**Q1.4 [M]** Which SOLID principles reinforce each other, and which ones are most often in tension?

- **Q1.4.1:** Give a concrete example of two principles pulling in opposite directions on the same design decision.

**Q1.5 [M]** Which SOLID principle is violated most often in real codebases you've seen, and why?

**Q1.6 [S]** When does applying SOLID make a system worse rather than better?

- **Q1.6.1:** Give a concrete example from your experience.

**Q1.7 [L]** How would you teach SOLID to a team without it becoming dogma?

- **Q1.7.1:** What would you emphasize, and what would you de-emphasize, compared to how SOLID is usually presented?

---

## 2. Single Responsibility Principle (SRP)

**Q2.1 [J]** What does the Single Responsibility Principle say, and what does "one reason to change" actually mean?

- **Q2.1.1:** What counts as a "reason" in this context?

**Q2.2 [M]** How do you identify the responsibilities of a class?

- **Q2.2.1:** What signals in the code tell you a class has more than one responsibility?

**Q2.3 [M]** Can a large class satisfy SRP, and can a small class violate it?

- **Q2.3.1:** What's the difference between responsibility and method count?

**Q2.4 [M]** What is a god class, and how would you recognize one before it becomes a problem?

**Q2.5 [S]** How do business actors help identify class responsibilities?

- **Q2.5.1:** Give an example where two different actors share a class, and explain what breaks when their requirements diverge.

**Q2.6 [S]** What is divergent change, and how does it relate to SRP?

**Q2.7 [S]** What is shotgun surgery, and how does it relate to SRP?

- **Q2.7.1:** How are divergent change and shotgun surgery different failure modes of the same underlying problem?

**Q2.8 [S]** How do you separate business logic from persistence, presentation, and infrastructure concerns?

- **Q2.8.1:** Where does orchestration belong — in the domain, in an application service, or somewhere else?

**Q2.9 [S] (Scenario)** An `OrderProcessor` validates an order, calculates discounts, saves it to the database, charges a card, writes audit logs, and sends email. Which responsibilities and change actors are present, and how would you refactor it?

- **Q2.9.1:** What would you deliberately keep together, and why?
- **Q2.9.2:** What if two of those responsibilities always change together in practice?
- **Q2.9.3:** What tests would you write first before splitting the class?

**Q2.10 [S] (Scenario)** A 2,000-line class changes every week, and every change risks breaking something unrelated. How would you refactor it incrementally?

- **Q2.10.1:** What tests do you need before starting?
- **Q2.10.2:** How do you sequence the change without stopping delivery?

**Q2.11 [L]** How do you decide whether a class has too many responsibilities?

- **Q2.11.1:** What evidence would you collect before making that call?

**Q2.12 [A]** How do you establish SRP boundaries across a large system with many teams?

- **Q2.12.1:** How do you prevent boundaries from drifting as teams change?

---

## 3. Open/Closed Principle (OCP)

**Q3.1 [J]** What does the Open/Closed Principle say, and what does "open for extension, closed for modification" mean in practice?

**Q3.2 [M]** How do you extend behavior without modifying existing code, and what mechanisms in C# enable this?

**Q3.3 [M]** Does OCP mean existing code must never change?

- **Q3.3.1:** What is the intent behind the principle, and how does that intent differ from a literal reading?

**Q3.4 [M]** When is polymorphism preferable to conditional logic, and when is a `switch` compatible with OCP?

**Q3.5 [S]** What is a speculative extension point, and why is it harmful?

- **Q3.5.1:** How would you detect one during code review?
- **Q3.5.2:** What's the difference between OCP and speculative generality?

**Q3.6 [S] (Scenario)** A payment service contains a growing `switch` over provider names, and new providers arrive monthly. How would you redesign it?

- **Q3.6.1:** Where would provider selection belong after the refactor?
- **Q3.6.2:** What happens to the existing tests?
- **Q3.6.3:** What signals tell you to make this change now versus later?

**Q3.7 [S] (Scenario)** A stable tax calculation has three fixed categories represented by a `switch` expression, and a teammate wants to replace it with polymorphism. Would you make the change?

- **Q3.7.1:** What signals would tell you the abstraction is worth introducing?

**Q3.8 [L]** How do you decide when a class should be open for extension?

- **Q3.8.1:** What evidence tells you a change is actually coming, versus what you're just anticipating?

**Q3.9 [A] (Scenario)** You are designing a public SDK where extension points must remain stable and versioned across many releases. How do you decide which extension points to expose, and how do you keep them stable?

---

## 4. Liskov Substitution Principle (LSP)

**Q4.1 [J]** What does the Liskov Substitution Principle say, and what does "substitutable" mean?

**Q4.2 [M]** What makes a subtype behaviorally substitutable for its base type?

- **Q4.2.1:** Is substitutability just about matching method signatures? What else does it require?

**Q4.3 [M]** What are preconditions and postconditions, and how do they interact with inheritance?

**Q4.4 [M]** Can a derived class strengthen a precondition, weaken a postcondition, or throw a more general exception than the base declares?

- **Q4.4.1:** What about returning null when the base contract never does?

**Q4.5 [M]** What is the rectangle-square problem, and how would you model it correctly?

**Q4.6 [S]** Why does throwing `NotSupportedException` from an implemented interface member often indicate an LSP violation?

- **Q4.6.1:** When is throwing `NotSupportedException` actually acceptable?

**Q4.7 [S] (Scenario)** A `Penguin` inherits from `Bird` but `Fly()` throws `NotSupportedException`. How would you remodel the hierarchy?

- **Q4.7.1:** What about a `Duck` that swims, or a `Sparrow` that flies?
- **Q4.7.2:** How would you evolve the design without breaking existing callers?

**Q4.8 [S] (Scenario)** A repository subtype adds caching and may return stale data while the base contract implies current data. Is this subtype substitutable?

- **Q4.8.1:** How should the contract or the design change?
- **Q4.8.2:** What if callers genuinely cannot handle staleness?

**Q4.9 [S]** How can nullability break LSP?

- **Q4.9.1:** What about mutable collections?
- **Q4.9.2:** What about exceptions thrown by an override?
- **Q4.9.3:** What about side effects the base contract doesn't mention?

**Q4.10 [S] (Scenario)** One implementation of an interface ignores `CancellationToken`, and another throws `OperationCanceledException` after committing data. How would you define a substitutable cancellation contract?

- **Q4.10.1:** How would you enforce it across implementations?
- **Q4.10.2:** What tests would you write?

**Q4.11 [S]** What are the invariants of a base class, and who is responsible for maintaining them across a hierarchy?

**Q4.12 [S]** How does array covariance in C# relate to LSP?

- **Q4.12.1:** What hazard does array covariance create at runtime?

**Q4.13 [S]** Can a subclass override `Equals` in a way that breaks LSP?

- **Q4.13.1:** Give an example of a broken equality implementation that violates substitutability.

**Q4.14 [L]** How would you enforce behavioral subtyping across a codebase?

- **Q4.14.1:** What tests would you write to catch LSP violations between a base and its subtypes?

**Q4.15 [A] (Scenario)** You publish a public SDK where consumers write their own subclasses. How do you govern LSP expectations so consumers don't create broken subtypes?

---

## 5. Interface Segregation Principle (ISP)

**Q5.1 [J]** What does the Interface Segregation Principle say, and what is a fat interface?

**Q5.2 [M]** What makes an interface cohesive?

- **Q5.2.1:** How would you split a bloated interface without creating fragmentation?

**Q5.3 [M]** Who should own an interface — the consumer or the implementation?

- **Q5.3.1:** Why does the ownership decision matter for ISP?

**Q5.4 [M]** What is the difference between applying ISP and simply creating many small interfaces?

- **Q5.4.1:** When does splitting interfaces go too far?

**Q5.5 [S] (Scenario)** An `IReportService` requires PDF export, Excel export, printing, scheduling, and email delivery, but most implementations support only two of those operations. How would you redesign the interfaces?

- **Q5.5.1:** How would you migrate existing implementations?
- **Q5.5.2:** What if it's a public interface with external implementers?

**Q5.6 [S] (Scenario)** An interface has ten methods but most implementations use only three, and consumers mock the whole interface in tests. What's wrong with the design, and how would you split it?

- **Q5.6.1:** What happens to the tests after the split?

**Q5.7 [S] (Scenario)** A shared library interface is implemented by twenty services, and adding one member would break all of them. How would ISP, contract versioning, and adapters reduce the impact?

- **Q5.7.1:** What about default interface members as an alternative?

**Q5.8 [S]** What is interface fragmentation, and how would you detect it?

- **Q5.8.1:** How would you fix a fragmented interface landscape?

**Q5.9 [S]** What is interface-per-class design, and when is it justified versus when is it a smell?

**Q5.10 [S] (Scenario)** A team adds an interface for every class, including immutable value objects and DTOs, resulting in 500 single-implementation interfaces. Which would you keep, which would you remove, and how would you introduce the change?

- **Q5.10.1:** What's the actual cost of the current approach beyond visual noise?

**Q5.11 [L]** What's your rule for when a class should implement multiple interfaces?

**Q5.12 [A]** How do you manage interface contracts across many teams and services over time?

---

## 6. Dependency Inversion Principle (DIP)

**Q6.1 [J]** What does the Dependency Inversion Principle say, and what is a high-level versus low-level module?

**Q6.2 [M]** What does "depend on abstractions, not on concretions" mean, and what's the alternative?

**Q6.3 [M]** What is the difference between DIP, dependency injection, and inversion of control?

- **Q6.3.1:** Can you apply one without the others? Give an example of each combination.

**Q6.4 [M]** Can depending on an interface still violate DIP?

- **Q6.4.1:** Give an example of an interface dependency that violates the spirit of DIP.

**Q6.5 [M]** When is depending directly on a concrete type appropriate?

- **Q6.5.1:** What signals tell you that you actually need to invert?

**Q6.6 [M]** What is a composition root, and what belongs there?

- **Q6.6.1:** What doesn't belong in a composition root?

**Q6.7 [S] (Scenario)** A controller directly creates `SqlConnection`, `SmtpClient`, and a payment SDK client, and tests can't run without a database and an SMTP server. How would you invert these dependencies?

- **Q6.7.1:** How would you avoid creating meaningless wrapper interfaces?
- **Q6.7.2:** What if the SDK only exposes a static API?
- **Q6.7.3:** How would you test without the SDK after the refactor?

**Q6.8 [S] (Scenario)** Business code calls `IServiceProvider.GetRequiredService<T>()` based on runtime conditions. How would you replace this service-locator design?

- **Q6.8.1:** What's the impact on testability?
- **Q6.8.2:** What if the type is genuinely chosen at runtime based on data?

**Q6.9 [S]** Why is injecting `IServiceProvider` into business logic usually a design smell, and when is it acceptable?

**Q6.10 [S] (Scenario)** A service has fourteen constructor dependencies, and every change touches the constructor. Would parameter grouping solve the problem, or does the class need different responsibility boundaries?

- **Q6.10.1:** How would you decide between the two?
- **Q6.10.2:** How would you handle the existing tests during the change?

**Q6.11 [S]** What is a stable dependency versus a volatile dependency, and why does the direction of the dependency matter?

**Q6.12 [S]** What is the difference between an abstract dependency and a concrete dependency in a layered architecture?

- **Q6.12.1:** Where should each type of dependency live?

**Q6.13 [L]** How do you decide when to introduce an abstraction for a dependency?

**Q6.14 [A]** How do you govern DIP across a large system with many teams and services?

---

## 7. SOLID Interactions & Trade-offs

**Q7.1 [M]** How do OCP and DIP reinforce each other?

- **Q7.1.1:** What about LSP and ISP?

**Q7.2 [S]** Which SOLID principles can conflict?

- **Q7.2.1:** Give a concrete example of a design decision where two principles pull in opposite directions.
- **Q7.2.2:** How would you resolve the conflict?

**Q7.3 [S]** How does SRP interact with DRY?

- **Q7.3.1:** When do SRP and DRY genuinely conflict?

**Q7.4 [S]** How does OCP interact with simplicity?

- **Q7.4.1:** When does applying OCP lead to over-engineering?

**Q7.5 [S]** How does ISP interact with cohesion?

- **Q7.5.1:** When does interface splitting reduce cohesion rather than improve it?

**Q7.6 [S]** How does DIP interact with performance?

- **Q7.6.1:** When does indirection cost too much?

**Q7.7 [S]** Which two principles are most often in tension in real codebases, and why?

**Q7.8 [L]** How do you decide which principle takes priority when two conflict?

**Q7.9 [A]** How do you document principled exceptions to SOLID in a codebase so future readers understand why a rule was bent?

---

## 8. Type Choices for SOLID in C#

**Q8.1 [M]** When should a C# design use an interface, an abstract class, a delegate, or a concrete class?

- **Q8.1.1:** What does each option enable that the others don't?
- **Q8.1.2:** What does each option cost?

**Q8.2 [S]** How do covariance and contravariance relate to LSP?

- **Q8.2.1:** Give an example of each from the BCL.

**Q8.3 [S]** When would you use a generic constraint instead of an interface?

- **Q8.3.1:** What's the trade-off compared to an interface-based design?

**Q8.4 [S]** When would you use a record instead of a class for a domain concept, and how does that choice affect substitutability?

**Q8.5 [S]** When would you use a struct instead of a class, and how does that choice affect polymorphism?

**Q8.6 [S]** How does the `sealed` keyword affect LSP and OCP?

- **Q8.6.1:** When would you seal a class that consumers might want to extend?

**Q8.7 [S]** How do default interface members affect SOLID?

- **Q8.7.1:** What problems do they solve?
- **Q8.7.2:** What problems do they create?

**Q8.8 [L]** How do you choose between an interface, an abstract class, and a delegate when designing a new abstraction?

---

## 9. Dependency Injection & Composition

**Q9.1 [M]** What are the three standard DI lifetimes, and what risk is attached to each one?

**Q9.2 [S]** What is a captive dependency, and what's the symptom in production?

- **Q9.2.1:** How would you detect a captive dependency at startup rather than in production?

**Q9.3 [S] (Scenario)** A singleton service receives a scoped `DbContext` through constructor injection, and data is stale across requests. What failure modes can occur, and how would you correct the lifetime design?

- **Q9.3.1:** What's the correct pattern when a singleton genuinely needs scoped work?

**Q9.4 [S] (Scenario)** A `BackgroundService` directly injects a scoped repository. It works in tests but misbehaves in production. How should scopes and disposal be handled?

- **Q9.4.1:** What if the work is long-running?
- **Q9.4.2:** What if the work fails halfway through?

**Q9.5 [S] (Scenario)** Two application services depend on each other, causing a circular DI registration failure. What responsibility or workflow problem does this reveal, and how would you break the cycle?

- **Q9.5.1:** What if the cycle is inherent to the domain?

**Q9.6 [S]** What is a service locator, and why is it often considered an anti-pattern?

- **Q9.6.1:** When might it be acceptable?

**Q9.7 [S]** How do you handle environment-specific composition and feature-flagged implementations in a DI container?

**Q9.8 [S]** How would you validate a DI graph at startup, and what would you check?

**Q9.9 [L]** What's your team's DI convention for lifetimes and scoping?

**Q9.10 [A]** How do you design a composition root for a large multi-module application with many teams?

---

## 10. Decorators, Middleware & Cross-Cutting Concerns

**Q10.1 [M]** What is a decorator, and how does it relate to SOLID?

**Q10.2 [S]** When are decorators preferable to adding logging, caching, retries, or authorization directly to a service?

- **Q10.2.1:** What's the cost of a decorator-based approach?
- **Q10.2.2:** What ordering concerns arise when you stack several decorators?

**Q10.3 [S] (Scenario)** A notification pipeline requires logging, retry, metrics, authorization, and caching. How would decorators or middleware preserve SRP across these concerns?

- **Q10.3.1:** What order should the decorators run in?
- **Q10.3.2:** How would you test each independently?
- **Q10.3.3:** What about a decorator that needs to run on both sync and async paths?

**Q10.4 [S]** What's the difference between a decorator and a middleware?

- **Q10.4.1:** When would you pick each?

**Q10.5 [S]** How would you apply a cross-cutting concern to a sealed third-party type you cannot modify?

**Q10.6 [L]** Which cross-cutting concerns belong in infrastructure, which in decorators, and which in the domain?

**Q10.7 [A] (Scenario)** You are designing a pipeline that allows teams to add cross-cutting behavior without modifying the core code. How would you structure the extension points?

---

## 11. Contract Evolution & Versioning

**Q11.1 [S]** What is a backward-compatible change to an interface, and what counts as a breaking change?

**Q11.2 [S]** How do default interface members help with versioning?

- **Q11.2.1:** What are their limitations, both at runtime and for consumers?

**Q11.3 [S]** How does semantic versioning relate to SOLID?

**Q11.4 [S] (Scenario)** You need to deprecate a public method while giving consumers time to migrate. How would you sequence the deprecation, and how do you track adoption?

- **Q11.4.1:** When is it safe to remove the old method?

**Q11.5 [S]** What is an adapter for a contract change, and when would you introduce one?

**Q11.6 [S]** What is a versioned interface, and when would you use one instead of evolving the existing interface in place?

**Q11.7 [L]** What's your deprecation and migration policy for a public interface?

**Q11.8 [A] (Scenario)** You own a public SDK across multiple versions with external consumers. How do you evolve interfaces without breaking consumers who cannot upgrade on your schedule?

---

## 12. Architectural Dependency Direction

**Q12.1 [S]** What is the dependency rule in Clean Architecture, and what does it protect?

**Q12.2 [S]** What is policy-mechanism separation, and how does it apply to object and module design?

**Q12.3 [S]** What are ports and adapters, and how do they relate to DIP?

**Q12.4 [S]** What is framework isolation, and why does it matter for long-term maintainability?

**Q12.5 [S]** What is persistence ignorance, and why is it valuable?

**Q12.6 [S] (Scenario)** How would you keep domain code independent of infrastructure when the ORM requires public setters and a parameterless constructor?

- **Q12.6.1:** What are the trade-offs of introducing a separate persistence model?

**Q12.7 [S] (Scenario)** An external API client mixes transport, retries, authentication, mapping, and domain decisions, and failures are hard to reason about. How would you separate these responsibilities?

- **Q12.7.1:** How would you preserve failure semantics through the separation?
- **Q12.7.2:** What would the new design look like?

**Q12.8 [L]** How do you enforce dependency direction across a large codebase?

**Q12.9 [A]** How do you balance domain purity against framework and infrastructure requirements that cannot be changed?

---

## 13. SOLID at Module and Service Boundaries

**Q13.1 [S]** How does SRP apply at the module level and at the service level?

**Q13.2 [S]** Is a microservice automatically compliant with SRP because it's small?

- **Q13.2.1:** What else matters beyond size?

**Q13.3 [S] (Scenario)** Business rules are duplicated across an API, a background worker, and a desktop client. Where should the high-level policy live, and which dependencies should point toward it?

- **Q13.3.1:** How would you consolidate without a rewrite?
- **Q13.3.2:** What about a client that cannot use the shared library?

**Q13.4 [S] (Scenario)** A modular monolith has circular project references between Sales, Billing, and Shipping. How would you identify ownership boundaries and reverse the dependencies?

- **Q13.4.1:** What if the cycle exists because of a legitimate workflow?
- **Q13.4.2:** How would you enforce the new boundaries going forward?

**Q13.5 [S] (Scenario)** A company splits every responsibility into a separate microservice to follow SRP, and operations become complex, latency increases, and coupling grows. What operational and coupling problems result, and what would you have done instead?

**Q13.6 [S]** What is a bounded context, and how does it relate to SRP at the architectural level?

**Q13.7 [S]** How do team ownership boundaries influence SOLID design decisions?

**Q13.8 [L]** How do you decide what becomes a module, what becomes a service, and what becomes a shared library?

**Q13.9 [A]** How do you govern SOLID principles across an organization with many teams and services?

---

## 14. Testability & SOLID

**Q14.1 [M]** How does SOLID design affect testability?

**Q14.2 [S]** What is a dependency seam, and how does DIP create one?

**Q14.3 [S]** Why can excessive mocking indicate poor responsibility boundaries?

- **Q14.3.1:** What would you change about the design to reduce the mocking?

**Q14.4 [S] (Scenario)** Unit tests mock every collaborator and break after harmless internal refactoring, and developers avoid touching the class as a result. What does this indicate about test boundaries and about the design?

- **Q14.4.1:** How would you restructure both the tests and the object boundaries?
- **Q14.4.2:** What would you change first?

**Q14.5 [S]** What is the difference between testing behavior and testing implementation, and how does SOLID affect the choice?

**Q14.6 [S] (Scenario)** A class has many dependencies, all expressed as interfaces, but there are fifteen of them. How would you test it?

- **Q14.6.1:** Does the number of interfaces change the test strategy?

**Q14.7 [S]** How do you test for LSP violations between a base type and its subtypes?

- **Q14.7.1:** What tests would you write, and where would they live?

**Q14.8 [S]** What is a characterization test, and when would you write one?

**Q14.9 [L]** What's your rule for when a class should be testable in isolation versus when tests should go through a public API?

**Q14.10 [A]** How do you balance test coverage against design simplicity in a large codebase?

---

## 15. Refactoring Toward SOLID

**Q15.1 [S]** What is Extract Class, and when would you apply it?

**Q15.2 [S]** What is Replace Conditional with Polymorphism, and when would you avoid it?

**Q15.3 [S]** What is Replace Inheritance with Delegation, and when would you apply it?

**Q15.4 [S]** What is Extract Interface, and when is it the wrong move?

**Q15.5 [S]** What is branch by abstraction, and how does it help with legacy modernization?

**Q15.6 [S] (Scenario)** A legacy 5,000-line class has no tests and changes weekly, and the team is afraid to touch it. What is the safest sequence for characterization testing and incremental extraction?

- **Q15.6.1:** What are the risks of the sequence you chose?
- **Q15.6.2:** How would you sequence the change without stopping delivery?

**Q15.7 [S] (Scenario)** You need to introduce SOLID design into legacy code without a large rewrite. What is the first step, and what would you avoid?

**Q15.8 [S] (Scenario)** Two modules have a dependency cycle, and you need to remove it. What are your options, and what does each cost?

**Q15.9 [L]** What's your playbook for modernizing a legacy system incrementally?

**Q15.10 [A]** How do you govern SOLID refactoring across a large codebase with many teams?

---

## 16. Over-Application & Limits of SOLID

**Q16.1 [S]** What are the common signs that SOLID has been over-applied?

- **Q16.1.1:** Give three concrete signals you'd look for.

**Q16.2 [S]** What is excessive indirection, and how would you detect it?

**Q16.3 [S]** What is premature extensibility, and how does it differ from speculative generality?

**Q16.4 [S] (Scenario)** A design follows all five principles but requires navigating thirty types to understand one workflow, and new developers take weeks to onboard. How would you simplify it?

- **Q16.4.1:** What would you keep?
- **Q16.4.2:** How would you avoid over-correcting into an under-engineered design?

**Q16.5 [S] (Scenario)** Removing a conditional would require six tiny strategy classes with no independent behavior. Which design is clearer and easier to change?

- **Q16.5.1:** What signals tell you to keep the conditional?

**Q16.6 [S] (Scenario)** A codebase has a mock-heavy architecture where every test mocks twenty collaborators. What's wrong, and how would you fix it?

**Q16.7 [S]** What are the limits of SOLID as design guidance, and when does it stop helping?

**Q16.8 [S]** When should simplicity take precedence over a theoretically more SOLID design?

- **Q16.8.1:** Give a concrete example.

**Q16.9 [S]** When is a concrete dependency appropriate, and when would DIP be overkill?

**Q16.10 [S]** When is a `switch` the right answer instead of polymorphism?

- **Q16.10.1:** What signals tell you to keep it?

**Q16.11 [S]** When is inheritance the right call, and when is it wrong?

**Q16.12 [L]** How would you identify over-engineering during a code review, and what questions would you ask the author?

**Q16.13 [A]** How do you prevent over-application of SOLID across an organization without suppressing legitimate abstraction?

---

## 17. Performance & SOLID

**Q17.1 [S]** What performance costs do abstractions introduce?

- **Q17.1.1:** Consider virtual dispatch, allocation, indirection, and DI resolution.

**Q17.2 [S] (Scenario)** DIP introduces indirection on a performance-critical path, and every request now goes through three interfaces. What measurements would guide the decision to keep or remove the abstraction?

- **Q17.2.1:** What alternatives exist?

**Q17.3 [S] (Scenario)** A calculation creates millions of small class instances and causes heavy GC pressure. How would SOLID principles influence your design decisions here?

- **Q17.3.1:** When would you sacrifice a principle for performance?
- **Q17.3.2:** What evidence would justify that sacrifice?

**Q17.4 [S] (Scenario)** Profiling shows interface dispatch inside a hot loop. What evidence would you require before changing the design?

**Q17.5 [S]** How do DI startup and resolution costs affect a large application, and how would you measure them?

**Q17.6 [L]** How do you balance SOLID against performance in a system with strict latency requirements?

**Q17.7 [A]** How do you decide where abstractions add value versus where they add cost?

---

## 18. Production Troubleshooting

**Q18.1 [S] (Scenario)** DI activation fails at startup after a refactor, and the error message is unhelpful. How would you diagnose it?

- **Q18.1.1:** How would you prevent this class of failure in the future?
- **Q18.1.2:** What startup validation would you add?

**Q18.2 [S] (Scenario)** A service intermittently throws `ObjectDisposedException` after a lifetime refactor. What lifetime defect is likely?

- **Q18.2.1:** How would you trace ownership to confirm it?

**Q18.3 [S] (Scenario)** A circular DI registration causes startup failure. What does it reveal about the design, and how would you break the cycle?

**Q18.4 [S] (Scenario)** A contract version mismatch between a library and a consumer causes a runtime failure. How would you detect this before deployment, and how would you prevent it?

**Q18.5 [S] (Scenario)** A captive dependency causes stale data to appear across requests in production. What's the symptom, how would you detect it at startup, and how would you fix it?

**Q18.6 [S] (Scenario)** A decorator chain is ordered incorrectly, causing caching to happen before authorization and one user to see another user's cached data. How would you detect the misordering, and how would you enforce the correct order going forward?

- **Q18.6.1:** How would you test for this class of bug?

**Q18.7 [L]** What startup validation would you add to catch SOLID-related wiring mistakes before they reach production?

---

## 19. Code Reading & Review

For each snippet: state what the code does, identify which SOLID principles are violated, and describe how you would fix it.

**Q19.1 [S] (Code)** What SOLID principles does this violate, and how would you refactor it?

```csharp
class OrderProcessor {
    public void Process(Order o) {
        Validate(o);
        var discount = CalculateDiscount(o);
        SaveToDatabase(o);
        ChargeCard(o);
        SendEmail(o);
        LogAudit(o);
    }
}
```

- **Q19.1.1:** Which responsibilities could legitimately stay together?

**Q19.2 [S] (Code)** What SOLID principle is at stake here, and how would you decide whether to change the design?

```csharp
public decimal CalculateShipping(Order o, string country) {
    switch (country) {
        case "US": return 5m;
        case "CA": return 7m;
        case "UK": return 8m;
        // ... 40 more cases added over time
    }
}
```

- **Q19.2.1:** What signals tell you to refactor this versus leave it alone?

**Q19.3 [S] (Code)** Which SOLID principle does this violate, and how would you remodel it?

```csharp
class Bird { public virtual void Fly() { } }
class Penguin : Bird { public override void Fly() => throw new NotSupportedException(); }
```

- **Q19.3.1:** How would you evolve the hierarchy without breaking existing callers?

**Q19.4 [S] (Code)** Which SOLID principles are violated here, and how would you redesign the interface?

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

- **Q19.4.1:** Which methods belong together, and which don't?

**Q19.5 [S] (Code)** What SOLID principle does this violate, and how would you fix it?

```csharp
class EmailService {
    public void Send(string to, string body) {
        var smtp = new SmtpClient("smtp.example.com");
        // ...
    }
}
```

- **Q19.5.1:** How would you make this testable without an SMTP server?

**Q19.6 [S] (Code)** Which SOLID principle is violated here, and how would you redesign it?

```csharp
class ReportGenerator {
    public void GeneratePdf(Report r) { }
    public void GenerateExcel(Report r) { }
    public void Print(Report r) { }
    public void Schedule(Report r) { }
    public void Email(Report r) { }
}
```

**Q19.7 [S] (Code)** Which SOLID principles are involved in this constructor, and what would you change?

```csharp
class CustomerService {
    public CustomerService(
        ICustomerRepo repo, IOrderRepo orderRepo, IEmailService email,
        ISmsService sms, ILogger logger, ICache cache, IPaymentGateway pay,
        IShippingService ship, ITaxCalculator tax, IInventoryService inv,
        INotificationService notif, IAuditService audit, IMetricsService metrics,
        IConfig config) { }
}
```

- **Q19.7.1:** Would grouping these parameters into a façade help, or is the class itself the problem?

**Q19.8 [S] (Code)** What SOLID principle is violated here, and how would you fix it without introducing meaningless wrappers?

```csharp
class Program {
    static void Main() {
        var service = new OrderService();
        var result = service.Process(order);
    }
}
// OrderService internally does: new SqlConnection(), new SmtpClient(), new PaymentClient()
```

- **Q19.8.1:** What if the SDK is static and cannot be wrapped cleanly?

**Q19.9 [S] (Code)** Which SOLID principle is at risk here, and how should the contract or design change?

```csharp
class CachedUserRepository : IUserRepository {
    public User Get(int id) {
        if (_cache.TryGet(id, out var user)) return user;
        var u = _inner.Get(id);
        _cache.Set(id, u, TimeSpan.FromHours(1));
        return u;
    }
    // Base contract: Get returns current data. Cache may be stale.
}
```

- **Q19.9.1:** What if callers genuinely cannot tolerate staleness?

**Q19.10 [S] (Code)** Which SOLID principles are violated by this interface, and how would you split it?

```csharp
interface INotificationSender {
    void Send(Notification n);
    void SendAsync(Notification n, CancellationToken ct);
    void SendBulk(IEnumerable<Notification> ns);
    void Schedule(Notification n, DateTime when);
    void Cancel(int id);
    void Retry(int id);
    void Log(string msg);
    void Authenticate(string key);
}
```

**Q19.11 [S] (Code)** Which SOLID principle is at stake, and how would you decide whether to refactor?

```csharp
class PaymentProcessor {
    public void Process(Payment p) {
        if (p.Type == "CreditCard") { /* ... */ }
        else if (p.Type == "PayPal") { /* ... */ }
        else if (p.Type == "ApplePay") { /* ... */ }
        else if (p.Type == "GooglePay") { /* ... */ }
        // 20 more, added monthly
    }
}
```

- **Q19.11.1:** What would the refactored design look like, and where would provider selection live?

---

## 20. Scenario-Based Interviews

Long-form scenarios for a 20–40 minute interview conversation. Each opens with a realistic situation; follow-ups explore diagnosis, trade-offs, and prevention.

**Q20.1 [S] (Scenario)** An `OrderProcessor` validates an order, calculates discounts, saves it to the database, charges a card, writes audit logs, and sends email. It's 2,000 lines and every change breaks something.

*Short alternative (optional):* "Tell me about the worst god class you've had to work with — how did you take it apart?"

- **Q20.1.1:** Which responsibilities and change actors are present?
- **Q20.1.2:** How would you split them?
- **Q20.1.3:** What tests do you need before you start?
- **Q20.1.4:** How do you sequence the change without stopping delivery?
- **Q20.1.5:** What would you deliberately keep together?

**Q20.2 [S] (Scenario)** A payment service contains a growing `switch` over provider names. New providers arrive monthly, and every addition risks breaking existing code.

- **Q20.2.1:** How would you redesign it?
- **Q20.2.2:** Where would provider selection belong?
- **Q20.2.3:** What about the existing tests?
- **Q20.2.4:** What signals tell you to change now versus later?

**Q20.3 [S] (Scenario)** A stable tax calculation has three fixed categories represented by a `switch` expression, and a teammate wants to replace it with polymorphism.

- **Q20.3.1:** Would you make the change? Justify the trade-off.
- **Q20.3.2:** What signals would tell you the abstraction is worth it?
- **Q20.3.3:** How would you respond to the teammate if you disagreed?

**Q20.4 [S] (Scenario)** A `Penguin` derives from `Bird`, but `Fly()` throws `NotSupportedException`. Callers are surprised, and the bug was found in production.

- **Q20.4.1:** What's the design flaw?
- **Q20.4.2:** How would you remodel the types?
- **Q20.4.3:** How would you evolve this without breaking existing callers?
- **Q20.4.4:** What would you add to the code review process to catch this class of issue earlier?

**Q20.5 [S] (Scenario)** A repository subtype adds caching and may return stale data while the base contract implies current data.

- **Q20.5.1:** Is it substitutable?
- **Q20.5.2:** How should the contract change?
- **Q20.5.3:** How would you test for it?
- **Q20.5.4:** What if callers cannot handle staleness?

**Q20.6 [S] (Scenario)** `IReportService` requires PDF export, Excel export, printing, scheduling, and email delivery. Most implementations support only two operations, and consumers mock the whole interface in tests.

- **Q20.6.1:** How would you redesign the interfaces?
- **Q20.6.2:** How would you migrate existing implementations?
- **Q20.6.3:** What if it's a public interface with external implementers?

**Q20.7 [S] (Scenario)** A controller directly creates `SqlConnection`, `SmtpClient`, and a payment SDK client. Tests can't run without a database and an SMTP server.

- **Q20.7.1:** How would you invert these dependencies?
- **Q20.7.2:** How would you avoid creating meaningless wrappers?
- **Q20.7.3:** What if the SDK has a static API?
- **Q20.7.4:** How would you test without the SDK?

**Q20.8 [S] (Scenario)** A service has fourteen constructor dependencies, and every change touches the constructor.

- **Q20.8.1:** Would parameter grouping solve the problem, or does the class need different responsibility boundaries?
- **Q20.8.2:** How would you decide?
- **Q20.8.3:** How would you handle the tests during the change?

**Q20.9 [S] (Scenario)** A team adds an interface for every class, including immutable value objects and DTOs, resulting in 500 single-implementation interfaces.

- **Q20.9.1:** Which abstractions would you keep, and which would you remove?
- **Q20.9.2:** What is the cost of the current approach beyond visual noise?
- **Q20.9.3:** How would you introduce the change without a mass refactor?

**Q20.10 [S] (Scenario)** A singleton service receives a scoped `DbContext` through constructor injection. Data is stale across requests.

- **Q20.10.1:** What failure modes can occur?
- **Q20.10.2:** How would you correct the lifetime design?
- **Q20.10.3:** How would you detect this at startup rather than in production?
- **Q20.10.4:** What's the correct pattern when a singleton genuinely needs scoped work?

**Q20.11 [S] (Scenario)** A `BackgroundService` directly injects a scoped repository. It works in tests but misbehaves in production.

- **Q20.11.1:** How should scopes and disposal be handled for each iteration?
- **Q20.11.2:** What if the work is long-running?
- **Q20.11.3:** What if it fails halfway through?

**Q20.12 [S] (Scenario)** Business code calls `IServiceProvider.GetRequiredService<T>()` based on runtime conditions.

- **Q20.12.1:** How would you replace this design?
- **Q20.12.2:** What's the impact on testability?
- **Q20.12.3:** What if the type is genuinely chosen at runtime based on data?

**Q20.13 [S] (Scenario)** Two application services depend on each other, causing a startup failure from circular DI registration.

- **Q20.13.1:** What responsibility or workflow problem might this reveal?
- **Q20.13.2:** How would you break the cycle?
- **Q20.13.3:** What if the cycle is inherent to the domain?

**Q20.14 [S] (Scenario)** One implementation of an interface ignores `CancellationToken`; another throws `OperationCanceledException` after committing data.

- **Q20.14.1:** How would you define a substitutable cancellation contract?
- **Q20.14.2:** How would you enforce it across implementations?
- **Q20.14.3:** How would you test it?

**Q20.15 [S] (Scenario)** A notification pipeline requires logging, retry, metrics, authorization, and caching.

- **Q20.15.1:** How would decorators or middleware preserve SRP?
- **Q20.15.2:** What order should they run in?
- **Q20.15.3:** How would you test each independently?
- **Q20.15.4:** What about a decorator that needs to run on both sync and async paths?

**Q20.16 [S] (Scenario)** Unit tests mock every collaborator and fail after harmless internal refactoring. Developers avoid touching the class.

- **Q20.16.1:** What does this indicate about test boundaries and about the design?
- **Q20.16.2:** How would you restructure the tests and the object boundaries?
- **Q20.16.3:** What would you change first?

**Q20.17 [S] (Scenario)** Business rules are duplicated across an API, a background worker, and a desktop client.

- **Q20.17.1:** Where should the high-level policy live, and which dependencies should point toward it?
- **Q20.17.2:** How would you consolidate without a rewrite?
- **Q20.17.3:** What about the desktop client that cannot use the shared library?

**Q20.18 [S] (Scenario)** A modular monolith has circular project references between Sales, Billing, and Shipping.

- **Q20.18.1:** How would you identify ownership boundaries?
- **Q20.18.2:** How would you reverse the dependencies?
- **Q20.18.3:** What if the cycle exists for a legitimate workflow?
- **Q20.18.4:** How would you enforce the new boundaries?

**Q20.19 [S] (Scenario)** A company splits every responsibility into a separate microservice to follow SRP. Operations become complex, latency increases, and coupling grows.

- **Q20.19.1:** What operational and coupling problems result?
- **Q20.19.2:** What would you have done instead?
- **Q20.19.3:** How would you consolidate without a full rewrite?

**Q20.20 [S] (Scenario)** A shared library interface is implemented by twenty services. Adding one member would break all of them, and some implementers are external.

- **Q20.20.1:** How would ISP, contract versioning, and adapters reduce the impact?
- **Q20.20.2:** What about default interface members?
- **Q20.20.3:** How would you deprecate the old interface?

**Q20.21 [S] (Scenario)** An external API client mixes transport, retries, authentication, mapping, and domain decisions. Failures are hard to reason about.

- **Q20.21.1:** How would you separate these responsibilities?
- **Q20.21.2:** How would you preserve failure semantics through the separation?
- **Q20.21.3:** What would the new design look like?

**Q20.22 [S] (Scenario)** A legacy 5,000-line class has no tests and changes weekly. The team is afraid to touch it.

- **Q20.22.1:** What is the safest sequence for characterization testing and incremental extraction?
- **Q20.22.2:** What are the risks of that sequence?
- **Q20.22.3:** How would you sequence the change without stopping delivery?

**Q20.23 [S] (Scenario)** A design follows all five principles but requires navigating thirty types to understand one workflow. New developers take weeks to onboard.

- **Q20.23.1:** How would you simplify it?
- **Q20.23.2:** What would you keep?
- **Q20.23.3:** How would you avoid over-correcting into an under-engineered design?

**Q20.24 [S] (Scenario)** Removing a conditional would require six tiny strategy classes with no independent behavior.

- **Q20.24.1:** Which design is clearer and easier to change?
- **Q20.24.2:** What signals tell you to keep the conditional?

**Q20.25 [S] (Scenario)** DIP introduces indirection on a performance-critical path, and every request now goes through three interfaces.

- **Q20.25.1:** What measurements would guide the decision?
- **Q20.25.2:** What alternatives exist?
- **Q20.25.3:** How would you know when the indirection costs too much?

**Q20.26 [S] (Scenario)** DI activation fails at startup after a refactor, and the error message is unhelpful.

- **Q20.26.1:** How would you diagnose it?
- **Q20.26.2:** How would you prevent it?
- **Q20.26.3:** What startup validation would you add?

**Q20.27 [S] (Scenario)** A decorator chain has the wrong order — caching happens before authorization, and a user sees another user's cached data.

- **Q20.27.1:** How would you detect it?
- **Q20.27.2:** How would you enforce order?
- **Q20.27.3:** How would you test for this class of bug?

**Q20.28 [L] (Scenario)** A legacy system violates every SOLID principle. The team wants to rewrite it, but leadership wants to keep shipping features.

- **Q20.28.1:** What's your sequence?
- **Q20.28.2:** What would you modernize first?
- **Q20.28.3:** What would you leave alone?
- **Q20.28.4:** How would you measure progress so the effort is visible to leadership?

**Q20.29 [L] (Scenario)** A team treats SOLID as a checklist. Every class must have an interface, every conditional must become polymorphism, and every responsibility must be its own class. Onboarding takes weeks, and simple changes require touching many files.

- **Q20.29.1:** What's the underlying problem?
- **Q20.29.2:** How would you push back without being seen as anti-SOLID?
- **Q20.29.3:** What conventions would you establish to prevent the same drift?

**Q20.30 [A] (Scenario)** You are designing a public SDK with extension points for consumers. Over three major versions, you need to evolve the extension points without breaking existing consumers.

- **Q20.30.1:** How do you choose which extension points to expose?
- **Q20.30.2:** How do you version them?
- **Q20.30.3:** How do you deprecate an extension point that consumers depend on?
- **Q20.30.4:** How do you prevent consumers from creating broken subtypes that violate LSP?

---

*End of question bank.*