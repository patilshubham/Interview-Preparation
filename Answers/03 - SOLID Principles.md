# SOLID Principles — Complete Interview Questions

Practical questions only. No repetition. Levels: **J** Junior · **M** Mid · **S** Senior · **L** Lead · **A** Architect. Follow-ups indented where they naturally occur in a real interview.

**Guide scope:** 193 topic questions, 11 supplied code-reading exercises, 28 scenario scripts, and 315 supplied follow-ups. Repeated supplied questions remain in their original sections. No additional interview questions are introduced.

**Example baseline and validation:** Newly written examples use stable C# 12 syntax and a .NET 8-or-later baseline unless a specific version note says otherwise. Examples are independent, not parts of one application. Ports and excerpts state assumed collaborators. Documentation was checked for version-sensitive claims. No C# compiler/runtime was available here, so examples were not compiled, executed, or integration-tested. Markdown structure, question inventory, code fences, and navigation were checked programmatically. [C# primary constructors](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/tutorials/primary-constructors) [Language baseline](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-versioning)

**Input notation:** Transport-escaped ampersands and angle brackets are represented as literal characters, including generic syntax and `=>`. Original wording, punctuation, scenario descriptions, and code layout are otherwise retained. Original omissions/comments remain in the original snippets; corrected examples are separate.

**Reading the guidance:** Rankings and design recommendations are contextual engineering judgments, not universal frequency statistics. Linked documentation supports the language/framework contracts and underlying concepts. A seam does not itself implement transactions, authorization, idempotency, or recovery.

**Table of contents**

- [1. SOLID Fundamentals](#1-solid-fundamentals)
- [2. Single Responsibility Principle (SRP)](#2-single-responsibility-principle-srp)
- [3. Open/Closed Principle (OCP)](#3-openclosed-principle-ocp)
- [4. Liskov Substitution Principle (LSP)](#4-liskov-substitution-principle-lsp)
- [5. Interface Segregation Principle (ISP)](#5-interface-segregation-principle-isp)
- [6. Dependency Inversion Principle (DIP)](#6-dependency-inversion-principle-dip)
- [7. SOLID Interactions & Trade-offs](#7-solid-interactions--trade-offs)
- [8. C# Type Choices for SOLID](#8-c-type-choices-for-solid)
- [9. Dependency Injection & Composition](#9-dependency-injection--composition)
- [10. Decorators, Middleware & Cross-Cutting Concerns](#10-decorators-middleware--cross-cutting-concerns)
- [11. Contract Evolution & Versioning](#11-contract-evolution--versioning)
- [12. Architectural Dependency Direction](#12-architectural-dependency-direction)
- [13. SOLID at Module and Service Boundaries](#13-solid-at-module-and-service-boundaries)
- [14. SOLID in Common Architectures](#14-solid-in-common-architectures)
- [15. Testability & SOLID](#15-testability--solid)
- [16. Refactoring Toward SOLID](#16-refactoring-toward-solid)
- [17. Over-Application of SOLID](#17-over-application-of-solid)
- [18. Limits of SOLID](#18-limits-of-solid)
- [19. Performance & SOLID](#19-performance--solid)
- [20. Production Troubleshooting](#20-production-troubleshooting)
- [21. Code Reading & Review](#21-code-reading--review)
- [22. Real-World Scenario Scripts](#22-real-world-scenario-scripts)

---

## 1. SOLID Fundamentals

### 🔵 1.1 **(J)** What does SOLID stand for?

#### Interview-ready answer

SOLID groups Single Responsibility, Open/Closed, Liskov Substitution, Interface Segregation, and Dependency Inversion. Together they help localize change, preserve behavioral contracts, and keep business policy independent of volatile details. They are design heuristics, not a checklist that proves an application is good. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

For an order workflow, separate pricing from delivery details, introduce a provider seam only when needed, and ensure every provider honors the same outcome and cancellation contract. The objective is cheaper, safer change rather than a larger number of interfaces. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Follow-up questions and answers

##### 🟣 Which principle is the hardest to apply in practice?

There is no universal ranking. SRP is often hardest because identifying independent business change actors requires domain knowledge, not syntax inspection. LSP becomes particularly difficult when consistency, cancellation, and side effects are implicit. Explain the hardest one in your project with evidence rather than claiming an industry statistic. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

##### 🟣 Which one is most often misunderstood?

There is no reliable universal winner. Common misunderstandings are SRP as one method per class, OCP as never editing code, and DIP as adding an interface to every class. I would name the misconception I have observed and show how it increased change cost. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 1.2 **(J)** Is SOLID a set of rules or guidelines?

#### Interview-ready answer

They are principles used as guidelines for making trade-offs. Their intent is stable, but application depends on domain boundaries, likely changes, correctness requirements, and cost. A justified concrete dependency or switch can be better than speculative abstraction. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

A three-case fixed tax rule may remain a switch; a monthly expanding payment integration benefits from a provider contract. The difference is demonstrated variability, not whether the syntax looks object-oriented. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What's the difference in practice?

A rule is enforced mechanically with a clear violation condition. A guideline requires reasoning about context and outcomes. Enforce concrete safety rules, such as forbidden dependency directions, while reviewing SOLID decisions through examples and documented trade-offs. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 What happens when a team treats them as rules?

Teams often create pass-through interfaces, tiny types, and unnecessary extension points to satisfy a checklist. Traceability and onboarding suffer. Measure the impact on change scope, defect risk, and workflow readability rather than rewarding principle counts. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 1.3 **(M)** What problem was SOLID introduced to solve?

#### Interview-ready answer

The principles address object-oriented design problems such as rigid dependencies, fragile changes, difficult substitution, and unrelated clients coupled to broad contracts. They organize code so changing one policy does not unnecessarily disturb others. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

A database-driver upgrade should primarily affect a persistence adapter, not the pricing algorithm. That separation makes a business rule testable without starting the database and narrows the blast radius of infrastructure changes. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What problem does it not solve?

SOLID does not choose correct business rules, guarantee security, ensure distributed consistency, or solve latency and deployment failures. Those need domain analysis, threat modeling, transaction/idempotency design, profiling, and operational practices. A well-factored system can still be wrong. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

---

### 🔵 1.4 **(M)** Which SOLID principles reinforce each other?

#### Interview-ready answer

DIP creates a stable policy-facing seam that supports OCP; LSP makes alternative implementations safe to plug into it. ISP narrows contracts to actual client needs, and SRP helps identify cohesive responsibilities behind those contracts. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

For a payment port, provider implementations extend the system without editing checkout policy. That only works if all providers preserve amount, currency, failure, and cancellation semantics. A narrow refund capability can be separate from charging. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Follow-up questions and answers

##### 🟣 Which ones conflict?

Their goals are not logically contradictory, but implementation choices can create tension. Splitting for ISP can scatter one cohesive responsibility; OCP/DIP can add indirection that hurts simplicity or a hot path. Resolve the design tension using observed change patterns and measured costs. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 1.5 **(M)** Which principle is violated most often in real codebases, and why?

#### Interview-ready answer

There is no defensible universal frequency without data. SRP violations are a common practical observation: convenient services accumulate policy, persistence, transport, and reporting as deadlines approach. Hidden concrete dependencies and broad interfaces often follow. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

In an interview, say what your codebase showed: unrelated teams editing one service, large regression scopes, or repeated integration setup in unit tests. Use history and defects rather than presenting a personal impression as a statistic. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 1.6 **(S)** When does applying SOLID make a system worse?

#### Interview-ready answer

It makes a system worse when the abstraction cost exceeds the demonstrated change or isolation benefit. Premature extension points, interface-per-class design, and microservice-per-method decomposition add navigation, compatibility, runtime, and operational costs without protecting a real boundary. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules) [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Brief explanation

Before abstracting, identify the change actor, existing variations, contract, and simpler alternative. If the only benefit is hypothetical future reuse, keep the concrete design and make later extraction possible through tests and encapsulation. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 Give a concrete example.

Replacing a stable three-category tax switch with six pass-through strategies, a registry, a factory, and a configuration layer can make one rule harder to read and update. Keep the switch in a cohesive calculator until categories gain independent behavior, ownership, or release cadence. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 1.7 **(L)** How would you teach SOLID without it becoming dogma?

#### Interview-ready answer

Teach through change exercises: start with working code, introduce a realistic requirement, and compare how much each design must change. Discuss the protected invariant and the cost of the seam. Include examples where keeping a switch or concrete value type is the right answer. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Review changes with questions such as who requests this change, which clients need this operation, and what behavior must every implementation preserve. Reward clear rationale and safe evolution, not the number of interfaces. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### Quick Revision

#### 30-second answer

SOLID guides change boundaries and behavioral contracts. Separate independent change actors, extend demonstrated variations, preserve substitutability, keep client contracts cohesive, and point volatile details toward policy. Apply the principles where they reduce risk; use evidence to justify exceptions.

#### Common interview traps

- SRP is not one method per class.
- OCP does not forbid bug fixes or contract evolution.
- DIP is not interface-per-class or merely using a DI container.

---

## 2. Single Responsibility Principle (SRP)

### 🔵 2.1 **(J)** What does SRP say?

#### Interview-ready answer

A module should group behavior that changes for one coherent business reason and separate behavior that changes for independent reasons. A useful interpretation is responsibility to one actor or closely aligned stakeholder group. It does not require one operation or a tiny class. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

#### Brief explanation

A payroll calculator can contain several methods for one compensation policy, while exporting payroll files belongs elsewhere if a different stakeholder controls the format. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

#### Follow-up questions and answers

##### 🟣 What does "one reason to change" mean?

It means one cohesive source of policy change, not one possible edit or bug. Tax rules, database schema, and email layout are different reasons because they evolve under different authorities and constraints. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

##### 🟣 What is a "reason"?

A reason is an externally meaningful driver such as a finance policy, reporting requirement, or persistence technology decision. It is not simply a method name. Identify who requests the change and which invariant or contract it affects. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

---

### 🔵 2.2 **(M)** How do you identify the responsibilities of a class?

#### Interview-ready answer

Map its operations to business actors, data ownership, invariants, and dependencies. Then inspect which operations change together in real history. Responsibilities are clusters of coherent behavior, not arbitrary subdivisions based on line count. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

#### Brief explanation

Build a change matrix: pricing requests affect discount methods, operations requests affect retry policy, and reporting requests affect formatting. Independent clusters are candidates for extraction. [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

#### Follow-up questions and answers

##### 🟣 What signals tell you a class has more than one?

Unrelated teams edit it, constructor dependencies form separate groups, tests need many irrelevant setups, and one change triggers regressions in unrelated workflows. Treat these as evidence to investigate, not automatic proof. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

---

### 🔵 2.3 **(M)** Can a large class satisfy SRP?

#### Interview-ready answer

Yes. A large parser or domain algorithm can be cohesive if its operations protect one contract and change together. Size is a maintainability signal, not the definition of responsibility. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

#### Brief explanation

Conversely, a small method that calculates tax and writes a database row combines policy and persistence. Judge independent change causes and coupling, while still improving readability inside a large cohesive class. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

#### Follow-up questions and answers

##### 🟣 Can a small class violate it?

Yes. A 20-line invoice class that computes tax, renders HTML, and sends SMTP messages serves independent actors even though it is short. Separate the policy from delivery/formatting when those boundaries are real. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

---

### 🔵 2.4 **(M)** What is a god class?

#### Interview-ready answer

A god class centralizes many unrelated decisions and controls substantial parts of the system. It often owns excessive state, dependencies, and workflows, making changes risky and ownership unclear. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

#### Brief explanation

An all-purpose CustomerService handling orders, inventory, payments, messaging, and reporting is a candidate. Extract coherent use cases and policies, not merely a facade that still forwards every operation to one hidden god object. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

#### Follow-up questions and answers

##### 🟣 How would you recognize one before it's too late?

Track dependency growth, unrelated change requests, broad test fixtures, and increasing change fan-out. Ask whether one developer must understand many domains to safely modify it. Set review triggers based on trends rather than a rigid size threshold. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

---

### 🔵 2.5 **(S)** How do business actors help identify class responsibilities?

#### Interview-ready answer

Actors reveal which policies must evolve independently. If finance controls discount calculation and customer communications controls email templates, combining them creates accidental coupling between independent change authorities. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

#### Brief explanation

Keep order invariants and pricing rules near the domain; keep message formatting and transport in adapters. Actors can share data without sharing the same implementation module. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

#### Follow-up questions and answers

##### 🟣 Give an example where two actors share a class.

An InvoiceService calculates tax for finance and produces PDF layouts for customer support. A layout request should not require retesting tax rules. Extract a tax policy and a renderer, while retaining a use-case coordinator that composes them. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

---

### 🔵 2.6 **(S)** What's the difference between responsibility and method count?

#### Interview-ready answer

Responsibility is semantic cohesion and change ownership; method count is a structural metric. Ten methods may implement one coherent aggregate lifecycle, while one method can mix five unrelated policies. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

#### Brief explanation

Do not split Validate, Calculate, and Confirm merely because they are different verbs if they protect one invariant. Split storage and notification delivery when their changes are independent. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

#### Follow-up questions and answers

##### 🟣 What about class size?

Large size can make comprehension difficult even with one responsibility, so improve internal structure or extract cohesive helpers. But a line-count limit alone can create fragmented types and shotgun surgery. Use size as a prompt for review. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

---

### 🔵 2.7 **(S)** What is "divergent change"? How does it relate to SRP?

#### Interview-ready answer

Divergent change occurs when one class repeatedly changes for several unrelated reasons. It is a strong signal that independent responsibilities have been grouped together. SRP-oriented extraction localizes those change causes. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

#### Brief explanation

If a reporting class changes for tax rules, SQL schema, and PDF layout, identify the separate actors and extract the corresponding policies/adapters. Validate with historical commits and regression tests rather than naming alone. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

---

### 🔵 2.8 **(S)** What is "shotgun surgery"? How does it relate to SRP?

#### Interview-ready answer

Shotgun surgery occurs when one conceptual change requires many scattered edits. It can indicate that one responsibility has been fragmented across modules. SRP means grouping what changes together as well as separating independent changes. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

#### Brief explanation

If a discount rule is duplicated in an API, worker, and UI, consolidate the authoritative policy or expose a versioned policy service. Do not respond by extracting still more tiny types without centralizing ownership. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

---

### 🔵 2.9 **(S)** How do you separate business logic from persistence, presentation, and infrastructure?

#### Interview-ready answer

Put invariants and decisions in domain/application policy. Define use-case-facing ports for necessary external effects, implement them in infrastructure, and translate input/output at presentation boundaries. Keep provider types and transport error details out of domain decisions. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

#### Brief explanation

A PlaceOrder handler coordinates pricing and persistence through narrow contracts; an HTTP endpoint validates transport shape and maps outcomes. The persistence adapter owns database access, not discount decisions. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

#### Code example

C# 12 syntax. IOrderCommitter is an application port whose transaction/idempotency behavior must be implemented and integration-tested. No database/provider implementation is supplied.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record PlaceOrder(Guid OrderId, decimal Subtotal);
public sealed record AcceptedOrder(Guid OrderId, decimal Total);
public sealed record PaymentRequested(Guid OrderId, decimal Amount);

public interface IOrderCommitter
{
    // Atomically persist order, audit fact, and outbox event.
    // Deduplicate OrderId and reject a conflicting repeated payload.
    Task<AcceptedOrder> CommitAsync(
        AcceptedOrder order, PaymentRequested payment, CancellationToken ct);
}

public interface IDiscountPolicy
{
    decimal CalculateDiscount(decimal subtotal);
}

public sealed class PlaceOrderHandler(
    IOrderCommitter committer, IDiscountPolicy discounts)
{
    public Task<AcceptedOrder> HandleAsync(PlaceOrder request, CancellationToken ct)
    {
        ArgumentNullException.ThrowIfNull(request);
        if (request.OrderId == Guid.Empty || request.Subtotal < 0)
            throw new ArgumentException("Invalid order.", nameof(request));
        ct.ThrowIfCancellationRequested();
        decimal discount = discounts.CalculateDiscount(request.Subtotal);
        if (discount < 0 || discount > request.Subtotal)
            throw new InvalidOperationException("Discount violates pricing contract.");
        decimal total = decimal.Round(request.Subtotal - discount, 2,
            MidpointRounding.ToEven);
        var order = new AcceptedOrder(request.OrderId, total);
        return committer.CommitAsync(order,
            new PaymentRequested(order.OrderId, order.Total), ct);
    }
}
```

##### How this code relates to the answer

The discount is calculated, checked against the pricing contract, and explicitly subtracted before commitment. The handler owns acceptance sequencing, not SQL or email transport. The committer contract requires one local atomic write including the outbox/audit fact. A separate worker charges with a durable operation key and advances order state; this example does not claim the card is charged when acceptance returns. Real pricing, currency, and payment rejection policy must be added in their owning boundaries. [Transactional outbox](https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-out-box-cosmos)

#### Follow-up questions and answers

##### 🟣 Where does orchestration belong?

Application/use-case services coordinate the workflow, transaction boundary, and external effects. Domain services decide business policy. Infrastructure implements mechanisms. A coordinator can have several steps without violating SRP if its single responsibility is that workflow. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

#### Edge cases

Test conflicting duplicate IDs, cancellation/commit races, atomic outbox persistence, payment rejection/unknown outcome, and worker replay. An outbox requires a relay and idempotent consumers; it does not create universal exactly-once delivery. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/) [Transactional outbox](https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-out-box-cosmos)

#### Trade-offs

A durable workflow adds state/recovery complexity but avoids treating unrelated external effects as one local transaction. For a purely local write, do not add distributed machinery unnecessarily. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

---

### 🔵 2.10 **(S)** An `OrderProcessor` validates an order, calculates discounts, saves it, charges a card, writes audit logs, and sends email. Which responsibilities and change actors are present?

#### Interview-ready answer

Identify order invariants, commercial pricing, persistence, payment integration, audit policy, and communications. Likely actors include product/finance, data/platform teams, payment operations, compliance, and customer communications. The list of verbs alone is not proof; determine which policies change independently. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

#### Brief explanation

Keep one checkout coordinator, extract cohesive policies and adapters, and define durable outcomes. Database writes and card charges are not automatically one transaction; use idempotency and persisted workflow state. Email delivery should not silently turn a committed purchase into an apparent failure. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

#### Code example

Use the explained example under [🔵 2.9 (S) How do you separate business logic from persistence, presentation, and infrastructure?](#-29-s-how-do-you-separate-business-logic-from-persistence-presentation-and-infrastructure). The discount is calculated, checked against the pricing contract, and explicitly subtracted before commitment. The handler owns acceptance sequencing, not SQL or email transport. The committer contract requires one local atomic write including the outbox/audit fact. A separate worker charges with a durable operation key and advances order state; this example does not claim the card is charged when acceptance returns. Real pricing, currency, and payment rejection policy must be added in their owning boundaries. [Transactional outbox](https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-out-box-cosmos)

#### Follow-up questions and answers

##### 🟣 How would you refactor it?

Characterize current outcomes first, then extract pure pricing/validation, persistence, payment, and notification seams in small steps. Keep the original entry point as an adapter. Introduce durable outbox/workflow handling for post-commit effects and test partial failure. [Transactional outbox](https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-out-box-cosmos)

##### 🟣 What would you keep together?

Keep invariants that must be evaluated atomically with their owning aggregate, and keep checkout sequencing in one application handler. Do not distribute one business transaction across unrelated services merely to reduce method count. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

##### 🟣 What if two of those responsibilities always change together?

Investigate whether they are one genuine responsibility or just coupled by the current implementation. If the same actor and invariant consistently drive both, keep them cohesive. If independent actors happen to share releases, retain separate boundaries. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

#### Edge cases

Test conflicting duplicate IDs, cancellation/commit races, atomic outbox persistence, payment rejection/unknown outcome, and worker replay. An outbox requires a relay and idempotent consumers; it does not create universal exactly-once delivery. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/) [Transactional outbox](https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-out-box-cosmos)

#### Trade-offs

A durable workflow adds state/recovery complexity but avoids treating unrelated external effects as one local transaction. For a purely local write, do not add distributed machinery unnecessarily. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

---

### 🔵 2.11 **(S)** How would you refactor a 2,000-line class that changes weekly?

#### Interview-ready answer

Start with a change/defect map and characterization tests at its stable entry points. Extract one cohesive seam at a time, preserving the public facade and behavior. Prefer pure policies first because they are easier to isolate; then move I/O behind owned adapters. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

#### Brief explanation

Separate structural changes from business changes, use small reviewable commits, and validate with regression plus representative integration tests. Maintain a rollback path; do not create a new dependency bundle that hides the same responsibilities. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

#### Follow-up questions and answers

##### 🟣 What tests do you need first?

Capture externally visible outputs, persisted state, error mapping, side effects, and ordering where it is contractual. Add fixtures for important edge cases and known defects. Use integration tests for database/provider behavior, not only mocks of the old implementation. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

##### 🟣 How do you sequence the change?

Stabilize a facade, extract a pure decision, route the old path through it, and verify equivalence. Repeat for coherent dependencies, then migrate callers and remove dead paths. Keep feature delivery on the same facade during the transition. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

---

### 🔵 2.12 **(L)** How do you decide whether a class has too many responsibilities?

#### Interview-ready answer

Use evidence about change ownership, dependency clusters, state/invariant ownership, and test setup. A class is overburdened when independent changes collide or require unrelated knowledge. There is no universally correct maximum method or constructor count. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

#### Brief explanation

Review a sample of recent changes and compare candidate boundaries against the cost of additional coordination. Choose an extraction only when it makes the next realistic change more local and understandable. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

#### Follow-up questions and answers

##### 🟣 What evidence would you collect?

Collect co-change history, defect attribution, reviewers/teams, dependency graphs, test fixture complexity, and the files touched per business change. Supplement metrics with interviews about policy ownership; commit co-occurrence alone can reflect release practices. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

---

### 🔵 2.13 **(A)** How do you establish SRP boundaries across a large system with many teams?

#### Interview-ready answer

Define capabilities, bounded contexts, authoritative data owners, and change contracts with the teams that own them. Align modules with cohesive business responsibilities, then choose deployment boundaries from operational needs rather than equating each responsibility with a microservice. [Bounded-context boundaries](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/architect-microservice-container-applications/identify-microservice-domain-model-boundaries) [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Brief explanation

Publish ownership maps, architecture decisions, dependency rules, and integration contracts. Measure cross-team change coordination and incidents. Allow local exceptions with owners and review dates rather than imposing one universal class template. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

---

### Quick Revision

#### 30-second answer

SRP is about coherent change ownership, not class size. Use actors, invariants, dependencies, and co-change history to find boundaries. Keep application orchestration cohesive, separate volatile mechanisms, and refactor incrementally behind tested entry points.

#### Common interview traps

- Large does not automatically mean multiple responsibilities.
- One conceptual change scattered across many tiny types is also a design smell.
- Splitting classes does not solve distributed transaction correctness.

---

## 3. Open/Closed Principle (OCP)

### 🔵 3.1 **(J)** What does OCP say?

#### Interview-ready answer

Design a stable policy so known kinds of variation can be introduced through extension without repeatedly editing that policy. Closure is selective: a module is protected against particular changes, not every possible future requirement. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

A checkout service can accept a payment provider contract so adding another provider changes registration and a new adapter, not checkout sequencing. The contract itself still evolves deliberately when business requirements change. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;

public sealed record ChargeRequest(Guid OperationId, decimal Amount, string Currency);
public enum ChargeStatus { Accepted, Rejected, Unknown }
public sealed record ChargeResult(ChargeStatus Status, string? Reference);
public interface IPaymentGateway
{
    string Key { get; }
    Task<ChargeResult> ChargeAsync(ChargeRequest request, CancellationToken ct);
}
public sealed class GatewayRegistry
{
    private readonly Dictionary<string, IPaymentGateway> gateways =
        new(StringComparer.OrdinalIgnoreCase);
    public GatewayRegistry(IEnumerable<IPaymentGateway> implementations)
    {
        foreach (var gateway in implementations)
        {
            if (string.IsNullOrWhiteSpace(gateway.Key) ||
                !gateways.TryAdd(gateway.Key, gateway))
                throw new InvalidOperationException("Invalid or duplicate gateway key.");
        }
    }
    public IPaymentGateway Get(string key) =>
        gateways.TryGetValue(key, out var gateway) ? gateway :
        throw new ArgumentException("Unknown gateway.", nameof(key));
}

public sealed class PaymentProcessor(GatewayRegistry gateways)
{
    public Task<ChargeResult> ProcessAsync(string providerKey,
        ChargeRequest request, CancellationToken ct)
    {
        ArgumentNullException.ThrowIfNull(request);
        if (request.OperationId == Guid.Empty || request.Amount <= 0 ||
            string.IsNullOrWhiteSpace(request.Currency))
            throw new ArgumentException("Invalid charge request.", nameof(request));
        ct.ThrowIfCancellationRequested();
        return gateways.Get(providerKey).ChargeAsync(request, ct);
    }
}
```

##### How this code relates to the answer

PaymentProcessor validates the shared request and delegates through the selected gateway, replacing the growing provider conditional. The registry selects a registered capability without exposing IServiceProvider to business code. New adapters implement the same charge contract; the caller does not grow provider branches. Accepted means the documented provider outcome, not necessarily settlement. The adapter must validate requests, map failures, and use OperationId for provider-supported idempotency. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What does "open for extension" mean?

New behavior can be supplied through a supported seam such as an implementation, delegate, data rule, or decorator. The seam needs a documented contract and a real variation axis, not unrestricted modification of internal state. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 What does "closed for modification" mean?

Existing stable policy does not need editing for that supported variation. It does not mean no bug fixes, security patches, or redesign. New requirements outside the contract may require changing the module and its tests. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Test unknown/duplicate keys, key casing, invalid amounts/currencies, provider rejection, and ambiguous completion. The registry borrows implementations; it does not dispose them. Its lifetime must not outlive scoped gateways. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

A registry is useful for real independent provider variation. A fixed data-only rule may be clearer as a switch or table. Business routing policy is separate from implementation lookup. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 3.2 **(M)** How do you extend behavior without modifying code?

#### Interview-ready answer

Move the varying decision behind a stable contract or data model, then compose the selected behavior externally. Options include strategies, delegates, decorators, registration maps, and interpreted configuration with validation. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

You still add code or configuration somewhere. OCP aims to localize that change away from tested core policy, not to make the entire repository immutable. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Use the explained example under [🔵 3.1 (J) What does OCP say?](#-31-j-what-does-ocp-say). PaymentProcessor validates the shared request and delegates through the selected gateway, replacing the growing provider conditional. The registry selects a registered capability without exposing IServiceProvider to business code. New adapters implement the same charge contract; the caller does not grow provider branches. Accepted means the documented provider outcome, not necessarily settlement. The adapter must validate requests, map failures, and use OperationId for provider-supported idempotency. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What mechanisms enable this in C#?

Interfaces, virtual/abstract members, delegates, generic constraints, composition, and decorators provide extension seams. Registries and DI select implementations. Choose the least powerful mechanism that expresses the required variation and ownership. [Generic constraints](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters)

#### Edge cases

Test unknown/duplicate keys, key casing, invalid amounts/currencies, provider rejection, and ambiguous completion. The registry borrows implementations; it does not dispose them. Its lifetime must not outlive scoped gateways. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

A registry is useful for real independent provider variation. A fixed data-only rule may be clearer as a switch or table. Business routing policy is separate from implementation lookup. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 3.3 **(M)** Does OCP mean existing code must never change?

#### Interview-ready answer

No. Existing code must change for defects, security, improved contracts, and new variation axes. OCP discourages repeatedly modifying a stable policy for predictable implementation variations. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

If a new payment method requires a different business workflow rather than merely a new provider, changing the checkout policy can be correct. Hiding that change in a provider implementation would violate the intended contract. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What's the intent?

Reduce regression risk and change fan-out by isolating demonstrated variability. Preserve a stable contract while allowing implementation changes, and revise the contract openly when its assumptions no longer hold. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 3.4 **(M)** When is polymorphism preferable to conditional logic?

#### Interview-ready answer

Prefer polymorphism when cases have substantial independent behavior, dependencies, ownership, or release cadence, and repeated conditionals spread across callers. Prefer a local conditional for a small stable closed set. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

A provider switch repeated in charge, refund, and reconciliation paths is a stronger extraction signal than one three-case tax expression. Count change propagation and independent behavior, not switch statements. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;

public enum TaxCategory { Standard, Reduced, Exempt }
public static class TaxCalculator
{
    public static decimal Calculate(decimal taxableAmount, TaxCategory category)
    {
        if (taxableAmount < 0)
            throw new ArgumentOutOfRangeException(nameof(taxableAmount));
        decimal rate = category switch
        {
            TaxCategory.Standard => 0.10m,
            TaxCategory.Reduced => 0.05m,
            TaxCategory.Exempt => 0m,
            _ => throw new ArgumentOutOfRangeException(nameof(category))
        };
        return decimal.Round(taxableAmount * rate, 2,
            MidpointRounding.ToEven);
    }
}
```

##### How this code relates to the answer

All fixed cases remain visible in one authoritative calculator. Calculate(100m, Standard) returns 10m in this illustrative rule. Unknown enum values fail explicitly. Rates and rounding are invented solely for the coding example and are not real tax guidance. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 When is a `switch` compatible with OCP?

A switch can live at the composition/selection boundary or inside a stable closed policy. Data-driven extension can also leave the switch unchanged. OCP is about the protected variation axis, not a ban on conditionals. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Test each category, zero/negative input, unknown enum values, decimal overflow, and midpoint rounding. A real policy needs currency, jurisdiction, effective date, and approved rounding rules. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

Keep this simple while cases are fixed and data-only. Extract strategies when categories gain independent behavior/dependencies or external extension requirements. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 3.5 **(S)** What is the strategy pattern? How does it relate to OCP?

#### Interview-ready answer

Strategy represents interchangeable algorithms behind a common contract and delegates the varying decision to one selected implementation. It supports OCP when new algorithms do not require editing the stable caller. All strategies must preserve the behavioral contract. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Use a pricing policy strategy when different plans genuinely have different rules. Keep selection outside the calculator, validate unknown keys, and avoid a strategy per constant with no independent behavior. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Use the explained example under [🔵 3.1 (J) What does OCP say?](#-31-j-what-does-ocp-say). PaymentProcessor validates the shared request and delegates through the selected gateway, replacing the growing provider conditional. The registry selects a registered capability without exposing IServiceProvider to business code. New adapters implement the same charge contract; the caller does not grow provider branches. Accepted means the documented provider outcome, not necessarily settlement. The adapter must validate requests, map failures, and use OperationId for provider-supported idempotency. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What is the decorator pattern?

A decorator implements the same contract and wraps another implementation to add behavior before/after delegation. It can add metrics or policy without editing the core service, but must preserve results, exceptions, cancellation, and ownership unless the contract explicitly allows a change. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

##### 🟣 What is the factory method pattern?

A factory method delegates creation through an overridable method so subclasses choose the product while the creator retains workflow. It differs from a simple registry/factory object. Use it when subclass-based creation is a supported contract; composition is often simpler. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Test unknown/duplicate keys, key casing, invalid amounts/currencies, provider rejection, and ambiguous completion. The registry borrows implementations; it does not dispose them. Its lifetime must not outlive scoped gateways. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

A registry is useful for real independent provider variation. A fixed data-only rule may be clearer as a switch or table. Business routing policy is separate from implementation lookup. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 3.6 **(S)** A payment service contains a growing `switch` over provider names. New providers arrive monthly.

#### Interview-ready answer

The repeated monthly variation is evidence for a provider seam. Define a charge contract with amount/currency, idempotency key, typed outcomes, and cancellation semantics. Implement one adapter per provider and select it through a validated registry at the application boundary. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Brief explanation

Do not simply move the same switch into every adapter. Keep business selection policy explicit, translate SDK failures once, and retain contract tests for all providers plus checkout regression tests. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Use the explained example under [🔵 3.1 (J) What does OCP say?](#-31-j-what-does-ocp-say). PaymentProcessor validates the shared request and delegates through the selected gateway, replacing the growing provider conditional. The registry selects a registered capability without exposing IServiceProvider to business code. New adapters implement the same charge contract; the caller does not grow provider branches. Accepted means the documented provider outcome, not necessarily settlement. The adapter must validate requests, map failures, and use OperationId for provider-supported idempotency. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 How would you redesign it?

Extract IPaymentGateway and provider adapters, then replace the switch with a resolver whose registered keys are validated. Retain the old entry point during migration and compare outcomes for each existing provider. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 Where would provider selection belong?

Business routing decisions belong in application/domain policy; implementation lookup belongs in composition or a narrow resolver. Infrastructure can register adapters but should not silently choose commercial routing rules. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 What about the existing tests?

Keep tests that describe business outcomes and convert provider-specific expectations into adapter/contract tests. Add unknown-provider, duplicate-registration, idempotency, and failure-mapping tests. Remove tests that only assert obsolete internal branching. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Test unknown/duplicate keys, key casing, invalid amounts/currencies, provider rejection, and ambiguous completion. The registry borrows implementations; it does not dispose them. Its lifetime must not outlive scoped gateways. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

A registry is useful for real independent provider variation. A fixed data-only rule may be clearer as a switch or table. Business routing policy is separate from implementation lookup. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 3.7 **(S)** A stable tax calculation has three fixed categories represented by a `switch` expression.

#### Interview-ready answer

I would keep a clear, tested switch unless there is evidence of independent behavior or frequent category extension. The set is stable and small, so extra strategies may add navigation without reducing change cost. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Make the unknown-category behavior explicit, use decimal for the illustrative calculation, and test rounding and boundary rules. A real tax policy also needs jurisdiction/version and effective-date semantics, not just a type hierarchy. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Use the explained example under [🔵 3.4 (M) When is polymorphism preferable to conditional logic?](#-34-m-when-is-polymorphism-preferable-to-conditional-logic). All fixed cases remain visible in one authoritative calculator. Calculate(100m, Standard) returns 10m in this illustrative rule. Unknown enum values fail explicitly. Rates and rounding are invented solely for the coding example and are not real tax guidance. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 Would you replace it with polymorphism?

Not by default. Keep the switch if it is the single authoritative rule and the cases are simple. Replace it when cases gain separate dependencies or repeated switches spread across the system. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 Justify the trade-off.

A switch keeps all fixed cases visible and easy to review; polymorphism localizes independent case behavior but adds contracts, selection, and registration. For three constants, the latter cost often exceeds the benefit. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 What signals tell you to change?

Frequent additions, independent owners, per-case dependencies, duplicated branching, or plugins supplied outside the core release are useful signals. A hypothetical future category alone is weak evidence. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Test each category, zero/negative input, unknown enum values, decimal overflow, and midpoint rounding. A real policy needs currency, jurisdiction, effective date, and approved rounding rules. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

Keep this simple while cases are fixed and data-only. Extract strategies when categories gain independent behavior/dependencies or external extension requirements. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 3.8 **(S)** What is a speculative extension point?

#### Interview-ready answer

It is a hook introduced for imagined variability without current consumers or credible planned requirements. It creates a contract that must be understood, tested, and maintained even when no useful extension exists. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

A generic workflow engine for one fixed checkout flow can be harder to evolve than a direct handler. Keep internal seams extractable, but do not publish arbitrary hooks merely because they might be needed. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 Why is it harmful?

It increases navigation and compatibility obligations, permits invalid combinations, and may lock the design into the wrong abstraction. Future requirements often vary along a different axis from the guessed hook. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

##### 🟣 How would you detect it?

Look for unused hooks, one implementation with no independent contract, configuration never changed, and abstractions justified only by possible future reuse. Ask for a real second use case or a funded requirement. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 3.9 **(S)** What is the difference between OCP and speculative generality?

#### Interview-ready answer

OCP protects an identified variation axis with a stable contract; speculative generality builds a broad framework before that axis is understood. The distinction is evidence and contract clarity, not whether interfaces exist. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

A provider port supported by three integrations is evidence-based. A universal plugin framework for a single local formatter may be speculative. Keep the narrow seam and defer unsupported generalization. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 How do you tell them apart?

Ask which concrete change becomes local, which current clients need the extension, and which behavior every implementation guarantees. If those answers are vague, the abstraction is probably premature. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 3.10 **(L)** How do you decide when a class should be open for extension?

#### Interview-ready answer

Open the specific behavior that varies independently, while sealing or encapsulating the rest. Consider change history, supported plugins, external implementers, and the cost of maintaining the extension contract. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Prefer composition with a narrow port over exposing internal state or many protected hooks. Make extension optional and testable, and define how failures, lifetimes, and versioning work. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What evidence tells you a change is coming?

Repeated change requests, multiple existing implementations, a committed roadmap, external customization requirements, and independent deployment/ownership are useful. A vague prediction that the product will grow is not enough. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 3.11 **(A)** How do you design a public SDK where extension points are stable and versioned?

#### Interview-ready answer

Expose small capability contracts, immutable request/result types, and explicit behavioral guarantees. Keep implementation classes sealed by default unless inheritance is intentionally supported. Version extension contracts with compatibility tests, migration adapters, and a published deprecation policy. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Brief explanation

Test external implementations, old binaries, source recompilation, nullability, cancellation, and exception semantics. A default method can help evolution only when its behavior is valid for all existing implementers and supported runtimes. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

---

### Quick Revision

#### 30-second answer

OCP protects stable policy against demonstrated variations. Strategies, delegates, decorators, and data can provide extension seams, but existing code still changes for defects and new contracts. Keep stable switches and avoid speculative hooks; version public extension points deliberately.

#### Common interview traps

- A switch is not automatically an OCP violation.
- Moving a switch without isolating policy does not solve change fan-out.
- Public extension points create long-term behavioral and compatibility obligations.

---

## 4. Liskov Substitution Principle (LSP)

### 🔵 4.1 **(J)** What does LSP say?

#### Interview-ready answer

A subtype must be usable where its base contract is expected without breaking the client's correctness assumptions. Substitution includes behavior, not just matching members: accepted inputs, results, invariants, exceptions, side effects, and timing guarantees all matter. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Brief explanation

A read repository promising current committed data cannot be replaced by an hour-old cache unless freshness is explicitly allowed. The caller should not need a concrete-type check to recover the promised behavior. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record UserView(int Id, string DisplayName);
public sealed record UserSnapshot(UserView? Value, DateTimeOffset CapturedAt);
public interface ICurrentUserReader
{
    // Define the authoritative consistency point in the implementation contract.
    Task<UserView?> GetAsync(int id, CancellationToken ct);
}
public interface IUserSnapshotReader
{
    // May be stale; callers receive freshness metadata.
    Task<UserSnapshot> GetSnapshotAsync(int id, CancellationToken ct);
}
public sealed class UserProfileService(ICurrentUserReader current)
{
    public Task<UserView?> GetCurrentAsync(int id, CancellationToken ct)
    {
        if (id <= 0) throw new ArgumentOutOfRangeException(nameof(id));
        return current.GetAsync(id, ct);
    }
}
```

##### How this code relates to the answer

Authoritative and snapshot capabilities are distinct. The strict service cannot accidentally accept a snapshot reader merely because both retrieve users. CapturedAt communicates age, but a snapshot adapter must document how it obtains that timestamp and any maximum-staleness guarantee. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What does "substitutable" mean?

A client written against the base contract continues to work correctly with the subtype. It does not require identical implementation or speed, but every documented guarantee and relevant observable invariant must remain valid. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Edge cases

Test external writes, deletion, read-your-writes, invalidation races, and clock skew. Read-only records can still contain mutable references in other designs; protect snapshot ownership. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Trade-offs

Explicit consistency contracts add surface area but prevent a transparent cache from weakening a promise. A cache is valid under the strict port only if it truly preserves its consistency guarantee. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

---

### 🔵 4.2 **(M)** What makes a subtype behaviorally substitutable for its base type?

#### Interview-ready answer

It accepts at least the inputs the base permits, provides at least the promised outcomes, maintains invariants, and preserves documented failure/side-effect semantics. It must not introduce new restrictions that invalidate existing clients. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Brief explanation

Write the contract as executable tests and run it against each implementation. Include boundary inputs and failure paths, not just successful return values. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Follow-up questions and answers

##### 🟣 Is it just method signatures?

No. A matching Get signature can return stale data, null, or an unexpected exception and still violate the base promise. The compiler checks shape and some nullability relationships, not the full behavioral contract. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

---

### 🔵 4.3 **(M)** What are preconditions and postconditions?

#### Interview-ready answer

Preconditions are requirements callers must satisfy before an operation; postconditions are guarantees after successful completion. Invariants hold across valid observable states. Subtyping must preserve the base contract's assumptions and promises. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Brief explanation

If Withdraw accepts any positive amount up to balance, a subtype cannot additionally require a premium account. If success guarantees a reduced balance, a subtype cannot silently leave it unchanged. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Follow-up questions and answers

##### 🟣 How do they interact with inheritance?

A subtype may weaken input requirements and strengthen output guarantees, but must not strengthen preconditions or weaken postconditions. It must also preserve base invariants and allowed state histories. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

---

### 🔵 4.4 **(M)** Can a derived class strengthen a precondition?

#### Interview-ready answer

Not if it is to satisfy the same behavioral contract. Rejecting inputs the base permits makes existing clients fail. Put the stricter operation behind a different capability or revise the contract explicitly. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Brief explanation

A repository subtype that rejects IDs below 100 violates a base contract accepting every positive ID. Documenting the restriction only on the subtype does not repair clients compiled against the base. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Follow-up questions and answers

##### 🟣 Weaken a postcondition?

No. If success guarantees a saved record is immediately readable through the same contract, an implementation cannot replace that with eventual visibility without changing the contract. Stronger guarantees are generally safe if other invariants remain intact. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

##### 🟣 Throw a more general exception?

C# permits it syntactically, but it can violate LSP when clients rely on a documented exception category or recoverability. Exception inheritance alone is not the test; preserve the failure contract, including whether a side effect occurred. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

---

### 🔵 4.5 **(M)** What is the rectangle-square problem?

#### Interview-ready answer

A mutable rectangle contract may allow width and height to change independently. A square subtype that keeps them equal breaks that assumption, so setting width can unexpectedly change height and area. Mathematical inclusion does not imply behavioral subtype compatibility. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Brief explanation

Use separate immutable value types or a common read-only shape/area contract. Then each type enforces its own construction invariant without pretending to support independent mutable dimensions. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;

public interface IShape { decimal Area { get; } }
public sealed class Rectangle : IShape
{
    public decimal Width { get; }
    public decimal Height { get; }
    public Rectangle(decimal width, decimal height)
    {
        if (width < 0 || height < 0)
            throw new ArgumentOutOfRangeException(nameof(width));
        Width = width; Height = height;
    }
    public decimal Area => Width * Height;
}
public sealed class Square : IShape
{
    public decimal Side { get; }
    public Square(decimal side)
    {
        if (side < 0) throw new ArgumentOutOfRangeException(nameof(side));
        Side = side;
    }
    public decimal Area => Side * Side;
}
```

##### How this code relates to the answer

Rectangle and Square share a read-only area capability, not incompatible mutable setters. Each constructor protects its own invariant. A client asking for Area can use either without assuming width and height are independently mutable. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 How would you model it correctly?

Expose IShape.Area or immutable Rectangle(width,height) and Square(side) values. Avoid a mutable Square inheriting setters whose contract promises independent dimensions. If callers need resizing, define a shape-specific operation rather than incompatible inherited setters. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Edge cases

Test zero/negative dimensions and decimal overflow. Immutability prevents later invalid mutation, but does not by itself define equality or every possible geometry operation. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Trade-offs

Separate value types or a narrow common capability are clearer than forcing mathematical inclusion into mutable inheritance. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

---

### 🔵 4.6 **(S)** Why does throwing `NotSupportedException` from an implemented interface member often indicate an LSP violation?

#### Interview-ready answer

It often means the implementation cannot fulfill a capability the interface promises. Callers reasonably invoke that operation through the interface and encounter a restriction absent from the contract. Split the capability or choose a different abstraction. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Brief explanation

However, some framework contracts explicitly allow unsupported operations and expose capability flags. In that case throwing the documented exception is part of the base contract, not automatically a violation. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;

public abstract class Bird { }
public interface IFlyer { string Fly(); }
public interface ISwimmer { string Swim(); }
public sealed class Penguin : Bird, ISwimmer
{
    public string Swim() => "Penguin swimming";
}
public sealed class Sparrow : Bird, IFlyer
{
    public string Fly() => "Sparrow flying";
}
public sealed class Duck : Bird, IFlyer, ISwimmer
{
    public string Fly() => "Duck flying";
    public string Swim() => "Duck swimming";
}
public static class FlightWorkflow
{
    public static string Launch(IFlyer flyer)
    {
        ArgumentNullException.ThrowIfNull(flyer);
        return flyer.Fly();
    }
}
```

##### How this code relates to the answer

FlightWorkflow accepts only a truthful flight capability. Penguin cannot be passed to Launch, while Duck and Sparrow can. Returned strings make the demonstration observable; they are not a physical flight model. Common taxonomy no longer forces unsupported behavior. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 When is it acceptable?

When the base contract explicitly permits that operation to be unsupported and tells callers how to discover support, such as a documented read-only collection contract. Do not use the exception to disguise a mandatory capability that the type cannot provide. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Edge cases

Test each capability and null input. For public migration, retain/deprecate the old API deliberately; changing Bird.Fly is not automatically binary-compatible. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Trade-offs

Capability composition avoids an inheritance tree for every behavior combination. Do not create interfaces for every property; use them for meaningful client roles. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

---

### 🔵 4.7 **(S)** A `Penguin` inherits from `Bird` but `Fly()` throws.

#### Interview-ready answer

The hierarchy assumes all birds support flight, but the subtype cannot honor that capability. Move common bird state/behavior to Bird and flight to IFlyer; represent swimming separately. Clients needing flight should depend on IFlyer, not Bird. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Brief explanation

For a public API, add capability-based overloads/adapters, migrate clients, and deprecate the old flight assumption under a compatibility policy. Do not silently replace throwing with a no-op, which still breaks meaningful flight behavior. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Code example

Use the explained example under [🔵 4.6 (S) Why does throwing NotSupportedException from an implemented interface member often indicate an LSP violation?](#-46-s-why-does-throwing-notsupportedexception-from-an-implemented-interface-member-often-indicate-an-lsp-violation). FlightWorkflow accepts only a truthful flight capability. Penguin cannot be passed to Launch, while Duck and Sparrow can. Returned strings make the demonstration observable; they are not a physical flight model. Common taxonomy no longer forces unsupported behavior. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Follow-up questions and answers

##### 🟣 How would you remodel the hierarchy?

Keep Bird for shared bird concepts and introduce IFlyer and ISwimmer. Penguin implements swimming, not flight. Prefer composition for behaviors that vary independently of taxonomy. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

##### 🟣 What about a `Duck` that swims?

Duck can implement both IFlyer and ISwimmer when both behaviors are valid. Multiple capability interfaces avoid forcing a single inheritance tree to encode every combination. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

##### 🟣 What about a `Sparrow` that flies?

Sparrow implements IFlyer and the shared bird contract. A flight workflow receives IFlyer, so it cannot accidentally accept a non-flying bird merely because of its taxonomy. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

##### 🟣 How would you evolve this without breaking callers?

Introduce new capability APIs while retaining the old facade, publish migration guidance, and identify callers assuming every Bird flies. Removing or changing the old member may require a major release; adapters cannot truthfully make a penguin fly. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Edge cases

Test each capability and null input. For public migration, retain/deprecate the old API deliberately; changing Bird.Fly is not automatically binary-compatible. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Trade-offs

Capability composition avoids an inheritance tree for every behavior combination. Do not create interfaces for every property; use them for meaningful client roles. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

---

### 🔵 4.8 **(S)** A repository subtype adds caching and may return stale data while the base contract implies current data.

#### Interview-ready answer

It is not substitutable under that freshness promise. Caching is a mechanism, but freshness is observable behavior. Either preserve the original guarantee with an appropriate consistency protocol or expose a separate snapshot/eventually-consistent query contract. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Brief explanation

Define maximum age, read-your-writes, invalidation, and source-of-truth semantics. TTL alone does not guarantee current data. Critical decisions should use the authoritative contract rather than silently accepting a cached approximation. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Code example

Use the explained example under [🔵 4.1 (J) What does LSP say?](#-41-j-what-does-lsp-say). Authoritative and snapshot capabilities are distinct. The strict service cannot accidentally accept a snapshot reader merely because both retrieve users. CapturedAt communicates age, but a snapshot adapter must document how it obtains that timestamp and any maximum-staleness guarantee. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Follow-up questions and answers

##### 🟣 Is it substitutable?

No, if the base really promises current data and the cache can violate it. If the base permits bounded staleness, test that bound. Also define current relative to which transaction or consistency point; the word alone is underspecified. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

##### 🟣 How should the contract or design change?

Separate authoritative reads from snapshots, or include an explicit consistency option and freshness metadata. Keep a strict implementation for clients requiring it. Do not weaken a published contract in place without treating it as a behavioral breaking change. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Edge cases

Test external writes, deletion, read-your-writes, invalidation races, and clock skew. Read-only records can still contain mutable references in other designs; protect snapshot ownership. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Trade-offs

Explicit consistency contracts add surface area but prevent a transparent cache from weakening a promise. A cache is valid under the strict port only if it truly preserves its consistency guarantee. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

---

### 🔵 4.9 **(S)** How can nullability break LSP?

#### Interview-ready answer

A subtype that rejects null allowed by the base strengthens a precondition; one that returns null where the base promises non-null weakens a postcondition. Nullable annotations help expose these mismatches but do not validate runtime data by themselves. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Brief explanation

Specify absence with a nullable result or typed not-found outcome, then run shared contract tests. Avoid using null-forgiving operators to hide a broken implementation promise. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Follow-up questions and answers

##### 🟣 What about mutable collections?

Returning shared mutable storage where the base promises a snapshot or protected invariants can break substitution. IReadOnlyList only restricts the exposed API; it does not guarantee deep immutability or prevent mutation through another alias. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

##### 🟣 What about exceptions?

Unexpected exception categories, swallowed failures, or exceptions after a successful side effect can invalidate caller recovery logic. Preserve documented error mapping and distinguish known rejection from unknown outcome. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

##### 🟣 What about side effects?

An implementation that sends email, mutates input, or commits data during a supposedly pure/read-only operation can break callers. Document permitted effects and test state changes as part of the contract. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

---

### 🔵 4.10 **(S)** How can async and cancellation behavior break LSP?

#### Interview-ready answer

A common async contract must define completion, cancellation responsiveness, side effects, and the point after which cancellation cannot safely abort. Implementations can differ internally, but must not claim canceled/no-effect when a durable write has already succeeded. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Brief explanation

Propagate cancellation before irreversible work. After commitment, return the durable outcome or an explicit unknown/pending status and provide reconciliation. Cancellation is cooperative and does not prove remote rollback. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record SaveCommand(Guid OperationId, string Payload);
public sealed record SaveReceipt(Guid OperationId);
public interface IDurableWriter
{
    // Honors cancellation at safe stages. May return success after cancellation
    // if commit won the race. Ambiguous remote outcomes require reconciliation.
    Task<SaveReceipt> CommitAsync(SaveCommand command, CancellationToken ct);
}
public sealed class SaveHandler(IDurableWriter writer)
{
    public async Task<SaveReceipt> HandleAsync(SaveCommand command, CancellationToken ct)
    {
        ArgumentNullException.ThrowIfNull(command);
        if (command.OperationId == Guid.Empty)
            throw new ArgumentException("Operation ID is required.", nameof(command));
        ct.ThrowIfCancellationRequested();
        SaveReceipt receipt = await writer.CommitAsync(command, ct);
        // No token check here: confirmed durable success remains success.
        return receipt;
    }
}
```

##### How this code relates to the answer

The handler checks cancellation before work and propagates the token to the writer. It does not convert a confirmed successful commit into cancellation afterward. The writer owns the real commit boundary; the interface comment is an obligation, not an implementation of rollback or remote reconciliation. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Follow-up questions and answers

##### 🟣 One implementation ignores `CancellationToken`.

If the contract promises cancellation at safe points, ignoring the token violates it and can waste resources. Very short non-cancellable operations can be acceptable if documented. Test pre-canceled input and cancellation during a controlled blocking stage. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

##### 🟣 Another throws `OperationCanceledException` after committing data.

That is misleading if callers interpret cancellation as no committed effect. Do not add a token check after confirmed completion merely to report cancellation. For ambiguous remote outcomes, expose reconciliation/idempotency rather than pretending the write was rolled back. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

##### 🟣 How would you define a substitutable cancellation contract?

State which stages honor the token, the irreversible boundary, what success/canceled/unknown means, and how retries use an idempotency key. Require cleanup and bounded completion where feasible. Run the same cancellation/commit-race tests for every implementation. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/) [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

#### Edge cases

Test pre-canceled calls and cancellation before/during/after commit using barriers. Verify durable state and idempotent replay. Remote cancellation may leave an unknown outcome, which needs an explicit reconciliation design. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Trade-offs

Honoring cancellation promptly saves resources, but stopping after irreversible effects can mislead clients. Prefer a truthful outcome over a blanket token check after every await. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

---

### 🔵 4.11 **(S)** What are the invariants of a base class?

#### Interview-ready answer

They are properties that must hold in every valid observable state, such as non-negative balance, stable identity, or a disposed object rejecting use. They include permitted state transitions, not just field ranges. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Brief explanation

Keep invariant-changing state private and expose guarded operations. Avoid overridable constructor calls and unrestricted protected setters that allow a subtype to bypass the base's rules. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Follow-up questions and answers

##### 🟣 Who is responsible for maintaining them?

The base design must protect them through encapsulation, and every subtype/override must preserve them. Callers satisfy preconditions but should not repair invalid internal state. Shared tests help enforce the obligations of external subclasses. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

---

### 🔵 4.12 **(S)** How does array covariance in C# relate to LSP?

#### Interview-ready answer

C# allows a string array to be viewed as object[], but a client of object[] might expect to store any object. The actual string[] cannot accept that write, so the runtime checks stores and throws ArrayTypeMismatchException. This illustrates the danger of covariance with mutable consumers. [Array covariance specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/arrays) [Generic variance](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/covariance-contravariance/variance-in-generic-interfaces)

#### Brief explanation

Use read-only covariant views for production and invariant mutable generic collections for writes. The language permits the array conversion for compatibility; it does not make all mutation expectations safe. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules) [Generic variance](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/covariance-contravariance/variance-in-generic-interfaces)

#### Code example

Independent C# design excerpt; real adapters/collaborators are not supplied.

```csharp
using System;
using System.Collections.Generic;

public static class VarianceDemo
{
    public static void Run()
    {
        IEnumerable<string> names = new[] { "Order" };
        IEnumerable<object> objects = names; // Covariant producer.
        Action<object> consumeObject = value => Console.WriteLine(value);
        Action<string> consumeString = consumeObject; // Contravariant consumer.
        consumeString("Order");
        object[] alias = new string[1]; // Legal array covariance.
        try { alias[0] = 42; }
        catch (ArrayTypeMismatchException)
        { Console.WriteLine("Array store rejected"); }
    }
}
```

##### How this code relates to the answer

The producer conversion and consumer conversion are type-safe for reference types. The array conversion is legal but a write of 42 fails at runtime because the actual array stores strings. Run prints Order and Array store rejected. No execution is claimed. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What's the hazard?

An apparently valid write through object[] can fail at runtime because the underlying element type is narrower. For example, assigning 42 into an object[] alias of string[] throws. Generic `List<string>` is not convertible to `List<object>`. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Edge cases

`List<string>` is not `List<object>`; generic variance does not apply to value-type arguments. Read-only API shape is not deep immutability. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Trade-offs

Use covariant producer views and invariant mutable collections rather than relying on runtime array-store checks. [Generic variance](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/covariance-contravariance/variance-in-generic-interfaces)

---

### 🔵 4.13 **(S)** Can a subclass override `Equals` in a way that breaks LSP?

#### Interview-ready answer

Yes. Adding equality-participating state can break symmetry or transitivity when the base compares only its own fields. Equality is an observable contract used by hash collections, so subtype-specific rules need a deliberate hierarchy-wide design. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Brief explanation

Prefer sealed value types or explicit runtime-type equality policies. Match GetHashCode to equality and keep key state immutable. A concurrent collection does not repair an inconsistent equality relation. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Follow-up questions and answers

##### 🟣 Give an example.

Point compares X and Y, while ColoredPoint also compares Color. If Point.Equals(colored) returns true but colored.Equals(point) returns false, symmetry is broken. If colored ignores color for plain points but distinguishes two colors, transitivity can break. Seal the value or require the same runtime type consistently. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

---

### 🔵 4.14 **(L)** How would you enforce behavioral subtyping across a codebase?

#### Interview-ready answer

Write explicit contracts and reusable tests executed against each implementation. Include nullability, invariants, freshness, error mapping, mutation, disposal, cancellation, and concurrency guarantees. Use analyzers for structural rules but do not mistake compilation for semantic proof. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Brief explanation

Review changes to implementations against the shared contract, and keep integration tests for mechanisms mocks cannot reproduce. Contract failures should block replacement even when the signatures match. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Follow-up questions and answers

##### 🟣 What tests would you write?

Use a shared factory-driven suite: valid/invalid inputs, not-found, duplicate operations, successful state transitions, exception categories, pre-canceled calls, cancellation races, and ownership behavior. Add provider-specific tests without weakening the shared guarantees. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

---

### 🔵 4.15 **(A)** How do you govern LSP across a public SDK where subclasses are written by consumers?

#### Interview-ready answer

Minimize inheritance surface, document extension invariants and allowed overrides, and provide a conformance suite for external implementers. Prefer capability interfaces/composition when stateful inheritance is hard to make safe. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Brief explanation

Version behavioral changes as carefully as signatures. Test old subclasses against new releases, avoid new virtual calls in existing workflows without review, and publish migration adapters or new contracts when guarantees change. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

---

### Quick Revision

#### 30-second answer

LSP is behavioral substitutability: do not strengthen inputs, weaken outputs, or violate invariants and observable failure/side-effect guarantees. Matching signatures are insufficient. Make freshness, ownership, nullability, and cancellation explicit, and run shared contract tests across implementations.

#### Common interview traps

- NotSupportedException is only valid when the base contract permits unsupported capability.
- Cancellation does not imply a remote side effect was rolled back.
- Mutable array covariance can defer type errors to runtime.

---

## 5. Interface Segregation Principle (ISP)

### 🔵 5.1 **(J)** What does ISP say?

#### Interview-ready answer

Clients should depend only on the operations they actually need, through cohesive capability contracts. An implementation should not be forced to pretend it supports unrelated mandatory behavior. The goal is reduced client coupling, not the smallest possible interface. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

A PDF exporter need not implement scheduling or printing. A combined implementation can still implement several narrow interfaces when it genuinely supports those roles. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record Report(Guid Id, string Title);
public sealed record ExportedReport(ReadOnlyMemory<byte> Content, string MediaType);
public interface IPdfExporter
{
    Task<ExportedReport> ExportAsync(Report report, CancellationToken ct);
}
public interface IExcelExporter
{
    Task<ExportedReport> ExportAsync(Report report, CancellationToken ct);
}
public interface IReportPrinter
{
    Task PrintAsync(Report report, CancellationToken ct);
}
public interface IReportScheduler
{
    Task<Guid> ScheduleAsync(Report report, DateTimeOffset when, CancellationToken ct);
}
public interface IReportDelivery
{
    Task DeliverAsync(ExportedReport report, string destination, CancellationToken ct);
}
public sealed class PdfExportUseCase(IPdfExporter exporter)
{
    public Task<ExportedReport> RunAsync(Report report, CancellationToken ct) =>
        exporter.ExportAsync(report, ct);
}
```

##### How this code relates to the answer

The PDF use case depends only on export. Scheduling, printing, and delivery can evolve independently and implementations support only truthful roles. ExportedReport makes output/media type explicit; a real exporter validates input and owns rendering resources. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What is a fat interface?

A contract combining unrelated capabilities that many clients or implementers do not need. Symptoms include unsupported members, empty methods, and tests mocking irrelevant operations. Method count alone does not define fatness. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Test unsupported-format selection, cancellation, output ownership, destination validation, and scheduling time zones. ReadOnlyMemory is a read-only view, not a guarantee that no other alias can mutate its backing data. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Trade-offs

Split by client roles, not automatically one interface per method. A format-aware exporter can be simpler if PDF/Excel share one cohesive contract; use separate capabilities when their semantics differ. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 5.2 **(M)** What makes an interface cohesive?

#### Interview-ready answer

Its members serve one coherent client role and share a meaningful behavioral contract. Clients commonly need them together, and the operations evolve under aligned ownership. Cohesion is about usage and semantics, not identical return types. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

A read/query contract can contain several related operations; a transaction manager mixed with logging and email usually serves different roles. Use actual call sites to identify the split. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 How would you split a bloated one?

Build a client-to-member usage matrix, identify coherent capability clusters, and extract contracts for those roles. Adapt the old interface during migration. Avoid one-method interfaces when the operations form one useful cohesive protocol. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 5.3 **(M)** Who should own an interface — the consumer or the implementation?

#### Interview-ready answer

A policy-facing port is usually shaped and owned by the consumer/application boundary, because it expresses what that policy needs. Shared protocol or platform contracts may have joint governance. Ownership should follow semantic authority, not a blanket rule. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

A checkout port should speak in payment outcomes, not expose every SDK method. The infrastructure adapter implements that port and translates vendor details, preserving policy independence. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 Why does it matter?

Implementation-owned contracts can leak database or vendor types and force clients to follow infrastructure changes. Consumer-shaped contracts reduce that coupling, but need coordination when several consumers share the same stable capability. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 5.4 **(M)** What is the difference between ISP and simply creating small interfaces?

#### Interview-ready answer

ISP optimizes client dependence and capability cohesion. A small interface can still be meaningless or leak volatile details; a larger one can be cohesive. Splitting is useful only when it isolates real roles or changes. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Five interfaces that every caller always needs together may make the workflow harder to understand without reducing coupling. Group the cohesive protocol while keeping unrelated optional capabilities separate. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 When does splitting go too far?

When callers must assemble many tiny contracts for one operation, interfaces have no independent consumers, or one change edits every fragment. Consolidate around the real client role and remove pass-through abstractions. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 5.5 **(S)** An `IReportService` requires PDF export, Excel export, printing, scheduling, and email delivery. Most implementations support only two operations.

#### Interview-ready answer

Split rendering/export from printing, scheduling, and delivery. Define contracts based on consumer roles, such as IReportExporter, IReportPrinter, and IReportScheduler, with format-specific contracts only when their semantics differ. Compose them in an application workflow. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Keep unsupported capabilities out of mandatory interfaces. Public migration needs adapters, a support window, and tests for old implementations; adding default throwing methods does not make an invalid capability contract good. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Use the explained example under [🔵 5.1 (J) What does ISP say?](#-51-j-what-does-isp-say). The PDF use case depends only on export. Scheduling, printing, and delivery can evolve independently and implementations support only truthful roles. ExportedReport makes output/media type explicit; a real exporter validates input and owns rendering resources. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 How would you redesign the interfaces?

Create cohesive exporter, printer, scheduler, and sender ports. If PDF and Excel have distinct output contracts, use separate format capabilities; otherwise one exporter with supported-format discovery may be simpler. Do not force every renderer to send email. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 How would you migrate existing implementations?

Have capable implementations implement the new contracts, retain a legacy facade that delegates supported operations, and migrate consumers by role. Keep compatibility tests and remove the facade only under the release policy. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

##### 🟣 What if it's a public interface?

Do not replace it in place without compatibility analysis. Introduce new capability interfaces or a versioned contract, publish adapters and migration guidance, and preserve supported old binaries. Default methods help only with a truthful common fallback. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Edge cases

Test unsupported-format selection, cancellation, output ownership, destination validation, and scheduling time zones. ReadOnlyMemory is a read-only view, not a guarantee that no other alias can mutate its backing data. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Trade-offs

Split by client roles, not automatically one interface per method. A format-aware exporter can be simpler if PDF/Excel share one cohesive contract; use separate capabilities when their semantics differ. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 5.6 **(S)** An interface has ten methods but most implementations use only three. Consumers mock the whole interface in tests.

#### Interview-ready answer

The usage pattern suggests multiple roles, but first check whether the remaining methods are legitimately optional under the contract. If not, implementations and clients are coupled to irrelevant capabilities, producing unsupported behavior and noisy tests. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Split by actual client needs and keep test doubles focused on the exercised role. Avoid hiding all ten methods behind another facade that preserves the same coupling. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What's wrong with the design?

It conflates capabilities and forces broad dependence. The number ten is not itself the problem; unused mandatory operations and unrelated change causes are. Review call sites and unsupported members before splitting. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 How would you split it?

Cluster members by consumer workflow and semantic contract, then extract the roles that can evolve independently. Keep related lifecycle operations together when clients need the complete protocol. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 What about the tests?

Replace broad mocks with focused fakes/stubs and assert public outcomes. Retain contract tests for each capability and integration tests for real adapters. Do not mechanically copy every old interaction expectation. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 5.7 **(S)** A shared library interface is implemented by 20 services. Adding one member breaks all of them.

#### Interview-ready answer

A mandatory member changes the implementer contract. Add a new optional capability interface or versioned contract rather than forcing unrelated services to implement it. Use adapters to preserve old consumers and plan rollout across external implementers. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

ISP reduces the surface that changes; versioning manages compatibility that remains. Test old binaries and recompiled source, because a successful build of the library alone proves neither. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;

public interface ITextExporter
{
    string Export(string title);
}
// Contract permits only cultures declared by SupportsCulture.
public interface ILocalizedTextExporter
{
    bool SupportsCulture(string culture);
    string Export(string title, string culture);
}
public sealed class LegacyExporterAdapter(ITextExporter legacy) : ILocalizedTextExporter
{
    public bool SupportsCulture(string culture) =>
        string.Equals(culture, "invariant", StringComparison.OrdinalIgnoreCase);
    public string Export(string title, string culture)
    {
        // This adapter truthfully supports only the old invariant format.
        if (!string.Equals(culture, "invariant", StringComparison.OrdinalIgnoreCase))
            throw new NotSupportedException("Legacy exporter supports invariant only.");
        return legacy.Export(title);
    }
}
public sealed class ExportApi(ILocalizedTextExporter exporter)
{
    [Obsolete("Use Export(title, culture).", error: false)]
    public string Export(string title) => Export(title, "invariant");
    public string Export(string title, string culture) => exporter.Export(title, culture);
}
```

##### How this code relates to the answer

The old overload remains as a binary/source migration path while the new overload is explicit. The adapter cannot manufacture localization; its capability contract must document invariant-only support or expose capability discovery. If the new contract mandates all cultures, this adapter would not satisfy it and a separate restricted contract is required. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Follow-up questions and answers

##### 🟣 How would ISP, contract versioning, and adapters reduce the impact?

Segregate the new capability, publish a new contract where semantics differ, and adapt old behavior to new callers when it is truthful. This localizes migration to services that need the capability instead of breaking all 20. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 What about default interface members?

A valid default implementation can let old implementers continue on supporting runtimes. It cannot supply missing business capability by magic, and can introduce dispatch/ambiguity or behavioral surprises. Verify every target runtime and the fallback semantics. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Test old binaries, source recompilation, supported cultures, exception semantics, and every target runtime. Do not replace the old overload with one optional-parameter signature and assume old compiled calls survive. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

Adapters enable staged migration only where semantics can be preserved. Default interface methods are another option for valid common fallback behavior, not a universal compatibility guarantee. [Default interface implementations](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions) [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

---

### 🔵 5.8 **(S)** What is interface fragmentation?

#### Interview-ready answer

It is excessive splitting that scatters one coherent protocol across many contracts. Clients navigate and inject several fragments that always change together, increasing coordination without reducing dependence. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Consolidate fragments around a stable consumer role, keeping optional capabilities separate. Removing an interface is reasonable when a concrete cohesive type already expresses the contract adequately. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 How would you detect it?

Look for interfaces always injected together, identical implementer sets, repeated adapters, and one change touching every fragment. Ask whether any client benefits from depending on only one fragment. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 How would you fix it?

Merge cohesive fragments, remove redundant forwarding layers, and keep the externally useful seams. Preserve public compatibility with facades or adapters while migrating internal callers. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

---

### 🔵 5.9 **(S)** What is interface-per-class design?

#### Interview-ready answer

It is the convention of creating a matching interface for every class regardless of client role or variation. It can help at volatile/test seams, but applied universally it produces duplicate surfaces and needless indirection. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

An immutable Money value usually needs no IMoney wrapper. A payment integration benefits from a policy-facing contract even with one current provider because it isolates a volatile boundary. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 When is it justified?

For a real capability boundary, external implementation, expensive I/O seam, or independently replaceable behavior. One implementation can still justify an interface; the contract's value matters more than the implementation count. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 When is it a smell?

When the interface merely mirrors a concrete class, has no meaningful client role, and exists only to mock trivial data. DTOs, immutable values, and simple pure helpers rarely need matching interfaces. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 5.10 **(S)** A team adds an interface for every class, including immutable value objects and DTOs.

#### Interview-ready answer

Keep interfaces that protect policy from volatile mechanisms or represent genuine capabilities. Remove redundant data-shape interfaces and pass-through contracts where concrete immutable types are clearer. Do this incrementally and distinguish internal cleanup from public API removal. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Measure navigation, duplicate declarations, mock setup, and actual variation. Do not remove useful seams solely because they have one implementation; conversely, do not keep meaningless seams solely because tests mock them. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 Which abstractions would you keep?

Keep ports for payments, persistence boundaries where appropriate, clocks, external notifications, and independently varying policies. Keep public extension contracts that have real consumers and documented semantics. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 Which would you remove?

Candidates include IOrderDto, IMoney, and internal interfaces that mirror trivial immutable data or pure helpers with no useful substitution contract. Preserve equality and validation semantics when replacing them with concrete types. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 What's the cost of the current approach?

Duplicate maintenance, navigation, brittle mocks, broader registration, and compatibility obligations. Runtime dispatch may add cost in hot paths, but do not assume it is significant without profiling. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules) [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

---

### 🔵 5.11 **(L)** What's your rule for when a class should implement multiple interfaces?

#### Interview-ready answer

Use multiple interfaces when the class genuinely fulfills independent client roles with compatible lifetimes and invariants. Each contract should remain cohesive and truthful. A class supporting read and write capabilities can expose each to different clients. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Do not use many interfaces to hide a god class. If the roles have independent state or change actors, split the implementation as well. Interface segregation and implementation responsibility are separate decisions. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 5.12 **(A)** How do you manage interface contracts across many teams and services?

#### Interview-ready answer

Assign contract owners, define behavioral and compatibility policies, publish small capability surfaces, and automate API/consumer contract checks. Separate in-process interfaces from network schemas; services should not need a shared domain assembly to interoperate. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Brief explanation

Use additive evolution, versioned adapters, adoption tracking, and support windows. Avoid a central shared interface package that forces unrelated services into one release cadence. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### Quick Revision

#### 30-second answer

ISP means cohesive client-facing capabilities, not one method per interface. Split unsupported roles, shape policy ports around consumer needs, and avoid fragmentation. Public interfaces need versioning and adapters; default members only help when their fallback is valid.

#### Common interview traps

- One implementation does not automatically make an interface useless.
- A default throwing member does not create a truthful capability.
- Small interfaces can still be incoherent or infrastructure-coupled.

---

## 6. Dependency Inversion Principle (DIP)

### 🔵 6.1 **(J)** What does DIP say?

#### Interview-ready answer

High-level policy should not depend directly on volatile low-level details; both should relate through stable abstractions, and details should implement contracts shaped by policy. The abstraction must not itself depend on the details it is meant to hide. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Brief explanation

Checkout defines what charging means, while a provider adapter maps that contract to an SDK. The application assembly does not need the SDK's request types or error codes. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

// Application contract, independent of a vendor SDK.
public sealed record DeliveryRequest(Guid OperationId, string Destination, string Body);
public enum DeliveryStatus { Accepted, Rejected, Unknown }
public sealed record DeliveryResult(DeliveryStatus Status, string? Reference);
public interface INotificationGateway
{
    Task<DeliveryResult> SendAsync(DeliveryRequest request, CancellationToken ct);
}
public sealed class NotifyCustomer(INotificationGateway gateway)
{
    public Task<DeliveryResult> RunAsync(DeliveryRequest request, CancellationToken ct)
    {
        ArgumentNullException.ThrowIfNull(request);
        if (request.OperationId == Guid.Empty ||
            string.IsNullOrWhiteSpace(request.Destination))
            throw new ArgumentException("Invalid delivery request.", nameof(request));
        ct.ThrowIfCancellationRequested();
        return gateway.SendAsync(request, ct);
    }
}
```

##### How this code relates to the answer

Policy knows delivery intent/outcomes, not SMTP or SDK types. An infrastructure adapter translates vendor requests/errors and owns resources; a fake implements the same port for use-case tests. A static vendor API can be confined to that adapter without a global replacement hook. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What is a high-level module?

A module expressing business intent or use-case policy, such as approving a loan or placing an order. High-level describes semantic policy, not simply the topmost HTTP controller or folder. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 What is a low-level module?

A mechanism such as SQL access, SMTP transport, file storage, or a vendor SDK adapter. It implements how work is performed rather than deciding the business rule that requires it. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Edge cases

Test invalid input, rejection, unknown completion, cancellation, and replay semantics. Do not log Body or credentials. Accepted must be defined precisely; provider acceptance is not necessarily final delivery. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Trade-offs

A meaningful adapter translates semantics and protects a volatile boundary. A wrapper mirroring every SDK method adds little isolation. Keep real integration tests for the adapter. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

---

### 🔵 6.2 **(M)** What does "depend on abstractions" mean?

#### Interview-ready answer

Compile-time policy dependencies should point to stable capabilities expressed in policy terms, not concrete infrastructure implementations. An interface, abstract type, or delegate can be the seam, but its types and semantics must also be independent of volatile details. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Brief explanation

An IOrderStore returning domain-oriented results is different from ISqlWrapper exposing SqlConnection. The latter may hide a class name while leaving policy coupled to SQL semantics. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Code example

Use the explained example under [🔵 6.1 (J) What does DIP say?](#-61-j-what-does-dip-say). Policy knows delivery intent/outcomes, not SMTP or SDK types. An infrastructure adapter translates vendor requests/errors and owns resources; a fake implements the same port for use-case tests. A static vendor API can be confined to that adapter without a global replacement hook. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Follow-up questions and answers

##### 🟣 What's the alternative?

Policy directly constructs or imports a database/vendor implementation, so technology changes propagate into business code. Direct concrete dependence remains appropriate for stable values and local helpers; inversion is selective. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Edge cases

Test invalid input, rejection, unknown completion, cancellation, and replay semantics. Do not log Body or credentials. Accepted must be defined precisely; provider acceptance is not necessarily final delivery. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Trade-offs

A meaningful adapter translates semantics and protects a volatile boundary. A wrapper mirroring every SDK method adds little isolation. Keep real integration tests for the adapter. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

---

### 🔵 6.3 **(M)** What is the difference between DIP, dependency injection, and inversion of control?

#### Interview-ready answer

DIP is a design principle about dependency direction. Dependency injection is a construction technique that supplies collaborators instead of having a class locate/create them. Inversion of control is broader: a framework or external coordinator controls execution or construction. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Brief explanation

You can inject a concrete SQL client and still violate DIP. You can apply DIP with manual constructor wiring and no container. A UI event framework uses IoC even if your business dependencies are not inverted. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Follow-up questions and answers

##### 🟣 Can you apply one without the others?

Yes. Manual injection can support DIP without a container; injection of volatile concrete types is DI without DIP. IoC can govern callbacks without changing dependency direction. They overlap but are not synonyms. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

---

### 🔵 6.4 **(M)** Can depending on an interface still violate DIP?

#### Interview-ready answer

Yes. If the interface lives in infrastructure and exposes vendor types, database transactions, or low-level policy assumptions, high-level code still depends on those details. The interface's ownership and semantics matter. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Brief explanation

An IPaymentClient accepting VendorChargeRequest forces checkout to know the SDK. A policy-facing port accepts amount/currency and an operation key, then the adapter translates. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Code example

Use the explained example under [🔵 6.1 (J) What does DIP say?](#-61-j-what-does-dip-say). Policy knows delivery intent/outcomes, not SMTP or SDK types. An infrastructure adapter translates vendor requests/errors and owns resources; a fake implements the same port for use-case tests. A static vendor API can be confined to that adapter without a global replacement hook. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Follow-up questions and answers

##### 🟣 Give an example.

ISqlOrderRepository.Get(SqlConnection connection, SqlTransaction transaction) leaks persistence into business logic. Prefer a use-case-facing store contract whose implementation owns the SQL resources and exposes meaningful outcomes. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Edge cases

Test invalid input, rejection, unknown completion, cancellation, and replay semantics. Do not log Body or credentials. Accepted must be defined precisely; provider acceptance is not necessarily final delivery. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Trade-offs

A meaningful adapter translates semantics and protects a volatile boundary. A wrapper mirroring every SDK method adds little isolation. Keep real integration tests for the adapter. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

---

### 🔵 6.5 **(M)** When is depending directly on a concrete type appropriate?

#### Interview-ready answer

For stable immutable values, DTOs, cohesive pure algorithms, and local implementation details whose change does not threaten policy. Abstraction is useful at volatile or independently varying boundaries, not every new expression. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Brief explanation

Use Money and a tested local TaxCalculator directly if they express stable policy. Invert a payment SDK or clock when isolation, substitution, or deterministic testing provides concrete value. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Follow-up questions and answers

##### 🟣 What signals tell you to invert?

Repeated technology changes, multiple implementations, costly external test setup, independent release ownership, or vendor details spreading into policy. An abstraction should make a named change local and have a clear behavioral contract. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

---

### 🔵 6.6 **(M)** What is a composition root?

#### Interview-ready answer

The application boundary where the complete object graph is assembled, configured, and validated. It selects implementations, lifetimes, options, and decorators. Business objects receive their dependencies and do not resolve them from the container. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Brief explanation

Program/startup and module registration functions form a root; each host can compose the same application policy differently. Manual wiring is also a composition root. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Code example

ASP.NET Core Web SDK, C# 12 or later. Independent minimal host example; not a full business application.

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var builder = WebApplication.CreateBuilder(args);
builder.Host.UseDefaultServiceProvider((context, options) =>
{
    options.ValidateScopes = true;
    options.ValidateOnBuild = true;
});
builder.Services.AddScoped<RequestState>();
builder.Services.AddScoped<RequestHandler>();
var app = builder.Build();
app.MapGet("/scope-id", (RequestHandler handler) => handler.ScopeId);
app.Run();

public sealed class RequestState
{
    public System.Guid Id { get; } = System.Guid.NewGuid();
}
public sealed class RequestHandler(RequestState state)
{
    public System.Guid ScopeId => state.Id;
}
```

##### How this code relates to the answer

The host assembles one graph and explicitly enables validation. RequestHandler and RequestState share a request scope; changing the handler to singleton would create an invalid scoped capture detected by validation. The endpoint is only an observable lifetime demonstration. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What belongs there?

Registrations, validated options, implementation selection, lifetime decisions, decorator ordering, and host-specific adapters. Keep business decisions and request processing outside it; composition should describe construction, not become a god workflow. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Edge cases

Validate factory bodies/open-generic closures through composition tests, plus options and environment variants. Do not call BuildServiceProvider during registration or resolve scoped work from the root. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Trade-offs

Validation has startup cost but catches important defects. Keep it and measure cold start before optimizing; it is not a proof of every behavioral or security contract. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

---

### 🔵 6.7 **(S)** A controller directly creates `SqlConnection`, `SmtpClient`, and a payment SDK client.

#### Interview-ready answer

Move the use case into an application handler and inject narrow policy-facing ports. Infrastructure adapters own connections, transport clients, and SDK mapping. The controller should translate HTTP input/outcomes, not orchestrate low-level resource construction. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Brief explanation

Avoid wrappers that expose the entire SDK unchanged. Choose operations the use case needs, define failure/idempotency semantics, and test the adapter against the real provider separately. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Code example

Use the explained example under [🔵 6.1 (J) What does DIP say?](#-61-j-what-does-dip-say). Policy knows delivery intent/outcomes, not SMTP or SDK types. An infrastructure adapter translates vendor requests/errors and owns resources; a fake implements the same port for use-case tests. A static vendor API can be confined to that adapter without a global replacement hook. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Follow-up questions and answers

##### 🟣 How would you invert these dependencies?

Introduce order persistence, notification, and payment capabilities in application terms; implement them in infrastructure and compose them at startup. Keep resource ownership inside adapters or factories with explicit disposal contracts. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 Without creating meaningless wrappers?

Do not mirror every SqlConnection or SDK method. Expose operations such as SaveOrderAsync or ChargeAsync with domain-oriented input and typed outcomes. If a concrete framework abstraction already fits the boundary, reuse it instead of adding a pass-through interface. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 What if the SDK has a static API?

Isolate static calls in one adapter implementing the policy port. Tests use a fake port; adapter integration tests exercise the static SDK. Avoid a global mutable hook or service locator to swap the static dependency. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Edge cases

Test invalid input, rejection, unknown completion, cancellation, and replay semantics. Do not log Body or credentials. Accepted must be defined precisely; provider acceptance is not necessarily final delivery. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Trade-offs

A meaningful adapter translates semantics and protects a volatile boundary. A wrapper mirroring every SDK method adds little isolation. Keep real integration tests for the adapter. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

---

### 🔵 6.8 **(S)** Business code calls `IServiceProvider.GetRequiredService<T>()` based on runtime conditions.

#### Interview-ready answer

That hides dependencies and lifetime assumptions inside execution. Replace it with explicit collaborators or a narrow typed resolver/factory for the genuine variation. Keep container access at the composition/hosting boundary, not in domain decisions. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Brief explanation

A payment selector can resolve a provider key from a prebuilt map. The business service sees the selector contract and cannot request arbitrary services or accidentally capture a scoped dependency. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;

public sealed record ChargeRequest(Guid OperationId, decimal Amount, string Currency);
public enum ChargeStatus { Accepted, Rejected, Unknown }
public sealed record ChargeResult(ChargeStatus Status, string? Reference);
public interface IPaymentGateway
{
    string Key { get; }
    Task<ChargeResult> ChargeAsync(ChargeRequest request, CancellationToken ct);
}
public sealed class GatewayRegistry
{
    private readonly Dictionary<string, IPaymentGateway> gateways =
        new(StringComparer.OrdinalIgnoreCase);
    public GatewayRegistry(IEnumerable<IPaymentGateway> implementations)
    {
        foreach (var gateway in implementations)
        {
            if (string.IsNullOrWhiteSpace(gateway.Key) ||
                !gateways.TryAdd(gateway.Key, gateway))
                throw new InvalidOperationException("Invalid or duplicate gateway key.");
        }
    }
    public IPaymentGateway Get(string key) =>
        gateways.TryGetValue(key, out var gateway) ? gateway :
        throw new ArgumentException("Unknown gateway.", nameof(key));
}

public sealed class PaymentProcessor(GatewayRegistry gateways)
{
    public Task<ChargeResult> ProcessAsync(string providerKey,
        ChargeRequest request, CancellationToken ct)
    {
        ArgumentNullException.ThrowIfNull(request);
        if (request.OperationId == Guid.Empty || request.Amount <= 0 ||
            string.IsNullOrWhiteSpace(request.Currency))
            throw new ArgumentException("Invalid charge request.", nameof(request));
        ct.ThrowIfCancellationRequested();
        return gateways.Get(providerKey).ChargeAsync(request, ct);
    }
}
```

##### How this code relates to the answer

PaymentProcessor validates the shared request and delegates through the selected gateway, replacing the growing provider conditional. The registry selects a registered capability without exposing IServiceProvider to business code. New adapters implement the same charge contract; the caller does not grow provider branches. Accepted means the documented provider outcome, not necessarily settlement. The adapter must validate requests, map failures, and use OperationId for provider-supported idempotency. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 How would you replace this service-locator design?

Inject a typed factory or strategy registry that exposes only the needed capability. If selection is business policy, keep that policy explicit and separate from registration lookup. Validate unknown keys and duplicate registrations. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 What's the impact on testability?

Constructor dependencies become visible, so tests supply focused fakes without building a container. Missing capabilities fail earlier, and tests can exercise selection independently. Integration tests still validate the real composition root. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Edge cases

Test unknown/duplicate keys, key casing, invalid amounts/currencies, provider rejection, and ambiguous completion. The registry borrows implementations; it does not dispose them. Its lifetime must not outlive scoped gateways. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Trade-offs

A registry is useful for real independent provider variation. A fixed data-only rule may be clearer as a switch or table. Business routing policy is separate from implementation lookup. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

---

### 🔵 6.9 **(S)** Why is injecting `IServiceProvider` into business logic usually a design smell?

#### Interview-ready answer

It permits arbitrary runtime resolution, hides required dependencies, and mixes construction/lifetime management with policy. Tests often need a container, and failures move from startup to particular branches. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Brief explanation

A typed factory preserves dynamic choice while constraining the dependency graph. The smell is uncontrolled resolution, not the mere existence of IServiceProvider in hosting infrastructure. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Follow-up questions and answers

##### 🟣 When is it acceptable?

At composition roots, framework activation adapters, and background scope boundaries where construction is the responsibility. Keep the usage narrow, resolve within an owned scope, and never retain scoped objects beyond it. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

---

### 🔵 6.10 **(S)** A service has 14 constructor dependencies.

#### Interview-ready answer

The count is a review signal, not a proof of violation. Map dependencies to use cases, change actors, and invariants. If separate groups serve independent workflows, extract handlers/policies. If one legitimate coordinator needs them, consider whether some cohesive capabilities can own sub-workflows. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Brief explanation

Do not hide the same dependencies in a ServiceDependencies bag. That reduces visible parameter count without reducing coupling or responsibility. Cross-cutting concerns may move to decorators where semantics permit. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Follow-up questions and answers

##### 🟣 Would parameter grouping solve the problem?

Only if the group represents a real cohesive capability or immutable request value. A dependency bag or injected service provider merely hides the problem and makes tests less explicit. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 Or does the class need different responsibility boundaries?

Often yes, if dependencies cluster around unrelated workflows. Extract cohesive handlers or policies, keeping one coordinator only for the genuine end-to-end use case. Do not split atomic invariants arbitrarily. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 How would you decide?

Inspect dependency usage per method, co-change history, business ownership, and test setup. Compare a realistic next change before/after extraction. Keep the simplest design that localizes it without creating more coordination. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

---

### 🔵 6.11 **(S)** What is a stable dependency vs a volatile dependency?

#### Interview-ready answer

A stable dependency has a durable contract and low likelihood of change that affects its consumers; a volatile dependency changes with technology, provider, configuration, or external policy. Stability is contextual, not equivalent to interface versus class. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Brief explanation

Money may be a stable concrete value, while IVendorApi can be volatile despite being an interface. Point policy toward stable semantic contracts and keep volatile mechanisms behind adapters. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Follow-up questions and answers

##### 🟣 Why does direction matter?

If stable policy imports volatile details, detail changes ripple inward and complicate testing. When details implement policy-facing contracts, replacement stays at the edge. Runtime calls can still go outward while compile-time dependencies point inward. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

---

### 🔵 6.12 **(S)** What is the difference between an abstract and a concrete dependency?

#### Interview-ready answer

An abstract dependency expresses a capability independent of a particular implementation; a concrete dependency selects an implementation. Neither is inherently good or bad. A poorly shaped abstraction can leak more detail than a stable concrete value. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Brief explanation

In layered/clean designs, domain/application policy owns needed contracts, infrastructure implements them, and the host composes them. Local concrete helpers can remain within the policy layer when they are not volatile mechanisms. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Follow-up questions and answers

##### 🟣 Where should each live in a layered architecture?

Policy-facing ports live with the consumer/application core or a deliberately governed contract module. Infrastructure adapters live outside. Concrete domain values remain in the domain. The composition root references both to assemble the graph. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

---

### 🔵 6.13 **(L)** How do you decide when to introduce an abstraction for a dependency?

#### Interview-ready answer

Name the variation or isolation benefit, define the client contract, and compare the abstraction cost against direct use. Introduce a seam for volatile I/O, external extension, independent policies, or deterministic tests; avoid interfaces for trivial stable data. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Brief explanation

One implementation can justify a boundary, while several implementations do not guarantee a good contract. Review ownership, failure semantics, lifetimes, and compatibility before publishing the abstraction. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

---

### 🔵 6.14 **(A)** How do you govern DIP across a large system with multiple teams?

#### Interview-ready answer

Define policy ownership and permitted dependency directions, then enforce them with project references, architecture tests, and package rules. Provide narrow integration ports and anti-corruption adapters instead of sharing vendor or domain internals everywhere. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Brief explanation

Allow measured exceptions with rationale, owner, and review trigger. Keep composition local to each host/module and avoid a central abstraction package that creates a new organization-wide coupling point. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

---

### Quick Revision

#### 30-second answer

DIP protects policy from volatile mechanisms through policy-shaped contracts. DI supplies dependencies; IoC is broader control inversion. Keep construction at the composition root, use typed factories for dynamic choice, and depend directly on stable concrete values when that is simpler.

#### Common interview traps

- An interface can still leak infrastructure and violate DIP.
- A container is not required for dependency inversion.
- A dependency bag hides constructor complexity without fixing responsibility.

---

## 7. SOLID Interactions & Trade-offs

### 🔵 7.1 **(M)** How do OCP and DIP reinforce each other?

#### Interview-ready answer

DIP puts a stable contract between policy and volatile implementations; OCP uses that seam to add supported variations without repeatedly editing policy. Neither helps if the abstraction exposes provider details or the new implementation changes the promised behavior. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

A payment port supports new adapters while checkout stays stable. Provider-specific routing can evolve separately, but amount, outcome, and idempotency semantics remain shared. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;

public sealed record ChargeRequest(Guid OperationId, decimal Amount, string Currency);
public enum ChargeStatus { Accepted, Rejected, Unknown }
public sealed record ChargeResult(ChargeStatus Status, string? Reference);
public interface IPaymentGateway
{
    string Key { get; }
    Task<ChargeResult> ChargeAsync(ChargeRequest request, CancellationToken ct);
}
public sealed class GatewayRegistry
{
    private readonly Dictionary<string, IPaymentGateway> gateways =
        new(StringComparer.OrdinalIgnoreCase);
    public GatewayRegistry(IEnumerable<IPaymentGateway> implementations)
    {
        foreach (var gateway in implementations)
        {
            if (string.IsNullOrWhiteSpace(gateway.Key) ||
                !gateways.TryAdd(gateway.Key, gateway))
                throw new InvalidOperationException("Invalid or duplicate gateway key.");
        }
    }
    public IPaymentGateway Get(string key) =>
        gateways.TryGetValue(key, out var gateway) ? gateway :
        throw new ArgumentException("Unknown gateway.", nameof(key));
}

public sealed class PaymentProcessor(GatewayRegistry gateways)
{
    public Task<ChargeResult> ProcessAsync(string providerKey,
        ChargeRequest request, CancellationToken ct)
    {
        ArgumentNullException.ThrowIfNull(request);
        if (request.OperationId == Guid.Empty || request.Amount <= 0 ||
            string.IsNullOrWhiteSpace(request.Currency))
            throw new ArgumentException("Invalid charge request.", nameof(request));
        ct.ThrowIfCancellationRequested();
        return gateways.Get(providerKey).ChargeAsync(request, ct);
    }
}
```

##### How this code relates to the answer

PaymentProcessor validates the shared request and delegates through the selected gateway, replacing the growing provider conditional. The registry selects a registered capability without exposing IServiceProvider to business code. New adapters implement the same charge contract; the caller does not grow provider branches. Accepted means the documented provider outcome, not necessarily settlement. The adapter must validate requests, map failures, and use OperationId for provider-supported idempotency. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What about LSP and ISP?

LSP makes replacement safe, while ISP avoids requiring capabilities an implementation cannot honor. Splitting charging from refunds lets a charge-only provider remain truthful instead of throwing from a mandatory refund operation. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Test unknown/duplicate keys, key casing, invalid amounts/currencies, provider rejection, and ambiguous completion. The registry borrows implementations; it does not dispose them. Its lifetime must not outlive scoped gateways. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

A registry is useful for real independent provider variation. A fixed data-only rule may be clearer as a switch or table. Business routing policy is separate from implementation lookup. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 7.2 **(S)** Which SOLID principles can conflict?

#### Interview-ready answer

Practical design choices can create tension even when the goals align. OCP/DIP can add indirection, and aggressive ISP/SRP splitting can reduce cohesion. The conflict is usually over where to place a boundary, not whether correctness matters. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Treat behavior and invariants as non-negotiable, then compare realistic change locality, readability, compatibility, and measured runtime costs. Prefer a smaller reversible design over theoretical purity. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Follow-up questions and answers

##### 🟣 Give a concrete example.

Splitting one order transaction into separate tiny validators, savers, and commit services can make atomicity and sequencing harder to understand. The apparent SRP gain can undermine cohesive ownership of the use case. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 How would you resolve the conflict?

Keep the transaction/workflow coordinator together, extract independently changing policies and mechanisms, and document the boundary. Validate with a real change scenario and failure-path tests rather than counting types. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 7.3 **(S)** How does SRP interact with DRY?

#### Interview-ready answer

Both can centralize one authoritative responsibility, but DRY must target duplicated knowledge, not merely similar syntax. SRP separates independent change actors even when their current implementations look alike. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Sales and billing may both calculate a percentage today but mean different policies. Sharing one helper can force unrelated changes together. Share a stable mathematical primitive, not a coincidentally similar business rule. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 When do they conflict?

When deduplicating similar code couples independent domains, or when splitting responsibilities duplicates one genuinely shared policy. Decide whether the knowledge and owner are the same; accept small duplication when meanings differ. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 7.4 **(S)** How does OCP interact with simplicity?

#### Interview-ready answer

A narrow extension seam can simplify a system with repeated independent variations. A speculative framework can make a simple workflow harder to read. Simplicity includes future change cost as well as current line count. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Keep a local switch for fixed categories, but extract a provider strategy when additions repeatedly disturb stable policy. Both can be simple in the right context. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;

public enum TaxCategory { Standard, Reduced, Exempt }
public static class TaxCalculator
{
    public static decimal Calculate(decimal taxableAmount, TaxCategory category)
    {
        if (taxableAmount < 0)
            throw new ArgumentOutOfRangeException(nameof(taxableAmount));
        decimal rate = category switch
        {
            TaxCategory.Standard => 0.10m,
            TaxCategory.Reduced => 0.05m,
            TaxCategory.Exempt => 0m,
            _ => throw new ArgumentOutOfRangeException(nameof(category))
        };
        return decimal.Round(taxableAmount * rate, 2,
            MidpointRounding.ToEven);
    }
}
```

##### How this code relates to the answer

All fixed cases remain visible in one authoritative calculator. Calculate(100m, Standard) returns 10m in this illustrative rule. Unknown enum values fail explicitly. Rates and rounding are invented solely for the coding example and are not real tax guidance. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 When does OCP lead to over-engineering?

When hooks, factories, and registries are introduced before real variability exists, or when every constant becomes a strategy. Ask which current change becomes safer and what invalid combinations the extension model permits. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Test each category, zero/negative input, unknown enum values, decimal overflow, and midpoint rounding. A real policy needs currency, jurisdiction, effective date, and approved rounding rules. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

Keep this simple while cases are fixed and data-only. Extract strategies when categories gain independent behavior/dependencies or external extension requirements. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 7.5 **(S)** How does ISP interact with cohesion?

#### Interview-ready answer

ISP creates client-specific cohesive roles, not arbitrary fragments. Splitting a broad interface helps when clients need different capabilities; splitting a protocol that every client needs together can reduce cohesion. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Keep a transaction lifecycle coherent, while separating optional reporting or messaging roles. The client usage matrix is stronger evidence than a target number of methods. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 When does interface splitting reduce cohesion?

When related operations share state/lifecycle and always evolve together, yet callers must assemble several fragments to perform one valid action. Consolidate that protocol while retaining truly optional capabilities. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 7.6 **(S)** How does DIP interact with performance?

#### Interview-ready answer

DIP can introduce dispatch, wrappers, allocations, and construction work, but the cost is workload- and runtime-dependent. JIT optimization can remove some indirection, and I/O often dominates. Measure before removing useful boundaries. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Keep a coarse policy port at the service edge and use direct/generic batch processing inside a measured hot kernel. Dependency direction can remain sound even if the inner algorithm uses concrete storage. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;

public interface ITransform { double Apply(double value); }
public readonly struct Scale(double factor) : ITransform
{
    public double Apply(double value) => value * factor;
}
public static class CalculationKernel
{
    public static double Sum<TTransform>(ReadOnlySpan<double> values,
        TTransform transform) where TTransform : struct, ITransform
    {
        double total = 0;
        foreach (double value in values)
            total += transform.Apply(value);
        return total;
    }
}
```

##### How this code relates to the answer

The constrained generic preserves the struct type rather than converting it to an interface reference for each sample. The interface still defines the capability, so this is not abandoning DIP. Compare against interface/concrete alternatives on the actual runtime; no performance result is claimed. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 When does indirection cost too much?

When profiles show it materially consumes the latency/CPU budget and a representative alternative improves end-to-end outcomes without breaking contracts. Three interface calls alone are not evidence. Inspect allocation, inlining, cache locality, and call frequency. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Edge cases

Test empty input, NaN/infinity, overflow behavior, and numerical precision. Converting transform to ITransform inside the loop can box. Generic specialization/code size and large struct copies also need measurement. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

A concrete/constrained internal kernel can coexist with a coarse application port. Runtime heterogeneous strategy selection is simpler with interface references; use the generic path only when its benefits justify complexity. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 7.7 **(S)** Which two principles are most often in tension in real codebases?

#### Interview-ready answer

There is no universal pair. A common design tension is SRP versus overly aggressive ISP splitting: one cohesive workflow becomes many fragments. OCP/DIP also often compete with simplicity when variation is speculative. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Explain the observed tension in your project, the protected contract, and the evidence behind the compromise. Avoid presenting subjective frequency as a measured industry fact. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 Why?

The principles guide different aspects of boundaries. A decision that reduces one client's surface can increase another client's coordination cost. Balance independent change ownership against the need to keep one invariant understandable. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 7.8 **(L)** How do you decide which principle takes priority when they conflict?

#### Interview-ready answer

First preserve correctness, security, and explicit contracts. Then optimize for the most likely change and the measured operational constraints. Compare alternatives through a concrete requirement, tests, and a small prototype when necessary. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Choose a reversible local exception when the abstraction cost is disproportionate. Record what would trigger reconsideration rather than declaring one principle universally superior. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 7.9 **(A)** How do you document principled exceptions to SOLID in a codebase?

#### Interview-ready answer

Use an architecture decision record stating the context, protected invariants, options considered, chosen exception, evidence, risks, owner, and review trigger. Keep the exception narrow and enforce the surrounding boundaries. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

For a concrete hot-path dependency, record the profile and benchmark, why the interface remains at the outer boundary, and what future variability would justify reintroducing a seam. Avoid permanent blanket exemptions. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

---

### Quick Revision

#### 30-second answer

SOLID goals reinforce each other, but boundary choices create trade-offs. Preserve correctness and contracts first, then use change evidence, cohesion, simplicity, and measured performance. Document narrow exceptions with owners and review triggers.

#### Common interview traps

- Similar syntax is not necessarily duplicated business knowledge.
- No principle has a universal priority independent of context.
- Indirection cost must be measured, not inferred from interface count.

---

## 8. C# Type Choices for SOLID

### 🔵 8.1 **(M)** When should a C# design use an interface vs an abstract class vs a delegate vs a concrete class?

#### Interview-ready answer

Use an interface for a cohesive capability across unrelated types, an abstract class for intentionally shared state/lifecycle with safe extension hooks, a delegate for one supplied operation, and a concrete class for stable cohesive behavior. Choose by contract and ownership, not a universal interface rule. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

An export capability can be an interface; a one-off price transformation can be `Func<decimal,decimal>`; Money remains concrete. Stateful inheritance creates more obligations than a simple capability contract. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What does each enable?

Interfaces support multiple roles and independent implementations. Abstract classes share implementation/state and template workflows. Delegates inject a single callable operation. Concrete classes make one implementation explicit and often reduce navigation. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 What does each cost?

Interfaces add contract/versioning and possible dispatch; abstract classes add inheritance coupling and protected-state risks; delegates can hide semantics and capture closures; concrete types couple callers to that implementation. Runtime costs require measurement. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 8.2 **(S)** How do covariance and contravariance relate to LSP?

#### Interview-ready answer

They describe type-safe substitution for generic producers and consumers. Covariance permits a producer of a derived reference type where a producer of the base is expected; contravariance permits a consumer of the base where a consumer of the derived is needed. [Generic variance](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/covariance-contravariance/variance-in-generic-interfaces)

#### Brief explanation

The compiler restricts in/out positions to preserve type safety. This does not prove behavioral LSP: an enumerable can still violate ordering or freshness promises. Mutable generic collections are normally invariant. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Independent C# design excerpt; real adapters/collaborators are not supplied.

```csharp
using System;
using System.Collections.Generic;

public static class VarianceDemo
{
    public static void Run()
    {
        IEnumerable<string> names = new[] { "Order" };
        IEnumerable<object> objects = names; // Covariant producer.
        Action<object> consumeObject = value => Console.WriteLine(value);
        Action<string> consumeString = consumeObject; // Contravariant consumer.
        consumeString("Order");
        object[] alias = new string[1]; // Legal array covariance.
        try { alias[0] = 42; }
        catch (ArrayTypeMismatchException)
        { Console.WriteLine("Array store rejected"); }
    }
}
```

##### How this code relates to the answer

The producer conversion and consumer conversion are type-safe for reference types. The array conversion is legal but a write of 42 fails at runtime because the actual array stores strings. Run prints Order and Array store rejected. No execution is claimed. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 Give an example of each.

Covariance: `IEnumerable<string>` can be assigned to `IEnumerable<object>`. Contravariance: `Action<object>` can be used as `Action<string>` because it accepts every string. These conversions apply to reference types; `List<string>` is not `List<object>`. [Generic variance](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/covariance-contravariance/variance-in-generic-interfaces)

#### Edge cases

`List<string>` is not `List<object>`; generic variance does not apply to value-type arguments. Read-only API shape is not deep immutability. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

Use covariant producer views and invariant mutable collections rather than relying on runtime array-store checks. [Generic variance](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/concepts/covariance-contravariance/variance-in-generic-interfaces)

---

### 🔵 8.3 **(S)** When would you use a generic constraint instead of an interface?

#### Interview-ready answer

A constraint is not necessarily an alternative to an interface: where T : IPolicy still uses that contract. Use a constrained generic when preserving the concrete type, compile-time capabilities, or avoiding struct boxing in a measured kernel matters. Use an interface reference for runtime heterogeneous selection. [Generic constraints](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters)

#### Brief explanation

Generic specialization can improve a hot loop but increases code size and API complexity. Keep the outer service contract simple and benchmark the actual runtime path. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;

public interface ITransform { double Apply(double value); }
public readonly struct Scale(double factor) : ITransform
{
    public double Apply(double value) => value * factor;
}
public static class CalculationKernel
{
    public static double Sum<TTransform>(ReadOnlySpan<double> values,
        TTransform transform) where TTransform : struct, ITransform
    {
        double total = 0;
        foreach (double value in values)
            total += transform.Apply(value);
        return total;
    }
}
```

##### How this code relates to the answer

The constrained generic preserves the struct type rather than converting it to an interface reference for each sample. The interface still defines the capability, so this is not abandoning DIP. Compare against interface/concrete alternatives on the actual runtime; no performance result is claimed. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What's the trade-off?

Constrained generics retain type information and may enable optimization, but can complicate DI, heterogeneous collections, and public APIs. Interface references simplify runtime substitution but may box value types. Neither approach is automatically faster. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Test empty input, NaN/infinity, overflow behavior, and numerical precision. Converting transform to ITransform inside the loop can box. Generic specialization/code size and large struct copies also need measurement. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

A concrete/constrained internal kernel can coexist with a coarse application port. Runtime heterogeneous strategy selection is simpler with interface references; use the generic path only when its benefits justify complexity. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 8.4 **(S)** When would you use a record instead of a class for a domain concept?

#### Interview-ready answer

Use a record when value-oriented equality and copying fit the concept, such as an immutable request or value object. Use a class for identity, lifecycle, and controlled mutation. A record is still a class or struct depending on its declaration, so the comparison is about semantics. [Record equality and copying](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record)

#### Brief explanation

Record equality delegates to members; collection members may compare by identity, and with copies are shallow. Do not model a mutable entity as a record solely to save boilerplate. [Record equality and copying](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;

public sealed record CustomerDto(Guid Id, string DisplayName);
public readonly record struct Sample(double Value);
public sealed class Order
{
    public Guid Id { get; }
    public decimal Total { get; private set; }
    public Order(Guid id, decimal total)
    {
        if (id == Guid.Empty || total < 0)
            throw new ArgumentException("Invalid order.");
        Id = id; Total = total;
    }
    public void ReviseTotal(decimal total)
    {
        if (total < 0) throw new ArgumentOutOfRangeException(nameof(total));
        Total = total;
    }
}
```

##### How this code relates to the answer

CustomerDto is a concrete value-oriented data shape, Sample is a small copied value, and Order has identity plus controlled mutation. None needs a mirrored interface merely to satisfy SOLID. Choose equality deliberately; record members containing arrays/lists do not automatically gain deep value equality. [Record equality and copying](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record)

#### Follow-up questions and answers

##### 🟣 How does that affect substitutability?

Record-class equality includes runtime-type/equality-contract behavior, so derived records are not interchangeable as equal values merely because base fields match. Behavioral LSP still needs explicit contracts. Seal value records when extension would make equality ambiguous. [Record equality and copying](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record)

#### Edge cases

Test default struct state, record shallow copying, entity invariant updates, and equality/hash behavior. Structs can live inside heap objects/arrays and can box; they are not always stack allocations. [Record equality and copying](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record)

#### Trade-offs

Concrete values reduce duplicate surfaces. Use capability interfaces for behavior/variation, not as a blanket replacement for DTOs or immutable values. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 8.5 **(S)** When would you use a struct instead of a class?

#### Interview-ready answer

Use a small value with copy semantics, no shared identity, and useful inline storage, especially in measured data-intensive code. Prefer readonly structs for public values. Use classes for shared mutation, resource ownership, and identity. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Structs are not guaranteed to live on the stack; they can be embedded in arrays or heap objects and boxed. Large copies and invalid default states can outweigh allocation savings. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Use the explained example under [🔵 8.4 (S) When would you use a record instead of a class for a domain concept?](#-84-s-when-would-you-use-a-record-instead-of-a-class-for-a-domain-concept). CustomerDto is a concrete value-oriented data shape, Sample is a small copied value, and Order has identity plus controlled mutation. None needs a mirrored interface merely to satisfy SOLID. Choose equality deliberately; record members containing arrays/lists do not automatically gain deep value equality. [Record equality and copying](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record)

#### Follow-up questions and answers

##### 🟣 How does that affect polymorphism?

Structs can implement interfaces but cannot inherit from a user class. Converting an ordinary struct to an interface can box it; constrained generics can avoid that in appropriate cases. Runtime heterogeneous polymorphism may therefore add allocation/copy costs. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Test default struct state, record shallow copying, entity invariant updates, and equality/hash behavior. Structs can live inside heap objects/arrays and can box; they are not always stack allocations. [Record equality and copying](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record)

#### Trade-offs

Concrete values reduce duplicate surfaces. Use capability interfaces for behavior/variation, not as a blanket replacement for DTOs or immutable values. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 8.6 **(S)** How does sealed affect LSP and OCP?

#### Interview-ready answer

Sealed prevents inheritance-based extension and reduces the need to support arbitrary subclass behavior. It does not eliminate OCP: callers can extend through composition, interfaces, delegates, or decorators. Sealing an already extensible public type can break consumers. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Seal types whose invariants or lifecycle cannot be safely overridden. Expose a narrow supported capability rather than protected internals if external variation is required. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 When would you seal a class that others might want to extend?

At initial API design when inheritance is not a supported contract, particularly for values, security-sensitive state, or resource owners. If it is already public and unsealed, evaluate existing subclasses and version the change rather than silently sealing it. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 8.7 **(S)** How do default interface members affect SOLID?

#### Interview-ready answer

They can evolve a contract with a valid fallback without forcing every ordinary existing implementation to add code on supported runtimes. They support OCP/versioning, but do not justify a fat interface or behavior that implementers cannot honor. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Defaults are invoked through interface dispatch and are not simply inherited class members. Verify runtime/language support and ambiguity. Ref-struct implementers require explicit instance implementations, so adding a default member can still be source-breaking. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;

public interface ITextExporter
{
    string Export(string title);
}
// Contract permits only cultures declared by SupportsCulture.
public interface ILocalizedTextExporter
{
    bool SupportsCulture(string culture);
    string Export(string title, string culture);
}
public sealed class LegacyExporterAdapter(ITextExporter legacy) : ILocalizedTextExporter
{
    public bool SupportsCulture(string culture) =>
        string.Equals(culture, "invariant", StringComparison.OrdinalIgnoreCase);
    public string Export(string title, string culture)
    {
        // This adapter truthfully supports only the old invariant format.
        if (!string.Equals(culture, "invariant", StringComparison.OrdinalIgnoreCase))
            throw new NotSupportedException("Legacy exporter supports invariant only.");
        return legacy.Export(title);
    }
}
public sealed class ExportApi(ILocalizedTextExporter exporter)
{
    [Obsolete("Use Export(title, culture).", error: false)]
    public string Export(string title) => Export(title, "invariant");
    public string Export(string title, string culture) => exporter.Export(title, culture);
}
```

##### How this code relates to the answer

The old overload remains as a binary/source migration path while the new overload is explicit. The adapter cannot manufacture localization; its capability contract must document invariant-only support or expose capability discovery. If the new contract mandates all cultures, this adapter would not satisfy it and a separate restricted contract is required. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Follow-up questions and answers

##### 🟣 What problems do they solve?

They can add convenience or derived behavior based on existing members while retaining old implementations. A default formatted logging overload can delegate to an existing core operation if that fallback preserves the contract. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 What problems do they create?

Behavior can be hidden in interfaces, defaults can conflict, target runtimes may not support them, and new semantics may not fit all implementers. They cannot provide instance fields or make an unsupported capability truthful. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Test old binaries, source recompilation, supported cultures, exception semantics, and every target runtime. Do not replace the old overload with one optional-parameter signature and assume old compiled calls survive. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

Adapters enable staged migration only where semantics can be preserved. Default interface methods are another option for valid common fallback behavior, not a universal compatibility guarantee. [Default interface implementations](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions) [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

---

### 🔵 8.8 **(L)** How do you choose between an interface, an abstract class, and a delegate when designing a new abstraction?

#### Interview-ready answer

Start with the client role and required protocol. Choose a delegate for one stateless operation, an interface for a multi-operation capability or runtime substitution, and an abstract class only when shared lifecycle/state is intentionally part of the extension contract. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Review ownership, error/cancellation semantics, lifetime, compatibility, and likely consumers. Prefer composition when inheritance would expose state or couple unrelated behaviors. Do not choose a more powerful mechanism than needed. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/) [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

---

### Quick Revision

#### 30-second answer

Choose types by identity, equality, lifecycle, capability, and variation. Interfaces express roles, delegates one operation, abstract classes supported shared lifecycle, and concrete types stable behavior. Records are not deep immutability; structs are not always stack storage; sealed types can still support composition-based extension.

#### Common interview traps

- A generic constraint can use an interface rather than replace it.
- Variance proves type safety, not every behavioral guarantee.
- Default interface members are not universally non-breaking.

---

## 9. Dependency Injection & Composition

### 🔵 9.1 **(M)** What are the DI lifetimes? What are the risks of each?

#### Interview-ready answer

Transient creates an instance per resolution, scoped reuses one per scope, and singleton reuses one for the provider lifetime. Risks include transient allocation/disposable retention, scoped use after disposal or singleton capture, and singleton concurrency/stale state. Choose from ownership and state. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Brief explanation

A captured transient can be valid if it tolerates singleton lifetime and concurrent use; it is not automatically illegal. Container-created disposables follow their owning scope, while externally supplied instances need explicit ownership. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Code example

ASP.NET Core Web SDK, C# 12 or later. Independent minimal host example; not a full business application.

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var builder = WebApplication.CreateBuilder(args);
builder.Host.UseDefaultServiceProvider((context, options) =>
{
    options.ValidateScopes = true;
    options.ValidateOnBuild = true;
});
builder.Services.AddScoped<RequestState>();
builder.Services.AddScoped<RequestHandler>();
var app = builder.Build();
app.MapGet("/scope-id", (RequestHandler handler) => handler.ScopeId);
app.Run();

public sealed class RequestState
{
    public System.Guid Id { get; } = System.Guid.NewGuid();
}
public sealed class RequestHandler(RequestState state)
{
    public System.Guid ScopeId => state.Id;
}
```

##### How this code relates to the answer

The host assembles one graph and explicitly enables validation. RequestHandler and RequestState share a request scope; changing the handler to singleton would create an invalid scoped capture detected by validation. The endpoint is only an observable lifetime demonstration. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Validate factory bodies/open-generic closures through composition tests, plus options and environment variants. Do not call BuildServiceProvider during registration or resolve scoped work from the root. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Trade-offs

Validation has startup cost but catches important defects. Keep it and measure cold start before optimizing; it is not a proof of every behavioral or security contract. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

---

### 🔵 9.2 **(S)** What is a captive dependency?

#### Interview-ready answer

A longer-lived object retains a dependency intended for a shorter lifetime. A singleton holding a request-scoped repository is the classic case. The retained object can outlive its state validity or disposal boundary. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Brief explanation

The defect is semantic lifetime mismatch, not merely registration syntax. Scope validation catches many scoped captures, but cannot prove every retained transient is safe. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Code example

C# 12. Requires Microsoft.Extensions.Hosting, DependencyInjection, and Logging. Excerpt: register a real scoped IBatchHandler and the hosted worker in the host; its business implementation is not supplied.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;

public interface IBatchHandler
{
    Task RunAsync(CancellationToken ct);
}
public sealed class BatchWorker(
    IServiceScopeFactory scopes, ILogger<BatchWorker> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            try
            {
                await using var scope = scopes.CreateAsyncScope();
                var handler = scope.ServiceProvider.GetRequiredService<IBatchHandler>();
                await handler.RunAsync(stoppingToken);
            }
            catch (OperationCanceledException) when (stoppingToken.IsCancellationRequested)
            {
                break;
            }
            catch (Exception ex)
            {
                logger.LogError(ex, "Batch failed; durable recovery policy applies.");
            }
            try { await Task.Delay(TimeSpan.FromSeconds(5), stoppingToken); }
            catch (OperationCanceledException) when (stoppingToken.IsCancellationRequested)
            { break; }
        }
    }
}
```

##### How this code relates to the answer

Each batch owns an async scope, and all handler work is awaited before disposal. Container access is confined to the hosting boundary. Register IBatchHandler scoped and BatchWorker with AddHostedService; the actual handler must implement durable replay/checkpoint behavior. Logging a failure is not a complete recovery policy. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What's the symptom?

Stale or cross-request state, disposed-object errors, retained memory, and concurrency faults. A captured DbContext may track old entities and be used concurrently, but each symptom needs evidence rather than assuming one cause. [DbContext lifetime](https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/)

##### 🟣 How would you detect it at startup?

Enable ValidateScopes and ValidateOnBuild, build the real host graph in tests, and exercise factory/open-generic registrations. Validation is not a complete lifetime proof, especially for dynamic factories and hidden references. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Edge cases

Test shutdown mid-batch, handler failure, disposal, and concurrent batches with separate scopes. Avoid retaining the handler or deferred queries after disposal. Long work needs bounded units/checkpoints where feasible. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Trade-offs

A singleton coordinator with per-unit scopes preserves ownership. Do not keep one DbContext for process lifetime or change it to singleton to avoid scope creation. [DbContext lifetime](https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/)

---

### 🔵 9.3 **(S)** A singleton service receives a scoped `DbContext` through constructor injection.

#### Interview-ready answer

The singleton captures a unit-of-work object for process lifetime, which is incompatible with DbContext's intended short lifetime and lack of concurrent-use support. Validation may fail; without it, tracking and request state can leak across operations. [DbContext lifetime](https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/)

#### Brief explanation

Make the consumer scoped for request work, or create a fresh context/scope per operation through an owned factory. Never use one context concurrently or return deferred queries after its scope ends. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Code example

Use the explained example under [🔵 9.2 (S) What is a captive dependency?](#-92-s-what-is-a-captive-dependency). Each batch owns an async scope, and all handler work is awaited before disposal. Container access is confined to the hosting boundary. Register IBatchHandler scoped and BatchWorker with AddHostedService; the actual handler must implement durable replay/checkpoint behavior. Logging a failure is not a complete recovery policy. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Follow-up questions and answers

##### 🟣 What failure modes can occur?

Startup validation failure, stale tracked entities, memory retention, concurrent-operation errors, and use after disposal if a short-lived scope supplied the instance. A long-lived context does not necessarily hold a connection open continuously, so diagnose connection symptoms separately. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 How would you correct the lifetime design?

Use a scoped service with AddDbContext for request units of work. A true singleton coordinator should inject IServiceScopeFactory or IDbContextFactory and create/dispose a fresh unit of work per operation, awaiting all work before disposal. [DbContext lifetime](https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/)

#### Edge cases

Test shutdown mid-batch, handler failure, disposal, and concurrent batches with separate scopes. Avoid retaining the handler or deferred queries after disposal. Long work needs bounded units/checkpoints where feasible. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Trade-offs

A singleton coordinator with per-unit scopes preserves ownership. Do not keep one DbContext for process lifetime or change it to singleton to avoid scope creation. [DbContext lifetime](https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/)

---

### 🔵 9.4 **(S)** A `BackgroundService` directly injects a scoped repository.

#### Interview-ready answer

Hosted services are registered as singletons and do not automatically receive a request scope. Inject a scope factory, create an async scope per unit of work, resolve the scoped handler inside it, await completion, and dispose it. Keep the singleton as a coordinator. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Brief explanation

For long work, define bounded batches/checkpoints and avoid retaining a DbContext for the entire process. In .NET 10 the entire ExecuteAsync body runs as background work; use explicit readiness/startup coordination if needed. [BackgroundService in .NET 10](https://learn.microsoft.com/en-us/dotnet/core/compatibility/extensions/10.0/backgroundservice-executeasync-task) [DbContext lifetime](https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/)

#### Code example

Use the explained example under [🔵 9.2 (S) What is a captive dependency?](#-92-s-what-is-a-captive-dependency). Each batch owns an async scope, and all handler work is awaited before disposal. Container access is confined to the hosting boundary. Register IBatchHandler scoped and BatchWorker with AddHostedService; the actual handler must implement durable replay/checkpoint behavior. Logging a failure is not a complete recovery policy. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Follow-up questions and answers

##### 🟣 How should scopes and disposal be handled for each iteration?

CreateAsyncScope with await using around one iteration or message, resolve inside it, and finish all awaited work before disposal. Do not fire-and-forget a task using that scoped repository. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 What if the work is long-running?

Choose scope duration from the actual unit of work, not an arbitrary loop. Use bounded batches and durable checkpoints where possible. Separate contexts for parallel operations and use a shutdown/drain policy that preserves recoverable work. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Edge cases

Test shutdown mid-batch, handler failure, disposal, and concurrent batches with separate scopes. Avoid retaining the handler or deferred queries after disposal. Long work needs bounded units/checkpoints where feasible. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Trade-offs

A singleton coordinator with per-unit scopes preserves ownership. Do not keep one DbContext for process lifetime or change it to singleton to avoid scope creation. [DbContext lifetime](https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/)

---

### 🔵 9.5 **(S)** Two application services depend on each other, causing a circular DI registration.

#### Interview-ready answer

The constructor cycle often reveals mixed workflows, bidirectional orchestration, or misplaced shared policy. Identify which service owns the use case, extract common policy or introduce a coordinator, and make dependencies acyclic. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Brief explanation

Do not merely inject Lazy, IServiceProvider, or setters to hide the cycle. Domain relationships can be cyclic while the construction/dependency graph remains acyclic. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Follow-up questions and answers

##### 🟣 What responsibility or workflow problem might this reveal?

Each service may be trying to orchestrate the other, or both may own parts of one invariant. Map calls and state ownership before deciding whether to merge, extract, or coordinate. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 How would you break the cycle?

Move shared decisions into a lower-level cohesive policy, let one application coordinator call both, or use an explicit event/workflow boundary when asynchronous semantics fit. Preserve transaction and failure behavior during the change. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

---

### 🔵 9.6 **(S)** What belongs in a composition root?

#### Interview-ready answer

Object graph assembly, implementation selection, lifetimes, options validation, decorator order, and host/module activation. It is the place where concrete infrastructure is intentionally known. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Brief explanation

Keep domain decisions in policies and use cases. Module registration methods can organize a large root, but should not create hidden nested containers or independently resolve business objects during registration. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Code example

Use the explained example under [🔵 9.1 (M) What are the DI lifetimes? What are the risks of each?](#-91-m-what-are-the-di-lifetimes-what-are-the-risks-of-each). The host assembles one graph and explicitly enables validation. RequestHandler and RequestState share a request scope; changing the handler to singleton would create an invalid scoped capture detected by validation. The endpoint is only an observable lifetime demonstration. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Follow-up questions and answers

##### 🟣 What doesn't?

Business branching, database writes, request processing, and arbitrary service location inside domain code. Heavy initialization belongs in explicit startup services with readiness/failure semantics, not constructors that obscure activation. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Edge cases

Validate factory bodies/open-generic closures through composition tests, plus options and environment variants. Do not call BuildServiceProvider during registration or resolve scoped work from the root. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Trade-offs

Validation has startup cost but catches important defects. Keep it and measure cold start before optimizing; it is not a proof of every behavioral or security contract. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

---

### 🔵 9.7 **(S)** What is a service locator?

#### Interview-ready answer

A mechanism through which code asks a global/provider registry for dependencies during execution instead of declaring them. It hides required collaborators and lifetime assumptions, making failures branch-dependent. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Brief explanation

A typed factory is different when its explicit responsibility is choosing/creating one bounded capability. Keep container-specific resolution inside that factory or hosting boundary. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Follow-up questions and answers

##### 🟣 Why is it an anti-pattern?

Business code can request anything, tests need hidden setup, and missing registrations appear at runtime. Constructor contracts become dishonest about what is needed. It also makes scoped lifetime misuse easier to conceal. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 When might it be acceptable?

Framework activation, plugin composition, and owned background scope boundaries. Restrict the resolver's surface and document ownership; do not use the exception to permit arbitrary container access throughout application logic. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

---

### 🔵 9.8 **(S)** How do you handle environment-specific composition?

#### Interview-ready answer

Select adapters at startup from validated environment/options while keeping the application contract identical. Test each supported configuration and fail fast on missing/ambiguous registrations. Avoid environment checks inside business policy. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Brief explanation

For feature flags, separate business selection from registration. Capture a coherent flag/config version per operation, and avoid switching implementation halfway through a stateful workflow. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Follow-up questions and answers

##### 🟣 What about feature-flagged implementations?

Register both behind a typed selector if runtime switching is needed, then choose at the operation boundary. Preserve contracts, state compatibility, and rollback. Do not capture a scoped implementation in a singleton selector. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

---

### 🔵 9.9 **(S)** How would you validate a DI graph at startup?

#### Interview-ready answer

Enable scope/build validation, validate options, and add composition tests resolving representative roots in proper scopes. Exercise factories, open generics, keyed selections, and each environment separately. Keep external connectivity checks distinct from graph construction. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Brief explanation

Avoid calling BuildServiceProvider during registration to fetch services, which can create duplicate singleton graphs. Use the host's final provider and explicit initialization phases. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Code example

Use the explained example under [🔵 9.1 (M) What are the DI lifetimes? What are the risks of each?](#-91-m-what-are-the-di-lifetimes-what-are-the-risks-of-each). The host assembles one graph and explicitly enables validation. RequestHandler and RequestState share a request scope; changing the handler to singleton would create an invalid scoped capture detected by validation. The endpoint is only an observable lifetime demonstration. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Follow-up questions and answers

##### 🟣 What would you check?

Missing/ambiguous constructors, cycles, scoped capture, duplicate or absent provider keys, decorator order, disposable ownership, options, and module completeness. ValidateOnBuild does not fully validate arbitrary factory bodies or all open-generic closures. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Edge cases

Validate factory bodies/open-generic closures through composition tests, plus options and environment variants. Do not call BuildServiceProvider during registration or resolve scoped work from the root. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Trade-offs

Validation has startup cost but catches important defects. Keep it and measure cold start before optimizing; it is not a proof of every behavioral or security contract. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

---

### 🔵 9.10 **(L)** What's your DI convention for lifetimes and scoping?

#### Interview-ready answer

Use scoped units of work for request/message state, singleton only for thread-safe process-wide state, and transient for cheap stateless services where ownership fits. No scoped capture by singletons; explicit scopes belong at hosting boundaries. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Brief explanation

Enable validation in CI and supported deployments, await all scoped work, and document factory ownership. Avoid root-resolved disposable transients and service location in business code. Lifetime changes need concurrency/disposal regression tests. [Async return contracts](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/async-return-types)

---

### 🔵 9.11 **(A)** How do you design a composition root for a large multi-module application?

#### Interview-ready answer

Give modules explicit registration entry points and public capabilities, with one host-owned composition graph. Keep module internals internal, register infrastructure at the edge, and validate permitted dependencies and supported configuration combinations. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Brief explanation

Define ordering and ownership for decorators/startup services, avoid circular registration callbacks, and test module roots plus full-host integration. Do not replace a monolithic Program file with many hidden service locators. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

---

### Quick Revision

#### 30-second answer

DI lifetimes encode ownership and state scope. A singleton must not capture scoped work; background coordinators create and dispose a scope per unit of work. Validate the real graph and configuration, including factories and variants, while keeping business logic free of container access.

#### Common interview traps

- Scope validation is not a complete proof of factory or transient safety.
- A long-lived DbContext is not thread-safe and may retain stale tracking state.
- Creating a second provider during registration can duplicate singleton graphs.

---

## 10. Decorators, Middleware & Cross-Cutting Concerns

### 🔵 10.1 **(M)** What is a decorator? How does it relate to SOLID?

#### Interview-ready answer

A decorator implements a contract and wraps another implementation to add behavior while delegating the core operation. It can preserve SRP by separating instrumentation or policy and support OCP by adding behavior through composition. LSP still requires the wrapper to preserve the promised semantics. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

A metrics decorator can time a notification send without changing its result or swallowing cancellation. Retry and caching are more invasive and need explicit idempotency/freshness contracts. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/) [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;
using System.Diagnostics;
using System.Threading;
using System.Threading.Tasks;

public sealed record Notification(Guid Id, string Destination);
public interface INotificationSender
{
    Task SendAsync(Notification notification, CancellationToken ct);
}
public interface ISendMetrics
{
    // Must not throw or expose message content.
    void Record(TimeSpan elapsed, string outcome);
}
public sealed class MeasuredSender(
    INotificationSender inner, ISendMetrics metrics) : INotificationSender
{
    public async Task SendAsync(Notification notification, CancellationToken ct)
    {
        long started = Stopwatch.GetTimestamp();
        string outcome = "failure";
        try
        {
            await inner.SendAsync(notification, ct);
            outcome = "success";
        }
        catch (OperationCanceledException)
        {
            outcome = "canceled";
            throw;
        }
        finally
        {
            metrics.Record(Stopwatch.GetElapsedTime(started), outcome);
        }
    }
}
```

##### How this code relates to the answer

The decorator awaits actual completion, preserves exceptions/cancellation, and records one operation outcome. It borrows inner/metrics and does not dispose container-owned collaborators. The non-throwing metrics contract matters: a telemetry failure must not replace the business result. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Edge cases

Test success, failure, cancellation, and metrics count. If placed outside retry it measures the whole operation; inside it measures attempts. Command retry/deduplication and read caching need separate explicit contracts. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/) [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

#### Trade-offs

Decorators isolate reusable behavior but add ordering/configuration complexity. Keep business invariants visible and test the assembled chain, not just individual wrappers. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 10.2 **(S)** When are decorators preferable to adding logging, caching, retries, or authorization directly to a service?

#### Interview-ready answer

Use them when the concern is reusable at a clear capability boundary and can be applied without obscuring business semantics. Keep domain-specific authorization or invariant decisions in the appropriate policy, even if enforcement is coordinated by a wrapper. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

A cache on a pure read differs from a cache on a send command. Retrying a side effect requires idempotency. Separate technical instrumentation from the business meaning of an outcome. [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

#### Code example

Use the explained example under [🔵 10.1 (M) What is a decorator? How does it relate to SOLID?](#-101-m-what-is-a-decorator-how-does-it-relate-to-solid). The decorator awaits actual completion, preserves exceptions/cancellation, and records one operation outcome. It borrows inner/metrics and does not dispose container-owned collaborators. The non-throwing metrics contract matters: a telemetry failure must not replace the business result. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Follow-up questions and answers

##### 🟣 What's the cost?

Additional layers, dispatch, state, configuration, and harder debugging of order. Some concerns add allocations or latency. Document the chain, trace stages, and measure hot paths instead of assuming wrapping is free. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 What ordering concerns arise?

Authorization must occur before exposing cached protected data; operation metrics may wrap retries while attempt metrics sit inside. Timeout/retry order changes the budget. Caching must not bypass policy checks or cache failures unintentionally. [Authorization and cache ordering](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/output?view=aspnetcore-10.0) [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

#### Edge cases

Test success, failure, cancellation, and metrics count. If placed outside retry it measures the whole operation; inside it measures attempts. Command retry/deduplication and read caching need separate explicit contracts. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/) [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

#### Trade-offs

Decorators isolate reusable behavior but add ordering/configuration complexity. Keep business invariants visible and test the assembled chain, not just individual wrappers. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 10.3 **(S)** A notification pipeline requires logging, retry, metrics, authorization, and caching.

#### Interview-ready answer

Separate the concerns, but first clarify caching: sending is a command, so ordinary response caching can suppress required side effects. Use durable idempotency/deduplication for repeated sends, or cache read-only template/lookup data. Authorize before returning protected cached results. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

An illustrative order is safe logging/operation metrics, authorization, durable idempotency coordination, bounded retry with attempt metrics, and transport. The exact chain depends on the contract; never treat one order as universal. [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

#### Code example

Use the explained example under [🔵 10.1 (M) What is a decorator? How does it relate to SOLID?](#-101-m-what-is-a-decorator-how-does-it-relate-to-solid). The decorator awaits actual completion, preserves exceptions/cancellation, and records one operation outcome. It borrows inner/metrics and does not dispose container-owned collaborators. The non-throwing metrics contract matters: a telemetry failure must not replace the business result. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Follow-up questions and answers

##### 🟣 How would decorators or middleware preserve SRP?

Each wrapper owns one technical policy and the core sender owns delivery. The application workflow retains business decisions. Keep contracts explicit so retries, authorization, and deduplication do not silently change outcomes. [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

##### 🟣 What order should they run in?

Authorize before protected cache/dedup result access. Put operation-level metrics outside retry and attempt metrics inside. Use one overall deadline and bounded per-attempt timeouts. Treat command deduplication separately from ordinary read caching. [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

##### 🟣 How would you test each independently?

Wrap a controlled fake, assert returned outcomes and side effects, and inject failures/cancellation. Then test the assembled chain with unauthorized cache hits, retryable/non-retryable errors, duplicates, and deadline exhaustion. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/) [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

#### Edge cases

Test success, failure, cancellation, and metrics count. If placed outside retry it measures the whole operation; inside it measures attempts. Command retry/deduplication and read caching need separate explicit contracts. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/) [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

#### Trade-offs

Decorators isolate reusable behavior but add ordering/configuration complexity. Keep business invariants visible and test the assembled chain, not just individual wrappers. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 10.4 **(S)** How do you handle a cross-cutting concern that needs to run on both sync and async paths?

#### Interview-ready answer

Share pure policy/state decisions, but implement completion handling correctly for each execution model. Async wrappers await the operation before recording success or cleanup; sync wrappers use ordinary try/finally. Prefer a single async API when the operation is naturally I/O-bound. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Do not implement sync by blocking on async in request/UI paths, or async by unbounded Task.Run around blocking I/O. Define separate contracts only when both paths are genuinely supported. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 10.5 **(S)** What's the difference between a decorator and a middleware?

#### Interview-ready answer

A decorator wraps a specific service contract; middleware participates in a host/request pipeline and calls the next stage. Both compose behavior, but their scope and context differ. Middleware often handles HTTP concerns, while decorators follow an application capability across hosts. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Use middleware for request correlation/error mapping and decorators for sender-specific metrics or policy. Avoid putting HTTP types in a reusable domain/service decorator. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 When would you pick each?

Pick middleware for transport-wide behavior requiring request context; pick a decorator for behavior attached to one service capability used by API, worker, and desktop hosts. Keep business invariants independent of either framework. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 10.6 **(S)** How would you apply a cross-cutting concern to a sealed third-party type?

#### Interview-ready answer

Use composition: an adapter owns or borrows the third-party instance and exposes a policy-facing contract, then decorate that contract. Sealed prevents inheritance, not wrapping. If the vendor offers supported handlers/interceptors, use them where appropriate. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Do not attempt unsupported runtime patching or subclass assumptions. Document resource ownership and map failures once so the wrapper preserves the intended contract. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

// Application contract, independent of a vendor SDK.
public sealed record DeliveryRequest(Guid OperationId, string Destination, string Body);
public enum DeliveryStatus { Accepted, Rejected, Unknown }
public sealed record DeliveryResult(DeliveryStatus Status, string? Reference);
public interface INotificationGateway
{
    Task<DeliveryResult> SendAsync(DeliveryRequest request, CancellationToken ct);
}
public sealed class NotifyCustomer(INotificationGateway gateway)
{
    public Task<DeliveryResult> RunAsync(DeliveryRequest request, CancellationToken ct)
    {
        ArgumentNullException.ThrowIfNull(request);
        if (request.OperationId == Guid.Empty ||
            string.IsNullOrWhiteSpace(request.Destination))
            throw new ArgumentException("Invalid delivery request.", nameof(request));
        ct.ThrowIfCancellationRequested();
        return gateway.SendAsync(request, ct);
    }
}
```

##### How this code relates to the answer

Policy knows delivery intent/outcomes, not SMTP or SDK types. An infrastructure adapter translates vendor requests/errors and owns resources; a fake implements the same port for use-case tests. A static vendor API can be confined to that adapter without a global replacement hook. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Test invalid input, rejection, unknown completion, cancellation, and replay semantics. Do not log Body or credentials. Accepted must be defined precisely; provider acceptance is not necessarily final delivery. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Trade-offs

A meaningful adapter translates semantics and protects a volatile boundary. A wrapper mirroring every SDK method adds little isolation. Keep real integration tests for the adapter. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 10.7 **(L)** What cross-cutting concerns belong in infrastructure vs decorators vs the domain?

#### Interview-ready answer

Infrastructure owns transport/authentication mechanisms and technical telemetry; decorators own reusable capability-boundary policies; domain/application policy owns business authorization, invariants, and workflow outcomes. Placement follows semantic ownership, not a fixed list. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

For example, TLS credentials are infrastructure, send timing can be a decorator, and whether a customer may approve an order is policy. Avoid generic wrappers that hide business decisions from the workflow. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 10.8 **(A)** How do you design a pipeline that allows teams to add cross-cutting behavior without modifying core code?

#### Interview-ready answer

Expose a narrow stage/decorator contract with explicit ordering, context, cancellation, outcome, and ownership semantics. Provide a composition API that validates required stages and forbidden orderings. Keep security stages non-bypassable and plugin state scoped correctly. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Brief explanation

Test the assembled chain, publish extension conformance tests, and instrument stage order. Version context and outcome contracts; do not expose mutable internals that allow extensions to corrupt the core invariant. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### Quick Revision

#### 30-second answer

Decorators wrap capabilities; middleware wraps transport/request pipelines. Separate reusable concerns while preserving behavioral contracts. Order authorization before protected cache access, distinguish operation from attempt metrics, and use idempotency rather than naive caching for commands.

#### Common interview traps

- Retry is not transparent for non-idempotent side effects.
- Caching a send command is not the same as caching a read.
- A sealed third-party type can still be adapted and decorated.

---

## 11. Contract Evolution & Versioning

### 🔵 11.1 **(S)** What is a backward-compatible change to an interface?

#### Interview-ready answer

A compatible change preserves supported existing source, binaries, and behavior. Adding an extension method can add convenience without changing implementer obligations, though overload resolution still needs review. A default member can be compatible on supporting runtimes when its semantics are valid. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Brief explanation

Compatibility is multidimensional: source, binary, behavioral, serialization, and platform support. Test real old consumers rather than assuming an additive declaration is always safe. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;

public interface ITextExporter
{
    string Export(string title);
}
// Contract permits only cultures declared by SupportsCulture.
public interface ILocalizedTextExporter
{
    bool SupportsCulture(string culture);
    string Export(string title, string culture);
}
public sealed class LegacyExporterAdapter(ITextExporter legacy) : ILocalizedTextExporter
{
    public bool SupportsCulture(string culture) =>
        string.Equals(culture, "invariant", StringComparison.OrdinalIgnoreCase);
    public string Export(string title, string culture)
    {
        // This adapter truthfully supports only the old invariant format.
        if (!string.Equals(culture, "invariant", StringComparison.OrdinalIgnoreCase))
            throw new NotSupportedException("Legacy exporter supports invariant only.");
        return legacy.Export(title);
    }
}
public sealed class ExportApi(ILocalizedTextExporter exporter)
{
    [Obsolete("Use Export(title, culture).", error: false)]
    public string Export(string title) => Export(title, "invariant");
    public string Export(string title, string culture) => exporter.Export(title, culture);
}
```

##### How this code relates to the answer

The old overload remains as a binary/source migration path while the new overload is explicit. The adapter cannot manufacture localization; its capability contract must document invariant-only support or expose capability discovery. If the new contract mandates all cultures, this adapter would not satisfy it and a separate restricted contract is required. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Follow-up questions and answers

##### 🟣 What about a breaking change?

Removing/renaming members, changing signatures, adding mandatory members, or weakening behavior can break consumers/implementers. Nullability and overload changes can affect source even when CLR signatures remain. Treat behavior changes as contract changes too. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Edge cases

Test old binaries, source recompilation, supported cultures, exception semantics, and every target runtime. Do not replace the old overload with one optional-parameter signature and assume old compiled calls survive. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Trade-offs

Adapters enable staged migration only where semantics can be preserved. Default interface methods are another option for valid common fallback behavior, not a universal compatibility guarantee. [Default interface implementations](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions) [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

---

### 🔵 11.2 **(S)** How do default interface members help versioning?

#### Interview-ready answer

They provide a fallback body for a new member so ordinary old implementations can continue on runtimes supporting default interface dispatch. The fallback should derive valid behavior from the existing contract rather than invent unsupported capability. [Default interface implementations](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions)

#### Brief explanation

They are not a blanket compatibility guarantee. Test target runtimes/languages, dispatch ambiguity, and ref-struct implementers, which cannot rely on default instance implementations. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Code example

Use the explained example under [🔵 11.1 (S) What is a backward-compatible change to an interface?](#-111-s-what-is-a-backward-compatible-change-to-an-interface). The old overload remains as a binary/source migration path while the new overload is explicit. The adapter cannot manufacture localization; its capability contract must document invariant-only support or expose capability discovery. If the new contract mandates all cultures, this adapter would not satisfy it and a separate restricted contract is required. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Follow-up questions and answers

##### 🟣 What are their limitations?

No per-instance interface fields, no automatic concrete-class member inheritance, possible default conflicts, and runtime/language restrictions. Adding a default instance member can be source-breaking for ref-struct implementers. A throwing fallback may still violate the intended capability contract. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Edge cases

Test old binaries, source recompilation, supported cultures, exception semantics, and every target runtime. Do not replace the old overload with one optional-parameter signature and assume old compiled calls survive. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Trade-offs

Adapters enable staged migration only where semantics can be preserved. Default interface methods are another option for valid common fallback behavior, not a universal compatibility guarantee. [Default interface implementations](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions) [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

---

### 🔵 11.3 **(S)** How does semantic versioning relate to SOLID?

#### Interview-ready answer

Semantic versioning communicates compatibility expectations; SOLID can reduce the surface that needs incompatible change. Narrow capabilities and stable ports make additive evolution easier, but no design principle replaces a release policy or compatibility tests. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules) [Semantic Versioning 2.0.0](https://semver.org/spec/v2.0.0.html)

#### Brief explanation

Use major releases for incompatible public changes under the published policy, minor releases for compatible additions, and patches for compatible fixes. A bug fix that changes relied-upon behavior still needs explicit impact analysis. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

---

### 🔵 11.4 **(S)** How would you deprecate a public method?

#### Interview-ready answer

Provide a replacement and keep the old method as a tested adapter where semantics permit. Mark it obsolete initially as a warning with actionable guidance, publish migration examples/tooling, and maintain the support window. Remove only under the documented breaking-release policy. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Brief explanation

Track supported consumers and validate old binaries plus new source. Do not replace a method signature with an optional parameter and assume old compiled calls will bind to it. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Code example

Use the explained example under [🔵 11.1 (S) What is a backward-compatible change to an interface?](#-111-s-what-is-a-backward-compatible-change-to-an-interface). The old overload remains as a binary/source migration path while the new overload is explicit. The adapter cannot manufacture localization; its capability contract must document invariant-only support or expose capability discovery. If the new contract mandates all cultures, this adapter would not satisfy it and a separate restricted contract is required. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Follow-up questions and answers

##### 🟣 How do you track adoption?

Use repository/package analysis, build warnings, consumer feedback, and privacy-approved usage telemetry where available. External consumers may be invisible, so publish dates and support guarantees rather than relying only on internal usage counts. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

##### 🟣 When is it safe to remove?

When the published support window and release policy allow it, supported consumers have a viable migration path, and compatibility risk is accepted. Usually this is a major release; security emergencies may need separately documented exceptions. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Edge cases

Test old binaries, source recompilation, supported cultures, exception semantics, and every target runtime. Do not replace the old overload with one optional-parameter signature and assume old compiled calls survive. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Trade-offs

Adapters enable staged migration only where semantics can be preserved. Default interface methods are another option for valid common fallback behavior, not a universal compatibility guarantee. [Default interface implementations](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions) [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

---

### 🔵 11.5 **(S)** What is an adapter for a contract change?

#### Interview-ready answer

An adapter translates one contract into another while preserving the promised behavior where possible. It can map request shapes, result/error semantics, and old calls to new capabilities, allowing staged migration. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Brief explanation

An adapter cannot truthfully create a capability or consistency guarantee the old implementation lacks. Document unsupported conversions and avoid silently dropping cancellation, currency, or idempotency information. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Code example

Use the explained example under [🔵 11.1 (S) What is a backward-compatible change to an interface?](#-111-s-what-is-a-backward-compatible-change-to-an-interface). The old overload remains as a binary/source migration path while the new overload is explicit. The adapter cannot manufacture localization; its capability contract must document invariant-only support or expose capability discovery. If the new contract mandates all cultures, this adapter would not satisfy it and a separate restricted contract is required. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Follow-up questions and answers

##### 🟣 When would you use one?

When old and new consumers must coexist, an external provider differs from policy semantics, or a legacy implementation remains during migration. Keep the adapter narrow, test both contracts, and set an exit plan for temporary adapters. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Edge cases

Test old binaries, source recompilation, supported cultures, exception semantics, and every target runtime. Do not replace the old overload with one optional-parameter signature and assume old compiled calls survive. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Trade-offs

Adapters enable staged migration only where semantics can be preserved. Default interface methods are another option for valid common fallback behavior, not a universal compatibility guarantee. [Default interface implementations](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions) [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

---

### 🔵 11.6 **(S)** What is a versioned interface?

#### Interview-ready answer

A distinct contract such as IExporterV2 or a new capability that intentionally represents different obligations. It lets old implementations coexist while new callers opt into new semantics. Versioning is useful when in-place evolution would be misleading or breaking. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Brief explanation

Prefer meaningful capability names when possible rather than endless numeric interfaces. Keep conversion explicit and avoid forcing every client to detect versions manually. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Follow-up questions and answers

##### 🟣 When would you use one vs evolving in place?

Use a new contract for changed semantics, required capabilities, or incompatible shape. Evolve in place for genuinely compatible additions with valid defaults and supported runtimes. Test both source and binary compatibility before deciding. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

---

### 🔵 11.7 **(L)** What's your deprecation and migration policy for a public interface?

#### Interview-ready answer

Define ownership, compatibility categories, support windows, replacement guidance, and removal rules. Introduce capability/versioned contracts with adapters, then ratchet adoption through tooling and communication. Keep external implementers in the plan. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Brief explanation

Automate API baselines and consumer contract tests, but also review behavioral changes. Avoid breaking all implementers to add an optional feature; use explicit capability discovery or a new interface. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

---

### 🔵 11.8 **(A)** How do you evolve a public SDK across versions without breaking consumers?

#### Interview-ready answer

Design a minimal stable surface, add compatible capabilities, retain adapters, and validate old binaries, source, serialized fixtures, and external implementations. Publish supported runtimes and deprecation windows. Treat extension behavior, cancellation, and exceptions as versioned contracts. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/) [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Brief explanation

When an incompatible change is unavoidable, release it deliberately with migration tools and side-by-side support. No abstraction can guarantee indefinite compatibility for every future requirement. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

---

### Quick Revision

#### 30-second answer

Version contracts across source, binary, behavior, serialization, and platform support. Keep old overloads/adapters, add capabilities rather than mandatory unrelated members, and use default members only with valid supported fallbacks. Deprecation needs a replacement, support window, adoption evidence, and deliberate removal.

#### Common interview traps

- Adding a member can break implementers even if the library compiles.
- Optional parameters do not preserve a removed binary signature.
- Adapters cannot manufacture stronger semantics than the underlying implementation.

---

## 12. Architectural Dependency Direction

### 🔵 12.1 **(S)** What is the dependency rule in Clean Architecture?

#### Interview-ready answer

Compile-time dependencies point inward toward policy, not outward toward frameworks and mechanisms. Domain/application contracts describe needed capabilities; infrastructure implements them and the host composes them. Runtime calls can still travel outward through those contracts. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

The core should not import ORM or vendor request types merely because it calls persistence/payment at runtime. Enforce the rule through project references and architecture tests, not folder names. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Design excerpt: the graph comments are illustrative and the interfaces are independent contract sketches, not a complete module solution.

```csharp
// Illustrative project graph, not executable C#.
// Sales.Application -> Sales.Domain
// Sales.Infrastructure -> Sales.Application + Sales.Domain
// Billing.Application -> Billing.Domain
// Billing.Infrastructure -> Billing.Application + Billing.Domain
// Checkout.Workflow -> Sales.Application + Billing.Application
// Host -> Checkout.Workflow + infrastructure modules
// No application/domain project references an infrastructure project.

public interface IAcceptSale
{
    System.Threading.Tasks.Task<System.Guid> AcceptAsync(
        System.Guid operationId, System.Threading.CancellationToken ct);
}
public interface ICreateInvoice
{
    System.Threading.Tasks.Task CreateAsync(
        System.Guid saleId, System.Threading.CancellationToken ct);
}
```

##### How this code relates to the answer

The workflow depends on module capabilities, while infrastructure implements policy-facing contracts. This removes circular project references without claiming that runtime calls cannot cross modules. A real coordinator needs explicit transaction/recovery semantics; accepting a sale and creating an invoice are not automatically atomic. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What does it protect?

Business rules, invariants, and use cases from framework churn and external integration details. It also enables focused tests and alternative hosts. It does not guarantee correct domain modeling or eliminate all infrastructure constraints. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Enforce compiled references and internal visibility. Test cross-module failure, replay, and ownership. Avoid a broad Shared project that leaks every domain type. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

A coordinator keeps synchronous sequencing explicit; events can decouple time but add delivery/idempotency/consistency obligations. Choose from the invariant, not diagram aesthetics. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 12.2 **(S)** What is policy-mechanism separation?

#### Interview-ready answer

Policy decides what should happen and why; mechanism performs the technical work. Keep business decisions independent of the database, protocol, or SDK used to carry them out. Define an explicit contract between them. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

A discount eligibility rule is policy; fetching customer history is a mechanism behind a port. A retry algorithm can be technical policy, while deciding whether a rejected payment may be retried is a business decision. [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

#### Follow-up questions and answers

##### 🟣 Give an example.

Checkout decides an order is payable and creates a charge request. A gateway adapter signs and sends the HTTP request and maps the response. The adapter does not decide customer eligibility or silently change the amount. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 12.3 **(S)** What are ports and adapters?

#### Interview-ready answer

Ports are application-facing interaction contracts; adapters translate external technologies into those contracts or invoke the application through them. They support multiple delivery and infrastructure mechanisms without moving policy into those mechanisms. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

An API endpoint is a driving adapter; a SQL order store is a driven adapter. A port should express the use case, not mirror every external API operation. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

// Application contract, independent of a vendor SDK.
public sealed record DeliveryRequest(Guid OperationId, string Destination, string Body);
public enum DeliveryStatus { Accepted, Rejected, Unknown }
public sealed record DeliveryResult(DeliveryStatus Status, string? Reference);
public interface INotificationGateway
{
    Task<DeliveryResult> SendAsync(DeliveryRequest request, CancellationToken ct);
}
public sealed class NotifyCustomer(INotificationGateway gateway)
{
    public Task<DeliveryResult> RunAsync(DeliveryRequest request, CancellationToken ct)
    {
        ArgumentNullException.ThrowIfNull(request);
        if (request.OperationId == Guid.Empty ||
            string.IsNullOrWhiteSpace(request.Destination))
            throw new ArgumentException("Invalid delivery request.", nameof(request));
        ct.ThrowIfCancellationRequested();
        return gateway.SendAsync(request, ct);
    }
}
```

##### How this code relates to the answer

Policy knows delivery intent/outcomes, not SMTP or SDK types. An infrastructure adapter translates vendor requests/errors and owns resources; a fake implements the same port for use-case tests. A static vendor API can be confined to that adapter without a global replacement hook. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 How do they relate to DIP?

Driven adapters implement policy-owned ports, so infrastructure depends on application contracts rather than the application importing infrastructure. The abstraction's semantics and type dependencies must remain policy-facing. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Test invalid input, rejection, unknown completion, cancellation, and replay semantics. Do not log Body or credentials. Accepted must be defined precisely; provider acceptance is not necessarily final delivery. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Trade-offs

A meaningful adapter translates semantics and protects a volatile boundary. A wrapper mirroring every SDK method adds little isolation. Keep real integration tests for the adapter. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 12.4 **(S)** What is framework isolation?

#### Interview-ready answer

It is limiting framework-specific types and lifecycle assumptions to adapters/composition boundaries so policy can evolve independently. Isolation is selective: stable framework primitives can be reasonable dependencies, while ORM entities or HTTP contexts in core rules are stronger coupling. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Do not create wrappers for every library type. Isolate what is volatile or distorts the domain, and document justified dependencies rather than pursuing purity at any cost. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 Why does it matter?

Framework upgrades, new hosts, and tests become more local. Business rules can run without an HTTP server or database. Isolation also clarifies who owns resource lifetimes and error translation. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 12.5 **(S)** What is persistence ignorance?

#### Interview-ready answer

Domain types express business state and invariants without needing to know how they are stored. They need not save themselves, inherit an ORM base, or expose database-specific behavior. Persistence mapping lives outside the domain. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

It does not mean ignoring persistence realities such as transaction boundaries, identity, or concurrency. Design a domain that can be mapped correctly while keeping mechanism-specific configuration in infrastructure. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 Why is it valuable?

It reduces technology coupling and makes invariants easier to test. Mapping and storage can evolve independently. The benefit must be balanced against complexity when a simple data-centric application does not need a rich domain model. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 12.6 **(S)** How would you keep domain code independent of infrastructure?

#### Interview-ready answer

Keep domain projects free of infrastructure references, use encapsulated state and policy-facing ports, and map persistence externally. Return domain/contract outcomes rather than leaking DbContext, IQueryable providers, or vendor exceptions. [DbContext lifetime](https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/)

#### Brief explanation

Use ORM mapping features such as backing fields/private setters where supported, or separate persistence models. Test round trips so encapsulation and storage remain compatible. [Backing-field mapping](https://learn.microsoft.com/en-us/ef/core/modeling/backing-field)

#### Code example

Use the explained example under [🔵 12.1 (S) What is the dependency rule in Clean Architecture?](#-121-s-what-is-the-dependency-rule-in-clean-architecture). The workflow depends on module capabilities, while infrastructure implements policy-facing contracts. This removes circular project references without claiming that runtime calls cannot cross modules. A real coordinator needs explicit transaction/recovery semantics; accepting a sale and creating an invoice are not automatically atomic. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What if the ORM requires public setters?

First verify the actual ORM requirement; many support private setters, constructors, or backing fields. If it truly requires public mutable shapes, use a persistence model and map into a validated domain object. Do not expose invariant-breaking setters merely for convenience. [Backing-field mapping](https://learn.microsoft.com/en-us/ef/core/modeling/backing-field)

#### Edge cases

Enforce compiled references and internal visibility. Test cross-module failure, replay, and ownership. Avoid a broad Shared project that leaks every domain type. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

A coordinator keeps synchronous sequencing explicit; events can decouple time but add delivery/idempotency/consistency obligations. Choose from the invariant, not diagram aesthetics. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 12.7 **(S)** How do you handle an external API client that mixes transport, retries, authentication, mapping, and domain decisions?

#### Interview-ready answer

Separate transport/authentication/resilience mechanisms from mapping and business decisions. Use a policy-facing gateway adapter that maps provider responses into typed outcomes, with one deliberate retry layer and explicit deadline/idempotency semantics. [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

#### Brief explanation

Avoid both a god client and a dozen meaningless wrappers. Keep cohesive transport mechanics together, while business eligibility/routing remains in application/domain policy. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Use the explained example under [🔵 12.3 (S) What are ports and adapters?](#-123-s-what-are-ports-and-adapters). Policy knows delivery intent/outcomes, not SMTP or SDK types. An infrastructure adapter translates vendor requests/errors and owns resources; a fake implements the same port for use-case tests. A static vendor API can be confined to that adapter without a global replacement hook. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 How would you separate these responsibilities?

Use configured HTTP/SDK transport for credentials and technical resilience, an adapter for DTO/error translation, and application policy for business decisions. Keep request ownership and cancellation propagation explicit. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

##### 🟣 How would you preserve failure semantics?

Define rejected, transient, permanent, canceled, and unknown outcomes. Preserve diagnostic causes internally without leaking secrets/vendor details. Do not retry business rejection or claim cancellation proves no remote effect. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/) [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

#### Edge cases

Test invalid input, rejection, unknown completion, cancellation, and replay semantics. Do not log Body or credentials. Accepted must be defined precisely; provider acceptance is not necessarily final delivery. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Trade-offs

A meaningful adapter translates semantics and protects a volatile boundary. A wrapper mirroring every SDK method adds little isolation. Keep real integration tests for the adapter. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 12.8 **(L)** How do you enforce dependency direction across a large codebase?

#### Interview-ready answer

Use project reference rules, internal visibility, package allow-lists, and automated architecture tests. Assign owners to policy contracts and review new cross-module dependencies. Validate the compiled graph as well as namespace conventions. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Keep a small set of meaningful rules and a documented exception process. An interface in the wrong assembly with vendor types still violates the intended direction. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 12.9 **(A)** How do you balance domain purity against framework and infrastructure requirements?

#### Interview-ready answer

Protect business invariants and volatile boundaries first, then accept narrow pragmatic dependencies where the cost of isolation exceeds the benefit. Use external mappings or separate models when infrastructure shape would distort the domain. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Document the trade-off, test the real integration, and keep an exit seam for likely changes. Pure domain code that cannot be persisted or operated correctly is not a successful design. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### Quick Revision

#### 30-second answer

Keep compile-time dependencies toward policy, with adapters translating frameworks and external mechanisms. Protect invariants and ownership, not purity for its own sake. Persistence ignorance still requires correct mapping, transaction, and concurrency design; enforce boundaries with automated graph checks.

#### Common interview traps

- Runtime call direction and compile-time dependency direction can differ.
- Folders do not enforce architectural boundaries.
- Persistence ignorance does not mean ignoring transaction or mapping constraints.

---

## 13. SOLID at Module and Service Boundaries

### 🔵 13.1 **(S)** How does SRP apply at the module level?

#### Interview-ready answer

A module groups a cohesive business capability with clear ownership, invariants, and a public contract. Independent change actors should not force unrelated modules to change together. Module responsibility is broader than one class operation. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Brief explanation

A Sales module can own quoting and order acceptance, while Billing owns invoices. They exchange explicit contracts instead of importing each other's internal models. Keep a workflow coordinator where cross-module sequencing is required. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Code example

Design excerpt: the graph comments are illustrative and the interfaces are independent contract sketches, not a complete module solution.

```csharp
// Illustrative project graph, not executable C#.
// Sales.Application -> Sales.Domain
// Sales.Infrastructure -> Sales.Application + Sales.Domain
// Billing.Application -> Billing.Domain
// Billing.Infrastructure -> Billing.Application + Billing.Domain
// Checkout.Workflow -> Sales.Application + Billing.Application
// Host -> Checkout.Workflow + infrastructure modules
// No application/domain project references an infrastructure project.

public interface IAcceptSale
{
    System.Threading.Tasks.Task<System.Guid> AcceptAsync(
        System.Guid operationId, System.Threading.CancellationToken ct);
}
public interface ICreateInvoice
{
    System.Threading.Tasks.Task CreateAsync(
        System.Guid saleId, System.Threading.CancellationToken ct);
}
```

##### How this code relates to the answer

The workflow depends on module capabilities, while infrastructure implements policy-facing contracts. This removes circular project references without claiming that runtime calls cannot cross modules. A real coordinator needs explicit transaction/recovery semantics; accepting a sale and creating an invoice are not automatically atomic. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 At the service level?

A service should own a cohesive capability and data boundary that can operate and evolve with appropriate independence. Deployment, latency, consistency, and team ownership matter. SRP does not imply a network service for each class responsibility. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Edge cases

Enforce compiled references and internal visibility. Test cross-module failure, replay, and ownership. Avoid a broad Shared project that leaks every domain type. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Trade-offs

A coordinator keeps synchronous sequencing explicit; events can decouple time but add delivery/idempotency/consistency obligations. Choose from the invariant, not diagram aesthetics. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

---

### 🔵 13.2 **(S)** Is a microservice automatically compliant with SRP because it's small?

#### Interview-ready answer

No. A small service can mix unrelated policies or be a thin fragment of one tightly coupled workflow. Cohesion, ownership, data authority, and independent change matter more than line count or deployment size. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Brief explanation

A tiny validation service called synchronously by every operation may increase coupling rather than improve responsibility. Start with meaningful domain boundaries and evaluate whether independent deployment adds value. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Follow-up questions and answers

##### 🟣 What else matters?

Business capability, shared invariants, authoritative data, change cadence, team ownership, and operational independence. Frequent coordinated releases and chatty calls indicate the boundary may be wrong even if each service is small. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

---

### 🔵 13.3 **(S)** Business rules are duplicated across an API, a background worker, and a desktop client.

#### Interview-ready answer

Identify the authoritative policy and separate it from delivery mechanisms. API and worker can share a policy module when release/runtime constraints fit; otherwise use a versioned policy service or generated rule artifacts. The desktop client may need a local projection, not authority. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Brief explanation

Keep server-side validation authoritative for trusted decisions. Offline clients need an explicit policy version, update strategy, and reconciliation behavior rather than silently diverging copies. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Follow-up questions and answers

##### 🟣 Where should the high-level policy live?

In an owned domain/application policy module or service, independent of HTTP, job hosting, and UI frameworks. Choose library versus service from deployment and offline requirements, not merely code reuse. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

##### 🟣 Which dependencies should point toward it?

API/worker/client adapters and infrastructure should depend on the policy contract or invoke its service. The policy must not import host-specific UI/HTTP/SDK details. Shared contracts should remain narrower than shared domain internals. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

---

### 🔵 13.4 **(S)** A modular monolith has circular project references between Sales, Billing, and Shipping.

#### Interview-ready answer

Map data and invariant ownership, then identify the workflow creating bidirectional calls. Introduce a coordinator that depends on module capabilities, extract truly shared stable contracts, or use integration events when asynchronous semantics fit. Keep the project graph acyclic. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Brief explanation

A domain relationship can be cyclic without circular compile-time references. Do not dump all models into a Shared project, which can hide the cycle while preserving semantic coupling. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Code example

Use the explained example under [🔵 13.1 (S) How does SRP apply at the module level?](#-131-s-how-does-srp-apply-at-the-module-level). The workflow depends on module capabilities, while infrastructure implements policy-facing contracts. This removes circular project references without claiming that runtime calls cannot cross modules. A real coordinator needs explicit transaction/recovery semantics; accepting a sale and creating an invoice are not automatically atomic. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Follow-up questions and answers

##### 🟣 How would you identify ownership boundaries?

Use business language, authoritative writes, transaction invariants, team responsibility, and co-change history. Decide which module owns each decision and which only needs a published fact or capability. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

##### 🟣 How would you reverse the dependencies?

Move consumer-needed ports into the appropriate policy boundary, have adapters implement them, and let an application coordinator compose the modules. Use contract-only dependencies where justified, not references to module internals. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Edge cases

Enforce compiled references and internal visibility. Test cross-module failure, replay, and ownership. Avoid a broad Shared project that leaks every domain type. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Trade-offs

A coordinator keeps synchronous sequencing explicit; events can decouple time but add delivery/idempotency/consistency obligations. Choose from the invariant, not diagram aesthetics. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

---

### 🔵 13.5 **(S)** A company splits every responsibility into a separate microservice to follow SRP.

#### Interview-ready answer

That confuses code responsibility with deployment boundaries. It can create chatty networks, distributed transactions, partial failures, coordinated releases, and large operational overhead. A modular monolith may preserve cohesive boundaries with simpler transactions and debugging. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Brief explanation

Split services when independent scaling, security, availability, deployment, or ownership justifies the network boundary. Keep tightly coupled invariants local and use explicit integration contracts across real boundaries. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Follow-up questions and answers

##### 🟣 What operational and coupling problems could result?

More deployments, telemetry, credentials, network latency, retry storms, and consistency workflows. If every business change spans several services, the result is a distributed monolith rather than independent capabilities. [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

##### 🟣 What would you have done instead?

Start with cohesive modules and ownership/data boundaries, then extract only capabilities with a demonstrated operational need. Validate the proposed split with dependency and latency/consistency analysis before deploying it independently. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

---

### 🔵 13.6 **(S)** What is a bounded context?

#### Interview-ready answer

A bounded context is the scope within which a domain model and its language have consistent meaning. The same term can mean different things in different contexts, and integration requires explicit translation/contracts. [Bounded-context boundaries](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/architect-microservice-container-applications/identify-microservice-domain-model-boundaries)

#### Brief explanation

A product in catalog, inventory, and ordering has different responsibilities and data. Do not force one universal entity model across all contexts merely to avoid duplication. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Follow-up questions and answers

##### 🟣 How does it relate to SRP?

Both support cohesive ownership and independent change, but a bounded context is a domain-model boundary, not a class-size rule. One context can contain many responsibilities/classes and may be implemented by modules or several services. [Bounded-context boundaries](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/architect-microservice-container-applications/identify-microservice-domain-model-boundaries)

---

### 🔵 13.7 **(S)** How do team ownership boundaries influence SOLID design?

#### Interview-ready answer

Teams need clear semantic authority and contracts that let them change independently. Align modules with capabilities where possible, but do not blindly copy the current org chart into permanent architecture. Cross-team invariants require explicit coordination. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Brief explanation

Track handoffs and coordinated changes to discover mismatches. A shared library owned by everyone often becomes owned by no one and couples releases; assign a contract owner and compatibility policy. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

---

### 🔵 13.8 **(L)** How do you decide what becomes a module vs a service vs a library?

#### Interview-ready answer

Use a module for encapsulation within one deployment, a service for justified independent operation/deployment, and a library for stable reusable code with compatible release/runtime needs. Evaluate data ownership, transactions, latency, offline use, and team capacity. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Brief explanation

A pricing policy can be a module/library initially; a service is justified if independent policy deployment or cross-platform authority outweighs network/availability costs. Prefer reversible boundaries before physical distribution. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

---

### 🔵 13.9 **(A)** How do you govern SOLID across an organization with many teams and services?

#### Interview-ready answer

Set a small set of contract, ownership, dependency, and compatibility standards. Provide examples and automated checks, but let teams choose local implementation detail. Review cross-team boundaries with change/incident evidence and document exceptions. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Brief explanation

Measure coordinated releases, change fan-out, defect recovery, and onboarding rather than interface counts. Governance should reduce friction and protect invariants, not mandate the same framework everywhere. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

---

### Quick Revision

#### 30-second answer

Apply SOLID to cohesive capability and ownership boundaries, not service size. Modules, libraries, and services have different operational costs. Keep authoritative policy and data clear, avoid shared domain internals, and extract network boundaries only for demonstrated independent operation needs.

#### Common interview traps

- A bounded context is not necessarily one class or one deployed service.
- Small services can still form a tightly coupled distributed monolith.
- Sharing similar models across contexts can couple independent meanings.

---

## 14. SOLID in Common Architectures

### 🔵 14.1 **(S)** How does SOLID apply to a layered architecture?

#### Interview-ready answer

Separate presentation, application/domain policy, and infrastructure responsibilities, with cohesive contracts between them. Traditional layering may have application code depend on a data layer; applying DIP moves the needed persistence contract toward policy while infrastructure implements it. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Do not assume every layered design already has inward dependencies. Inspect actual project references and leaked types. Keep use-case orchestration out of controllers and SQL adapters. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Design excerpt: the graph comments are illustrative and the interfaces are independent contract sketches, not a complete module solution.

```csharp
// Illustrative project graph, not executable C#.
// Sales.Application -> Sales.Domain
// Sales.Infrastructure -> Sales.Application + Sales.Domain
// Billing.Application -> Billing.Domain
// Billing.Infrastructure -> Billing.Application + Billing.Domain
// Checkout.Workflow -> Sales.Application + Billing.Application
// Host -> Checkout.Workflow + infrastructure modules
// No application/domain project references an infrastructure project.

public interface IAcceptSale
{
    System.Threading.Tasks.Task<System.Guid> AcceptAsync(
        System.Guid operationId, System.Threading.CancellationToken ct);
}
public interface ICreateInvoice
{
    System.Threading.Tasks.Task CreateAsync(
        System.Guid saleId, System.Threading.CancellationToken ct);
}
```

##### How this code relates to the answer

The workflow depends on module capabilities, while infrastructure implements policy-facing contracts. This removes circular project references without claiming that runtime calls cannot cross modules. A real coordinator needs explicit transaction/recovery semantics; accepting a sale and creating an invoice are not automatically atomic. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What's the direction of dependencies?

In a DIP-oriented layered design, presentation depends on application policy, infrastructure depends on policy-facing contracts, and the host references both for composition. Runtime calls to infrastructure do not require outward compile-time dependencies from the core. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Enforce compiled references and internal visibility. Test cross-module failure, replay, and ownership. Avoid a broad Shared project that leaks every domain type. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

A coordinator keeps synchronous sequencing explicit; events can decouple time but add delivery/idempotency/consistency obligations. Choose from the invariant, not diagram aesthetics. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 14.2 **(S)** How does SOLID apply to Clean Architecture?

#### Interview-ready answer

SRP separates policy from mechanisms, DIP points details toward core contracts, ISP keeps ports focused, and LSP makes adapters substitutable. OCP supports adding adapters or policies through deliberate seams. These are goals, not a required number of rings/projects. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Keep the core independent of transport/ORM details, but choose enough structure for the application's complexity. A small data-centric service may not need many layers. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Use the explained example under [🔵 14.1 (S) How does SOLID apply to a layered architecture?](#-141-s-how-does-solid-apply-to-a-layered-architecture). The workflow depends on module capabilities, while infrastructure implements policy-facing contracts. This removes circular project references without claiming that runtime calls cannot cross modules. A real coordinator needs explicit transaction/recovery semantics; accepting a sale and creating an invoice are not automatically atomic. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What's the dependency rule?

Source-code dependencies point inward toward policy. Outer mechanisms implement inner contracts. Data crossing boundaries should use appropriate domain/contract shapes rather than framework-owned types. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Enforce compiled references and internal visibility. Test cross-module failure, replay, and ownership. Avoid a broad Shared project that leaks every domain type. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

A coordinator keeps synchronous sequencing explicit; events can decouple time but add delivery/idempotency/consistency obligations. Choose from the invariant, not diagram aesthetics. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 14.3 **(S)** How does SOLID apply to Hexagonal Architecture?

#### Interview-ready answer

The application exposes ports and interacts with external mechanisms through adapters. This localizes technical variation and lets policy run under different hosts. Ports must remain cohesive and behaviorally explicit, or the hexagon is only a diagram. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

A worker and HTTP endpoint can invoke the same use case, while SQL and test adapters fulfill driven ports. Keep business decisions in the application rather than in the adapters. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

// Application contract, independent of a vendor SDK.
public sealed record DeliveryRequest(Guid OperationId, string Destination, string Body);
public enum DeliveryStatus { Accepted, Rejected, Unknown }
public sealed record DeliveryResult(DeliveryStatus Status, string? Reference);
public interface INotificationGateway
{
    Task<DeliveryResult> SendAsync(DeliveryRequest request, CancellationToken ct);
}
public sealed class NotifyCustomer(INotificationGateway gateway)
{
    public Task<DeliveryResult> RunAsync(DeliveryRequest request, CancellationToken ct)
    {
        ArgumentNullException.ThrowIfNull(request);
        if (request.OperationId == Guid.Empty ||
            string.IsNullOrWhiteSpace(request.Destination))
            throw new ArgumentException("Invalid delivery request.", nameof(request));
        ct.ThrowIfCancellationRequested();
        return gateway.SendAsync(request, ct);
    }
}
```

##### How this code relates to the answer

Policy knows delivery intent/outcomes, not SMTP or SDK types. An infrastructure adapter translates vendor requests/errors and owns resources; a fake implements the same port for use-case tests. A static vendor API can be confined to that adapter without a global replacement hook. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What's the role of ports and adapters?

Ports define supported interactions; adapters translate a particular technology into those interactions. Driving adapters invoke policy, while driven adapters implement required external capabilities. The distinction is about interaction role, not mandatory naming. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Test invalid input, rejection, unknown completion, cancellation, and replay semantics. Do not log Body or credentials. Accepted must be defined precisely; provider acceptance is not necessarily final delivery. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Trade-offs

A meaningful adapter translates semantics and protects a volatile boundary. A wrapper mirroring every SDK method adds little isolation. Keep real integration tests for the adapter. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 14.4 **(S)** How does SOLID apply to a modular monolith?

#### Interview-ready answer

Encapsulate business capabilities with internal implementations and explicit public contracts in one deployment. Enforce an acyclic dependency graph and authoritative data ownership. A single process does not justify unrestricted access to every module's tables/types. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Use application coordination for cross-module workflows and keep shared abstractions small. The monolith can retain simple local transactions while preparing seams for future extraction. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Use the explained example under [🔵 14.1 (S) How does SOLID apply to a layered architecture?](#-141-s-how-does-solid-apply-to-a-layered-architecture). The workflow depends on module capabilities, while infrastructure implements policy-facing contracts. This removes circular project references without claiming that runtime calls cannot cross modules. A real coordinator needs explicit transaction/recovery semantics; accepting a sale and creating an invoice are not automatically atomic. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What's the unit of cohesion?

Usually a business capability or bounded-context-aligned module, not a technical layer or one entity. Its operations, invariants, and owner should evolve together. Validate that boundary against real changes. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Enforce compiled references and internal visibility. Test cross-module failure, replay, and ownership. Avoid a broad Shared project that leaks every domain type. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

A coordinator keeps synchronous sequencing explicit; events can decouple time but add delivery/idempotency/consistency obligations. Choose from the invariant, not diagram aesthetics. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 14.5 **(S)** How does SOLID apply to microservices?

#### Interview-ready answer

Within each service, use cohesive policies and adapters; across services, define capability/data ownership and versioned integration contracts. Do not treat in-process interfaces as sufficient network contracts: retries, duplicates, partial failure, and consistency need explicit design. [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

#### Brief explanation

Keep invariants local where possible, use durable idempotency/outbox patterns for effects, and avoid shared domain assemblies that force synchronized releases. Network distribution adds concerns SOLID alone does not solve. [Transactional outbox](https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-out-box-cosmos)

#### Follow-up questions and answers

##### 🟣 What's the difference between SRP at the class level and at the service level?

A class groups one coherent change responsibility; a service owns a broader operational business capability with data and deployment constraints. A service can contain many cohesive classes. One class responsibility does not imply one microservice. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

---

### 🔵 14.6 **(L)** How do you choose between a layered, clean, and hexagonal architecture?

#### Interview-ready answer

These approaches overlap. Choose the minimum structure that protects important policy and integration boundaries for the domain complexity, number of hosts/adapters, and team needs. Clean emphasizes inward dependency; hexagonal emphasizes ports/adapters; layering organizes responsibilities. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Prototype one realistic change and test path. Avoid adopting terminology without enforcing the actual graph, and avoid extra projects that add navigation but no isolation. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What signals tell you to change?

Framework details invading rules, repeated host-specific business duplication, expensive test setup, circular references, or independent integrations changing policy. Evolve the boundary incrementally instead of renaming folders in a large rewrite. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 14.7 **(A)** How do you apply SOLID to an event-driven architecture?

#### Interview-ready answer

Separate event transport from business handlers, give each event a clear semantic owner, and version schemas/contracts. Handlers own cohesive reactions; adapters own broker mechanics. Substitution includes delivery assumptions, ordering, duplicate handling, and failure outcomes. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Use durable outbox/inbox or equivalent idempotency, explicit retry/dead-letter policies, and observable workflows. Events should express facts, not expose internal object graphs. Asynchrony changes consistency and must not be introduced merely to remove a dependency arrow. [Transactional outbox](https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-out-box-cosmos) [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

---

### Quick Revision

#### 30-second answer

Layered, clean, and hexagonal designs overlap: separate responsibilities, protect policy, and make interactions explicit. Modular monoliths keep boundaries local; microservices and events add distributed failure and consistency costs. Choose structure from real complexity and change needs, not diagram purity.

#### Common interview traps

- Architecture names do not enforce the compiled dependency graph.
- Events do not automatically remove semantic coupling.
- Class-level SRP does not determine service deployment granularity.

---

## 15. Testability & SOLID

### 🔵 15.1 **(M)** How does SOLID affect testability?

#### Interview-ready answer

Cohesive responsibilities and explicit dependency seams make behavior easier to exercise without unrelated infrastructure. Narrow contracts reduce fake setup, and shared contract tests verify substitution. However, adding interfaces everywhere can create brittle interaction-heavy tests rather than better design. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Brief explanation

Test pure policy directly, use focused fakes at external boundaries, and retain integration tests for database/provider semantics. Testability is a design signal, not a requirement to mock every collaborator. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Code example

Independent xUnit test excerpt with a package reference to xunit. No tests were executed in this environment.

```csharp
using System;
using Xunit;

public sealed class DiscountPolicy
{
    public decimal Apply(decimal subtotal, bool eligible)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        return eligible ? subtotal * 0.90m : subtotal;
    }
}
public sealed class DiscountPolicyTests
{
    [Theory]
    [InlineData(100, true, 90)]
    [InlineData(100, false, 100)]
    [InlineData(0, true, 0)]
    public void Applies_the_promised_discount(int amount, bool eligible, int expected)
    {
        var policy = new DiscountPolicy();
        Assert.Equal((decimal)expected, policy.Apply(amount, eligible));
    }
    [Fact]
    public void Rejects_negative_subtotal()
    {
        Assert.Throws<ArgumentOutOfRangeException>(() =>
            new DiscountPolicy().Apply(-1m, true));
    }
}
```

##### How this code relates to the answer

The tests exercise real pure policy and assert results/preconditions rather than internal helper calls. Moving calculation into a private helper should not break them. The 10% rule is illustrative. Use focused fakes only when a meaningful external effect or nondeterministic dependency exists. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Add approved rounding/boundary cases for a real pricing policy. Keep adapter integration tests and workflow effect tests; a pure unit test cannot prove database or provider behavior. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Trade-offs

Behavior tests are more refactor-resistant, while interaction assertions remain valid for contractual effects such as no send after rejection. Coverage percentage alone does not prove useful assertions. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

---

### 🔵 15.2 **(S)** What is a dependency seam?

#### Interview-ready answer

A point where a collaborator or behavior can be supplied/replaced without changing the caller's policy. It may be a constructor parameter, delegate, port, or module boundary. A useful seam isolates a real dependency rather than mirroring every class. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Brief explanation

Inject a clock or payment port to control time/outcomes in tests. Keep immutable values concrete and verify their behavior directly. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Follow-up questions and answers

##### 🟣 How does DIP create one?

Policy defines the needed capability and receives an implementation through composition. Tests supply a fake honoring the same contract, while infrastructure supplies the real adapter. The seam's semantics must be explicit for the fake to be meaningful. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

---

### 🔵 15.3 **(S)** Why can excessive mocking indicate poor responsibility boundaries?

#### Interview-ready answer

A test needing many unrelated collaborators may be exercising a god workflow or overly fragmented design. It can also be testing internal interactions rather than observable outcomes. Mock count is a signal, not a universal limit. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Brief explanation

Map collaborators to roles, keep pure policy real, and mock only external effects or protocol interactions that are contractual. A legitimate coordinator may still need several controlled boundaries. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Follow-up questions and answers

##### 🟣 What would you change?

Extract independent policies/use cases, consolidate pass-through fragments, and test through a stable capability boundary. Replace broad interaction expectations with result/state assertions, retaining precise effect assertions where order/count matters. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

---

### 🔵 15.4 **(S)** Unit tests mock every collaborator and fail after harmless internal refactoring.

#### Interview-ready answer

The tests are likely coupled to implementation structure rather than the public behavior. The design may also be over-fragmented. Identify the invariant the tests should protect, then exercise a cohesive unit with real pure collaborators and focused boundary fakes. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Brief explanation

Keep integration/contract tests for actual adapters. Do not simply delete failing tests; replace their useful guarantees with stable assertions before changing internals. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Code example

Use the explained example under [🔵 15.1 (M) How does SOLID affect testability?](#-151-m-how-does-solid-affect-testability). The tests exercise real pure policy and assert results/preconditions rather than internal helper calls. Moving calculation into a private helper should not break them. The 10% rule is illustrative. Use focused fakes only when a meaningful external effect or nondeterministic dependency exists. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Follow-up questions and answers

##### 🟣 What does this indicate about test boundaries?

The unit boundary may be too small or the assertions too interaction-specific. A unit can be a cohesive set of classes, not necessarily one class with every neighbor mocked. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

##### 🟣 About the design?

It may contain excessive delegation or mixed responsibilities. Test brittleness alone is not proof, so inspect whether one business change requires many types and whether the public capability is clear. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

##### 🟣 How would you restructure?

Choose a stable use-case/policy API, keep deterministic collaborators real, and fake only I/O/time/randomness as needed. Assert results, state, and contractual effects. Preserve coverage of failure and cancellation paths. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Edge cases

Add approved rounding/boundary cases for a real pricing policy. Keep adapter integration tests and workflow effect tests; a pure unit test cannot prove database or provider behavior. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Trade-offs

Behavior tests are more refactor-resistant, while interaction assertions remain valid for contractual effects such as no send after rejection. Coverage percentage alone does not prove useful assertions. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

---

### 🔵 15.5 **(S)** What is the difference between testing behavior and testing implementation?

#### Interview-ready answer

Behavior tests assert promised outcomes and externally meaningful effects; implementation tests assert incidental call sequences or internal structure. Interaction assertions are valid when the protocol itself is contractual, such as no charge after validation failure. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Brief explanation

An order test should verify the final status and one durable payment request, not the exact order of private helper calls. Refactoring helpers should not break the test unless the contract changes. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Code example

Use the explained example under [🔵 15.1 (M) How does SOLID affect testability?](#-151-m-how-does-solid-affect-testability). The tests exercise real pure policy and assert results/preconditions rather than internal helper calls. Moving calculation into a private helper should not break them. The 10% rule is illustrative. Use focused fakes only when a meaningful external effect or nondeterministic dependency exists. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Follow-up questions and answers

##### 🟣 How does SOLID affect the choice?

Clear responsibilities and ports identify stable behavior boundaries. They do not require mocking every interface. LSP contract tests verify interchangeable behavior; integration tests verify mechanisms behind those ports. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Edge cases

Add approved rounding/boundary cases for a real pricing policy. Keep adapter integration tests and workflow effect tests; a pure unit test cannot prove database or provider behavior. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Trade-offs

Behavior tests are more refactor-resistant, while interaction assertions remain valid for contractual effects such as no send after rejection. Coverage percentage alone does not prove useful assertions. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

---

### 🔵 15.6 **(S)** How would you test a class that has many dependencies?

#### Interview-ready answer

First determine whether it is a cohesive coordinator or mixed responsibilities. Build tests around its promised workflow with focused fakes, keeping pure policy real. Add integration tests for the actual graph and adapters. If setup is excessive, use it as evidence for boundary review. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Brief explanation

Do not create a giant fixture that silently supplies irrelevant mocks. Make required dependencies visible and split independent use cases when the usage map supports it. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Follow-up questions and answers

##### 🟣 What if the dependencies are interfaces but there are 15 of them?

Interfaces do not reduce the number of responsibilities by themselves. Group usage by workflow and actor; extract cohesive sub-workflows or policies, not a dependency bag. Keep a legitimate coordinator explicit if all dependencies serve one invariant. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

---

### 🔵 15.7 **(S)** How do you test an LSP violation?

#### Interview-ready answer

Define a reusable contract suite against the base capability and run it for every implementation. Include permitted inputs, guaranteed outputs, invariants, exceptions, side effects, ownership, freshness, and cancellation. A subtype-specific happy-path test is insufficient. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Brief explanation

Use controlled time and commit barriers to test stale caches and cancellation races. Integration tests may be necessary where real storage/transport semantics cannot be modeled by a fake. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Code example

xUnit contract-test excerpt. Concrete fixtures and real adapter implementations are assumed and not supplied; the suite was not executed.

```csharp
using System.Threading;
using System.Threading.Tasks;
using Xunit;

public sealed record User(int Id, string Name);
public interface IUserStore
{
    Task PutAsync(User user, CancellationToken ct);
    Task<User?> GetAsync(int id, CancellationToken ct);
}
public abstract class CurrentUserStoreContract
{
    // Supply an isolated store and clean up its owned resources in the fixture.
    protected abstract IUserStore CreateStore();
    [Fact]
    public async Task Successful_update_is_visible_to_the_next_read()
    {
        var store = CreateStore();
        await store.PutAsync(new User(7, "Before"), CancellationToken.None);
        await store.PutAsync(new User(7, "After"), CancellationToken.None);
        User? actual = await store.GetAsync(7, CancellationToken.None);
        Assert.NotNull(actual);
        Assert.Equal("After", actual!.Name);
    }
}
```

##### How this code relates to the answer

Every implementation inherits the same behavioral test through a concrete fixture. This checks read-after-write, not all meanings of current data. Add an independent writer/cache-priming test to expose stale caches that invalidate only their own writes. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What tests would you write?

Precondition boundaries, null/not-found, successful state changes, read-after-write/freshness, exception mapping, duplicate requests, cancellation before/during/after commitment, and disposal/concurrency where promised. Each implementation must pass the same base guarantees. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Edge cases

Add not-found/nullability, exception mapping, cancellation/commit races, concurrency, and disposal where promised. Fixtures must isolate state and own cleanup. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Trade-offs

A shared suite prevents implementation-specific tests from silently weakening the base contract. Real storage integration tests are still needed for consistency guarantees. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

---

### 🔵 15.8 **(S)** What is a characterization test?

#### Interview-ready answer

A test that captures existing observable behavior before a risky change, including quirks not yet understood. It provides a safety net for structural refactoring. It is not an endorsement that every captured behavior is correct. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Brief explanation

Record representative outputs, persisted state, and failure effects at a stable boundary. Label known defects and change their expectations deliberately in a separate behavior fix. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Follow-up questions and answers

##### 🟣 When would you write one?

Before extracting from legacy code with weak tests, replacing a provider, or changing a complex workflow. Start with high-risk/high-change paths and use sanitized fixtures, not sensitive production data. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

---

### 🔵 15.9 **(L)** What's your rule for when a class should be testable vs when tests should go through a public API?

#### Interview-ready answer

Test pure domain policy directly when it has meaningful behavior; test orchestration through a stable application capability; test infrastructure through integration boundaries. Do not expose internals or add interfaces solely to unit-test trivial implementation details. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Brief explanation

Use risk and failure modes to choose the test layer. Public API tests protect contracts, while focused tests give fast diagnosis. A balanced suite avoids both slow end-to-end-only coverage and brittle class-by-class mocks. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

---

### 🔵 15.10 **(A)** How do you balance test coverage against design simplicity?

#### Interview-ready answer

Prioritize important invariants, failure paths, and change risk rather than a universal percentage. Keep the design simple and introduce seams where they isolate real nondeterminism or external effects. Use contract/integration tests to complement fast policy tests. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Brief explanation

Measure regression detection, brittleness, runtime, and maintenance cost. Coverage can reveal untested code but does not prove assertions are meaningful or the architecture is good. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

---

### Quick Revision

#### 30-second answer

Test stable behavior and invariants, not incidental helper calls. Keep pure collaborators real and fake meaningful external seams. Use shared contract tests for LSP, integration tests for mechanisms, and characterization tests before legacy extraction. Coverage is evidence, not proof of correctness.

#### Common interview traps

- A test unit can be several cohesive classes.
- Every interface does not need a mock.
- Characterization preserves behavior but can also preserve known defects until deliberately changed.

---

## 16. Refactoring Toward SOLID

### 🔵 16.1 **(S)** What is Extract Class? When would you apply it?

#### Interview-ready answer

Move a cohesive subset of state and behavior into a separate class with a clear contract, then delegate from the original. Apply it when independent change actors or dependency clusters are mixed. Preserve behavior and ownership during the move. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Brief explanation

Extract pricing from an order processor before moving transport code. Keep aggregate invariants together and avoid a new class that merely forwards unrelated methods without a coherent responsibility. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

---

### 🔵 16.2 **(S)** What is Replace Conditional with Polymorphism? When would you avoid it?

#### Interview-ready answer

Move independently varying case behavior behind a shared contract so the stable caller delegates rather than branching repeatedly. Use it for substantial/extensible variants; avoid it for a small fixed switch with simple data-only cases. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Brief explanation

The selection boundary still exists and must handle unknown cases. Run shared behavior tests for all strategies and keep business routing explicit. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;

public sealed record ChargeRequest(Guid OperationId, decimal Amount, string Currency);
public enum ChargeStatus { Accepted, Rejected, Unknown }
public sealed record ChargeResult(ChargeStatus Status, string? Reference);
public interface IPaymentGateway
{
    string Key { get; }
    Task<ChargeResult> ChargeAsync(ChargeRequest request, CancellationToken ct);
}
public sealed class GatewayRegistry
{
    private readonly Dictionary<string, IPaymentGateway> gateways =
        new(StringComparer.OrdinalIgnoreCase);
    public GatewayRegistry(IEnumerable<IPaymentGateway> implementations)
    {
        foreach (var gateway in implementations)
        {
            if (string.IsNullOrWhiteSpace(gateway.Key) ||
                !gateways.TryAdd(gateway.Key, gateway))
                throw new InvalidOperationException("Invalid or duplicate gateway key.");
        }
    }
    public IPaymentGateway Get(string key) =>
        gateways.TryGetValue(key, out var gateway) ? gateway :
        throw new ArgumentException("Unknown gateway.", nameof(key));
}

public sealed class PaymentProcessor(GatewayRegistry gateways)
{
    public Task<ChargeResult> ProcessAsync(string providerKey,
        ChargeRequest request, CancellationToken ct)
    {
        ArgumentNullException.ThrowIfNull(request);
        if (request.OperationId == Guid.Empty || request.Amount <= 0 ||
            string.IsNullOrWhiteSpace(request.Currency))
            throw new ArgumentException("Invalid charge request.", nameof(request));
        ct.ThrowIfCancellationRequested();
        return gateways.Get(providerKey).ChargeAsync(request, ct);
    }
}
```

##### How this code relates to the answer

PaymentProcessor validates the shared request and delegates through the selected gateway, replacing the growing provider conditional. The registry selects a registered capability without exposing IServiceProvider to business code. New adapters implement the same charge contract; the caller does not grow provider branches. Accepted means the documented provider outcome, not necessarily settlement. The adapter must validate requests, map failures, and use OperationId for provider-supported idempotency. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Test unknown/duplicate keys, key casing, invalid amounts/currencies, provider rejection, and ambiguous completion. The registry borrows implementations; it does not dispose them. Its lifetime must not outlive scoped gateways. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Trade-offs

A registry is useful for real independent provider variation. A fixed data-only rule may be clearer as a switch or table. Business routing policy is separate from implementation lookup. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

---

### 🔵 16.3 **(S)** What is Replace Inheritance with Delegation? When would you apply it?

#### Interview-ready answer

Replace a subtype relationship with a contained collaborator and forward the needed behavior. Apply it when inheritance is used for code reuse but the subtype cannot honor the base contract or independent behaviors need composition. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Brief explanation

A report renderer can contain a formatter rather than inherit a base exposing unrelated lifecycle hooks. Preserve public compatibility with an adapter if callers depend on the old hierarchy. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

---

### 🔵 16.4 **(S)** What is Extract Interface? When is it the wrong move?

#### Interview-ready answer

Identify the cohesive capability a client needs and declare that contract separately from the implementation. It is useful at real variation or integration seams. It is wrong when it simply mirrors a god class, leaks infrastructure, or exists only to mock trivial values. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Brief explanation

Start from client usage and semantics, not automatically from every public method. Extracting an interface does not by itself separate responsibilities or invert assembly dependencies. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

---

### 🔵 16.5 **(S)** What is branch by abstraction?

#### Interview-ready answer

Introduce a stable seam around an existing component, route callers through it, and let old/new implementations coexist while migrating gradually. Keep the system releasable throughout, then remove the old path and temporary switch when proven. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Brief explanation

Use equivalence checks for pure/read-only operations, but never blindly run both implementations for side-effecting writes. Data migration and consistency need their own plan. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;

public interface IPricePolicy { decimal Calculate(decimal subtotal); }
public sealed class MigrationPricePolicy(
    IPricePolicy oldPolicy, IPricePolicy newPolicy, bool useNew) : IPricePolicy
{
    public decimal Calculate(decimal subtotal) =>
        (useNew ? newPolicy : oldPolicy).Calculate(subtotal);
}
public static class PurePriceComparison
{
    public static bool Equivalent(IPricePolicy oldPolicy, IPricePolicy newPolicy,
        decimal subtotal)
    {
        decimal oldResult = oldPolicy.Calculate(subtotal);
        decimal newResult = newPolicy.Calculate(subtotal);
        return oldResult == newResult;
    }
}
```

##### How this code relates to the answer

The seam lets old/new policies coexist while callers remain stable. Selection is captured for this composed instance; runtime flags should be captured coherently per operation. Dual comparison is safe here only because Calculate is assumed pure and deterministic. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 How does it help with legacy modernization?

It reduces long-lived branch drift and allows incremental rollout/rollback behind one contract. Teams can continue delivering features while replacing the implementation. The seam must preserve behavior and have an explicit cleanup plan. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Edge cases

Test boundary/rounding fixtures, exceptions, and policy-version behavior. Do not dual-run payment, email, or writes. Data migration and rollback need separate plans, and temporary flags/adapters need removal owners. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Trade-offs

Branch by abstraction keeps delivery moving but adds temporary complexity. Keep the seam narrow and retire the old implementation after evidence and the support window permit it. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

---

### 🔵 16.6 **(S)** A legacy 5,000-line class has no tests and changes weekly.

#### Interview-ready answer

Stabilize the public entry point, collect change/defect evidence, and add characterization tests for high-risk workflows. Extract one pure/cohesive policy at a time, then isolate I/O behind adapters. Keep structural changes separate from behavior changes. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Brief explanation

Use small commits, feature-compatible facades, representative integration tests, and canary/rollback for risky replacement. Avoid freezing delivery for a full rewrite or creating a new abstraction for every private method. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Code example

Use the explained example under [🔵 16.5 (S) What is branch by abstraction?](#-165-s-what-is-branch-by-abstraction). The seam lets old/new policies coexist while callers remain stable. Selection is captured for this composed instance; runtime flags should be captured coherently per operation. Dual comparison is safe here only because Calculate is assumed pure and deterministic. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Follow-up questions and answers

##### 🟣 What is the safest sequence for characterization testing and incremental extraction?

Capture outcomes and side effects first, introduce a seam without behavior change, extract one cohesive component, verify equivalence, and migrate callers gradually. Expand tests as each seam becomes clearer. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

##### 🟣 What are the risks?

Undocumented behavior, hidden global state, transaction changes, duplicate side effects, concurrency/disposal differences, and preserving bugs unintentionally. Record known quirks and test failure paths, not only successful outputs. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

##### 🟣 How would you sequence the change without stopping delivery?

Keep the old facade stable, integrate small extractions into normal feature work, and use a bounded old/new implementation switch for larger replacement. Limit concurrent structural changes in the same area and remove temporary paths after rollout. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Edge cases

Test boundary/rounding fixtures, exceptions, and policy-version behavior. Do not dual-run payment, email, or writes. Data migration and rollback need separate plans, and temporary flags/adapters need removal owners. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Trade-offs

Branch by abstraction keeps delivery moving but adds temporary complexity. Keep the seam narrow and retire the old implementation after evidence and the support window permit it. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

---

### 🔵 16.7 **(S)** How would you introduce SOLID into legacy code without a large rewrite?

#### Interview-ready answer

Start with the next valuable change and protect its behavior with tests. Extract the boundary that makes that change safer, then repeat. Prioritize volatile/high-risk seams rather than applying a uniform interface convention to the whole codebase. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Brief explanation

Use existing entry points as adapters and improve dependency direction incrementally. A successful modernization reduces delivery risk and change fan-out, not just class size. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Follow-up questions and answers

##### 🟣 What's the first step?

Understand the behavior and risk of a specific workflow, then add characterization tests at its stable boundary. Do not start by renaming layers or introducing a container without knowing the contract. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

##### 🟣 What would you avoid?

Big-bang rewrites, simultaneous behavior/structure changes, universal interface extraction, unowned feature flags, and dual execution of side-effecting paths. Avoid hiding dependency cycles with service location. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

---

### 🔵 16.8 **(S)** How would you remove a dependency cycle between two modules?

#### Interview-ready answer

Determine whether the cycle comes from shared policy, bidirectional orchestration, or misplaced ownership. Options include a coordinator, extracting stable shared contracts/policy, merging an inseparable capability, or asynchronous events when the consistency model permits. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Brief explanation

Choose based on invariants and workflow semantics, not merely to make the project graph compile. Events can remove a reference while adding temporal coupling and eventual consistency. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Code example

Design excerpt: the graph comments are illustrative and the interfaces are independent contract sketches, not a complete module solution.

```csharp
// Illustrative project graph, not executable C#.
// Sales.Application -> Sales.Domain
// Sales.Infrastructure -> Sales.Application + Sales.Domain
// Billing.Application -> Billing.Domain
// Billing.Infrastructure -> Billing.Application + Billing.Domain
// Checkout.Workflow -> Sales.Application + Billing.Application
// Host -> Checkout.Workflow + infrastructure modules
// No application/domain project references an infrastructure project.

public interface IAcceptSale
{
    System.Threading.Tasks.Task<System.Guid> AcceptAsync(
        System.Guid operationId, System.Threading.CancellationToken ct);
}
public interface ICreateInvoice
{
    System.Threading.Tasks.Task CreateAsync(
        System.Guid saleId, System.Threading.CancellationToken ct);
}
```

##### How this code relates to the answer

The workflow depends on module capabilities, while infrastructure implements policy-facing contracts. This removes circular project references without claiming that runtime calls cannot cross modules. A real coordinator needs explicit transaction/recovery semantics; accepting a sale and creating an invoice are not automatically atomic. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What are the options?

Move shared policy to an owned module, introduce a higher-level coordinator, invert a consumer port, merge tightly coupled modules, or use explicit integration events. Each should produce a clear acyclic graph and data owner. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

##### 🟣 What's the cost of each?

A shared module risks broad coupling; a coordinator adds orchestration; inversion adds contract ownership; merging reduces independence; events add delivery, ordering, idempotency, and consistency complexity. Compare against the real workflow. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Edge cases

Enforce compiled references and internal visibility. Test cross-module failure, replay, and ownership. Avoid a broad Shared project that leaks every domain type. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Trade-offs

A coordinator keeps synchronous sequencing explicit; events can decouple time but add delivery/idempotency/consistency obligations. Choose from the invariant, not diagram aesthetics. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

---

### 🔵 16.9 **(L)** What's your playbook for modernizing a legacy system incrementally?

#### Interview-ready answer

Inventory high-change/high-risk workflows, establish tests/telemetry, create stable facades, and extract cohesive policies/adapters in small slices. Use branch by abstraction for larger replacement, canary releases, and rollback. Retire temporary adapters/flags when complete. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Brief explanation

Track lead time, regression rate, change fan-out, and operational outcomes. Keep business delivery moving and prioritize changes with measurable benefit rather than a purity target. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

---

### 🔵 16.10 **(A)** How do you govern SOLID refactoring across a large codebase with many teams?

#### Interview-ready answer

Set ownership, dependency/compatibility guardrails, and a risk-based migration roadmap. Let teams refactor within stable contracts, coordinate cross-team changes through versioned adapters, and require tests/rollout plans for high-risk boundaries. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Brief explanation

Fund cleanup of temporary seams and monitor outcomes. Avoid an organization-wide rewrite or mandatory interface template; governance should keep the system releasable and contracts truthful. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

---

### Quick Revision

#### 30-second answer

Refactor toward a demonstrated safer change: characterize behavior, create a stable seam, extract cohesive policy, and migrate incrementally. Use branch by abstraction for replacement, but protect side effects and data consistency separately. Keep delivery and rollback available, then remove temporary paths.

#### Common interview traps

- Extract Interface does not automatically fix SRP or DIP.
- Dual-running writes can duplicate irreversible effects.
- Events are a semantic change, not a free way to remove dependency cycles.

---

## 17. Over-Application of SOLID

### 🔵 17.1 **(S)** What are common signs that SOLID has been over-applied?

#### Interview-ready answer

Signs include interfaces with no meaningful role, pass-through layers, tiny types that always change together, and speculative plugin/configuration frameworks. The design is over-applied when the added structure makes real changes and comprehension harder without protecting a useful boundary. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Trace one workflow and compare its navigation and change scope with a simpler design. Preserve valuable I/O/security/compatibility seams while consolidating incidental delegation. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Follow-up questions and answers

##### 🟣 Give three.

Interface-per-DTO/value object, six strategy classes that only return constants, and tests mocking 20 pass-through collaborators. These are review signals; verify whether a real contract or independent variation justifies them. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 17.2 **(S)** What is an interface-per-class design?

#### Interview-ready answer

It creates a matching interface for every implementation regardless of capability, variability, or ownership. The resulting duplicate surfaces can increase maintenance and mock-driven coupling. It is not required by DIP or ISP. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Keep interfaces for policy-facing external seams and real extension roles. Use concrete immutable values and pure local helpers when substitution adds no meaningful benefit. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 When is it justified?

When the interface expresses a useful client role, isolates volatile I/O, or supports external/runtime variation. One implementation can still justify a stable boundary. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 When is it a smell?

When it mirrors trivial data or a pass-through class, leaks implementation types, or exists only to satisfy a convention. Remove it carefully if public consumers depend on it. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 17.3 **(S)** What is excessive indirection?

#### Interview-ready answer

It is delegation or abstraction that adds navigation and obscures ownership without isolating meaningful variation. Several layers can be justified, but each should explain a contract, lifecycle, or change boundary. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

If a request passes through a service, manager, helper, and facade that all forward unchanged, inline redundant layers. Keep adapters that actually translate external semantics or protect policy. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 How would you detect it?

Trace a workflow, inspect pass-through methods and one-to-one abstractions, and measure how many types a developer must understand for one change. Ask what would break if a layer were removed. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 17.4 **(S)** What are "too many tiny types"?

#### Interview-ready answer

They are fragments that lack independent behavior/ownership and must be assembled to understand one cohesive responsibility. Small types are useful when they name real concepts; fragmentation is the problem, not size itself. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

A validation protocol split into many trivial classes can hide ordering and invariants. Consolidate the cohesive rule set while keeping genuinely independent policies separate. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 How would you consolidate?

Use co-change and client usage to merge fragments, inline forwarding classes, and simplify composition. Preserve externally useful contracts and tests. Do not merge unrelated policies into a new god object. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 17.5 **(S)** What is premature extensibility?

#### Interview-ready answer

It is adding extension mechanisms before the variation is understood or needed. Speculative generality is the broader smell of building unused general-purpose machinery; premature extensibility is one common form. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Keep a direct workflow with encapsulated seams and tests. Extract a supported extension point when a real second variation or credible requirement clarifies the contract. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 How does it differ from speculative generality?

Premature extensibility focuses on early hooks/plugins; speculative generality also includes unused generic frameworks, parameters, and abstractions. Both incur maintenance for hypothetical requirements. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 17.6 **(S)** A design follows all five principles but requires navigating 30 types to understand one workflow.

#### Interview-ready answer

The claimed compliance does not prove good design. Map the actual workflow, identify pass-through layers and fragments that change together, and consolidate them around a clear use-case coordinator. Keep real policy, external integration, and security boundaries. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Compare a concrete change before/after simplification and retain behavior/contract tests. The objective is understandable ownership, not reversing into one monolithic class. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 How would you simplify it?

Inline redundant forwarding, remove speculative factories, merge cohesive fragments, and make sequencing visible in one handler. Keep typed ports at meaningful external boundaries and explicit lifetime ownership. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 What would you keep?

Business invariants, stable public contracts, external adapters, authorization boundaries, and genuinely independent strategies. Keep tests that protect outcomes rather than every old call sequence. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 17.7 **(S)** Removing a conditional would require six tiny strategy classes with no independent behavior.

#### Interview-ready answer

Keep the conditional if the set is small/stable and the cases are simple. A local expression can be clearer than six classes plus registration. OCP does not require polymorphism for every branch. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Consider a data table when cases are constants, and extract strategies only when they gain independent behavior, dependencies, or ownership. Make unknown-case handling explicit. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;

public enum TaxCategory { Standard, Reduced, Exempt }
public static class TaxCalculator
{
    public static decimal Calculate(decimal taxableAmount, TaxCategory category)
    {
        if (taxableAmount < 0)
            throw new ArgumentOutOfRangeException(nameof(taxableAmount));
        decimal rate = category switch
        {
            TaxCategory.Standard => 0.10m,
            TaxCategory.Reduced => 0.05m,
            TaxCategory.Exempt => 0m,
            _ => throw new ArgumentOutOfRangeException(nameof(category))
        };
        return decimal.Round(taxableAmount * rate, 2,
            MidpointRounding.ToEven);
    }
}
```

##### How this code relates to the answer

All fixed cases remain visible in one authoritative calculator. Calculate(100m, Standard) returns 10m in this illustrative rule. Unknown enum values fail explicitly. Rates and rounding are invented solely for the coding example and are not real tax guidance. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 Which design is clearer and easier to change?

For the stated conditions, the local conditional or validated data table is usually clearer. The answer changes if cases become independently complex or externally extensible; explain the evidence rather than asserting a universal rule. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 What signals tell you to keep the conditional?

Fixed cases, one authoritative location, no per-case dependencies, and infrequent changes. Tests cover every case and unknown values. A class per constant adds little value. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Test each category, zero/negative input, unknown enum values, decimal overflow, and midpoint rounding. A real policy needs currency, jurisdiction, effective date, and approved rounding rules. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

Keep this simple while cases are fixed and data-only. Extract strategies when categories gain independent behavior/dependencies or external extension requirements. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 17.8 **(S)** A codebase has a mock-heavy architecture where every test mocks 20 collaborators.

#### Interview-ready answer

Review both responsibility boundaries and test strategy. The system may be fragmented or the tests may assert implementation rather than behavior. Keep pure collaborators real and fake meaningful external effects; extract unrelated workflows where evidence supports it. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Do not merely hide the 20 mocks in a fixture or dependency bag. Replace brittle assertions with stable outcomes while preserving tests for contractual effects and failures. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Independent xUnit test excerpt with a package reference to xunit. No tests were executed in this environment.

```csharp
using System;
using Xunit;

public sealed class DiscountPolicy
{
    public decimal Apply(decimal subtotal, bool eligible)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        return eligible ? subtotal * 0.90m : subtotal;
    }
}
public sealed class DiscountPolicyTests
{
    [Theory]
    [InlineData(100, true, 90)]
    [InlineData(100, false, 100)]
    [InlineData(0, true, 0)]
    public void Applies_the_promised_discount(int amount, bool eligible, int expected)
    {
        var policy = new DiscountPolicy();
        Assert.Equal((decimal)expected, policy.Apply(amount, eligible));
    }
    [Fact]
    public void Rejects_negative_subtotal()
    {
        Assert.Throws<ArgumentOutOfRangeException>(() =>
            new DiscountPolicy().Apply(-1m, true));
    }
}
```

##### How this code relates to the answer

The tests exercise real pure policy and assert results/preconditions rather than internal helper calls. Moving calculation into a private helper should not break them. The 10% rule is illustrative. Use focused fakes only when a meaningful external effect or nondeterministic dependency exists. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What's wrong?

Potentially mixed responsibilities, excessive indirection, or over-specified interactions. Mock count alone is not proof, but repeated irrelevant setup and harmless-refactor failures are strong signals. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 How would you fix it?

Choose a cohesive public unit, consolidate pass-through fragments, split independent use cases, and use focused fakes at I/O/time seams. Add integration tests for composition and real adapters. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Add approved rounding/boundary cases for a real pricing policy. Keep adapter integration tests and workflow effect tests; a pure unit test cannot prove database or provider behavior. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

Behavior tests are more refactor-resistant, while interaction assertions remain valid for contractual effects such as no send after rejection. Coverage percentage alone does not prove useful assertions. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 17.9 **(L)** How would you identify over-engineering in a code review?

#### Interview-ready answer

Ask which real variation or risk each abstraction protects, whether the workflow is traceable, and whether a simpler design preserves the contract. Look for unused hooks, duplicate surfaces, and types that always change together. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Review with a concrete future change rather than aesthetic preference. Require evidence for a public extension point and allow direct stable code when the seam has no demonstrated value. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What questions would you ask the author?

Which current client needs this role? What change becomes local? What invariant does this layer protect? Why is a delegate/concrete helper insufficient? What is the lifecycle/versioning cost, and how will unused machinery be removed? [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 17.10 **(A)** How do you prevent over-application of SOLID across an organization?

#### Interview-ready answer

Teach principles through trade-offs, publish examples of justified concrete designs, and review boundary outcomes rather than interface counts. Keep architecture rules focused on real risk and require evidence for broad frameworks or distributed splits. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Track onboarding, change fan-out, brittle tests, and operational cost. Give teams an exception process and periodically remove unused abstractions/temporary migration layers. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### Quick Revision

#### 30-second answer

Over-application creates structure without useful boundaries. Trace workflows, consolidate pass-through fragments, keep stable switches, and remove interfaces for trivial data. Preserve genuine policy/integration/security seams and evaluate simplification through real changes and tests.

#### Common interview traps

- Thirty types do not prove thirty useful responsibilities.
- Hiding mocks in a fixture does not reduce design coupling.
- Removing every interface is as dogmatic as adding one for every class.

---

## 18. Limits of SOLID

### 🔵 18.1 **(S)** What are the limits of SOLID as design guidance?

#### Interview-ready answer

SOLID helps organize object-oriented responsibilities and dependencies, but does not determine domain correctness, security, distributed consistency, data layout, or operational architecture. It is one lens among domain modeling, simplicity, performance, and reliability practices. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

A system can honor every class-level principle and still have duplicate charges or cross-tenant cache leaks. Define invariants and failure semantics first, then use SOLID to make them maintainable. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 When does it stop helping?

When the decision is primarily about consistency, deployment, algorithms, security, or measured hardware behavior rather than object responsibility. Continue using useful boundaries, but apply the domain-specific tools needed for the actual problem. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 18.2 **(S)** When should simplicity take precedence over a theoretically more SOLID design?

#### Interview-ready answer

When the extra abstraction does not protect a real variation or risk and makes the current workflow harder to understand. Simplicity must still preserve correctness, ownership, and public contracts; it is not permission to mix every concern. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Prefer a cohesive direct implementation with tests and encapsulation over a speculative framework. Revisit when change evidence or external consumers justify a seam. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;

public enum TaxCategory { Standard, Reduced, Exempt }
public static class TaxCalculator
{
    public static decimal Calculate(decimal taxableAmount, TaxCategory category)
    {
        if (taxableAmount < 0)
            throw new ArgumentOutOfRangeException(nameof(taxableAmount));
        decimal rate = category switch
        {
            TaxCategory.Standard => 0.10m,
            TaxCategory.Reduced => 0.05m,
            TaxCategory.Exempt => 0m,
            _ => throw new ArgumentOutOfRangeException(nameof(category))
        };
        return decimal.Round(taxableAmount * rate, 2,
            MidpointRounding.ToEven);
    }
}
```

##### How this code relates to the answer

All fixed cases remain visible in one authoritative calculator. Calculate(100m, Standard) returns 10m in this illustrative rule. Unknown enum values fail explicitly. Rates and rounding are invented solely for the coding example and are not real tax guidance. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 Give a concrete example.

Keep a fixed three-case tax switch instead of strategies, a registry, and a factory. The switch is the single authoritative rule and easy to test. Extract when cases gain independent behavior or repeated branching spreads. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Test each category, zero/negative input, unknown enum values, decimal overflow, and midpoint rounding. A real policy needs currency, jurisdiction, effective date, and approved rounding rules. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

Keep this simple while cases are fixed and data-only. Extract strategies when categories gain independent behavior/dependencies or external extension requirements. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 18.3 **(S)** When is a concrete dependency appropriate?

#### Interview-ready answer

For stable values, DTOs, pure cohesive algorithms, and local details with no useful variation boundary. Concrete types can express invariants more clearly than a mirrored interface. Use abstraction for volatile mechanisms or independent capabilities. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

A concrete Money value and local rounding policy can be direct dependencies. A vendor payment client is a stronger candidate for inversion because its types/failures are external and volatile. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 When would DIP be overkill?

When wrapping a stable trivial helper or immutable value adds no isolation, substitution, or contract benefit. Do not introduce an interface solely because a class is instantiated. Keep likely future extraction possible through encapsulation. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 18.4 **(S)** When is a `switch` the right answer instead of polymorphism?

#### Interview-ready answer

For a small stable closed set with simple cases and one authoritative location. It keeps alternatives visible and can be easier to validate. Polymorphism is better for independently complex/extensible variants or repeated branching. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Use explicit unknown-case behavior and tests. A switch at the composition boundary can also select implementations without violating the protected core policy. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Use the explained example under [🔵 18.2 (S) When should simplicity take precedence over a theoretically more SOLID design?](#-182-s-when-should-simplicity-take-precedence-over-a-theoretically-more-solid-design). All fixed cases remain visible in one authoritative calculator. Calculate(100m, Standard) returns 10m in this illustrative rule. Unknown enum values fail explicitly. Rates and rounding are invented solely for the coding example and are not real tax guidance. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What signals tell you?

Fixed categories, no per-case dependencies, rare changes, and no external plugins favor a switch. Independent ownership, frequent additions, and duplicated branches favor a strategy seam. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Test each category, zero/negative input, unknown enum values, decimal overflow, and midpoint rounding. A real policy needs currency, jurisdiction, effective date, and approved rounding rules. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

Keep this simple while cases are fixed and data-only. Extract strategies when categories gain independent behavior/dependencies or external extension requirements. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 18.5 **(S)** When is inheritance the right call?

#### Interview-ready answer

When a genuine behavioral subtype preserves the base contract and shared lifecycle/state is intentionally supported. The base must encapsulate invariants and define safe override points. Code reuse alone is not enough. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Use composition for independent behaviors or vendor wrappers. A template base can be appropriate for a controlled framework lifecycle, but public subclassing creates compatibility obligations. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Follow-up questions and answers

##### 🟣 When is it wrong?

When subtypes reject base capabilities, alter invariants, or inherit unrelated operations only to reuse code. Penguin/Fly and mutable Square/Rectangle are examples of mismatched behavioral contracts. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 18.6 **(S)** When would you use a struct instead of a class, even if it means losing polymorphism?

#### Interview-ready answer

Use a small immutable value in a measured data-intensive path where copy semantics and inline storage fit. Structs still support interface/generic capabilities, but runtime interface conversion may box. Prefer data layout and correctness over a class hierarchy when identity is not needed. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Account for default values, copy size, and boxing. A million small numeric samples may be better as a struct array than separate class objects; benchmark the actual workload. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;

public interface ITransform { double Apply(double value); }
public readonly struct Scale(double factor) : ITransform
{
    public double Apply(double value) => value * factor;
}
public static class CalculationKernel
{
    public static double Sum<TTransform>(ReadOnlySpan<double> values,
        TTransform transform) where TTransform : struct, ITransform
    {
        double total = 0;
        foreach (double value in values)
            total += transform.Apply(value);
        return total;
    }
}
```

##### How this code relates to the answer

The constrained generic preserves the struct type rather than converting it to an interface reference for each sample. The interface still defines the capability, so this is not abandoning DIP. Compare against interface/concrete alternatives on the actual runtime; no performance result is claimed. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Test empty input, NaN/infinity, overflow behavior, and numerical precision. Converting transform to ITransform inside the loop can box. Generic specialization/code size and large struct copies also need measurement. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

A concrete/constrained internal kernel can coexist with a coarse application port. Runtime heterogeneous strategy selection is simpler with interface references; use the generic path only when its benefits justify complexity. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 18.7 **(L)** How do you balance SOLID against performance and simplicity?

#### Interview-ready answer

Preserve contracts/invariants, profile the real bottleneck, and choose the smallest boundary that protects likely change. Keep coarse abstractions at edges and optimize internal kernels when measured. Document narrow exceptions and verify end-to-end improvement. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Brief explanation

Do not sacrifice authorization or ownership for a microbenchmark win. Re-evaluate when workload or variation changes, and retain tests that prevent semantic regressions. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

---

### 🔵 18.8 **(A)** How do you decide when to stop abstracting?

#### Interview-ready answer

Stop when another layer does not isolate a demonstrated variation, clarify ownership, or reduce meaningful risk. The current workflow should remain traceable and the next likely change should be local enough. More abstraction is not automatically more future-proof. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Brief explanation

Record the deferred variation and a review trigger if necessary. Prefer a reversible concrete design over publishing a speculative contract that will be costly to maintain. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### Quick Revision

#### 30-second answer

SOLID is one design lens, not a complete correctness or architecture method. Keep stable concrete code and switches when clearer, use inheritance only for truthful subtyping, and optimize measured kernels without breaking invariants. Stop abstracting when the next layer adds no demonstrated value.

#### Common interview traps

- Simplicity does not justify violating security or behavioral contracts.
- Structs can still implement interfaces, with boxing/lifetime considerations.
- A theoretically extensible design may be less adaptable to the real next requirement.

---

## 19. Performance & SOLID

### 🔵 19.1 **(S)** What performance costs do abstractions introduce?

#### Interview-ready answer

Potential costs include virtual/interface dispatch, lost inlining opportunities, wrapper/closure allocations, extra memory indirection, and DI graph construction/resolution. The runtime can optimize some of these, and their importance depends on call frequency and workload. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Brief explanation

Profile the deployed path, inspect allocations and CPU stacks, then benchmark candidate alternatives with representative inputs. A visible interface call is not proof of a significant bottleneck. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;

public interface ITransform { double Apply(double value); }
public readonly struct Scale(double factor) : ITransform
{
    public double Apply(double value) => value * factor;
}
public static class CalculationKernel
{
    public static double Sum<TTransform>(ReadOnlySpan<double> values,
        TTransform transform) where TTransform : struct, ITransform
    {
        double total = 0;
        foreach (double value in values)
            total += transform.Apply(value);
        return total;
    }
}
```

##### How this code relates to the answer

The constrained generic preserves the struct type rather than converting it to an interface reference for each sample. The interface still defines the capability, so this is not abandoning DIP. Compare against interface/concrete alternatives on the actual runtime; no performance result is claimed. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 Virtual dispatch, allocation, indirection, DI resolution

Dispatch may add an indirect call or inhibit optimization; allocations increase GC pressure; pointer chasing affects locality; DI creates/resolves graphs and tracks ownership. Separate startup, first-use, and steady-state costs. Do not invent a universal per-call cost. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Edge cases

Test empty input, NaN/infinity, overflow behavior, and numerical precision. Converting transform to ITransform inside the loop can box. Generic specialization/code size and large struct copies also need measurement. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Trade-offs

A concrete/constrained internal kernel can coexist with a coarse application port. Runtime heterogeneous strategy selection is simpler with interface references; use the generic path only when its benefits justify complexity. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

---

### 🔵 19.2 **(S)** DIP introduces indirection on a performance-critical path.

#### Interview-ready answer

First quantify whether the indirection materially affects the latency/CPU budget. Compare interface, concrete, delegate, and constrained-generic variants while preserving identical work. Keep policy boundaries coarse and move repeated dispatch outside the hot loop where possible. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Brief explanation

Validate throughput, tail latency, allocations, and code-size effects under the deployed runtime/JIT mode. An isolated microbenchmark improvement may not affect request latency. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Code example

Use the explained example under [🔵 19.1 (S) What performance costs do abstractions introduce?](#-191-s-what-performance-costs-do-abstractions-introduce). The constrained generic preserves the struct type rather than converting it to an interface reference for each sample. The interface still defines the capability, so this is not abandoning DIP. Compare against interface/concrete alternatives on the actual runtime; no performance result is claimed. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Follow-up questions and answers

##### 🟣 What measurements would guide the decision?

CPU profiles, call frequency, allocation stacks, inlining/disassembly evidence, realistic microbenchmarks, and end-to-end load tests. Control warm-up, inputs, concurrency, and runtime settings; measure variance and regression risk. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

##### 🟣 What alternatives exist?

Batch across the port, choose a strategy once outside the loop, use constrained generics or a concrete internal kernel, and reduce allocations/data indirection. Preserve the outer policy-facing seam and shared contract tests. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Edge cases

Test empty input, NaN/infinity, overflow behavior, and numerical precision. Converting transform to ITransform inside the loop can box. Generic specialization/code size and large struct copies also need measurement. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Trade-offs

A concrete/constrained internal kernel can coexist with a coarse application port. Runtime heterogeneous strategy selection is simpler with interface references; use the generic path only when its benefits justify complexity. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

---

### 🔵 19.3 **(S)** A calculation creates millions of small class instances and causes heavy GC.

#### Interview-ready answer

Determine whether the objects represent identity or just transient values. Use compact immutable structs/arrays, streaming/batching, or reduced intermediate materialization when semantics fit. SOLID does not require a class/interface per sample. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Brief explanation

Measure allocation survival, copy costs, boxing, and cache locality. Pooling adds ownership and retention complexity and should not be the first reflex. Preserve numerical correctness and invariants. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Code example

Use the explained example under [🔵 19.1 (S) What performance costs do abstractions introduce?](#-191-s-what-performance-costs-do-abstractions-introduce). The constrained generic preserves the struct type rather than converting it to an interface reference for each sample. The interface still defines the capability, so this is not abandoning DIP. Compare against interface/concrete alternatives on the actual runtime; no performance result is claimed. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Follow-up questions and answers

##### 🟣 How would SOLID influence your design decisions?

Keep the calculation policy cohesive and isolate storage/processing choices behind a coarse boundary if they vary. Do not use object-oriented fragmentation inside a data kernel merely to appear compliant. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

##### 🟣 When would you sacrifice a principle?

Prefer a documented narrow implementation exception when measurements show a real SLO benefit and contracts remain intact. Often no principle is actually sacrificed: concrete internal data layout can coexist with sound dependency direction. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Edge cases

Test empty input, NaN/infinity, overflow behavior, and numerical precision. Converting transform to ITransform inside the loop can box. Generic specialization/code size and large struct copies also need measurement. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Trade-offs

A concrete/constrained internal kernel can coexist with a coarse application port. Runtime heterogeneous strategy selection is simpler with interface references; use the generic path only when its benefits justify complexity. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

---

### 🔵 19.4 **(S)** Profiling shows interface dispatch inside a hot loop.

#### Interview-ready answer

Seeing dispatch in a profile is a starting point, not proof that removing it helps. Measure its share of total cost and compare semantically identical alternatives. Check whether the runtime already devirtualizes and whether allocations or memory locality dominate. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Brief explanation

Try selecting the algorithm once and batching, then validate the deployed workload. Keep the public contract stable and avoid a broad rewrite based on one trace. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Follow-up questions and answers

##### 🟣 What evidence would you require before changing the design?

Repeated representative profiles, a controlled benchmark with disassembly where useful, and end-to-end improvement beyond noise. Include code-size, startup, and maintenance impact. Reject changes that weaken correctness for an insignificant gain. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

---

### 🔵 19.5 **(S)** How do DI startup and resolution costs affect a large application?

#### Interview-ready answer

Large graphs, validation, reflection/activation, and heavy constructors can increase cold-start and first-resolution time. Per-request resolution can add allocation, but business/I/O work often dominates. Keep constructors cheap and lifetimes correct before optimizing container mechanics. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Brief explanation

Measure host build, first root activation, and steady-state resolution separately. Do not disable useful validation or promote scoped services to singleton solely to improve startup. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Code example

ASP.NET Core Web SDK, C# 12 or later. Independent minimal host example; not a full business application.

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var builder = WebApplication.CreateBuilder(args);
builder.Host.UseDefaultServiceProvider((context, options) =>
{
    options.ValidateScopes = true;
    options.ValidateOnBuild = true;
});
builder.Services.AddScoped<RequestState>();
builder.Services.AddScoped<RequestHandler>();
var app = builder.Build();
app.MapGet("/scope-id", (RequestHandler handler) => handler.ScopeId);
app.Run();

public sealed class RequestState
{
    public System.Guid Id { get; } = System.Guid.NewGuid();
}
public sealed class RequestHandler(RequestState state)
{
    public System.Guid ScopeId => state.Id;
}
```

##### How this code relates to the answer

The host assembles one graph and explicitly enables validation. RequestHandler and RequestState share a request scope; changing the handler to singleton would create an invalid scoped capture detected by validation. The endpoint is only an observable lifetime demonstration. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 How would you measure?

Use cold-start traces and timers around host build/initialization, benchmark representative root resolution in proper scopes, and profile allocations under load. Include validation enabled and supported environment variants, not only a tiny isolated container. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Edge cases

Validate factory bodies/open-generic closures through composition tests, plus options and environment variants. Do not call BuildServiceProvider during registration or resolve scoped work from the root. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Trade-offs

Validation has startup cost but catches important defects. Keep it and measure cold start before optimizing; it is not a proof of every behavioral or security contract. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

---

### 🔵 19.6 **(L)** How do you balance SOLID against performance in a system with strict latency requirements?

#### Interview-ready answer

Define budgets, profile real traffic, and preserve coarse stable contracts while optimizing proven kernels. Favor batching, compact data, and explicit ownership before removing architecture boundaries. Use benchmarks and load tests as regression gates. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Brief explanation

Document exceptions with measured benefit, owner, and review trigger. Keep cancellation, security, and failure semantics unchanged, and validate tail latency under contention rather than only average single-thread speed. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

---

### 🔵 19.7 **(A)** How do you decide where abstractions add value vs where they add cost?

#### Interview-ready answer

Map independent change/ownership boundaries and compare them with measured runtime/operational costs. Keep abstraction where it protects policy or external contracts; use concrete optimized implementation inside a cohesive boundary when variation is absent. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Brief explanation

Evaluate lifecycle, compatibility, testing, and developer comprehension as well as nanoseconds. Avoid both universal abstraction and universal de-abstraction; make the decision local and evidence-based. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

---

### Quick Revision

#### 30-second answer

Abstraction costs are potential, not universal. Profile first, benchmark equivalent alternatives, and validate end-to-end. Keep coarse policy seams while batching or optimizing internal kernels. Separate startup from steady-state DI cost and never fix performance by breaking lifetime or correctness contracts.

#### Common interview traps

- A profile showing dispatch does not prove it is the dominant cost.
- Pooling and structs can introduce copying, retention, or ownership costs.
- Disabling validation or using singleton state is not a safe generic optimization.

---

## 20. Production Troubleshooting

### 🔵 20.1 **(S)** DI activation fails at startup after a refactor.

#### Interview-ready answer

Read the full exception chain and identify the failing root/service type, missing registration, constructor ambiguity, cycle, or lifetime mismatch. Reproduce with the same environment/module configuration and compare the registration diff. Resolve representative roots in proper scopes. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Brief explanation

Do not mask the failure by adding IServiceProvider or optional dependencies. Correct the graph/ownership and add a composition regression test for the failing configuration. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Code example

ASP.NET Core Web SDK, C# 12 or later. Independent minimal host example; not a full business application.

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var builder = WebApplication.CreateBuilder(args);
builder.Host.UseDefaultServiceProvider((context, options) =>
{
    options.ValidateScopes = true;
    options.ValidateOnBuild = true;
});
builder.Services.AddScoped<RequestState>();
builder.Services.AddScoped<RequestHandler>();
var app = builder.Build();
app.MapGet("/scope-id", (RequestHandler handler) => handler.ScopeId);
app.Run();

public sealed class RequestState
{
    public System.Guid Id { get; } = System.Guid.NewGuid();
}
public sealed class RequestHandler(RequestState state)
{
    public System.Guid ScopeId => state.Id;
}
```

##### How this code relates to the answer

The host assembles one graph and explicitly enables validation. RequestHandler and RequestState share a request scope; changing the handler to singleton would create an invalid scoped capture detected by validation. The endpoint is only an observable lifetime demonstration. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 How would you diagnose it?

Inspect inner exceptions, constructor signatures, registration order, module loading, and options. Reproduce the exact host build and exercise factory/open-generic paths. Separate graph activation errors from external connectivity failures. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 How would you prevent it?

Enable ValidateScopes/ValidateOnBuild, validate options, and run full-host composition tests for supported environments. Keep constructors side-effect-light and add tests for dynamic factories and selected implementations. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Edge cases

Validate factory bodies/open-generic closures through composition tests, plus options and environment variants. Do not call BuildServiceProvider during registration or resolve scoped work from the root. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Trade-offs

Validation has startup cost but catches important defects. Keep it and measure cold start before optimizing; it is not a proof of every behavioral or security contract. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

---

### 🔵 20.2 **(S)** A service intermittently throws `ObjectDisposedException` after a lifetime refactor.

#### Interview-ready answer

Likely causes include scoped objects retained by longer-lived services, fire-and-forget work outliving a scope, manual disposal of container-owned dependencies, or deferred enumeration after disposal. Confirm the actual object's owner and use timeline rather than assuming one cause. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Brief explanation

Correlate creation/disposal/use IDs and stack traces, inspect task ownership, and test shutdown/concurrent requests. Await work inside the scope and keep ownership explicit. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Code example

C# 12. Requires Microsoft.Extensions.Hosting, DependencyInjection, and Logging. Excerpt: register a real scoped IBatchHandler and the hosted worker in the host; its business implementation is not supplied.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;

public interface IBatchHandler
{
    Task RunAsync(CancellationToken ct);
}
public sealed class BatchWorker(
    IServiceScopeFactory scopes, ILogger<BatchWorker> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            try
            {
                await using var scope = scopes.CreateAsyncScope();
                var handler = scope.ServiceProvider.GetRequiredService<IBatchHandler>();
                await handler.RunAsync(stoppingToken);
            }
            catch (OperationCanceledException) when (stoppingToken.IsCancellationRequested)
            {
                break;
            }
            catch (Exception ex)
            {
                logger.LogError(ex, "Batch failed; durable recovery policy applies.");
            }
            try { await Task.Delay(TimeSpan.FromSeconds(5), stoppingToken); }
            catch (OperationCanceledException) when (stoppingToken.IsCancellationRequested)
            { break; }
        }
    }
}
```

##### How this code relates to the answer

Each batch owns an async scope, and all handler work is awaited before disposal. Container access is confined to the hosting boundary. Register IBatchHandler scoped and BatchWorker with AddHostedService; the actual handler must implement durable replay/checkpoint behavior. Logging a failure is not a complete recovery policy. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What lifetime defect is likely?

A shorter-lived dependency is used after its scope ends, often by a singleton or unowned background task. Manual disposal or returning an IQueryable/stream backed by a disposed resource can produce the same symptom. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 How would you trace it?

Log safe instance/scope IDs and creation/disposal events, capture the failing stack, and correlate task/request lifetimes. Add a controlled test that ends the scope before delayed work resumes, then verify the corrected ownership. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Edge cases

Test shutdown mid-batch, handler failure, disposal, and concurrent batches with separate scopes. Avoid retaining the handler or deferred queries after disposal. Long work needs bounded units/checkpoints where feasible. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Trade-offs

A singleton coordinator with per-unit scopes preserves ownership. Do not keep one DbContext for process lifetime or change it to singleton to avoid scope creation. [DbContext lifetime](https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/)

---

### 🔵 20.3 **(S)** A circular DI registration causes startup failure.

#### Interview-ready answer

The cycle reveals a construction dependency problem and often mixed orchestration/shared policy. Map the constructor graph and call workflow, then extract a coordinator, shared cohesive policy, or inverted port. Preserve state and transaction ownership. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Brief explanation

Do not merely defer resolution with Lazy or service location; that can move the failure to runtime and retain the semantic cycle. Domain relationships can remain cyclic without cyclic object construction. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Follow-up questions and answers

##### 🟣 What does it reveal about the design?

Potentially bidirectional orchestration, unclear ownership, or two services splitting one invariant. It can also be a registration mistake, so inspect both intended design and actual wiring. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 How would you break the cycle?

Choose one workflow owner, extract shared decisions, or introduce an explicit event boundary only if asynchronous consistency fits. Merge inseparable responsibilities when appropriate and test the resulting acyclic graph. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

---

### 🔵 20.4 **(S)** A contract version mismatch between a library and a consumer causes runtime failure.

#### Interview-ready answer

Inspect the loaded assembly/package versions, target frameworks, deployment artifacts, and exact missing type/member exception. A consumer can compile against one version and load another at runtime. Reproduce using the published artifact, not only local source. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Brief explanation

Use locked/reviewed dependency graphs, API compatibility checks, and old-binary consumer tests. Deploy coherent artifacts and maintain adapters/side-by-side contracts for supported migrations. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;

public interface ITextExporter
{
    string Export(string title);
}
// Contract permits only cultures declared by SupportsCulture.
public interface ILocalizedTextExporter
{
    bool SupportsCulture(string culture);
    string Export(string title, string culture);
}
public sealed class LegacyExporterAdapter(ITextExporter legacy) : ILocalizedTextExporter
{
    public bool SupportsCulture(string culture) =>
        string.Equals(culture, "invariant", StringComparison.OrdinalIgnoreCase);
    public string Export(string title, string culture)
    {
        // This adapter truthfully supports only the old invariant format.
        if (!string.Equals(culture, "invariant", StringComparison.OrdinalIgnoreCase))
            throw new NotSupportedException("Legacy exporter supports invariant only.");
        return legacy.Export(title);
    }
}
public sealed class ExportApi(ILocalizedTextExporter exporter)
{
    [Obsolete("Use Export(title, culture).", error: false)]
    public string Export(string title) => Export(title, "invariant");
    public string Export(string title, string culture) => exporter.Export(title, culture);
}
```

##### How this code relates to the answer

The old overload remains as a binary/source migration path while the new overload is explicit. The adapter cannot manufacture localization; its capability contract must document invariant-only support or expose capability discovery. If the new contract mandates all cultures, this adapter would not satisfy it and a separate restricted contract is required. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Follow-up questions and answers

##### 🟣 How would you detect it before deployment?

Run integration/smoke tests on the actual publish output with representative old/new consumers, inspect transitive package resolution, and compare API baselines. Recompilation alone does not test old binary compatibility. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

##### 🟣 How would you prevent it?

Pin/lock supported dependency sets, publish compatibility ranges, retain old signatures/adapters, and coordinate deployment of incompatible contracts. Avoid manually mixing assemblies from different releases. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Edge cases

Test old binaries, source recompilation, supported cultures, exception semantics, and every target runtime. Do not replace the old overload with one optional-parameter signature and assume old compiled calls survive. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Trade-offs

Adapters enable staged migration only where semantics can be preserved. Default interface methods are another option for valid common fallback behavior, not a universal compatibility guarantee. [Default interface implementations](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions) [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

---

### 🔵 20.5 **(S)** A captive dependency causes stale data across requests in production.

#### Interview-ready answer

Confirm whether a singleton retains scoped request state or a long-lived DbContext. Compare instance IDs and tracked entities across requests, then correct the consumer lifetime or create a fresh owned unit of work. Stale data can also come from caching/replicas, so verify evidence. [DbContext lifetime](https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/)

#### Brief explanation

Enable scope/build validation and concurrency/disposal tests. Do not treat clearing a change tracker as a complete repair for incorrect lifetime and thread-safety ownership. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Code example

Use the explained example under [🔵 20.2 (S) A service intermittently throws ObjectDisposedException after a lifetime refactor.](#-202-s-a-service-intermittently-throws-objectdisposedexception-after-a-lifetime-refactor). Each batch owns an async scope, and all handler work is awaited before disposal. Container access is confined to the hosting boundary. Register IBatchHandler scoped and BatchWorker with AddHostedService; the actual handler must implement durable replay/checkpoint behavior. Logging a failure is not a complete recovery policy. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Follow-up questions and answers

##### 🟣 What's the symptom?

Unexpected reuse of state/context IDs across requests, stale tracked values, growing retention, and possible concurrency faults. Distinguish this from cache TTL, replica lag, or isolation-level behavior. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 How would you detect it at startup?

Enable ValidateScopes and ValidateOnBuild and exercise the real roots/factories. Static graph validation catches common scoped capture but cannot prove arbitrary factory or global-reference safety. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 How would you fix it?

Make request work scoped, or let a singleton coordinator create/dispose a fresh scope/context per operation. Await all work before disposal and avoid sharing one DbContext across parallel operations. [DbContext lifetime](https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/) [Async return contracts](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/async-return-types)

#### Edge cases

Test shutdown mid-batch, handler failure, disposal, and concurrent batches with separate scopes. Avoid retaining the handler or deferred queries after disposal. Long work needs bounded units/checkpoints where feasible. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Trade-offs

A singleton coordinator with per-unit scopes preserves ownership. Do not keep one DbContext for process lifetime or change it to singleton to avoid scope creation. [DbContext lifetime](https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/)

---

### 🔵 20.6 **(S)** A decorator chain has the wrong order, causing caching to happen before authorization.

#### Interview-ready answer

Treat protected-data exposure as a security incident: disable unsafe caching, purge affected entries, and investigate exposure through the approved incident process. Then ensure authorization precedes protected cache access and keys include every security-relevant dimension. [Authorization and cache ordering](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/output?view=aspnetcore-10.0)

#### Brief explanation

Order alone is insufficient if two authorized users can access different representations under the same key. Test tenant/user/resource/permission boundaries and revocation, and make the chain explicit in composition. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Code example

Security design excerpt, not a complete authorization/cache implementation. Trusted identity, authoritative access checks, collision-free keys, and real adapter tests are required.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record Caller(string TenantId, string UserId, string PermissionVersion);
public sealed record ReportView(string Text);
public interface IReportAccess
{
    Task DemandAsync(Caller caller, Guid reportId, CancellationToken ct);
}
public interface IProtectedReportSource
{
    Task<ReportView> ReadAsync(Caller caller, Guid reportId, CancellationToken ct);
}
public interface IReportViewCache
{
    Task<ReportView> GetOrCreateAsync(
        (string Tenant, string User, string PermissionVersion, Guid ReportId) key,
        Func<CancellationToken, Task<ReportView>> load, CancellationToken ct);
}
public sealed class ProtectedReportReader(
    IReportAccess access, IReportViewCache cache, IProtectedReportSource source)
{
    public async Task<ReportView> ReadAsync(Caller caller, Guid reportId,
        CancellationToken ct)
    {
        await access.DemandAsync(caller, reportId, ct);
        var key = (caller.TenantId, caller.UserId, caller.PermissionVersion, reportId);
        return await cache.GetOrCreateAsync(key,
            token => source.ReadAsync(caller, reportId, token), ct);
    }
}
```

##### How this code relates to the answer

Authorization runs before every protected cache access, including hits. The typed key isolates tenant/user/permission version and resource. A real adapter must serialize the tuple without collisions and include all representation dimensions such as locale/filters/field permissions. Caller identity/version must come from trusted context, not arbitrary request input. [Authorization and cache ordering](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/output?view=aspnetcore-10.0)

#### Follow-up questions and answers

##### 🟣 How would you detect it?

Use an integration test that primes a cache as one principal and requests it as another unauthorized/differently authorized principal. Trace stage order and inspect physical keys without logging sensitive payloads. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 How would you enforce order?

Build the chain in one reviewed composition function, validate required stages/order, and run security regression tests against the assembled service. Prevent callers from resolving a bypassing inner service directly. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Edge cases

Test cross-tenant identical IDs, unauthorized hits, differing field permissions, revocation, and concurrent requests. PermissionVersion must reflect current authoritative state; stale token claims are not enough. Cache/source adapters must preserve ownership and cancellation. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Trade-offs

Per-user keys can reduce cache sharing but are safer than accidental cross-principal reuse. Shared caching is possible only with a proven common representation/authorization contract. Order alone is insufficient. [Authorization and cache ordering](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/output?view=aspnetcore-10.0)

---

### 🔵 20.7 **(L)** What startup validation would you add to catch SOLID-related wiring mistakes?

#### Interview-ready answer

Validate DI scopes/build, options, provider keys, module completeness, and required decorator ordering. Add architecture/API compatibility checks in CI and full-host composition tests for each supported environment. Exercise factories and open generics explicitly. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Brief explanation

Keep readiness/connectivity checks separate and bounded. Startup validation cannot prove business substitutability or every security path, so retain shared contract and assembled-pipeline tests. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

---

### Quick Revision

#### 30-second answer

Diagnose wiring with the full graph, configuration, and artifact versions. Correct ownership rather than hiding failures with service location. Validate scopes/options/variants and test actual publish output. Protected-cache exposure requires containment plus authorization order and security-complete keys.

#### Common interview traps

- Stale data is not automatically a captive dependency.
- A successful local build does not prove deployed binary compatibility.
- Authorization before caching is necessary but not sufficient for safe personalized keys.

---

## 21. Code Reading & Review

Read each snippet. What SOLID principles are violated, and how would you fix it?

### 🔵 21.1 **(S)**

#### Original code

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

#### Interview-ready answer

The snippet suggests SRP/DIP pressure because policy and several mechanisms share one processor, but multiple steps alone do not prove a violation. Preserve one use-case coordinator and extract independent policy/adapters. Also inspect correctness: discount is computed but not explicitly used, and save/charge/email/audit have partial-failure windows. A safe redesign needs durable outcomes, not only more classes. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### What it does

As pasted it is incomplete: Order and helper methods are undefined. Assuming those collaborators exist, it calls the helpers sequentially and stops at the first exception. There is no printed output. discount is assigned but not explicitly passed to save/charge; CalculateDiscount might mutate o, so unused pricing is a risk to investigate, not a proven bug. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### What's wrong

Compilation: missing types/helpers in this excerpt. Correctness risks: discount not applied explicitly, saved-but-uncharged orders, charged-but-email-failed orders, and audit skipped after email failure. Design smells: independent actors/mechanisms mixed. No inheritance/interface contract is shown, so LSP/ISP violations cannot be inferred. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Fix

C# 12 syntax. IOrderCommitter is an application port whose transaction/idempotency behavior must be implemented and integration-tested. No database/provider implementation is supplied.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record PlaceOrder(Guid OrderId, decimal Subtotal);
public sealed record AcceptedOrder(Guid OrderId, decimal Total);
public sealed record PaymentRequested(Guid OrderId, decimal Amount);

public interface IOrderCommitter
{
    // Atomically persist order, audit fact, and outbox event.
    // Deduplicate OrderId and reject a conflicting repeated payload.
    Task<AcceptedOrder> CommitAsync(
        AcceptedOrder order, PaymentRequested payment, CancellationToken ct);
}

public interface IDiscountPolicy
{
    decimal CalculateDiscount(decimal subtotal);
}

public sealed class PlaceOrderHandler(
    IOrderCommitter committer, IDiscountPolicy discounts)
{
    public Task<AcceptedOrder> HandleAsync(PlaceOrder request, CancellationToken ct)
    {
        ArgumentNullException.ThrowIfNull(request);
        if (request.OrderId == Guid.Empty || request.Subtotal < 0)
            throw new ArgumentException("Invalid order.", nameof(request));
        ct.ThrowIfCancellationRequested();
        decimal discount = discounts.CalculateDiscount(request.Subtotal);
        if (discount < 0 || discount > request.Subtotal)
            throw new InvalidOperationException("Discount violates pricing contract.");
        decimal total = decimal.Round(request.Subtotal - discount, 2,
            MidpointRounding.ToEven);
        var order = new AcceptedOrder(request.OrderId, total);
        return committer.CommitAsync(order,
            new PaymentRequested(order.OrderId, order.Total), ct);
    }
}
```

#### How the fix works

The discount is calculated, checked against the pricing contract, and explicitly subtracted before commitment. The handler owns acceptance sequencing, not SQL or email transport. The committer contract requires one local atomic write including the outbox/audit fact. A separate worker charges with a durable operation key and advances order state; this example does not claim the card is charged when acceptance returns. Real pricing, currency, and payment rejection policy must be added in their owning boundaries. [Transactional outbox](https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-out-box-cosmos)

#### Verification

Characterize current pricing and state/effect ordering, then test failure at every boundary. Verify local atomic order/audit/outbox writes, idempotent payment replay, and explicit pending/rejected/unknown states. The async durable workflow changes the completion contract, so migrate callers deliberately. [Transactional outbox](https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-out-box-cosmos)

#### Edge cases

Test conflicting duplicate IDs, cancellation/commit races, atomic outbox persistence, payment rejection/unknown outcome, and worker replay. An outbox requires a relay and idempotent consumers; it does not create universal exactly-once delivery. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/) [Transactional outbox](https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-out-box-cosmos)

#### Trade-offs

A durable workflow adds state/recovery complexity but avoids treating unrelated external effects as one local transaction. For a purely local write, do not add distributed machinery unnecessarily. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 21.2 **(S)**

#### Original code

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

#### Interview-ready answer

There is a definite missing-return compilation defect for unmatched countries. The growing data-only cases may be better as validated configuration rather than strategy classes. Use polymorphism only if cases have independent behavior/dependencies. OCP concerns arise from repeated changes to stable policy, not merely the presence of switch. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### What it does

As a member in a containing type with Order defined, this still fails CS0161 because an unmatched country can reach the end. Therefore there is no actual runtime output. The shown branches intend to return 5m, 7m, or 8m; o is unused. [Missing-return diagnostic](https://learn.microsoft.com/en-us/dotnet/csharp/misc/cs0161)

#### What's wrong

Compilation: not all code paths return a value. Contract gap: unknown/null country behavior is undefined. Maintainability: many expanding cases. The method is not standalone without its containing type/Order. No SRP/LSP violation follows automatically from this snippet. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Fix

Independent C# design excerpt; real adapters/collaborators are not supplied.

```csharp
using System;
using System.Collections.Generic;

public sealed record Order(Guid Id);
public sealed class ShippingCalculator
{
    private readonly Dictionary<string, decimal> rates;
    public ShippingCalculator(IEnumerable<KeyValuePair<string, decimal>> configuredRates)
    {
        rates = new Dictionary<string, decimal>(StringComparer.OrdinalIgnoreCase);
        foreach (var pair in configuredRates)
        {
            if (string.IsNullOrWhiteSpace(pair.Key) || pair.Value < 0 ||
                !rates.TryAdd(pair.Key, pair.Value))
                throw new ArgumentException("Invalid or duplicate shipping rate.");
        }
    }
    public decimal CalculateShipping(Order order, string country)
    {
        ArgumentNullException.ThrowIfNull(order);
        ArgumentException.ThrowIfNullOrWhiteSpace(country);
        return rates.TryGetValue(country, out decimal rate) ? rate :
            throw new ArgumentException("Unsupported country.", nameof(country));
    }
}
```

#### How the fix works

Every path returns or throws, fixing the missing-return defect. The calculator copies/validates configuration so external mutation cannot alter its dictionary. New constant rates change validated data rather than the algorithm. If countries have independent complex rules, use a strategy port instead. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Verification

Compile the corrected method in its intended project, test all configured rates and unknown/blank inputs, and verify currency/effective-date behavior. The data table preserves constant-rate behavior while fixing the missing path. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Test known/unknown/blank countries, casing, negative/duplicate rates, and configuration reload/versioning. Currency and effective dates must be explicit in a real shipping contract. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

A table is simpler than a class per constant; polymorphism becomes useful when country rules have independent behavior/dependencies. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 21.3 **(S)**

#### Original code

```csharp
class Bird { public virtual void Fly() { } }
class Penguin : Bird { public override void Fly() => throw new NotSupportedException(); }
```

#### Interview-ready answer

If Bird promises flight, Penguin violates LSP by rejecting that capability. Remodel with separate IFlyer/ISwimmer roles and keep taxonomy independent. The empty base method also means the snippet alone does not establish a meaningful flight postcondition; state the assumed contract explicitly. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### What it does

With System imported, declarations are legal. Calling new Bird().Fly() does nothing; calling Fly on a Penguin through Bird throws NotSupportedException. Nothing prints unless a caller adds output. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### What's wrong

Not a compilation defect under the assumed imports. Behavioral violation depends on the base flight promise; the scenario establishes that callers expect it. Replacing throw with a no-op does not honor a real flight contract. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Fix

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;

public abstract class Bird { }
public interface IFlyer { string Fly(); }
public interface ISwimmer { string Swim(); }
public sealed class Penguin : Bird, ISwimmer
{
    public string Swim() => "Penguin swimming";
}
public sealed class Sparrow : Bird, IFlyer
{
    public string Fly() => "Sparrow flying";
}
public sealed class Duck : Bird, IFlyer, ISwimmer
{
    public string Fly() => "Duck flying";
    public string Swim() => "Duck swimming";
}
public static class FlightWorkflow
{
    public static string Launch(IFlyer flyer)
    {
        ArgumentNullException.ThrowIfNull(flyer);
        return flyer.Fly();
    }
}
```

#### How the fix works

FlightWorkflow accepts only a truthful flight capability. Penguin cannot be passed to Launch, while Duck and Sparrow can. Returned strings make the demonstration observable; they are not a physical flight model. Common taxonomy no longer forces unsupported behavior. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Verification

Test the new flight/swim capabilities and compile callers. Preserve/deprecate the old public API deliberately; a capability split may require migration rather than a drop-in binary replacement. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Edge cases

Test each capability and null input. For public migration, retain/deprecate the old API deliberately; changing Bird.Fly is not automatically binary-compatible. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Trade-offs

Capability composition avoids an inheritance tree for every behavior combination. Do not create interfaces for every property; use them for meaningful client roles. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 21.4 **(S)**

#### Original code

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

#### Interview-ready answer

The contract mixes data access, unit-of-work/transaction control, and logging. ISP is likely violated when clients need only a subset; SRP/DIP concerns depend on implementation and provider leakage. Split by real client roles, clarify absence/query semantics, and make transaction ownership explicit. Do not automatically introduce a generic repository over every ORM. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### What it does

This is a legal interface declaration with the appropriate System, Collections.Generic, and Linq.Expressions imports. It has no executable behavior/output. Implementers must provide every abstract member. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### What's wrong

No intrinsic compilation error under assumed imports. Design risks: unrelated capabilities, unclear Save versus Commit semantics, no not-found contract, and expression/provider coupling. The interface alone does not prove every implementation violates LSP. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Fix

Independent C# design excerpt; real adapters/collaborators are not supplied.

```csharp
using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;

public interface IEntityReader<T> where T : class
{
    Task<T?> GetAsync(int id, CancellationToken ct);
    Task<IReadOnlyList<T>> FindAsync(string query, CancellationToken ct);
}
public interface IEntityWriter<T> where T : class
{
    void Add(T item);
    void Update(T item);
    void Delete(int id);
}
public interface IUnitOfWork
{
    Task CommitAsync(CancellationToken ct);
}
public interface ITransactionScope : IAsyncDisposable
{
    Task CommitAsync(CancellationToken ct);
}
public interface ITransactionFactory
{
    Task<ITransactionScope> BeginAsync(CancellationToken ct);
}
```

#### How the fix works

Reads, writes, unit-of-work commitment, and explicit transaction ownership are separate capabilities. Logging is a separate infrastructure concern. The string query is only a sketch; use typed use-case query objects in a real application. Transaction disposal must have a documented rollback/no-commit contract. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Verification

Use a client/member matrix, migrate read/write/transaction clients, and test commit/rollback/disposal and not-found/query behavior. Retain a legacy adapter if the interface is public. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Test not-found, query semantics, commit failure/cancellation, transaction disposal, and ownership. Do not leak provider-specific expressions/IQueryable when policy needs stable semantics. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Trade-offs

Do not invent a generic repository merely to wrap EF Core. Use direct DbContext in a suitable application boundary or focused query/command ports where isolation adds value. [DbContext lifetime](https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/)

---

### 🔵 21.5 **(S)**

#### Original code

```csharp
class EmailService {
    public void Send(string to, string body) {
        var smtp = new SmtpClient("smtp.example.com");
        // ...
    }
}
```

#### Interview-ready answer

For high-level notification policy, constructing SMTP details internally couples policy to transport and hides ownership. Inject a meaningful notification gateway, with a real adapter owning client/message resources and configuration. If this class is already the low-level SMTP adapter, concrete construction can be appropriate; the missing disposal still needs review. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### What it does

With System.Net.Mail imported, the shown method constructs a client and returns. The omitted code is not executable, so no email send or network connection is established by the visible snippet. No output is shown. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### What's wrong

Resource risk: the disposable client is not disposed in the visible code. Hard-coded configuration and hidden transport dependency impede isolated policy tests. SmtpClient is not recommended for new development, but that is not the same as a universal compile-time obsolete error. [SMTP client guidance](https://learn.microsoft.com/en-us/dotnet/api/system.net.mail.smtpclient?view=net-10.0)

#### Fix

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

// Application contract, independent of a vendor SDK.
public sealed record DeliveryRequest(Guid OperationId, string Destination, string Body);
public enum DeliveryStatus { Accepted, Rejected, Unknown }
public sealed record DeliveryResult(DeliveryStatus Status, string? Reference);
public interface INotificationGateway
{
    Task<DeliveryResult> SendAsync(DeliveryRequest request, CancellationToken ct);
}
public sealed class NotifyCustomer(INotificationGateway gateway)
{
    public Task<DeliveryResult> RunAsync(DeliveryRequest request, CancellationToken ct)
    {
        ArgumentNullException.ThrowIfNull(request);
        if (request.OperationId == Guid.Empty ||
            string.IsNullOrWhiteSpace(request.Destination))
            throw new ArgumentException("Invalid delivery request.", nameof(request));
        ct.ThrowIfCancellationRequested();
        return gateway.SendAsync(request, ct);
    }
}
```

#### How the fix works

Policy knows delivery intent/outcomes, not SMTP or SDK types. An infrastructure adapter translates vendor requests/errors and owns resources; a fake implements the same port for use-case tests. A static vendor API can be confined to that adapter without a global replacement hook. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Verification

Test the use case with a fake gateway and the real adapter against a safe test transport. Verify client/message disposal, configuration, cancellation, and outcome mapping. Do not claim the shown original sends an email. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Edge cases

Test invalid input, rejection, unknown completion, cancellation, and replay semantics. Do not log Body or credentials. Accepted must be defined precisely; provider acceptance is not necessarily final delivery. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Trade-offs

A meaningful adapter translates semantics and protects a volatile boundary. A wrapper mirroring every SDK method adds little isolation. Keep real integration tests for the adapter. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 21.6 **(S)**

#### Original code

```csharp
class ReportGenerator {
    public void GeneratePdf(Report r) { }
    public void GenerateExcel(Report r) { }
    public void Print(Report r) { }
    public void Schedule(Report r) { }
    public void Email(Report r) { }
}
```

#### Interview-ready answer

This class suggests independent rendering, printing, scheduling, and delivery responsibilities, but method count alone is not proof. Identify actors and clients, then split cohesive roles if they evolve independently. ISP cannot be conclusively diagnosed from a class without an interface/client contract. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### What it does

Assuming Report exists, every shown method is a legal no-op and returns normally. No report is generated, printed, scheduled, or emailed by the visible bodies. There is no output. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### What's wrong

If these are intended complete implementations, they fail their implied functional promises. If placeholders, behavior cannot be inferred. SRP is a likely review issue from independent actors; ISP/LSP require additional contract evidence. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Fix

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record Report(Guid Id, string Title);
public sealed record ExportedReport(ReadOnlyMemory<byte> Content, string MediaType);
public interface IPdfExporter
{
    Task<ExportedReport> ExportAsync(Report report, CancellationToken ct);
}
public interface IExcelExporter
{
    Task<ExportedReport> ExportAsync(Report report, CancellationToken ct);
}
public interface IReportPrinter
{
    Task PrintAsync(Report report, CancellationToken ct);
}
public interface IReportScheduler
{
    Task<Guid> ScheduleAsync(Report report, DateTimeOffset when, CancellationToken ct);
}
public interface IReportDelivery
{
    Task DeliverAsync(ExportedReport report, string destination, CancellationToken ct);
}
public sealed class PdfExportUseCase(IPdfExporter exporter)
{
    public Task<ExportedReport> RunAsync(Report report, CancellationToken ct) =>
        exporter.ExportAsync(report, ct);
}
```

#### How the fix works

The PDF use case depends only on export. Scheduling, printing, and delivery can evolve independently and implementations support only truthful roles. ExportedReport makes output/media type explicit; a real exporter validates input and owns rendering resources. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Verification

Test each real capability and a workflow composing them. Verify unsupported operations are not mandatory and public migration preserves old callers. Do not present empty methods as functioning implementations. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Test unsupported-format selection, cancellation, output ownership, destination validation, and scheduling time zones. ReadOnlyMemory is a read-only view, not a guarantee that no other alias can mutate its backing data. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Trade-offs

Split by client roles, not automatically one interface per method. A format-aware exporter can be simpler if PDF/Excel share one cohesive contract; use separate capabilities when their semantics differ. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 21.7 **(S)**

#### Original code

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

#### Interview-ready answer

Fourteen dependencies are a signal to inspect responsibilities, not a proven SOLID violation. Map usage by workflow/actor and extract independent use cases. Do not group the same dependencies into a bag or inject IServiceProvider merely to shorten the constructor. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### What it does

With all named types defined, the constructor is legal and does nothing. Parameters are not stored or used, so the visible class has no service behavior. A DI container still needs all required registrations to activate it. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### What's wrong

No inherent compilation defect with defined types. Potential SRP smell from unrelated capabilities, but no methods prove usage. Interface injection alone does not prove DIP. The empty constructor may simply be a sketch. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Fix

Independent C# design excerpt; real adapters/collaborators are not supplied.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record CustomerSummary(Guid Id, string Name);
public interface ICustomerQueries
{
    Task<CustomerSummary?> FindAsync(Guid id, CancellationToken ct);
}
public sealed class GetCustomerHandler(ICustomerQueries queries)
{
    public Task<CustomerSummary?> HandleAsync(Guid id, CancellationToken ct)
    {
        if (id == Guid.Empty) throw new ArgumentException("ID is required.", nameof(id));
        return queries.FindAsync(id, ct);
    }
}
```

#### How the fix works

This is one extracted query use case, not a bag hiding the original 14 services. Other workflows need their own cohesive handlers or a legitimate coordinator. The snippet does not prove every original dependency was unnecessary. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Verification

Inspect real methods and co-change history, preserve public outcome tests, and extract one cohesive workflow. Verify the new handler reduces irrelevant setup without omitting required behavior. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Map original dependency usage and retain all required behavior. Test missing customers, invalid IDs, cancellation, and migration of callers. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Trade-offs

Split independent workflows, but keep atomic invariants and genuine orchestration together. Constructor count is evidence to review, not a universal limit. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 21.8 **(S)**

#### Original code

```csharp
class Program {
    static void Main() {
        var service = new OrderService();
        var result = service.Process(order);
    }
}
// OrderService internally does: new SqlConnection(), new SmtpClient(), new PaymentClient()
```

#### Interview-ready answer

Constructing concrete services in Main is acceptable composition-root work. The issue is hidden construction of volatile details inside high-level OrderService. Inject policy-facing ports and assemble adapters at the root, manually or with DI. Do not label every new expression a DIP violation. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### What it does

As pasted, order and OrderService are undefined, so the snippet is incomplete. Assuming them, Main constructs a service, calls Process, and stores its result without printing. The comment describes hidden dependencies but is not executable code. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### What's wrong

Compilation/incompleteness: missing order and service definitions. Design risk: internal SQL/SMTP/payment construction if OrderService owns policy. Ownership, configuration, and failure semantics are hidden. Root construction itself is not the defect. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Fix

Independent C# design excerpt; real adapters/collaborators are not supplied.

```csharp
using System;

public sealed record Order(Guid Id);
public interface IOrderPolicy { string Evaluate(Order order); }
public sealed class AcceptOrderPolicy : IOrderPolicy
{
    public string Evaluate(Order order) =>
        order.Id == Guid.Empty ? "Rejected" : "Accepted";
}
public sealed class OrderService(IOrderPolicy policy)
{
    public string Process(Order order)
    {
        ArgumentNullException.ThrowIfNull(order);
        return policy.Evaluate(order);
    }
}
public static class Program
{
    public static void Main()
    {
        var order = new Order(Guid.NewGuid());
        var service = new OrderService(new AcceptOrderPolicy());
        Console.WriteLine(service.Process(order));
    }
}
```

#### How the fix works

Main is the composition root and may construct concrete implementations. OrderService receives its capability explicitly rather than constructing SQL/SMTP/payment clients internally. This standalone policy demonstration prints Accepted; it intentionally does not implement persistence or charging. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Verification

Compile a complete root and test policy with explicit fakes. Add integration tests for actual adapter lifetimes/transactions. The corrected standalone example demonstrates wiring, not a complete order/payment implementation. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

For real adapters, define disposal/lifetime ownership at the root or container. Do not confuse this illustrative acceptance policy with a complete order transaction. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

Manual injection can apply DIP without a DI container. A container is useful for larger graphs but does not itself guarantee sound dependency direction. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 21.9 **(S)**

#### Original code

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

#### Interview-ready answer

The explicit current-data promise makes this cache non-substitutable when stale values are possible, so LSP is violated. Separate authoritative reads from snapshots or implement a consistency protocol preserving the promise. A one-hour TTL does not make the cache current. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### What it does

The excerpt omits IUserRepository, User, _cache, and _inner definitions. With collaborators supplied, hits return cached data without calling the inner repository; misses fetch, cache for one hour, and return. There is no printed output. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### What's wrong

Behavioral defect: freshness promise can be weakened. Other risks depend on the collaborators: null caching, shared mutable objects, invalidation races, and key/tenant isolation. No claim of thread safety follows from TryGet. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Fix

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record UserView(int Id, string DisplayName);
public sealed record UserSnapshot(UserView? Value, DateTimeOffset CapturedAt);
public interface ICurrentUserReader
{
    // Define the authoritative consistency point in the implementation contract.
    Task<UserView?> GetAsync(int id, CancellationToken ct);
}
public interface IUserSnapshotReader
{
    // May be stale; callers receive freshness metadata.
    Task<UserSnapshot> GetSnapshotAsync(int id, CancellationToken ct);
}
public sealed class UserProfileService(ICurrentUserReader current)
{
    public Task<UserView?> GetCurrentAsync(int id, CancellationToken ct)
    {
        if (id <= 0) throw new ArgumentOutOfRangeException(nameof(id));
        return current.GetAsync(id, ct);
    }
}
```

#### How the fix works

Authoritative and snapshot capabilities are distinct. The strict service cannot accidentally accept a snapshot reader merely because both retrieve users. CapturedAt communicates age, but a snapshot adapter must document how it obtains that timestamp and any maximum-staleness guarantee. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Verification

Prime the cache, update through an independent writer, and assert the strict contract sees the update. Test deletion, read-your-writes, concurrent invalidation, and snapshot age semantics. Strict callers must remain on a truthful path. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Test external writes, deletion, read-your-writes, invalidation races, and clock skew. Read-only records can still contain mutable references in other designs; protect snapshot ownership. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

Explicit consistency contracts add surface area but prevent a transparent cache from weakening a promise. A cache is valid under the strict port only if it truly preserves its consistency guarantee. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 21.10 **(S)**

#### Original code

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

#### Interview-ready answer

The contract mixes immediate delivery, bulk delivery, scheduling lifecycle, retry administration, logging, and authentication. Split by real roles and make async completion awaitable with Task. A void member named SendAsync is legal but cannot be awaited; the name does not prove an async void implementation. [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience) [Async return contracts](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/async-return-types)

#### What it does

With imports/types supplied, this interface is legal and has no output. Implementers must supply all members. Calling SendAsync through this contract returns no completion handle. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### What's wrong

ISP risk: mandatory unrelated capabilities. Async contract defect: no observable completion/failure through a Task. Scheduling time-zone/partial-bulk/cancellation semantics are unclear. Authentication and logging usually belong in infrastructure/composition rather than sender clients. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Fix

Independent C# design excerpt; real adapters/collaborators are not supplied.

```csharp
using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;

public sealed record Notification(Guid Id, string Destination);
public interface INotificationSender
{
    Task SendAsync(Notification notification, CancellationToken ct);
}
public interface IBulkNotificationSender
{
    Task SendBulkAsync(IReadOnlyList<Notification> notifications, CancellationToken ct);
}
public interface INotificationScheduler
{
    Task<Guid> ScheduleAsync(Notification notification, DateTimeOffset when,
        CancellationToken ct);
    Task CancelAsync(Guid scheduleId, CancellationToken ct);
}
```

#### How the fix works

Task-returning SendAsync is awaitable and lets callers observe completion/failure. Scheduling/cancellation form a cohesive lifecycle separate from immediate sending. Authentication, logging, and technical retry are composed outside the sender capability unless the business contract requires them. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/) [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

#### Verification

Test immediate completion/errors, partial bulk outcomes, scheduling/cancellation races, and migration of callers to Task-returning APIs. A public return-type change is breaking; introduce a new capability/versioned contract rather than silently replacing it. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Edge cases

Define partial bulk outcomes, idempotency, schedule time zones, cancellation races, and ownership. A void method named SendAsync is legal but not awaitable; it is not necessarily implemented with async void. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/) [Async return contracts](https://learn.microsoft.com/en-us/dotnet/csharp/asynchronous-programming/async-return-types)

#### Trade-offs

Prefer async for I/O. Add a separate synchronous capability only when genuinely supported, not by blocking on async in request/UI paths. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 21.11 **(S)**

#### Original code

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

#### Interview-ready answer

Monthly independently changing provider behavior is evidence for a strategy/provider seam. Define shared payment outcomes and idempotency/cancellation semantics, select via a validated typed registry, and keep business routing separate. Do not replace data-only constants with classes merely because they appear in conditionals. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### What it does

Assuming Payment exists, the visible branch bodies are comments, so they do nothing. Unknown types also do nothing; null p would throw when accessing Type. No actual charging or output can be inferred from omitted code. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### What's wrong

Correctness gaps if this is complete: unknown types silently succeed and no outcomes are exposed. Maintainability/OCP pressure: repeated monthly edits. SRP/DIP depend on omitted provider code, so do not assert every principle is violated. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Fix

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;

public sealed record ChargeRequest(Guid OperationId, decimal Amount, string Currency);
public enum ChargeStatus { Accepted, Rejected, Unknown }
public sealed record ChargeResult(ChargeStatus Status, string? Reference);
public interface IPaymentGateway
{
    string Key { get; }
    Task<ChargeResult> ChargeAsync(ChargeRequest request, CancellationToken ct);
}
public sealed class GatewayRegistry
{
    private readonly Dictionary<string, IPaymentGateway> gateways =
        new(StringComparer.OrdinalIgnoreCase);
    public GatewayRegistry(IEnumerable<IPaymentGateway> implementations)
    {
        foreach (var gateway in implementations)
        {
            if (string.IsNullOrWhiteSpace(gateway.Key) ||
                !gateways.TryAdd(gateway.Key, gateway))
                throw new InvalidOperationException("Invalid or duplicate gateway key.");
        }
    }
    public IPaymentGateway Get(string key) =>
        gateways.TryGetValue(key, out var gateway) ? gateway :
        throw new ArgumentException("Unknown gateway.", nameof(key));
}

public sealed class PaymentProcessor(GatewayRegistry gateways)
{
    public Task<ChargeResult> ProcessAsync(string providerKey,
        ChargeRequest request, CancellationToken ct)
    {
        ArgumentNullException.ThrowIfNull(request);
        if (request.OperationId == Guid.Empty || request.Amount <= 0 ||
            string.IsNullOrWhiteSpace(request.Currency))
            throw new ArgumentException("Invalid charge request.", nameof(request));
        ct.ThrowIfCancellationRequested();
        return gateways.Get(providerKey).ChargeAsync(request, ct);
    }
}
```

#### How the fix works

PaymentProcessor validates the shared request and delegates through the selected gateway, replacing the growing provider conditional. The registry selects a registered capability without exposing IServiceProvider to business code. New adapters implement the same charge contract; the caller does not grow provider branches. Accepted means the documented provider outcome, not necessarily settlement. The adapter must validate requests, map failures, and use OperationId for provider-supported idempotency. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Verification

Run shared provider contract tests, unknown/null type tests, and checkout regression tests. Verify one operation key per logical charge, truthful rejection/unknown outcomes, and safe rollout without dual-charging. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases

Test unknown/duplicate keys, key casing, invalid amounts/currencies, provider rejection, and ambiguous completion. The registry borrows implementations; it does not dispose them. Its lifetime must not outlive scoped gateways. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

A registry is useful for real independent provider variation. A fixed data-only rule may be clearer as a switch or table. Business routing policy is separate from implementation lookup. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### Quick Revision

#### 30-second answer

Separate definite compilation defects from legal-but-misleading behavior and design smells. Preserve the original snippet, state missing collaborators, and fix the root cause. Verify failure paths, ownership, and compatibility rather than assuming every snippet violates every principle.

#### Common interview traps

- The shipping method has a missing-return path, distinct from its design choice.
- Empty bodies and comments do not perform the described operation.
- Many constructor interfaces prove neither good DIP nor bad SRP.
- Concrete construction at a composition root is expected.

---

## 22. Real-World Scenario Scripts

### 🔵 **S1. The God Object**

An `OrderProcessor` validates, calculates discounts, saves to the database, charges a card, writes audit logs, and sends email. It's 2,000 lines and every change breaks something.

#### Interview-ready answer

Identify order invariants, commercial pricing, persistence, payment integration, audit policy, and communications. Likely actors include product/finance, data/platform teams, payment operations, compliance, and customer communications. The list of verbs alone is not proof; determine which policies change independently. Keep one checkout coordinator, extract cohesive policies and adapters, and define durable outcomes. Database writes and card charges are not automatically one transaction; use idempotency and persisted workflow state. Email delivery should not silently turn a committed purchase into an apparent failure. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

#### Code example

C# 12 syntax. IOrderCommitter is an application port whose transaction/idempotency behavior must be implemented and integration-tested. No database/provider implementation is supplied.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record PlaceOrder(Guid OrderId, decimal Subtotal);
public sealed record AcceptedOrder(Guid OrderId, decimal Total);
public sealed record PaymentRequested(Guid OrderId, decimal Amount);

public interface IOrderCommitter
{
    // Atomically persist order, audit fact, and outbox event.
    // Deduplicate OrderId and reject a conflicting repeated payload.
    Task<AcceptedOrder> CommitAsync(
        AcceptedOrder order, PaymentRequested payment, CancellationToken ct);
}

public interface IDiscountPolicy
{
    decimal CalculateDiscount(decimal subtotal);
}

public sealed class PlaceOrderHandler(
    IOrderCommitter committer, IDiscountPolicy discounts)
{
    public Task<AcceptedOrder> HandleAsync(PlaceOrder request, CancellationToken ct)
    {
        ArgumentNullException.ThrowIfNull(request);
        if (request.OrderId == Guid.Empty || request.Subtotal < 0)
            throw new ArgumentException("Invalid order.", nameof(request));
        ct.ThrowIfCancellationRequested();
        decimal discount = discounts.CalculateDiscount(request.Subtotal);
        if (discount < 0 || discount > request.Subtotal)
            throw new InvalidOperationException("Discount violates pricing contract.");
        decimal total = decimal.Round(request.Subtotal - discount, 2,
            MidpointRounding.ToEven);
        var order = new AcceptedOrder(request.OrderId, total);
        return committer.CommitAsync(order,
            new PaymentRequested(order.OrderId, order.Total), ct);
    }
}
```

##### How this code relates to the answer

The discount is calculated, checked against the pricing contract, and explicitly subtracted before commitment. The handler owns acceptance sequencing, not SQL or email transport. The committer contract requires one local atomic write including the outbox/audit fact. A separate worker charges with a durable operation key and advances order state; this example does not claim the card is charged when acceptance returns. Real pricing, currency, and payment rejection policy must be added in their owning boundaries. [Transactional outbox](https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-out-box-cosmos)

#### Follow-up questions and answers

##### 🟣 Which responsibilities and change actors are present?

Identify order invariants, commercial pricing, persistence, payment integration, audit policy, and communications. Likely actors include product/finance, data/platform teams, payment operations, compliance, and customer communications. The list of verbs alone is not proof; determine which policies change independently. Keep one checkout coordinator, extract cohesive policies and adapters, and define durable outcomes. Database writes and card charges are not automatically one transaction; use idempotency and persisted workflow state. Email delivery should not silently turn a committed purchase into an apparent failure. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

##### 🟣 How would you refactor it?

Characterize current outcomes first, then extract pure pricing/validation, persistence, payment, and notification seams in small steps. Keep the original entry point as an adapter. Introduce durable outbox/workflow handling for post-commit effects and test partial failure. [Transactional outbox](https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-out-box-cosmos)

##### 🟣 What tests do you need first?

Capture externally visible outputs, persisted state, error mapping, side effects, and ordering where it is contractual. Add fixtures for important edge cases and known defects. Use integration tests for database/provider behavior, not only mocks of the old implementation. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

##### 🟣 How do you sequence the change without stopping delivery?

Keep the old facade stable, integrate small extractions into normal feature work, and use a bounded old/new implementation switch for larger replacement. Limit concurrent structural changes in the same area and remove temporary paths after rollout. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

##### 🟣 What would you keep together?

Keep invariants that must be evaluated atomically with their owning aggregate, and keep checkout sequencing in one application handler. Do not distribute one business transaction across unrelated services merely to reduce method count. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

#### Edge cases and failure boundaries

Test conflicting duplicate IDs, cancellation/commit races, atomic outbox persistence, payment rejection/unknown outcome, and worker replay. An outbox requires a relay and idempotent consumers; it does not create universal exactly-once delivery. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/) [Transactional outbox](https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-out-box-cosmos)

#### Trade-offs

A durable workflow adds state/recovery complexity but avoids treating unrelated external effects as one local transaction. For a purely local write, do not add distributed machinery unnecessarily. [SRP and change actors](https://blog.cleancoder.com/uncle-bob/2014/05/08/SingleReponsibilityPrinciple.html)

#### Evidence and test/verification plan

Map recent change actors and defects. Test validation, pricing, persisted status, charge keys/count, audit/outbox records, and post-commit email failure. Extract one cohesive seam per release; measure change fan-out and regressions, not line count. [Transactional outbox](https://learn.microsoft.com/en-us/azure/architecture/databases/guide/transactional-out-box-cosmos)

---

### 🔵 **S2. The Growing Switch**

A payment service contains a growing `switch` over provider names. New providers arrive monthly. Every addition risks breaking existing code.

#### Interview-ready answer

The repeated monthly variation is evidence for a provider seam. Define a charge contract with amount/currency, idempotency key, typed outcomes, and cancellation semantics. Implement one adapter per provider and select it through a validated registry at the application boundary. Do not simply move the same switch into every adapter. Keep business selection policy explicit, translate SDK failures once, and retain contract tests for all providers plus checkout regression tests. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;
using System.Collections.Generic;
using System.Threading;
using System.Threading.Tasks;

public sealed record ChargeRequest(Guid OperationId, decimal Amount, string Currency);
public enum ChargeStatus { Accepted, Rejected, Unknown }
public sealed record ChargeResult(ChargeStatus Status, string? Reference);
public interface IPaymentGateway
{
    string Key { get; }
    Task<ChargeResult> ChargeAsync(ChargeRequest request, CancellationToken ct);
}
public sealed class GatewayRegistry
{
    private readonly Dictionary<string, IPaymentGateway> gateways =
        new(StringComparer.OrdinalIgnoreCase);
    public GatewayRegistry(IEnumerable<IPaymentGateway> implementations)
    {
        foreach (var gateway in implementations)
        {
            if (string.IsNullOrWhiteSpace(gateway.Key) ||
                !gateways.TryAdd(gateway.Key, gateway))
                throw new InvalidOperationException("Invalid or duplicate gateway key.");
        }
    }
    public IPaymentGateway Get(string key) =>
        gateways.TryGetValue(key, out var gateway) ? gateway :
        throw new ArgumentException("Unknown gateway.", nameof(key));
}

public sealed class PaymentProcessor(GatewayRegistry gateways)
{
    public Task<ChargeResult> ProcessAsync(string providerKey,
        ChargeRequest request, CancellationToken ct)
    {
        ArgumentNullException.ThrowIfNull(request);
        if (request.OperationId == Guid.Empty || request.Amount <= 0 ||
            string.IsNullOrWhiteSpace(request.Currency))
            throw new ArgumentException("Invalid charge request.", nameof(request));
        ct.ThrowIfCancellationRequested();
        return gateways.Get(providerKey).ChargeAsync(request, ct);
    }
}
```

##### How this code relates to the answer

PaymentProcessor validates the shared request and delegates through the selected gateway, replacing the growing provider conditional. The registry selects a registered capability without exposing IServiceProvider to business code. New adapters implement the same charge contract; the caller does not grow provider branches. Accepted means the documented provider outcome, not necessarily settlement. The adapter must validate requests, map failures, and use OperationId for provider-supported idempotency. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 How would you redesign it?

Extract IPaymentGateway and provider adapters, then replace the switch with a resolver whose registered keys are validated. Retain the old entry point during migration and compare outcomes for each existing provider. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 Where would provider selection belong?

Business routing decisions belong in application/domain policy; implementation lookup belongs in composition or a narrow resolver. Infrastructure can register adapters but should not silently choose commercial routing rules. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 What about existing tests?

Keep tests that describe business outcomes and convert provider-specific expectations into adapter/contract tests. Add unknown-provider, duplicate-registration, idempotency, and failure-mapping tests. Remove tests that only assert obsolete internal branching. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 What signals tell you to change now vs later?

Monthly additions, repeated branching, independent dependencies, and regression history justify a seam now. A single stable switch with trivial cases would not. Compare change fan-out and risk rather than treating switch syntax as a violation. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases and failure boundaries

Test unknown/duplicate keys, key casing, invalid amounts/currencies, provider rejection, and ambiguous completion. The registry borrows implementations; it does not dispose them. Its lifetime must not outlive scoped gateways. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

A registry is useful for real independent provider variation. A fixed data-only rule may be clearer as a switch or table. Business routing policy is separate from implementation lookup. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Evidence and test/verification plan

Inventory all provider branches and failure mappings. Migrate one provider behind the old facade, run shared contract tests, and validate unknown/duplicate keys. Never compare old/new implementations by charging twice. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 **S3. The Stable Switch**

A stable tax calculation has three fixed categories represented by a `switch` expression. A teammate wants to replace it with polymorphism.

#### Interview-ready answer

I would keep a clear, tested switch unless there is evidence of independent behavior or frequent category extension. The set is stable and small, so extra strategies may add navigation without reducing change cost. Make the unknown-category behavior explicit, use decimal for the illustrative calculation, and test rounding and boundary rules. A real tax policy also needs jurisdiction/version and effective-date semantics, not just a type hierarchy. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;

public enum TaxCategory { Standard, Reduced, Exempt }
public static class TaxCalculator
{
    public static decimal Calculate(decimal taxableAmount, TaxCategory category)
    {
        if (taxableAmount < 0)
            throw new ArgumentOutOfRangeException(nameof(taxableAmount));
        decimal rate = category switch
        {
            TaxCategory.Standard => 0.10m,
            TaxCategory.Reduced => 0.05m,
            TaxCategory.Exempt => 0m,
            _ => throw new ArgumentOutOfRangeException(nameof(category))
        };
        return decimal.Round(taxableAmount * rate, 2,
            MidpointRounding.ToEven);
    }
}
```

##### How this code relates to the answer

All fixed cases remain visible in one authoritative calculator. Calculate(100m, Standard) returns 10m in this illustrative rule. Unknown enum values fail explicitly. Rates and rounding are invented solely for the coding example and are not real tax guidance. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 Would you?

Not by default. Keep the switch if it is the single authoritative rule and the cases are simple. Replace it when cases gain separate dependencies or repeated switches spread across the system. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 Justify the trade-off.

A switch keeps all fixed cases visible and easy to review; polymorphism localizes independent case behavior but adds contracts, selection, and registration. For three constants, the latter cost often exceeds the benefit. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 What signals tell you it's worth the abstraction?

Frequent additions, independent owners, per-case dependencies, duplicated branching, or plugins supplied outside the core release are useful signals. A hypothetical future category alone is weak evidence. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases and failure boundaries

Test each category, zero/negative input, unknown enum values, decimal overflow, and midpoint rounding. A real policy needs currency, jurisdiction, effective date, and approved rounding rules. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

Keep this simple while cases are fixed and data-only. Extract strategies when categories gain independent behavior/dependencies or external extension requirements. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Evidence and test/verification plan

Test every category, unknown enum values, zero/negative inputs, and rounding boundaries. Review change history and compare the next realistic requirement in both designs. Tax rates in examples are illustrative, not jurisdiction guidance. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 **S4. The Penguin Problem**

`Penguin` derives from `Bird` but `Fly()` throws `NotSupportedException`. Callers are surprised.

#### Interview-ready answer

The hierarchy assumes all birds support flight, but the subtype cannot honor that capability. Move common bird state/behavior to Bird and flight to IFlyer; represent swimming separately. Clients needing flight should depend on IFlyer, not Bird. For a public API, add capability-based overloads/adapters, migrate clients, and deprecate the old flight assumption under a compatibility policy. Do not silently replace throwing with a no-op, which still breaks meaningful flight behavior. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;

public abstract class Bird { }
public interface IFlyer { string Fly(); }
public interface ISwimmer { string Swim(); }
public sealed class Penguin : Bird, ISwimmer
{
    public string Swim() => "Penguin swimming";
}
public sealed class Sparrow : Bird, IFlyer
{
    public string Fly() => "Sparrow flying";
}
public sealed class Duck : Bird, IFlyer, ISwimmer
{
    public string Fly() => "Duck flying";
    public string Swim() => "Duck swimming";
}
public static class FlightWorkflow
{
    public static string Launch(IFlyer flyer)
    {
        ArgumentNullException.ThrowIfNull(flyer);
        return flyer.Fly();
    }
}
```

##### How this code relates to the answer

FlightWorkflow accepts only a truthful flight capability. Penguin cannot be passed to Launch, while Duck and Sparrow can. Returned strings make the demonstration observable; they are not a physical flight model. Common taxonomy no longer forces unsupported behavior. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What's the design flaw?

The subtype cannot fulfill a mandatory base capability, violating behavioral substitution. The problem is the base flight promise, not merely that the penguin behaves differently. A no-op flight implementation would still be misleading. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

##### 🟣 How would you remodel the types?

Keep Bird for shared bird concepts and introduce IFlyer and ISwimmer. Penguin implements swimming, not flight. Prefer composition for behaviors that vary independently of taxonomy. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

##### 🟣 How would you evolve this without breaking callers?

Introduce new capability APIs while retaining the old facade, publish migration guidance, and identify callers assuming every Bird flies. Removing or changing the old member may require a major release; adapters cannot truthfully make a penguin fly. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Edge cases and failure boundaries

Test each capability and null input. For public migration, retain/deprecate the old API deliberately; changing Bird.Fly is not automatically binary-compatible. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Trade-offs

Capability composition avoids an inheritance tree for every behavior combination. Do not create interfaces for every property; use them for meaningful client roles. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Evidence and test/verification plan

Run capability contract tests and compile representative old callers. Ensure non-flyers cannot enter new flight workflows. Public removal of the old promise needs deliberate versioning; an adapter cannot make an unsupported capability truthful. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

---

### 🔵 **S5. The Stale Cache Repository**

A repository subtype adds caching and may return stale data while the base contract implies current data.

#### Interview-ready answer

It is not substitutable under that freshness promise. Caching is a mechanism, but freshness is observable behavior. Either preserve the original guarantee with an appropriate consistency protocol or expose a separate snapshot/eventually-consistent query contract. Define maximum age, read-your-writes, invalidation, and source-of-truth semantics. TTL alone does not guarantee current data. Critical decisions should use the authoritative contract rather than silently accepting a cached approximation. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record UserView(int Id, string DisplayName);
public sealed record UserSnapshot(UserView? Value, DateTimeOffset CapturedAt);
public interface ICurrentUserReader
{
    // Define the authoritative consistency point in the implementation contract.
    Task<UserView?> GetAsync(int id, CancellationToken ct);
}
public interface IUserSnapshotReader
{
    // May be stale; callers receive freshness metadata.
    Task<UserSnapshot> GetSnapshotAsync(int id, CancellationToken ct);
}
public sealed class UserProfileService(ICurrentUserReader current)
{
    public Task<UserView?> GetCurrentAsync(int id, CancellationToken ct)
    {
        if (id <= 0) throw new ArgumentOutOfRangeException(nameof(id));
        return current.GetAsync(id, ct);
    }
}
```

##### How this code relates to the answer

Authoritative and snapshot capabilities are distinct. The strict service cannot accidentally accept a snapshot reader merely because both retrieve users. CapturedAt communicates age, but a snapshot adapter must document how it obtains that timestamp and any maximum-staleness guarantee. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 Is it substitutable?

No, if the base really promises current data and the cache can violate it. If the base permits bounded staleness, test that bound. Also define current relative to which transaction or consistency point; the word alone is underspecified. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

##### 🟣 How should the contract change?

Separate authoritative reads from snapshots, or include an explicit consistency option and freshness metadata. Keep a strict implementation for clients requiring it. Do not weaken a published contract in place without treating it as a behavioral breaking change. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

##### 🟣 How would you test for it?

Prime the cache, update through an independent writer, and read through the base contract. Use controlled time and test read-your-writes, invalidation races, deletion, and concurrent updates. A TTL test alone does not prove current-data semantics. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

##### 🟣 What if callers can't handle staleness?

Keep them on the authoritative path. If caching is required, use a proven consistency protocol preserving their guarantee; otherwise do not substitute the cached implementation. Critical authorization/payment decisions must not silently accept stale snapshots. [Authorization and cache ordering](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/output?view=aspnetcore-10.0)

#### Edge cases and failure boundaries

Test external writes, deletion, read-your-writes, invalidation races, and clock skew. Read-only records can still contain mutable references in other designs; protect snapshot ownership. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Trade-offs

Explicit consistency contracts add surface area but prevent a transparent cache from weakening a promise. A cache is valid under the strict port only if it truly preserves its consistency guarantee. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

#### Evidence and test/verification plan

Identify callers relying on freshness, define the exact consistency point, and run the same suite against all implementations. Test external writes, not only writes routed through the cache decorator. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

---

### 🔵 **S6. The Bloated Report Interface**

`IReportService` requires PDF export, Excel export, printing, scheduling, and email delivery. Most implementations support only two operations. Consumers mock the whole interface.

#### Interview-ready answer

Split rendering/export from printing, scheduling, and delivery. Define contracts based on consumer roles, such as IReportExporter, IReportPrinter, and IReportScheduler, with format-specific contracts only when their semantics differ. Compose them in an application workflow. Keep unsupported capabilities out of mandatory interfaces. Public migration needs adapters, a support window, and tests for old implementations; adding default throwing methods does not make an invalid capability contract good. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record Report(Guid Id, string Title);
public sealed record ExportedReport(ReadOnlyMemory<byte> Content, string MediaType);
public interface IPdfExporter
{
    Task<ExportedReport> ExportAsync(Report report, CancellationToken ct);
}
public interface IExcelExporter
{
    Task<ExportedReport> ExportAsync(Report report, CancellationToken ct);
}
public interface IReportPrinter
{
    Task PrintAsync(Report report, CancellationToken ct);
}
public interface IReportScheduler
{
    Task<Guid> ScheduleAsync(Report report, DateTimeOffset when, CancellationToken ct);
}
public interface IReportDelivery
{
    Task DeliverAsync(ExportedReport report, string destination, CancellationToken ct);
}
public sealed class PdfExportUseCase(IPdfExporter exporter)
{
    public Task<ExportedReport> RunAsync(Report report, CancellationToken ct) =>
        exporter.ExportAsync(report, ct);
}
```

##### How this code relates to the answer

The PDF use case depends only on export. Scheduling, printing, and delivery can evolve independently and implementations support only truthful roles. ExportedReport makes output/media type explicit; a real exporter validates input and owns rendering resources. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 How would you redesign the interfaces?

Create cohesive exporter, printer, scheduler, and sender ports. If PDF and Excel have distinct output contracts, use separate format capabilities; otherwise one exporter with supported-format discovery may be simpler. Do not force every renderer to send email. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 How would you migrate existing implementations?

Have capable implementations implement the new contracts, retain a legacy facade that delegates supported operations, and migrate consumers by role. Keep compatibility tests and remove the facade only under the release policy. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

##### 🟣 What if it's a public interface?

Do not replace it in place without compatibility analysis. Introduce new capability interfaces or a versioned contract, publish adapters and migration guidance, and preserve supported old binaries. Default methods help only with a truthful common fallback. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Edge cases and failure boundaries

Test unsupported-format selection, cancellation, output ownership, destination validation, and scheduling time zones. ReadOnlyMemory is a read-only view, not a guarantee that no other alias can mutate its backing data. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Trade-offs

Split by client roles, not automatically one interface per method. A format-aware exporter can be simpler if PDF/Excel share one cohesive contract; use separate capabilities when their semantics differ. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Evidence and test/verification plan

Build a client/member usage matrix and inventory unsupported operations. Test each capability and the legacy facade. Verify old binaries and external implementers before changing a published interface. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 **S7. The Direct-Dependency Controller**

A controller directly creates `SqlConnection`, `SmtpClient`, and a payment SDK client. Tests can't run without a database and an SMTP server.

#### Interview-ready answer

Move the use case into an application handler and inject narrow policy-facing ports. Infrastructure adapters own connections, transport clients, and SDK mapping. The controller should translate HTTP input/outcomes, not orchestrate low-level resource construction. Avoid wrappers that expose the entire SDK unchanged. Choose operations the use case needs, define failure/idempotency semantics, and test the adapter against the real provider separately. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

// Application contract, independent of a vendor SDK.
public sealed record DeliveryRequest(Guid OperationId, string Destination, string Body);
public enum DeliveryStatus { Accepted, Rejected, Unknown }
public sealed record DeliveryResult(DeliveryStatus Status, string? Reference);
public interface INotificationGateway
{
    Task<DeliveryResult> SendAsync(DeliveryRequest request, CancellationToken ct);
}
public sealed class NotifyCustomer(INotificationGateway gateway)
{
    public Task<DeliveryResult> RunAsync(DeliveryRequest request, CancellationToken ct)
    {
        ArgumentNullException.ThrowIfNull(request);
        if (request.OperationId == Guid.Empty ||
            string.IsNullOrWhiteSpace(request.Destination))
            throw new ArgumentException("Invalid delivery request.", nameof(request));
        ct.ThrowIfCancellationRequested();
        return gateway.SendAsync(request, ct);
    }
}
```

##### How this code relates to the answer

Policy knows delivery intent/outcomes, not SMTP or SDK types. An infrastructure adapter translates vendor requests/errors and owns resources; a fake implements the same port for use-case tests. A static vendor API can be confined to that adapter without a global replacement hook. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 How would you invert these dependencies?

Introduce order persistence, notification, and payment capabilities in application terms; implement them in infrastructure and compose them at startup. Keep resource ownership inside adapters or factories with explicit disposal contracts. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 Without creating meaningless wrappers?

Do not mirror every SqlConnection or SDK method. Expose operations such as SaveOrderAsync or ChargeAsync with domain-oriented input and typed outcomes. If a concrete framework abstraction already fits the boundary, reuse it instead of adding a pass-through interface. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 What if the SDK has a static API?

Isolate static calls in one adapter implementing the policy port. Tests use a fake port; adapter integration tests exercise the static SDK. Avoid a global mutable hook or service locator to swap the static dependency. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 How would you test without the SDK?

Inject a fake policy-facing port with controlled success, rejection, and unknown outcomes. Assert use-case state and contractual effects without the SDK. Keep separate adapter integration/sandbox tests for actual mapping and provider behavior. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Edge cases and failure boundaries

Test invalid input, rejection, unknown completion, cancellation, and replay semantics. Do not log Body or credentials. Accepted must be defined precisely; provider acceptance is not necessarily final delivery. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Trade-offs

A meaningful adapter translates semantics and protects a volatile boundary. A wrapper mirroring every SDK method adds little isolation. Keep real integration tests for the adapter. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Evidence and test/verification plan

Test HTTP mapping separately from use-case behavior, then verify adapter ownership and failure translation. Keep credentials out of tests/logs. SmtpClient is not recommended for new development; choose a supported transport behind the same policy port. [SMTP client guidance](https://learn.microsoft.com/en-us/dotnet/api/system.net.mail.smtpclient?view=net-10.0)

---

### 🔵 **S8. The 14-Dependency Service**

A service has 14 constructor dependencies. Every change touches the constructor.

#### Interview-ready answer

The count is a review signal, not a proof of violation. Map dependencies to use cases, change actors, and invariants. If separate groups serve independent workflows, extract handlers/policies. If one legitimate coordinator needs them, consider whether some cohesive capabilities can own sub-workflows. Do not hide the same dependencies in a ServiceDependencies bag. That reduces visible parameter count without reducing coupling or responsibility. Cross-cutting concerns may move to decorators where semantics permit. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Code example

Independent C# design excerpt; real adapters/collaborators are not supplied.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record CustomerSummary(Guid Id, string Name);
public interface ICustomerQueries
{
    Task<CustomerSummary?> FindAsync(Guid id, CancellationToken ct);
}
public sealed class GetCustomerHandler(ICustomerQueries queries)
{
    public Task<CustomerSummary?> HandleAsync(Guid id, CancellationToken ct)
    {
        if (id == Guid.Empty) throw new ArgumentException("ID is required.", nameof(id));
        return queries.FindAsync(id, ct);
    }
}
```

##### How this code relates to the answer

This is one extracted query use case, not a bag hiding the original 14 services. Other workflows need their own cohesive handlers or a legitimate coordinator. The snippet does not prove every original dependency was unnecessary. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 Would parameter grouping solve the problem?

Only if the group represents a real cohesive capability or immutable request value. A dependency bag or injected service provider merely hides the problem and makes tests less explicit. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 Or does the class need different responsibility boundaries?

Often yes, if dependencies cluster around unrelated workflows. Extract cohesive handlers or policies, keeping one coordinator only for the genuine end-to-end use case. Do not split atomic invariants arbitrarily. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 How would you decide?

Inspect dependency usage per method, co-change history, business ownership, and test setup. Compare a realistic next change before/after extraction. Keep the simplest design that localizes it without creating more coordination. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 How would you handle the tests?

Preserve public outcome tests, keep pure collaborators real, and use focused fakes at external seams. Add tests for extracted policies and the coordinator's failure/ordering contract. Do not simply hide 14 mocks in a fixture. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Edge cases and failure boundaries

Map original dependency usage and retain all required behavior. Test missing customers, invalid IDs, cancellation, and migration of callers. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Trade-offs

Split independent workflows, but keep atomic invariants and genuine orchestration together. Constructor count is evidence to review, not a universal limit. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Evidence and test/verification plan

Create a dependency-to-workflow matrix and extract one genuine cluster. Verify unchanged outcomes and reduced irrelevant setup. Constructor length is a review signal, not the success metric. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

---

### 🔵 **S9. The Interface for Everything**

A team adds an interface for every class, including immutable value objects and DTOs. There are 500 interfaces with one implementation each.

#### Interview-ready answer

Keep interfaces that protect policy from volatile mechanisms or represent genuine capabilities. Remove redundant data-shape interfaces and pass-through contracts where concrete immutable types are clearer. Do this incrementally and distinguish internal cleanup from public API removal. Measure navigation, duplicate declarations, mock setup, and actual variation. Do not remove useful seams solely because they have one implementation; conversely, do not keep meaningless seams solely because tests mock them. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;

public sealed record CustomerDto(Guid Id, string DisplayName);
public readonly record struct Sample(double Value);
public sealed class Order
{
    public Guid Id { get; }
    public decimal Total { get; private set; }
    public Order(Guid id, decimal total)
    {
        if (id == Guid.Empty || total < 0)
            throw new ArgumentException("Invalid order.");
        Id = id; Total = total;
    }
    public void ReviseTotal(decimal total)
    {
        if (total < 0) throw new ArgumentOutOfRangeException(nameof(total));
        Total = total;
    }
}
```

##### How this code relates to the answer

CustomerDto is a concrete value-oriented data shape, Sample is a small copied value, and Order has identity plus controlled mutation. None needs a mirrored interface merely to satisfy SOLID. Choose equality deliberately; record members containing arrays/lists do not automatically gain deep value equality. [Record equality and copying](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record)

#### Follow-up questions and answers

##### 🟣 Which abstractions would you keep?

Keep ports for payments, persistence boundaries where appropriate, clocks, external notifications, and independently varying policies. Keep public extension contracts that have real consumers and documented semantics. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 Which would you remove?

Candidates include IOrderDto, IMoney, and internal interfaces that mirror trivial immutable data or pure helpers with no useful substitution contract. Preserve equality and validation semantics when replacing them with concrete types. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 What's the cost of the current approach?

Duplicate maintenance, navigation, brittle mocks, broader registration, and compatibility obligations. Runtime dispatch may add cost in hot paths, but do not assume it is significant without profiling. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules) [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

##### 🟣 How would you introduce the change?

Inventory usage, start with internal low-risk redundant interfaces, and update callers/tests in small commits. Retain public adapters during migration. Publish examples showing that stable concrete values are intentional, not a failure to apply DIP. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases and failure boundaries

Test default struct state, record shallow copying, entity invariant updates, and equality/hash behavior. Structs can live inside heap objects/arrays and can box; they are not always stack allocations. [Record equality and copying](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record)

#### Trade-offs

Concrete values reduce duplicate surfaces. Use capability interfaces for behavior/variation, not as a blanket replacement for DTOs or immutable values. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Evidence and test/verification plan

Compare workflow navigation and change fan-out before/after a small cleanup. Ensure removed seams were not real external capabilities or public compatibility obligations. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

---

### 🔵 **S10. The Captive `DbContext`**

A singleton service receives a scoped `DbContext` through constructor injection. Data is stale across requests.

#### Interview-ready answer

The singleton captures a unit-of-work object for process lifetime, which is incompatible with DbContext's intended short lifetime and lack of concurrent-use support. Validation may fail; without it, tracking and request state can leak across operations. Make the consumer scoped for request work, or create a fresh context/scope per operation through an owned factory. Never use one context concurrently or return deferred queries after its scope ends. [DbContext lifetime](https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/)

#### Code example

C# 12. Requires Microsoft.Extensions.Hosting, DependencyInjection, and Logging. Excerpt: register a real scoped IBatchHandler and the hosted worker in the host; its business implementation is not supplied.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;
using Microsoft.Extensions.Logging;

public interface IBatchHandler
{
    Task RunAsync(CancellationToken ct);
}
public sealed class BatchWorker(
    IServiceScopeFactory scopes, ILogger<BatchWorker> logger) : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (!stoppingToken.IsCancellationRequested)
        {
            try
            {
                await using var scope = scopes.CreateAsyncScope();
                var handler = scope.ServiceProvider.GetRequiredService<IBatchHandler>();
                await handler.RunAsync(stoppingToken);
            }
            catch (OperationCanceledException) when (stoppingToken.IsCancellationRequested)
            {
                break;
            }
            catch (Exception ex)
            {
                logger.LogError(ex, "Batch failed; durable recovery policy applies.");
            }
            try { await Task.Delay(TimeSpan.FromSeconds(5), stoppingToken); }
            catch (OperationCanceledException) when (stoppingToken.IsCancellationRequested)
            { break; }
        }
    }
}
```

##### How this code relates to the answer

Each batch owns an async scope, and all handler work is awaited before disposal. Container access is confined to the hosting boundary. Register IBatchHandler scoped and BatchWorker with AddHostedService; the actual handler must implement durable replay/checkpoint behavior. Logging a failure is not a complete recovery policy. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What failure modes can occur?

Startup validation failure, stale tracked entities, memory retention, concurrent-operation errors, and use after disposal if a short-lived scope supplied the instance. A long-lived context does not necessarily hold a connection open continuously, so diagnose connection symptoms separately. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 How would you correct the lifetime design?

Use a scoped service with AddDbContext for request units of work. A true singleton coordinator should inject IServiceScopeFactory or IDbContextFactory and create/dispose a fresh unit of work per operation, awaiting all work before disposal. [DbContext lifetime](https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/)

##### 🟣 How would you detect it at startup?

Enable ValidateScopes and ValidateOnBuild, build the real host graph in tests, and exercise factory/open-generic registrations. Validation is not a complete lifetime proof, especially for dynamic factories and hidden references. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 What's the correct pattern?

A request-scoped handler receives the scoped context. A singleton coordinator receives IServiceScopeFactory or IDbContextFactory and creates/disposes one unit of work per operation. Factory-created contexts are caller-owned; never share one context across concurrent work. [DbContext lifetime](https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/)

#### Edge cases and failure boundaries

Test shutdown mid-batch, handler failure, disposal, and concurrent batches with separate scopes. Avoid retaining the handler or deferred queries after disposal. Long work needs bounded units/checkpoints where feasible. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Trade-offs

A singleton coordinator with per-unit scopes preserves ownership. Do not keep one DbContext for process lifetime or change it to singleton to avoid scope creation. [DbContext lifetime](https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/)

#### Evidence and test/verification plan

Correlate safe context/scope IDs and tracking state, then test concurrent requests and disposal. Distinguish captive state from cache TTL or replica lag before claiming the root cause. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

---

### 🔵 **S11. The Scoped Repository in a Background Service**

A `BackgroundService` directly injects a scoped repository. It works in tests but misbehaves in production.

#### Interview-ready answer

Hosted services are registered as singletons and do not automatically receive a request scope. Inject a scope factory, create an async scope per unit of work, resolve the scoped handler inside it, await completion, and dispose it. Keep the singleton as a coordinator. For long work, define bounded batches/checkpoints and avoid retaining a DbContext for the entire process. In .NET 10 the entire ExecuteAsync body runs as background work; use explicit readiness/startup coordination if needed. [BackgroundService in .NET 10](https://learn.microsoft.com/en-us/dotnet/core/compatibility/extensions/10.0/backgroundservice-executeasync-task) [DbContext lifetime](https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/)

#### Code example

The explained example under [🔵 S10. The Captive DbContext](#-s10-the-captive-dbcontext) applies here. Each batch owns an async scope, and all handler work is awaited before disposal. Container access is confined to the hosting boundary. Register IBatchHandler scoped and BatchWorker with AddHostedService; the actual handler must implement durable replay/checkpoint behavior. Logging a failure is not a complete recovery policy. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Follow-up questions and answers

##### 🟣 How should scopes and disposal be handled?

CreateAsyncScope with await using around one iteration or message, resolve inside it, and finish all awaited work before disposal. Do not fire-and-forget a task using that scoped repository. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 What if the work is long-running?

Choose scope duration from the actual unit of work, not an arbitrary loop. Use bounded batches and durable checkpoints where possible. Separate contexts for parallel operations and use a shutdown/drain policy that preserves recoverable work. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 What if it fails halfway through?

Use local transactions and durable checkpoints/idempotency for replay. Acknowledge broker work only after durable success, classify poison messages, and preserve cancellation. A partial failure must not be reported as complete success. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Edge cases and failure boundaries

Test shutdown mid-batch, handler failure, disposal, and concurrent batches with separate scopes. Avoid retaining the handler or deferred queries after disposal. Long work needs bounded units/checkpoints where feasible. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Trade-offs

A singleton coordinator with per-unit scopes preserves ownership. Do not keep one DbContext for process lifetime or change it to singleton to avoid scope creation. [DbContext lifetime](https://learn.microsoft.com/en-us/ef/core/dbcontext-configuration/)

#### Evidence and test/verification plan

Build the real host with validation, inject a failure mid-batch, and test shutdown during processing. In .NET 10, ExecuteAsync no longer provides a pre-await startup barrier; use explicit readiness coordination. [BackgroundService in .NET 10](https://learn.microsoft.com/en-us/dotnet/core/compatibility/extensions/10.0/backgroundservice-executeasync-task)

---

### 🔵 **S12. The Service Locator in Business Logic**

Business code calls `IServiceProvider.GetRequiredService<T>()` based on runtime conditions.

#### Interview-ready answer

That hides dependencies and lifetime assumptions inside execution. Replace it with explicit collaborators or a narrow typed resolver/factory for the genuine variation. Keep container access at the composition/hosting boundary, not in domain decisions. A payment selector can resolve a provider key from a prebuilt map. The business service sees the selector contract and cannot request arbitrary services or accidentally capture a scoped dependency. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Code example

The explained example under [🔵 S2. The Growing Switch](#-s2-the-growing-switch) applies here. PaymentProcessor validates the shared request and delegates through the selected gateway, replacing the growing provider conditional. The registry selects a registered capability without exposing IServiceProvider to business code. New adapters implement the same charge contract; the caller does not grow provider branches. Accepted means the documented provider outcome, not necessarily settlement. The adapter must validate requests, map failures, and use OperationId for provider-supported idempotency. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Follow-up questions and answers

##### 🟣 How would you replace this design?

Inject a typed factory or strategy registry that exposes only the needed capability. If selection is business policy, keep that policy explicit and separate from registration lookup. Validate unknown keys and duplicate registrations. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 What's the impact on testability?

Constructor dependencies become visible, so tests supply focused fakes without building a container. Missing capabilities fail earlier, and tests can exercise selection independently. Integration tests still validate the real composition root. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 What if the type is genuinely chosen at runtime?

Use a typed factory/registry exposing only the required capability. Keep container activation inside infrastructure and define whether returned instances are borrowed or owned. Runtime choice does not require unrestricted provider access in business policy. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Edge cases and failure boundaries

Test unknown/duplicate keys, key casing, invalid amounts/currencies, provider rejection, and ambiguous completion. The registry borrows implementations; it does not dispose them. Its lifetime must not outlive scoped gateways. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Trade-offs

A registry is useful for real independent provider variation. A fixed data-only rule may be clearer as a switch or table. Business routing policy is separate from implementation lookup. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Evidence and test/verification plan

Test unknown/duplicate keys and scoped ownership. Verify policy cannot request arbitrary infrastructure types through the new surface. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

---

### 🔵 **S13. The Circular DI Registration**

Two application services depend on each other, causing a startup failure.

#### Interview-ready answer

The constructor cycle often reveals mixed workflows, bidirectional orchestration, or misplaced shared policy. Identify which service owns the use case, extract common policy or introduce a coordinator, and make dependencies acyclic. Do not merely inject Lazy, IServiceProvider, or setters to hide the cycle. Domain relationships can be cyclic while the construction/dependency graph remains acyclic. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Code example

Design excerpt: the graph comments are illustrative and the interfaces are independent contract sketches, not a complete module solution.

```csharp
// Illustrative project graph, not executable C#.
// Sales.Application -> Sales.Domain
// Sales.Infrastructure -> Sales.Application + Sales.Domain
// Billing.Application -> Billing.Domain
// Billing.Infrastructure -> Billing.Application + Billing.Domain
// Checkout.Workflow -> Sales.Application + Billing.Application
// Host -> Checkout.Workflow + infrastructure modules
// No application/domain project references an infrastructure project.

public interface IAcceptSale
{
    System.Threading.Tasks.Task<System.Guid> AcceptAsync(
        System.Guid operationId, System.Threading.CancellationToken ct);
}
public interface ICreateInvoice
{
    System.Threading.Tasks.Task CreateAsync(
        System.Guid saleId, System.Threading.CancellationToken ct);
}
```

##### How this code relates to the answer

The workflow depends on module capabilities, while infrastructure implements policy-facing contracts. This removes circular project references without claiming that runtime calls cannot cross modules. A real coordinator needs explicit transaction/recovery semantics; accepting a sale and creating an invoice are not automatically atomic. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What responsibility or workflow problem might this reveal?

Each service may be trying to orchestrate the other, or both may own parts of one invariant. Map calls and state ownership before deciding whether to merge, extract, or coordinate. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 How would you break the cycle?

Move shared decisions into a lower-level cohesive policy, let one application coordinator call both, or use an explicit event/workflow boundary when asynchronous semantics fit. Preserve transaction and failure behavior during the change. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 What if the cycle is inherent to the domain?

Cyclic domain relationships do not require cyclic constructors. Represent relationships by IDs/state, use a coordinator, or merge one atomic invariant boundary. Events are an option only when eventual consistency and delivery failure fit the contract. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Edge cases and failure boundaries

Enforce compiled references and internal visibility. Test cross-module failure, replay, and ownership. Avoid a broad Shared project that leaks every domain type. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Trade-offs

A coordinator keeps synchronous sequencing explicit; events can decouple time but add delivery/idempotency/consistency obligations. Choose from the invariant, not diagram aesthetics. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Evidence and test/verification plan

Draw the before/after graph and test transaction/failure behavior. Do not merely defer resolution with Lazy or a service locator. Run full-host activation tests. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

---

### 🔵 **S14. The Cancellation Contract Violation**

One implementation of an interface ignores `CancellationToken`. Another throws `OperationCanceledException` after committing data.

#### Interview-ready answer

A common async contract must define completion, cancellation responsiveness, side effects, and the point after which cancellation cannot safely abort. Implementations can differ internally, but must not claim canceled/no-effect when a durable write has already succeeded. Propagate cancellation before irreversible work. After commitment, return the durable outcome or an explicit unknown/pending status and provide reconciliation. Cancellation is cooperative and does not prove remote rollback. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record SaveCommand(Guid OperationId, string Payload);
public sealed record SaveReceipt(Guid OperationId);
public interface IDurableWriter
{
    // Honors cancellation at safe stages. May return success after cancellation
    // if commit won the race. Ambiguous remote outcomes require reconciliation.
    Task<SaveReceipt> CommitAsync(SaveCommand command, CancellationToken ct);
}
public sealed class SaveHandler(IDurableWriter writer)
{
    public async Task<SaveReceipt> HandleAsync(SaveCommand command, CancellationToken ct)
    {
        ArgumentNullException.ThrowIfNull(command);
        if (command.OperationId == Guid.Empty)
            throw new ArgumentException("Operation ID is required.", nameof(command));
        ct.ThrowIfCancellationRequested();
        SaveReceipt receipt = await writer.CommitAsync(command, ct);
        // No token check here: confirmed durable success remains success.
        return receipt;
    }
}
```

##### How this code relates to the answer

The handler checks cancellation before work and propagates the token to the writer. It does not convert a confirmed successful commit into cancellation afterward. The writer owns the real commit boundary; the interface comment is an obligation, not an implementation of rollback or remote reconciliation. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Follow-up questions and answers

##### 🟣 How would you define a substitutable cancellation contract?

State which stages honor the token, the irreversible boundary, what success/canceled/unknown means, and how retries use an idempotency key. Require cleanup and bounded completion where feasible. Run the same cancellation/commit-race tests for every implementation. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/) [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

##### 🟣 How would you enforce it?

Publish the contract and a shared implementation suite, review token propagation, and instrument durable operation IDs/outcomes. An analyzer can catch omissions but cannot prove commit-race semantics. [Behavioral subtyping](https://www.cs.columbia.edu/~wing/publications/LiskovWing94.pdf)

##### 🟣 How would you test it?

Use controlled barriers before/during/after commit, cancel at each stage, and inspect durable state. Verify cleanup and outcome consistency across implementations, including ambiguous remote completion and duplicate retries. [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

#### Edge cases and failure boundaries

Test pre-canceled calls and cancellation before/during/after commit using barriers. Verify durable state and idempotent replay. Remote cancellation may leave an unknown outcome, which needs an explicit reconciliation design. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Trade-offs

Honoring cancellation promptly saves resources, but stopping after irreversible effects can mislead clients. Prefer a truthful outcome over a blanket token check after every await. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Evidence and test/verification plan

Do not append ThrowIfCancellationRequested after confirmed completion. Test pre-canceled input, safe abort, known success after commitment, and unknown remote outcome. Cancellation is not proof of rollback. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

---

### 🔵 **S15. The Cross-Cutting Pipeline**

A notification pipeline requires logging, retry, metrics, authorization, and caching.

#### Interview-ready answer

Separate the concerns, but first clarify caching: sending is a command, so ordinary response caching can suppress required side effects. Use durable idempotency/deduplication for repeated sends, or cache read-only template/lookup data. Authorize before returning protected cached results. An illustrative order is safe logging/operation metrics, authorization, durable idempotency coordination, bounded retry with attempt metrics, and transport. The exact chain depends on the contract; never treat one order as universal. [Authorization and cache ordering](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/output?view=aspnetcore-10.0) [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;
using System.Diagnostics;
using System.Threading;
using System.Threading.Tasks;

public sealed record Notification(Guid Id, string Destination);
public interface INotificationSender
{
    Task SendAsync(Notification notification, CancellationToken ct);
}
public interface ISendMetrics
{
    // Must not throw or expose message content.
    void Record(TimeSpan elapsed, string outcome);
}
public sealed class MeasuredSender(
    INotificationSender inner, ISendMetrics metrics) : INotificationSender
{
    public async Task SendAsync(Notification notification, CancellationToken ct)
    {
        long started = Stopwatch.GetTimestamp();
        string outcome = "failure";
        try
        {
            await inner.SendAsync(notification, ct);
            outcome = "success";
        }
        catch (OperationCanceledException)
        {
            outcome = "canceled";
            throw;
        }
        finally
        {
            metrics.Record(Stopwatch.GetElapsedTime(started), outcome);
        }
    }
}
```

##### How this code relates to the answer

The decorator awaits actual completion, preserves exceptions/cancellation, and records one operation outcome. It borrows inner/metrics and does not dispose container-owned collaborators. The non-throwing metrics contract matters: a telemetry failure must not replace the business result. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Follow-up questions and answers

##### 🟣 How would decorators or middleware preserve SRP?

Each wrapper owns one technical policy and the core sender owns delivery. The application workflow retains business decisions. Keep contracts explicit so retries, authorization, and deduplication do not silently change outcomes. [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

##### 🟣 What order should they run in?

Authorize before protected cache/dedup result access. Put operation-level metrics outside retry and attempt metrics inside. Use one overall deadline and bounded per-attempt timeouts. Treat command deduplication separately from ordinary read caching. [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

##### 🟣 How would you test each independently?

Wrap a controlled fake, assert returned outcomes and side effects, and inject failures/cancellation. Then test the assembled chain with unauthorized cache hits, retryable/non-retryable errors, duplicates, and deadline exhaustion. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/) [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

##### 🟣 What about a decorator that needs to run on both sync and async paths?

Share pure policy/state decisions, but implement completion handling correctly for each execution model. Async wrappers await the operation before recording success or cleanup; sync wrappers use ordinary try/finally. Prefer a single async API when the operation is naturally I/O-bound. Do not implement sync by blocking on async in request/UI paths, or async by unbounded Task.Run around blocking I/O. Define separate contracts only when both paths are genuinely supported. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases and failure boundaries

Test success, failure, cancellation, and metrics count. If placed outside retry it measures the whole operation; inside it measures attempts. Command retry/deduplication and read caching need separate explicit contracts. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/) [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

#### Trade-offs

Decorators isolate reusable behavior but add ordering/configuration complexity. Keep business invariants visible and test the assembled chain, not just individual wrappers. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Evidence and test/verification plan

Trace stage order and test the assembled chain. Ensure retries cannot duplicate a send without idempotency and telemetry does not expose sensitive message content. Ordinary read caching and command deduplication are different contracts. [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

---

### 🔵 **S16. The Mocked-to-Death Test Suite**

Unit tests mock every collaborator and fail after harmless internal refactoring. Developers avoid touching the class.

#### Interview-ready answer

The tests are likely coupled to implementation structure rather than the public behavior. The design may also be over-fragmented. Identify the invariant the tests should protect, then exercise a cohesive unit with real pure collaborators and focused boundary fakes. Keep integration/contract tests for actual adapters. Do not simply delete failing tests; replace their useful guarantees with stable assertions before changing internals. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Code example

Independent xUnit test excerpt with a package reference to xunit. No tests were executed in this environment.

```csharp
using System;
using Xunit;

public sealed class DiscountPolicy
{
    public decimal Apply(decimal subtotal, bool eligible)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        return eligible ? subtotal * 0.90m : subtotal;
    }
}
public sealed class DiscountPolicyTests
{
    [Theory]
    [InlineData(100, true, 90)]
    [InlineData(100, false, 100)]
    [InlineData(0, true, 0)]
    public void Applies_the_promised_discount(int amount, bool eligible, int expected)
    {
        var policy = new DiscountPolicy();
        Assert.Equal((decimal)expected, policy.Apply(amount, eligible));
    }
    [Fact]
    public void Rejects_negative_subtotal()
    {
        Assert.Throws<ArgumentOutOfRangeException>(() =>
            new DiscountPolicy().Apply(-1m, true));
    }
}
```

##### How this code relates to the answer

The tests exercise real pure policy and assert results/preconditions rather than internal helper calls. Moving calculation into a private helper should not break them. The 10% rule is illustrative. Use focused fakes only when a meaningful external effect or nondeterministic dependency exists. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What does this indicate about test boundaries?

The unit boundary may be too small or the assertions too interaction-specific. A unit can be a cohesive set of classes, not necessarily one class with every neighbor mocked. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

##### 🟣 About the design?

It may contain excessive delegation or mixed responsibilities. Test brittleness alone is not proof, so inspect whether one business change requires many types and whether the public capability is clear. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

##### 🟣 How would you restructure?

Choose a stable use-case/policy API, keep deterministic collaborators real, and fake only I/O/time/randomness as needed. Assert results, state, and contractual effects. Preserve coverage of failure and cancellation paths. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

##### 🟣 What would you change first?

Replace one brittle high-value workflow test with a stable behavior test while retaining important failure guarantees. Then refactor the boundary incrementally. Do not delete the safety net before replacing its useful assertions. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Edge cases and failure boundaries

Add approved rounding/boundary cases for a real pricing policy. Keep adapter integration tests and workflow effect tests; a pure unit test cannot prove database or provider behavior. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Trade-offs

Behavior tests are more refactor-resistant, while interaction assertions remain valid for contractual effects such as no send after rejection. Coverage percentage alone does not prove useful assertions. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Evidence and test/verification plan

Run a harmless internal extraction and verify the new tests remain stable. Use failure/mutation cases to confirm they still detect meaningful defects, and retain integration tests for real adapters. [Behavior-oriented testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

---

### 🔵 **S17. The Duplicated Business Rules**

Business rules are duplicated across an API, a background worker, and a desktop client.

#### Interview-ready answer

Identify the authoritative policy and separate it from delivery mechanisms. API and worker can share a policy module when release/runtime constraints fit; otherwise use a versioned policy service or generated rule artifacts. The desktop client may need a local projection, not authority. Keep server-side validation authoritative for trusted decisions. Offline clients need an explicit policy version, update strategy, and reconciliation behavior rather than silently diverging copies. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Code example

The explained example under [🔵 S13. The Circular DI Registration](#-s13-the-circular-di-registration) applies here. The workflow depends on module capabilities, while infrastructure implements policy-facing contracts. This removes circular project references without claiming that runtime calls cannot cross modules. A real coordinator needs explicit transaction/recovery semantics; accepting a sale and creating an invoice are not automatically atomic. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Follow-up questions and answers

##### 🟣 Where should the high-level policy live?

In an owned domain/application policy module or service, independent of HTTP, job hosting, and UI frameworks. Choose library versus service from deployment and offline requirements, not merely code reuse. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

##### 🟣 Which dependencies should point toward it?

API/worker/client adapters and infrastructure should depend on the policy contract or invoke its service. The policy must not import host-specific UI/HTTP/SDK details. Shared contracts should remain narrower than shared domain internals. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

##### 🟣 How would you consolidate without a rewrite?

Extract one authoritative rule behind existing facades, route one host at a time, and compare pure outcomes. Use versioned fixtures and migration adapters. Never dual-run side-effecting workflows merely to compare results. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

##### 🟣 What about the desktop client that can't use the shared library?

Use a policy API online, or distribute a versioned declarative/generated rule artifact offline with update/expiry and reconciliation rules. Keep trusted decisions authoritative on the server and define behavior for policy-version mismatch. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Edge cases and failure boundaries

Enforce compiled references and internal visibility. Test cross-module failure, replay, and ownership. Avoid a broad Shared project that leaks every domain type. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Trade-offs

A coordinator keeps synchronous sequencing explicit; events can decouple time but add delivery/idempotency/consistency obligations. Choose from the invariant, not diagram aesthetics. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Evidence and test/verification plan

Build cross-host contract fixtures and test offline/version-mismatch recovery. Measure eliminated rule divergence, not only shared code size. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

---

### 🔵 **S18. The Circular Module Graph**

A modular monolith has circular project references between Sales, Billing, and Shipping.

#### Interview-ready answer

Map data and invariant ownership, then identify the workflow creating bidirectional calls. Introduce a coordinator that depends on module capabilities, extract truly shared stable contracts, or use integration events when asynchronous semantics fit. Keep the project graph acyclic. A domain relationship can be cyclic without circular compile-time references. Do not dump all models into a Shared project, which can hide the cycle while preserving semantic coupling. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Code example

The explained example under [🔵 S13. The Circular DI Registration](#-s13-the-circular-di-registration) applies here. The workflow depends on module capabilities, while infrastructure implements policy-facing contracts. This removes circular project references without claiming that runtime calls cannot cross modules. A real coordinator needs explicit transaction/recovery semantics; accepting a sale and creating an invoice are not automatically atomic. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Follow-up questions and answers

##### 🟣 How would you identify ownership boundaries?

Use business language, authoritative writes, transaction invariants, team responsibility, and co-change history. Decide which module owns each decision and which only needs a published fact or capability. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

##### 🟣 How would you reverse the dependencies?

Move consumer-needed ports into the appropriate policy boundary, have adapters implement them, and let an application coordinator compose the modules. Use contract-only dependencies where justified, not references to module internals. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

##### 🟣 What if the cycle is needed for a legitimate workflow?

Keep the domain relationship but model sequencing in a coordinator or one cohesive invariant boundary. Events remove references only by introducing different temporal/consistency semantics, which must be deliberate. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

##### 🟣 How would you enforce the new boundaries?

Use project-reference rules, internal visibility, architecture tests, and ownership reviews. Prohibit access to another module's internals and test the actual workflow, not only the dependency diagram. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Edge cases and failure boundaries

Enforce compiled references and internal visibility. Test cross-module failure, replay, and ownership. Avoid a broad Shared project that leaks every domain type. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Trade-offs

A coordinator keeps synchronous sequencing explicit; events can decouple time but add delivery/idempotency/consistency obligations. Choose from the invariant, not diagram aesthetics. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Evidence and test/verification plan

Validate the compiled graph and transaction behavior. Inject failures between module steps and ensure the coordinator has a recovery strategy. Avoid a giant Shared project that hides semantic coupling. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

---

### 🔵 **S19. The Microservice-per-Responsibility**

A company splits every responsibility into a separate microservice to follow SRP. Operations become complex. Latency increases.

#### Interview-ready answer

That confuses code responsibility with deployment boundaries. It can create chatty networks, distributed transactions, partial failures, coordinated releases, and large operational overhead. A modular monolith may preserve cohesive boundaries with simpler transactions and debugging. Split services when independent scaling, security, availability, deployment, or ownership justifies the network boundary. Keep tightly coupled invariants local and use explicit integration contracts across real boundaries. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Follow-up questions and answers

##### 🟣 What operational and coupling problems result?

More deployments, telemetry, credentials, network latency, retry storms, and consistency workflows. If every business change spans several services, the result is a distributed monolith rather than independent capabilities. [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

##### 🟣 What would you have done instead?

Start with cohesive modules and ownership/data boundaries, then extract only capabilities with a demonstrated operational need. Validate the proposed split with dependency and latency/consistency analysis before deploying it independently. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

##### 🟣 How would you consolidate without a full rewrite?

Choose a tightly coupled cluster, preserve its facade, co-locate implementations behind adapters, migrate traffic/data ownership safely, and retire redundant network hops. Canary and rollback; avoid simultaneous schema/workflow rewrites. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

#### Evidence and test/verification plan

Measure call graphs, tail latency, coordinated releases, and incidents. Compare a consolidated slice under load and verify transaction/authorization semantics before retiring services. [Capability boundaries](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/microservice-boundaries)

---

### 🔵 **S20. The Shared Library Break**

A shared library interface is implemented by 20 services. Adding one member breaks all of them. Some are external.

#### Interview-ready answer

A mandatory member changes the implementer contract. Add a new optional capability interface or versioned contract rather than forcing unrelated services to implement it. Use adapters to preserve old consumers and plan rollout across external implementers. ISP reduces the surface that changes; versioning manages compatibility that remains. Test old binaries and recompiled source, because a successful build of the library alone proves neither. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;

public interface ITextExporter
{
    string Export(string title);
}
// Contract permits only cultures declared by SupportsCulture.
public interface ILocalizedTextExporter
{
    bool SupportsCulture(string culture);
    string Export(string title, string culture);
}
public sealed class LegacyExporterAdapter(ITextExporter legacy) : ILocalizedTextExporter
{
    public bool SupportsCulture(string culture) =>
        string.Equals(culture, "invariant", StringComparison.OrdinalIgnoreCase);
    public string Export(string title, string culture)
    {
        // This adapter truthfully supports only the old invariant format.
        if (!string.Equals(culture, "invariant", StringComparison.OrdinalIgnoreCase))
            throw new NotSupportedException("Legacy exporter supports invariant only.");
        return legacy.Export(title);
    }
}
public sealed class ExportApi(ILocalizedTextExporter exporter)
{
    [Obsolete("Use Export(title, culture).", error: false)]
    public string Export(string title) => Export(title, "invariant");
    public string Export(string title, string culture) => exporter.Export(title, culture);
}
```

##### How this code relates to the answer

The old overload remains as a binary/source migration path while the new overload is explicit. The adapter cannot manufacture localization; its capability contract must document invariant-only support or expose capability discovery. If the new contract mandates all cultures, this adapter would not satisfy it and a separate restricted contract is required. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Follow-up questions and answers

##### 🟣 How would ISP, contract versioning, and adapters reduce the impact?

Segregate the new capability, publish a new contract where semantics differ, and adapt old behavior to new callers when it is truthful. This localizes migration to services that need the capability instead of breaking all 20. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 What about default interface members?

A valid default implementation can let old implementers continue on supporting runtimes. It cannot supply missing business capability by magic, and can introduce dispatch/ambiguity or behavioral surprises. Verify every target runtime and the fallback semantics. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 How would you deprecate the old interface?

Define ownership, compatibility categories, support windows, replacement guidance, and removal rules. Introduce capability/versioned contracts with adapters, then ratchet adoption through tooling and communication. Keep external implementers in the plan. Automate API baselines and consumer contract tests, but also review behavioral changes. Avoid breaking all implementers to add an optional feature; use explicit capability discovery or a new interface. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Edge cases and failure boundaries

Test old binaries, source recompilation, supported cultures, exception semantics, and every target runtime. Do not replace the old overload with one optional-parameter signature and assume old compiled calls survive. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

Adapters enable staged migration only where semantics can be preserved. Default interface methods are another option for valid common fallback behavior, not a universal compatibility guarantee. [Default interface implementations](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions) [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Evidence and test/verification plan

Run old-binary and source-recompilation tests with representative external implementers. Check default behavior and every supported target framework, including ref-struct implementer implications. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

---

### 🔵 **S21. The Mixed-Responsibility API Client**

An external API client mixes transport, retries, authentication, mapping, and domain decisions. Failures are hard to reason about.

#### Interview-ready answer

Separate transport/authentication/resilience mechanisms from mapping and business decisions. Use a policy-facing gateway adapter that maps provider responses into typed outcomes, with one deliberate retry layer and explicit deadline/idempotency semantics. Avoid both a god client and a dozen meaningless wrappers. Keep cohesive transport mechanics together, while business eligibility/routing remains in application/domain policy. [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

#### Code example

The explained example under [🔵 S7. The Direct-Dependency Controller](#-s7-the-direct-dependency-controller) applies here. Policy knows delivery intent/outcomes, not SMTP or SDK types. An infrastructure adapter translates vendor requests/errors and owns resources; a fake implements the same port for use-case tests. A static vendor API can be confined to that adapter without a global replacement hook. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 How would you separate these responsibilities?

Use configured HTTP/SDK transport for credentials and technical resilience, an adapter for DTO/error translation, and application policy for business decisions. Keep request ownership and cancellation propagation explicit. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

##### 🟣 How would you preserve failure semantics?

Define rejected, transient, permanent, canceled, and unknown outcomes. Preserve diagnostic causes internally without leaking secrets/vendor details. Do not retry business rejection or claim cancellation proves no remote effect. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/) [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

##### 🟣 What would the new design look like?

Policy calls a narrow gateway port; an adapter maps domain requests to vendor DTOs/outcomes; configured transport handles credentials and technical resilience. Composition owns selection and one retry/deadline policy, with tests at each meaningful boundary. [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

#### Edge cases and failure boundaries

Test invalid input, rejection, unknown completion, cancellation, and replay semantics. Do not log Body or credentials. Accepted must be defined precisely; provider acceptance is not necessarily final delivery. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Trade-offs

A meaningful adapter translates semantics and protects a volatile boundary. A wrapper mirroring every SDK method adds little isolation. Keep real integration tests for the adapter. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Evidence and test/verification plan

Inject provider failures and verify mapping, retry budget, and durable operation IDs. Check that vendor exceptions/secrets do not leak into domain/public responses and ambiguous completion remains distinguishable. [HTTP resilience](https://learn.microsoft.com/en-us/dotnet/core/resilience/http-resilience)

---

### 🔵 **S22. The 5,000-Line Legacy Class**

A legacy 5,000-line class has no tests and changes weekly. The team is afraid to touch it.

#### Interview-ready answer

Stabilize the public entry point, collect change/defect evidence, and add characterization tests for high-risk workflows. Extract one pure/cohesive policy at a time, then isolate I/O behind adapters. Keep structural changes separate from behavior changes. Use small commits, feature-compatible facades, representative integration tests, and canary/rollback for risky replacement. Avoid freezing delivery for a full rewrite or creating a new abstraction for every private method. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;

public interface IPricePolicy { decimal Calculate(decimal subtotal); }
public sealed class MigrationPricePolicy(
    IPricePolicy oldPolicy, IPricePolicy newPolicy, bool useNew) : IPricePolicy
{
    public decimal Calculate(decimal subtotal) =>
        (useNew ? newPolicy : oldPolicy).Calculate(subtotal);
}
public static class PurePriceComparison
{
    public static bool Equivalent(IPricePolicy oldPolicy, IPricePolicy newPolicy,
        decimal subtotal)
    {
        decimal oldResult = oldPolicy.Calculate(subtotal);
        decimal newResult = newPolicy.Calculate(subtotal);
        return oldResult == newResult;
    }
}
```

##### How this code relates to the answer

The seam lets old/new policies coexist while callers remain stable. Selection is captured for this composed instance; runtime flags should be captured coherently per operation. Dual comparison is safe here only because Calculate is assumed pure and deterministic. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What is the safest sequence for characterization testing and incremental extraction?

Capture outcomes and side effects first, introduce a seam without behavior change, extract one cohesive component, verify equivalence, and migrate callers gradually. Expand tests as each seam becomes clearer. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

##### 🟣 What are the risks?

Undocumented behavior, hidden global state, transaction changes, duplicate side effects, concurrency/disposal differences, and preserving bugs unintentionally. Record known quirks and test failure paths, not only successful outputs. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

##### 🟣 How would you sequence the change without stopping delivery?

Keep the old facade stable, integrate small extractions into normal feature work, and use a bounded old/new implementation switch for larger replacement. Limit concurrent structural changes in the same area and remove temporary paths after rollout. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Edge cases and failure boundaries

Test boundary/rounding fixtures, exceptions, and policy-version behavior. Do not dual-run payment, email, or writes. Data migration and rollback need separate plans, and temporary flags/adapters need removal owners. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Trade-offs

Branch by abstraction keeps delivery moving but adds temporary complexity. Keep the seam narrow and retire the old implementation after evidence and the support window permit it. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Evidence and test/verification plan

Use sanitized fixtures, failure injection, and published-artifact smoke tests. Track regression rate and change fan-out. Label known defects and separate behavior fixes from structural moves. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

---

### 🔵 **S23. The Over-Engineered Design**

A design follows all five principles but requires navigating 30 types to understand one workflow. New developers take weeks to onboard.

#### Interview-ready answer

The claimed compliance does not prove good design. Map the actual workflow, identify pass-through layers and fragments that change together, and consolidate them around a clear use-case coordinator. Keep real policy, external integration, and security boundaries. Compare a concrete change before/after simplification and retain behavior/contract tests. The objective is understandable ownership, not reversing into one monolithic class. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 How would you simplify it?

Inline redundant forwarding, remove speculative factories, merge cohesive fragments, and make sequencing visible in one handler. Keep typed ports at meaningful external boundaries and explicit lifetime ownership. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 What would you keep?

Business invariants, stable public contracts, external adapters, authorization boundaries, and genuinely independent strategies. Keep tests that protect outcomes rather than every old call sequence. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 How would you avoid over-correcting?

Simplify one workflow, compare real change cost/onboarding, and preserve independent actors and transaction boundaries. Do not remove every interface or combine unrelated policy merely to reduce type count. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Evidence and test/verification plan

Have a new developer trace a representative change before/after. Verify unchanged behavior and fewer incidental navigation steps while contract/architecture tests remain meaningful. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 **S24. The Tiny Strategy Classes**

Removing a conditional would require six tiny strategy classes with no independent behavior.

#### Interview-ready answer

Keep the conditional if the set is small/stable and the cases are simple. A local expression can be clearer than six classes plus registration. OCP does not require polymorphism for every branch. Consider a data table when cases are constants, and extract strategies only when they gain independent behavior, dependencies, or ownership. Make unknown-case handling explicit. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Code example

The explained example under [🔵 S3. The Stable Switch](#-s3-the-stable-switch) applies here. All fixed cases remain visible in one authoritative calculator. Calculate(100m, Standard) returns 10m in this illustrative rule. Unknown enum values fail explicitly. Rates and rounding are invented solely for the coding example and are not real tax guidance. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 Which design is clearer?

The local conditional or validated data table is usually clearer for fixed data-only cases because all alternatives are visible. Make validation and unknown-case behavior explicit. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 Which is easier to change?

For the stated stable cases, one authoritative rule is easier to review/test. Independent complex behavior can later justify strategies. Compare the next realistic requirement rather than hypothetical unlimited growth. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

##### 🟣 What signals tell you to keep the conditional?

Fixed cases, one authoritative location, no per-case dependencies, and infrequent changes. Tests cover every case and unknown values. A class per constant adds little value. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Edge cases and failure boundaries

Test each category, zero/negative input, unknown enum values, decimal overflow, and midpoint rounding. A real policy needs currency, jurisdiction, effective date, and approved rounding rules. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Trade-offs

Keep this simple while cases are fixed and data-only. Extract strategies when categories gain independent behavior/dependencies or external extension requirements. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Evidence and test/verification plan

Test every case and unknown values. Compare the next real change in both designs and avoid a registry merely for constants. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

---

### 🔵 **S25. The Performance-Critical Indirection**

DIP introduces indirection on a performance-critical path. Every request now goes through three interfaces.

#### Interview-ready answer

First quantify whether the indirection materially affects the latency/CPU budget. Compare interface, concrete, delegate, and constrained-generic variants while preserving identical work. Keep policy boundaries coarse and move repeated dispatch outside the hot loop where possible. Validate throughput, tail latency, allocations, and code-size effects under the deployed runtime/JIT mode. An isolated microbenchmark improvement may not affect request latency. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Code example

Independent illustrative C# example. It is not a complete production application.

```csharp
using System;

public interface ITransform { double Apply(double value); }
public readonly struct Scale(double factor) : ITransform
{
    public double Apply(double value) => value * factor;
}
public static class CalculationKernel
{
    public static double Sum<TTransform>(ReadOnlySpan<double> values,
        TTransform transform) where TTransform : struct, ITransform
    {
        double total = 0;
        foreach (double value in values)
            total += transform.Apply(value);
        return total;
    }
}
```

##### How this code relates to the answer

The constrained generic preserves the struct type rather than converting it to an interface reference for each sample. The interface still defines the capability, so this is not abandoning DIP. Compare against interface/concrete alternatives on the actual runtime; no performance result is claimed. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 What measurements would guide the decision?

CPU profiles, call frequency, allocation stacks, inlining/disassembly evidence, realistic microbenchmarks, and end-to-end load tests. Control warm-up, inputs, concurrency, and runtime settings; measure variance and regression risk. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

##### 🟣 What alternatives exist?

Batch across the port, choose a strategy once outside the loop, use constrained generics or a concrete internal kernel, and reduce allocations/data indirection. Preserve the outer policy-facing seam and shared contract tests. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

##### 🟣 How would you know when the indirection costs too much?

When repeatable evidence shows it materially consumes the SLO budget and an equivalent alternative improves end-to-end outcomes beyond noise. Include code-size, startup, maintenance, and correctness costs. Three interface calls alone are not evidence. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Edge cases and failure boundaries

Test empty input, NaN/infinity, overflow behavior, and numerical precision. Converting transform to ITransform inside the loop can box. Generic specialization/code size and large struct copies also need measurement. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Trade-offs

A concrete/constrained internal kernel can coexist with a coarse application port. Runtime heterogeneous strategy selection is simpler with interface references; use the generic path only when its benefits justify complexity. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

#### Evidence and test/verification plan

Establish a baseline, change one variable, and validate semantics plus production-like latency under contention. Do not invent benchmark numbers or extrapolate a microbenchmark directly to request speed. [Profiling tools](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/profilers)

---

### 🔵 **S26. The Startup DI Failure**

DI activation fails at startup after a refactor. The error message is unhelpful.

#### Interview-ready answer

Read the full exception chain and identify the failing root/service type, missing registration, constructor ambiguity, cycle, or lifetime mismatch. Reproduce with the same environment/module configuration and compare the registration diff. Resolve representative roots in proper scopes. Do not mask the failure by adding IServiceProvider or optional dependencies. Correct the graph/ownership and add a composition regression test for the failing configuration. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Code example

ASP.NET Core Web SDK, C# 12 or later. Independent minimal host example; not a full business application.

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Hosting;

var builder = WebApplication.CreateBuilder(args);
builder.Host.UseDefaultServiceProvider((context, options) =>
{
    options.ValidateScopes = true;
    options.ValidateOnBuild = true;
});
builder.Services.AddScoped<RequestState>();
builder.Services.AddScoped<RequestHandler>();
var app = builder.Build();
app.MapGet("/scope-id", (RequestHandler handler) => handler.ScopeId);
app.Run();

public sealed class RequestState
{
    public System.Guid Id { get; } = System.Guid.NewGuid();
}
public sealed class RequestHandler(RequestState state)
{
    public System.Guid ScopeId => state.Id;
}
```

##### How this code relates to the answer

The host assembles one graph and explicitly enables validation. RequestHandler and RequestState share a request scope; changing the handler to singleton would create an invalid scoped capture detected by validation. The endpoint is only an observable lifetime demonstration. [Architectural principles](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/architectural-principles)

#### Follow-up questions and answers

##### 🟣 How would you diagnose it?

Inspect inner exceptions, constructor signatures, registration order, module loading, and options. Reproduce the exact host build and exercise factory/open-generic paths. Separate graph activation errors from external connectivity failures. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 How would you prevent it?

Enable ValidateScopes/ValidateOnBuild, validate options, and run full-host composition tests for supported environments. Keep constructors side-effect-light and add tests for dynamic factories and selected implementations. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 What startup validation would you add?

Validate DI scopes/build, options, provider keys, module completeness, and required decorator ordering. Add architecture/API compatibility checks in CI and full-host composition tests for each supported environment. Exercise factories and open generics explicitly. Keep readiness/connectivity checks separate and bounded. Startup validation cannot prove business substitutability or every security path, so retain shared contract and assembled-pipeline tests. [API compatibility rules](https://learn.microsoft.com/en-us/dotnet/core/compatibility/library-change-rules)

#### Edge cases and failure boundaries

Validate factory bodies/open-generic closures through composition tests, plus options and environment variants. Do not call BuildServiceProvider during registration or resolve scoped work from the root. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Trade-offs

Validation has startup cost but catches important defects. Keep it and measure cold start before optimizing; it is not a proof of every behavioral or security contract. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Evidence and test/verification plan

Build the real host in CI and smoke-test publish output. Ensure tests fail for missing registrations, scoped capture, invalid keys, and supported environment variants. Keep connectivity/readiness checks separate from graph validation. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

---

### 🔵 **S27. The Wrong Decorator Order**

A decorator chain has the wrong order — caching happens before authorization. A user sees another user's cached data.

#### Interview-ready answer

Treat protected-data exposure as a security incident: disable unsafe caching, purge affected entries, and investigate exposure through the approved incident process. Then ensure authorization precedes protected cache access and keys include every security-relevant dimension. Order alone is insufficient if two authorized users can access different representations under the same key. Test tenant/user/resource/permission boundaries and revocation, and make the chain explicit in composition. [Authorization and cache ordering](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/output?view=aspnetcore-10.0)

#### Code example

Security design excerpt, not a complete authorization/cache implementation. Trusted identity, authoritative access checks, collision-free keys, and real adapter tests are required.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record Caller(string TenantId, string UserId, string PermissionVersion);
public sealed record ReportView(string Text);
public interface IReportAccess
{
    Task DemandAsync(Caller caller, Guid reportId, CancellationToken ct);
}
public interface IProtectedReportSource
{
    Task<ReportView> ReadAsync(Caller caller, Guid reportId, CancellationToken ct);
}
public interface IReportViewCache
{
    Task<ReportView> GetOrCreateAsync(
        (string Tenant, string User, string PermissionVersion, Guid ReportId) key,
        Func<CancellationToken, Task<ReportView>> load, CancellationToken ct);
}
public sealed class ProtectedReportReader(
    IReportAccess access, IReportViewCache cache, IProtectedReportSource source)
{
    public async Task<ReportView> ReadAsync(Caller caller, Guid reportId,
        CancellationToken ct)
    {
        await access.DemandAsync(caller, reportId, ct);
        var key = (caller.TenantId, caller.UserId, caller.PermissionVersion, reportId);
        return await cache.GetOrCreateAsync(key,
            token => source.ReadAsync(caller, reportId, token), ct);
    }
}
```

##### How this code relates to the answer

Authorization runs before every protected cache access, including hits. The typed key isolates tenant/user/permission version and resource. A real adapter must serialize the tuple without collisions and include all representation dimensions such as locale/filters/field permissions. Caller identity/version must come from trusted context, not arbitrary request input. [Authorization and cache ordering](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/output?view=aspnetcore-10.0)

#### Follow-up questions and answers

##### 🟣 How would you detect it?

Use an integration test that primes a cache as one principal and requests it as another unauthorized/differently authorized principal. Trace stage order and inspect physical keys without logging sensitive payloads. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 How would you enforce order?

Build the chain in one reviewed composition function, validate required stages/order, and run security regression tests against the assembled service. Prevent callers from resolving a bypassing inner service directly. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

##### 🟣 How would you test for it?

Test unauthorized cache hits, identical resource IDs across tenants/users, different field permissions, revocation, and concurrent requests. Assert denial before result exposure and no cross-principal representation reuse. Ordering alone does not fix incomplete keys. [DI ownership and validation](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/guidelines)

#### Edge cases and failure boundaries

Test cross-tenant identical IDs, unauthorized hits, differing field permissions, revocation, and concurrent requests. PermissionVersion must reflect current authoritative state; stale token claims are not enough. Cache/source adapters must preserve ownership and cancellation. [Cancellation and irreversible work](https://devblogs.microsoft.com/premier-developer/recommended-patterns-for-cancellationtoken/)

#### Trade-offs

Per-user keys can reduce cache sharing but are safer than accidental cross-principal reuse. Shared caching is possible only with a proven common representation/authorization contract. Order alone is insufficient. [Authorization and cache ordering](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/output?view=aspnetcore-10.0)

#### Evidence and test/verification plan

Contain first: disable unsafe caching, purge entries, and follow the approved incident process. Then verify chain order and key isolation. Keep authorization authoritative per request and prevent direct access to the inner service. [Authorization and cache ordering](https://learn.microsoft.com/en-us/aspnet/core/performance/caching/output?view=aspnetcore-10.0)

---

### 🔵 **S28. The Legacy Modernization**

A legacy system violates every SOLID principle. The team wants to rewrite it. Leadership wants to keep shipping features.

#### Interview-ready answer

Inventory high-change/high-risk workflows, establish tests/telemetry, create stable facades, and extract cohesive policies/adapters in small slices. Use branch by abstraction for larger replacement, canary releases, and rollback. Retire temporary adapters/flags when complete. Track lead time, regression rate, change fan-out, and operational outcomes. Keep business delivery moving and prioritize changes with measurable benefit rather than a purity target. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Code example

The explained example under [🔵 S22. The 5,000-Line Legacy Class](#-s22-the-5000-line-legacy-class) applies here. The seam lets old/new policies coexist while callers remain stable. Selection is captured for this composed instance; runtime flags should be captured coherently per operation. Dual comparison is safe here only because Calculate is assumed pure and deterministic. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Follow-up questions and answers

##### 🟣 What's your sequence?

Inventory risk/change evidence, characterize key behavior, stabilize a facade, extract one cohesive policy/adapter, verify and release, then repeat. Use versioned contracts for cross-team changes and remove temporary migration paths. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

##### 🟣 What would you modernize first?

High-change areas causing regressions, volatile integrations, lifetime/security defects, and boundaries blocking current delivery. Fix urgent correctness/security issues before cosmetic architecture cleanup. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

##### 🟣 What would you leave alone?

Stable low-risk code with no demonstrated change need unless it blocks a required platform/security update. Document constraints and review triggers rather than rewriting everything for consistency. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

##### 🟣 How would you measure progress?

Track lead time, change fan-out, regression/incident rate, recovery, test brittleness, and onboarding on representative workflows. Compare baselines; interfaces added and lines moved are not sufficient outcome measures. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Edge cases and failure boundaries

Test boundary/rounding fixtures, exceptions, and policy-version behavior. Do not dual-run payment, email, or writes. Data migration and rollback need separate plans, and temporary flags/adapters need removal owners. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Trade-offs

Branch by abstraction keeps delivery moving but adds temporary complexity. Keep the seam narrow and retire the old implementation after evidence and the support window permit it. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

#### Evidence and test/verification plan

Keep a releasable mainline, canary risky slices, and test rollback/failure paths. Fund removal of obsolete adapters/flags so modernization does not leave permanent dual systems. [Branch by abstraction](https://martinfowler.com/bliki/BranchByAbstraction.html)

---

### Quick Revision

#### 30-second answer

Diagnose contracts and ownership before choosing a pattern. Gather evidence, preserve behavior with tests, extract cohesive seams incrementally, and keep rollback available. Make freshness, cancellation, security, and durable effects explicit. Use change/performance evidence to decide when to abstract and when to simplify.

#### Common interview traps

- Splitting methods does not make external effects atomic.
- Caching is not transparent when it weakens freshness or authorization.
- A service locator can hide a cycle without resolving ownership.
- A rewrite is not the default modernization strategy.
