# Object-Oriented Programming — Complete Interview Questions

Practical questions only. No repetition. Levels: **J** Junior · **M** Mid · **S** Senior · **L** Lead · **A** Architect. Follow-ups indented where they naturally occur in a real interview.

**Coverage:** 40 sections, 304 topic questions, 8 code-reading exercises, 22 scenario scripts, and 289 supplied follow-ups. Main questions use 🔵 and follow-ups use 🟣 consistently.

**Guide conventions:** All supplied questions, difficulty markers, section membership, order, and follow-up relationships are retained. Stable identifiers were added only to unnumbered main questions/exercises. The pasted HTML entities are decoded to literal `&`, `<`, and `>` as requested; no other correction is made to supplied question or snippet text. Overlapping supplied questions remain in their original sections.

**Validation scope:** Documentation-backed technical review and whole-document structural/coverage checks were performed. C# examples and test excerpts were not compiled, executed, or integration-tested. Independent examples do not form one application. Unless an example states otherwise, use a modern .NET 8+ project with nullable reference types enabled and the shown imports; package-dependent excerpts state their collaborators. Preview features are explicitly labeled and are not used in corrected examples.

**Contents:**

- [1. OOP Fundamentals](#1-oop-fundamentals)
- [2. Encapsulation & Abstraction](#2-encapsulation--abstraction)
- [3. Inheritance & Polymorphism](#3-inheritance--polymorphism)
- [4. Type Conversion & Pattern Matching](#4-type-conversion--pattern-matching)
- [5. Interface Design](#5-interface-design)
- [6. Composition, Delegation & Behavior](#6-composition-delegation--behavior)
- [7. Equality & Immutability](#7-equality--immutability)
- [8. Generics in Object-Oriented Design](#8-generics-in-object-oriented-design)
- [9. Delegates, Events & the Observer Model](#9-delegates-events--the-observer-model)
- [10. Object Lifetime & Resources](#10-object-lifetime--resources)
- [11. Design Quality: Cohesion, Coupling, Separation of Concerns](#11-design-quality-cohesion-coupling-separation-of-concerns)
- [12. SOLID Principles](#12-solid-principles)
- [13. Design Patterns](#13-design-patterns)
- [14. Testability](#14-testability)
- [15. Behavioral Subtyping (Advanced)](#15-behavioral-subtyping-advanced)
- [16. Robust API Design](#16-robust-api-design)
- [17. Evolution of Interfaces & Hierarchies](#17-evolution-of-interfaces--hierarchies)
- [18. Advanced Equality & Identity](#18-advanced-equality--identity)
- [19. Type & Performance Trade-offs](#19-type--performance-trade-offs)
- [20. Resource & Memory Failure Modes](#20-resource--memory-failure-modes)
- [21. Thread-Safe Object Design](#21-thread-safe-object-design)
- [22. Refactoring OOP Code](#22-refactoring-oop-code)
- [23. Common Design Problems](#23-common-design-problems)
- [24. Domain Modeling](#24-domain-modeling)
- [25. Stable Abstractions & Dependency Direction](#25-stable-abstractions--dependency-direction)
- [26. Contract Evolution & Versioning](#26-contract-evolution--versioning)
- [27. Ownership & Lifecycle Boundaries](#27-ownership--lifecycle-boundaries)
- [28. Persistence & Object Models](#28-persistence--object-models)
- [29. Evaluating OOP Designs](#29-evaluating-oop-designs)
- [30. Limits of OOP](#30-limits-of-oop)
- [31. Mapping Object Models to Architecture](#31-mapping-object-models-to-architecture)
- [32. Dependency Direction & Architecture](#32-dependency-direction--architecture)
- [33. Coupling at the Architecture Level](#33-coupling-at-the-architecture-level)
- [34. Public API & Framework Design](#34-public-api--framework-design)
- [35. Local Objects vs Distributed Services](#35-local-objects-vs-distributed-services)
- [36. Large-Scale Lifecycle & Performance](#36-large-scale-lifecycle--performance)
- [37. Paradigm Choice](#37-paradigm-choice)
- [38. Architectural Governance](#38-architectural-governance)
- [39. Code Reading & Debugging](#39-code-reading--debugging)
- [40. Real-World Scenario Scripts](#40-real-world-scenario-scripts)

---

## 1. OOP Fundamentals

### 🔵 1.1 **(J)** What is object-oriented programming, and what problems does it solve?

#### Interview-ready answer

OOP organizes a program around objects that combine state with behavior and expose controlled contracts. It helps model identity, lifecycle, business invariants, and interchangeable collaborators. Its main benefit is local reasoning: callers ask an order to confirm rather than independently updating several fields. It does not automatically produce maintainable code; badly chosen boundaries simply move procedural complexity into classes.

#### Brief explanation

An object boundary is useful when it owns a coherent rule or lifecycle. For example, an import job owns progress and cancellation while its row transformation can remain a pure function. The same system can use classes for resources, records for data, and functions for calculations. Review the resulting change boundaries rather than whether every operation is expressed as a method.

**Sources:** [C# object-oriented techniques](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.Linq;

public sealed class OrderLine
{
    public string Sku { get; }
    public int Quantity { get; }
    public decimal UnitPrice { get; }
    public OrderLine(string sku, int quantity, decimal unitPrice)
    {
        if (string.IsNullOrWhiteSpace(sku)) throw new ArgumentException("SKU required", nameof(sku));
        if (quantity <= 0) throw new ArgumentOutOfRangeException(nameof(quantity));
        if (unitPrice < 0) throw new ArgumentOutOfRangeException(nameof(unitPrice));
        (Sku, Quantity, UnitPrice) = (sku, quantity, unitPrice);
    }
}
public sealed class Order
{
    private readonly List<OrderLine> _lines = new();
    private readonly ReadOnlyCollection<OrderLine> _view;
    public Guid Id { get; }
    public bool IsConfirmed { get; private set; }
    public IReadOnlyList<OrderLine> Lines => _view;
    public decimal Total => _lines.Sum(x => x.UnitPrice * x.Quantity);
    public Order(Guid id)
    {
        if (id == Guid.Empty) throw new ArgumentException("ID required", nameof(id));
        Id = id;
        _view = _lines.AsReadOnly();
    }
    public void AddLine(OrderLine line)
    {
        ArgumentNullException.ThrowIfNull(line);
        if (IsConfirmed) throw new InvalidOperationException("Order already confirmed");
        _lines.Add(line);
    }
    public void Confirm()
    {
        if (IsConfirmed) throw new InvalidOperationException("Order already confirmed");
        if (_lines.Count == 0) throw new InvalidOperationException("At least one line required");
        IsConfirmed = true;
    }
}
```

##### How this code relates to the answer

OrderLine validates before assignment and exposes immutable values. Order owns membership and exposes a wrapper rather than the List itself. AddLine rejects mutation after confirmation; Confirm validates the cross-field state before committing. A line with quantity 2 and unit price 125 contributes 250 to Total. The view is live, not a snapshot, and the type assumes externally serialized use; persistence concurrency and multi-currency rules are outside this example.

#### Follow-up questions and answers

##### 🟣 What does it not solve well?

It is not inherently ideal for bulk numerical processing, stateless transformations, or distributed consistency. Pointer-heavy object graphs can harm locality, and local method syntax can conceal remote failures. Choose data structures, algorithms, and transaction boundaries independently of the object vocabulary.

##### 🟣 When would you choose a procedural or functional approach instead?

Use procedural code for a short, linear workflow with little persistent state. Use functional transformations when deterministic inputs/outputs and immutable data make testing or concurrency easier. A service can use OO for ownership and pure functions for calculations without forcing one paradigm everywhere.

#### Edge cases

A class declaration does not guarantee encapsulation or good modeling; public setters can expose the same procedural coordination problem.

#### Trade-offs

Prefer objects where identity/state ownership matters and direct functions where there is no useful persistent object contract.

---

### 🔵 1.2 **(J)** What is the difference between a class and an object?

#### Interview-ready answer

A class defines a reference type's members, construction rules, and behavior; an object is a runtime instance with actual state and identity. Multiple instances share the same type definition but can hold different state. In C#, a variable of a class type normally holds a reference, so copying the variable does not clone the instance.

#### Brief explanation

An object boundary is useful when it owns a coherent rule or lifecycle. For example, an import job owns progress and cancellation while its row transformation can remain a pure function. The same system can use classes for resources, records for data, and functions for calculations. Review the resulting change boundaries rather than whether every operation is expressed as a method.

**Sources:** [C# object-oriented techniques](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/)

#### Practical example

The explained code under question 1.1 in this section provides the relevant mechanism: OrderLine validates before assignment and exposes immutable values. Order owns membership and exposes a wrapper rather than the List itself. AddLine rejects mutation after confirmation; Confirm validates the cross-field state before committing. A line with quantity 2 and unit price 125 contributes 250 to Total. The view is live, not a snapshot, and the type assumes externally serialized use; persistence concurrency and multi-currency rules are outside this example.

#### Edge cases

A class declaration does not guarantee encapsulation or good modeling; public setters can expose the same procedural coordination problem.

#### Trade-offs

Prefer objects where identity/state ownership matters and direct functions where there is no useful persistent object contract.

---

### 🔵 1.3 **(J)** What are state, behavior, and identity?

#### Interview-ready answer

State is the information an object currently holds; behavior is what it can do; identity distinguishes an entity across state changes. An order's lines and status are state, Confirm is behavior, and OrderId is business identity. Reference identity and business identity are different: two loaded instances can represent the same order.

#### Brief explanation

Separate runtime reference identity from domain identity. Two Order instances loaded in different scopes can have the same OrderId but different tracked state. Decide whether application equality means identity or reference equality, and never include mutable status/lines merely because they are properties. A value object is replaceable by an equal value, while an entity retains continuity across updates.

**Sources:** [Domain models and invariants](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Collections.Generic;

public sealed class CustomerId : IEquatable<CustomerId>
{
    public Guid Value { get; }
    public CustomerId(Guid value)
    {
        if (value == Guid.Empty) throw new ArgumentException("ID required", nameof(value));
        Value = value;
    }
    public bool Equals(CustomerId? other) => other is not null && Value == other.Value;
    public override bool Equals(object? obj) => obj is CustomerId other && Equals(other);
    public override int GetHashCode() => Value.GetHashCode();
    public static bool operator ==(CustomerId? left, CustomerId? right) =>
        ReferenceEquals(left, right) || (left is not null && left.Equals(right));
    public static bool operator !=(CustomerId? left, CustomerId? right) => !(left == right);
}
public static class IdentityExample
{
    public static bool Lookup(Guid value)
    {
        var keys = new HashSet<CustomerId> { new CustomerId(value) };
        return keys.Contains(new CustomerId(value));
    }
}
```

##### How this code relates to the answer

All equality paths and hashing use the same immutable Guid. Lookup returns true for a nonempty Guid even though insertion and lookup use different reference instances. Sealing prevents a derived type from adding incompatible equality state. Mutable customer attributes should live outside CustomerId; changing a name cannot alter this key. Test null/operator behavior and equal-hash consistency; do not persist GetHashCode as the identifier.

#### Follow-up questions and answers

##### 🟣 Which of the three is optional, and when?

There is no universal single optional component. A stateless policy can have behavior without instance state; a DTO can expose data without domain behavior; a value object has no independent business identity. Every reference object still has runtime reference identity even when the domain deliberately ignores it.

#### Edge cases

Database-generated IDs can be absent before persistence; default IDs must not make all new entities accidentally equal.

#### Trade-offs

Typed immutable IDs clarify meaning; reference semantics may be preferable for tracking/resource owners.

---

### 🔵 1.4 **(J)** What are the four pillars of OOP?

#### Interview-ready answer

The conventional four pillars are encapsulation, abstraction, inheritance, and polymorphism. Encapsulation protects state; abstraction exposes meaningful operations; inheritance specializes a base contract; polymorphism lets callers use different implementations through one contract. They are tools, not a checklist requiring every class to use inheritance.

#### Brief explanation

A checkout model can protect quantity through Order.AddLine, abstract provider mechanics through IPaymentGateway, and dispatch to provider implementations polymorphically. Inheritance is optional in this design: use it only when a stable base lifecycle is genuinely useful. The pillars describe capabilities, not a requirement to create a hierarchy for every feature.

**Sources:** [C# object-oriented techniques](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;

public interface IDiscountPolicy
{
    decimal Calculate(decimal subtotal);
}
public sealed class PercentageDiscount : IDiscountPolicy
{
    private readonly decimal _rate;
    public PercentageDiscount(decimal rate)
    {
        if (rate < 0 || rate > 1) throw new ArgumentOutOfRangeException(nameof(rate));
        _rate = rate;
    }
    public decimal Calculate(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        return subtotal * _rate;
    }
}
public sealed class PricingService
{
    private readonly IDiscountPolicy _discount;
    public PricingService(IDiscountPolicy discount) =>
        _discount = discount ?? throw new ArgumentNullException(nameof(discount));
    public decimal Net(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        decimal discount = _discount.Calculate(subtotal);
        if (discount < 0 || discount > subtotal)
            throw new InvalidOperationException("Policy violated discount contract");
        return subtotal - discount;
    }
}
```

##### How this code relates to the answer

PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Follow-up questions and answers

##### 🟣 Give a real example of each from a system you've worked on.

Use this as an illustrative answer, not a claim of personal project experience: Order.AddLine protects quantity invariants; IPaymentGateway abstracts a provider; a carefully designed framework handler base shares lifecycle behavior; several gateway implementations are selected through the same interface. Replace the system details with your actual experience before using the answer in an interview.

#### Edge cases

An interface with misleading remote semantics is not a good abstraction merely because it hides a concrete class.

#### Trade-offs

Choose the mechanism that protects the real invariant or variation; composition often combines the benefits with less hierarchy coupling.

---

### 🔵 1.5 **(M)** Difference between encapsulation and abstraction?

#### Interview-ready answer

Encapsulation controls access to representation and preserves invariants. Abstraction presents a useful conceptual contract while omitting irrelevant implementation detail. Private fields alone provide access restriction, not necessarily a good abstraction: a class can still expose low-level operations that force callers to understand its internal protocol.

#### Brief explanation

Protect the representation and the protocol together. An Order that exposes private fields but requires callers to call RecalculateTotal after changing a line still leaks its mutation protocol. Expose one operation that validates and commits a complete transition. At boundaries, validate DTOs before constructing the object so invalid external state cannot bypass ordinary methods.

**Sources:** [Domain models and invariants](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model)

#### Practical example

The explained code under question 1.1 in this section provides the relevant mechanism: OrderLine validates before assignment and exposes immutable values. Order owns membership and exposes a wrapper rather than the List itself. AddLine rejects mutation after confirmation; Confirm validates the cross-field state before committing. A line with quantity 2 and unit price 125 contributes 250 to Total. The view is live, not a snapshot, and the type assumes externally serialized use; persistence concurrency and multi-currency rules are outside this example.

#### Follow-up questions and answers

##### 🟣 Can you have one without the other?

Yes. A class with private storage and many storage-shaped setters can encapsulate representation poorly abstracting behavior. A stateless conversion function can provide a useful abstraction without owning mutable state. Good domain objects usually combine both.

##### 🟣 Give an example where encapsulation without abstraction causes pain.

A connection wrapper hides its socket but exposes SetHeader, WriteBytes, Flush, and ReadStatus in a required sequence. Every caller must reconstruct the protocol. A SendRequest operation with documented timeout, ownership, and result semantics better captures the caller's task.

#### Edge cases

Private fields do not protect against reflection/unsafe access or a serializer deliberately configured to bypass validation.

#### Trade-offs

Strong encapsulation reduces caller coordination; extra wrappers are worthwhile only when they preserve a meaningful guarantee.

---

### 🔵 1.6 **(M)** Difference between inheritance and composition?

#### Interview-ready answer

Inheritance creates a subtype that must satisfy the base contract and shares implementation through the hierarchy. Composition assembles an object from collaborators and varies behavior by replacing them. Composition usually makes independent variation and testing easier; inheritance is appropriate for stable substitutability or deliberately designed framework hooks.

#### Brief explanation

Treat independent policies as collaborators with explicit ownership. A pricing policy can vary without changing gateway or notification behavior. Assemble them at the root and keep the workflow visible. Delegation forwards calls but does not automatically mean exclusive ownership; a shared injected provider remains borrowed unless the contract transfers lifetime responsibility.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Practical example

The explained code under question 1.4 in this section provides the relevant mechanism: PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Follow-up questions and answers

##### 🟣 When would you pick one over the other?

Choose inheritance when every derived instance genuinely supports the base behavior and the extension contract is stable. Choose composition for payment providers, retry policies, pricing rules, and other independent axes of variation. Do not inherit only to borrow two helper methods.

##### 🟣 What signals tell you inheritance is wrong?

Watch for NotSupportedException overrides, downcasts, protected mutable fields, subtype checks in clients, unrelated features breaking after base changes, and subclasses overriding most behavior. These suggest reuse without substitutability or several variation axes tangled into one hierarchy.

#### Edge cases

Avoid a collaborator for every trivial helper; fragmented pass-through objects can be harder to maintain than a cohesive concrete class.

#### Trade-offs

Composition improves independent variation/testing; stable framework lifecycle inheritance can still be appropriate.

---

### 🔵 1.7 **(M)** What is polymorphism, and how does C# implement it?

#### Interview-ready answer

Polymorphism lets one expression or contract work with different types or implementations. In interview terminology, overloading/operator overloading is often called compile-time polymorphism, while virtual overrides and interface implementations provide runtime subtype polymorphism. Generics also provide parametric polymorphism, so the two-kind classification is useful but incomplete.

#### Brief explanation

A call has two distinct decisions: select the member/signature from static types, then select a virtual/interface implementation using the runtime receiver. New hiding introduces a separate member rather than replacing the inherited virtual slot. JIT devirtualization can remove dispatch overhead while preserving this behavior. Dynamic binding is a separate runtime-binding mechanism.

**Sources:** [C# polymorphism](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/polymorphism) · [Override and covariant returns](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;

public class Report
{
    public virtual string Format() => "Base format";
    public string Describe() => "Report";
}
public sealed class AuditReport : Report
{
    public override string Format() => "Audit format";
    public new string Describe() => "AuditReport";
}
public static class DispatchExample
{
    public static void Run()
    {
        Report report = new AuditReport();
        Console.WriteLine(report.Format());   // Audit format
        Console.WriteLine(report.Describe()); // Report
        Console.WriteLine(((AuditReport)report).Describe()); // AuditReport
    }
}
```

##### How this code relates to the answer

Format replaces the inherited virtual slot, so the runtime AuditReport implementation runs through a Report reference. Describe is hidden, not overridden, so the static Report view selects Report.Describe. The cast changes the static view and is safe here because construction is shown; it does not create a new object. This demonstrates dispatch, not a recommendation to hide members in a public API.

#### Follow-up questions and answers

##### 🟣 What are the two kinds of polymorphism?

The commonly expected answer is static/compile-time and dynamic/runtime polymorphism. Clarify that this is an interview classification rather than an exhaustive type-theory taxonomy; generic parametric polymorphism is another important category.

##### 🟣 How does each resolve at runtime?

Ordinary overload resolution chooses a signature at compile time from static argument types. Runtime virtual/interface dispatch chooses an implementation for that signature using the receiver's runtime type. Dynamic binding is a separate exception that defers binding; JIT devirtualization can optimize dispatch without changing semantics.

#### Edge cases

Return type alone does not distinguish ordinary overloads; hidden members can surprise callers holding a base reference.

#### Trade-offs

Use override for substitution and new only for intentional hiding with documented static-view behavior.

---

### 🔵 1.8 **(M)** Difference between method overloading and method overriding?

#### Interview-ready answer

Overloading defines multiple members with the same name but different parameter signatures. Overriding replaces an inherited virtual or abstract implementation while preserving its contract. Return type alone does not distinguish ordinary overloads. The compiler chooses an overload first, then virtual dispatch can choose an override of that selected member.

#### Brief explanation

A call has two distinct decisions: select the member/signature from static types, then select a virtual/interface implementation using the runtime receiver. New hiding introduces a separate member rather than replacing the inherited virtual slot. JIT devirtualization can remove dispatch overhead while preserving this behavior. Dynamic binding is a separate runtime-binding mechanism.

**Sources:** [C# polymorphism](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/polymorphism) · [Override and covariant returns](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override)

#### Practical example

The explained code under question 1.7 in this section provides the relevant mechanism: Format replaces the inherited virtual slot, so the runtime AuditReport implementation runs through a Report reference. Describe is hidden, not overridden, so the static Report view selects Report.Describe. The cast changes the static view and is safe here because construction is shown; it does not create a new object. This demonstrates dispatch, not a recommendation to hide members in a public API.

#### Follow-up questions and answers

##### 🟣 Which is compile-time and which is runtime?

Ordinary overload resolution is compile-time; overriding dispatch is runtime. A virtual overloaded method involves both stages. Calls through dynamic can defer overload binding, so qualify the usual answer rather than saying all overload selection is always compile-time.

#### Edge cases

Return type alone does not distinguish ordinary overloads; hidden members can surprise callers holding a base reference.

#### Trade-offs

Use override for substitution and new only for intentional hiding with documented static-view behavior.

---

### 🔵 1.9 **(M)** Difference between association, aggregation, and composition?

#### Interview-ready answer

Association means objects collaborate or reference each other. Aggregation is a whole/part relationship with independently meaningful part lifetimes. Composition expresses stronger ownership of parts by a whole. These are modeling distinctions, not C# memory-management keywords: a reference field does not automatically establish exclusive ownership or disposal responsibility.

#### Brief explanation

Specify borrowed, owned, transferred, and retained references. The owner must wait for relevant asynchronous work before disposal, while borrowers must not end the shared resource's lifetime. Subscription tokens, leases, and operation-specific streams can be owned by a consumer even when the underlying provider is borrowed. Make this visible in documentation and scope structure.

**Sources:** [Dispose implementation and ownership](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/implementing-dispose)

#### Code example

Contract/coordinator excerpt. Requires Microsoft.Extensions.DependencyInjection and a registered scoped IScopedImport implementation; the host owns the container.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
using Microsoft.Extensions.DependencyInjection;

public interface IScopedImport
{
    Task RunAsync(CancellationToken cancellationToken);
}
public sealed class ImportCoordinator
{
    private readonly IServiceScopeFactory _scopes;
    public ImportCoordinator(IServiceScopeFactory scopes) =>
        _scopes = scopes ?? throw new ArgumentNullException(nameof(scopes));
    public async Task RunOnceAsync(CancellationToken cancellationToken)
    {
        await using var scope = _scopes.CreateAsyncScope();
        var import = scope.ServiceProvider.GetRequiredService<IScopedImport>();
        await import.RunAsync(cancellationToken);
    }
}
```

##### How this code relates to the answer

The long-lived coordinator stores only the scope factory, not a scoped worker. Each operation creates an owned async scope and awaits the worker before scope disposal, preventing ordinary scope escape. The container owns the resolved worker; the coordinator does not dispose it separately. Concurrent calls create separate scopes, while shutdown must still await/cancel outstanding operations.

#### Follow-up questions and answers

##### 🟣 How do lifetimes differ between them?

An associated or aggregated collaborator can outlive the consumer. A composed part's logical lifecycle is controlled by its owner. In managed code, physical collection follows reachability, not UML arrows; resource disposal and aliasing must be documented explicitly.

#### Edge cases

Passing a disposable does not transfer ownership; a shared reference is not permission for multiple independent disposers.

#### Trade-offs

One explicit owner is simplest; reference-counted leases can support sharing but add synchronization and failure complexity.

---

### 🔵 1.10 **(M)** Difference between an is-a and a has-a relationship?

#### Interview-ready answer

Is-a describes substitutable specialization; has-a describes collaboration or containment. An application service has a gateway rather than being a gateway. Taxonomic resemblance is insufficient for is-a: the derived object must preserve all behavior clients are entitled to rely on.

#### Brief explanation

Treat independent policies as collaborators with explicit ownership. A pricing policy can vary without changing gateway or notification behavior. Assemble them at the root and keep the workflow visible. Delegation forwards calls but does not automatically mean exclusive ownership; a shared injected provider remains borrowed unless the contract transfers lifetime responsibility.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Practical example

The explained code under question 1.4 in this section provides the relevant mechanism: PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Follow-up questions and answers

##### 🟣 Where does is-a break down in real systems?

It breaks when business categories change independently of behavior or subtypes reject base operations. A read-only store is not a writable store if Save must fail. Model capabilities separately and compose policies instead of encoding every business label as a subclass.

#### Edge cases

Avoid a collaborator for every trivial helper; fragmented pass-through objects can be harder to maintain than a cohesive concrete class.

#### Trade-offs

Composition improves independent variation/testing; stable framework lifecycle inheritance can still be appropriate.

---

### Quick Revision

#### 30-second answer

OOP combines state and behavior behind meaningful contracts. Use encapsulation for invariants, abstraction for consumer intent, and polymorphism for interchangeable behavior. Inheritance requires substitution; composition handles independent variation. Distinguish business identity from reference identity, and use functions or data pipelines when objects add no useful lifecycle or rule boundary.

#### Common interview traps

- A class declaration does not guarantee encapsulation or good modeling; public setters can expose the same procedural coordination problem.
- Database-generated IDs can be absent before persistence; default IDs must not make all new entities accidentally equal.
- An interface with misleading remote semantics is not a good abstraction merely because it hides a concrete class.
- Private fields do not protect against reflection/unsafe access or a serializer deliberately configured to bypass validation.

---

## 2. Encapsulation & Abstraction

### 🔵 2.1 **(J)** What is encapsulation? Why does it matter?

#### Interview-ready answer

Encapsulation keeps representation and mutation under a type's control. It makes the type responsible for preserving its invariants and allows internal storage to change without rewriting clients. An order should expose AddLine and Confirm rather than a replaceable List and public Status setter that allow callers to bypass its rules.

#### Brief explanation

Protect the representation and the protocol together. An Order that exposes private fields but requires callers to call RecalculateTotal after changing a line still leaks its mutation protocol. Expose one operation that validates and commits a complete transition. At boundaries, validate DTOs before constructing the object so invalid external state cannot bypass ordinary methods.

**Sources:** [Domain models and invariants](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.Linq;

public sealed class OrderLine
{
    public string Sku { get; }
    public int Quantity { get; }
    public decimal UnitPrice { get; }
    public OrderLine(string sku, int quantity, decimal unitPrice)
    {
        if (string.IsNullOrWhiteSpace(sku)) throw new ArgumentException("SKU required", nameof(sku));
        if (quantity <= 0) throw new ArgumentOutOfRangeException(nameof(quantity));
        if (unitPrice < 0) throw new ArgumentOutOfRangeException(nameof(unitPrice));
        (Sku, Quantity, UnitPrice) = (sku, quantity, unitPrice);
    }
}
public sealed class Order
{
    private readonly List<OrderLine> _lines = new();
    private readonly ReadOnlyCollection<OrderLine> _view;
    public Guid Id { get; }
    public bool IsConfirmed { get; private set; }
    public IReadOnlyList<OrderLine> Lines => _view;
    public decimal Total => _lines.Sum(x => x.UnitPrice * x.Quantity);
    public Order(Guid id)
    {
        if (id == Guid.Empty) throw new ArgumentException("ID required", nameof(id));
        Id = id;
        _view = _lines.AsReadOnly();
    }
    public void AddLine(OrderLine line)
    {
        ArgumentNullException.ThrowIfNull(line);
        if (IsConfirmed) throw new InvalidOperationException("Order already confirmed");
        _lines.Add(line);
    }
    public void Confirm()
    {
        if (IsConfirmed) throw new InvalidOperationException("Order already confirmed");
        if (_lines.Count == 0) throw new InvalidOperationException("At least one line required");
        IsConfirmed = true;
    }
}
```

##### How this code relates to the answer

OrderLine validates before assignment and exposes immutable values. Order owns membership and exposes a wrapper rather than the List itself. AddLine rejects mutation after confirmation; Confirm validates the cross-field state before committing. A line with quantity 2 and unit price 125 contributes 250 to Total. The view is live, not a snapshot, and the type assumes externally serialized use; persistence concurrency and multi-currency rules are outside this example.

#### Edge cases

Private fields do not protect against reflection/unsafe access or a serializer deliberately configured to bypass validation.

#### Trade-offs

Strong encapsulation reduces caller coordination; extra wrappers are worthwhile only when they preserve a meaningful guarantee.

---

### 🔵 2.2 **(M)** What are access modifiers, and when would you use each?

#### Interview-ready answer

Use private for implementation details, internal for assembly collaboration, public for supported consumer contracts, and protected for intentional subclass hooks. Protected internal permits same-assembly access OR derived access; private protected requires derived access within the same assembly. Choose the narrowest useful surface and remember public/protected APIs become compatibility commitments.

#### Brief explanation

Accessibility is a supported-use boundary, not a security sandbox. Keep representation private, assembly collaboration internal, and extension hooks protected only when designed for external subclass authors. Public members of an internal type remain constrained by the containing type's accessibility. Top-level types default to internal, while ordinary class members default to private.

**Sources:** [C# access modifiers](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/access-modifiers)

#### Follow-up questions and answers

##### 🟣 What's the difference between `internal`, `private`, and `protected`?

Private restricts access to the declaring type and its nested-type relationships. Internal allows access within the assembly, plus explicitly granted friend assemblies. Protected allows access from derived types subject to protected receiver rules, not arbitrary access to every base instance.

#### Edge cases

Protected access has receiver restrictions; protected internal is a union, private protected an intersection. File-local types are another option for source-file isolation.

#### Trade-offs

A narrow API is easier to evolve; expanding public/protected surface commits you to compatibility testing.

---

### 🔵 2.3 **(M)** What is an invariant? How do you protect one?

#### Interview-ready answer

An invariant is a condition that must hold whenever an object is observably valid, such as positive line quantities or matching currency across an order. Validate construction, encapsulate mutation, and update related state atomically. An invariant spanning several fields is not protected by independently validating each setter.

#### Brief explanation

Validate all relevant inputs before changing state, then apply the transition as one logical operation. For a confirmed order, both nonempty lines and valid quantities must hold. In-memory encapsulation protects ordinary callers; persistence transactions and optimistic concurrency protect competing writers. Boundary DTO validation is additional defense, not a replacement for the domain rule.

**Sources:** [Domain models and invariants](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model)

#### Practical example

The explained code under question 2.1 in this section provides the relevant mechanism: OrderLine validates before assignment and exposes immutable values. Order owns membership and exposes a wrapper rather than the List itself. AddLine rejects mutation after confirmation; Confirm validates the cross-field state before committing. A line with quantity 2 and unit price 125 contributes 250 to Total. The view is live, not a snapshot, and the type assumes externally serialized use; persistence concurrency and multi-currency rules are outside this example.

#### Edge cases

Constructor checks can be bypassed by some materialization paths; required/init/nullability do not enforce arbitrary business rules.

#### Trade-offs

Use exceptions for programmer misuse or an explicit result for expected rejection; keep one authoritative rule implementation.

---

### 🔵 2.4 **(S)** How do you design a class so it can never enter an invalid state?

#### Interview-ready answer

Make valid construction and controlled transitions the only ordinary application paths. Require essential data, validate before committing changes, prevent representation leaks, and avoid publishing this during construction. The word never is bounded by the trust model: reflection, serializers, persistence corruption, and unsafe code can bypass ordinary APIs, so validate those boundaries too.

#### Brief explanation

Validate all relevant inputs before changing state, then apply the transition as one logical operation. For a confirmed order, both nonempty lines and valid quantities must hold. In-memory encapsulation protects ordinary callers; persistence transactions and optimistic concurrency protect competing writers. Boundary DTO validation is additional defense, not a replacement for the domain rule.

**Sources:** [Domain models and invariants](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model)

#### Practical example

The explained code under question 2.1 in this section provides the relevant mechanism: OrderLine validates before assignment and exposes immutable values. Order owns membership and exposes a wrapper rather than the List itself. AddLine rejects mutation after confirmation; Confirm validates the cross-field state before committing. A line with quantity 2 and unit price 125 contributes 250 to Total. The view is live, not a snapshot, and the type assumes externally serialized use; persistence concurrency and multi-currency rules are outside this example.

#### Follow-up questions and answers

##### 🟣 What if deserialization bypasses the constructor?

Deserialize into a boundary DTO, validate it, and call the domain factory. Alternatively use a carefully tested converter that delegates to that factory. Nullable annotations and required members alone do not enforce all domain invariants or cross-field constraints.

##### 🟣 What if an ORM needs to set properties?

First check constructor binding, private setters, backing fields, and value conversions supported by the ORM. If materialization bypasses business methods, test rehydration and stored-data constraints. Use a separate persistence model when framework requirements would weaken the domain contract.

#### Edge cases

Constructor checks can be bypassed by some materialization paths; required/init/nullability do not enforce arbitrary business rules.

#### Trade-offs

Use exceptions for programmer misuse or an explicit result for expected rejection; keep one authoritative rule implementation.

---

### 🔵 2.5 **(S)** Why do mutable collections exposed via properties break encapsulation?

#### Interview-ready answer

They let callers add, remove, replace, or mutate elements without invoking the owner's rules. A getter-only List is still mutable, and IReadOnlyList only restricts that reference's API. Encapsulation requires controlling both the container and the mutability/aliasing of its elements.

#### Brief explanation

A safe collection surface must address container mutation, element mutation, and input aliases. AsReadOnly prevents direct list mutation through the wrapper but reflects later owner updates. A snapshot isolates membership at a point in time, yet mutable elements can still be shared. Decide the exact observation contract and copy deeply enough or use immutable elements.

**Sources:** [Record equality and shallow copying](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record)

#### Practical example

The explained code under question 2.1 in this section provides the relevant mechanism: OrderLine validates before assignment and exposes immutable values. Order owns membership and exposes a wrapper rather than the List itself. AddLine rejects mutation after confirmation; Confirm validates the cross-field state before committing. A line with quantity 2 and unit price 125 contributes 250 to Total. The view is live, not a snapshot, and the type assumes externally serialized use; persistence concurrency and multi-currency rules are outside this example.

#### Follow-up questions and answers

##### 🟣 How would you expose a collection safely?

Use a read-only wrapper for a live view or an owned immutable snapshot for isolation. Keep mutation behind domain methods. Do not return the underlying List typed as IReadOnlyList if a caller can cast it back; a wrapper or immutable copy gives a stronger boundary.

##### 🟣 What about a mutable object member?

A read-only property still exposes the same mutable object. Return an immutable value, a defensive deep-enough copy, or a narrow read-only projection. Define whether updates must go through the aggregate and avoid assuming a shallow collection copy isolates its elements.

#### Edge cases

Returning a List as IReadOnlyList still allows a cast back to List; read-only is not deeply immutable.

#### Trade-offs

Live views avoid repeated copying; immutable snapshots simplify sharing at allocation/copy cost.

---

### 🔵 2.6 **(S)** What is a leaky abstraction? Give an example.

#### Interview-ready answer

An abstraction leaks when callers must understand hidden implementation details to use it correctly. A repository-shaped interface backed by HTTP leaks if callers must guess that Get can time out, return stale data, or complete remotely after local cancellation. Expose relevant failure and ownership semantics instead of pretending the operation is local.

#### Brief explanation

An abstraction should hide incidental mechanics, not essential effects. A remote repository must expose deadlines, consistency, and unknown completion so callers can recover correctly. Translate provider DTOs/errors at the adapter while keeping the consumer contract honest. Review casts, call-order rituals, and implementation-specific flags as evidence of leakage.

**Sources:** [Retry safety and failure boundaries](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry) · [Idempotent effects](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record ReserveRequest(string OperationKey, string Sku, int Quantity);
public enum ReservationOutcome { Accepted, Rejected, Unknown }
public sealed record ReservationResult(ReservationOutcome Outcome, string? ReservationId);
public interface IInventoryClient
{
    Task<ReservationResult> ReserveAsync(ReserveRequest request,
        DateTimeOffset deadline, CancellationToken cancellationToken);
    Task<ReservationResult> GetStatusAsync(string operationKey,
        DateTimeOffset deadline, CancellationToken cancellationToken);
}
```

##### How this code relates to the answer

The contract includes a stable logical operation key, deadline, cancellation, and an Unknown outcome. If a response is lost after reservation, callers reconcile by key or retry under the documented idempotency protocol rather than inventing a new operation. This is a contract excerpt, not an implemented transport: validation, authentication, bounded retries, key retention, and durable server deduplication must be implemented and tested by the adapter/server.

#### Follow-up questions and answers

##### 🟣 How would you detect one in code review?

Look for provider-specific flags, casts, required call sequences, database exceptions escaping generic contracts, undocumented lazy I/O, and consumers inspecting implementation types. Ask whether a second implementation can satisfy the same documented behavior without caller changes.

##### 🟣 When is a "leaky" abstraction acceptable?

When the detail is a real part of the caller's decision, such as streaming ownership, transaction scope, latency, or consistency. Document it explicitly. A useful abstraction hides incidental mechanisms, not essential costs or failure modes.

#### Edge cases

Canceling a wait does not prove server cancellation; retrying a write can duplicate effects without a stable logical key.

#### Trade-offs

Remote services centralize ownership but add latency/availability cost; local libraries avoid network failure but couple versions.

---

### 🔵 2.7 **(S)** What is the difference between hiding implementation details and hiding behavior?

#### Interview-ready answer

Hide storage layout, provider mechanics, and algorithms when callers need not depend on them. Do not hide observable behavior such as side effects, remote I/O, cancellation, ownership, or consistency. A property that silently performs a network request can be implementation-hidden yet behaviorally misleading.

#### Brief explanation

An abstraction should hide incidental mechanics, not essential effects. A remote repository must expose deadlines, consistency, and unknown completion so callers can recover correctly. Translate provider DTOs/errors at the adapter while keeping the consumer contract honest. Review casts, call-order rituals, and implementation-specific flags as evidence of leakage.

**Sources:** [Retry safety and failure boundaries](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry) · [Idempotent effects](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer)

#### Practical example

The explained code under question 2.6 in this section provides the relevant mechanism: The contract includes a stable logical operation key, deadline, cancellation, and an Unknown outcome. If a response is lost after reservation, callers reconcile by key or retry under the documented idempotency protocol rather than inventing a new operation. This is a contract excerpt, not an implemented transport: validation, authentication, bounded retries, key retention, and durable server deduplication must be implemented and tested by the adapter/server.

#### Follow-up questions and answers

##### 🟣 Which breaks encapsulation more often in practice?

There is no universal frequency ranking. Representation leaks allow direct invalid mutation; hidden behavioral protocols force clients to manipulate or infer internal state. In reviews, inspect both aliasing and undocumented effects rather than claiming one always dominates.

#### Edge cases

Canceling a wait does not prove server cancellation; retrying a write can duplicate effects without a stable logical key.

#### Trade-offs

Remote services centralize ownership but add latency/availability cost; local libraries avoid network failure but couple versions.

---

### 🔵 2.8 **(S)** What is a god object? What problems does it cause?

#### Interview-ready answer

A god object centralizes unrelated rules, orchestration, persistence, communication, and state. Changes for different reasons collide in one type, tests require many collaborators, and its lifecycle becomes difficult to reason about. Size is a symptom, not the definition; responsibility and change coupling are the decisive evidence.

#### Brief explanation

Use business ownership and change history to find responsibility clusters. Pricing, storage, and email presentation can change independently, while an order's related state transitions belong together. Keep a use-case coordinator explicit after extracting policies. A dependency bag or service locator reduces constructor length without reducing actual responsibility or coupling.

**Sources:** [DI lifetimes and disposal guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;

public interface IDiscountPolicy
{
    decimal Calculate(decimal subtotal);
}
public sealed class PercentageDiscount : IDiscountPolicy
{
    private readonly decimal _rate;
    public PercentageDiscount(decimal rate)
    {
        if (rate < 0 || rate > 1) throw new ArgumentOutOfRangeException(nameof(rate));
        _rate = rate;
    }
    public decimal Calculate(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        return subtotal * _rate;
    }
}
public sealed class PricingService
{
    private readonly IDiscountPolicy _discount;
    public PricingService(IDiscountPolicy discount) =>
        _discount = discount ?? throw new ArgumentNullException(nameof(discount));
    public decimal Net(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        decimal discount = _discount.Calculate(subtotal);
        if (discount < 0 || discount > subtotal)
            throw new InvalidOperationException("Policy violated discount contract");
        return subtotal - discount;
    }
}
```

##### How this code relates to the answer

PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Follow-up questions and answers

##### 🟣 How would you recognize one before it's too late?

Track constructor dependency growth, unrelated method clusters, fields used by only subsets of methods, frequent multi-team edits, and tests requiring large setup. Review the history of changes and ask whether different policies have independent owners and release pressures.

#### Edge cases

Line counts and dependency counts are warning signals, not automatic proof of SRP violations.

#### Trade-offs

Extract cohesive behavior with its data; avoid turning one readable workflow into dozens of pass-through services.

---

### 🔵 2.9 **(S)** What is an anemic domain model?

#### Interview-ready answer

An anemic domain model contains mostly mutable data while business rules live in external services. It is problematic when a complex domain claims to use rich modeling but permits invalid states and duplicates rules. It is not automatically wrong: a transaction-script application with simple CRUD may intentionally use data-oriented DTOs.

#### Brief explanation

Keep local business decisions with the state/invariant owner. Application handlers coordinate loading, persistence, and external effects; infrastructure adapters translate mechanisms. A domain service handles a meaningful rule that spans concepts without a natural single owner. Simple CRUD can deliberately use transaction scripts without pretending to be a rich domain model.

**Sources:** [Domain models and invariants](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model)

#### Practical example

The explained code under question 2.1 in this section provides the relevant mechanism: OrderLine validates before assignment and exposes immutable values. Order owns membership and exposes a wrapper rather than the List itself. AddLine rejects mutation after confirmation; Confirm validates the cross-field state before committing. A line with quantity 2 and unit price 125 contributes 250 to Total. The view is live, not a snapshot, and the type assumes externally serialized use; persistence concurrency and multi-currency rules are outside this example.

#### Follow-up questions and answers

##### 🟣 When is it appropriate?

For straightforward CRUD, reporting, integration payloads, and workflows with little domain behavior, simple records plus application functions can be clearer. Validate boundaries and keep persistence/transport concerns explicit rather than adding artificial behavior to every DTO.

##### 🟣 When is it a smell?

When rules are repeated across handlers, callers coordinate multi-field changes, and entities can be mutated into invalid states. Move local invariants and transitions into domain types while leaving external I/O and workflow coordination in application services.

#### Edge cases

Moving every rule into entities can wrongly pull HTTP/database work into the domain; data-only DTOs are not automatically a smell.

#### Trade-offs

Use rich modeling for complex rules and simpler data/functions for simple workflows; avoid dogmatic uniformity.

---

### 🔵 2.10 **(L)** How would you decide whether a class has too many responsibilities?

#### Interview-ready answer

Use change history and business ownership rather than a line-count threshold. Group methods by the state and collaborators they use, identify independent reasons to change, and trace one real feature modification. Split at cohesive policy boundaries; do not merely hide fifteen dependencies behind a service locator or a parameter bundle.

#### Brief explanation

Use business ownership and change history to find responsibility clusters. Pricing, storage, and email presentation can change independently, while an order's related state transitions belong together. Keep a use-case coordinator explicit after extracting policies. A dependency bag or service locator reduces constructor length without reducing actual responsibility or coupling.

**Sources:** [DI lifetimes and disposal guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines)

#### Practical example

The explained code under question 2.8 in this section provides the relevant mechanism: PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Edge cases

Line counts and dependency counts are warning signals, not automatic proof of SRP violations.

#### Trade-offs

Extract cohesive behavior with its data; avoid turning one readable workflow into dozens of pass-through services.

---

### 🔵 2.11 **(A)** How do you balance encapsulation against framework and ORM requirements that force public setters?

#### Interview-ready answer

Challenge the premise before weakening the domain: many modern ORMs support private setters, constructors, and fields. If a framework genuinely requires public mutation, confine that model to an adapter/persistence layer and map to validated domain objects. Evaluate mapping cost and complexity against the correctness cost of exposing unrestricted mutation everywhere.

#### Brief explanation

Check actual mapping capabilities before exposing setters. EF Core supports backing fields and parameterized constructors for mapped scalar properties, while navigation binding and lazy proxies have constraints. Field materialization can bypass business mutation methods, so validate stored-state assumptions and integration-test rehydration. Separate models when persistence shape materially distorts the domain.

**Sources:** [EF Core constructor binding](https://learn.microsoft.com/en-us/ef/core/modeling/constructors) · [EF Core backing fields](https://learn.microsoft.com/en-us/ef/core/modeling/backing-field)

#### Code example

Entity/configuration excerpt requiring Microsoft.EntityFrameworkCore. The host supplies a DbContext/provider and applies AccountMapping; navigation/proxy mapping is not demonstrated.

```csharp
using System;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;

public sealed class Account
{
    public Guid Id { get; private set; }
    public string Name { get; private set; }
    public Account(Guid id, string name)
    {
        if (id == Guid.Empty) throw new ArgumentException("ID required", nameof(id));
        if (string.IsNullOrWhiteSpace(name)) throw new ArgumentException("Name required", nameof(name));
        (Id, Name) = (id, name);
    }
}
public sealed class AccountMapping : IEntityTypeConfiguration<Account>
{
    public void Configure(EntityTypeBuilder<Account> builder)
    {
        builder.HasKey(x => x.Id);
        builder.Property(x => x.Id).ValueGeneratedNever();
        builder.Property(x => x.Name).IsRequired().HasMaxLength(200);
    }
}
```

##### How this code relates to the answer

EF Core can bind id/name to mapped scalar properties and treat private setters as mapped writable properties. No public setter or parameterless constructor is introduced. ValueGeneratedNever matches the domain-owned nonempty ID policy. IsRequired/HasMaxLength are persistence constraints, not a complete whitespace/domain validator. Apply the configuration in a real DbContext and test materialization with the actual provider.

#### Edge cases

Private setters do not prove loaded data is valid; legacy rows and partial graphs can violate assumptions.

#### Trade-offs

One model reduces mapping; separate models isolate evolution but add translation, allocation, and correctness work.

---

### Quick Revision

#### 30-second answer

Encapsulation protects both representation and valid transitions; abstraction exposes useful intent. Validate construction and boundary data, control mutation, and avoid mutable aliases. Read-only views are not deep immutability. Split responsibilities by real change reasons, and use ORM-supported mapping or separate persistence models rather than weakening every domain type.

#### Common interview traps

- Private fields do not protect against reflection/unsafe access or a serializer deliberately configured to bypass validation.
- Protected access has receiver restrictions; protected internal is a union, private protected an intersection. File-local types are another option for source-file isolation.
- Constructor checks can be bypassed by some materialization paths; required/init/nullability do not enforce arbitrary business rules.
- Returning a List as IReadOnlyList still allows a cast back to List; read-only is not deeply immutable.

---

## 3. Inheritance & Polymorphism

### 🔵 3.1 **(J)** What is inheritance? When is it appropriate?

#### Interview-ready answer

Inheritance derives a specialized type from a base type and reuses or overrides its members. It is appropriate when substitutability is real and the base intentionally supports extension. It is not the default mechanism for code reuse; composition avoids coupling unrelated capabilities to one parent lifecycle.

#### Brief explanation

Treat independent policies as collaborators with explicit ownership. A pricing policy can vary without changing gateway or notification behavior. Assemble them at the root and keep the workflow visible. Delegation forwards calls but does not automatically mean exclusive ownership; a shared injected provider remains borrowed unless the contract transfers lifetime responsibility.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;

public interface IDiscountPolicy
{
    decimal Calculate(decimal subtotal);
}
public sealed class PercentageDiscount : IDiscountPolicy
{
    private readonly decimal _rate;
    public PercentageDiscount(decimal rate)
    {
        if (rate < 0 || rate > 1) throw new ArgumentOutOfRangeException(nameof(rate));
        _rate = rate;
    }
    public decimal Calculate(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        return subtotal * _rate;
    }
}
public sealed class PricingService
{
    private readonly IDiscountPolicy _discount;
    public PricingService(IDiscountPolicy discount) =>
        _discount = discount ?? throw new ArgumentNullException(nameof(discount));
    public decimal Net(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        decimal discount = _discount.Calculate(subtotal);
        if (discount < 0 || discount > subtotal)
            throw new InvalidOperationException("Policy violated discount contract");
        return subtotal - discount;
    }
}
```

##### How this code relates to the answer

PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Edge cases

Avoid a collaborator for every trivial helper; fragmented pass-through objects can be harder to maintain than a cohesive concrete class.

#### Trade-offs

Composition improves independent variation/testing; stable framework lifecycle inheritance can still be appropriate.

---

### 🔵 3.2 **(M)** What is the difference between a base class and a derived class?

#### Interview-ready answer

The base declares inherited state and behavior; the derived class extends or specializes that contract. C# allows one direct class base and multiple interface contracts. Constructors are not inherited, and private base state is not directly accessible to derived code even though it remains part of the instance.

#### Brief explanation

A call has two distinct decisions: select the member/signature from static types, then select a virtual/interface implementation using the runtime receiver. New hiding introduces a separate member rather than replacing the inherited virtual slot. JIT devirtualization can remove dispatch overhead while preserving this behavior. Dynamic binding is a separate runtime-binding mechanism.

**Sources:** [C# polymorphism](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/polymorphism) · [Override and covariant returns](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;

public class Report
{
    public virtual string Format() => "Base format";
    public string Describe() => "Report";
}
public sealed class AuditReport : Report
{
    public override string Format() => "Audit format";
    public new string Describe() => "AuditReport";
}
public static class DispatchExample
{
    public static void Run()
    {
        Report report = new AuditReport();
        Console.WriteLine(report.Format());   // Audit format
        Console.WriteLine(report.Describe()); // Report
        Console.WriteLine(((AuditReport)report).Describe()); // AuditReport
    }
}
```

##### How this code relates to the answer

Format replaces the inherited virtual slot, so the runtime AuditReport implementation runs through a Report reference. Describe is hidden, not overridden, so the static Report view selects Report.Describe. The cast changes the static view and is safe here because construction is shown; it does not create a new object. This demonstrates dispatch, not a recommendation to hide members in a public API.

#### Edge cases

Return type alone does not distinguish ordinary overloads; hidden members can surprise callers holding a base reference.

#### Trade-offs

Use override for substitution and new only for intentional hiding with documented static-view behavior.

---

### 🔵 3.3 **(M)** What is method overriding? What does `virtual` enable?

#### Interview-ready answer

Overriding supplies a derived implementation for an inherited virtual or abstract member. Virtual enables runtime dispatch through the base contract; override preserves the virtual slot rather than creating an unrelated hidden member. Clients can hold a base reference and still execute the derived override.

#### Brief explanation

A call has two distinct decisions: select the member/signature from static types, then select a virtual/interface implementation using the runtime receiver. New hiding introduces a separate member rather than replacing the inherited virtual slot. JIT devirtualization can remove dispatch overhead while preserving this behavior. Dynamic binding is a separate runtime-binding mechanism.

**Sources:** [C# polymorphism](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/polymorphism) · [Override and covariant returns](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override)

#### Practical example

The explained code under question 3.2 in this section provides the relevant mechanism: Format replaces the inherited virtual slot, so the runtime AuditReport implementation runs through a Report reference. Describe is hidden, not overridden, so the static Report view selects Report.Describe. The cast changes the static view and is safe here because construction is shown; it does not create a new object. This demonstrates dispatch, not a recommendation to hide members in a public API.

#### Edge cases

Return type alone does not distinguish ordinary overloads; hidden members can surprise callers holding a base reference.

#### Trade-offs

Use override for substitution and new only for intentional hiding with documented static-view behavior.

---

### 🔵 3.4 **(M)** Difference between `virtual`, `abstract`, `override`, `sealed`, and `new`?

#### Interview-ready answer

Virtual provides an overridable implementation; abstract requires an implementation in a concrete subtype; override replaces an inherited virtual slot; sealed prevents derivation or further overriding; new explicitly hides an inherited member. Hiding and overriding differ because hidden-member selection depends on the compile-time receiver type.

#### Brief explanation

A call has two distinct decisions: select the member/signature from static types, then select a virtual/interface implementation using the runtime receiver. New hiding introduces a separate member rather than replacing the inherited virtual slot. JIT devirtualization can remove dispatch overhead while preserving this behavior. Dynamic binding is a separate runtime-binding mechanism.

**Sources:** [C# polymorphism](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/polymorphism) · [Override and covariant returns](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override)

#### Practical example

The explained code under question 3.2 in this section provides the relevant mechanism: Format replaces the inherited virtual slot, so the runtime AuditReport implementation runs through a Report reference. Describe is hidden, not overridden, so the static Report view selects Report.Describe. The cast changes the static view and is safe here because construction is shown; it does not create a new object. This demonstrates dispatch, not a recommendation to hide members in a public API.

#### Follow-up questions and answers

##### 🟣 What happens when `new` is called through a base reference?

The base-visible member is selected. If that member is virtual, its original slot still follows its own override chain; the unrelated new member does not replace that slot. A base reference to a derived instance therefore does not automatically call the hidden derived member.

##### 🟣 When is `sealed` the right call?

Seal types that are not designed or tested for extension, and seal overrides whose invariant must not be changed further. It can enable optimization but should primarily express the supported contract. Sealing an already public extensible type can break consumers.

#### Edge cases

Return type alone does not distinguish ordinary overloads; hidden members can surprise callers holding a base reference.

#### Trade-offs

Use override for substitution and new only for intentional hiding with documented static-view behavior.

---

### 🔵 3.5 **(S)** What is the fragile base class problem?

#### Interview-ready answer

A base implementation change unexpectedly breaks derived behavior because subclasses depend on call order, protected state, or undocumented hooks. The public signatures can remain unchanged while the effective extension contract changes. The risk grows when the base calls overridable methods internally or exposes mutable representation.

#### Brief explanation

The extension contract includes hook order, invariants, and super-call expectations, not only public signatures. A base algorithm that starts calling a virtual hook twice can break subclasses without changing their code. Characterize existing implementations, keep state private, and extract independently varying behavior into a policy behind the old API.

**Sources:** [C# polymorphism](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/polymorphism) · [Override and covariant returns](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override)

#### Practical example

The explained code under question 3.1 in this section provides the relevant mechanism: PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Follow-up questions and answers

##### 🟣 How would you detect it?

Run shared contract tests across subclasses, inspect base-change regressions, and identify overrides depending on internal sequencing. Look for protected fields, super-call requirements, and derived code duplicating assumptions about the base algorithm.

##### 🟣 How would you fix it without a rewrite?

Characterize current behavior, extract one variable policy into a collaborator, and keep the existing base API as an adapter. Migrate subclasses incrementally and reduce hooks only after consumers move. Test old and new paths side by side.

#### Edge cases

Adding a virtual member can be signature-additive yet behaviorally breaking if the base starts invoking it in new situations.

#### Trade-offs

Adapters allow gradual migration; a rewrite can remove complexity but risks losing undocumented behavior and consumer compatibility.

---

### 🔵 3.6 **(S)** What does "compile-time type vs runtime type" mean?

#### Interview-ready answer

The compile-time type determines which members and overloads are available at the call site. The runtime type is the actual object's type and determines the implementation of a selected virtual/interface member. A cast can change the static view without changing the object; it does not create a different runtime instance.

#### Brief explanation

A call has two distinct decisions: select the member/signature from static types, then select a virtual/interface implementation using the runtime receiver. New hiding introduces a separate member rather than replacing the inherited virtual slot. JIT devirtualization can remove dispatch overhead while preserving this behavior. Dynamic binding is a separate runtime-binding mechanism.

**Sources:** [C# polymorphism](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/polymorphism) · [Override and covariant returns](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override)

#### Practical example

The explained code under question 3.2 in this section provides the relevant mechanism: Format replaces the inherited virtual slot, so the runtime AuditReport implementation runs through a Report reference. Describe is hidden, not overridden, so the static Report view selects Report.Describe. The cast changes the static view and is safe here because construction is shown; it does not create a new object. This demonstrates dispatch, not a recommendation to hide members in a public API.

#### Follow-up questions and answers

##### 🟣 How does it affect method dispatch?

Overload selection normally uses static argument types; virtual/interface dispatch uses the runtime receiver. Nonvirtual and hidden members are selected from the static view. Dynamic binding and constrained generic calls add nuances but do not erase the distinction.

#### Edge cases

Return type alone does not distinguish ordinary overloads; hidden members can surprise callers holding a base reference.

#### Trade-offs

Use override for substitution and new only for intentional hiding with documented static-view behavior.

---

### 🔵 3.7 **(S)** What is the Liskov Substitution Principle?

#### Interview-ready answer

A subtype must be usable wherever its base contract is expected without breaking client correctness. It must preserve accepted inputs, promised outputs, invariants, and relevant effects. Matching signatures is necessary but insufficient; a writable repository subtype that throws for every Save is not behaviorally substitutable.

#### Brief explanation

Think in consumer guarantees: accepted inputs, successful results, failures, effects, ownership, and state history. A provider that accepts only a narrower subset or disposes a borrowed input can break clients despite identical signatures. Write one reusable contract suite and execute it against each implementation. C# nullability/analyzers help, but semantic rules require tests and review.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public interface IReadDocumentStore
{
    Task<string?> ReadAsync(string key, CancellationToken cancellationToken);
}
public interface IWriteDocumentStore
{
    Task WriteAsync(string key, string content, CancellationToken cancellationToken);
}
public sealed class DocumentPublisher
{
    private readonly IWriteDocumentStore _store;
    public DocumentPublisher(IWriteDocumentStore store) =>
        _store = store ?? throw new ArgumentNullException(nameof(store));
    public Task PublishAsync(string key, string content, CancellationToken cancellationToken)
    {
        if (string.IsNullOrWhiteSpace(key)) throw new ArgumentException("Key required", nameof(key));
        ArgumentNullException.ThrowIfNull(content);
        return _store.WriteAsync(key, content, cancellationToken);
    }
}
```

##### How this code relates to the answer

The consumer requires writing explicitly. A read-only store implements only IReadDocumentStore and cannot be passed to DocumentPublisher through ordinary typed code. This removes the production equivalent of a subtype throwing from every unsupported Fly/Save operation. Contract tests must still prove each writer accepts valid inputs and preserves the documented effects; interface implementation alone does not prove LSP.

#### Follow-up questions and answers

##### 🟣 Give an example of a violation.

An IWritableStore implementation advertised as read-only throws NotSupportedException from Save although the contract promises saving valid documents. Split IReadStore and IWriteStore so clients request the capability they need rather than discover missing behavior at runtime.

##### 🟣 How would you detect a violation without reading the base class?

Exercise implementations through the same consumer-facing contract tests and inspect caller assumptions, documentation, and failure telemetry. Without any knowledge of the contract, you cannot prove LSP; observed behavior must be compared against some stated or inferred promise.

#### Edge cases

Exception subtype relationships alone do not prove compatibility; undocumented new failure conditions can break recovery.

#### Trade-offs

Split unsupported capabilities rather than throwing from valid base operations; preserve guarantees when adding stronger behavior.

---

### 🔵 3.8 **(S)** Can a derived class strengthen preconditions? Weaken postconditions?

#### Interview-ready answer

Not while remaining substitutable. A subtype cannot reject inputs accepted by the base or provide less than the base promises. It may accept more inputs or give stronger guarantees, provided it preserves invariants and effects. C# does not enforce these semantic conditions automatically.

#### Brief explanation

Think in consumer guarantees: accepted inputs, successful results, failures, effects, ownership, and state history. A provider that accepts only a narrower subset or disposes a borrowed input can break clients despite identical signatures. Write one reusable contract suite and execute it against each implementation. C# nullability/analyzers help, but semantic rules require tests and review.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Practical example

The explained code under question 3.7 in this section provides the relevant mechanism: The consumer requires writing explicitly. A read-only store implements only IReadDocumentStore and cannot be passed to DocumentPublisher through ordinary typed code. This removes the production equivalent of a subtype throwing from every unsupported Fly/Save operation. Contract tests must still prove each writer accepts valid inputs and preserves the documented effects; interface implementation alone does not prove LSP.

#### Follow-up questions and answers

##### 🟣 What about throwing a more general exception?

C# permits it, but adding a broader unexpected failure can violate the behavioral contract. Exception inheritance alone does not decide compatibility: assess the documented conditions, recoverability, and caller handling. Do not silently replace a known validation outcome with arbitrary infrastructure failures.

##### 🟣 What about returning null when the base never does?

That weakens the postcondition and breaks callers relying on a non-null result. Nullable annotations can flag some mismatches, but runtime enforcement and contract tests are still needed. Model absence explicitly in the base contract if it is legitimate.

#### Edge cases

Exception subtype relationships alone do not prove compatibility; undocumented new failure conditions can break recovery.

#### Trade-offs

Split unsupported capabilities rather than throwing from valid base operations; preserve guarantees when adding stronger behavior.

---

### 🔵 3.9 **(S)** Why is calling a virtual method from a constructor dangerous?

#### Interview-ready answer

Virtual dispatch can enter a derived override before the derived constructor body establishes its invariants. The override may observe missing dependencies, publish a partially constructed object, or perform effects too early. Avoid overridable calls during construction even when a particular example happens to work.

#### Brief explanation

Default initialization, field initializers, constructor bodies, and object initializers are separate stages. A derived field initializer can run before the base constructor body, but derived constructor-body assignments are not complete when the base calls an override. Avoid publishing this or performing overridable callbacks until valid construction is complete.

**Sources:** [Constructor execution specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/classes#1511-instance-constructors) · [CA2214](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca2214)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;

public abstract class ImportJob
{
    public string Source { get; }
    protected ImportJob(string source)
    {
        if (string.IsNullOrWhiteSpace(source)) throw new ArgumentException("Source required", nameof(source));
        Source = source; // No overridable call.
    }
    public abstract int Parse(string row);
}
public sealed class CsvImportJob : ImportJob
{
    private readonly char _separator;
    public CsvImportJob(string source, char separator) : base(source)
    {
        _separator = separator;
    }
    public override int Parse(string row)
    {
        ArgumentNullException.ThrowIfNull(row);
        return row.Split(_separator).Length;
    }
}
```

##### How this code relates to the answer

The base validates only base-owned data and never dispatches into the derived object during construction. The derived body assigns its separator before Parse can be called by ordinary consumers. Parsing "sku,quantity,price" with comma returns 3 after construction. This is a dispatch/lifecycle example, not a complete CSV parser; quoted-field parsing would require a real parser.

#### Follow-up questions and answers

##### 🟣 What's the state of the derived object at that point?

Storage is zero-initialized and derived field initializers may already have run, but assignments and validation in the derived constructor body have not. It is inaccurate to say all derived fields are necessarily still null. Constructor-argument and initializer behavior must be distinguished from constructor-body completion.

##### 🟣 How would you restructure it?

Use nonvirtual construction logic and inject fully initialized collaborators. If setup is asynchronous or fallible, use a factory that returns only a ready object. An explicit Initialize phase requires an enforceable state protocol; do not simply expose a method callers can forget.

#### Edge cases

The supplied _value = 42 override can succeed; the danger is early dispatch, not an automatic null exception in every example.

#### Trade-offs

Use constructor injection/nonvirtual setup; use a factory for fallible or asynchronous readiness rather than an optional Initialize ritual.

---

### 🔵 3.10 **(S)** What is the constructor execution order in an inheritance chain?

#### Interview-ready answer

The object's storage is initially defaulted. Instance field initializers execute as part of constructor initialization, including derived initializers before the base constructor body. Constructor bodies then execute from the base toward the most derived class. Object-initializer assignments happen afterward. Distinguish these stages instead of saying every base initialization action always precedes every derived action.

#### Brief explanation

Default initialization, field initializers, constructor bodies, and object initializers are separate stages. A derived field initializer can run before the base constructor body, but derived constructor-body assignments are not complete when the base calls an override. Avoid publishing this or performing overridable callbacks until valid construction is complete.

**Sources:** [Constructor execution specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/classes#1511-instance-constructors) · [CA2214](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca2214)

#### Practical example

The explained code under question 3.9 in this section provides the relevant mechanism: The base validates only base-owned data and never dispatches into the derived object during construction. The derived body assigns its separator before Parse can be called by ordinary consumers. Parsing "sku,quantity,price" with comma returns 3 after construction. This is a dispatch/lifecycle example, not a complete CSV parser; quoted-field parsing would require a real parser.

#### Edge cases

The supplied _value = 42 override can succeed; the danger is early dispatch, not an automatic null exception in every example.

#### Trade-offs

Use constructor injection/nonvirtual setup; use a factory for fallible or asynchronous readiness rather than an optional Initialize ritual.

---

### 🔵 3.11 **(L)** When would you choose composition over inheritance?

#### Interview-ready answer

Choose composition when behavior varies independently, collaborators have different lifetimes, or the relationship is reuse rather than substitutability. Pricing, transport, retry, and serialization policies should usually be separate capabilities. Keep inheritance for stable framework extension contracts and test those contracts across implementations.

#### Brief explanation

Treat independent policies as collaborators with explicit ownership. A pricing policy can vary without changing gateway or notification behavior. Assemble them at the root and keep the workflow visible. Delegation forwards calls but does not automatically mean exclusive ownership; a shared injected provider remains borrowed unless the contract transfers lifetime responsibility.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Practical example

The explained code under question 3.1 in this section provides the relevant mechanism: PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Edge cases

Avoid a collaborator for every trivial helper; fragmented pass-through objects can be harder to maintain than a cohesive concrete class.

#### Trade-offs

Composition improves independent variation/testing; stable framework lifecycle inheritance can still be appropriate.

---

### 🔵 3.12 **(L)** What signals tell you a deep inheritance hierarchy is time to refactor?

#### Interview-ready answer

Look for override chains that require reading several ancestors, protected-state coupling, unrelated regressions, type checks, unsupported operations, and subclass combinations multiplying rapidly. Depth alone is not proof. Measure the cost of one realistic change and whether it crosses independent responsibilities.

#### Brief explanation

The extension contract includes hook order, invariants, and super-call expectations, not only public signatures. A base algorithm that starts calling a virtual hook twice can break subclasses without changing their code. Characterize existing implementations, keep state private, and extract independently varying behavior into a policy behind the old API.

**Sources:** [C# polymorphism](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/polymorphism) · [Override and covariant returns](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override)

#### Practical example

The explained code under question 3.1 in this section provides the relevant mechanism: PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Edge cases

Adding a virtual member can be signature-additive yet behaviorally breaking if the base starts invoking it in new situations.

#### Trade-offs

Adapters allow gradual migration; a rewrite can remove complexity but risks losing undocumented behavior and consumer compatibility.

---

### 🔵 3.13 **(A)** How do you modernize a deep inheritance hierarchy incrementally without a rewrite?

#### Interview-ready answer

Start with characterization and contract tests, map extension points and consumers, and extract one policy behind a collaborator. Retain old subclasses as delegating adapters while migrating a vertical slice. Compare behavior and telemetry, deprecate obsolete hooks gradually, and remove the hierarchy only when supported consumers have moved.

#### Brief explanation

Capture observable behavior before moving code, including failures, effect ordering, ownership, and concurrency. Introduce one seam behind the existing API, migrate a vertical slice, and compare results/telemetry. Keep adapters while consumers move. Separate intentional bug fixes from structural refactoring so regressions can be attributed and rolled back.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Practical example

The explained code under question 3.1 in this section provides the relevant mechanism: PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Edge cases

Characterization tests can preserve defects; label known bugs and change them deliberately with new expectations.

#### Trade-offs

Incremental migration reduces risk and preserves delivery; temporary adapters add complexity that needs an owner/removal plan.

---

### Quick Revision

#### 30-second answer

Static types choose members and ordinary overloads; runtime types choose virtual/interface implementations. Override replaces a virtual slot, while new hides a member. Subtypes must preserve behavioral guarantees. Avoid virtual calls during construction, and modernize fragile hierarchies by extracting policies behind compatibility adapters and contract tests.

#### Common interview traps

- Avoid a collaborator for every trivial helper; fragmented pass-through objects can be harder to maintain than a cohesive concrete class.
- Return type alone does not distinguish ordinary overloads; hidden members can surprise callers holding a base reference.
- Adding a virtual member can be signature-additive yet behaviorally breaking if the base starts invoking it in new situations.
- Exception subtype relationships alone do not prove compatibility; undocumented new failure conditions can break recovery.

---

## 4. Type Conversion & Pattern Matching

### 🔵 4.1 **(J)** What is upcasting? What is downcasting?

#### Interview-ready answer

Upcasting views a derived object through a base/interface contract and is normally implicit. Downcasting asks for a more specific runtime type and requires validation or a cast that can fail. Reference casts change the view, not the instance, and normally do not allocate a new object.

#### Brief explanation

A reference cast changes the view of an existing object. Pattern matching can combine a compatibility test and binding without repeating a cast. Plugin failures may involve not only a different implementation but also duplicated contract assemblies/load contexts, so inspect runtime type and assembly identity. Keep negotiation at the boundary and use a stable shared capability afterward.

**Sources:** [C# patterns](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/patterns/pattern-matching)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public interface IExportPlugin
{
    Task ExportAsync(string destination, CancellationToken cancellationToken);
}
public static class PluginBoundary
{
    public static IExportPlugin RequireExport(object plugin)
    {
        ArgumentNullException.ThrowIfNull(plugin);
        return plugin is IExportPlugin export
            ? export
            : throw new NotSupportedException("Plugin does not support export capability");
    }
}
```

##### How this code relates to the answer

The pattern checks and binds the required capability once at the plugin boundary. Business code receives IExportPlugin rather than casting to a concrete provider. Unknown types fail with an actionable unsupported-capability outcome before work begins. The host/plugin must share compatible contract assembly identity; this check does not sandbox plugin code or validate all behavioral guarantees.

#### Edge cases

Null casts to reference types remain null; as cannot perform user-defined conversions and is limited to reference/nullable targets.

#### Trade-offs

Use patterns for expected alternatives and explicit casts for proven contracts; avoid exceptions as routine feature detection.

---

### 🔵 4.2 **(M)** Difference between `is`, `as`, and an explicit cast?

#### Interview-ready answer

Is tests compatibility and can bind a pattern variable. As returns a compatible reference or nullable value, otherwise null; it cannot invoke user-defined conversions. An explicit cast expresses a required conversion and can throw, unbox, or execute a user-defined conversion depending on operand types.

#### Brief explanation

A reference cast changes the view of an existing object. Pattern matching can combine a compatibility test and binding without repeating a cast. Plugin failures may involve not only a different implementation but also duplicated contract assemblies/load contexts, so inspect runtime type and assembly identity. Keep negotiation at the boundary and use a stable shared capability afterward.

**Sources:** [C# patterns](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/patterns/pattern-matching)

#### Practical example

The explained code under question 4.1 in this section provides the relevant mechanism: The pattern checks and binds the required capability once at the plugin boundary. Business code receives IExportPlugin rather than casting to a concrete provider. Unknown types fail with an actionable unsupported-capability outcome before work begins. The host/plugin must share compatible contract assembly identity; this check does not sandbox plugin code or validate all behavioral guarantees.

#### Follow-up questions and answers

##### 🟣 When would you use each?

Use an is pattern for branching with a bound value, as when null is a meaningful failure result, and a cast when the contract guarantees compatibility or conversion is intentionally required. For numeric/text conversion, choose the relevant conversion/parsing API rather than assuming all casts are reference checks.

##### 🟣 What does each cost?

Reference checks are generally small runtime type tests without object allocation. Boxing, unboxing, user-defined conversions, and exceptions have different costs. Avoid repeating checks and casts, but profile hot paths rather than replacing a clear pattern based on folklore.

#### Edge cases

Null casts to reference types remain null; as cannot perform user-defined conversions and is limited to reference/nullable targets.

#### Trade-offs

Use patterns for expected alternatives and explicit casts for proven contracts; avoid exceptions as routine feature detection.

---

### 🔵 4.3 **(M)** Why is a downcast often a design smell?

#### Interview-ready answer

It can indicate that the abstraction omits behavior callers actually need or that a client depends on one concrete implementation. Repeated casts undermine substitutability and make new implementations fail unexpectedly. A capability interface or explicit result shape often removes the hidden assumption.

#### Brief explanation

A reference cast changes the view of an existing object. Pattern matching can combine a compatibility test and binding without repeating a cast. Plugin failures may involve not only a different implementation but also duplicated contract assemblies/load contexts, so inspect runtime type and assembly identity. Keep negotiation at the boundary and use a stable shared capability afterward.

**Sources:** [C# patterns](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/patterns/pattern-matching)

#### Practical example

The explained code under question 4.1 in this section provides the relevant mechanism: The pattern checks and binds the required capability once at the plugin boundary. Business code receives IExportPlugin rather than casting to a concrete provider. Unknown types fail with an actionable unsupported-capability outcome before work begins. The host/plugin must share compatible contract assembly identity; this check does not sandbox plugin code or validate all behavioral guarantees.

#### Follow-up questions and answers

##### 🟣 When is it legitimate?

At a narrow interoperability boundary, a known heterogeneous syntax tree, framework event payload, or validated plugin capability negotiation. Keep the check local, handle unknown types, and convert into a stable contract rather than spreading casts through business code.

#### Edge cases

Null casts to reference types remain null; as cannot perform user-defined conversions and is limited to reference/nullable targets.

#### Trade-offs

Use patterns for expected alternatives and explicit casts for proven contracts; avoid exceptions as routine feature detection.

---

### 🔵 4.4 **(S)** How does pattern matching replace type checks?

#### Interview-ready answer

Patterns combine compatibility checks, binding, and shape/value tests in one expression. They make branching over known cases clearer and avoid separate is-then-cast operations. They do not automatically improve the architecture: a central type switch can still be coupled to every implementation.

#### Brief explanation

Patterns make cases and data conditions explicit, but they do not remove design coupling. A central switch over an open provider hierarchy must be edited for new types. For a stable set of data alternatives, that can be desirable; for independently extensible behavior, dispatch through a capability is usually clearer. Keep unknown/null cases deliberate.

**Sources:** [C# patterns](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/patterns/pattern-matching)

#### Practical example

The explained code under question 4.1 in this section provides the relevant mechanism: The pattern checks and binds the required capability once at the plugin boundary. Business code receives IExportPlugin rather than casting to a concrete provider. Unknown types fail with an actionable unsupported-capability outcome before work begins. The host/plugin must share compatible contract assembly identity; this check does not sandbox plugin code or validate all behavioral guarantees.

#### Follow-up questions and answers

##### 🟣 What does it change about the design?

It makes cases and data conditions explicit, often useful for boundary mapping and closed data alternatives. It does not make an open hierarchy closed or eliminate the need to handle unknown cases. Centralize matching where the operation belongs.

##### 🟣 When would you still prefer polymorphism?

When behavior belongs to interchangeable implementations and new types should be added without editing every consumer switch. Prefer matching for operations over a stable set of data cases and polymorphism for open behavioral extension points.

#### Edge cases

Stable C# does not automatically treat an ordinary record hierarchy as closed/exhaustive; enum unnamed values also need consideration.

#### Trade-offs

Choose matching for data-case operations and polymorphism for open behavior; avoid a universal rule favoring either.

---

### 🔵 4.5 **(S)** A downcast works in tests but throws `InvalidCastException` in production. What's happening?

#### Interview-ready answer

Tests likely supplied only the expected concrete implementation while production uses another provider, proxy, plugin, or version. The declared contract never guaranteed the downcast. Capture the actual runtime type and registration path, then remove the concrete assumption instead of catching and ignoring the exception.

#### Brief explanation

A reference cast changes the view of an existing object. Pattern matching can combine a compatibility test and binding without repeating a cast. Plugin failures may involve not only a different implementation but also duplicated contract assemblies/load contexts, so inspect runtime type and assembly identity. Keep negotiation at the boundary and use a stable shared capability afterward.

**Sources:** [C# patterns](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/patterns/pattern-matching)

#### Practical example

The explained code under question 4.1 in this section provides the relevant mechanism: The pattern checks and binds the required capability once at the plugin boundary. Business code receives IExportPlugin rather than casting to a concrete provider. Unknown types fail with an actionable unsupported-capability outcome before work begins. The host/plugin must share compatible contract assembly identity; this check does not sandbox plugin code or validate all behavioral guarantees.

#### Follow-up questions and answers

##### 🟣 How would you remove the unsafe assumption?

Request the required capability through an interface, validate plugin compatibility at load time, or use a pattern with an explicit unsupported outcome. Do not turn failure into a null that later causes a less informative exception.

##### 🟣 How would you prevent it structurally?

Expose a typed capability contract and validate registrations at the composition/plugin boundary. Add contract tests with multiple implementations and an unknown type. Restrict implementation-type references in consumer assemblies with architecture tests.

#### Edge cases

Null casts to reference types remain null; as cannot perform user-defined conversions and is limited to reference/nullable targets.

#### Trade-offs

Use patterns for expected alternatives and explicit casts for proven contracts; avoid exceptions as routine feature detection.

---

### Quick Revision

#### 30-second answer

Upcasts widen the view safely; downcasts require a runtime-compatible object. Use patterns for expected alternatives and casts for proven contracts. Repeated downcasts often reveal a missing capability. At plugin boundaries, validate both capability and contract assembly identity, handle unknown implementations explicitly, and keep business code free of concrete provider assumptions.

#### Common interview traps

- Null casts to reference types remain null; as cannot perform user-defined conversions and is limited to reference/nullable targets.
- Stable C# does not automatically treat an ordinary record hierarchy as closed/exhaustive; enum unnamed values also need consideration.

---

## 5. Interface Design

### 🔵 5.1 **(M)** Difference between an interface and an abstract class?

#### Interview-ready answer

An interface describes a capability across unrelated types; an abstract class can share instance state, constructors, and implementation in one inheritance chain. Modern interfaces can contain default and static members, so saying interfaces contain no implementation is outdated. Choose based on contract ownership and shared lifecycle, not syntax length.

#### Brief explanation

A useful interface defines semantics needed by consumers, not a copy of every public member on an implementation. Modern interfaces can include default/static members but do not own per-instance fields or constructors. Explicit implementation can separate overlapping contracts without widening the class's ordinary API. Test implementations through the contract rather than assuming the compiler proves behavioral equivalence.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record OrderSummary(Guid Id, decimal Total);
public interface IOrderReader
{
    Task<OrderSummary?> FindAsync(Guid id, CancellationToken cancellationToken);
}
public interface IOrderWriter
{
    Task SaveAsync(OrderSummary order, CancellationToken cancellationToken);
}
public sealed class OrderReport
{
    private readonly IOrderReader _reader;
    public OrderReport(IOrderReader reader) =>
        _reader = reader ?? throw new ArgumentNullException(nameof(reader));
    public Task<OrderSummary?> FindAsync(Guid id, CancellationToken cancellationToken)
    {
        if (id == Guid.Empty) throw new ArgumentException("ID required", nameof(id));
        return _reader.FindAsync(id, cancellationToken);
    }
}
```

##### How this code relates to the answer

OrderReport depends only on the reading role, so write/transaction changes do not widen its dependency. Absence is explicit through a nullable summary and cancellation is propagated. Reader/writer are independent capabilities; a provider may implement both. This contract excerpt does not define a full aggregate repository or transaction protocol, and a remote implementation would need additional deadline/consistency semantics.

#### Follow-up questions and answers

##### 🟣 When would you pick one over the other?

Use an interface for provider boundaries or capabilities with multiple implementations. Use an abstract class when a stable algorithm/lifecycle genuinely needs shared state and protected hooks. Prefer composition if those hooks become an uncontrolled extension surface.

#### Edge cases

Multiple interface inheritance can create default-member conflicts; class inheritance remains single-base.

#### Trade-offs

Interfaces favor independent capabilities; abstract classes favor deliberate shared lifecycle/state, with higher extension coupling.

---

### 🔵 5.2 **(M)** When should you create an interface?

#### Interview-ready answer

Create one for a meaningful consumer contract, replaceable infrastructure, independently varying policy, or supported extension point. A second implementation is evidence, not a prerequisite: an external I/O boundary can justify an interface immediately. DTOs and immutable values usually do not need one merely for consistency.

#### Brief explanation

A useful interface defines semantics needed by consumers, not a copy of every public member on an implementation. Modern interfaces can include default/static members but do not own per-instance fields or constructors. Explicit implementation can separate overlapping contracts without widening the class's ordinary API. Test implementations through the contract rather than assuming the compiler proves behavioral equivalence.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Practical example

The explained code under question 5.1 in this section provides the relevant mechanism: OrderReport depends only on the reading role, so write/transaction changes do not widen its dependency. Absence is explicit through a nullable summary and cancellation is propagated. Reader/writer are independent capabilities; a provider may implement both. This contract excerpt does not define a full aggregate repository or transaction protocol, and a remote implementation would need additional deadline/consistency semantics.

#### Follow-up questions and answers

##### 🟣 What's the cost of an interface for every class?

It adds names, files, navigation, registrations, versioning obligations, and test doubles that may mirror implementation details. Runtime dispatch can have a cost, but the maintenance burden is often more important. Keep interfaces where they express a stable boundary, not as mechanical duplicates.

#### Edge cases

Multiple interface inheritance can create default-member conflicts; class inheritance remains single-base.

#### Trade-offs

Interfaces favor independent capabilities; abstract classes favor deliberate shared lifecycle/state, with higher extension coupling.

---

### 🔵 5.3 **(S)** What are small, cohesive interfaces? Why do they matter?

#### Interview-ready answer

They group operations needed by one role or capability, so consumers and implementers depend only on relevant behavior. Small does not mean one method universally. A cohesive transaction protocol may need several methods; splitting it arbitrarily can obscure the invariant it protects.

#### Brief explanation

Map consumer usage before splitting. Reading, writing, transaction coordination, and diagnostics often have different lifecycles and owners. A narrow reader can be implemented by the existing repository through an adapter while consumers migrate. Preserve a cohesive multi-operation protocol when its methods protect one invariant; segregation is not mandatory one-method fragmentation.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Practical example

The explained code under question 5.1 in this section provides the relevant mechanism: OrderReport depends only on the reading role, so write/transaction changes do not widen its dependency. Absence is explicit through a nullable summary and cancellation is propagated. Reader/writer are independent capabilities; a provider may implement both. This contract excerpt does not define a full aggregate repository or transaction protocol, and a remote implementation would need additional deadline/consistency semantics.

#### Follow-up questions and answers

##### 🟣 How would you split a ten-method interface?

Map which consumers call which methods and which implementations genuinely support them. Separate reading, writing, transaction ownership, and diagnostics where those responsibilities differ. Keep a compatibility facade temporarily and migrate consumer roles one at a time.

##### 🟣 What if implementers use only three methods?

Check whether the other methods are unsupported, empty, or unrelated. Define the supported capability explicitly instead of forcing NotSupportedException stubs. If the implementation supports all ten but one consumer uses three, introduce a consumer-focused narrow view rather than assuming the provider itself is wrong.

#### Edge cases

Unused by one consumer is different from unsupported by an implementation; diagnose which problem exists.

#### Trade-offs

Narrow contracts reduce change coupling; too many tiny roles can obscure a workflow and increase navigation.

---

### 🔵 5.4 **(S)** What is explicit interface implementation? When is it useful?

#### Interview-ready answer

It implements a member accessible through the interface view rather than the class's ordinary public surface. Use it to resolve same-named contract members or expose specialized framework behavior without cluttering the main API. It does not eliminate the obligation to honor the interface contract.

#### Brief explanation

A useful interface defines semantics needed by consumers, not a copy of every public member on an implementation. Modern interfaces can include default/static members but do not own per-instance fields or constructors. Explicit implementation can separate overlapping contracts without widening the class's ordinary API. Test implementations through the contract rather than assuming the compiler proves behavioral equivalence.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Code example

Independent type-definition example; imports are included.

```csharp
using System;

public interface IUserAudit { string Describe(); }
public interface ISystemAudit { string Describe(); }
public sealed class AuditEntry : IUserAudit, ISystemAudit
{
    string IUserAudit.Describe() => "User-facing audit summary";
    string ISystemAudit.Describe() => "System audit details";
}
public static class AuditExample
{
    public static void Run()
    {
        var entry = new AuditEntry();
        Console.WriteLine(((IUserAudit)entry).Describe());
        Console.WriteLine(((ISystemAudit)entry).Describe());
        // entry.Describe(); // Intentionally invalid: no ordinary public member.
    }
}
```

##### How this code relates to the answer

Each interface view selects its explicit implementation, resolving the same-signature role collision without adding an ambiguous public Describe. The commented direct call is intentionally invalid. Both contracts still require appropriate behavior; explicit implementation is an access/dispatch mechanism, not a way to evade substitution obligations.

#### Edge cases

Multiple interface inheritance can create default-member conflicts; class inheritance remains single-base.

#### Trade-offs

Interfaces favor independent capabilities; abstract classes favor deliberate shared lifecycle/state, with higher extension coupling.

---

### 🔵 5.5 **(S)** What is the Interface Segregation Principle?

#### Interview-ready answer

Clients should not be forced to depend on operations they do not use. Design role-focused contracts rather than one broad service interface that mixes queries, writes, transactions, and logging. Segregation reduces change coupling and unsupported implementations while preserving cohesive protocols.

#### Brief explanation

Map consumer usage before splitting. Reading, writing, transaction coordination, and diagnostics often have different lifecycles and owners. A narrow reader can be implemented by the existing repository through an adapter while consumers migrate. Preserve a cohesive multi-operation protocol when its methods protect one invariant; segregation is not mandatory one-method fragmentation.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Practical example

The explained code under question 5.1 in this section provides the relevant mechanism: OrderReport depends only on the reading role, so write/transaction changes do not widen its dependency. Absence is explicit through a nullable summary and cancellation is propagated. Reader/writer are independent capabilities; a provider may implement both. This contract excerpt does not define a full aggregate repository or transaction protocol, and a remote implementation would need additional deadline/consistency semantics.

#### Follow-up questions and answers

##### 🟣 Give an example of a violation and the fix.

A report generator depends on IRepository with Add, Delete, Commit, and Log although it only reads. Give it IOrderReader; keep mutation and transaction coordination in separate roles. Migrate through an adapter so the existing provider can implement the narrow contract without duplicating storage logic.

#### Edge cases

Unused by one consumer is different from unsupported by an implementation; diagnose which problem exists.

#### Trade-offs

Narrow contracts reduce change coupling; too many tiny roles can obscure a workflow and increase navigation.

---

### 🔵 5.6 **(S)** Does C# support multiple inheritance? How do interfaces differ?

#### Interview-ready answer

C# does not support multiple class inheritance; a class has one direct base class. It can implement multiple interfaces, and interfaces can inherit multiple interfaces. Interface default implementations do not provide multiple inherited instance field layouts or constructors; conflicts still need explicit resolution.

#### Brief explanation

A useful interface defines semantics needed by consumers, not a copy of every public member on an implementation. Modern interfaces can include default/static members but do not own per-instance fields or constructors. Explicit implementation can separate overlapping contracts without widening the class's ordinary API. Test implementations through the contract rather than assuming the compiler proves behavioral equivalence.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Practical example

The explained code under question 5.1 in this section provides the relevant mechanism: OrderReport depends only on the reading role, so write/transaction changes do not widen its dependency. Absence is explicit through a nullable summary and cancellation is propagated. Reader/writer are independent capabilities; a provider may implement both. This contract excerpt does not define a full aggregate repository or transaction protocol, and a remote implementation would need additional deadline/consistency semantics.

#### Edge cases

Multiple interface inheritance can create default-member conflicts; class inheritance remains single-base.

#### Trade-offs

Interfaces favor independent capabilities; abstract classes favor deliberate shared lifecycle/state, with higher extension coupling.

---

### 🔵 5.7 **(S)** What are default interface members?

#### Interview-ready answer

They provide implementations in an interface so existing implementers can inherit suitable fallback behavior on supported runtimes. They are useful for compatible evolution when a correct default can be derived from existing members. They are not a license to add unsupported operations that throw for all old providers.

#### Brief explanation

Compatibility has source, binary, behavioral, and data dimensions. Test old binaries as well as recompilation. Default interface members can help only when correct fallback semantics and target-runtime support exist. New capability interfaces/adapters are often safer for new guarantees. Deprecation needs a replacement, adoption evidence, and a published support window.

**Sources:** [Source, binary, and behavioral compatibility](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/breaking-changes) · [Default interface evolution](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions)

#### Code example

Independent type-definition example; imports are included.

```csharp
using System;

public interface ITextReader
{
    string Read();
    public int ReadLength() => Read().Length;
}
public sealed class FixedTextReader : ITextReader
{
    public string Read() => "ORD-101";
}
public static class DefaultMemberExample
{
    public static void Run()
    {
        ITextReader reader = new FixedTextReader();
        Console.WriteLine(reader.ReadLength()); // 7
    }
}
```

##### How this code relates to the answer

ReadLength has a valid fallback derived from the original non-null Read contract. The existing class need not implement it, and invocation through ITextReader prints 7. The default does not appear as an ordinary class member. This requires C# 8+ and a runtime supporting default interface dispatch; it is not a .NET Framework compatibility guarantee. A new capability is preferable if the new operation needs stronger guarantees or new state.

#### Follow-up questions and answers

##### 🟣 When would you use one vs a new interface?

Use a default member for a genuinely optional convenience with correct fallback semantics. Use a new capability interface when the behavior requires new state, guarantees, or implementation-specific support. Existing consumers can negotiate the new capability explicitly.

##### 🟣 What are the limitations?

They require runtime support, are typically invoked through the interface view, cannot add per-instance fields, and can create ambiguity or behavioral changes. Legacy .NET Framework support and cross-language consumers require separate compatibility evaluation. Since C# 13, `ref struct` types can implement interfaces but must explicitly implement all instance members, including members with default bodies. They cannot be boxed to an interface reference. Consequently, adding a default instance member can still break source compatibility for those implementers. [Ref-struct interface restrictions](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/ref-struct) [Default-interface evolution](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions)

#### Edge cases

Optional parameters can preserve source calls while a replaced signature breaks binaries; parameter renames affect named arguments.

#### Trade-offs

Keep low-cost compatibility adapters when useful; a major version signals a break but does not remove migration responsibility.

---

### 🔵 5.8 **(L)** How would you evolve a public interface without breaking implementers?

#### Interview-ready answer

Keep the original contract, add a separate capability interface or a semantically valid default implementation where all target runtimes support it, and supply adapters. Test old binaries and external implementations, publish migration guidance, and remove obsolete contracts only under the supported versioning policy.

#### Brief explanation

Compatibility has source, binary, behavioral, and data dimensions. Test old binaries as well as recompilation. Default interface members can help only when correct fallback semantics and target-runtime support exist. New capability interfaces/adapters are often safer for new guarantees. Deprecation needs a replacement, adoption evidence, and a published support window.

**Sources:** [Source, binary, and behavioral compatibility](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/breaking-changes) · [Default interface evolution](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System.Threading;
using System.Threading.Tasks;

public interface IDocumentReader
{
    Task<string?> ReadAsync(string key, CancellationToken cancellationToken);
}
public interface IBatchDocumentReader : IDocumentReader
{
    Task<string?[]> ReadManyAsync(string[] keys, CancellationToken cancellationToken);
}
```

##### How this code relates to the answer

The old interface is unchanged, so old implementations remain valid. New consumers can require IBatchDocumentReader or negotiate it at a boundary and use a documented fallback. The new operation must define ordering, partial failure, limits, and cancellation before release. This example uses a new capability rather than pretending every old reader supports a stronger batch guarantee; test old binaries and semantic behavior separately.

#### Edge cases

Optional parameters can preserve source calls while a replaced signature breaks binaries; parameter renames affect named arguments.

#### Trade-offs

Keep low-cost compatibility adapters when useful; a major version signals a break but does not remove migration responsibility.

---

### 🔵 5.9 **(A)** A public SDK needs stable extension points. How would you choose between interfaces, abstract classes, delegates, and composition?

#### Interview-ready answer

Use interfaces for multi-operation capabilities, delegates for small callbacks, abstract classes for deliberately controlled lifecycle hooks, and composition for independent policies. Evaluate third-party implementation burden, compatibility, cancellation, ownership, threading, and AOT requirements. Prototype a real extension and test an old extension binary before freezing the public surface.

#### Brief explanation

A public/protected API is a long-lived semantic commitment. Specify construction, effects, ownership, thread safety, errors, cancellation, and versioning. Test realistic external implementations and old compiled consumers. Prefer narrow capabilities and adapters over exposing representation or undocumented lifecycle hooks.

**Sources:** [Source, binary, and behavioral compatibility](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/breaking-changes) · [Default interface evolution](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions)

#### Practical example

The explained code under question 5.8 in this section provides the relevant mechanism: The old interface is unchanged, so old implementations remain valid. New consumers can require IBatchDocumentReader or negotiate it at a boundary and use a documented fallback. The new operation must define ordering, partial failure, limits, and cancellation before release. This example uses a new capability rather than pretending every old reader supports a stronger batch guarantee; test old binaries and semantic behavior separately.

#### Edge cases

Adding overloads can create source ambiguity; changing defaults or hook order can break behavior without a CLR signature change.

#### Trade-offs

Small stable surfaces ease evolution; extensibility adds testing/support burden and should match actual consumer needs.

---

### Quick Revision

#### 30-second answer

Interfaces describe capabilities across unrelated types; abstract classes share deliberate lifecycle and state. Keep contracts cohesive and consumer-focused. Explicit implementation separates overlapping roles. Default members can help evolution only with correct fallback semantics and runtime support. Public changes require source, binary, and behavioral compatibility tests.

#### Common interview traps

- Multiple interface inheritance can create default-member conflicts; class inheritance remains single-base.
- Unused by one consumer is different from unsupported by an implementation; diagnose which problem exists.
- Optional parameters can preserve source calls while a replaced signature breaks binaries; parameter renames affect named arguments.
- Adding overloads can create source ambiguity; changing defaults or hook order can break behavior without a CLR signature change.

---

## 6. Composition, Delegation & Behavior

### 🔵 6.1 **(M)** What is composition over inheritance?

#### Interview-ready answer

It means assembling behavior from collaborators instead of deriving subclasses solely to reuse or vary implementation. A checkout handler can receive a pricing policy and gateway independently, avoiding a subclass for every pricing/provider combination. It is a preference grounded in variation and ownership, not a ban on inheritance.

#### Brief explanation

Treat independent policies as collaborators with explicit ownership. A pricing policy can vary without changing gateway or notification behavior. Assemble them at the root and keep the workflow visible. Delegation forwards calls but does not automatically mean exclusive ownership; a shared injected provider remains borrowed unless the contract transfers lifetime responsibility.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;

public interface IDiscountPolicy
{
    decimal Calculate(decimal subtotal);
}
public sealed class PercentageDiscount : IDiscountPolicy
{
    private readonly decimal _rate;
    public PercentageDiscount(decimal rate)
    {
        if (rate < 0 || rate > 1) throw new ArgumentOutOfRangeException(nameof(rate));
        _rate = rate;
    }
    public decimal Calculate(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        return subtotal * _rate;
    }
}
public sealed class PricingService
{
    private readonly IDiscountPolicy _discount;
    public PricingService(IDiscountPolicy discount) =>
        _discount = discount ?? throw new ArgumentNullException(nameof(discount));
    public decimal Net(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        decimal discount = _discount.Calculate(subtotal);
        if (discount < 0 || discount > subtotal)
            throw new InvalidOperationException("Policy violated discount contract");
        return subtotal - discount;
    }
}
```

##### How this code relates to the answer

PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Follow-up questions and answers

##### 🟣 Give an example where it improves the design.

A payment workflow delegates charging to IPaymentGateway and retry decisions to a separate policy. Adding a provider does not require inheriting the workflow or duplicating validation. Tests can exercise the workflow with a deterministic gateway while provider adapters have their own integration tests.

#### Edge cases

Avoid a collaborator for every trivial helper; fragmented pass-through objects can be harder to maintain than a cohesive concrete class.

#### Trade-offs

Composition improves independent variation/testing; stable framework lifecycle inheritance can still be appropriate.

---

### 🔵 6.2 **(S)** What is delegation? How does it differ from composition?

#### Interview-ready answer

Delegation forwards an operation to another object. Composition describes how collaborators are assembled and owned. An adapter can delegate to a borrowed SDK client without exclusively owning its lifetime, while a composed object may use collaborators without forwarding its public API directly.

#### Brief explanation

Treat independent policies as collaborators with explicit ownership. A pricing policy can vary without changing gateway or notification behavior. Assemble them at the root and keep the workflow visible. Delegation forwards calls but does not automatically mean exclusive ownership; a shared injected provider remains borrowed unless the contract transfers lifetime responsibility.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Practical example

The explained code under question 6.1 in this section provides the relevant mechanism: PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Edge cases

Avoid a collaborator for every trivial helper; fragmented pass-through objects can be harder to maintain than a cohesive concrete class.

#### Trade-offs

Composition improves independent variation/testing; stable framework lifecycle inheritance can still be appropriate.

---

### 🔵 6.3 **(S)** When would you replace an inheritance relationship with delegation?

#### Interview-ready answer

When inheritance exists mainly for reuse, subclasses reject base operations, or behavior axes evolve independently. Extract the useful operation into a collaborator, make the original type delegate, and preserve the public contract during migration. Do not replace a well-designed stable hierarchy just because composition is fashionable.

#### Brief explanation

Capture observable behavior before moving code, including failures, effect ordering, ownership, and concurrency. Introduce one seam behind the existing API, migrate a vertical slice, and compare results/telemetry. Keep adapters while consumers move. Separate intentional bug fixes from structural refactoring so regressions can be attributed and rolled back.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Practical example

The explained code under question 6.1 in this section provides the relevant mechanism: PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Follow-up questions and answers

##### 🟣 How would you preserve behavior during the refactor?

Capture observable results, errors, ordering, effects, and performance with characterization tests. Introduce a delegating seam without changing behavior, migrate one implementation, and compare old/new paths. Keep adapters until supported consumers move.

#### Edge cases

Characterization tests can preserve defects; label known bugs and change them deliberately with new expectations.

#### Trade-offs

Incremental migration reduces risk and preserves delivery; temporary adapters add complexity that needs an owner/removal plan.

---

### 🔵 6.4 **(S)** How do you represent behavior in OOP — interface, abstract class, or delegate?

#### Interview-ready answer

Use an interface for a cohesive capability, an abstract class for shared state/lifecycle and intentional hooks, and a delegate for a small callable operation. Choose the representation that expresses the contract with the least incidental machinery. None automatically establishes cancellation, ownership, or thread safety.

#### Brief explanation

Behavior can be represented by a named capability or a callable value. A delegate is concise for one operation, but captures can retain dependencies and state. An abstract base shares implementation/lifecycle and therefore commits extension semantics. Whichever representation is chosen, document whether it is pure, asynchronous, reusable, thread-safe, and resource-owning.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Practical example

The explained code under question 6.1 in this section provides the relevant mechanism: PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Follow-up questions and answers

##### 🟣 What does each cost?

Interfaces add dispatch and contract/versioning surface; abstract classes add inheritance coupling and possibly shared state; delegates can allocate targets/closures and retain captured objects. JIT optimizations and caching affect actual runtime cost, so measure the relevant workload.

##### 🟣 Which is easiest to test?

A delegate is convenient for a simple deterministic function; an interface is convenient for an external boundary; an abstract class can be tested through a concrete subclass but may require more lifecycle setup. Testability depends more on effects and state than on the keyword.

#### Edge cases

A delegate is not automatically allocation-free; an interface does not automatically make a collaborator mockable in a useful way.

#### Trade-offs

Use the smallest representation that expresses the complete contract, and measure hot-path overhead only when material.

---

### 🔵 6.5 **(S)** What is a strategy pattern? How does it relate to composition?

#### Interview-ready answer

Strategy encapsulates interchangeable algorithms behind a shared contract. A pricing service receives an IDiscountPolicy and delegates calculation to it. The service composes the policy rather than becoming a subclass for every algorithm. Keep selection at a clear boundary and ensure all strategies satisfy the same input/output semantics.

#### Brief explanation

Separate policy execution from selection. A workflow calls a gateway/policy without knowing provider types; a validated registry or composition root chooses the implementation. Preserve common input validation and consistent outcomes. This is especially useful when additions are frequent and independently owned; a small stable switch may remain the best selection mechanism.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Practical example

The explained code under question 6.1 in this section provides the relevant mechanism: PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Edge cases

Unknown keys must produce an explicit unsupported outcome, not silently select a provider. Remote retries need idempotency.

#### Trade-offs

Strategies isolate variation but add registrations/navigation; extract them when real change pressure justifies it.

---

### 🔵 6.6 **(S)** What is a decorator pattern? When would you use one over inheritance?

#### Interview-ready answer

A decorator implements the same contract, wraps another implementation, and adds behavior around it. Use it for logging, metrics, caching, or authorization when those concerns should combine independently. Ordering matters: retry around a non-idempotent write or caching around authorization can change correctness.

#### Brief explanation

A decorator must preserve the wrapped contract while adding a concern. Measure elapsed time in a finally block so failures are observed, but do not swallow the original exception. Decide wrapper ownership and ordering explicitly. Caching, authorization, retries, and metrics can interact: retrying a write without a stable idempotency protocol is not a harmless decoration.

**Sources:** [Retry safety and failure boundaries](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry) · [Idempotent effects](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer)

#### Code example

Contract/decorator excerpt targeting .NET 7+ for Stopwatch.GetElapsedTime. Supply an IExporter and a nonthrowing telemetry recorder.

```csharp
using System;
using System.Diagnostics;
using System.Threading;
using System.Threading.Tasks;

public interface IExporter { Task ExportAsync(CancellationToken cancellationToken); }
public sealed class TimedExporter : IExporter
{
    private readonly IExporter _inner;
    private readonly Action<TimeSpan> _record;
    public TimedExporter(IExporter inner, Action<TimeSpan> record)
    {
        _inner = inner ?? throw new ArgumentNullException(nameof(inner));
        _record = record ?? throw new ArgumentNullException(nameof(record));
    }
    public async Task ExportAsync(CancellationToken cancellationToken)
    {
        long start = Stopwatch.GetTimestamp();
        try { await _inner.ExportAsync(cancellationToken); }
        finally { _record(Stopwatch.GetElapsedTime(start)); }
    }
}
```

##### How this code relates to the answer

TimedExporter implements the same contract and delegates exactly once while recording duration on success or failure. The injected exporter is borrowed. The recorder must be nonthrowing, otherwise it can mask the original exception; production telemetry sinks must honor that requirement. Cancellation flows unchanged. This illustrates composition of metrics, not a retry policy or ownership transfer.

#### Edge cases

The same signature does not prove unchanged semantics; decorator order and concurrent use can affect correctness.

#### Trade-offs

Decorators combine cross-cutting behavior without subclass explosion, at the cost of an extra execution layer and ordering complexity.

---

### 🔵 6.7 **(S)** What is an adapter pattern? When is it the right call?

#### Interview-ready answer

An adapter translates one contract into another, such as a provider SDK into an application-owned payment port. Use it to isolate vendor types, exceptions, authentication, and response mapping. It should expose essential remote semantics rather than hide them behind a misleading local-looking interface.

#### Brief explanation

Translate shape and meaning at one boundary. A provider's amount units, statuses, exceptions, and cancellation behavior must map to the application's contract deliberately. A facade may simplify the workflow while an adapter changes the interface. Do not leak SDK DTOs into domain code or erase remote uncertainty behind a local-looking repository.

**Sources:** [Anti-corruption layer](https://learn.microsoft.com/en-us/azure/architecture/patterns/anti-corruption-layer)

#### Code example

Independent type-definition example; imports are included.

```csharp
using System;

public sealed record LegacyAddress(string? CountryCode, string? PostalCode);
public sealed record ShippingAddress(string Country, string PostalCode);
public static class AddressAdapter
{
    public static ShippingAddress Map(LegacyAddress input)
    {
        ArgumentNullException.ThrowIfNull(input);
        if (string.IsNullOrWhiteSpace(input.CountryCode) || string.IsNullOrWhiteSpace(input.PostalCode))
            throw new ArgumentException("Incomplete address", nameof(input));
        return new ShippingAddress(input.CountryCode.Trim().ToUpperInvariant(), input.PostalCode.Trim());
    }
}
```

##### How this code relates to the answer

The adapter translates a legacy payload into a local shape and rejects incomplete data. Normalization is explicit rather than allowing foreign formatting to spread through consumers. This is a boundary-mapping excerpt, not a complete postal validator; country-specific rules and provider failure translation need separate policy/tests. A facade would instead simplify a subsystem workflow, which is a different purpose.

#### Edge cases

Translation can be lossy; unsupported provider statuses need explicit handling and tests.

#### Trade-offs

Adapters isolate vendor change but add mapping and maintenance; keep them where semantics or independent evolution justify them.

---

### 🔵 6.8 **(L)** How would you design a system where behavior varies by composition rather than by subclassing?

#### Interview-ready answer

Identify independent variation axes, define cohesive consumer-owned ports, and assemble implementations at the composition root. Keep the workflow explicit and move policy choices into configuration or a typed resolver. Avoid an arbitrary graph of tiny services; document the execution path and test meaningful combinations and decorator order.

#### Brief explanation

Treat independent policies as collaborators with explicit ownership. A pricing policy can vary without changing gateway or notification behavior. Assemble them at the root and keep the workflow visible. Delegation forwards calls but does not automatically mean exclusive ownership; a shared injected provider remains borrowed unless the contract transfers lifetime responsibility.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Practical example

The explained code under question 6.1 in this section provides the relevant mechanism: PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Edge cases

Avoid a collaborator for every trivial helper; fragmented pass-through objects can be harder to maintain than a cohesive concrete class.

#### Trade-offs

Composition improves independent variation/testing; stable framework lifecycle inheritance can still be appropriate.

---

### Quick Revision

#### 30-second answer

Compose independently varying policies and delegate operations through meaningful contracts. Strategy varies algorithms, decorator adds behavior around the same contract, and adapter translates an incompatible one. Keep selection and ownership explicit, preserve decorator ordering semantics, and avoid replacing a clear workflow with arbitrary pass-through services.

#### Common interview traps

- Avoid a collaborator for every trivial helper; fragmented pass-through objects can be harder to maintain than a cohesive concrete class.
- Characterization tests can preserve defects; label known bugs and change them deliberately with new expectations.
- A delegate is not automatically allocation-free; an interface does not automatically make a collaborator mockable in a useful way.
- Unknown keys must produce an explicit unsupported outcome, not silently select a provider. Remote retries need idempotency.

---

## 7. Equality & Immutability

### 🔵 7.1 **(J)** Difference between reference equality and value equality?

#### Interview-ready answer

Reference equality asks whether two references point to the same object. Value equality asks whether their semantic values match. Classes default to reference equality unless overridden; records synthesize value-oriented equality. Entity business identity can make distinct loaded instances logically equal without making all their mutable state part of equality.

#### Brief explanation

Hashing narrows candidates; equality decides matches. Equal values require equal hashes, but collisions are legal. Use the same semantic fields and normalization in typed equality, object equality, operators, and hashing. Hash codes are process/runtime-dependent implementation aids, not persistent identifiers. Prefer immutable equality state for dictionary/set keys.

**Sources:** [Equals/GetHashCode requirements](https://learn.microsoft.com/en-us/dotnet/api/system.object.gethashcode?view=net-10.0)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Collections.Generic;

public sealed class CustomerId : IEquatable<CustomerId>
{
    public Guid Value { get; }
    public CustomerId(Guid value)
    {
        if (value == Guid.Empty) throw new ArgumentException("ID required", nameof(value));
        Value = value;
    }
    public bool Equals(CustomerId? other) => other is not null && Value == other.Value;
    public override bool Equals(object? obj) => obj is CustomerId other && Equals(other);
    public override int GetHashCode() => Value.GetHashCode();
    public static bool operator ==(CustomerId? left, CustomerId? right) =>
        ReferenceEquals(left, right) || (left is not null && left.Equals(right));
    public static bool operator !=(CustomerId? left, CustomerId? right) => !(left == right);
}
public static class IdentityExample
{
    public static bool Lookup(Guid value)
    {
        var keys = new HashSet<CustomerId> { new CustomerId(value) };
        return keys.Contains(new CustomerId(value));
    }
}
```

##### How this code relates to the answer

All equality paths and hashing use the same immutable Guid. Lookup returns true for a nonempty Guid even though insertion and lookup use different reference instances. Sealing prevents a derived type from adding incompatible equality state. Mutable customer attributes should live outside CustomerId; changing a name cannot alter this key. Test null/operator behavior and equal-hash consistency; do not persist GetHashCode as the identifier.

#### Edge cases

Reference equality, operator binding, and custom comparer equality can differ; test the actual collection comparer.

#### Trade-offs

Generated record equality reduces boilerplate only when member semantics match the intended domain value.

---

### 🔵 7.2 **(M)** What is the `Equals`/`GetHashCode` contract?

#### Interview-ready answer

Equality should be reflexive, symmetric, transitive, and consistent while relevant state is unchanged. Equal values must have equal hash codes; unequal values may collide. Hash collections use both hashing and equality, so the participating state and comparer must remain stable while a key is stored.

#### Brief explanation

Hashing narrows candidates; equality decides matches. Equal values require equal hashes, but collisions are legal. Use the same semantic fields and normalization in typed equality, object equality, operators, and hashing. Hash codes are process/runtime-dependent implementation aids, not persistent identifiers. Prefer immutable equality state for dictionary/set keys.

**Sources:** [Equals/GetHashCode requirements](https://learn.microsoft.com/en-us/dotnet/api/system.object.gethashcode?view=net-10.0)

#### Practical example

The explained code under question 7.1 in this section provides the relevant mechanism: All equality paths and hashing use the same immutable Guid. Lookup returns true for a nonempty Guid even though insertion and lookup use different reference instances. Sealing prevents a derived type from adding incompatible equality state. Mutable customer attributes should live outside CustomerId; changing a name cannot alter this key. Test null/operator behavior and equal-hash consistency; do not persist GetHashCode as the identifier.

#### Follow-up questions and answers

##### 🟣 What happens if you break it?

Equal objects can occupy different buckets and fail lookup/deduplication. Mutating a key can make Contains or Remove miss an object still present during enumeration. Collisions alone are legal; unstable or inconsistent semantics are the defect.

#### Edge cases

Reference equality, operator binding, and custom comparer equality can differ; test the actual collection comparer.

#### Trade-offs

Generated record equality reduces boilerplate only when member semantics match the intended domain value.

---

### 🔵 7.3 **(M)** When would you override `Equals` and `GetHashCode`?

#### Interview-ready answer

Override them when a type has intentional semantic equality, such as an immutable value or entity identity. Implement `IEquatable<T>` for typed comparison and keep object equality consistent. Do not define equality over mutable fields merely because they are easy to compare.

#### Brief explanation

Hashing narrows candidates; equality decides matches. Equal values require equal hashes, but collisions are legal. Use the same semantic fields and normalization in typed equality, object equality, operators, and hashing. Hash codes are process/runtime-dependent implementation aids, not persistent identifiers. Prefer immutable equality state for dictionary/set keys.

**Sources:** [Equals/GetHashCode requirements](https://learn.microsoft.com/en-us/dotnet/api/system.object.gethashcode?view=net-10.0)

#### Practical example

The explained code under question 7.1 in this section provides the relevant mechanism: All equality paths and hashing use the same immutable Guid. Lookup returns true for a nonempty Guid even though insertion and lookup use different reference instances. Sealing prevents a derived type from adding incompatible equality state. Mutable customer attributes should live outside CustomerId; changing a name cannot alter this key. Test null/operator behavior and equal-hash consistency; do not persist GetHashCode as the identifier.

#### Follow-up questions and answers

##### 🟣 What about `==` and `!=`?

If overloaded, define them as a pair and make them consistent with Equals, including null behavior. Operators are selected using compile-time operand types, so object-typed operands can behave differently from a custom type's operator. Test all relevant call forms.

#### Edge cases

Reference equality, operator binding, and custom comparer equality can differ; test the actual collection comparer.

#### Trade-offs

Generated record equality reduces boilerplate only when member semantics match the intended domain value.

---

### 🔵 7.4 **(S)** Why are mutable dictionary keys dangerous?

#### Interview-ready answer

If mutation changes equality or hashing, the key no longer belongs in the bucket where it was inserted. Lookup can fail although enumeration still shows it. Prefer an immutable identity or snapshot key. A concurrent dictionary protects operations, not the semantic stability of its keys.

#### Brief explanation

Hash collections store an entry using the hash/equality state at insertion. Mutation can change the lookup path without moving the entry. The object remains reachable through the collection even when Contains fails. Fix the design with an immutable key or controlled remove-before-change/reinsert protocol; changing to ConcurrentDictionary does not repair unstable key semantics.

**Sources:** [Equals/GetHashCode requirements](https://learn.microsoft.com/en-us/dotnet/api/system.object.gethashcode?view=net-10.0)

#### Practical example

The explained code under question 7.1 in this section provides the relevant mechanism: All equality paths and hashing use the same immutable Guid. Lookup returns true for a nonempty Guid even though insertion and lookup use different reference instances. Sealing prevents a derived type from adding incompatible equality state. Mutable customer attributes should live outside CustomerId; changing a name cannot alter this key. Test null/operator behavior and equal-hash consistency; do not persist GetHashCode as the identifier.

#### Follow-up questions and answers

##### 🟣 How would you detect this in production?

Capture insertion and lookup fingerprints without exposing sensitive data, inspect equality-participating mutations, and compare enumeration with failed lookup. Reproduce by inserting, mutating, then calling Contains/Remove. Heap evidence alone is insufficient; you need the key's mutation history or a deterministic reproduction.

#### Edge cases

Failure is not mathematically guaranteed for every pair because hashes can collide, but correctness cannot depend on a collision.

#### Trade-offs

Use immutable IDs for entities and owned immutable value keys; mutable content equality is unsafe for long-lived key use.

---

### 🔵 7.5 **(S)** How do you define equality across an inheritance hierarchy?

#### Interview-ready answer

Choose one explicit policy: exact runtime-type equality for value types modeled as classes, or a carefully shared identity contract for entities. Allowing a base to ignore fields that a derived type compares can break symmetry/transitivity. Sealing value types or using external comparers often simplifies the contract.

#### Brief explanation

Choose whether equality requires the same runtime type or a shared identity contract. Base/derived comparisons must be symmetric and transitive, including when derived state is relevant. Record classes synthesize an equality contract that distinguishes runtime record types. Sealing value objects or using external comparers avoids accidental extension of equality semantics.

**Sources:** [Record equality and shallow copying](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record)

#### Practical example

The explained code under question 7.1 in this section provides the relevant mechanism: All equality paths and hashing use the same immutable Guid. Lookup returns true for a nonempty Guid even though insertion and lookup use different reference instances. Sealing prevents a derived type from adding incompatible equality state. Mutable customer attributes should live outside CustomerId; changing a name cannot alter this key. Test null/operator behavior and equal-hash consistency; do not persist GetHashCode as the identifier.

#### Follow-up questions and answers

##### 🟣 What's the contract for symmetric equality?

If a.Equals(b) is true, b.Equals(a) must also be true. A base comparing only Id and a derived comparing Id plus Region can violate this. Test cross-type pairs in both directions and ensure hash behavior matches the chosen equality policy.

#### Edge cases

A base ignoring derived fields while the derived compares them can break symmetry; hash consistency must follow the chosen policy.

#### Trade-offs

Exact-type equality is simple for values; cross-type entity identity can work only with a carefully shared contract.

---

### 🔵 7.6 **(S)** What makes a type immutable?

#### Interview-ready answer

Its observable semantic state cannot change after valid creation. Prevent mutation paths, own or copy inputs, and avoid exposing mutable aliases. Readonly fields and init-only properties provide only shallow restrictions; mutable referenced objects can still change the apparent value.

#### Brief explanation

Immutability is about observable semantic state and aliases, not just setter syntax. Copy mutable inputs, avoid mutable outputs, and use immutable nested values. A read-only collection wrapper can still change as its owner changes; an immutable container can still contain mutable objects. Structural sharing can reduce copying when the storage contract supports it.

**Sources:** [Record equality and shallow copying](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.Linq;

public sealed class RoutingSnapshot
{
    private readonly ReadOnlyCollection<string> _routes;
    public IReadOnlyList<string> Routes => _routes;
    public RoutingSnapshot(IEnumerable<string> routes)
    {
        ArgumentNullException.ThrowIfNull(routes);
        string[] owned = routes.ToArray();
        if (owned.Any(string.IsNullOrWhiteSpace)) throw new ArgumentException("Invalid route", nameof(routes));
        _routes = Array.AsReadOnly(owned);
    }
}
```

##### How this code relates to the answer

ToArray establishes ownership so later changes to the input collection cannot change membership. The wrapper prevents exposing the owned array as a mutable array, and string elements are immutable. This creates an immutable observation surface without promising structural Equals. It copies O(n) references and allocates storage; mutable element types would need additional copying or immutable projections.

#### Follow-up questions and answers

##### 🟣 What about a type holding a collection?

Use owned immutable storage and immutable elements, or copy elements deeply enough for the contract. A read-only wrapper is a live view, not an immutable snapshot. Decide structural equality separately because immutable collection storage does not automatically imply sequence equality.

##### 🟣 What about a type holding another mutable object?

Replace it with an immutable value/projection or make an owned defensive copy. A readonly reference still points to a mutable object. If shared mutation is intentional, the containing type is not deeply immutable and must document synchronization and observation semantics.

#### Edge cases

Readonly references and init properties are shallow; default structs may bypass validation.

#### Trade-offs

Deep immutability simplifies sharing and key use; copying/allocations can be material, so measure and use explicit ownership when appropriate.

---

### 🔵 7.7 **(S)** What is defensive copying? When is it necessary?

#### Interview-ready answer

Defensive copying prevents caller-owned mutable inputs or outputs from changing a type's state behind its back. Copy on input to establish ownership and on output when exposing mutable data would violate the contract. This API-level copying is distinct from compiler-generated readonly-struct defensive copies.

#### Brief explanation

Immutability is about observable semantic state and aliases, not just setter syntax. Copy mutable inputs, avoid mutable outputs, and use immutable nested values. A read-only collection wrapper can still change as its owner changes; an immutable container can still contain mutable objects. Structural sharing can reduce copying when the storage contract supports it.

**Sources:** [Record equality and shallow copying](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record)

#### Practical example

The explained code under question 7.6 in this section provides the relevant mechanism: ToArray establishes ownership so later changes to the input collection cannot change membership. The wrapper prevents exposing the owned array as a mutable array, and string elements are immutable. This creates an immutable observation surface without promising structural Equals. It copies O(n) references and allocates storage; mutable element types would need additional copying or immutable projections.

#### Follow-up questions and answers

##### 🟣 What's the performance cost?

It adds allocation, copying, and potentially deep graph traversal. Use immutable values, structural sharing, or explicit ownership transfer when they preserve the same guarantee more cheaply. Measure graph size and call frequency; a shallow copy may be cheap but insufficient.

#### Edge cases

Readonly references and init properties are shallow; default structs may bypass validation.

#### Trade-offs

Deep immutability simplifies sharing and key use; copying/allocations can be material, so measure and use explicit ownership when appropriate.

---

### 🔵 7.8 **(S)** How do records change equality semantics?

#### Interview-ready answer

Records synthesize typed/object equality, hashing, operators, and copy-related behavior based on their components. Record classes remain reference types and can still contain mutable state. Equality delegates to each member's comparer rather than recursively comparing every object graph.

#### Brief explanation

The record modifier adds equality, hashing, printing, and copy-related behavior to a class or struct. Member equality uses each member's comparer, so List/array contents are not automatically compared structurally. With expressions are shallow copies for reference members. Record classes use runtime-type-aware equality; record structs retain value-copy semantics.

**Sources:** [Record equality and shallow copying](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Collections.Generic;

public sealed record Batch(List<string> Items);
public static class RecordExample
{
    public static void Run()
    {
        var first = new Batch(new List<string> { "ORD-101" });
        var second = new Batch(new List<string> { "ORD-101" });
        var copy = first with { };
        Console.WriteLine(first == second); // False: separate List references.
        Console.WriteLine(ReferenceEquals(first.Items, copy.Items)); // True.
        copy.Items.Add("ORD-102");
        Console.WriteLine(first.Items.Count); // 2: shared mutable list.
    }
}
```

##### How this code relates to the answer

The record delegates member equality to List, whose ordinary equality is reference-based. With creates a new record but shares the list reference, so mutation through copy is visible through first. The code is intentionally legal-but-misleading if deep value semantics were expected. Correctness requires owned immutable storage plus explicit structural equality when sequence content is the intended value.

#### Follow-up questions and answers

##### 🟣 What about a record with a list member?

Two separate List instances with equal contents normally compare unequal as record members. Mutating a list does not necessarily change its default identity hash, but custom content hashing can become unstable. Use explicit structural equality over owned immutable snapshots when content equality is intended.

#### Edge cases

Records can be mutable, and positional record structs are not readonly unless declared so.

#### Trade-offs

Use records for data values whose member equality fits; use explicit value types/comparers when normalization or structural collections need custom semantics.

---

### 🔵 7.9 **(L)** When would you deliberately make a type not value-equal?

#### Interview-ready answer

Use identity/reference semantics for entities, resource owners, subscriptions, service instances, and mutable objects whose lifecycle matters. Two database connections with the same settings are not interchangeable owned resources. Do not synthesize equality over all fields simply to reduce boilerplate.

#### Brief explanation

Separate runtime reference identity from domain identity. Two Order instances loaded in different scopes can have the same OrderId but different tracked state. Decide whether application equality means identity or reference equality, and never include mutable status/lines merely because they are properties. A value object is replaceable by an equal value, while an entity retains continuity across updates.

**Sources:** [Domain models and invariants](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model)

#### Practical example

The explained code under question 7.1 in this section provides the relevant mechanism: All equality paths and hashing use the same immutable Guid. Lookup returns true for a nonempty Guid even though insertion and lookup use different reference instances. Sealing prevents a derived type from adding incompatible equality state. Mutable customer attributes should live outside CustomerId; changing a name cannot alter this key. Test null/operator behavior and equal-hash consistency; do not persist GetHashCode as the identifier.

#### Edge cases

Database-generated IDs can be absent before persistence; default IDs must not make all new entities accidentally equal.

#### Trade-offs

Typed immutable IDs clarify meaning; reference semantics may be preferable for tracking/resource owners.

---

### Quick Revision

#### 30-second answer

Choose equality deliberately and keep Equals, typed equality, operators, and hashing consistent. Equal values need equal hashes; collisions are legal. Keys need stable equality state. Immutability includes nested aliases, not just setters. Records provide member-based equality and shallow copying, so list content equality and deep immutability require additional design.

#### Common interview traps

- Reference equality, operator binding, and custom comparer equality can differ; test the actual collection comparer.
- Failure is not mathematically guaranteed for every pair because hashes can collide, but correctness cannot depend on a collision.
- A base ignoring derived fields while the derived compares them can break symmetry; hash consistency must follow the chosen policy.
- Readonly references and init properties are shallow; default structs may bypass validation.

---

## 8. Generics in Object-Oriented Design

### 🔵 8.1 **(M)** What are generic classes and interfaces?

#### Interview-ready answer

They parameterize a type or capability while retaining static type information, such as `IReader<Order>`. The compiler checks member use and conversions without reducing every value to object. Generics can improve reuse and avoid boxing in suitable value-type paths, but conversions to object/interfaces can still box.

#### Brief explanation

Generics preserve relationships between inputs/results and let constraints express required capabilities. They do not replace domain modeling or behavioral contracts. A constrained call can avoid some boxing, while conversion to object/interface can still box a struct. Keep constraints minimal and consider source compatibility before adding new ones to a released API.

**Sources:** [Generic variance](https://learn.microsoft.com/en-us/dotnet/standard/generics/covariance-and-contravariance) · [Generic constraints](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Collections.Generic;

public class AuditEvent { }
public sealed class LoginEvent : AuditEvent { }
public static class VarianceExample
{
    public static void Run()
    {
        IEnumerable<LoginEvent> logins = new List<LoginEvent>();
        IEnumerable<AuditEvent> events = logins; // Covariant producer.
        Action<AuditEvent> consume = e => Console.WriteLine(e.GetType().Name);
        Action<LoginEvent> consumeLogin = consume; // Contravariant consumer.
        consumeLogin(new LoginEvent()); // LoginEvent
        // IList<AuditEvent> unsafeList = new List<LoginEvent>(); // Intentionally invalid.
    }
}
```

##### How this code relates to the answer

IEnumerable only produces values, so widening LoginEvent to AuditEvent is safe. An Action that accepts any AuditEvent can accept a LoginEvent. A mutable IList conversion is commented as intentionally invalid because it would allow inserting a different AuditEvent into a LoginEvent list. Generic type safety does not prove behavioral semantics or permit variance conversions for value-type arguments.

#### Follow-up questions and answers

##### 🟣 Why are they better than `object`?

They remove many runtime casts, express constraints, and make invalid combinations fail during compilation. `List<int>` stores integers directly rather than boxed objects. They do not automatically eliminate allocations or guarantee that one generic abstraction fits every domain.

#### Edge cases

new() requires an accessible parameterless constructor and does not prove business validity; value-type defaults remain possible.

#### Trade-offs

Use generic reuse for genuine type-preserving algorithms, named ports for capabilities, and bases only for shared lifecycle.

---

### 🔵 8.2 **(M)** What are generic constraints?

#### Interview-ready answer

Constraints declare the capabilities or categories a type argument must satisfy, such as an interface, class, struct, unmanaged, notnull, or public parameterless constructor. Add only what the implementation truly requires. Overly concrete constraints couple consumers to a hierarchy and can make future evolution breaking.

#### Brief explanation

Generics preserve relationships between inputs/results and let constraints express required capabilities. They do not replace domain modeling or behavioral contracts. A constrained call can avoid some boxing, while conversion to object/interface can still box a struct. Keep constraints minimal and consider source compatibility before adding new ones to a released API.

**Sources:** [Generic variance](https://learn.microsoft.com/en-us/dotnet/standard/generics/covariance-and-contravariance) · [Generic constraints](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters)

#### Code example

Independent type-definition example; imports are included.

```csharp
using System;

public interface IValidatable { bool IsValid(); }
public static class Validation
{
    public static void RequireValid<T>(T value) where T : class, IValidatable
    {
        ArgumentNullException.ThrowIfNull(value);
        if (!value.IsValid()) throw new ArgumentException("Invalid value", nameof(value));
    }
}
```

##### How this code relates to the answer

The constraint gives the compiler permission to call IsValid and limits accepted type arguments to reference implementations of the capability. The runtime null check remains necessary. This does not prove that implementations return a truthful result or preserve domain invariants; behavioral contracts/tests still matter. Adding this constraint to an already released unconstrained API can break consumers.

#### Follow-up questions and answers

##### 🟣 When would you add one?

When code needs a capability at compile time, such as calling Validate through IValidatable, or requires value/unmanaged representation. Prefer a capability constraint over a specific base class when inheritance is not essential. A new constraint on a released API can break existing source consumers.

#### Edge cases

new() requires an accessible parameterless constructor and does not prove business validity; value-type defaults remain possible.

#### Trade-offs

Use generic reuse for genuine type-preserving algorithms, named ports for capabilities, and bases only for shared lifecycle.

---

### 🔵 8.3 **(S)** What is covariance and contravariance?

#### Interview-ready answer

Covariance permits a producer of Derived to be used as a producer of Base; contravariance permits a consumer of Base to be used as a consumer of Derived. C# declares these with out/in on suitable interface/delegate type parameters. Variance conversions apply to reference-type arguments, not arbitrary value-type substitutions.

#### Brief explanation

A producer can safely widen its output type; a consumer can safely narrow the requested input type because it accepts a broader set. A mutable list both consumes and produces T, so covariance would allow inserting the wrong subtype. C# variance is declared on interface/delegate parameters and applies to reference-type arguments.

**Sources:** [Generic variance](https://learn.microsoft.com/en-us/dotnet/standard/generics/covariance-and-contravariance) · [Generic constraints](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters)

#### Practical example

The explained code under question 8.1 in this section provides the relevant mechanism: IEnumerable only produces values, so widening LoginEvent to AuditEvent is safe. An Action that accepts any AuditEvent can accept a LoginEvent. A mutable IList conversion is commented as intentionally invalid because it would allow inserting a different AuditEvent into a LoginEvent list. Generic type safety does not prove behavioral semantics or permit variance conversions for value-type arguments.

#### Follow-up questions and answers

##### 🟣 Why can't `IList<T>` be covariant?

It both produces and accepts T. If `IList<Derived>` were usable as `IList<Base>`, a caller could add a different Base subtype into a list that promises only Derived. Read-only producer contracts can be covariant; mutable producer/consumer contracts generally must remain invariant.

##### 🟣 Give an example of each in the BCL.

`IEnumerable<out T>` and `IReadOnlyList<out T>` are covariant. `IComparer<in T>` and `Action<in T>` are contravariant. Func has contravariant input parameters and a covariant result parameter, subject to the declared generic signature.

#### Edge cases

`IEnumerable<int>` is not covariantly convertible to `IEnumerable<object>`; array covariance is a separate runtime-checked mechanism.

#### Trade-offs

Separate producer/consumer roles when that reflects the real contract; do not force variance onto a mutable combined API.

---

### 🔵 8.4 **(S)** How do generic constraints affect substitutability?

#### Interview-ready answer

They define which type arguments can instantiate an abstraction and which capabilities its implementation may assume. They are compile-time requirements, not proof of behavioral LSP. Tightening a constraint reduces the accepted set and can break consumers; every permitted implementation still needs to honor the behavioral contract.

#### Brief explanation

Generics preserve relationships between inputs/results and let constraints express required capabilities. They do not replace domain modeling or behavioral contracts. A constrained call can avoid some boxing, while conversion to object/interface can still box a struct. Keep constraints minimal and consider source compatibility before adding new ones to a released API.

**Sources:** [Generic variance](https://learn.microsoft.com/en-us/dotnet/standard/generics/covariance-and-contravariance) · [Generic constraints](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters)

#### Practical example

The explained code under question 8.1 in this section provides the relevant mechanism: IEnumerable only produces values, so widening LoginEvent to AuditEvent is safe. An Action that accepts any AuditEvent can accept a LoginEvent. A mutable IList conversion is commented as intentionally invalid because it would allow inserting a different AuditEvent into a LoginEvent list. Generic type safety does not prove behavioral semantics or permit variance conversions for value-type arguments.

#### Edge cases

new() requires an accessible parameterless constructor and does not prove business validity; value-type defaults remain possible.

#### Trade-offs

Use generic reuse for genuine type-preserving algorithms, named ports for capabilities, and bases only for shared lifecycle.

---

### 🔵 8.5 **(S)** When would you use a generic type vs an interface vs a base class?

#### Interview-ready answer

Use generics when the algorithm preserves type relationships across inputs/results; use an interface for runtime-interchangeable capabilities; use a base class for intentional shared state/lifecycle. They can combine, such as `IReader<T>`. Avoid generics that merely replace a meaningful domain contract with a universal object framework.

#### Brief explanation

Generics preserve relationships between inputs/results and let constraints express required capabilities. They do not replace domain modeling or behavioral contracts. A constrained call can avoid some boxing, while conversion to object/interface can still box a struct. Keep constraints minimal and consider source compatibility before adding new ones to a released API.

**Sources:** [Generic variance](https://learn.microsoft.com/en-us/dotnet/standard/generics/covariance-and-contravariance) · [Generic constraints](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/generics/constraints-on-type-parameters)

#### Practical example

The explained code under question 8.1 in this section provides the relevant mechanism: IEnumerable only produces values, so widening LoginEvent to AuditEvent is safe. An Action that accepts any AuditEvent can accept a LoginEvent. A mutable IList conversion is commented as intentionally invalid because it would allow inserting a different AuditEvent into a LoginEvent list. Generic type safety does not prove behavioral semantics or permit variance conversions for value-type arguments.

#### Edge cases

new() requires an accessible parameterless constructor and does not prove business validity; value-type defaults remain possible.

#### Trade-offs

Use generic reuse for genuine type-preserving algorithms, named ports for capabilities, and bases only for shared lifecycle.

---

### 🔵 8.6 **(A)** How do you design a generic abstraction that survives evolution without breaking consumers?

#### Interview-ready answer

Keep constraints minimal, expose stable operations and ownership semantics, and avoid leaking provider-specific expression types unless translation is part of the contract. Add capabilities through adapters/new interfaces rather than tightening constraints or changing variance. Test source and binary compatibility across representative type arguments and supported targets.

#### Brief explanation

Compatibility has source, binary, behavioral, and data dimensions. Test old binaries as well as recompilation. Default interface members can help only when correct fallback semantics and target-runtime support exist. New capability interfaces/adapters are often safer for new guarantees. Deprecation needs a replacement, adoption evidence, and a published support window.

**Sources:** [Source, binary, and behavioral compatibility](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/breaking-changes) · [Default interface evolution](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System.Threading;
using System.Threading.Tasks;

public interface IDocumentReader
{
    Task<string?> ReadAsync(string key, CancellationToken cancellationToken);
}
public interface IBatchDocumentReader : IDocumentReader
{
    Task<string?[]> ReadManyAsync(string[] keys, CancellationToken cancellationToken);
}
```

##### How this code relates to the answer

The old interface is unchanged, so old implementations remain valid. New consumers can require IBatchDocumentReader or negotiate it at a boundary and use a documented fallback. The new operation must define ordering, partial failure, limits, and cancellation before release. This example uses a new capability rather than pretending every old reader supports a stronger batch guarantee; test old binaries and semantic behavior separately.

#### Edge cases

Optional parameters can preserve source calls while a replaced signature breaks binaries; parameter renames affect named arguments.

#### Trade-offs

Keep low-cost compatibility adapters when useful; a major version signals a break but does not remove migration responsibility.

---

### Quick Revision

#### 30-second answer

Generics preserve type relationships and constraints expose required capabilities. Keep constraints minimal and remember they do not prove behavioral substitution. Covariance suits producers; contravariance suits consumers; mutable lists remain invariant. Variance conversions apply to reference-type arguments, and generic APIs can still box when values cross object/interface boundaries.

#### Common interview traps

- new() requires an accessible parameterless constructor and does not prove business validity; value-type defaults remain possible.
- `IEnumerable<int>` is not covariantly convertible to `IEnumerable<object>`; array covariance is a separate runtime-checked mechanism.
- Optional parameters can preserve source calls while a replaced signature breaks binaries; parameter renames affect named arguments.

---

## 9. Delegates, Events & the Observer Model

### 🔵 9.1 **(M)** What is a delegate? How does it differ from an interface?

#### Interview-ready answer

A delegate is a typed callable reference to a method and optional target. An interface groups a capability that may include several operations and stateful lifecycle semantics. Delegates fit small callbacks; interfaces fit cohesive collaborators. Capturing delegates can retain object graphs and allocate closures.

#### Brief explanation

Behavior can be represented by a named capability or a callable value. A delegate is concise for one operation, but captures can retain dependencies and state. An abstract base shares implementation/lifecycle and therefore commits extension semantics. Whichever representation is chosen, document whether it is pure, asynchronous, reusable, thread-safe, and resource-owning.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;

public interface IDiscountPolicy
{
    decimal Calculate(decimal subtotal);
}
public sealed class PercentageDiscount : IDiscountPolicy
{
    private readonly decimal _rate;
    public PercentageDiscount(decimal rate)
    {
        if (rate < 0 || rate > 1) throw new ArgumentOutOfRangeException(nameof(rate));
        _rate = rate;
    }
    public decimal Calculate(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        return subtotal * _rate;
    }
}
public sealed class PricingService
{
    private readonly IDiscountPolicy _discount;
    public PricingService(IDiscountPolicy discount) =>
        _discount = discount ?? throw new ArgumentNullException(nameof(discount));
    public decimal Net(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        decimal discount = _discount.Calculate(subtotal);
        if (discount < 0 || discount > subtotal)
            throw new InvalidOperationException("Policy violated discount contract");
        return subtotal - discount;
    }
}
```

##### How this code relates to the answer

PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Follow-up questions and answers

##### 🟣 When would you use each?

Use `Func<Order, decimal>` for a small calculation and IPaymentGateway for a remote capability with cancellation and result semantics. Choose a named interface when documentation, multiple operations, ownership, or evolution would be unclear in a bare callback.

#### Edge cases

A delegate is not automatically allocation-free; an interface does not automatically make a collaborator mockable in a useful way.

#### Trade-offs

Use the smallest representation that expresses the complete contract, and measure hot-path overhead only when material.

---

### 🔵 9.2 **(M)** What is the observer pattern?

#### Interview-ready answer

Observers subscribe to notifications from a subject so the subject need not know concrete consumers. It decouples notification producers from handlers but creates lifecycle, ordering, error, and concurrency obligations. An event is not a durable message bus and does not automatically buffer or retry delivery.

#### Brief explanation

Define synchronous notification semantics explicitly: invocation thread, ordering, exception policy, reentrancy, and subscription ownership. Field-like events restrict external invocation/replacement but retain handler targets. A synchronous multicast call stops at a thrown exception; async void cannot provide an awaitable completion/error result to the publisher.

**Sources:** [Event subscription ownership](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/how-to-subscribe-to-and-unsubscribe-from-events)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Threading;

public sealed class Publisher
{
    public event EventHandler? Changed;
    public void Notify() => Changed?.Invoke(this, EventArgs.Empty);
}
public sealed class Subscriber : IDisposable
{
    private Publisher? _publisher;
    public int Notifications { get; private set; }
    public Subscriber(Publisher publisher)
    {
        _publisher = publisher ?? throw new ArgumentNullException(nameof(publisher));
        publisher.Changed += Handle;
    }
    private void Handle(object? sender, EventArgs args) => Notifications++;
    public void Dispose()
    {
        Publisher? publisher = Interlocked.Exchange(ref _publisher, null);
        if (publisher is not null) publisher.Changed -= Handle;
    }
}
```

##### How this code relates to the answer

The subscriber retains the publisher needed for unsubscription, and Dispose removes the same named handler. Interlocked.Exchange makes repeated disposal remove it at most once. After disposal, later non-racing Notify calls do not increment Notifications. This example assumes serialized notification/handler use; an already-captured callback may still run during disposal, and Notifications is not a concurrent counter.

#### Follow-up questions and answers

##### 🟣 How does C#'s `event` implement it?

An event exposes subscription/unsubscription while the publisher controls ordinary invocation. A field-like event stores delegates referencing handler targets. The publisher must still define when handlers run, how exceptions are handled, and how subscriptions end.

#### Edge cases

Unsubscription can race with an already-captured invocation list; events are neither durable nor backpressured by default.

#### Trade-offs

Use events for simple immediate notifications; use awaitable streams/channels or durable messaging when completion/buffering/reliability matters.

---

### 🔵 9.3 **(S)** Difference between `event` and a public delegate field?

#### Interview-ready answer

External callers can normally add/remove event handlers but cannot replace or invoke the event. A public delegate field lets callers overwrite the invocation list or invoke it themselves. Event syntax protects the publisher's notification authority, not subscriber lifetime or thread safety.

#### Brief explanation

Define synchronous notification semantics explicitly: invocation thread, ordering, exception policy, reentrancy, and subscription ownership. Field-like events restrict external invocation/replacement but retain handler targets. A synchronous multicast call stops at a thrown exception; async void cannot provide an awaitable completion/error result to the publisher.

**Sources:** [Event subscription ownership](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/how-to-subscribe-to-and-unsubscribe-from-events)

#### Practical example

The explained code under question 9.2 in this section provides the relevant mechanism: The subscriber retains the publisher needed for unsubscription, and Dispose removes the same named handler. Interlocked.Exchange makes repeated disposal remove it at most once. After disposal, later non-racing Notify calls do not increment Notifications. This example assumes serialized notification/handler use; an already-captured callback may still run during disposal, and Notifications is not a concurrent counter.

#### Edge cases

Unsubscription can race with an already-captured invocation list; events are neither durable nor backpressured by default.

#### Trade-offs

Use events for simple immediate notifications; use awaitable streams/channels or durable messaging when completion/buffering/reliability matters.

---

### 🔵 9.4 **(S)** How can event subscriptions cause memory leaks?

#### Interview-ready answer

A long-lived publisher retains delegates that reference subscriber instances, keeping subscribers and their dependencies reachable after their useful lifetime. GC cannot collect reachable objects. Repeated transient construction can also cause duplicate delivery and an ever-growing invocation list.

#### Brief explanation

The reference path is often a long-lived root to publisher to delegate to subscriber to its dependencies. Disposing a subscriber only helps if cleanup removes the handler/token. Store the delegate or named handler, align ownership with a scope, and define in-flight callback behavior. Weak subscriptions avoid strong retention but can lose delivery and still need dead-entry cleanup.

**Sources:** [Dump and GC-root diagnostics](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-dump)

#### Practical example

The explained code under question 9.2 in this section provides the relevant mechanism: The subscriber retains the publisher needed for unsubscription, and Dispose removes the same named handler. Interlocked.Exchange makes repeated disposal remove it at most once. After disposal, later non-racing Notify calls do not increment Notifications. This example assumes serialized notification/handler use; an already-captured callback may still run during disposal, and Notifications is not a concurrent counter.

#### Follow-up questions and answers

##### 🟣 How would you find the leak?

Compare heap snapshots under equivalent load, identify growing subscriber counts, and inspect GC-root paths through event delegate targets to the publisher. Track active subscriptions and verify they fall after scopes/windows close.

##### 🟣 How would you fix it?

Store the subscription owner and unsubscribe deterministically in Dispose or a disposable token. Align lifetimes and avoid anonymous handlers that cannot be identified later. Disposal must actually remove the handler; merely implementing IDisposable does nothing.

##### 🟣 What about `WeakEventManager` or weak references?

WPF WeakEventManager can avoid strong subscriber retention for suitable UI events. Weak delivery can disappear when no other reference keeps the subscriber alive and is not appropriate for mandatory business processing. Weak references also require dead-entry cleanup and do not replace a clear lifecycle contract.

#### Edge cases

A collectible cycle without a live root is not itself a managed leak; a long-lived publisher is the important retention source.

#### Trade-offs

Deterministic tokens give clear ownership; weak events fit optional UI observation, not mandatory business effects.

---

### 🔵 9.5 **(S)** How do you handle a handler that throws in a multicast delegate?

#### Interview-ready answer

Ordinary synchronous invocation stops at the first thrown exception. Decide whether the contract is fail-fast or isolates each subscriber; for isolation, enumerate handlers and record individual failures without silently declaring success. Invoke outside publisher locks where possible to avoid reentrancy/deadlock problems.

#### Brief explanation

Define synchronous notification semantics explicitly: invocation thread, ordering, exception policy, reentrancy, and subscription ownership. Field-like events restrict external invocation/replacement but retain handler targets. A synchronous multicast call stops at a thrown exception; async void cannot provide an awaitable completion/error result to the publisher.

**Sources:** [Event subscription ownership](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/how-to-subscribe-to-and-unsubscribe-from-events)

#### Practical example

The explained code under question 9.2 in this section provides the relevant mechanism: The subscriber retains the publisher needed for unsubscription, and Dispose removes the same named handler. Interlocked.Exchange makes repeated disposal remove it at most once. After disposal, later non-racing Notify calls do not increment Notifications. This example assumes serialized notification/handler use; an already-captured callback may still run during disposal, and Notifications is not a concurrent counter.

#### Follow-up questions and answers

##### 🟣 What about an `async void` handler?

Its asynchronous failure is not represented in an awaitable task returned to the publisher. Use it only where a framework event signature requires void and catch/report inside the handler. For application-owned asynchronous notifications, use `Func<..., Task>` or another awaitable contract with explicit completion/error policy.

#### Edge cases

Unsubscription can race with an already-captured invocation list; events are neither durable nor backpressured by default.

#### Trade-offs

Use events for simple immediate notifications; use awaitable streams/channels or durable messaging when completion/buffering/reliability matters.

---

### 🔵 9.6 **(S)** What's the lifetime contract between a publisher and its subscribers?

#### Interview-ready answer

Specify who owns subscriptions, when they end, whether callbacks can race with disposal, and whether the publisher retains strong references. A subscriber should not silently outlive its scope because it subscribed. Deterministic tokens make ownership visible and composable.

#### Brief explanation

The reference path is often a long-lived root to publisher to delegate to subscriber to its dependencies. Disposing a subscriber only helps if cleanup removes the handler/token. Store the delegate or named handler, align ownership with a scope, and define in-flight callback behavior. Weak subscriptions avoid strong retention but can lose delivery and still need dead-entry cleanup.

**Sources:** [Dump and GC-root diagnostics](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-dump)

#### Practical example

The explained code under question 9.2 in this section provides the relevant mechanism: The subscriber retains the publisher needed for unsubscription, and Dispose removes the same named handler. Interlocked.Exchange makes repeated disposal remove it at most once. After disposal, later non-racing Notify calls do not increment Notifications. This example assumes serialized notification/handler use; an already-captured callback may still run during disposal, and Notifications is not a concurrent counter.

#### Follow-up questions and answers

##### 🟣 How would you design a system that doesn't leak by construction?

Return an IDisposable subscription token owned by a scope, remove handlers on disposal, and monitor subscription counts. A scoped event bus or owned channel consumer can simplify lifetime alignment. Also define in-flight callback behavior; unsubscription alone does not prove no callback is already executing.

#### Edge cases

A collectible cycle without a live root is not itself a managed leak; a long-lived publisher is the important retention source.

#### Trade-offs

Deterministic tokens give clear ownership; weak events fit optional UI observation, not mandatory business effects.

---

### 🔵 9.7 **(L)** When would you use `IObservable<T>` or channels instead of events?

#### Interview-ready answer

Use IObservable for composable push streams with completion/error semantics and subscription disposal. Use channels for asynchronous producer/consumer handoff, bounded buffering, and backpressure. Ordinary events fit immediate in-process notifications. Standard observables are not automatically backpressured, and a channel with multiple readers is usually work distribution rather than broadcast.

#### Brief explanation

A bounded channel controls queued work and can make producers wait when capacity is exhausted. Capacity bounds queued items, not all in-flight work or external memory. Multiple readers normally distribute items rather than broadcast them. IObservable supplies push-stream completion/error semantics but standard observables do not automatically implement backpressure.

**Sources:** [Channels and bounded handoff](https://learn.microsoft.com/en-us/dotnet/core/extensions/channels)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System.Threading;
using System.Threading.Channels;
using System.Threading.Tasks;

public static class ImportQueue
{
    public static Channel<string> Create() => Channel.CreateBounded<string>(
        new BoundedChannelOptions(100)
        {
            FullMode = BoundedChannelFullMode.Wait,
            SingleReader = true,
            SingleWriter = false
        });
    public static async Task DrainAsync(ChannelReader<string> reader,
        CancellationToken cancellationToken)
    {
        await foreach (string row in reader.ReadAllAsync(cancellationToken))
        {
            _ = row.Length; // Replace with the owned processing operation.
        }
    }
}
```

##### How this code relates to the answer

Wait mode makes WriteAsync wait when capacity is exhausted. The owner completes the writer and awaits the drain; SingleReader is a promise that only one read loop runs. This is a queue/lifecycle excerpt, not a durable production importer. Capacity bounds queued items, not all in-flight memory, and multiple readers distribute work rather than broadcast it.

#### Edge cases

SingleReader/SingleWriter options are promises by the caller; incorrect configuration can violate assumptions.

#### Trade-offs

Choose events for immediate notification, observables for stream composition, and channels for asynchronous handoff/backpressure.

---

### Quick Revision

#### 30-second answer

Delegates represent callable behavior; events control subscription and publisher invocation authority. Define threading, errors, ordering, and lifetime. Long-lived publishers can retain subscribers, so own disposable subscriptions. Avoid application async void. Use observables for stream composition and bounded channels for asynchronous handoff/backpressure, not as automatic durable broadcast.

#### Common interview traps

- A delegate is not automatically allocation-free; an interface does not automatically make a collaborator mockable in a useful way.
- Unsubscription can race with an already-captured invocation list; events are neither durable nor backpressured by default.
- A collectible cycle without a live root is not itself a managed leak; a long-lived publisher is the important retention source.
- SingleReader/SingleWriter options are promises by the caller; incorrect configuration can violate assumptions.

---

## 10. Object Lifetime & Resources

### 🔵 10.1 **(M)** What is `IDisposable`? What does `using` do?

#### Interview-ready answer

IDisposable defines deterministic resource cleanup through Dispose. Using ensures cleanup on scope exit, including exceptions, by lowering to try/finally-style behavior. It does not free the object's managed memory immediately; the object can remain reachable. Await using uses IAsyncDisposable when cleanup is asynchronous.

#### Brief explanation

Cleanup and managed memory reclamation are separate. Dispose releases owned resources and should be idempotent; GC later reclaims unreachable managed storage. Use try/finally/using and await using for asynchronous cleanup. A sealed managed-resource owner does not need a finalizer; SafeHandle is preferred for native handles.

**Sources:** [Dispose implementation and ownership](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/implementing-dispose)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.IO;
using System.Threading;

public sealed class OwnedFile : IDisposable
{
    private FileStream? _stream;
    public OwnedFile(string path) => _stream = File.OpenRead(path);
    public int ReadByte()
    {
        FileStream stream = _stream ?? throw new ObjectDisposedException(nameof(OwnedFile));
        return stream.ReadByte();
    }
    public void Dispose() => Interlocked.Exchange(ref _stream, null)?.Dispose();
}
```

##### How this code relates to the answer

OwnedFile creates and owns its stream, disposes it once, and rejects use after disposal. FileStream manages its native handle through runtime-supported ownership, so this wrapper does not need a custom finalizer. The exchange supports idempotent cleanup, not concurrent ReadByte/Dispose safety; callers must serialize those operations. Using an OwnedFile closes the resource on normal/exceptional scope exit but does not immediately reclaim managed memory.

#### Edge cases

Do not dispose borrowed injected services; finalization is nondeterministic and not guaranteed as an application shutdown protocol.

#### Trade-offs

Use the simplest correct ownership pattern; full inheritable Dispose(bool) is justified by extension/native-resource needs, not every class.

---

### 🔵 10.2 **(M)** What is the difference between disposal and finalization?

#### Interview-ready answer

Disposal is explicit, deterministic cleanup by the owner. Finalization is nondeterministic fallback invoked by the runtime for eligible unreachable finalizable objects. GC does not generally call Dispose. Prefer deterministic disposal and SafeHandle for native resources; finalizers are not reliable shutdown hooks.

#### Brief explanation

Cleanup and managed memory reclamation are separate. Dispose releases owned resources and should be idempotent; GC later reclaims unreachable managed storage. Use try/finally/using and await using for asynchronous cleanup. A sealed managed-resource owner does not need a finalizer; SafeHandle is preferred for native handles.

**Sources:** [Dispose implementation and ownership](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/implementing-dispose)

#### Practical example

The explained code under question 10.1 in this section provides the relevant mechanism: OwnedFile creates and owns its stream, disposes it once, and rejects use after disposal. FileStream manages its native handle through runtime-supported ownership, so this wrapper does not need a custom finalizer. The exchange supports idempotent cleanup, not concurrent ReadByte/Dispose safety; callers must serialize those operations. Using an OwnedFile closes the resource on normal/exceptional scope exit but does not immediately reclaim managed memory.

#### Edge cases

Do not dispose borrowed injected services; finalization is nondeterministic and not guaranteed as an application shutdown protocol.

#### Trade-offs

Use the simplest correct ownership pattern; full inheritable Dispose(bool) is justified by extension/native-resource needs, not every class.

---

### 🔵 10.3 **(S)** What is the dispose pattern?

#### Interview-ready answer

A sealed type owning only managed disposable resources can use a simple idempotent Dispose. An inheritable resource owner commonly uses public Dispose plus protected virtual Dispose(bool); direct unmanaged ownership may require finalization, but SafeHandle is preferred. Do not add a finalizer merely because the type implements IDisposable.

#### Brief explanation

Cleanup and managed memory reclamation are separate. Dispose releases owned resources and should be idempotent; GC later reclaims unreachable managed storage. Use try/finally/using and await using for asynchronous cleanup. A sealed managed-resource owner does not need a finalizer; SafeHandle is preferred for native handles.

**Sources:** [Dispose implementation and ownership](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/implementing-dispose)

#### Practical example

The explained code under question 10.1 in this section provides the relevant mechanism: OwnedFile creates and owns its stream, disposes it once, and rejects use after disposal. FileStream manages its native handle through runtime-supported ownership, so this wrapper does not need a custom finalizer. The exchange supports idempotent cleanup, not concurrent ReadByte/Dispose safety; callers must serialize those operations. Using an OwnedFile closes the resource on normal/exceptional scope exit but does not immediately reclaim managed memory.

#### Follow-up questions and answers

##### 🟣 Why call `GC.SuppressFinalize`?

It tells the runtime finalization is unnecessary after deterministic cleanup. It is meaningful for finalizable types and conventional in extensible dispose patterns; it does not force collection or dispose child objects. A type with no finalizer does not need it to reclaim managed memory.

#### Edge cases

Do not dispose borrowed injected services; finalization is nondeterministic and not guaranteed as an application shutdown protocol.

#### Trade-offs

Use the simplest correct ownership pattern; full inheritable Dispose(bool) is justified by extension/native-resource needs, not every class.

---

### 🔵 10.4 **(S)** If a disposable is passed into a method, who owns it?

#### Interview-ready answer

Passing a reference does not transfer ownership by itself. The usual contract is borrowing: the caller or container remains responsible for disposal. If the callee accepts ownership, make that explicit and define when disposal occurs, including failure paths. Shared references do not imply shared cleanup authority.

#### Brief explanation

Specify borrowed, owned, transferred, and retained references. The owner must wait for relevant asynchronous work before disposal, while borrowers must not end the shared resource's lifetime. Subscription tokens, leases, and operation-specific streams can be owned by a consumer even when the underlying provider is borrowed. Make this visible in documentation and scope structure.

**Sources:** [Dispose implementation and ownership](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/implementing-dispose)

#### Code example

Contract/coordinator excerpt. Requires Microsoft.Extensions.DependencyInjection and a registered scoped IScopedImport implementation; the host owns the container.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
using Microsoft.Extensions.DependencyInjection;

public interface IScopedImport
{
    Task RunAsync(CancellationToken cancellationToken);
}
public sealed class ImportCoordinator
{
    private readonly IServiceScopeFactory _scopes;
    public ImportCoordinator(IServiceScopeFactory scopes) =>
        _scopes = scopes ?? throw new ArgumentNullException(nameof(scopes));
    public async Task RunOnceAsync(CancellationToken cancellationToken)
    {
        await using var scope = _scopes.CreateAsyncScope();
        var import = scope.ServiceProvider.GetRequiredService<IScopedImport>();
        await import.RunAsync(cancellationToken);
    }
}
```

##### How this code relates to the answer

The long-lived coordinator stores only the scope factory, not a scoped worker. Each operation creates an owned async scope and awaits the worker before scope disposal, preventing ordinary scope escape. The container owns the resolved worker; the coordinator does not dispose it separately. Concurrent calls create separate scopes, while shutdown must still await/cancel outstanding operations.

#### Follow-up questions and answers

##### 🟣 How would you document ownership?

State whether the parameter is borrowed, transferred, or retained, whether leaveOpen applies, and whether returned objects are caller-owned. Document asynchronous completion boundaries and whether use may continue after the call. Prefer names/factories that make transfer visible.

#### Edge cases

Passing a disposable does not transfer ownership; a shared reference is not permission for multiple independent disposers.

#### Trade-offs

One explicit owner is simplest; reference-counted leases can support sharing but add synchronization and failure complexity.

---

### 🔵 10.5 **(S)** What is a captive dependency? How does it manifest?

#### Interview-ready answer

A longer-lived object retains a dependency whose intended scope is shorter, such as a singleton capturing a request DbContext. It can cause stale state, cross-request access, concurrency faults, or use-after-disposal. A captured transient is not automatically invalid, but it must tolerate the retaining lifetime and concurrent use.

#### Brief explanation

A lifetime choice controls sharing and cleanup, not just creation frequency. Singleton state must tolerate concurrent use; scoped state must not escape its scope; container-owned disposables are cleaned up by the container. A singleton needing scoped work should create an operation scope or use an appropriate factory and await completion inside it.

**Sources:** [DI lifetimes and disposal guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines)

#### Practical example

The explained code under question 10.4 in this section provides the relevant mechanism: The long-lived coordinator stores only the scope factory, not a scoped worker. Each operation creates an owned async scope and awaits the worker before scope disposal, preventing ordinary scope escape. The container owns the resolved worker; the coordinator does not dispose it separately. Concurrent calls create separate scopes, while shutdown must still await/cancel outstanding operations.

#### Edge cases

Externally supplied instances generally remain externally owned; resolving scoped services from the root can prolong them until shutdown.

#### Trade-offs

Prefer lifetimes matching state ownership; use validation to catch mismatches rather than masking them with service lookup.

---

### 🔵 10.6 **(S)** What happens if a singleton captures a scoped disposable?

#### Interview-ready answer

With scope validation it can fail during resolution/startup. Without it, a root-resolved scoped service can effectively live until provider shutdown, while a service captured from a short scope can later be disposed and still referenced. The exact symptom depends on how the dependency was obtained.

#### Brief explanation

A lifetime choice controls sharing and cleanup, not just creation frequency. Singleton state must tolerate concurrent use; scoped state must not escape its scope; container-owned disposables are cleaned up by the container. A singleton needing scoped work should create an operation scope or use an appropriate factory and await completion inside it.

**Sources:** [DI lifetimes and disposal guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines)

#### Practical example

The explained code under question 10.4 in this section provides the relevant mechanism: The long-lived coordinator stores only the scope factory, not a scoped worker. Each operation creates an owned async scope and awaits the worker before scope disposal, preventing ordinary scope escape. The container owns the resolved worker; the coordinator does not dispose it separately. Concurrent calls create separate scopes, while shutdown must still await/cancel outstanding operations.

#### Follow-up questions and answers

##### 🟣 What's the symptom in production?

Expect stale request state, tenant leakage, concurrent DbContext use, retained memory, or ObjectDisposedException after a scope ends. Trace scope creation and resolution rather than assuming every captive dependency fails the same way.

#### Edge cases

Externally supplied instances generally remain externally owned; resolving scoped services from the root can prolong them until shutdown.

#### Trade-offs

Prefer lifetimes matching state ownership; use validation to catch mismatches rather than masking them with service lookup.

---

### 🔵 10.7 **(S)** What is `SafeHandle` and why is it preferred over a finalizer?

#### Interview-ready answer

SafeHandle centralizes native handle ownership and release in a runtime-supported abstraction. It reduces custom finalizer complexity and supports safe interop lifetime handling. Your wrapper still disposes it deterministically; SafeHandle provides a fallback rather than making resource leaks acceptable.

#### Brief explanation

Wrap native handles with the appropriate SafeHandle implementation and dispose it deterministically. The runtime-supported fallback reduces custom finalizer risk and helps interop calls maintain handle lifetime. Your higher-level wrapper can then avoid a custom finalizer when it owns only the SafeHandle and other managed resources.

**Sources:** [SafeHandle and unmanaged cleanup](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/unmanaged)

#### Practical example

The explained code under question 10.1 in this section provides the relevant mechanism: OwnedFile creates and owns its stream, disposes it once, and rejects use after disposal. FileStream manages its native handle through runtime-supported ownership, so this wrapper does not need a custom finalizer. The exchange supports idempotent cleanup, not concurrent ReadByte/Dispose safety; callers must serialize those operations. Using an OwnedFile closes the resource on normal/exceptional scope exit but does not immediately reclaim managed memory.

#### Edge cases

Do not double-own a raw handle or close it while another native operation is using it; ownership transfer must be explicit.

#### Trade-offs

SafeHandle adds a wrapper but centralizes reliability; custom finalizers should be a last resort for unsupported native ownership.

---

### 🔵 10.8 **(S)** A service intermittently throws `ObjectDisposedException`. How would you trace ownership and lifetime?

#### Interview-ready answer

Capture creation, scope, use, and disposal paths with safe instance identifiers and timestamps. Check singleton captures, fire-and-forget tasks, manually disposed injected services, shared streams, and callbacks racing with shutdown. Fix the owner/lifetime mismatch rather than retrying use of an already disposed instance.

#### Brief explanation

Specify borrowed, owned, transferred, and retained references. The owner must wait for relevant asynchronous work before disposal, while borrowers must not end the shared resource's lifetime. Subscription tokens, leases, and operation-specific streams can be owned by a consumer even when the underlying provider is borrowed. Make this visible in documentation and scope structure.

**Sources:** [Dispose implementation and ownership](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/implementing-dispose)

#### Practical example

The explained code under question 10.4 in this section provides the relevant mechanism: The long-lived coordinator stores only the scope factory, not a scoped worker. Each operation creates an owned async scope and awaits the worker before scope disposal, preventing ordinary scope escape. The container owns the resolved worker; the coordinator does not dispose it separately. Concurrent calls create separate scopes, while shutdown must still await/cancel outstanding operations.

#### Edge cases

Passing a disposable does not transfer ownership; a shared reference is not permission for multiple independent disposers.

#### Trade-offs

One explicit owner is simplest; reference-counted leases can support sharing but add synchronization and failure complexity.

---

### 🔵 10.9 **(L)** What's your rule for ownership of disposable resources?

#### Interview-ready answer

One explicit owner disposes each resource; borrowers do not. Containers own instances they create according to registration semantics, while externally supplied instances generally remain externally owned. Await all work before ending its scope, dispose subscriptions/timers, and document transfer and concurrency rules at every boundary.

#### Brief explanation

Specify borrowed, owned, transferred, and retained references. The owner must wait for relevant asynchronous work before disposal, while borrowers must not end the shared resource's lifetime. Subscription tokens, leases, and operation-specific streams can be owned by a consumer even when the underlying provider is borrowed. Make this visible in documentation and scope structure.

**Sources:** [Dispose implementation and ownership](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/implementing-dispose)

#### Practical example

The explained code under question 10.4 in this section provides the relevant mechanism: The long-lived coordinator stores only the scope factory, not a scoped worker. Each operation creates an owned async scope and awaits the worker before scope disposal, preventing ordinary scope escape. The container owns the resolved worker; the coordinator does not dispose it separately. Concurrent calls create separate scopes, while shutdown must still await/cancel outstanding operations.

#### Edge cases

Passing a disposable does not transfer ownership; a shared reference is not permission for multiple independent disposers.

#### Trade-offs

One explicit owner is simplest; reference-counted leases can support sharing but add synchronization and failure complexity.

---

### Quick Revision

#### 30-second answer

Disposal is deterministic resource cleanup; GC and finalization are different mechanisms. Give each resource one owner and treat other references as borrowers. Use SafeHandle for native ownership and simple disposal for sealed managed-resource owners. Align DI scopes with awaited work and diagnose captive dependencies rather than retrying disposed instances.

#### Common interview traps

- Do not dispose borrowed injected services; finalization is nondeterministic and not guaranteed as an application shutdown protocol.
- Passing a disposable does not transfer ownership; a shared reference is not permission for multiple independent disposers.
- Externally supplied instances generally remain externally owned; resolving scoped services from the root can prolong them until shutdown.
- Do not double-own a raw handle or close it while another native operation is using it; ownership transfer must be explicit.

---

## 11. Design Quality: Cohesion, Coupling, Separation of Concerns

### 🔵 11.1 **(M)** What is cohesion? What is coupling?

#### Interview-ready answer

Cohesion measures how strongly a type's responsibilities belong together; coupling describes its dependence on other parts. High cohesion and intentional low coupling help changes stay local. Neither is a raw class-size count: a small type can mix unrelated concerns, and a larger algorithm can be cohesive.

#### Brief explanation

Use business ownership and change history to find responsibility clusters. Pricing, storage, and email presentation can change independently, while an order's related state transitions belong together. Keep a use-case coordinator explicit after extracting policies. A dependency bag or service locator reduces constructor length without reducing actual responsibility or coupling.

**Sources:** [DI lifetimes and disposal guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;

public interface IDiscountPolicy
{
    decimal Calculate(decimal subtotal);
}
public sealed class PercentageDiscount : IDiscountPolicy
{
    private readonly decimal _rate;
    public PercentageDiscount(decimal rate)
    {
        if (rate < 0 || rate > 1) throw new ArgumentOutOfRangeException(nameof(rate));
        _rate = rate;
    }
    public decimal Calculate(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        return subtotal * _rate;
    }
}
public sealed class PricingService
{
    private readonly IDiscountPolicy _discount;
    public PricingService(IDiscountPolicy discount) =>
        _discount = discount ?? throw new ArgumentNullException(nameof(discount));
    public decimal Net(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        decimal discount = _discount.Calculate(subtotal);
        if (discount < 0 || discount > subtotal)
            throw new InvalidOperationException("Policy violated discount contract");
        return subtotal - discount;
    }
}
```

##### How this code relates to the answer

PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Follow-up questions and answers

##### 🟣 How does each affect maintainability?

Cohesive types let a maintainer understand one purpose and change it independently. Excessive coupling propagates changes across consumers, tests, and deployments. Some coupling is necessary; minimize volatile and accidental dependencies rather than attempting a disconnected system.

#### Edge cases

Line counts and dependency counts are warning signals, not automatic proof of SRP violations.

#### Trade-offs

Extract cohesive behavior with its data; avoid turning one readable workflow into dozens of pass-through services.

---

### 🔵 11.2 **(M)** What is separation of concerns?

#### Interview-ready answer

It places different kinds of policy in clear boundaries: domain decisions, application orchestration, persistence, transport, and presentation. The goal is independent reasoning and change, not a separate class for every line. Keep the end-to-end workflow understandable after separation.

#### Brief explanation

Use business ownership and change history to find responsibility clusters. Pricing, storage, and email presentation can change independently, while an order's related state transitions belong together. Keep a use-case coordinator explicit after extracting policies. A dependency bag or service locator reduces constructor length without reducing actual responsibility or coupling.

**Sources:** [DI lifetimes and disposal guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines)

#### Practical example

The explained code under question 11.1 in this section provides the relevant mechanism: PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Follow-up questions and answers

##### 🟣 How would you detect a violation?

Inspect a real change: does changing an email template alter pricing tests, or does changing SQL require editing domain rules? Review dependency clusters, method effects, and change history. Unrelated failure/setup requirements are strong evidence.

#### Edge cases

Line counts and dependency counts are warning signals, not automatic proof of SRP violations.

#### Trade-offs

Extract cohesive behavior with its data; avoid turning one readable workflow into dozens of pass-through services.

---

### 🔵 11.3 **(S)** What's the difference between low coupling and no coupling?

#### Interview-ready answer

Low coupling means dependencies are narrow, intentional, and stable. No coupling would mean components cannot meaningfully collaborate. An interface does not erase coupling; callers still depend on its semantics, failure behavior, timing, and versioning.

#### Brief explanation

Distinguish compile-time references, runtime calls, data ownership, and deployment coupling. Core policy can own a port while infrastructure implements it and the host wires it. A clean source graph can still have shared tables or synchronous release coupling. Trace real change/failure scenarios and enforce the rules that protect meaningful boundaries.

**Sources:** [Traditional layers and Clean dependency direction](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)

#### Follow-up questions and answers

##### 🟣 When is coupling actually good?

Within one consistency boundary or a cohesive algorithm, explicit coupling preserves necessary invariants. An order and its lines may need to change atomically. Removing that relationship behind many independent services can make correctness harder rather than improve design.

#### Edge cases

Interfaces do not erase semantic coupling; namespaces alone do not enforce isolation.

#### Trade-offs

Use project/module boundaries proportionate to complexity, not mandatory projects for every concern.

---

### 🔵 11.4 **(S)** What is dependency injection?

#### Interview-ready answer

Dependency injection supplies collaborators from outside instead of constructing them internally. Constructor injection makes required dependencies explicit and allows composition at the application boundary. It is a wiring technique; it does not by itself guarantee good abstractions, safe lifetimes, or dependency inversion.

#### Brief explanation

A lifetime choice controls sharing and cleanup, not just creation frequency. Singleton state must tolerate concurrent use; scoped state must not escape its scope; container-owned disposables are cleaned up by the container. A singleton needing scoped work should create an operation scope or use an appropriate factory and await completion inside it.

**Sources:** [DI lifetimes and disposal guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines)

#### Code example

Contract/coordinator excerpt. Requires Microsoft.Extensions.DependencyInjection and a registered scoped IScopedImport implementation; the host owns the container.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
using Microsoft.Extensions.DependencyInjection;

public interface IScopedImport
{
    Task RunAsync(CancellationToken cancellationToken);
}
public sealed class ImportCoordinator
{
    private readonly IServiceScopeFactory _scopes;
    public ImportCoordinator(IServiceScopeFactory scopes) =>
        _scopes = scopes ?? throw new ArgumentNullException(nameof(scopes));
    public async Task RunOnceAsync(CancellationToken cancellationToken)
    {
        await using var scope = _scopes.CreateAsyncScope();
        var import = scope.ServiceProvider.GetRequiredService<IScopedImport>();
        await import.RunAsync(cancellationToken);
    }
}
```

##### How this code relates to the answer

The long-lived coordinator stores only the scope factory, not a scoped worker. Each operation creates an owned async scope and awaits the worker before scope disposal, preventing ordinary scope escape. The container owns the resolved worker; the coordinator does not dispose it separately. Concurrent calls create separate scopes, while shutdown must still await/cancel outstanding operations.

#### Follow-up questions and answers

##### 🟣 How does it improve testability?

Tests can supply a deterministic clock, fake gateway, or in-memory boundary without changing business code. The real gain is control over effects. Mocking every internal class can still create brittle tests despite extensive injection.

##### 🟣 What does it not solve?

It does not fix god objects, unclear contracts, unsafe shared state, remote consistency, or inappropriate ownership. Injecting a concrete database client still couples policy to that client unless the architecture deliberately accepts it.

#### Edge cases

Externally supplied instances generally remain externally owned; resolving scoped services from the root can prolong them until shutdown.

#### Trade-offs

Prefer lifetimes matching state ownership; use validation to catch mismatches rather than masking them with service lookup.

---

### 🔵 11.5 **(S)** What is a composition root?

#### Interview-ready answer

It is the application boundary where concrete collaborators, policies, lifetimes, and configuration are assembled. Keep registration and service-provider access there rather than in domain methods. A host may have explicit sub-roots for plugins or background scopes, but ownership must remain visible.

#### Brief explanation

A lifetime choice controls sharing and cleanup, not just creation frequency. Singleton state must tolerate concurrent use; scoped state must not escape its scope; container-owned disposables are cleaned up by the container. A singleton needing scoped work should create an operation scope or use an appropriate factory and await completion inside it.

**Sources:** [DI lifetimes and disposal guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines)

#### Practical example

The explained code under question 11.4 in this section provides the relevant mechanism: The long-lived coordinator stores only the scope factory, not a scoped worker. Each operation creates an owned async scope and awaits the worker before scope disposal, preventing ordinary scope escape. The container owns the resolved worker; the coordinator does not dispose it separately. Concurrent calls create separate scopes, while shutdown must still await/cancel outstanding operations.

#### Follow-up questions and answers

##### 🟣 Why does it matter?

It centralizes implementation choices and lifetime validation while allowing business code to depend on meaningful contracts. It makes the object graph reviewable and avoids hidden runtime lookup through a service locator.

#### Edge cases

Externally supplied instances generally remain externally owned; resolving scoped services from the root can prolong them until shutdown.

#### Trade-offs

Prefer lifetimes matching state ownership; use validation to catch mismatches rather than masking them with service lookup.

---

### 🔵 11.6 **(S)** A service has 15 constructor dependencies. What does this indicate?

#### Interview-ready answer

It suggests several responsibilities or a large orchestration role, but the count alone is not proof. Map methods to dependencies and reasons to change. Split cohesive business capabilities rather than replacing the constructor with IServiceProvider or a dependency bag that hides the same coupling.

#### Brief explanation

Use business ownership and change history to find responsibility clusters. Pricing, storage, and email presentation can change independently, while an order's related state transitions belong together. Keep a use-case coordinator explicit after extracting policies. A dependency bag or service locator reduces constructor length without reducing actual responsibility or coupling.

**Sources:** [DI lifetimes and disposal guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines)

#### Practical example

The explained code under question 11.1 in this section provides the relevant mechanism: PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Follow-up questions and answers

##### 🟣 How would you choose new responsibility boundaries?

Cluster operations by invariant, business owner, lifecycle, and dependency usage. Extract pricing, persistence, payment, and notification boundaries when they change independently. Keep a thin explicit coordinator for the use case and test the sequence at that boundary.

#### Edge cases

Line counts and dependency counts are warning signals, not automatic proof of SRP violations.

#### Trade-offs

Extract cohesive behavior with its data; avoid turning one readable workflow into dozens of pass-through services.

---

### 🔵 11.7 **(L)** How do you measure cohesion and coupling in practice?

#### Interview-ready answer

Combine dependency graphs, fan-in/fan-out, cycles, method/field usage, change coupling, and time to implement a representative change. Treat metrics as prompts for investigation, not automatic refactoring commands. Review test setup and incident blast radius to capture operational coupling not visible in source references.

#### Brief explanation

Evaluate one real workflow, one failure path, and one likely change. Ask which invariant, variation, ownership, or compatibility boundary each type protects. Use change history, dependency graphs, test setup, and operational evidence. Metrics are prompts for investigation, not proof that a design must be split or generalized.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Edge cases

A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

#### Trade-offs

Prefer the simplest design meeting constraints, with reversible seams and measured optimized kernels.

---

### 🔵 11.8 **(A)** How do you keep a domain model pure when frameworks and ORMs push for leaks?

#### Interview-ready answer

Keep framework configuration in infrastructure, use supported field/constructor mapping, and define boundary DTOs. If persistence requirements distort invariants, introduce a separate persistence model with explicit rehydration validation. Purity is a means to reliable change, so weigh mapping overhead against domain complexity rather than imposing one model universally.

#### Brief explanation

Check actual mapping capabilities before exposing setters. EF Core supports backing fields and parameterized constructors for mapped scalar properties, while navigation binding and lazy proxies have constraints. Field materialization can bypass business mutation methods, so validate stored-state assumptions and integration-test rehydration. Separate models when persistence shape materially distorts the domain.

**Sources:** [EF Core constructor binding](https://learn.microsoft.com/en-us/ef/core/modeling/constructors) · [EF Core backing fields](https://learn.microsoft.com/en-us/ef/core/modeling/backing-field)

#### Code example

Entity/configuration excerpt requiring Microsoft.EntityFrameworkCore. The host supplies a DbContext/provider and applies AccountMapping; navigation/proxy mapping is not demonstrated.

```csharp
using System;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;

public sealed class Account
{
    public Guid Id { get; private set; }
    public string Name { get; private set; }
    public Account(Guid id, string name)
    {
        if (id == Guid.Empty) throw new ArgumentException("ID required", nameof(id));
        if (string.IsNullOrWhiteSpace(name)) throw new ArgumentException("Name required", nameof(name));
        (Id, Name) = (id, name);
    }
}
public sealed class AccountMapping : IEntityTypeConfiguration<Account>
{
    public void Configure(EntityTypeBuilder<Account> builder)
    {
        builder.HasKey(x => x.Id);
        builder.Property(x => x.Id).ValueGeneratedNever();
        builder.Property(x => x.Name).IsRequired().HasMaxLength(200);
    }
}
```

##### How this code relates to the answer

EF Core can bind id/name to mapped scalar properties and treat private setters as mapped writable properties. No public setter or parameterless constructor is introduced. ValueGeneratedNever matches the domain-owned nonempty ID policy. IsRequired/HasMaxLength are persistence constraints, not a complete whitespace/domain validator. Apply the configuration in a real DbContext and test materialization with the actual provider.

#### Edge cases

Private setters do not prove loaded data is valid; legacy rows and partial graphs can violate assumptions.

#### Trade-offs

One model reduces mapping; separate models isolate evolution but add translation, allocation, and correctness work.

---

### Quick Revision

#### 30-second answer

Cohesion follows related policy and state; coupling should be intentional and stable, not absent. Separate domain decisions from orchestration and mechanisms. Injection supplies collaborators, while the composition root owns wiring and lifetimes. Many dependencies are a signal to inspect change boundaries, not a reason to hide the graph behind a service locator.

#### Common interview traps

- Line counts and dependency counts are warning signals, not automatic proof of SRP violations.
- Interfaces do not erase semantic coupling; namespaces alone do not enforce isolation.
- Externally supplied instances generally remain externally owned; resolving scoped services from the root can prolong them until shutdown.
- A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

---

## 12. SOLID Principles

### 🔵 12.1 **(M)** What does the Single Responsibility Principle mean?

#### Interview-ready answer

A module should have one cohesive reason to change, usually aligned with a policy or stakeholder responsibility. It does not mean one method or one operation. An order can own several related transitions while persistence and notification change for different reasons.

#### Brief explanation

Use business ownership and change history to find responsibility clusters. Pricing, storage, and email presentation can change independently, while an order's related state transitions belong together. Keep a use-case coordinator explicit after extracting policies. A dependency bag or service locator reduces constructor length without reducing actual responsibility or coupling.

**Sources:** [DI lifetimes and disposal guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;

public interface IDiscountPolicy
{
    decimal Calculate(decimal subtotal);
}
public sealed class PercentageDiscount : IDiscountPolicy
{
    private readonly decimal _rate;
    public PercentageDiscount(decimal rate)
    {
        if (rate < 0 || rate > 1) throw new ArgumentOutOfRangeException(nameof(rate));
        _rate = rate;
    }
    public decimal Calculate(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        return subtotal * _rate;
    }
}
public sealed class PricingService
{
    private readonly IDiscountPolicy _discount;
    public PricingService(IDiscountPolicy discount) =>
        _discount = discount ?? throw new ArgumentNullException(nameof(discount));
    public decimal Net(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        decimal discount = _discount.Calculate(subtotal);
        if (discount < 0 || discount > subtotal)
            throw new InvalidOperationException("Policy violated discount contract");
        return subtotal - discount;
    }
}
```

##### How this code relates to the answer

PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Follow-up questions and answers

##### 🟣 What is a "responsibility"?

It is a cohesive policy obligation or change axis, not simply a verb. Pricing rules, database storage, and email presentation have different owners and evolution pressures even if one checkout workflow invokes all three.

##### 🟣 How would you find multiple responsibilities in a class?

Inspect method/dependency clusters and commit history. If unrelated teams change different regions or tests require independent external systems for local rule checks, extract the corresponding policies. Do not split tightly related state transitions merely to lower a method count.

#### Edge cases

Line counts and dependency counts are warning signals, not automatic proof of SRP violations.

#### Trade-offs

Extract cohesive behavior with its data; avoid turning one readable workflow into dozens of pass-through services.

---

### 🔵 12.2 **(M)** What does the Open/Closed Principle mean?

#### Interview-ready answer

Stable code should support anticipated variation through extension rather than repeated edits to its core algorithm. A payment workflow can accept a new gateway implementation without changing validation. The principle applies at chosen variation seams, not to every possible future requirement.

#### Brief explanation

Separate policy execution from selection. A workflow calls a gateway/policy without knowing provider types; a validated registry or composition root chooses the implementation. Preserve common input validation and consistent outcomes. This is especially useful when additions are frequent and independently owned; a small stable switch may remain the best selection mechanism.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Practical example

The explained code under question 12.1 in this section provides the relevant mechanism: PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Follow-up questions and answers

##### 🟣 How do you extend behavior without modifying code?

Implement an existing strategy/port, register it at the composition root, or wrap behavior with a decorator. Configuration and composition may still change. The claim concerns keeping stable policy unchanged, not making the entire repository immutable.

##### 🟣 When is it over-applied?

When hypothetical extensions create unused interfaces, factories, and hooks before variation is understood. A short stable switch may be clearer than an extensibility framework. Extract the seam when repeated changes reveal a real axis of variation.

#### Edge cases

Unknown keys must produce an explicit unsupported outcome, not silently select a provider. Remote retries need idempotency.

#### Trade-offs

Strategies isolate variation but add registrations/navigation; extract them when real change pressure justifies it.

---

### 🔵 12.3 **(M)** What does the Liskov Substitution Principle mean?

#### Interview-ready answer

Implementations must preserve the behavior consumers expect from the base contract, including valid inputs, outputs, effects, and failures. Signature compatibility alone is not enough. Use shared contract tests and clear capability boundaries so a new implementation can replace an old one without surprising clients.

#### Brief explanation

Think in consumer guarantees: accepted inputs, successful results, failures, effects, ownership, and state history. A provider that accepts only a narrower subset or disposes a borrowed input can break clients despite identical signatures. Write one reusable contract suite and execute it against each implementation. C# nullability/analyzers help, but semantic rules require tests and review.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public interface IReadDocumentStore
{
    Task<string?> ReadAsync(string key, CancellationToken cancellationToken);
}
public interface IWriteDocumentStore
{
    Task WriteAsync(string key, string content, CancellationToken cancellationToken);
}
public sealed class DocumentPublisher
{
    private readonly IWriteDocumentStore _store;
    public DocumentPublisher(IWriteDocumentStore store) =>
        _store = store ?? throw new ArgumentNullException(nameof(store));
    public Task PublishAsync(string key, string content, CancellationToken cancellationToken)
    {
        if (string.IsNullOrWhiteSpace(key)) throw new ArgumentException("Key required", nameof(key));
        ArgumentNullException.ThrowIfNull(content);
        return _store.WriteAsync(key, content, cancellationToken);
    }
}
```

##### How this code relates to the answer

The consumer requires writing explicitly. A read-only store implements only IReadDocumentStore and cannot be passed to DocumentPublisher through ordinary typed code. This removes the production equivalent of a subtype throwing from every unsupported Fly/Save operation. Contract tests must still prove each writer accepts valid inputs and preserves the documented effects; interface implementation alone does not prove LSP.

#### Follow-up questions and answers

##### 🟣 Give an example of a violation.

A read-only repository implementing a writable interface throws from Add for every valid input. The consumer requested a supported capability, not a runtime feature test. Separate read and write contracts and require the correct role.

##### 🟣 How would you detect one without reading the base class?

Use documented consumer expectations and a common test suite across implementations. Look for type-specific branches and exception workarounds in callers. Without knowing any behavioral promise, you can observe differences but cannot establish a substitution violation conclusively.

#### Edge cases

Exception subtype relationships alone do not prove compatibility; undocumented new failure conditions can break recovery.

#### Trade-offs

Split unsupported capabilities rather than throwing from valid base operations; preserve guarantees when adding stronger behavior.

---

### 🔵 12.4 **(M)** What does the Interface Segregation Principle mean?

#### Interview-ready answer

Give clients cohesive contracts containing the operations they need rather than a broad provider-shaped interface. It reduces change coupling and unsupported implementations. Do not mechanically split a meaningful multi-operation protocol into disconnected one-method interfaces.

#### Brief explanation

Map consumer usage before splitting. Reading, writing, transaction coordination, and diagnostics often have different lifecycles and owners. A narrow reader can be implemented by the existing repository through an adapter while consumers migrate. Preserve a cohesive multi-operation protocol when its methods protect one invariant; segregation is not mandatory one-method fragmentation.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record OrderSummary(Guid Id, decimal Total);
public interface IOrderReader
{
    Task<OrderSummary?> FindAsync(Guid id, CancellationToken cancellationToken);
}
public interface IOrderWriter
{
    Task SaveAsync(OrderSummary order, CancellationToken cancellationToken);
}
public sealed class OrderReport
{
    private readonly IOrderReader _reader;
    public OrderReport(IOrderReader reader) =>
        _reader = reader ?? throw new ArgumentNullException(nameof(reader));
    public Task<OrderSummary?> FindAsync(Guid id, CancellationToken cancellationToken)
    {
        if (id == Guid.Empty) throw new ArgumentException("ID required", nameof(id));
        return _reader.FindAsync(id, cancellationToken);
    }
}
```

##### How this code relates to the answer

OrderReport depends only on the reading role, so write/transaction changes do not widen its dependency. Absence is explicit through a nullable summary and cancellation is propagated. Reader/writer are independent capabilities; a provider may implement both. This contract excerpt does not define a full aggregate repository or transaction protocol, and a remote implementation would need additional deadline/consistency semantics.

#### Follow-up questions and answers

##### 🟣 How would you apply it to a bloated interface?

Map consumer roles, extract reader/writer/transaction capabilities, and migrate consumers through adapters. Remove logging from a repository contract unless it is genuinely part of the domain capability. Keep compatibility for external implementers during the transition.

#### Edge cases

Unused by one consumer is different from unsupported by an implementation; diagnose which problem exists.

#### Trade-offs

Narrow contracts reduce change coupling; too many tiny roles can obscure a workflow and increase navigation.

---

### 🔵 12.5 **(M)** What does the Dependency Inversion Principle mean?

#### Interview-ready answer

High-level policy should not depend directly on volatile low-level mechanisms; both collaborate through abstractions whose meaning is owned by policy. Infrastructure implements the port. An interface declared beside a vendor client that exposes vendor types can still invert nothing meaningful.

#### Brief explanation

Distinguish compile-time references, runtime calls, data ownership, and deployment coupling. Core policy can own a port while infrastructure implements it and the host wires it. A clean source graph can still have shared tables or synchronous release coupling. Trace real change/failure scenarios and enforce the rules that protect meaningful boundaries.

**Sources:** [Traditional layers and Clean dependency direction](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)

#### Follow-up questions and answers

##### 🟣 How does it relate to dependency injection?

Injection wires an implementation into a consumer. Inversion determines the direction and ownership of compile-time contracts. You can inject a concrete SqlClient and still violate the intended architectural direction; you can implement inversion with manual construction and no container.

##### 🟣 What's the difference between inverting and injecting?

Inverting changes which module defines and depends on the contract. Injecting changes how an instance is supplied. One is an architectural dependency rule; the other is a construction technique.

#### Edge cases

Interfaces do not erase semantic coupling; namespaces alone do not enforce isolation.

#### Trade-offs

Use project/module boundaries proportionate to complexity, not mandatory projects for every concern.

---

### 🔵 12.6 **(S)** Which SOLID principle is violated most often in real codebases, and why?

#### Interview-ready answer

There is no universal measured ranking. A defensible interview answer is that SRP problems are common in feature-driven services because orchestration, validation, storage, and integration accumulate together. Support that answer with your own change-history evidence, and recognize that ISP/DIP/LSP issues often coexist.

#### Brief explanation

Use business ownership and change history to find responsibility clusters. Pricing, storage, and email presentation can change independently, while an order's related state transitions belong together. Keep a use-case coordinator explicit after extracting policies. A dependency bag or service locator reduces constructor length without reducing actual responsibility or coupling.

**Sources:** [DI lifetimes and disposal guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines)

#### Practical example

The explained code under question 12.1 in this section provides the relevant mechanism: PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Edge cases

Line counts and dependency counts are warning signals, not automatic proof of SRP violations.

#### Trade-offs

Extract cohesive behavior with its data; avoid turning one readable workflow into dozens of pass-through services.

---

### 🔵 12.7 **(S)** When does applying SOLID make a system worse?

#### Interview-ready answer

When principles become mandatory class counts rather than tools for change. Excessive interfaces, speculative extension points, and tiny pass-through services can obscure workflows and increase maintenance cost. Keep invariants and real volatile boundaries, but collapse indirection that adds no independent policy or lifecycle.

#### Brief explanation

Evaluate one real workflow, one failure path, and one likely change. Ask which invariant, variation, ownership, or compatibility boundary each type protects. Use change history, dependency graphs, test setup, and operational evidence. Metrics are prompts for investigation, not proof that a design must be split or generalized.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Edge cases

A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

#### Trade-offs

Prefer the simplest design meeting constraints, with reversible seams and measured optimized kernels.

---

### 🔵 12.8 **(L)** How do you teach SOLID without it becoming dogma?

#### Interview-ready answer

Teach through a concrete failing change, show the smallest improvement, and compare its cost. Ask which dependency or invariant the design protects. Use counterexamples where a concrete function or switch is preferable, and review outcomes rather than rewarding pattern names.

#### Brief explanation

Evaluate one real workflow, one failure path, and one likely change. Ask which invariant, variation, ownership, or compatibility boundary each type protects. Use change history, dependency graphs, test setup, and operational evidence. Metrics are prompts for investigation, not proof that a design must be split or generalized.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Edge cases

A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

#### Trade-offs

Prefer the simplest design meeting constraints, with reversible seams and measured optimized kernels.

---

### Quick Revision

#### 30-second answer

Use SOLID to improve real change boundaries: cohesive responsibilities, meaningful extension seams, behavioral substitution, consumer-focused interfaces, and policy-owned contracts. Injection and inversion are different. Do not apply principles as mandatory class counts; compare a simple alternative and retain abstractions only when they protect a demonstrated invariant, effect, or variation.

#### Common interview traps

- Line counts and dependency counts are warning signals, not automatic proof of SRP violations.
- Unknown keys must produce an explicit unsupported outcome, not silently select a provider. Remote retries need idempotency.
- Exception subtype relationships alone do not prove compatibility; undocumented new failure conditions can break recovery.
- Unused by one consumer is different from unsupported by an implementation; diagnose which problem exists.

---

## 13. Design Patterns

### 🔵 13.1 **(M)** What is the factory pattern? When would you use it?

#### Interview-ready answer

A factory centralizes creation when construction involves selection, validation, ownership, or several steps. Use it for provider selection or creating a ready domain object without exposing partial initialization. A simple constructor is preferable when creation is already clear; a factory should not become a service locator.

#### Brief explanation

Creation is a contract: validate inputs, select implementation, and define ownership/readiness. A factory can return only valid ready instances and isolate provider selection. Factory Method specifically uses an overridable creation hook; Abstract Factory produces a compatible family. Do not hide arbitrary service resolution behind a generic factory name.

**Sources:** [Constructor execution specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/classes#1511-instance-constructors) · [CA2214](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca2214)

#### Edge cases

If creation acquires resources then fails, clean up already acquired resources before returning/throwing.

#### Trade-offs

Factories justify their cost for selection/readiness/ownership; a direct constructor is preferable for simple valid construction.

---

### 🔵 13.2 **(M)** What is the strategy pattern? When would you use it?

#### Interview-ready answer

Strategy represents interchangeable algorithms behind one contract, such as discount calculation. Use it when algorithms vary independently and consumers should not branch on concrete types. Keep the shared semantics explicit so strategies differ in policy, not in undocumented input or failure requirements.

#### Brief explanation

Separate policy execution from selection. A workflow calls a gateway/policy without knowing provider types; a validated registry or composition root chooses the implementation. Preserve common input validation and consistent outcomes. This is especially useful when additions are frequent and independently owned; a small stable switch may remain the best selection mechanism.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;

public interface IDiscountPolicy
{
    decimal Calculate(decimal subtotal);
}
public sealed class PercentageDiscount : IDiscountPolicy
{
    private readonly decimal _rate;
    public PercentageDiscount(decimal rate)
    {
        if (rate < 0 || rate > 1) throw new ArgumentOutOfRangeException(nameof(rate));
        _rate = rate;
    }
    public decimal Calculate(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        return subtotal * _rate;
    }
}
public sealed class PricingService
{
    private readonly IDiscountPolicy _discount;
    public PricingService(IDiscountPolicy discount) =>
        _discount = discount ?? throw new ArgumentNullException(nameof(discount));
    public decimal Net(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        decimal discount = _discount.Calculate(subtotal);
        if (discount < 0 || discount > subtotal)
            throw new InvalidOperationException("Policy violated discount contract");
        return subtotal - discount;
    }
}
```

##### How this code relates to the answer

PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Edge cases

Unknown keys must produce an explicit unsupported outcome, not silently select a provider. Remote retries need idempotency.

#### Trade-offs

Strategies isolate variation but add registrations/navigation; extract them when real change pressure justifies it.

---

### 🔵 13.3 **(M)** What is the decorator pattern? When would you use it?

#### Interview-ready answer

A decorator wraps an implementation of the same contract to add behavior before/after delegation. Use it for metrics, authorization, or caching that should combine without subclass combinations. Define ordering, ownership, and exception behavior; decorators can change semantics even when signatures match.

#### Brief explanation

A decorator must preserve the wrapped contract while adding a concern. Measure elapsed time in a finally block so failures are observed, but do not swallow the original exception. Decide wrapper ownership and ordering explicitly. Caching, authorization, retries, and metrics can interact: retrying a write without a stable idempotency protocol is not a harmless decoration.

**Sources:** [Retry safety and failure boundaries](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry) · [Idempotent effects](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer)

#### Code example

Contract/decorator excerpt targeting .NET 7+ for Stopwatch.GetElapsedTime. Supply an IExporter and a nonthrowing telemetry recorder.

```csharp
using System;
using System.Diagnostics;
using System.Threading;
using System.Threading.Tasks;

public interface IExporter { Task ExportAsync(CancellationToken cancellationToken); }
public sealed class TimedExporter : IExporter
{
    private readonly IExporter _inner;
    private readonly Action<TimeSpan> _record;
    public TimedExporter(IExporter inner, Action<TimeSpan> record)
    {
        _inner = inner ?? throw new ArgumentNullException(nameof(inner));
        _record = record ?? throw new ArgumentNullException(nameof(record));
    }
    public async Task ExportAsync(CancellationToken cancellationToken)
    {
        long start = Stopwatch.GetTimestamp();
        try { await _inner.ExportAsync(cancellationToken); }
        finally { _record(Stopwatch.GetElapsedTime(start)); }
    }
}
```

##### How this code relates to the answer

TimedExporter implements the same contract and delegates exactly once while recording duration on success or failure. The injected exporter is borrowed. The recorder must be nonthrowing, otherwise it can mask the original exception; production telemetry sinks must honor that requirement. Cancellation flows unchanged. This illustrates composition of metrics, not a retry policy or ownership transfer.

#### Edge cases

The same signature does not prove unchanged semantics; decorator order and concurrent use can affect correctness.

#### Trade-offs

Decorators combine cross-cutting behavior without subclass explosion, at the cost of an extra execution layer and ordering complexity.

---

### 🔵 13.4 **(M)** What is the adapter pattern? When would you use it?

#### Interview-ready answer

An adapter translates a provider or legacy API into a consumer-owned contract. Use it when shapes, units, error models, or protocol semantics differ. It should isolate vendor dependencies while preserving essential facts such as remote latency, cancellation limits, and ambiguous write outcomes.

#### Brief explanation

Translate shape and meaning at one boundary. A provider's amount units, statuses, exceptions, and cancellation behavior must map to the application's contract deliberately. A facade may simplify the workflow while an adapter changes the interface. Do not leak SDK DTOs into domain code or erase remote uncertainty behind a local-looking repository.

**Sources:** [Anti-corruption layer](https://learn.microsoft.com/en-us/azure/architecture/patterns/anti-corruption-layer)

#### Code example

Independent type-definition example; imports are included.

```csharp
using System;

public sealed record LegacyAddress(string? CountryCode, string? PostalCode);
public sealed record ShippingAddress(string Country, string PostalCode);
public static class AddressAdapter
{
    public static ShippingAddress Map(LegacyAddress input)
    {
        ArgumentNullException.ThrowIfNull(input);
        if (string.IsNullOrWhiteSpace(input.CountryCode) || string.IsNullOrWhiteSpace(input.PostalCode))
            throw new ArgumentException("Incomplete address", nameof(input));
        return new ShippingAddress(input.CountryCode.Trim().ToUpperInvariant(), input.PostalCode.Trim());
    }
}
```

##### How this code relates to the answer

The adapter translates a legacy payload into a local shape and rejects incomplete data. Normalization is explicit rather than allowing foreign formatting to spread through consumers. This is a boundary-mapping excerpt, not a complete postal validator; country-specific rules and provider failure translation need separate policy/tests. A facade would instead simplify a subsystem workflow, which is a different purpose.

#### Edge cases

Translation can be lossy; unsupported provider statuses need explicit handling and tests.

#### Trade-offs

Adapters isolate vendor change but add mapping and maintenance; keep them where semantics or independent evolution justify them.

---

### 🔵 13.5 **(M)** What is the observer pattern? When would you use it?

#### Interview-ready answer

Observer lets consumers subscribe to notifications without hard-coded producer references to each consumer. Use it for in-process UI/state notifications when delivery semantics are simple. For durable business effects, use an explicit messaging/outbox design rather than treating an event delegate as reliable transport.

#### Brief explanation

Define synchronous notification semantics explicitly: invocation thread, ordering, exception policy, reentrancy, and subscription ownership. Field-like events restrict external invocation/replacement but retain handler targets. A synchronous multicast call stops at a thrown exception; async void cannot provide an awaitable completion/error result to the publisher.

**Sources:** [Event subscription ownership](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/how-to-subscribe-to-and-unsubscribe-from-events)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Threading;

public sealed class Publisher
{
    public event EventHandler? Changed;
    public void Notify() => Changed?.Invoke(this, EventArgs.Empty);
}
public sealed class Subscriber : IDisposable
{
    private Publisher? _publisher;
    public int Notifications { get; private set; }
    public Subscriber(Publisher publisher)
    {
        _publisher = publisher ?? throw new ArgumentNullException(nameof(publisher));
        publisher.Changed += Handle;
    }
    private void Handle(object? sender, EventArgs args) => Notifications++;
    public void Dispose()
    {
        Publisher? publisher = Interlocked.Exchange(ref _publisher, null);
        if (publisher is not null) publisher.Changed -= Handle;
    }
}
```

##### How this code relates to the answer

The subscriber retains the publisher needed for unsubscription, and Dispose removes the same named handler. Interlocked.Exchange makes repeated disposal remove it at most once. After disposal, later non-racing Notify calls do not increment Notifications. This example assumes serialized notification/handler use; an already-captured callback may still run during disposal, and Notifications is not a concurrent counter.

#### Edge cases

Unsubscription can race with an already-captured invocation list; events are neither durable nor backpressured by default.

#### Trade-offs

Use events for simple immediate notifications; use awaitable streams/channels or durable messaging when completion/buffering/reliability matters.

---

### 🔵 13.6 **(S)** What is the difference between strategy and state?

#### Interview-ready answer

Strategy varies an algorithm chosen by a caller or configuration. State varies behavior according to an object's lifecycle state and may control transitions. Both use composition, but state must preserve transition invariants while strategy generally leaves the context's lifecycle unchanged.

#### Brief explanation

Separate state coverage from transition validity. A state enum plus centralized transition function can be enough for a small workflow; state objects help when behavior is substantial. Stable C# enum exhaustiveness warnings can be promoted to errors, while unnamed enum values still require a policy. Ordinary class hierarchies are not automatically closed unions.

**Sources:** [Stable exhaustiveness diagnostics](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/compiler-messages/pattern-matching-warnings) · [C# 15 preview closed hierarchies](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-15)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
public enum ImportState { Pending, Running, Completed, Failed }
public static class ImportStateLabels
{
#pragma warning disable CS8524 // Unnamed numeric enum values throw at runtime.
    public static string Label(ImportState state) => state switch
    {
        ImportState.Pending => "Pending",
        ImportState.Running => "Running",
        ImportState.Completed => "Completed",
        ImportState.Failed => "Failed"
    };
#pragma warning restore CS8524
}
```

##### How this code relates to the answer

Configure CS8509 as an error in the project/build policy. With no discard arm, adding a new named state makes this switch incomplete and fails the build under that policy. CS8524 concerns unnamed numeric values and is deliberately suppressed locally; such input still throws SwitchExpressionException at runtime. This demonstrates case coverage, not a complete transition machine. Do not add a catch-all if compiler feedback for new named cases is the goal.

#### Follow-up questions and answers

##### 🟣 How do you choose?

Ask whether variation is an independently selected policy or a lifecycle condition. Shipping-cost providers are strategies; Pending/Confirmed/Shipped behavior is state. A small enum with centralized transitions can be clearer than a class per state when behavior is limited.

#### Edge cases

C# 15 closed hierarchies are preview; do not present their syntax as stable C# 14. Exhaustive matching does not prove valid transitions.

#### Trade-offs

Use a small transition table/switch for stable cases; use composed state behavior when complexity justifies it.

---

### 🔵 13.7 **(S)** What is the difference between factory and factory method?

#### Interview-ready answer

Factory is a broad creation abstraction, often a separate object or function. Factory Method is a specific inheritance-based pattern where a base algorithm delegates creation to an overridable method. Do not use the names interchangeably when the distinction matters to the extension design.

#### Brief explanation

Creation is a contract: validate inputs, select implementation, and define ownership/readiness. A factory can return only valid ready instances and isolate provider selection. Factory Method specifically uses an overridable creation hook; Abstract Factory produces a compatible family. Do not hide arbitrary service resolution behind a generic factory name.

**Sources:** [Constructor execution specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/classes#1511-instance-constructors) · [CA2214](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca2214)

#### Follow-up questions and answers

##### 🟣 What about abstract factory?

It creates a related family of products, such as compatible serializer and transport components, without exposing their concrete classes. Use it when family consistency is a real requirement. A single product selector usually does not need an abstract-factory hierarchy.

#### Edge cases

If creation acquires resources then fails, clean up already acquired resources before returning/throwing.

#### Trade-offs

Factories justify their cost for selection/readiness/ownership; a direct constructor is preferable for simple valid construction.

---

### 🔵 13.8 **(S)** What is the difference between a facade and an adapter?

#### Interview-ready answer

A facade simplifies access to a subsystem through a higher-level operation. An adapter translates an incompatible contract into the one a consumer expects. One wrapper can perform both roles, but distinguish simplifying workflow from translating semantics to avoid a vague all-purpose wrapper.

#### Brief explanation

Translate shape and meaning at one boundary. A provider's amount units, statuses, exceptions, and cancellation behavior must map to the application's contract deliberately. A facade may simplify the workflow while an adapter changes the interface. Do not leak SDK DTOs into domain code or erase remote uncertainty behind a local-looking repository.

**Sources:** [Anti-corruption layer](https://learn.microsoft.com/en-us/azure/architecture/patterns/anti-corruption-layer)

#### Practical example

The explained code under question 13.4 in this section provides the relevant mechanism: The adapter translates a legacy payload into a local shape and rejects incomplete data. Normalization is explicit rather than allowing foreign formatting to spread through consumers. This is a boundary-mapping excerpt, not a complete postal validator; country-specific rules and provider failure translation need separate policy/tests. A facade would instead simplify a subsystem workflow, which is a different purpose.

#### Edge cases

Translation can be lossy; unsupported provider statuses need explicit handling and tests.

#### Trade-offs

Adapters isolate vendor change but add mapping and maintenance; keep them where semantics or independent evolution justify them.

---

### 🔵 13.9 **(S)** What is the repository pattern? When does it help?

#### Interview-ready answer

A repository provides domain-oriented access to persisted aggregates, hiding storage mechanics behind meaningful operations. It helps when domain behavior needs a stable persistence boundary or multiple storage mechanisms. It should not automatically reproduce every ORM method or expose a universal query language.

#### Brief explanation

A domain repository should express aggregate-oriented intent rather than replicate a universal storage API. Unit-of-work coordination belongs to a clear transaction owner; EF Core already provides tracking/SaveChanges. Query projections can use the ORM directly in an appropriate application/query layer. Avoid promising distributed atomicity through a local repository interface.

**Sources:** [EF Core constructor binding](https://learn.microsoft.com/en-us/ef/core/modeling/constructors) · [EF Core backing fields](https://learn.microsoft.com/en-us/ef/core/modeling/backing-field)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record OrderSummary(Guid Id, decimal Total);
public interface IOrderReader
{
    Task<OrderSummary?> FindAsync(Guid id, CancellationToken cancellationToken);
}
public interface IOrderWriter
{
    Task SaveAsync(OrderSummary order, CancellationToken cancellationToken);
}
public sealed class OrderReport
{
    private readonly IOrderReader _reader;
    public OrderReport(IOrderReader reader) =>
        _reader = reader ?? throw new ArgumentNullException(nameof(reader));
    public Task<OrderSummary?> FindAsync(Guid id, CancellationToken cancellationToken)
    {
        if (id == Guid.Empty) throw new ArgumentException("ID required", nameof(id));
        return _reader.FindAsync(id, cancellationToken);
    }
}
```

##### How this code relates to the answer

OrderReport depends only on the reading role, so write/transaction changes do not widen its dependency. Absence is explicit through a nullable summary and cancellation is propagated. Reader/writer are independent capabilities; a provider may implement both. This contract excerpt does not define a full aggregate repository or transaction protocol, and a remote implementation would need additional deadline/consistency semantics.

#### Follow-up questions and answers

##### 🟣 When does it hurt?

When a generic repository merely wraps DbSet, obscures useful query features, leaks IQueryable/provider exceptions, or adds fake unit-of-work semantics. Use direct ORM access in appropriate application/query layers or a specific repository where the boundary adds genuine value.

#### Edge cases

IQueryable/expression contracts expose provider translation behavior; in-memory fakes cannot prove SQL semantics.

#### Trade-offs

Use repositories where they isolate meaningful domain persistence; avoid redundant wrappers that only forward DbSet methods.

---

### 🔵 13.10 **(S)** What is the unit of work pattern? What problem does it solve?

#### Interview-ready answer

A unit of work coordinates changes within one persistence/transaction boundary and commits them consistently. EF Core DbContext already provides tracking and SaveChanges behavior, so another wrapper needs a clear purpose. It does not make remote payment and database updates one atomic transaction.

#### Brief explanation

A domain repository should express aggregate-oriented intent rather than replicate a universal storage API. Unit-of-work coordination belongs to a clear transaction owner; EF Core already provides tracking/SaveChanges. Query projections can use the ORM directly in an appropriate application/query layer. Avoid promising distributed atomicity through a local repository interface.

**Sources:** [EF Core constructor binding](https://learn.microsoft.com/en-us/ef/core/modeling/constructors) · [EF Core backing fields](https://learn.microsoft.com/en-us/ef/core/modeling/backing-field)

#### Practical example

The explained code under question 13.9 in this section provides the relevant mechanism: OrderReport depends only on the reading role, so write/transaction changes do not widen its dependency. Absence is explicit through a nullable summary and cancellation is propagated. Reader/writer are independent capabilities; a provider may implement both. This contract excerpt does not define a full aggregate repository or transaction protocol, and a remote implementation would need additional deadline/consistency semantics.

#### Edge cases

IQueryable/expression contracts expose provider translation behavior; in-memory fakes cannot prove SQL semantics.

#### Trade-offs

Use repositories where they isolate meaningful domain persistence; avoid redundant wrappers that only forward DbSet methods.

---

### 🔵 13.11 **(S)** What is the specification pattern? When would you use one?

#### Interview-ready answer

A specification represents a reusable business predicate or query criterion with explicit composition. Use it when the same meaningful rule is shared across validation/query contexts. Expression-tree translation has limits: an arbitrary compiled predicate cannot automatically become SQL, and in-memory and database semantics must be tested.

#### Brief explanation

Separate the business predicate from the mechanism executing it. An expression tree can support database translation, but not every .NET method or composition is translatable. A compiled predicate runs in memory and may differ in collation/null behavior from SQL. Test both paths when the same specification is promised across providers.

**Sources:** [EF Core constructor binding](https://learn.microsoft.com/en-us/ef/core/modeling/constructors) · [EF Core backing fields](https://learn.microsoft.com/en-us/ef/core/modeling/backing-field)

#### Edge cases

Client-side evaluation can accidentally load large datasets; expression composition requires correct parameter handling.

#### Trade-offs

Specifications help reused meaningful rules; one-off simple queries are often clearer directly.

---

### 🔵 13.12 **(S)** A teammate proposes a design pattern for every problem. Where is this wrong?

#### Interview-ready answer

Patterns describe recurring solutions with costs, not mandatory architecture ingredients. Require the actual variation, ownership, or compatibility problem and compare a simpler alternative. Reject abstractions that only rename a direct call or create hypothetical flexibility while making the current workflow harder to understand.

#### Brief explanation

Evaluate one real workflow, one failure path, and one likely change. Ask which invariant, variation, ownership, or compatibility boundary each type protects. Use change history, dependency graphs, test setup, and operational evidence. Metrics are prompts for investigation, not proof that a design must be split or generalized.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Edge cases

A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

#### Trade-offs

Prefer the simplest design meeting constraints, with reversible seams and measured optimized kernels.

---

### 🔵 13.13 **(L)** Which patterns have you used, and what problem did each solve?

#### Interview-ready answer

Use a truthful experience-based answer. An illustrative structure is: Strategy isolated pricing variation; Adapter isolated a provider SDK; Decorator added metrics without duplicating gateways; Factory enforced ready construction. Explain the original problem, why simpler code was insufficient, and what measurable maintenance or operational benefit followed.

#### Brief explanation

Evaluate one real workflow, one failure path, and one likely change. Ask which invariant, variation, ownership, or compatibility boundary each type protects. Use change history, dependency graphs, test setup, and operational evidence. Metrics are prompts for investigation, not proof that a design must be split or generalized.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Follow-up questions and answers

##### 🟣 Which patterns have you removed, and why?

Describe your actual example rather than claiming invented experience. A useful illustrative case is removing a generic repository that only forwarded ORM calls, or replacing a state-class hierarchy with a small transition table. Explain what guarantee was retained and why navigation/testing became simpler.

#### Edge cases

A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

#### Trade-offs

Prefer the simplest design meeting constraints, with reversible seams and measured optimized kernels.

---

### Quick Revision

#### 30-second answer

Choose patterns from the problem: factory for meaningful creation, strategy for algorithm variation, decorator for composable concerns, adapter for translation, and observer for notifications. State models lifecycle rather than policy choice. Repositories/specifications need real domain value and provider tests. Pattern names do not justify indirection or distributed atomicity claims.

#### Common interview traps

- If creation acquires resources then fails, clean up already acquired resources before returning/throwing.
- Unknown keys must produce an explicit unsupported outcome, not silently select a provider. Remote retries need idempotency.
- The same signature does not prove unchanged semantics; decorator order and concurrent use can affect correctness.
- Translation can be lossy; unsupported provider statuses need explicit handling and tests.

---

## 14. Testability

### 🔵 14.1 **(M)** Why does OOP design affect testability?

#### Interview-ready answer

Object boundaries determine which state and effects must be controlled to exercise behavior. Cohesive types with explicit dependencies can be tested deterministically; hidden clocks, global state, and broad object graphs require fragile setup. Testability is evidence about design, not a requirement to mock every collaborator.

#### Brief explanation

Test a stable behavior with realistic domain inputs and controlled external effects. Pure rules should usually run with real collaborators, while gateways/clocks can use focused doubles. Contract tests validate interchangeable implementations and integration tests validate provider semantics. Assertions on private helper calls are fragile unless the interaction itself is the promised effect.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Code example

Independent xUnit test excerpt. Requires an xUnit test project/package; no database or external collaborator is involved.

```csharp
using System;
using Xunit;

public static class InvoiceRules
{
    public static decimal Net(decimal subtotal, decimal discount)
    {
        if (subtotal < 0 || discount < 0 || discount > subtotal)
            throw new ArgumentOutOfRangeException(nameof(discount));
        return subtotal - discount;
    }
}
public sealed class InvoiceRulesTests
{
    [Fact]
    public void Net_applies_a_valid_discount() => Assert.Equal(900m, InvoiceRules.Net(1000m, 100m));
    [Fact]
    public void Net_rejects_discount_above_subtotal() =>
        Assert.Throws<ArgumentOutOfRangeException>(() => InvoiceRules.Net(100m, 101m));
}
```

##### How this code relates to the answer

The tests assert business outcomes and rejection boundaries using real values, not private helper calls. Internal refactoring can preserve these expectations without rewriting mocks. The exception parameter is a compact example choice; a production API can distinguish invalid subtotal from discount more precisely. This test excerpt requires xUnit and has not been executed.

#### Edge cases

A fake repository does not reproduce database transactions/collation; passing unit tests does not prove integration correctness.

#### Trade-offs

Favor behavioral tests over internal call-graph mocks; retain interaction assertions for meaningful boundary effects.

---

### 🔵 14.2 **(S)** What makes a class easy to test?

#### Interview-ready answer

Clear observable behavior, explicit inputs, deterministic policy, controlled effects, and valid construction make tests straightforward. Keep I/O behind meaningful boundaries and test domain calculations with real values. A test should usually survive changing private implementation details while preserving the public contract.

#### Brief explanation

Test a stable behavior with realistic domain inputs and controlled external effects. Pure rules should usually run with real collaborators, while gateways/clocks can use focused doubles. Contract tests validate interchangeable implementations and integration tests validate provider semantics. Assertions on private helper calls are fragile unless the interaction itself is the promised effect.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Practical example

The explained code under question 14.1 in this section provides the relevant mechanism: The tests assert business outcomes and rejection boundaries using real values, not private helper calls. Internal refactoring can preserve these expectations without rewriting mocks. The exception parameter is a compact example choice; a production API can distinguish invalid subtotal from discount more precisely. This test excerpt requires xUnit and has not been executed.

#### Follow-up questions and answers

##### 🟣 What makes it hard?

Hidden static state, real time, uncontrolled randomness, network calls, constructor side effects, broad dependencies, and private protocols make behavior hard to isolate. A large mock graph can be a symptom of poor boundaries rather than a solution.

#### Edge cases

A fake repository does not reproduce database transactions/collation; passing unit tests does not prove integration correctness.

#### Trade-offs

Favor behavioral tests over internal call-graph mocks; retain interaction assertions for meaningful boundary effects.

---

### 🔵 14.3 **(S)** Difference between a stub, a fake, and a mock?

#### Interview-ready answer

A stub supplies predetermined responses; a fake provides a simplified working implementation; a mock verifies expected interactions. Terminology varies across tools, so explain the behavior rather than relying only on the label. Use real domain values and reserve interaction checks for effects that are part of the contract.

#### Brief explanation

Test a stable behavior with realistic domain inputs and controlled external effects. Pure rules should usually run with real collaborators, while gateways/clocks can use focused doubles. Contract tests validate interchangeable implementations and integration tests validate provider semantics. Assertions on private helper calls are fragile unless the interaction itself is the promised effect.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Practical example

The explained code under question 14.1 in this section provides the relevant mechanism: The tests assert business outcomes and rejection boundaries using real values, not private helper calls. Internal refactoring can preserve these expectations without rewriting mocks. The exception parameter is a compact example choice; a production API can distinguish invalid subtotal from discount more precisely. This test excerpt requires xUnit and has not been executed.

#### Follow-up questions and answers

##### 🟣 When would you use each?

Use a stub for a fixed gateway result, a fake for an in-memory store or controlled clock, and a mock to verify a required notification or command. A fake database does not prove production SQL/transaction behavior, so keep integration tests for those boundaries.

#### Edge cases

A fake repository does not reproduce database transactions/collation; passing unit tests does not prove integration correctness.

#### Trade-offs

Favor behavioral tests over internal call-graph mocks; retain interaction assertions for meaningful boundary effects.

---

### 🔵 14.4 **(S)** What is an implementation-coupled test?

#### Interview-ready answer

It asserts internal call sequences, private helpers, or collaborator details that are not part of the promised behavior. Such tests fail after harmless refactoring. Interaction tests are legitimate when the interaction itself is the requirement, such as emitting one durable command with an idempotency key.

#### Brief explanation

Test a stable behavior with realistic domain inputs and controlled external effects. Pure rules should usually run with real collaborators, while gateways/clocks can use focused doubles. Contract tests validate interchangeable implementations and integration tests validate provider semantics. Assertions on private helper calls are fragile unless the interaction itself is the promised effect.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Practical example

The explained code under question 14.1 in this section provides the relevant mechanism: The tests assert business outcomes and rejection boundaries using real values, not private helper calls. Internal refactoring can preserve these expectations without rewriting mocks. The exception parameter is a compact example choice; a production API can distinguish invalid subtotal from discount more precisely. This test excerpt requires xUnit and has not been executed.

#### Follow-up questions and answers

##### 🟣 How would you detect one?

Change a private decomposition while preserving outputs/effects. If many tests fail because a helper call moved or a mock setup no longer matches, they likely describe implementation. Review assertions for business meaning and required externally visible interactions.

##### 🟣 How would you fix a suite that breaks on every refactor?

Add behavioral tests at stable boundaries first, replace internal mocks with real domain collaborators, and retain focused tests for important external effects. Migrate incrementally so existing coverage is not discarded before replacement tests catch the same regressions.

#### Edge cases

A fake repository does not reproduce database transactions/collation; passing unit tests does not prove integration correctness.

#### Trade-offs

Favor behavioral tests over internal call-graph mocks; retain interaction assertions for meaningful boundary effects.

---

### 🔵 14.5 **(S)** A test suite mocks nearly every method and breaks after internal refactoring. What does this reveal?

#### Interview-ready answer

It suggests tests mirror the call graph and the object model may be fragmented into artificial seams. It does not prove all mocks are wrong. Identify stable business boundaries and test outcomes there, while keeping contract/integration tests for external providers.

#### Brief explanation

Test a stable behavior with realistic domain inputs and controlled external effects. Pure rules should usually run with real collaborators, while gateways/clocks can use focused doubles. Contract tests validate interchangeable implementations and integration tests validate provider semantics. Assertions on private helper calls are fragile unless the interaction itself is the promised effect.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Practical example

The explained code under question 14.1 in this section provides the relevant mechanism: The tests assert business outcomes and rejection boundaries using real values, not private helper calls. Internal refactoring can preserve these expectations without rewriting mocks. The exception parameter is a compact example choice; a production API can distinguish invalid subtotal from discount more precisely. This test excerpt requires xUnit and has not been executed.

#### Follow-up questions and answers

##### 🟣 How would you restructure the object boundaries?

Combine pass-through helpers into cohesive behavior, keep domain decisions pure, and isolate genuine I/O ports. Test the workflow with real internal collaborators and a small number of controlled boundary doubles. Avoid adding interfaces solely to make private steps mockable.

#### Edge cases

A fake repository does not reproduce database transactions/collation; passing unit tests does not prove integration correctness.

#### Trade-offs

Favor behavioral tests over internal call-graph mocks; retain interaction assertions for meaningful boundary effects.

---

### 🔵 14.6 **(S)** How would you test a class that depends on `DateTime.UtcNow`?

#### Interview-ready answer

Inject TimeProvider or a narrow clock abstraction and use a controlled fake in tests. Advance time without sleeping and test expiry boundaries explicitly. Use monotonic timestamps for elapsed-time measurements; wall-clock UTC is for instants and can move.

#### Brief explanation

Use a controlled clock for business instants and a monotonic source for elapsed durations. TimeProvider is included in .NET 8+ and available via packages on supported earlier targets. FakeTimeProvider can advance tests without sleeps. Keep IDs and filesystem effects at similarly narrow boundaries when deterministic control is needed.

**Sources:** [TimeProvider availability](https://learn.microsoft.com/en-us/dotnet/standard/datetime/timeprovider-overview) · [FakeTimeProvider testing](https://learn.microsoft.com/en-us/dotnet/core/extensions/timeprovider-testing)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;

public sealed class ExpiryPolicy
{
    private readonly TimeProvider _clock;
    public ExpiryPolicy(TimeProvider clock) =>
        _clock = clock ?? throw new ArgumentNullException(nameof(clock));
    public bool IsExpired(DateTimeOffset expiresAt) => _clock.GetUtcNow() >= expiresAt;
}
```

##### How this code relates to the answer

The policy depends on a controllable time source and explicitly treats equality with the deadline as expired. A test can supply FakeTimeProvider, set a fixed instant, and advance across the boundary without sleeping. Use TimeProvider.System in production. TimeProvider is built into .NET 8+; FakeTimeProvider comes from Microsoft.Extensions.TimeProvider.Testing. This is a pure behavior seam, not a reason to mock every internal helper.

#### Follow-up questions and answers

##### 🟣 What about `Guid.NewGuid()`?

Inject an ID generator when the exact generated value or sequence matters to behavior. Otherwise assert uniqueness/format relationships without pinning a random value. Keep production generation at a boundary and avoid global test hooks that affect concurrent tests.

##### 🟣 What about the file system?

Use a narrow file-store port or temporary isolated directories depending on the behavior under test. A fake is useful for application logic; real filesystem integration tests catch permissions, locking, path, and atomicity behavior that a dictionary fake cannot reproduce.

#### Edge cases

Expiry at exactly the deadline needs an explicit comparison policy; wall clocks can move and local time has DST ambiguity.

#### Trade-offs

A narrow clock is simple; TimeProvider also controls timers, reducing custom infrastructure when tests need it.

---

### 🔵 14.7 **(S)** How would you test a class that has a private method with complex logic?

#### Interview-ready answer

Test it through the public behavior when it is an implementation detail. If it represents a cohesive independently meaningful policy, extract that policy into an internal/public collaborator with its own contract. Complexity alone is not a reason to expose a helper as a public API.

#### Brief explanation

Test a stable behavior with realistic domain inputs and controlled external effects. Pure rules should usually run with real collaborators, while gateways/clocks can use focused doubles. Contract tests validate interchangeable implementations and integration tests validate provider semantics. Assertions on private helper calls are fragile unless the interaction itself is the promised effect.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Practical example

The explained code under question 14.1 in this section provides the relevant mechanism: The tests assert business outcomes and rejection boundaries using real values, not private helper calls. Internal refactoring can preserve these expectations without rewriting mocks. The exception parameter is a compact example choice; a production API can distinguish invalid subtotal from discount more precisely. This test excerpt requires xUnit and has not been executed.

#### Follow-up questions and answers

##### 🟣 Would you make it public?

Not merely for tests. Public visibility creates a supported contract and can allow callers to bypass the owning workflow. Prefer testing the observable result or extracting a genuine responsibility; use internal access deliberately if the module's testing policy supports it.

##### 🟣 What's the alternative?

Extract a pure calculator, parser, or policy and test it directly, while keeping the original class's orchestration tests. If no separate concept exists, add representative public-input cases and avoid reflection-based tests that lock in private structure.

#### Edge cases

A fake repository does not reproduce database transactions/collation; passing unit tests does not prove integration correctness.

#### Trade-offs

Favor behavioral tests over internal call-graph mocks; retain interaction assertions for meaningful boundary effects.

---

### 🔵 14.8 **(L)** What's your rule for when a class should be testable vs when tests should go through a public API?

#### Interview-ready answer

Test stable behavior at the narrowest meaningful boundary. Domain policies deserve focused tests; private glue can be covered through its owner. External adapters need contract/integration tests. Do not require one test class per implementation class or expose internals solely to satisfy a coverage target.

#### Brief explanation

Test a stable behavior with realistic domain inputs and controlled external effects. Pure rules should usually run with real collaborators, while gateways/clocks can use focused doubles. Contract tests validate interchangeable implementations and integration tests validate provider semantics. Assertions on private helper calls are fragile unless the interaction itself is the promised effect.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Practical example

The explained code under question 14.1 in this section provides the relevant mechanism: The tests assert business outcomes and rejection boundaries using real values, not private helper calls. Internal refactoring can preserve these expectations without rewriting mocks. The exception parameter is a compact example choice; a production API can distinguish invalid subtotal from discount more precisely. This test excerpt requires xUnit and has not been executed.

#### Edge cases

A fake repository does not reproduce database transactions/collation; passing unit tests does not prove integration correctness.

#### Trade-offs

Favor behavioral tests over internal call-graph mocks; retain interaction assertions for meaningful boundary effects.

---

### Quick Revision

#### 30-second answer

Test stable behavior with real domain values and controlled external effects. Stubs return data, fakes implement simplified behavior, and mocks verify meaningful interactions. Avoid tests tied to private call graphs. Control clocks, IDs, and filesystem boundaries where needed, and keep integration tests for provider semantics that doubles cannot prove.

#### Common interview traps

- A fake repository does not reproduce database transactions/collation; passing unit tests does not prove integration correctness.
- Expiry at exactly the deadline needs an explicit comparison policy; wall clocks can move and local time has DST ambiguity.

---

## 15. Behavioral Subtyping (Advanced)

### 🔵 15.1 **(S)** What are preconditions and postconditions?

#### Interview-ready answer

Preconditions describe what must be true before a call; postconditions describe what the operation guarantees after successful completion. They include more than parameter types, such as valid ranges, non-null results, state changes, and ownership. Document failure behavior separately so callers know what remains true after rejection.

#### Brief explanation

Think in consumer guarantees: accepted inputs, successful results, failures, effects, ownership, and state history. A provider that accepts only a narrower subset or disposes a borrowed input can break clients despite identical signatures. Write one reusable contract suite and execute it against each implementation. C# nullability/analyzers help, but semantic rules require tests and review.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public interface IReadDocumentStore
{
    Task<string?> ReadAsync(string key, CancellationToken cancellationToken);
}
public interface IWriteDocumentStore
{
    Task WriteAsync(string key, string content, CancellationToken cancellationToken);
}
public sealed class DocumentPublisher
{
    private readonly IWriteDocumentStore _store;
    public DocumentPublisher(IWriteDocumentStore store) =>
        _store = store ?? throw new ArgumentNullException(nameof(store));
    public Task PublishAsync(string key, string content, CancellationToken cancellationToken)
    {
        if (string.IsNullOrWhiteSpace(key)) throw new ArgumentException("Key required", nameof(key));
        ArgumentNullException.ThrowIfNull(content);
        return _store.WriteAsync(key, content, cancellationToken);
    }
}
```

##### How this code relates to the answer

The consumer requires writing explicitly. A read-only store implements only IReadDocumentStore and cannot be passed to DocumentPublisher through ordinary typed code. This removes the production equivalent of a subtype throwing from every unsupported Fly/Save operation. Contract tests must still prove each writer accepts valid inputs and preserves the documented effects; interface implementation alone does not prove LSP.

#### Follow-up questions and answers

##### 🟣 How do they interact with inheritance?

A subtype must accept at least the inputs accepted by the base and provide at least its guarantees. It must also preserve invariants and relevant history/effects. The compiler checks signatures, not the complete behavioral proof.

#### Edge cases

Exception subtype relationships alone do not prove compatibility; undocumented new failure conditions can break recovery.

#### Trade-offs

Split unsupported capabilities rather than throwing from valid base operations; preserve guarantees when adding stronger behavior.

---

### 🔵 15.2 **(S)** Can a derived class strengthen a precondition?

#### Interview-ready answer

No, not if it is to remain substitutable. Requiring a longer identifier or a new setup step rejects previously valid base usage. Model a different capability or change the base contract explicitly rather than introducing a hidden subtype requirement.

#### Brief explanation

Think in consumer guarantees: accepted inputs, successful results, failures, effects, ownership, and state history. A provider that accepts only a narrower subset or disposes a borrowed input can break clients despite identical signatures. Write one reusable contract suite and execute it against each implementation. C# nullability/analyzers help, but semantic rules require tests and review.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Practical example

The explained code under question 15.1 in this section provides the relevant mechanism: The consumer requires writing explicitly. A read-only store implements only IReadDocumentStore and cannot be passed to DocumentPublisher through ordinary typed code. This removes the production equivalent of a subtype throwing from every unsupported Fly/Save operation. Contract tests must still prove each writer accepts valid inputs and preserves the documented effects; interface implementation alone does not prove LSP.

#### Follow-up questions and answers

##### 🟣 What about weaken a postcondition?

It cannot promise less than the base. Returning null, omitting a durable write, or changing ordering where the base guarantees it weakens the contract. A subtype may strengthen guarantees when that does not introduce incompatible effects or requirements.

#### Edge cases

Exception subtype relationships alone do not prove compatibility; undocumented new failure conditions can break recovery.

#### Trade-offs

Split unsupported capabilities rather than throwing from valid base operations; preserve guarantees when adding stronger behavior.

---

### 🔵 15.3 **(S)** Can a derived class throw a more general exception than the base?

#### Interview-ready answer

C# allows it, but behavioral compatibility depends on documented outcomes and conditions. Replacing a known recoverable validation failure with an arbitrary Exception can break caller handling. Exception subtype relationships alone do not prove compatibility; the operation's accepted inputs and promised failures matter.

#### Brief explanation

Think in consumer guarantees: accepted inputs, successful results, failures, effects, ownership, and state history. A provider that accepts only a narrower subset or disposes a borrowed input can break clients despite identical signatures. Write one reusable contract suite and execute it against each implementation. C# nullability/analyzers help, but semantic rules require tests and review.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Practical example

The explained code under question 15.1 in this section provides the relevant mechanism: The consumer requires writing explicitly. A read-only store implements only IReadDocumentStore and cannot be passed to DocumentPublisher through ordinary typed code. This removes the production equivalent of a subtype throwing from every unsupported Fly/Save operation. Contract tests must still prove each writer accepts valid inputs and preserves the documented effects; interface implementation alone does not prove LSP.

#### Follow-up questions and answers

##### 🟣 What about a more specific one?

It may be compatible if it remains within the promised failure category and callers can still handle it. It can still break consumers if it introduces new failure conditions or changes recovery semantics. Contract tests should verify conditions as well as exception types.

#### Edge cases

Exception subtype relationships alone do not prove compatibility; undocumented new failure conditions can break recovery.

#### Trade-offs

Split unsupported capabilities rather than throwing from valid base operations; preserve guarantees when adding stronger behavior.

---

### 🔵 15.4 **(S)** What is an invariant in an inheritance hierarchy?

#### Interview-ready answer

It is a condition all valid instances must preserve across observable operations, including operations introduced by subtypes. Derived behavior must not invalidate base assumptions or expose partially valid state. Protected mutable fields make this harder because subclasses can bypass the base's mutation protocol.

#### Brief explanation

Think in consumer guarantees: accepted inputs, successful results, failures, effects, ownership, and state history. A provider that accepts only a narrower subset or disposes a borrowed input can break clients despite identical signatures. Write one reusable contract suite and execute it against each implementation. C# nullability/analyzers help, but semantic rules require tests and review.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Practical example

The explained code under question 15.1 in this section provides the relevant mechanism: The consumer requires writing explicitly. A read-only store implements only IReadDocumentStore and cannot be passed to DocumentPublisher through ordinary typed code. This removes the production equivalent of a subtype throwing from every unsupported Fly/Save operation. Contract tests must still prove each writer accepts valid inputs and preserves the documented effects; interface implementation alone does not prove LSP.

#### Follow-up questions and answers

##### 🟣 Who is responsible for maintaining it?

The base owns its contract and safe extension design; each derived implementation must preserve it while adding its own guarantees. Clients should not repair invariants after every call. Shared contract tests and restricted hooks help enforce this responsibility.

#### Edge cases

Exception subtype relationships alone do not prove compatibility; undocumented new failure conditions can break recovery.

#### Trade-offs

Split unsupported capabilities rather than throwing from valid base operations; preserve guarantees when adding stronger behavior.

---

### 🔵 15.5 **(S)** What does substitutability require beyond method signatures?

#### Interview-ready answer

Compatible accepted inputs, outputs, invariants, exception conditions, side effects, ownership, timing/ordering promises, and lifecycle semantics. A method with the same signature can still block unexpectedly, dispose borrowed data, or return stale values contrary to the base promise.

#### Brief explanation

Think in consumer guarantees: accepted inputs, successful results, failures, effects, ownership, and state history. A provider that accepts only a narrower subset or disposes a borrowed input can break clients despite identical signatures. Write one reusable contract suite and execute it against each implementation. C# nullability/analyzers help, but semantic rules require tests and review.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Practical example

The explained code under question 15.1 in this section provides the relevant mechanism: The consumer requires writing explicitly. A read-only store implements only IReadDocumentStore and cannot be passed to DocumentPublisher through ordinary typed code. This removes the production equivalent of a subtype throwing from every unsupported Fly/Save operation. Contract tests must still prove each writer accepts valid inputs and preserves the documented effects; interface implementation alone does not prove LSP.

#### Follow-up questions and answers

##### 🟣 What about side effects?

A subtype must not add effects that invalidate client assumptions, such as disposing a borrowed stream or charging twice. Document whether operations are pure, idempotent, transactional, or remote. Substitution must preserve the effects that matter to correctness.

##### 🟣 What about nullability?

Do not reject null if the base accepts it or return null if the base guarantees non-null. Nullable annotations communicate some intent, but reflection, external data, and suppression can bypass static checks. Runtime validation and tests remain necessary.

#### Edge cases

Exception subtype relationships alone do not prove compatibility; undocumented new failure conditions can break recovery.

#### Trade-offs

Split unsupported capabilities rather than throwing from valid base operations; preserve guarantees when adding stronger behavior.

---

### 🔵 15.6 **(A)** How would you enforce behavioral subtyping across a large codebase?

#### Interview-ready answer

Publish capability contracts with explicit inputs, results, effects, and failures; run reusable contract tests for every implementation. Add nullability/analyzers and architecture rules for unsupported-operation stubs and consumer downcasts. Require extension review and old-client tests for public contracts. Static tools support enforcement but cannot prove arbitrary business semantics.

#### Brief explanation

Think in consumer guarantees: accepted inputs, successful results, failures, effects, ownership, and state history. A provider that accepts only a narrower subset or disposes a borrowed input can break clients despite identical signatures. Write one reusable contract suite and execute it against each implementation. C# nullability/analyzers help, but semantic rules require tests and review.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Practical example

The explained code under question 15.1 in this section provides the relevant mechanism: The consumer requires writing explicitly. A read-only store implements only IReadDocumentStore and cannot be passed to DocumentPublisher through ordinary typed code. This removes the production equivalent of a subtype throwing from every unsupported Fly/Save operation. Contract tests must still prove each writer accepts valid inputs and preserves the documented effects; interface implementation alone does not prove LSP.

#### Edge cases

Exception subtype relationships alone do not prove compatibility; undocumented new failure conditions can break recovery.

#### Trade-offs

Split unsupported capabilities rather than throwing from valid base operations; preserve guarantees when adding stronger behavior.

---

### Quick Revision

#### 30-second answer

Substitution requires compatible accepted inputs, promised outputs, invariants, effects, failures, and lifecycle, not just signatures. A subtype cannot strengthen preconditions or weaken postconditions. Exception specificity alone is insufficient. Use explicit contracts, nullability/analyzers, and reusable implementation contract tests; static typing cannot prove arbitrary business semantics.

#### Common interview traps

- Exception subtype relationships alone do not prove compatibility; undocumented new failure conditions can break recovery.

---

## 16. Robust API Design

### 🔵 16.1 **(S)** What is "valid by construction"?

#### Interview-ready answer

Successful creation yields an object whose invariants already hold, so callers do not need a separate validation ritual before normal use. Require essential values, validate cross-field rules, and avoid public setters that can later undo the guarantee. Boundary parsing and rehydration must enter through validated paths.

#### Brief explanation

Validate all relevant inputs before changing state, then apply the transition as one logical operation. For a confirmed order, both nonempty lines and valid quantities must hold. In-memory encapsulation protects ordinary callers; persistence transactions and optimistic concurrency protect competing writers. Boundary DTO validation is additional defense, not a replacement for the domain rule.

**Sources:** [Domain models and invariants](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.Linq;

public sealed class OrderLine
{
    public string Sku { get; }
    public int Quantity { get; }
    public decimal UnitPrice { get; }
    public OrderLine(string sku, int quantity, decimal unitPrice)
    {
        if (string.IsNullOrWhiteSpace(sku)) throw new ArgumentException("SKU required", nameof(sku));
        if (quantity <= 0) throw new ArgumentOutOfRangeException(nameof(quantity));
        if (unitPrice < 0) throw new ArgumentOutOfRangeException(nameof(unitPrice));
        (Sku, Quantity, UnitPrice) = (sku, quantity, unitPrice);
    }
}
public sealed class Order
{
    private readonly List<OrderLine> _lines = new();
    private readonly ReadOnlyCollection<OrderLine> _view;
    public Guid Id { get; }
    public bool IsConfirmed { get; private set; }
    public IReadOnlyList<OrderLine> Lines => _view;
    public decimal Total => _lines.Sum(x => x.UnitPrice * x.Quantity);
    public Order(Guid id)
    {
        if (id == Guid.Empty) throw new ArgumentException("ID required", nameof(id));
        Id = id;
        _view = _lines.AsReadOnly();
    }
    public void AddLine(OrderLine line)
    {
        ArgumentNullException.ThrowIfNull(line);
        if (IsConfirmed) throw new InvalidOperationException("Order already confirmed");
        _lines.Add(line);
    }
    public void Confirm()
    {
        if (IsConfirmed) throw new InvalidOperationException("Order already confirmed");
        if (_lines.Count == 0) throw new InvalidOperationException("At least one line required");
        IsConfirmed = true;
    }
}
```

##### How this code relates to the answer

OrderLine validates before assignment and exposes immutable values. Order owns membership and exposes a wrapper rather than the List itself. AddLine rejects mutation after confirmation; Confirm validates the cross-field state before committing. A line with quantity 2 and unit price 125 contributes 250 to Total. The view is live, not a snapshot, and the type assumes externally serialized use; persistence concurrency and multi-currency rules are outside this example.

#### Follow-up questions and answers

##### 🟣 How would you apply it to a domain entity?

Require identity and essential values in a constructor/factory, encapsulate transitions, and own child mutation. Return an explicit validation result for expected rejection if that fits the API. Never publish a half-created entity or rely on callers to call Initialize afterward.

##### 🟣 What about a DTO?

A DTO may intentionally represent untrusted or incomplete boundary data. Validate and map it before entering the domain. Required/nullable metadata can improve tooling but is not a substitute for semantic validation, especially for cross-field rules and unknown enum values.

#### Edge cases

Constructor checks can be bypassed by some materialization paths; required/init/nullability do not enforce arbitrary business rules.

#### Trade-offs

Use exceptions for programmer misuse or an explicit result for expected rejection; keep one authoritative rule implementation.

---

### 🔵 16.2 **(S)** What is Command-Query Separation?

#### Interview-ready answer

A command changes state; a query returns information without changing observable business state. This makes effects easier to reason about. It is not the same as CQRS, which separates read/write models or paths architecturally. Incidental caching can be acceptable if it does not alter the query's promised semantics.

#### Brief explanation

A query should not change observable business state, while a command performs a transition. Atomic reserve/dequeue/create operations can deliberately return data because separating them would introduce a race or extra protocol. Distinguish this local design rule from CQRS architecture and document combined effects honestly.

**Sources:** [C# object-oriented techniques](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/)

#### Practical example

The explained code under question 16.1 in this section provides the relevant mechanism: OrderLine validates before assignment and exposes immutable values. Order owns membership and exposes a wrapper rather than the List itself. AddLine rejects mutation after confirmation; Confirm validates the cross-field state before committing. A line with quantity 2 and unit price 125 contributes 250 to Total. The view is live, not a snapshot, and the type assumes externally serialized use; persistence concurrency and multi-currency rules are outside this example.

#### Follow-up questions and answers

##### 🟣 When would you violate it deliberately?

Atomic operations such as dequeue, reserve-and-return, or create-and-return-ID can reasonably change state and return a result. Make the combined effect explicit rather than forcing callers into a racy query-then-command sequence.

#### Edge cases

Lazy I/O, hidden writes, and destructive reads can surprise callers; naming should make effects visible.

#### Trade-offs

CQS improves reasoning; combined command/result operations are justified when they provide atomicity or useful identity/status.

---

### 🔵 16.3 **(S)** What is a fluent API? What are the trade-offs?

#### Interview-ready answer

A fluent API supports chained calls that read like a small language. It can improve discoverability for builders or query composition, but may hide mutation, defer errors, or permit invalid call ordering. Clarify whether each call mutates one builder or returns a new immutable value.

#### Brief explanation

Fluency is an API presentation choice, not a correctness guarantee. A builder can collect inputs and validate once at Build, while immutable fluent methods return new values. Make mutation, ordering, and error timing explicit. A chain that performs several remote effects can obscure recovery and should usually be written as clear statements.

**Sources:** [C# object-oriented techniques](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/)

#### Follow-up questions and answers

##### 🟣 When would you avoid one?

When operations have significant I/O, ambiguous ownership, complex branching, or order-sensitive failure handling that chaining obscures. Prefer explicit statements for a workflow with separate commits and recovery steps. A short chain is not inherently more readable.

#### Edge cases

Ignoring an immutable method's returned value loses the update; reusable mutable builders need reset/ownership rules.

#### Trade-offs

Use fluency for concise configuration/query composition, not to hide lifecycle or transaction steps.

---

### 🔵 16.4 **(S)** What is the difference between a mutable and an immutable API?

#### Interview-ready answer

A mutable API changes an existing object's state; an immutable API returns a new value while preserving the old one. Mutation can be efficient for owned state, while immutability simplifies sharing and snapshots. Neither removes the need for concurrency control around replacing a shared current value.

#### Brief explanation

Immutability is about observable semantic state and aliases, not just setter syntax. Copy mutable inputs, avoid mutable outputs, and use immutable nested values. A read-only collection wrapper can still change as its owner changes; an immutable container can still contain mutable objects. Structural sharing can reduce copying when the storage contract supports it.

**Sources:** [Record equality and shallow copying](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.Linq;

public sealed class RoutingSnapshot
{
    private readonly ReadOnlyCollection<string> _routes;
    public IReadOnlyList<string> Routes => _routes;
    public RoutingSnapshot(IEnumerable<string> routes)
    {
        ArgumentNullException.ThrowIfNull(routes);
        string[] owned = routes.ToArray();
        if (owned.Any(string.IsNullOrWhiteSpace)) throw new ArgumentException("Invalid route", nameof(routes));
        _routes = Array.AsReadOnly(owned);
    }
}
```

##### How this code relates to the answer

ToArray establishes ownership so later changes to the input collection cannot change membership. The wrapper prevents exposing the owned array as a mutable array, and string elements are immutable. This creates an immutable observation surface without promising structural Equals. It copies O(n) references and allocates storage; mutable element types would need additional copying or immutable projections.

#### Follow-up questions and answers

##### 🟣 How does the choice affect the consumer?

Consumers of mutable APIs must understand aliases, lifecycle, and synchronization. Consumers of immutable APIs must use the returned value and account for allocation/copying. Document whether old references remain valid and whether nested state is also immutable.

#### Edge cases

Readonly references and init properties are shallow; default structs may bypass validation.

#### Trade-offs

Deep immutability simplifies sharing and key use; copying/allocations can be material, so measure and use explicit ownership when appropriate.

---

### 🔵 16.5 **(S)** How would you design a class so callers can't misuse it?

#### Interview-ready answer

Make invalid combinations unrepresentable where practical, require complete construction, expose intent-revealing operations, and restrict mutation/ownership. Use typed identifiers and state-specific capabilities for important protocols. You cannot prevent arbitrary reflection or malicious code, so state the supported trust boundary.

#### Brief explanation

Validate all relevant inputs before changing state, then apply the transition as one logical operation. For a confirmed order, both nonempty lines and valid quantities must hold. In-memory encapsulation protects ordinary callers; persistence transactions and optimistic concurrency protect competing writers. Boundary DTO validation is additional defense, not a replacement for the domain rule.

**Sources:** [Domain models and invariants](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model)

#### Practical example

The explained code under question 16.1 in this section provides the relevant mechanism: OrderLine validates before assignment and exposes immutable values. Order owns membership and exposes a wrapper rather than the List itself. AddLine rejects mutation after confirmation; Confirm validates the cross-field state before committing. A line with quantity 2 and unit price 125 contributes 250 to Total. The view is live, not a snapshot, and the type assumes externally serialized use; persistence concurrency and multi-currency rules are outside this example.

#### Follow-up questions and answers

##### 🟣 Give a concrete example.

A Money value requires a supported currency and validates arithmetic between currencies. An Order exposes Confirm only after its own checks and does not expose a public Status setter. A transaction owner returns a scope/token so commit/disposal rules are explicit rather than hidden in method names.

#### Edge cases

Constructor checks can be bypassed by some materialization paths; required/init/nullability do not enforce arbitrary business rules.

#### Trade-offs

Use exceptions for programmer misuse or an explicit result for expected rejection; keep one authoritative rule implementation.

---

### 🔵 16.6 **(L)** What's your API design checklist for a new public class?

#### Interview-ready answer

Review purpose, naming, valid construction, nullability, exceptions/results, equality, mutation, ownership, thread safety, async/cancellation, and versioning. Include serialization and trimming/AOT where applicable. Prototype consumer usage, test failure paths and old binaries, and document extension points before shipping.

#### Brief explanation

A public/protected API is a long-lived semantic commitment. Specify construction, effects, ownership, thread safety, errors, cancellation, and versioning. Test realistic external implementations and old compiled consumers. Prefer narrow capabilities and adapters over exposing representation or undocumented lifecycle hooks.

**Sources:** [Source, binary, and behavioral compatibility](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/breaking-changes) · [Default interface evolution](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System.Threading;
using System.Threading.Tasks;

public interface IDocumentReader
{
    Task<string?> ReadAsync(string key, CancellationToken cancellationToken);
}
public interface IBatchDocumentReader : IDocumentReader
{
    Task<string?[]> ReadManyAsync(string[] keys, CancellationToken cancellationToken);
}
```

##### How this code relates to the answer

The old interface is unchanged, so old implementations remain valid. New consumers can require IBatchDocumentReader or negotiate it at a boundary and use a documented fallback. The new operation must define ordering, partial failure, limits, and cancellation before release. This example uses a new capability rather than pretending every old reader supports a stronger batch guarantee; test old binaries and semantic behavior separately.

#### Edge cases

Adding overloads can create source ambiguity; changing defaults or hook order can break behavior without a CLR signature change.

#### Trade-offs

Small stable surfaces ease evolution; extensibility adds testing/support burden and should match actual consumer needs.

---

### Quick Revision

#### 30-second answer

Make valid construction and controlled transitions the normal path. Separate commands from queries unless an explicit combined operation provides atomicity or useful results. Fluent syntax must not hide mutation or effects. Document ownership, nullability, errors, cancellation, equality, threading, and evolution, and prototype consumer usage before freezing a public API.

#### Common interview traps

- Constructor checks can be bypassed by some materialization paths; required/init/nullability do not enforce arbitrary business rules.
- Lazy I/O, hidden writes, and destructive reads can surprise callers; naming should make effects visible.
- Ignoring an immutable method's returned value loses the update; reusable mutable builders need reset/ownership rules.
- Readonly references and init properties are shallow; default structs may bypass validation.

---

## 17. Evolution of Interfaces & Hierarchies

### 🔵 17.1 **(S)** What is a backward-compatible change to an interface?

#### Interview-ready answer

Compatibility depends on source, binary, behavior, and target-runtime dimensions. Documentation clarification or a correctly supported default member may preserve existing implementers, but adding an abstract required member generally does not. Validate old compiled implementations rather than assuming an additive source edit is safe.

#### Brief explanation

Compatibility has source, binary, behavioral, and data dimensions. Test old binaries as well as recompilation. Default interface members can help only when correct fallback semantics and target-runtime support exist. New capability interfaces/adapters are often safer for new guarantees. Deprecation needs a replacement, adoption evidence, and a published support window.

**Sources:** [Source, binary, and behavioral compatibility](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/breaking-changes) · [Default interface evolution](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System.Threading;
using System.Threading.Tasks;

public interface IDocumentReader
{
    Task<string?> ReadAsync(string key, CancellationToken cancellationToken);
}
public interface IBatchDocumentReader : IDocumentReader
{
    Task<string?[]> ReadManyAsync(string[] keys, CancellationToken cancellationToken);
}
```

##### How this code relates to the answer

The old interface is unchanged, so old implementations remain valid. New consumers can require IBatchDocumentReader or negotiate it at a boundary and use a documented fallback. The new operation must define ordering, partial failure, limits, and cancellation before release. This example uses a new capability rather than pretending every old reader supports a stronger batch guarantee; test old binaries and semantic behavior separately.

#### Follow-up questions and answers

##### 🟣 What about a breaking change?

Removing/renaming members, changing signatures or constraints, adding required abstract members, or changing promised behavior can break consumers. Nullability and overload changes may break source/warnings even without changing CLR signatures. Evaluate all supported consumer languages and targets.

#### Edge cases

Optional parameters can preserve source calls while a replaced signature breaks binaries; parameter renames affect named arguments.

#### Trade-offs

Keep low-cost compatibility adapters when useful; a major version signals a break but does not remove migration responsibility.

---

### 🔵 17.2 **(S)** How do default interface members help versioning?

#### Interview-ready answer

They let existing implementers use a correct fallback for a new operation on supported runtimes. This can reduce immediate implementation breakage, but it does not solve new state or stronger guarantees. Test dispatch and semantic compatibility, not just compilation.

#### Brief explanation

Compatibility has source, binary, behavioral, and data dimensions. Test old binaries as well as recompilation. Default interface members can help only when correct fallback semantics and target-runtime support exist. New capability interfaces/adapters are often safer for new guarantees. Deprecation needs a replacement, adoption evidence, and a published support window.

**Sources:** [Source, binary, and behavioral compatibility](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/breaking-changes) · [Default interface evolution](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions)

#### Code example

Independent type-definition example; imports are included.

```csharp
using System;

public interface ITextReader
{
    string Read();
    public int ReadLength() => Read().Length;
}
public sealed class FixedTextReader : ITextReader
{
    public string Read() => "ORD-101";
}
public static class DefaultMemberExample
{
    public static void Run()
    {
        ITextReader reader = new FixedTextReader();
        Console.WriteLine(reader.ReadLength()); // 7
    }
}
```

##### How this code relates to the answer

ReadLength has a valid fallback derived from the original non-null Read contract. The existing class need not implement it, and invocation through ITextReader prints 7. The default does not appear as an ordinary class member. This requires C# 8+ and a runtime supporting default interface dispatch; it is not a .NET Framework compatibility guarantee. A new capability is preferable if the new operation needs stronger guarantees or new state.

#### Follow-up questions and answers

##### 🟣 What are their limits?

No per-instance fields, runtime support requirements, possible conflicts, and behavior that may be inappropriate for old implementations. They are usually consumed through an interface view. A new capability interface is safer when the new operation cannot be implemented from the old contract.

#### Edge cases

Optional parameters can preserve source calls while a replaced signature breaks binaries; parameter renames affect named arguments.

#### Trade-offs

Keep low-cost compatibility adapters when useful; a major version signals a break but does not remove migration responsibility.

---

### 🔵 17.3 **(S)** What is a covariant return type? When would you use one?

#### Interview-ready answer

An override can return a more specific reference type than the base member promises, such as a derived report factory returning PdfReport. It preserves base usability while improving derived-call typing. C# 9 introduced class override support; do not confuse it with generic variance or assume arbitrary implicit interface implementations may change return types.

#### Brief explanation

A derived override may strengthen the static return type when the reference conversion preserves the base promise. Calling through a base reference still exposes the base return type; the runtime result can be derived. This is distinct from out generic variance and from changing the return type of an ordinary interface implementation.

**Sources:** [C# polymorphism](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/polymorphism) · [Override and covariant returns](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
public class Report { }
public sealed class PdfReport : Report { }
public abstract class ReportFactory
{
    public abstract Report Create();
}
public sealed class PdfReportFactory : ReportFactory
{
    public override PdfReport Create() => new PdfReport();
}
```

##### How this code relates to the answer

The override strengthens the return type to PdfReport while preserving the base promise. A derived factory view gets a statically typed PdfReport; a base view gets Report with the same runtime result. This requires suitable C# 9+ class-override support and is not permission to change an ordinary implicit interface implementation return type.

#### Edge cases

Class override support requires suitable language/runtime targets; interface implementation rules are not automatically identical.

#### Trade-offs

Use it to remove proven downcasts in factories/copy methods, not to weaken the base contract.

---

### 🔵 17.4 **(S)** What is the fragile base class problem, and how do you avoid it?

#### Interview-ready answer

Subclasses can depend on undocumented base sequencing or protected representation, so internal base changes break them. Avoid construction-time virtual calls, keep state private, minimize hooks, and define contract tests for extension behavior. Prefer composed policies when the variation does not require inheritance.

#### Brief explanation

The extension contract includes hook order, invariants, and super-call expectations, not only public signatures. A base algorithm that starts calling a virtual hook twice can break subclasses without changing their code. Characterize existing implementations, keep state private, and extract independently varying behavior into a policy behind the old API.

**Sources:** [C# polymorphism](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/polymorphism) · [Override and covariant returns](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;

public interface IDiscountPolicy
{
    decimal Calculate(decimal subtotal);
}
public sealed class PercentageDiscount : IDiscountPolicy
{
    private readonly decimal _rate;
    public PercentageDiscount(decimal rate)
    {
        if (rate < 0 || rate > 1) throw new ArgumentOutOfRangeException(nameof(rate));
        _rate = rate;
    }
    public decimal Calculate(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        return subtotal * _rate;
    }
}
public sealed class PricingService
{
    private readonly IDiscountPolicy _discount;
    public PricingService(IDiscountPolicy discount) =>
        _discount = discount ?? throw new ArgumentNullException(nameof(discount));
    public decimal Net(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        decimal discount = _discount.Calculate(subtotal);
        if (discount < 0 || discount > subtotal)
            throw new InvalidOperationException("Policy violated discount contract");
        return subtotal - discount;
    }
}
```

##### How this code relates to the answer

PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Edge cases

Adding a virtual member can be signature-additive yet behaviorally breaking if the base starts invoking it in new situations.

#### Trade-offs

Adapters allow gradual migration; a rewrite can remove complexity but risks losing undocumented behavior and consumer compatibility.

---

### 🔵 17.5 **(S)** A new member is added to a public interface and breaks many implementers. How would you evolve the contract safely?

#### Interview-ready answer

Restore the original interface and introduce a new capability or a semantically valid default on supported targets. Provide adapters and feature detection at the boundary. Test external implementations and old binaries, publish a migration window, and avoid a default that merely throws for normal usage.

#### Brief explanation

Compatibility has source, binary, behavioral, and data dimensions. Test old binaries as well as recompilation. Default interface members can help only when correct fallback semantics and target-runtime support exist. New capability interfaces/adapters are often safer for new guarantees. Deprecation needs a replacement, adoption evidence, and a published support window.

**Sources:** [Source, binary, and behavioral compatibility](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/breaking-changes) · [Default interface evolution](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions)

#### Practical example

The explained code under question 17.1 in this section provides the relevant mechanism: The old interface is unchanged, so old implementations remain valid. New consumers can require IBatchDocumentReader or negotiate it at a boundary and use a documented fallback. The new operation must define ordering, partial failure, limits, and cancellation before release. This example uses a new capability rather than pretending every old reader supports a stronger batch guarantee; test old binaries and semantic behavior separately.

#### Edge cases

Optional parameters can preserve source calls while a replaced signature breaks binaries; parameter renames affect named arguments.

#### Trade-offs

Keep low-cost compatibility adapters when useful; a major version signals a break but does not remove migration responsibility.

---

### 🔵 17.6 **(L)** What's your deprecation strategy for a public type?

#### Interview-ready answer

Provide a supported replacement and adapter first, mark obsolete with actionable guidance, and publish the support/removal policy. Track adoption before removing in a planned breaking release. Preserve old behavior during the migration rather than using deprecation as permission to change defaults silently.

#### Brief explanation

Compatibility has source, binary, behavioral, and data dimensions. Test old binaries as well as recompilation. Default interface members can help only when correct fallback semantics and target-runtime support exist. New capability interfaces/adapters are often safer for new guarantees. Deprecation needs a replacement, adoption evidence, and a published support window.

**Sources:** [Source, binary, and behavioral compatibility](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/breaking-changes) · [Default interface evolution](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions)

#### Practical example

The explained code under question 17.1 in this section provides the relevant mechanism: The old interface is unchanged, so old implementations remain valid. New consumers can require IBatchDocumentReader or negotiate it at a boundary and use a documented fallback. The new operation must define ordering, partial failure, limits, and cancellation before release. This example uses a new capability rather than pretending every old reader supports a stronger batch guarantee; test old binaries and semantic behavior separately.

#### Follow-up questions and answers

##### 🟣 How do you track adoption?

Use repository/package dependency analysis, build warnings, migration-tool reports, support feedback, and privacy-appropriate opt-in telemetry. External consumers may be invisible, so absence of internal usage is not proof that removal is safe.

#### Edge cases

Optional parameters can preserve source calls while a replaced signature breaks binaries; parameter renames affect named arguments.

#### Trade-offs

Keep low-cost compatibility adapters when useful; a major version signals a break but does not remove migration responsibility.

---

### 🔵 17.7 **(A)** How do you evolve a public SDK across multiple versions without breaking consumers?

#### Interview-ready answer

Maintain API baselines, old-binary/source tests, contract fixtures, and explicit supported-target policies. Prefer additive capabilities and adapters; isolate version-specific provider behavior. Publish migration tooling and deprecation windows, and distinguish behavioral/serialization breaks from signature breaks. A major version communicates a break but does not make migration effortless.

#### Brief explanation

A public/protected API is a long-lived semantic commitment. Specify construction, effects, ownership, thread safety, errors, cancellation, and versioning. Test realistic external implementations and old compiled consumers. Prefer narrow capabilities and adapters over exposing representation or undocumented lifecycle hooks.

**Sources:** [Source, binary, and behavioral compatibility](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/breaking-changes) · [Default interface evolution](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions)

#### Practical example

The explained code under question 17.1 in this section provides the relevant mechanism: The old interface is unchanged, so old implementations remain valid. New consumers can require IBatchDocumentReader or negotiate it at a boundary and use a documented fallback. The new operation must define ordering, partial failure, limits, and cancellation before release. This example uses a new capability rather than pretending every old reader supports a stronger batch guarantee; test old binaries and semantic behavior separately.

#### Edge cases

Adding overloads can create source ambiguity; changing defaults or hook order can break behavior without a CLR signature change.

#### Trade-offs

Small stable surfaces ease evolution; extensibility adds testing/support burden and should match actual consumer needs.

---

### Quick Revision

#### 30-second answer

Evaluate source, binary, behavioral, and data compatibility separately. Default interface members need correct fallbacks and supported runtimes; new capability interfaces often fit stronger guarantees. Covariant returns strengthen class override results. Keep extension hooks stable, provide adapters and deprecation guidance, and test old compiled consumers and external implementations.

#### Common interview traps

- Optional parameters can preserve source calls while a replaced signature breaks binaries; parameter renames affect named arguments.
- Class override support requires suitable language/runtime targets; interface implementation rules are not automatically identical.
- Adding a virtual member can be signature-additive yet behaviorally breaking if the base starts invoking it in new situations.
- Adding overloads can create source ambiguity; changing defaults or hook order can break behavior without a CLR signature change.

---

## 18. Advanced Equality & Identity

### 🔵 18.1 **(S)** How do you model identity separately from value equality?

#### Interview-ready answer

Use an immutable typed ID for entities and value equality for identity-free concepts such as Money or Address. Mutable entity attributes should not determine identity. Distinguish reference identity, database identity, and business identity, especially before persistence assigns a key.

#### Brief explanation

Separate runtime reference identity from domain identity. Two Order instances loaded in different scopes can have the same OrderId but different tracked state. Decide whether application equality means identity or reference equality, and never include mutable status/lines merely because they are properties. A value object is replaceable by an equal value, while an entity retains continuity across updates.

**Sources:** [Domain models and invariants](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Collections.Generic;

public sealed class CustomerId : IEquatable<CustomerId>
{
    public Guid Value { get; }
    public CustomerId(Guid value)
    {
        if (value == Guid.Empty) throw new ArgumentException("ID required", nameof(value));
        Value = value;
    }
    public bool Equals(CustomerId? other) => other is not null && Value == other.Value;
    public override bool Equals(object? obj) => obj is CustomerId other && Equals(other);
    public override int GetHashCode() => Value.GetHashCode();
    public static bool operator ==(CustomerId? left, CustomerId? right) =>
        ReferenceEquals(left, right) || (left is not null && left.Equals(right));
    public static bool operator !=(CustomerId? left, CustomerId? right) => !(left == right);
}
public static class IdentityExample
{
    public static bool Lookup(Guid value)
    {
        var keys = new HashSet<CustomerId> { new CustomerId(value) };
        return keys.Contains(new CustomerId(value));
    }
}
```

##### How this code relates to the answer

All equality paths and hashing use the same immutable Guid. Lookup returns true for a nonempty Guid even though insertion and lookup use different reference instances. Sealing prevents a derived type from adding incompatible equality state. Mutable customer attributes should live outside CustomerId; changing a name cannot alter this key. Test null/operator behavior and equal-hash consistency; do not persist GetHashCode as the identifier.

#### Edge cases

Database-generated IDs can be absent before persistence; default IDs must not make all new entities accidentally equal.

#### Trade-offs

Typed immutable IDs clarify meaning; reference semantics may be preferable for tracking/resource owners.

---

### 🔵 18.2 **(S)** How do you define equality for a type that participates in an inheritance hierarchy?

#### Interview-ready answer

Define whether equality requires exact runtime type or a shared identity across subtypes, then implement it consistently in every path. Do not let derived fields silently change one direction of comparison. Seal value types where extension is not needed and use comparers when multiple equality policies are legitimate.

#### Brief explanation

Choose whether equality requires the same runtime type or a shared identity contract. Base/derived comparisons must be symmetric and transitive, including when derived state is relevant. Record classes synthesize an equality contract that distinguishes runtime record types. Sealing value objects or using external comparers avoids accidental extension of equality semantics.

**Sources:** [Record equality and shallow copying](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record)

#### Practical example

The explained code under question 18.1 in this section provides the relevant mechanism: All equality paths and hashing use the same immutable Guid. Lookup returns true for a nonempty Guid even though insertion and lookup use different reference instances. Sealing prevents a derived type from adding incompatible equality state. Mutable customer attributes should live outside CustomerId; changing a name cannot alter this key. Test null/operator behavior and equal-hash consistency; do not persist GetHashCode as the identifier.

#### Follow-up questions and answers

##### 🟣 What about hash code stability?

The fields used by equality and hashing must remain stable while used as a key. Hashes need not be stable across processes or versions and should not be persisted as identity. A hierarchy policy must hash equal cross-type values consistently if it permits them to compare equal.

#### Edge cases

A base ignoring derived fields while the derived compares them can break symmetry; hash consistency must follow the chosen policy.

#### Trade-offs

Exact-type equality is simple for values; cross-type entity identity can work only with a carefully shared contract.

---

### 🔵 18.3 **(S)** Why are immutable keys preferred in dictionaries and sets?

#### Interview-ready answer

They preserve the bucket/equality relationship after insertion and simplify reasoning under concurrency. Use immutable IDs or snapshot keys rather than mutable aggregates. Immutability alone is not enough if Equals/GetHashCode disagree or nested referenced values remain mutable.

#### Brief explanation

Hash collections store an entry using the hash/equality state at insertion. Mutation can change the lookup path without moving the entry. The object remains reachable through the collection even when Contains fails. Fix the design with an immutable key or controlled remove-before-change/reinsert protocol; changing to ConcurrentDictionary does not repair unstable key semantics.

**Sources:** [Equals/GetHashCode requirements](https://learn.microsoft.com/en-us/dotnet/api/system.object.gethashcode?view=net-10.0)

#### Practical example

The explained code under question 18.1 in this section provides the relevant mechanism: All equality paths and hashing use the same immutable Guid. Lookup returns true for a nonempty Guid even though insertion and lookup use different reference instances. Sealing prevents a derived type from adding incompatible equality state. Mutable customer attributes should live outside CustomerId; changing a name cannot alter this key. Test null/operator behavior and equal-hash consistency; do not persist GetHashCode as the identifier.

#### Follow-up questions and answers

##### 🟣 What breaks with mutable keys?

Lookup/removal can miss entries, deduplication can fail, and apparent duplicates can appear after mutation. Enumeration can still reveal the object. Remove-before-change and reinsert is possible only under a controlled protocol; immutable keys are usually safer.

#### Edge cases

Failure is not mathematically guaranteed for every pair because hashes can collide, but correctness cannot depend on a collision.

#### Trade-offs

Use immutable IDs for entities and owned immutable value keys; mutable content equality is unsafe for long-lived key use.

---

### 🔵 18.4 **(S)** What is the interaction between `Equals`, `GetHashCode`, and `IEquatable<T>`?

#### Interview-ready answer

`IEquatable<T>` supplies typed equality used by generic comparers when available. Object.Equals and any operators must agree with it. GetHashCode places candidates into buckets; equality resolves matches/collisions. Implementing only typed equality or only hashing can leave different call paths inconsistent.

#### Brief explanation

Hashing narrows candidates; equality decides matches. Equal values require equal hashes, but collisions are legal. Use the same semantic fields and normalization in typed equality, object equality, operators, and hashing. Hash codes are process/runtime-dependent implementation aids, not persistent identifiers. Prefer immutable equality state for dictionary/set keys.

**Sources:** [Equals/GetHashCode requirements](https://learn.microsoft.com/en-us/dotnet/api/system.object.gethashcode?view=net-10.0)

#### Practical example

The explained code under question 18.1 in this section provides the relevant mechanism: All equality paths and hashing use the same immutable Guid. Lookup returns true for a nonempty Guid even though insertion and lookup use different reference instances. Sealing prevents a derived type from adding incompatible equality state. Mutable customer attributes should live outside CustomerId; changing a name cannot alter this key. Test null/operator behavior and equal-hash consistency; do not persist GetHashCode as the identifier.

#### Edge cases

Reference equality, operator binding, and custom comparer equality can differ; test the actual collection comparer.

#### Trade-offs

Generated record equality reduces boilerplate only when member semantics match the intended domain value.

---

### 🔵 18.5 **(S)** What does a value object need for correctness?

#### Interview-ready answer

It needs intentional semantic equality, matching hashing, valid construction, and no independent identity. Immutability is strongly preferred so shared references and key use remain safe. Define units, normalization, collection order, and default-value behavior explicitly rather than relying on generated members blindly.

#### Brief explanation

Immutability is about observable semantic state and aliases, not just setter syntax. Copy mutable inputs, avoid mutable outputs, and use immutable nested values. A read-only collection wrapper can still change as its owner changes; an immutable container can still contain mutable objects. Structural sharing can reduce copying when the storage contract supports it.

**Sources:** [Record equality and shallow copying](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.Linq;

public sealed class RoutingSnapshot
{
    private readonly ReadOnlyCollection<string> _routes;
    public IReadOnlyList<string> Routes => _routes;
    public RoutingSnapshot(IEnumerable<string> routes)
    {
        ArgumentNullException.ThrowIfNull(routes);
        string[] owned = routes.ToArray();
        if (owned.Any(string.IsNullOrWhiteSpace)) throw new ArgumentException("Invalid route", nameof(routes));
        _routes = Array.AsReadOnly(owned);
    }
}
```

##### How this code relates to the answer

ToArray establishes ownership so later changes to the input collection cannot change membership. The wrapper prevents exposing the owned array as a mutable array, and string elements are immutable. This creates an immutable observation surface without promising structural Equals. It copies O(n) references and allocates storage; mutable element types would need additional copying or immutable projections.

#### Follow-up questions and answers

##### 🟣 What about a shared reference across services?

Across processes, share a serialized contract/value representation, not a live object reference. Each service validates and maps to its own model. Even within one process, sharing an immutable value is safe only if nested state and publication are controlled.

#### Edge cases

Readonly references and init properties are shallow; default structs may bypass validation.

#### Trade-offs

Deep immutability simplifies sharing and key use; copying/allocations can be material, so measure and use explicit ownership when appropriate.

---

### 🔵 18.6 **(L)** What's your rule for value objects vs entities in a domain model?

#### Interview-ready answer

Choose entities for stable identity and lifecycle, value objects for replaceable attribute-defined concepts. Keep IDs immutable and local rules close to the owner. Do not make every DTO a domain value object or every database row an aggregate; model business meaning and consistency needs.

#### Brief explanation

Separate runtime reference identity from domain identity. Two Order instances loaded in different scopes can have the same OrderId but different tracked state. Decide whether application equality means identity or reference equality, and never include mutable status/lines merely because they are properties. A value object is replaceable by an equal value, while an entity retains continuity across updates.

**Sources:** [Domain models and invariants](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model)

#### Practical example

The explained code under question 18.1 in this section provides the relevant mechanism: All equality paths and hashing use the same immutable Guid. Lookup returns true for a nonempty Guid even though insertion and lookup use different reference instances. Sealing prevents a derived type from adding incompatible equality state. Mutable customer attributes should live outside CustomerId; changing a name cannot alter this key. Test null/operator behavior and equal-hash consistency; do not persist GetHashCode as the identifier.

#### Edge cases

Database-generated IDs can be absent before persistence; default IDs must not make all new entities accidentally equal.

#### Trade-offs

Typed immutable IDs clarify meaning; reference semantics may be preferable for tracking/resource owners.

---

### Quick Revision

#### 30-second answer

Entities preserve identity across mutable state; values compare by semantic attributes. Choose hierarchy equality deliberately and preserve symmetry, transitivity, and hash consistency. Use immutable keys and align IEquatable with object equality. Across services, exchange validated value representations and IDs rather than sharing live mutable domain graphs.

#### Common interview traps

- Database-generated IDs can be absent before persistence; default IDs must not make all new entities accidentally equal.
- A base ignoring derived fields while the derived compares them can break symmetry; hash consistency must follow the chosen policy.
- Failure is not mathematically guaranteed for every pair because hashes can collide, but correctness cannot depend on a collision.
- Reference equality, operator binding, and custom comparer equality can differ; test the actual collection comparer.

---

## 19. Type & Performance Trade-offs

### 🔵 19.1 **(S)** Class vs struct vs record — when would you pick each?

#### Interview-ready answer

Use classes for identity, shared mutation, resource ownership, and large graphs. Use small immutable structs when copy semantics and inline storage fit the workload. Record is a modifier on a class or struct that adds value-oriented members, not a third memory category. Evaluate default validity, copying, boxing, equality, and framework mapping.

#### Brief explanation

Measure allocation stacks, survival/live-set size, dispatch/inlining, locality, and contention on representative workloads. Optimize algorithms and layout before broad object-model changes. Structs can improve inline storage but introduce copying/boxing; pools can retain memory and require reliable reset. Compare end-to-end throughput and tail latency, not only a microbenchmark.

**Sources:** [Boxing and unboxing](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/types/boxing-and-unboxing)

#### Follow-up questions and answers

##### 🟣 How does the choice affect the object model?

Class assignment copies references; struct assignment copies values. Record classes retain reference storage with synthesized equality, while record structs retain value-copy semantics. Mutable structs can lose updates through property/indexer copies, and records can be only shallowly immutable.

#### Edge cases

Value types are not universally stack-allocated; they can be inline in heap objects/arrays or boxed. No fixed size threshold is a language law.

#### Trade-offs

Keep a clear API around an optimized kernel and add regression benchmarks to justify specialized complexity.

---

### 🔵 19.2 **(S)** What is boxing? How does it affect OOP design?

#### Interview-ready answer

Boxing copies a value type into a managed object when converted to object or a suitable interface. It adds allocation, copying, indirection, and GC pressure; mutations can affect a boxed copy rather than original storage. Generic APIs can avoid many boxes, but interface/object conversions still need analysis.

#### Brief explanation

Boxing creates an object containing a copy of a value; unboxing requires the actual boxed value type, not merely a numerically convertible type. A constrained generic call can avoid interface boxing in suitable cases. Inspect conversions, logging, enumeration, and object-shaped APIs before concluding structs eliminate allocations.

**Sources:** [Boxing and unboxing](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/types/boxing-and-unboxing)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Collections.Generic;

public readonly record struct Sample(int Count);
public static class BoxingExample
{
    public static void Run()
    {
        Sample sample = new(10);
        object boxed = sample;
        sample = new Sample(20);
        Console.WriteLine(((Sample)boxed).Count); // 10
        var values = new List<Sample> { sample };
        Console.WriteLine(values[0].Count); // 20
    }
}
```

##### How this code relates to the answer

The object conversion boxes a copy, so replacing the original value does not update the box. `List<Sample>` stores typed values without boxing each insertion, but its storage still allocates and later interface/object conversions may box. This is a semantic example, not a zero-allocation or always-faster claim.

#### Edge cases

Unboxing a boxed int as long fails; nullable boxing has special null/underlying-value behavior.

#### Trade-offs

Use typed/generic APIs in measured hot paths while keeping domain semantics clear; do not optimize away useful contracts blindly.

---

### 🔵 19.3 **(S)** How do virtual and interface dispatch affect performance?

#### Interview-ready answer

Dispatch can add indirection and inhibit inlining, but modern JITs may devirtualize and inline when type information/profile evidence permits. Allocation, memory locality, and I/O often dominate. Do not flatten a good object model based only on seeing a virtual keyword.

#### Brief explanation

Measure allocation stacks, survival/live-set size, dispatch/inlining, locality, and contention on representative workloads. Optimize algorithms and layout before broad object-model changes. Structs can improve inline storage but introduce copying/boxing; pools can retain memory and require reliable reset. Compare end-to-end throughput and tail latency, not only a microbenchmark.

**Sources:** [Boxing and unboxing](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/types/boxing-and-unboxing)

#### Follow-up questions and answers

##### 🟣 When would you measure before changing the object model?

Whenever the change is justified by speed rather than correctness. Require representative profiles, percentage of total cost, generated-code evidence if needed, and end-to-end results. Test both steady-state and cold-start behavior on the deployed runtime.

#### Edge cases

Value types are not universally stack-allocated; they can be inline in heap objects/arrays or boxed. No fixed size threshold is a language law.

#### Trade-offs

Keep a clear API around an optimized kernel and add regression benchmarks to justify specialized complexity.

---

### 🔵 19.4 **(S)** A calculation creates millions of small class instances and causes heavy GC. What are your options?

#### Interview-ready answer

Profile allocation stacks and object survival first. Consider batching, streaming, fewer intermediate objects, compact value storage, data-oriented arrays, or pooling genuinely expensive reusable resources. Preserve identity and ownership semantics; replacing classes with structs can introduce copying or boxing instead of solving the bottleneck.

#### Brief explanation

Measure allocation stacks, survival/live-set size, dispatch/inlining, locality, and contention on representative workloads. Optimize algorithms and layout before broad object-model changes. Structs can improve inline storage but introduce copying/boxing; pools can retain memory and require reliable reset. Compare end-to-end throughput and tail latency, not only a microbenchmark.

**Sources:** [Boxing and unboxing](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/types/boxing-and-unboxing)

#### Follow-up questions and answers

##### 🟣 When would structs or pooling help?

Struct arrays help when values are compact, independent, and processed in bulk without interface boxing. Pooling helps expensive reusable buffers/objects with cheap reliable reset. Pooling tiny short-lived objects can retain memory and add contention/reset bugs.

##### 🟣 What trade-offs would you evaluate?

Allocated bytes, live-set size, copy cost, locality, promotion, tail latency, contention, reset correctness, and API complexity. Compare realistic concurrency and failure paths, not only a single-threaded microbenchmark.

#### Edge cases

Value types are not universally stack-allocated; they can be inline in heap objects/arrays or boxed. No fixed size threshold is a language law.

#### Trade-offs

Keep a clear API around an optimized kernel and add regression benchmarks to justify specialized complexity.

---

### 🔵 19.5 **(S)** Profiling shows virtual dispatch inside a hot loop. What evidence would you require before changing the design?

#### Interview-ready answer

Confirm that dispatch is a material fraction of end-to-end cost, not merely present in a stack. Inspect type stability, inlining/devirtualization, branch behavior, allocation, and cache misses. Benchmark a targeted alternative and retain contract tests; a fivefold microkernel gain may have negligible request impact.

#### Brief explanation

Measure allocation stacks, survival/live-set size, dispatch/inlining, locality, and contention on representative workloads. Optimize algorithms and layout before broad object-model changes. Structs can improve inline storage but introduce copying/boxing; pools can retain memory and require reliable reset. Compare end-to-end throughput and tail latency, not only a microbenchmark.

**Sources:** [Boxing and unboxing](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/types/boxing-and-unboxing)

#### Edge cases

Value types are not universally stack-allocated; they can be inline in heap objects/arrays or boxed. No fixed size threshold is a language law.

#### Trade-offs

Keep a clear API around an optimized kernel and add regression benchmarks to justify specialized complexity.

---

### 🔵 19.6 **(L)** How do you balance readability against performance in an object model?

#### Interview-ready answer

Start with the clearest design meeting known constraints, profile real workloads, and optimize a small measured kernel. Prefer algorithm/layout improvements before invasive abstraction removal. Document the reason, preserve behavior tests, and add allocation/latency regression evidence so complexity remains justified.

#### Brief explanation

Evaluate one real workflow, one failure path, and one likely change. Ask which invariant, variation, ownership, or compatibility boundary each type protects. Use change history, dependency graphs, test setup, and operational evidence. Metrics are prompts for investigation, not proof that a design must be split or generalized.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Edge cases

A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

#### Trade-offs

Prefer the simplest design meeting constraints, with reversible seams and measured optimized kernels.

---

### Quick Revision

#### 30-second answer

Choose classes for identity/lifecycle and compact immutable structs for suitable copy/layout workloads. Records modify equality behavior, not the memory category. Boxing copies into an object; dispatch may be optimized by the JIT. Profile allocation, survival, locality, and end-to-end latency before changing the object model or adding pools.

#### Common interview traps

- Value types are not universally stack-allocated; they can be inline in heap objects/arrays or boxed. No fixed size threshold is a language law.
- Unboxing a boxed int as long fails; nullable boxing has special null/underlying-value behavior.
- A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

---

## 20. Resource & Memory Failure Modes

### 🔵 20.1 **(S)** What are common causes of object retention in OOP code?

#### Interview-ready answer

Long-lived roots can retain obsolete object graphs through events, caches, static collections, timers, tasks, closures, and DI scopes. Managed retention is a reachability problem, not necessarily a failure to call Dispose. Native resource leaks and allocation churn are separate issues that can coexist.

#### Brief explanation

Distinguish allocation churn, managed retention, native leaks, and process working set. A growing post-GC live set with stable workload suggests retention; high allocation with a stable live set suggests churn. Compare dumps, identify growing types, and trace roots. Restrict dump access because memory can contain credentials and customer data.

**Sources:** [Dump and GC-root diagnostics](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-dump)

#### Follow-up questions and answers

##### 🟣 Event handlers, caches, static collections, closures

Events retain delegate targets; caches/statics retain values until removal; closures retain captured variables and referenced graphs. Bound caches, own subscriptions, avoid capturing request graphs in long-lived callbacks, and inspect root paths rather than guessing from type size alone.

#### Edge cases

A dump is a point-in-time snapshot; repeated comparable observations and lifecycle evidence are needed to establish a leak.

#### Trade-offs

Counters are cheap screening; dumps/profilers provide root evidence with collection overhead and sensitive-data handling costs.

---

### 🔵 20.2 **(S)** How would you find the GC root path for a retained object?

#### Interview-ready answer

Capture comparable dumps, identify growing types/instances, and use SOS gcroot or a memory profiler to trace references back to stacks, statics, handles, events, or runtime roots. Compare post-GC live sets to distinguish retention from churn. Dumps can contain sensitive data, so handle them with restricted access.

#### Brief explanation

Distinguish allocation churn, managed retention, native leaks, and process working set. A growing post-GC live set with stable workload suggests retention; high allocation with a stable live set suggests churn. Compare dumps, identify growing types, and trace roots. Restrict dump access because memory can contain credentials and customer data.

**Sources:** [Dump and GC-root diagnostics](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-dump)

#### Edge cases

A dump is a point-in-time snapshot; repeated comparable observations and lifecycle evidence are needed to establish a leak.

#### Trade-offs

Counters are cheap screening; dumps/profilers provide root evidence with collection overhead and sensitive-data handling costs.

---

### 🔵 20.3 **(S)** A short-lived subscriber stays attached to a long-lived publisher. How would you identify and fix it?

#### Interview-ready answer

Inspect the publisher's invocation list and subscriber root paths, then align subscription ownership with the subscriber's scope. Store the handler/token and unsubscribe in deterministic cleanup. Test repeated create/dispose cycles and define whether already-running callbacks can finish after unsubscription.

#### Brief explanation

The reference path is often a long-lived root to publisher to delegate to subscriber to its dependencies. Disposing a subscriber only helps if cleanup removes the handler/token. Store the delegate or named handler, align ownership with a scope, and define in-flight callback behavior. Weak subscriptions avoid strong retention but can lose delivery and still need dead-entry cleanup.

**Sources:** [Dump and GC-root diagnostics](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-dump)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Threading;

public sealed class Publisher
{
    public event EventHandler? Changed;
    public void Notify() => Changed?.Invoke(this, EventArgs.Empty);
}
public sealed class Subscriber : IDisposable
{
    private Publisher? _publisher;
    public int Notifications { get; private set; }
    public Subscriber(Publisher publisher)
    {
        _publisher = publisher ?? throw new ArgumentNullException(nameof(publisher));
        publisher.Changed += Handle;
    }
    private void Handle(object? sender, EventArgs args) => Notifications++;
    public void Dispose()
    {
        Publisher? publisher = Interlocked.Exchange(ref _publisher, null);
        if (publisher is not null) publisher.Changed -= Handle;
    }
}
```

##### How this code relates to the answer

The subscriber retains the publisher needed for unsubscription, and Dispose removes the same named handler. Interlocked.Exchange makes repeated disposal remove it at most once. After disposal, later non-racing Notify calls do not increment Notifications. This example assumes serialized notification/handler use; an already-captured callback may still run during disposal, and Notifications is not a concurrent counter.

#### Edge cases

A collectible cycle without a live root is not itself a managed leak; a long-lived publisher is the important retention source.

#### Trade-offs

Deterministic tokens give clear ownership; weak events fit optional UI observation, not mandatory business effects.

---

### 🔵 20.4 **(S)** What is a finalizer? When is it a problem?

#### Interview-ready answer

A finalizer is nondeterministic fallback cleanup for eligible unreachable finalizable objects. It delays reclamation, can retain graphs longer, and runs under constrained conditions. It is problematic when used for managed-only cleanup, blocking work, ordering-sensitive effects, or shutdown guarantees. Prefer SafeHandle and deterministic ownership.

#### Brief explanation

Cleanup and managed memory reclamation are separate. Dispose releases owned resources and should be idempotent; GC later reclaims unreachable managed storage. Use try/finally/using and await using for asynchronous cleanup. A sealed managed-resource owner does not need a finalizer; SafeHandle is preferred for native handles.

**Sources:** [Dispose implementation and ownership](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/implementing-dispose)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.IO;
using System.Threading;

public sealed class OwnedFile : IDisposable
{
    private FileStream? _stream;
    public OwnedFile(string path) => _stream = File.OpenRead(path);
    public int ReadByte()
    {
        FileStream stream = _stream ?? throw new ObjectDisposedException(nameof(OwnedFile));
        return stream.ReadByte();
    }
    public void Dispose() => Interlocked.Exchange(ref _stream, null)?.Dispose();
}
```

##### How this code relates to the answer

OwnedFile creates and owns its stream, disposes it once, and rejects use after disposal. FileStream manages its native handle through runtime-supported ownership, so this wrapper does not need a custom finalizer. The exchange supports idempotent cleanup, not concurrent ReadByte/Dispose safety; callers must serialize those operations. Using an OwnedFile closes the resource on normal/exceptional scope exit but does not immediately reclaim managed memory.

#### Edge cases

Do not dispose borrowed injected services; finalization is nondeterministic and not guaranteed as an application shutdown protocol.

#### Trade-offs

Use the simplest correct ownership pattern; full inheritable Dispose(bool) is justified by extension/native-resource needs, not every class.

---

### 🔵 20.5 **(S)** What happens if a finalizer blocks?

#### Interview-ready answer

It can stall finalization progress, retain pending finalizable objects/resources, and worsen memory/resource pressure. Inspect the finalizer thread and ready-for-finalization queue in a dump. Do not perform network I/O, wait on application locks, or depend on other objects' finalization order.

#### Brief explanation

Distinguish allocation churn, managed retention, native leaks, and process working set. A growing post-GC live set with stable workload suggests retention; high allocation with a stable live set suggests churn. Compare dumps, identify growing types, and trace roots. Restrict dump access because memory can contain credentials and customer data.

**Sources:** [Dump and GC-root diagnostics](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-dump)

#### Edge cases

A dump is a point-in-time snapshot; repeated comparable observations and lifecycle evidence are needed to establish a leak.

#### Trade-offs

Counters are cheap screening; dumps/profilers provide root evidence with collection overhead and sensitive-data handling costs.

---

### 🔵 20.6 **(S)** How do you avoid resource leaks in an object graph with shared dependencies?

#### Interview-ready answer

Give each resource one explicit owner and make other references borrowers. Align DI scopes, await in-flight work before disposal, and use leaveOpen/ownership flags only when clearly documented. Shared references do not justify every consumer disposing the same resource; nor does GC reachability define the intended cleanup boundary.

#### Brief explanation

Specify borrowed, owned, transferred, and retained references. The owner must wait for relevant asynchronous work before disposal, while borrowers must not end the shared resource's lifetime. Subscription tokens, leases, and operation-specific streams can be owned by a consumer even when the underlying provider is borrowed. Make this visible in documentation and scope structure.

**Sources:** [Dispose implementation and ownership](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/implementing-dispose)

#### Code example

Contract/coordinator excerpt. Requires Microsoft.Extensions.DependencyInjection and a registered scoped IScopedImport implementation; the host owns the container.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
using Microsoft.Extensions.DependencyInjection;

public interface IScopedImport
{
    Task RunAsync(CancellationToken cancellationToken);
}
public sealed class ImportCoordinator
{
    private readonly IServiceScopeFactory _scopes;
    public ImportCoordinator(IServiceScopeFactory scopes) =>
        _scopes = scopes ?? throw new ArgumentNullException(nameof(scopes));
    public async Task RunOnceAsync(CancellationToken cancellationToken)
    {
        await using var scope = _scopes.CreateAsyncScope();
        var import = scope.ServiceProvider.GetRequiredService<IScopedImport>();
        await import.RunAsync(cancellationToken);
    }
}
```

##### How this code relates to the answer

The long-lived coordinator stores only the scope factory, not a scoped worker. Each operation creates an owned async scope and awaits the worker before scope disposal, preventing ordinary scope escape. The container owns the resolved worker; the coordinator does not dispose it separately. Concurrent calls create separate scopes, while shutdown must still await/cancel outstanding operations.

#### Edge cases

Passing a disposable does not transfer ownership; a shared reference is not permission for multiple independent disposers.

#### Trade-offs

One explicit owner is simplest; reference-counted leases can support sharing but add synchronization and failure complexity.

---

### Quick Revision

#### 30-second answer

Distinguish churn, managed retention, native leaks, and process working set. Trace retained objects to real GC roots such as events, caches, statics, tasks, and closures. Own subscriptions/resources explicitly. Finalizers are nondeterministic and must not block; shared references require one cleanup owner rather than independent disposal by every consumer.

#### Common interview traps

- A dump is a point-in-time snapshot; repeated comparable observations and lifecycle evidence are needed to establish a leak.
- A collectible cycle without a live root is not itself a managed leak; a long-lived publisher is the important retention source.
- Do not dispose borrowed injected services; finalization is nondeterministic and not guaranteed as an application shutdown protocol.
- Passing a disposable does not transfer ownership; a shared reference is not permission for multiple independent disposers.

---

## 21. Thread-Safe Object Design

### 🔵 21.1 **(S)** What is a thread-safe object?

#### Interview-ready answer

It preserves its documented invariants when used concurrently in the supported ways. Thread safety is not a single blanket guarantee: independent method calls may be safe while a check-then-update sequence is not atomic. Define the supported operations, observation consistency, and disposal/callback rules.

#### Brief explanation

Protect the entire invariant, not individual field operations. A concurrent collection or Interlocked counter cannot automatically make a multi-step read/check/write protocol atomic. Use a private lock, single owner, or immutable snapshots with coordinated writers. Avoid I/O/callbacks while holding locks and define reentrancy/disposal semantics.

**Sources:** [Locking and compound invariants](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/lock) · [Managed threading contracts](https://learn.microsoft.com/en-us/dotnet/standard/threading/managed-threading-best-practices)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;

public sealed class InventoryCounter
{
    private readonly object _gate = new();
    private int _available;
    public InventoryCounter(int available)
    {
        if (available < 0) throw new ArgumentOutOfRangeException(nameof(available));
        _available = available;
    }
    public bool TryReserve(int quantity)
    {
        if (quantity <= 0) throw new ArgumentOutOfRangeException(nameof(quantity));
        lock (_gate)
        {
            if (_available < quantity) return false;
            _available -= quantity;
            return true;
        }
    }
    public int Available { get { lock (_gate) return _available; } }
}
```

##### How this code relates to the answer

The entire check-and-decrement transition is under one private lock, and the getter follows the same protocol. With availability 10, two concurrent reservations of 7 cannot both succeed. This protects one in-process instance, not inventory across service replicas; distributed persistence still needs its own concurrency protocol. The lock contains no I/O/callbacks. A dedicated System.Threading.Lock is an option on .NET 9/C# 13+, but object locking keeps this example portable.

#### Follow-up questions and answers

##### 🟣 What contract must it publish?

State whether instances may be shared, which operations are atomic, whether enumeration is a snapshot, and whether callers must synchronize compound sequences. Include reentrancy, callbacks, async behavior, and concurrent disposal. Avoid saying thread-safe when only one field uses Interlocked.

#### Edge cases

Request state should not be shared in a singleton even if a lock makes access race-free; scope is part of correctness.

#### Trade-offs

Locks are simple for short transitions; snapshots favor reads; partitioning reduces independent contention but complicates cross-key consistency.

---

### 🔵 21.2 **(S)** Difference between thread-safe, thread-compatible, and not-thread-safe?

#### Interview-ready answer

Thread-safe means supported concurrent operations preserve the contract. Thread-compatible commonly means sequential use can move between threads if callers serialize access; the term is not a universal formal standard. Not-thread-safe means concurrent use is unsupported. Thread affinity is another separate restriction, common in UI objects.

#### Brief explanation

Protect the entire invariant, not individual field operations. A concurrent collection or Interlocked counter cannot automatically make a multi-step read/check/write protocol atomic. Use a private lock, single owner, or immutable snapshots with coordinated writers. Avoid I/O/callbacks while holding locks and define reentrancy/disposal semantics.

**Sources:** [Locking and compound invariants](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/lock) · [Managed threading contracts](https://learn.microsoft.com/en-us/dotnet/standard/threading/managed-threading-best-practices)

#### Practical example

The explained code under question 21.1 in this section provides the relevant mechanism: The entire check-and-decrement transition is under one private lock, and the getter follows the same protocol. With availability 10, two concurrent reservations of 7 cannot both succeed. This protects one in-process instance, not inventory across service replicas; distributed persistence still needs its own concurrency protocol. The lock contains no I/O/callbacks. A dedicated System.Threading.Lock is an option on .NET 9/C# 13+, but object locking keeps this example portable.

#### Follow-up questions and answers

##### 🟣 How would you document each?

Describe concrete allowed usage: concurrent reads/writes, externally serialized access, or single-thread affinity. Specify atomicity and lifecycle exceptions rather than relying only on labels. Give an example showing whether one instance can be shared across requests.

#### Edge cases

Request state should not be shared in a singleton even if a lock makes access race-free; scope is part of correctness.

#### Trade-offs

Locks are simple for short transitions; snapshots favor reads; partitioning reduces independent contention but complicates cross-key consistency.

---

### 🔵 21.3 **(S)** What is safe publication?

#### Interview-ready answer

Safe publication makes a fully initialized object's state visible to other threads through an appropriate synchronization boundary. Avoid escaping this during construction. Use locks, static initialization, or release/acquire publication such as Volatile.Write/Read for immutable snapshots, with all relevant accesses following the protocol.

#### Brief explanation

Construct a complete immutable snapshot, then publish it through release/acquire or locking so readers observe initialized state. Readers capture one reference and use that version consistently. Writers need serialization/CAS when updates depend on previous state; otherwise two writers can lose changes. Safe publication does not protect later mutable members.

**Sources:** [Locking and compound invariants](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/lock) · [Managed threading contracts](https://learn.microsoft.com/en-us/dotnet/standard/threading/managed-threading-best-practices)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Threading;

public sealed record Limits(int MaximumBatchSize, int MaximumRetries);
public sealed class LimitsProvider
{
    private Limits _current = new(100, 3);
    public Limits Current => Volatile.Read(ref _current);
    public void Replace(Limits next)
    {
        ArgumentNullException.ThrowIfNull(next);
        if (next.MaximumBatchSize <= 0 || next.MaximumRetries < 0)
            throw new ArgumentException("Invalid limits", nameof(next));
        Volatile.Write(ref _current, next);
    }
}
```

##### How this code relates to the answer

Replace validates a complete immutable value before release publication; Current uses acquire reading. A consumer should capture Current once to use one consistent version. This supports last-writer-wins replacement, not a read-modify-write update protocol; dependent updates require locking/CAS to avoid lost changes. The record contains only immutable scalar values, so nested mutable aliases do not undermine the snapshot.

#### Follow-up questions and answers

##### 🟣 What does the memory model require?

Establish ordering/visibility between initialization writes and reader access. Atomic reference assignment alone is not the complete reasoning for an arbitrary racy protocol. Publication does not make later mutation safe; use separate synchronization or publish new immutable snapshots.

#### Edge cases

Atomic reference replacement is not a universal proof for an arbitrary unsynchronized protocol; nested state must be immutable or synchronized.

#### Trade-offs

Snapshots avoid reader locks but allocate and allow older complete versions; locks can provide immediate coordinated observations.

---

### 🔵 21.4 **(S)** A singleton with mutable state returns inconsistent results under load. How would you make it safe?

#### Interview-ready answer

First determine whether the state should be shared at all; request/tenant state usually belongs in a narrower scope. For genuinely shared state, protect the entire invariant with a lock, publish immutable snapshots, or partition ownership. Reproduce with controlled concurrency and inspect lost updates and mixed-version reads.

#### Brief explanation

Protect the entire invariant, not individual field operations. A concurrent collection or Interlocked counter cannot automatically make a multi-step read/check/write protocol atomic. Use a private lock, single owner, or immutable snapshots with coordinated writers. Avoid I/O/callbacks while holding locks and define reentrancy/disposal semantics.

**Sources:** [Locking and compound invariants](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/lock) · [Managed threading contracts](https://learn.microsoft.com/en-us/dotnet/standard/threading/managed-threading-best-practices)

#### Practical example

The explained code under question 21.1 in this section provides the relevant mechanism: The entire check-and-decrement transition is under one private lock, and the getter follows the same protocol. With availability 10, two concurrent reservations of 7 cannot both succeed. This protects one in-process instance, not inventory across service replicas; distributed persistence still needs its own concurrency protocol. The lock contains no I/O/callbacks. A dedicated System.Threading.Lock is an option on .NET 9/C# 13+, but object locking keeps this example portable.

#### Follow-up questions and answers

##### 🟣 Immutability? Locking? Partitioning?

Immutability suits read-mostly snapshots; locks suit short multi-field updates; partitioning suits independent keys/tenants. A concurrent collection only protects its own operations. Choose from consistency needs and workload shape, not from the desire to remove every lock.

##### 🟣 What are the trade-offs?

Locks serialize writers and can contend; snapshots allocate and require atomic publication/update coordination; partitions complicate cross-key operations and skew handling. Measure tail latency, throughput, live memory, and correctness under cancellation/shutdown.

#### Edge cases

Request state should not be shared in a singleton even if a lock makes access race-free; scope is part of correctness.

#### Trade-offs

Locks are simple for short transitions; snapshots favor reads; partitioning reduces independent contention but complicates cross-key consistency.

---

### 🔵 21.5 **(S)** Many requests contend on one shared mutable object. How would you reduce contention?

#### Interview-ready answer

Shorten critical sections, remove I/O/callbacks from locks, batch updates, use immutable read snapshots, partition by independent key, or redesign to avoid shared mutation. Profile wait time and key skew first. Replacing a lock with atomics is valid only when the whole invariant can be expressed atomically.

#### Brief explanation

Protect the entire invariant, not individual field operations. A concurrent collection or Interlocked counter cannot automatically make a multi-step read/check/write protocol atomic. Use a private lock, single owner, or immutable snapshots with coordinated writers. Avoid I/O/callbacks while holding locks and define reentrancy/disposal semantics.

**Sources:** [Locking and compound invariants](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/lock) · [Managed threading contracts](https://learn.microsoft.com/en-us/dotnet/standard/threading/managed-threading-best-practices)

#### Practical example

The explained code under question 21.1 in this section provides the relevant mechanism: The entire check-and-decrement transition is under one private lock, and the getter follows the same protocol. With availability 10, two concurrent reservations of 7 cannot both succeed. This protects one in-process instance, not inventory across service replicas; distributed persistence still needs its own concurrency protocol. The lock contains no I/O/callbacks. A dedicated System.Threading.Lock is an option on .NET 9/C# 13+, but object locking keeps this example portable.

#### Edge cases

Request state should not be shared in a singleton even if a lock makes access race-free; scope is part of correctness.

#### Trade-offs

Locks are simple for short transitions; snapshots favor reads; partitioning reduces independent contention but complicates cross-key consistency.

---

### 🔵 21.6 **(S)** What is the difference between a lock and an immutable snapshot?

#### Interview-ready answer

A lock coordinates access to mutable state and can protect a multi-field transition. An immutable snapshot gives readers a stable version without locking after safe publication. Writers still need coordination to avoid lost updates, and readers may observe an older complete version rather than the latest state.

#### Brief explanation

Construct a complete immutable snapshot, then publish it through release/acquire or locking so readers observe initialized state. Readers capture one reference and use that version consistently. Writers need serialization/CAS when updates depend on previous state; otherwise two writers can lose changes. Safe publication does not protect later mutable members.

**Sources:** [Locking and compound invariants](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/lock) · [Managed threading contracts](https://learn.microsoft.com/en-us/dotnet/standard/threading/managed-threading-best-practices)

#### Practical example

The explained code under question 21.3 in this section provides the relevant mechanism: Replace validates a complete immutable value before release publication; Current uses acquire reading. A consumer should capture Current once to use one consistent version. This supports last-writer-wins replacement, not a read-modify-write update protocol; dependent updates require locking/CAS to avoid lost changes. The record contains only immutable scalar values, so nested mutable aliases do not undermine the snapshot.

#### Follow-up questions and answers

##### 🟣 When would you pick each?

Use a lock for short updates requiring immediate consistent reads. Use snapshots for read-heavy configuration or routing tables where versioned observation is acceptable. Use partitioned owners when independent updates dominate and a global snapshot is too costly.

#### Edge cases

Atomic reference replacement is not a universal proof for an arbitrary unsynchronized protocol; nested state must be immutable or synchronized.

#### Trade-offs

Snapshots avoid reader locks but allocate and allow older complete versions; locks can provide immediate coordinated observations.

---

### 🔵 21.7 **(L)** How would you document thread-safety on a public type?

#### Interview-ready answer

Document instance/static sharing, atomic operations, enumeration semantics, callback threading, reentrancy, cancellation, and disposal races. State whether returned objects are snapshots or live aliases. Include a usage example and stress/contract tests; internal locking alone is not enough to define consumer expectations.

#### Brief explanation

Protect the entire invariant, not individual field operations. A concurrent collection or Interlocked counter cannot automatically make a multi-step read/check/write protocol atomic. Use a private lock, single owner, or immutable snapshots with coordinated writers. Avoid I/O/callbacks while holding locks and define reentrancy/disposal semantics.

**Sources:** [Locking and compound invariants](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/lock) · [Managed threading contracts](https://learn.microsoft.com/en-us/dotnet/standard/threading/managed-threading-best-practices)

#### Practical example

The explained code under question 21.1 in this section provides the relevant mechanism: The entire check-and-decrement transition is under one private lock, and the getter follows the same protocol. With availability 10, two concurrent reservations of 7 cannot both succeed. This protects one in-process instance, not inventory across service replicas; distributed persistence still needs its own concurrency protocol. The lock contains no I/O/callbacks. A dedicated System.Threading.Lock is an option on .NET 9/C# 13+, but object locking keeps this example portable.

#### Edge cases

Request state should not be shared in a singleton even if a lock makes access race-free; scope is part of correctness.

#### Trade-offs

Locks are simple for short transitions; snapshots favor reads; partitioning reduces independent contention but complicates cross-key consistency.

---

### Quick Revision

#### 30-second answer

Thread safety is a documented contract for supported operations. Protect whole invariants, not individual fields. Publish complete immutable snapshots safely and coordinate dependent writers. Remove request state from singletons; use short locks, snapshots, partitioning, or ownership redesign based on consistency and workload. Measure contention and test disposal/reentrancy boundaries.

#### Common interview traps

- Request state should not be shared in a singleton even if a lock makes access race-free; scope is part of correctness.
- Atomic reference replacement is not a universal proof for an arbitrary unsynchronized protocol; nested state must be immutable or synchronized.

---

## 22. Refactoring OOP Code

### 🔵 22.1 **(S)** How would you refactor an `Order` class that validates, calculates, persists, charges, and emails?

#### Interview-ready answer

Separate domain invariants/calculation from application orchestration and infrastructure effects. Keep Order responsible for its valid transitions; use a handler to coordinate persistence, gateway calls, and notifications. Preserve transaction and idempotency semantics while extracting seams. A simple move into five services does not automatically make the workflow correct.

#### Brief explanation

Capture observable behavior before moving code, including failures, effect ordering, ownership, and concurrency. Introduce one seam behind the existing API, migrate a vertical slice, and compare results/telemetry. Keep adapters while consumers move. Separate intentional bug fixes from structural refactoring so regressions can be attributed and rolled back.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;

public interface IDiscountPolicy
{
    decimal Calculate(decimal subtotal);
}
public sealed class PercentageDiscount : IDiscountPolicy
{
    private readonly decimal _rate;
    public PercentageDiscount(decimal rate)
    {
        if (rate < 0 || rate > 1) throw new ArgumentOutOfRangeException(nameof(rate));
        _rate = rate;
    }
    public decimal Calculate(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        return subtotal * _rate;
    }
}
public sealed class PricingService
{
    private readonly IDiscountPolicy _discount;
    public PricingService(IDiscountPolicy discount) =>
        _discount = discount ?? throw new ArgumentNullException(nameof(discount));
    public decimal Net(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        decimal discount = _discount.Calculate(subtotal);
        if (discount < 0 || discount > subtotal)
            throw new InvalidOperationException("Policy violated discount contract");
        return subtotal - discount;
    }
}
```

##### How this code relates to the answer

PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Follow-up questions and answers

##### 🟣 What are the new responsibilities?

Order owns local rules/state; pricing policy owns variable calculation; repository owns aggregate persistence; gateway owns provider translation; notification adapter owns delivery; application handler owns sequencing and recovery. Persist an outbox for durable notifications when required.

##### 🟣 How do you preserve behavior during the refactor?

Characterize results, failures, effect order, retries, and transaction boundaries. Extract one responsibility without changing behavior, keep adapters, and migrate a vertical slice. Add failure-injection tests for partial completion so refactoring does not accidentally duplicate charges or lose notifications.

#### Edge cases

Characterization tests can preserve defects; label known bugs and change them deliberately with new expectations.

#### Trade-offs

Incremental migration reduces risk and preserves delivery; temporary adapters add complexity that needs an owner/removal plan.

---

### 🔵 22.2 **(S)** How would you replace a conditional with polymorphism?

#### Interview-ready answer

Identify a real behavioral variation, define a shared contract, move each branch into an implementation, and select at the boundary. Keep common validation outside or explicitly shared. Preserve unknown-case behavior and avoid silently choosing a default implementation for unsupported input.

#### Brief explanation

Separate policy execution from selection. A workflow calls a gateway/policy without knowing provider types; a validated registry or composition root chooses the implementation. Preserve common input validation and consistent outcomes. This is especially useful when additions are frequent and independently owned; a small stable switch may remain the best selection mechanism.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Practical example

The explained code under question 22.1 in this section provides the relevant mechanism: PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Follow-up questions and answers

##### 🟣 When would that be wrong?

When the cases are few, stable, and data-oriented, or when a central exhaustive operation is clearer. A class per enum value can add navigation without independent behavior. Keep a switch when it is the simplest correct expression of a closed set.

#### Edge cases

Unknown keys must produce an explicit unsupported outcome, not silently select a provider. Remote retries need idempotency.

#### Trade-offs

Strategies isolate variation but add registrations/navigation; extract them when real change pressure justifies it.

---

### 🔵 22.3 **(S)** How would you replace inheritance with delegation?

#### Interview-ready answer

Extract the reused behavior into a cohesive collaborator, inject it into the existing type, and delegate while keeping the public API. Characterize protected-hook behavior before removing it. Migrate consumers/subclasses gradually and make ownership of the new collaborator explicit.

#### Brief explanation

Capture observable behavior before moving code, including failures, effect ordering, ownership, and concurrency. Introduce one seam behind the existing API, migrate a vertical slice, and compare results/telemetry. Keep adapters while consumers move. Separate intentional bug fixes from structural refactoring so regressions can be attributed and rolled back.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Practical example

The explained code under question 22.1 in this section provides the relevant mechanism: PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Edge cases

Characterization tests can preserve defects; label known bugs and change them deliberately with new expectations.

#### Trade-offs

Incremental migration reduces risk and preserves delivery; temporary adapters add complexity that needs an owner/removal plan.

---

### 🔵 22.4 **(S)** How would you encapsulate a collection that's currently exposed?

#### Interview-ready answer

Add intent-revealing mutation methods, return a wrapper/snapshot, and make element mutation safe. Find callers that mutate or replace the collection and migrate them before restricting the API. Preserve live-view versus snapshot semantics deliberately and treat public type changes as compatibility changes.

#### Brief explanation

A safe collection surface must address container mutation, element mutation, and input aliases. AsReadOnly prevents direct list mutation through the wrapper but reflects later owner updates. A snapshot isolates membership at a point in time, yet mutable elements can still be shared. Decide the exact observation contract and copy deeply enough or use immutable elements.

**Sources:** [Record equality and shallow copying](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.Linq;

public sealed class OrderLine
{
    public string Sku { get; }
    public int Quantity { get; }
    public decimal UnitPrice { get; }
    public OrderLine(string sku, int quantity, decimal unitPrice)
    {
        if (string.IsNullOrWhiteSpace(sku)) throw new ArgumentException("SKU required", nameof(sku));
        if (quantity <= 0) throw new ArgumentOutOfRangeException(nameof(quantity));
        if (unitPrice < 0) throw new ArgumentOutOfRangeException(nameof(unitPrice));
        (Sku, Quantity, UnitPrice) = (sku, quantity, unitPrice);
    }
}
public sealed class Order
{
    private readonly List<OrderLine> _lines = new();
    private readonly ReadOnlyCollection<OrderLine> _view;
    public Guid Id { get; }
    public bool IsConfirmed { get; private set; }
    public IReadOnlyList<OrderLine> Lines => _view;
    public decimal Total => _lines.Sum(x => x.UnitPrice * x.Quantity);
    public Order(Guid id)
    {
        if (id == Guid.Empty) throw new ArgumentException("ID required", nameof(id));
        Id = id;
        _view = _lines.AsReadOnly();
    }
    public void AddLine(OrderLine line)
    {
        ArgumentNullException.ThrowIfNull(line);
        if (IsConfirmed) throw new InvalidOperationException("Order already confirmed");
        _lines.Add(line);
    }
    public void Confirm()
    {
        if (IsConfirmed) throw new InvalidOperationException("Order already confirmed");
        if (_lines.Count == 0) throw new InvalidOperationException("At least one line required");
        IsConfirmed = true;
    }
}
```

##### How this code relates to the answer

OrderLine validates before assignment and exposes immutable values. Order owns membership and exposes a wrapper rather than the List itself. AddLine rejects mutation after confirmation; Confirm validates the cross-field state before committing. A line with quantity 2 and unit price 125 contributes 250 to Total. The view is live, not a snapshot, and the type assumes externally serialized use; persistence concurrency and multi-currency rules are outside this example.

#### Edge cases

Returning a List as IReadOnlyList still allows a cast back to List; read-only is not deeply immutable.

#### Trade-offs

Live views avoid repeated copying; immutable snapshots simplify sharing at allocation/copy cost.

---

### 🔵 22.5 **(S)** What are characterization tests? Why are they useful in refactoring?

#### Interview-ready answer

They record current observable behavior when specifications are incomplete. They provide a safety net while moving code, including unusual error and ordering behavior. They can capture bugs too, so label known defects and separate behavior-preserving refactoring from intentional corrections.

#### Brief explanation

Capture observable behavior before moving code, including failures, effect ordering, ownership, and concurrency. Introduce one seam behind the existing API, migrate a vertical slice, and compare results/telemetry. Keep adapters while consumers move. Separate intentional bug fixes from structural refactoring so regressions can be attributed and rolled back.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Practical example

The explained code under question 22.1 in this section provides the relevant mechanism: PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Edge cases

Characterization tests can preserve defects; label known bugs and change them deliberately with new expectations.

#### Trade-offs

Incremental migration reduces risk and preserves delivery; temporary adapters add complexity that needs an owner/removal plan.

---

### 🔵 22.6 **(S)** How would you refactor a deep inheritance hierarchy incrementally?

#### Interview-ready answer

Map subclasses and hooks, establish shared contract tests, and extract one variation axis into a collaborator. Let old subclasses delegate to the new implementation. Migrate by feature and compare outcomes before deprecating hooks; avoid a big-bang rewrite that loses undocumented behavior.

#### Brief explanation

The extension contract includes hook order, invariants, and super-call expectations, not only public signatures. A base algorithm that starts calling a virtual hook twice can break subclasses without changing their code. Characterize existing implementations, keep state private, and extract independently varying behavior into a policy behind the old API.

**Sources:** [C# polymorphism](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/polymorphism) · [Override and covariant returns](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override)

#### Practical example

The explained code under question 22.1 in this section provides the relevant mechanism: PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Edge cases

Adding a virtual member can be signature-additive yet behaviorally breaking if the base starts invoking it in new situations.

#### Trade-offs

Adapters allow gradual migration; a rewrite can remove complexity but risks losing undocumented behavior and consumer compatibility.

---

### 🔵 22.7 **(S)** What is Extract Class? When would you apply it?

#### Interview-ready answer

Extract Class moves a cohesive cluster of state and behavior into its own type. Apply it when a class contains independent change reasons or a clear concept with its own invariant. Move behavior with its data rather than creating a data bag and leaving all decisions in the original god object.

#### Brief explanation

Use business ownership and change history to find responsibility clusters. Pricing, storage, and email presentation can change independently, while an order's related state transitions belong together. Keep a use-case coordinator explicit after extracting policies. A dependency bag or service locator reduces constructor length without reducing actual responsibility or coupling.

**Sources:** [DI lifetimes and disposal guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines)

#### Practical example

The explained code under question 22.1 in this section provides the relevant mechanism: PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Edge cases

Line counts and dependency counts are warning signals, not automatic proof of SRP violations.

#### Trade-offs

Extract cohesive behavior with its data; avoid turning one readable workflow into dozens of pass-through services.

---

### 🔵 22.8 **(S)** How would you break a dependency cycle between two classes?

#### Interview-ready answer

Identify the shared policy or notification causing the cycle. Move a consumer-owned contract to a stable boundary, extract a cohesive coordinator, or use a deliberate event where asynchronous decoupling fits. Do not hide the cycle with service-provider lookup or lazy construction while retaining the same semantic dependency.

#### Brief explanation

Distinguish compile-time references, runtime calls, data ownership, and deployment coupling. Core policy can own a port while infrastructure implements it and the host wires it. A clean source graph can still have shared tables or synchronous release coupling. Trace real change/failure scenarios and enforce the rules that protect meaningful boundaries.

**Sources:** [Traditional layers and Clean dependency direction](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)

#### Edge cases

Interfaces do not erase semantic coupling; namespaces alone do not enforce isolation.

#### Trade-offs

Use project/module boundaries proportionate to complexity, not mandatory projects for every concern.

---

### 🔵 22.9 **(S)** A class inherits only to reuse two helper methods. What would you change?

#### Interview-ready answer

Replace the inheritance with a helper function or injected cohesive collaborator, depending on state/effects. Keep the public API through delegation during migration. Inheritance for convenience falsely advertises substitutability and couples the class to future base changes.

#### Brief explanation

Treat independent policies as collaborators with explicit ownership. A pricing policy can vary without changing gateway or notification behavior. Assemble them at the root and keep the workflow visible. Delegation forwards calls but does not automatically mean exclusive ownership; a shared injected provider remains borrowed unless the contract transfers lifetime responsibility.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Practical example

The explained code under question 22.1 in this section provides the relevant mechanism: PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Edge cases

Avoid a collaborator for every trivial helper; fragmented pass-through objects can be harder to maintain than a cohesive concrete class.

#### Trade-offs

Composition improves independent variation/testing; stable framework lifecycle inheritance can still be appropriate.

---

### 🔵 22.10 **(S)** A `Penguin` derives from `Bird` but `Fly()` throws. How would you remodel?

#### Interview-ready answer

Keep Bird for shared bird properties only if useful, and separate IFly and ISwim capabilities. Penguin need not implement IFly; callers requiring flight request that capability. The issue is the base contract, not the zoological classification. Preserve existing APIs through a planned compatibility transition.

#### Brief explanation

Model the operation a caller requires, not a taxonomy that promises unsupported behavior. IFly and ISwim can be independent capabilities; the shared Bird concept need not expose flight. The same principle applies to read/write stores and plugin capabilities. Migrate public contracts with adapters and explicit negotiation rather than surprise runtime throws.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public interface IReadDocumentStore
{
    Task<string?> ReadAsync(string key, CancellationToken cancellationToken);
}
public interface IWriteDocumentStore
{
    Task WriteAsync(string key, string content, CancellationToken cancellationToken);
}
public sealed class DocumentPublisher
{
    private readonly IWriteDocumentStore _store;
    public DocumentPublisher(IWriteDocumentStore store) =>
        _store = store ?? throw new ArgumentNullException(nameof(store));
    public Task PublishAsync(string key, string content, CancellationToken cancellationToken)
    {
        if (string.IsNullOrWhiteSpace(key)) throw new ArgumentException("Key required", nameof(key));
        ArgumentNullException.ThrowIfNull(content);
        return _store.WriteAsync(key, content, cancellationToken);
    }
}
```

##### How this code relates to the answer

The consumer requires writing explicitly. A read-only store implements only IReadDocumentStore and cannot be passed to DocumentPublisher through ordinary typed code. This removes the production equivalent of a subtype throwing from every unsupported Fly/Save operation. Contract tests must still prove each writer accepts valid inputs and preserves the documented effects; interface implementation alone does not prove LSP.

#### Edge cases

Capability checks belong at boundaries; repeated consumer type tests can recreate the same coupling.

#### Trade-offs

Capabilities avoid false substitution; too many trivial interfaces can still fragment the design.

---

### 🔵 22.11 **(S)** A growing switch handles payment types. Would you use polymorphism, composition, or keep the switch?

#### Interview-ready answer

Keep a small stable switch if it remains clear. For frequent provider additions, compose provider adapters behind a gateway contract and select through a validated registry. Preserve common validation and explicit unsupported-provider behavior. Polymorphism and composition can work together rather than being mutually exclusive options.

#### Brief explanation

Separate policy execution from selection. A workflow calls a gateway/policy without knowing provider types; a validated registry or composition root chooses the implementation. Preserve common input validation and consistent outcomes. This is especially useful when additions are frequent and independently owned; a small stable switch may remain the best selection mechanism.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Practical example

The explained code under question 22.1 in this section provides the relevant mechanism: PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Follow-up questions and answers

##### 🟣 What signals tell you to change?

Frequent branch edits, duplicated provider setup, independent ownership, growing provider-specific dependencies, and regressions in unrelated branches justify extraction. A long switch generated from stable data may not. Use change history and test complexity as evidence.

#### Edge cases

Unknown keys must produce an explicit unsupported outcome, not silently select a provider. Remote retries need idempotency.

#### Trade-offs

Strategies isolate variation but add registrations/navigation; extract them when real change pressure justifies it.

---

### 🔵 22.12 **(L)** What's your playbook for modernizing a legacy object model without a rewrite?

#### Interview-ready answer

Inventory behavior and ownership, add characterization/contract tests, prioritize a high-value low-risk seam, and extract one vertical slice. Keep compatibility adapters, compare telemetry, and release incrementally with rollback. Ratchet dependency rules for new code while retiring legacy exceptions with owners and dates.

#### Brief explanation

Capture observable behavior before moving code, including failures, effect ordering, ownership, and concurrency. Introduce one seam behind the existing API, migrate a vertical slice, and compare results/telemetry. Keep adapters while consumers move. Separate intentional bug fixes from structural refactoring so regressions can be attributed and rolled back.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Practical example

The explained code under question 22.1 in this section provides the relevant mechanism: PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Edge cases

Characterization tests can preserve defects; label known bugs and change them deliberately with new expectations.

#### Trade-offs

Incremental migration reduces risk and preserves delivery; temporary adapters add complexity that needs an owner/removal plan.

---

### Quick Revision

#### 30-second answer

Characterize observable behavior before refactoring. Extract cohesive responsibilities, replace reuse-only inheritance with delegation, and encapsulate collections without losing observation semantics. Keep a switch when it is simple and stable; extract strategies for real variation. Migrate incrementally through adapters, contract tests, telemetry, and rollback rather than rewriting everything.

#### Common interview traps

- Characterization tests can preserve defects; label known bugs and change them deliberately with new expectations.
- Unknown keys must produce an explicit unsupported outcome, not silently select a provider. Remote retries need idempotency.
- Returning a List as IReadOnlyList still allows a cast back to List; read-only is not deeply immutable.
- Adding a virtual member can be signature-additive yet behaviorally breaking if the base starts invoking it in new situations.

---

## 23. Common Design Problems

### 🔵 23.1 **(S)** What is a god object? How would you break one apart?

#### Interview-ready answer

A god object owns unrelated policies and effects, causing broad change and test coupling. Cluster methods by business responsibility, state, and dependencies; extract cohesive behavior with its data and keep an explicit coordinator. Preserve observable behavior first, then improve workflow semantics separately.

#### Brief explanation

Use business ownership and change history to find responsibility clusters. Pricing, storage, and email presentation can change independently, while an order's related state transitions belong together. Keep a use-case coordinator explicit after extracting policies. A dependency bag or service locator reduces constructor length without reducing actual responsibility or coupling.

**Sources:** [DI lifetimes and disposal guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;

public interface IDiscountPolicy
{
    decimal Calculate(decimal subtotal);
}
public sealed class PercentageDiscount : IDiscountPolicy
{
    private readonly decimal _rate;
    public PercentageDiscount(decimal rate)
    {
        if (rate < 0 || rate > 1) throw new ArgumentOutOfRangeException(nameof(rate));
        _rate = rate;
    }
    public decimal Calculate(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        return subtotal * _rate;
    }
}
public sealed class PricingService
{
    private readonly IDiscountPolicy _discount;
    public PricingService(IDiscountPolicy discount) =>
        _discount = discount ?? throw new ArgumentNullException(nameof(discount));
    public decimal Net(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        decimal discount = _discount.Calculate(subtotal);
        if (discount < 0 || discount > subtotal)
            throw new InvalidOperationException("Policy violated discount contract");
        return subtotal - discount;
    }
}
```

##### How this code relates to the answer

PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Edge cases

Line counts and dependency counts are warning signals, not automatic proof of SRP violations.

#### Trade-offs

Extract cohesive behavior with its data; avoid turning one readable workflow into dozens of pass-through services.

---

### 🔵 23.2 **(S)** What is a deep inheritance hierarchy? Why is it a problem?

#### Interview-ready answer

It is a chain whose behavior requires understanding many ancestors and hooks. It becomes problematic when sequencing, protected state, and override interactions make local reasoning impossible. Depth alone is not a defect; focus on substitution, independent variation, and regression blast radius.

#### Brief explanation

The extension contract includes hook order, invariants, and super-call expectations, not only public signatures. A base algorithm that starts calling a virtual hook twice can break subclasses without changing their code. Characterize existing implementations, keep state private, and extract independently varying behavior into a policy behind the old API.

**Sources:** [C# polymorphism](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/polymorphism) · [Override and covariant returns](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override)

#### Practical example

The explained code under question 23.1 in this section provides the relevant mechanism: PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Edge cases

Adding a virtual member can be signature-additive yet behaviorally breaking if the base starts invoking it in new situations.

#### Trade-offs

Adapters allow gradual migration; a rewrite can remove complexity but risks losing undocumented behavior and consumer compatibility.

---

### 🔵 23.3 **(S)** What is a fragile base class?

#### Interview-ready answer

It is a base whose internal changes break subclasses because the effective extension contract is undocumented or overly broad. Keep representation private, limit hooks, and test supported extension behavior. Extract policies into collaborators when subclassing is really implementation reuse.

#### Brief explanation

The extension contract includes hook order, invariants, and super-call expectations, not only public signatures. A base algorithm that starts calling a virtual hook twice can break subclasses without changing their code. Characterize existing implementations, keep state private, and extract independently varying behavior into a policy behind the old API.

**Sources:** [C# polymorphism](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/polymorphism) · [Override and covariant returns](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override)

#### Practical example

The explained code under question 23.1 in this section provides the relevant mechanism: PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Edge cases

Adding a virtual member can be signature-additive yet behaviorally breaking if the base starts invoking it in new situations.

#### Trade-offs

Adapters allow gradual migration; a rewrite can remove complexity but risks losing undocumented behavior and consumer compatibility.

---

### 🔵 23.4 **(S)** What is feature envy? How would you fix it?

#### Interview-ready answer

A method depends heavily on another object's data and repeatedly reconstructs its rules. Move the behavior to the data/invariant owner or extract a domain service if it genuinely spans objects. Do not move infrastructure I/O into an entity simply because it reads many entity properties.

#### Brief explanation

Use business ownership and change history to find responsibility clusters. Pricing, storage, and email presentation can change independently, while an order's related state transitions belong together. Keep a use-case coordinator explicit after extracting policies. A dependency bag or service locator reduces constructor length without reducing actual responsibility or coupling.

**Sources:** [DI lifetimes and disposal guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines)

#### Practical example

The explained code under question 23.1 in this section provides the relevant mechanism: PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Edge cases

Line counts and dependency counts are warning signals, not automatic proof of SRP violations.

#### Trade-offs

Extract cohesive behavior with its data; avoid turning one readable workflow into dozens of pass-through services.

---

### 🔵 23.5 **(S)** What is an anemic domain model? When is it OK?

#### Interview-ready answer

It is a mostly data-only model with rules in external services. It is acceptable for simple CRUD/transaction scripts and boundary DTOs. It is a smell in a complex domain when public mutation permits invalid state and rules are duplicated; move local decisions into their owners while retaining orchestration outside.

#### Brief explanation

Keep local business decisions with the state/invariant owner. Application handlers coordinate loading, persistence, and external effects; infrastructure adapters translate mechanisms. A domain service handles a meaningful rule that spans concepts without a natural single owner. Simple CRUD can deliberately use transaction scripts without pretending to be a rich domain model.

**Sources:** [Domain models and invariants](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.Linq;

public sealed class OrderLine
{
    public string Sku { get; }
    public int Quantity { get; }
    public decimal UnitPrice { get; }
    public OrderLine(string sku, int quantity, decimal unitPrice)
    {
        if (string.IsNullOrWhiteSpace(sku)) throw new ArgumentException("SKU required", nameof(sku));
        if (quantity <= 0) throw new ArgumentOutOfRangeException(nameof(quantity));
        if (unitPrice < 0) throw new ArgumentOutOfRangeException(nameof(unitPrice));
        (Sku, Quantity, UnitPrice) = (sku, quantity, unitPrice);
    }
}
public sealed class Order
{
    private readonly List<OrderLine> _lines = new();
    private readonly ReadOnlyCollection<OrderLine> _view;
    public Guid Id { get; }
    public bool IsConfirmed { get; private set; }
    public IReadOnlyList<OrderLine> Lines => _view;
    public decimal Total => _lines.Sum(x => x.UnitPrice * x.Quantity);
    public Order(Guid id)
    {
        if (id == Guid.Empty) throw new ArgumentException("ID required", nameof(id));
        Id = id;
        _view = _lines.AsReadOnly();
    }
    public void AddLine(OrderLine line)
    {
        ArgumentNullException.ThrowIfNull(line);
        if (IsConfirmed) throw new InvalidOperationException("Order already confirmed");
        _lines.Add(line);
    }
    public void Confirm()
    {
        if (IsConfirmed) throw new InvalidOperationException("Order already confirmed");
        if (_lines.Count == 0) throw new InvalidOperationException("At least one line required");
        IsConfirmed = true;
    }
}
```

##### How this code relates to the answer

OrderLine validates before assignment and exposes immutable values. Order owns membership and exposes a wrapper rather than the List itself. AddLine rejects mutation after confirmation; Confirm validates the cross-field state before committing. A line with quantity 2 and unit price 125 contributes 250 to Total. The view is live, not a snapshot, and the type assumes externally serialized use; persistence concurrency and multi-currency rules are outside this example.

#### Edge cases

Moving every rule into entities can wrongly pull HTTP/database work into the domain; data-only DTOs are not automatically a smell.

#### Trade-offs

Use rich modeling for complex rules and simpler data/functions for simple workflows; avoid dogmatic uniformity.

---

### 🔵 23.6 **(S)** What is excessive indirection? How would you detect it?

#### Interview-ready answer

It is layering that adds navigation and contracts without isolating a real policy, effect, or change boundary. Trace one use case and count pass-through steps, then ask what each protects. Remove redundant wrappers while keeping meaningful provider, ownership, and compatibility boundaries.

#### Brief explanation

Evaluate one real workflow, one failure path, and one likely change. Ask which invariant, variation, ownership, or compatibility boundary each type protects. Use change history, dependency graphs, test setup, and operational evidence. Metrics are prompts for investigation, not proof that a design must be split or generalized.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Edge cases

A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

#### Trade-offs

Prefer the simplest design meeting constraints, with reversible seams and measured optimized kernels.

---

### 🔵 23.7 **(S)** What is premature abstraction? Give an example.

#### Interview-ready answer

It generalizes before actual variation is understood. A universal workflow engine built for one three-step import often adds configuration, reflection, and debugging cost without reuse. Start with explicit code and extract a stable common concept after evidence appears.

#### Brief explanation

Evaluate one real workflow, one failure path, and one likely change. Ask which invariant, variation, ownership, or compatibility boundary each type protects. Use change history, dependency graphs, test setup, and operational evidence. Metrics are prompts for investigation, not proof that a design must be split or generalized.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Edge cases

A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

#### Trade-offs

Prefer the simplest design meeting constraints, with reversible seams and measured optimized kernels.

---

### 🔵 23.8 **(S)** What is the difference between a useful and a useless abstraction?

#### Interview-ready answer

A useful abstraction captures a meaningful contract and reduces consumer knowledge or change impact. A useless one merely mirrors implementation or hides essential behavior. Test it by substituting an implementation and implementing a real change: if callers still need provider details, the boundary needs redesign.

#### Brief explanation

Evaluate one real workflow, one failure path, and one likely change. Ask which invariant, variation, ownership, or compatibility boundary each type protects. Use change history, dependency graphs, test setup, and operational evidence. Metrics are prompts for investigation, not proof that a design must be split or generalized.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Edge cases

A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

#### Trade-offs

Prefer the simplest design meeting constraints, with reversible seams and measured optimized kernels.

---

### 🔵 23.9 **(S)** A design follows SOLID but requires navigating dozens of tiny classes for one workflow. How would you simplify it?

#### Interview-ready answer

Map the workflow, merge pass-through types with the same lifecycle/change reason, and keep pure policies plus genuine I/O ports. Preserve invariants and contract tests. SOLID does not require maximum fragmentation; optimize for understandable change rather than interface count.

#### Brief explanation

Evaluate one real workflow, one failure path, and one likely change. Ask which invariant, variation, ownership, or compatibility boundary each type protects. Use change history, dependency graphs, test setup, and operational evidence. Metrics are prompts for investigation, not proof that a design must be split or generalized.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Edge cases

A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

#### Trade-offs

Prefer the simplest design meeting constraints, with reversible seams and measured optimized kernels.

---

### 🔵 23.10 **(L)** How would you identify over-engineering in a code review?

#### Interview-ready answer

Ask for the current requirement, actual variation, and failure boundary each abstraction addresses. Compare a concrete alternative and a realistic future change. Watch for speculative plugins, generic frameworks, hidden service lookup, and configuration that is harder to understand than direct code.

#### Brief explanation

Evaluate one real workflow, one failure path, and one likely change. Ask which invariant, variation, ownership, or compatibility boundary each type protects. Use change history, dependency graphs, test setup, and operational evidence. Metrics are prompts for investigation, not proof that a design must be split or generalized.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Edge cases

A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

#### Trade-offs

Prefer the simplest design meeting constraints, with reversible seams and measured optimized kernels.

---

### Quick Revision

#### 30-second answer

Diagnose smells through change and reasoning cost, not labels alone. God objects mix independent policies; fragile hierarchies expose internal protocols; feature envy misplaces rule ownership. Anemic models can fit simple CRUD. Remove pass-through indirection and speculative abstractions while preserving meaningful invariant, provider, lifecycle, and compatibility boundaries.

#### Common interview traps

- Line counts and dependency counts are warning signals, not automatic proof of SRP violations.
- Adding a virtual member can be signature-additive yet behaviorally breaking if the base starts invoking it in new situations.
- Moving every rule into entities can wrongly pull HTTP/database work into the domain; data-only DTOs are not automatically a smell.
- A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

---

## 24. Domain Modeling

### 🔵 24.1 **(M)** What is an entity? What is a value object?

#### Interview-ready answer

An entity is defined by stable identity across state changes; a value object is defined by its semantic attributes and is replaceable by an equal value. An Order is an entity, while Money is a value. Storage rows and class keywords do not determine the domain category.

#### Brief explanation

Separate runtime reference identity from domain identity. Two Order instances loaded in different scopes can have the same OrderId but different tracked state. Decide whether application equality means identity or reference equality, and never include mutable status/lines merely because they are properties. A value object is replaceable by an equal value, while an entity retains continuity across updates.

**Sources:** [Domain models and invariants](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Collections.Generic;

public sealed class CustomerId : IEquatable<CustomerId>
{
    public Guid Value { get; }
    public CustomerId(Guid value)
    {
        if (value == Guid.Empty) throw new ArgumentException("ID required", nameof(value));
        Value = value;
    }
    public bool Equals(CustomerId? other) => other is not null && Value == other.Value;
    public override bool Equals(object? obj) => obj is CustomerId other && Equals(other);
    public override int GetHashCode() => Value.GetHashCode();
    public static bool operator ==(CustomerId? left, CustomerId? right) =>
        ReferenceEquals(left, right) || (left is not null && left.Equals(right));
    public static bool operator !=(CustomerId? left, CustomerId? right) => !(left == right);
}
public static class IdentityExample
{
    public static bool Lookup(Guid value)
    {
        var keys = new HashSet<CustomerId> { new CustomerId(value) };
        return keys.Contains(new CustomerId(value));
    }
}
```

##### How this code relates to the answer

All equality paths and hashing use the same immutable Guid. Lookup returns true for a nonempty Guid even though insertion and lookup use different reference instances. Sealing prevents a derived type from adding incompatible equality state. Mutable customer attributes should live outside CustomerId; changing a name cannot alter this key. Test null/operator behavior and equal-hash consistency; do not persist GetHashCode as the identifier.

#### Follow-up questions and answers

##### 🟣 How do they differ in identity and equality?

Entities compare by deliberate identity/reference policy, not every mutable field. Value objects compare by relevant attributes with matching hashing and usually immutability. A generated database ID requires a clear pre-persistence identity policy.

#### Edge cases

Database-generated IDs can be absent before persistence; default IDs must not make all new entities accidentally equal.

#### Trade-offs

Typed immutable IDs clarify meaning; reference semantics may be preferable for tracking/resource owners.

---

### 🔵 24.2 **(M)** What is an aggregate? What are aggregate boundaries?

#### Interview-ready answer

An aggregate groups domain objects whose invariants must be protected together, with a root controlling mutation. Its boundary is a consistency boundary, not every reachable navigation property. Persistence must still protect concurrent updates; an in-memory root alone does not prevent stale writers.

#### Brief explanation

An aggregate boundary follows rules requiring coordinated validity, not the whole ORM graph. The root controls child mutation, but concurrent persistence still needs a version/concurrency token or equivalent protection. Across boundaries, choose immediate transactions, reservations, or durable eventual coordination based on business requirements. Events alone do not guarantee delivery or prevent overselling.

**Sources:** [Domain models and invariants](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.Linq;

public sealed class OrderLine
{
    public string Sku { get; }
    public int Quantity { get; }
    public decimal UnitPrice { get; }
    public OrderLine(string sku, int quantity, decimal unitPrice)
    {
        if (string.IsNullOrWhiteSpace(sku)) throw new ArgumentException("SKU required", nameof(sku));
        if (quantity <= 0) throw new ArgumentOutOfRangeException(nameof(quantity));
        if (unitPrice < 0) throw new ArgumentOutOfRangeException(nameof(unitPrice));
        (Sku, Quantity, UnitPrice) = (sku, quantity, unitPrice);
    }
}
public sealed class Order
{
    private readonly List<OrderLine> _lines = new();
    private readonly ReadOnlyCollection<OrderLine> _view;
    public Guid Id { get; }
    public bool IsConfirmed { get; private set; }
    public IReadOnlyList<OrderLine> Lines => _view;
    public decimal Total => _lines.Sum(x => x.UnitPrice * x.Quantity);
    public Order(Guid id)
    {
        if (id == Guid.Empty) throw new ArgumentException("ID required", nameof(id));
        Id = id;
        _view = _lines.AsReadOnly();
    }
    public void AddLine(OrderLine line)
    {
        ArgumentNullException.ThrowIfNull(line);
        if (IsConfirmed) throw new InvalidOperationException("Order already confirmed");
        _lines.Add(line);
    }
    public void Confirm()
    {
        if (IsConfirmed) throw new InvalidOperationException("Order already confirmed");
        if (_lines.Count == 0) throw new InvalidOperationException("At least one line required");
        IsConfirmed = true;
    }
}
```

##### How this code relates to the answer

OrderLine validates before assignment and exposes immutable values. Order owns membership and exposes a wrapper rather than the List itself. AddLine rejects mutation after confirmation; Confirm validates the cross-field state before committing. A line with quantity 2 and unit price 125 contributes 250 to Total. The view is live, not a snapshot, and the type assumes externally serialized use; persistence concurrency and multi-currency rules are outside this example.

#### Edge cases

Too-large aggregates cause loading/contention; too-small ones leak atomic rules into racy application checks.

#### Trade-offs

Prefer the smallest boundary preserving required consistency, and make cross-boundary pending/failure outcomes explicit.

---

### 🔵 24.3 **(S)** How do you choose an aggregate boundary?

#### Interview-ready answer

Start from business operations and rules that must be immediately consistent. Group only the state required for those rules and reference other aggregates by identity. Consider contention, loading cost, and whether cross-boundary workflows can use reservations/events instead of one giant graph.

#### Brief explanation

An aggregate boundary follows rules requiring coordinated validity, not the whole ORM graph. The root controls child mutation, but concurrent persistence still needs a version/concurrency token or equivalent protection. Across boundaries, choose immediate transactions, reservations, or durable eventual coordination based on business requirements. Events alone do not guarantee delivery or prevent overselling.

**Sources:** [Domain models and invariants](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model)

#### Practical example

The explained code under question 24.2 in this section provides the relevant mechanism: OrderLine validates before assignment and exposes immutable values. Order owns membership and exposes a wrapper rather than the List itself. AddLine rejects mutation after confirmation; Confirm validates the cross-field state before committing. A line with quantity 2 and unit price 125 contributes 250 to Total. The view is live, not a snapshot, and the type assumes externally serialized use; persistence concurrency and multi-currency rules are outside this example.

#### Follow-up questions and answers

##### 🟣 What happens if the aggregate is too large?

Loading and updates become expensive, unrelated operations contend, and ownership spans too many concepts. Splitting requires deciding which rules can become asynchronous or coordinated explicitly, not merely moving collections to separate tables.

##### 🟣 Too small?

Rules that require atomic consistency leak into services or become racy cross-aggregate checks. Either adjust the boundary, use a transaction where supported/appropriate, or model a reservation/process with explicit pending outcomes. Eventual consistency is a business decision, not a free technical fix.

#### Edge cases

Too-large aggregates cause loading/contention; too-small ones leak atomic rules into racy application checks.

#### Trade-offs

Prefer the smallest boundary preserving required consistency, and make cross-boundary pending/failure outcomes explicit.

---

### 🔵 24.4 **(S)** What is an invariant in a domain model?

#### Interview-ready answer

It is a business condition that valid domain state must preserve, such as confirmed orders having at least one valid line. Enforce it in construction/transitions and at persistence concurrency boundaries. UI validation improves feedback but cannot be the only enforcement point.

#### Brief explanation

Validate all relevant inputs before changing state, then apply the transition as one logical operation. For a confirmed order, both nonempty lines and valid quantities must hold. In-memory encapsulation protects ordinary callers; persistence transactions and optimistic concurrency protect competing writers. Boundary DTO validation is additional defense, not a replacement for the domain rule.

**Sources:** [Domain models and invariants](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model)

#### Practical example

The explained code under question 24.2 in this section provides the relevant mechanism: OrderLine validates before assignment and exposes immutable values. Order owns membership and exposes a wrapper rather than the List itself. AddLine rejects mutation after confirmation; Confirm validates the cross-field state before committing. A line with quantity 2 and unit price 125 contributes 250 to Total. The view is live, not a snapshot, and the type assumes externally serialized use; persistence concurrency and multi-currency rules are outside this example.

#### Follow-up questions and answers

##### 🟣 How would you protect it across an aggregate?

Route child mutation through the root, validate before applying related changes, and persist with transaction/concurrency protection. Avoid mutable child aliases. For cross-aggregate rules, explicitly choose immediate transaction, reservation, or eventual coordination semantics.

#### Edge cases

Constructor checks can be bypassed by some materialization paths; required/init/nullability do not enforce arbitrary business rules.

#### Trade-offs

Use exceptions for programmer misuse or an explicit result for expected rejection; keep one authoritative rule implementation.

---

### 🔵 24.5 **(S)** What is a domain service?

#### Interview-ready answer

It implements a business operation that does not naturally belong to one entity/value object, such as a pricing decision across several domain concepts. It should express domain language and avoid becoming an infrastructure-heavy coordinator. Application services own external workflow and transaction orchestration.

#### Brief explanation

Keep local business decisions with the state/invariant owner. Application handlers coordinate loading, persistence, and external effects; infrastructure adapters translate mechanisms. A domain service handles a meaningful rule that spans concepts without a natural single owner. Simple CRUD can deliberately use transaction scripts without pretending to be a rich domain model.

**Sources:** [Domain models and invariants](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model)

#### Practical example

The explained code under question 24.2 in this section provides the relevant mechanism: OrderLine validates before assignment and exposes immutable values. Order owns membership and exposes a wrapper rather than the List itself. AddLine rejects mutation after confirmation; Confirm validates the cross-field state before committing. A line with quantity 2 and unit price 125 contributes 250 to Total. The view is live, not a snapshot, and the type assumes externally serialized use; persistence concurrency and multi-currency rules are outside this example.

#### Follow-up questions and answers

##### 🟣 When does behavior not belong to a single object?

When no object naturally owns the decision or it spans peer concepts without one aggregate invariant owner. Use a domain service for the rule and an application handler for loading/saving/calling external systems. Do not put all behavior in services merely because dependency injection is convenient.

#### Edge cases

Moving every rule into entities can wrongly pull HTTP/database work into the domain; data-only DTOs are not automatically a smell.

#### Trade-offs

Use rich modeling for complex rules and simpler data/functions for simple workflows; avoid dogmatic uniformity.

---

### 🔵 24.6 **(S)** How would you model a domain where a rule spans multiple entities?

#### Interview-ready answer

Determine whether the rule must be immediately consistent. If the entities belong to one aggregate, enforce it through the root. Across aggregates, use an appropriate local transaction, reservation, or process manager with explicit pending/conflict outcomes. Include concurrency and durable messaging; a synchronous service method alone does not establish atomicity.

#### Brief explanation

An aggregate boundary follows rules requiring coordinated validity, not the whole ORM graph. The root controls child mutation, but concurrent persistence still needs a version/concurrency token or equivalent protection. Across boundaries, choose immediate transactions, reservations, or durable eventual coordination based on business requirements. Events alone do not guarantee delivery or prevent overselling.

**Sources:** [Domain models and invariants](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model)

#### Practical example

The explained code under question 24.2 in this section provides the relevant mechanism: OrderLine validates before assignment and exposes immutable values. Order owns membership and exposes a wrapper rather than the List itself. AddLine rejects mutation after confirmation; Confirm validates the cross-field state before committing. A line with quantity 2 and unit price 125 contributes 250 to Total. The view is live, not a snapshot, and the type assumes externally serialized use; persistence concurrency and multi-currency rules are outside this example.

#### Edge cases

Too-large aggregates cause loading/contention; too-small ones leak atomic rules into racy application checks.

#### Trade-offs

Prefer the smallest boundary preserving required consistency, and make cross-boundary pending/failure outcomes explicit.

---

### 🔵 24.7 **(S)** You must model money with currency and equality. Class, struct, or record?

#### Interview-ready answer

A small immutable value is appropriate; a sealed class/record avoids invalid default structs, while a readonly struct/record struct can provide compact copy semantics. Validate supported currency, scale/rounding policy, and cross-currency arithmetic. The keyword does not decide correctness; explicit semantics and default-value handling do.

#### Brief explanation

Represent amount and currency as one semantic value. Canonicalize supported currencies, define rounding/scale and whether negatives are allowed, and reject arithmetic across currencies without explicit conversion. Equality includes both components. A struct's default can bypass validation, so either make default meaningful, guard its use, or choose a validated reference value.

**Sources:** [Domain models and invariants](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;

public sealed class Money : IEquatable<Money>
{
    public decimal Amount { get; }
    public string Currency { get; }
    public Money(decimal amount, string currency)
    {
        if (string.IsNullOrWhiteSpace(currency)) throw new ArgumentException("Currency required", nameof(currency));
        string normalized = currency.Trim().ToUpperInvariant();
        if (normalized is not ("INR" or "USD" or "EUR"))
            throw new ArgumentException("Unsupported currency", nameof(currency));
        if (decimal.Round(amount, 2, MidpointRounding.ToEven) != amount)
            throw new ArgumentException("At most two fractional digits", nameof(amount));
        (Amount, Currency) = (amount, normalized);
    }
    public Money Add(Money other)
    {
        ArgumentNullException.ThrowIfNull(other);
        if (Currency != other.Currency) throw new InvalidOperationException("Currency mismatch");
        return new Money(checked(Amount + other.Amount), Currency);
    }
    public bool Equals(Money? other) => other is not null && Amount == other.Amount && Currency == other.Currency;
    public override bool Equals(object? obj) => obj is Money other && Equals(other);
    public override int GetHashCode() => HashCode.Combine(Amount, Currency);
}
```

##### How this code relates to the answer

The sealed reference value avoids invalid default structs and keeps amount/currency immutable. Equality and hashing include both fields; Add rejects mixed currencies and creates a new value. This deliberately supports only three two-decimal currencies and permits negative amounts; a charge-specific type may forbid negatives. It is not a universal currency registry or exchange-rate model. Rounding/rejection policy must match the business contract.

#### Follow-up questions and answers

##### 🟣 What invariants would you enforce?

Require a supported canonical currency, define permitted negative values by domain, use decimal or integer minor units with a rounding policy, and reject arithmetic across currencies without an explicit conversion. Equality must include currency and amount; exchange rate/time are separate concepts.

#### Edge cases

decimal avoids binary floating-point surprises but does not supply currency rounding/exchange rules automatically.

#### Trade-offs

Small readonly values offer compact copying; sealed reference values avoid invalid default structs at allocation cost.

---

### 🔵 24.8 **(S)** How would you model a state machine so adding a new state is caught at compile time?

#### Interview-ready answer

On stable C# 14, an enum switch without a catch-all can report missing named cases when CS8509 is treated as an error. Ordinary sealed record subtypes do not automatically provide compiler-exhaustive hierarchy coverage; use an analyzer/generated match API. C# 15 closed hierarchies are preview functionality and must be labeled as such. Coverage checking still does not prove every transition is valid.

#### Brief explanation

Separate state coverage from transition validity. A state enum plus centralized transition function can be enough for a small workflow; state objects help when behavior is substantial. Stable C# enum exhaustiveness warnings can be promoted to errors, while unnamed enum values still require a policy. Ordinary class hierarchies are not automatically closed unions.

**Sources:** [Stable exhaustiveness diagnostics](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/compiler-messages/pattern-matching-warnings) · [C# 15 preview closed hierarchies](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-15)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
public enum ImportState { Pending, Running, Completed, Failed }
public static class ImportStateLabels
{
#pragma warning disable CS8524 // Unnamed numeric enum values throw at runtime.
    public static string Label(ImportState state) => state switch
    {
        ImportState.Pending => "Pending",
        ImportState.Running => "Running",
        ImportState.Completed => "Completed",
        ImportState.Failed => "Failed"
    };
#pragma warning restore CS8524
}
```

##### How this code relates to the answer

Configure CS8509 as an error in the project/build policy. With no discard arm, adding a new named state makes this switch incomplete and fails the build under that policy. CS8524 concerns unnamed numeric values and is deliberately suppressed locally; such input still throws SwitchExpressionException at runtime. This demonstrates case coverage, not a complete transition machine. Do not add a catch-all if compiler feedback for new named cases is the goal.

#### Edge cases

C# 15 closed hierarchies are preview; do not present their syntax as stable C# 14. Exhaustive matching does not prove valid transitions.

#### Trade-offs

Use a small transition table/switch for stable cases; use composed state behavior when complexity justifies it.

---

### 🔵 24.9 **(L)** How do you keep a domain model pure when ORMs and frameworks push for leaks?

#### Interview-ready answer

Keep mappings/configuration in infrastructure and use supported constructors/private fields first. Separate persistence models when mapping constraints distort domain rules or loading semantics. Test rehydration and database constraints. Avoid both unrestricted setters for convenience and elaborate mapping layers with no demonstrated benefit.

#### Brief explanation

Check actual mapping capabilities before exposing setters. EF Core supports backing fields and parameterized constructors for mapped scalar properties, while navigation binding and lazy proxies have constraints. Field materialization can bypass business mutation methods, so validate stored-state assumptions and integration-test rehydration. Separate models when persistence shape materially distorts the domain.

**Sources:** [EF Core constructor binding](https://learn.microsoft.com/en-us/ef/core/modeling/constructors) · [EF Core backing fields](https://learn.microsoft.com/en-us/ef/core/modeling/backing-field)

#### Code example

Entity/configuration excerpt requiring Microsoft.EntityFrameworkCore. The host supplies a DbContext/provider and applies AccountMapping; navigation/proxy mapping is not demonstrated.

```csharp
using System;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;

public sealed class Account
{
    public Guid Id { get; private set; }
    public string Name { get; private set; }
    public Account(Guid id, string name)
    {
        if (id == Guid.Empty) throw new ArgumentException("ID required", nameof(id));
        if (string.IsNullOrWhiteSpace(name)) throw new ArgumentException("Name required", nameof(name));
        (Id, Name) = (id, name);
    }
}
public sealed class AccountMapping : IEntityTypeConfiguration<Account>
{
    public void Configure(EntityTypeBuilder<Account> builder)
    {
        builder.HasKey(x => x.Id);
        builder.Property(x => x.Id).ValueGeneratedNever();
        builder.Property(x => x.Name).IsRequired().HasMaxLength(200);
    }
}
```

##### How this code relates to the answer

EF Core can bind id/name to mapped scalar properties and treat private setters as mapped writable properties. No public setter or parameterless constructor is introduced. ValueGeneratedNever matches the domain-owned nonempty ID policy. IsRequired/HasMaxLength are persistence constraints, not a complete whitespace/domain validator. Apply the configuration in a real DbContext and test materialization with the actual provider.

#### Edge cases

Private setters do not prove loaded data is valid; legacy rows and partial graphs can violate assumptions.

#### Trade-offs

One model reduces mapping; separate models isolate evolution but add translation, allocation, and correctness work.

---

### Quick Revision

#### 30-second answer

Entities have identity; value objects have semantic equality; aggregates protect rules requiring coordinated consistency. Choose the smallest valid aggregate and handle cross-boundary rules explicitly. Keep domain services focused on business decisions. Money needs currency/rounding/equality semantics, and state coverage requires real compiler/analyzer support rather than assuming ordinary hierarchies are exhaustive.

#### Common interview traps

- Database-generated IDs can be absent before persistence; default IDs must not make all new entities accidentally equal.
- Too-large aggregates cause loading/contention; too-small ones leak atomic rules into racy application checks.
- Constructor checks can be bypassed by some materialization paths; required/init/nullability do not enforce arbitrary business rules.
- Moving every rule into entities can wrongly pull HTTP/database work into the domain; data-only DTOs are not automatically a smell.

---

## 25. Stable Abstractions & Dependency Direction

### 🔵 25.1 **(S)** What is the difference between a stable and a volatile dependency?

#### Interview-ready answer

A stable dependency has a deliberate contract and low change pressure relative to its consumers; a volatile dependency changes frequently or exposes implementation-specific details. Stability is contextual, not equivalent to interface. Directing core policy toward stable contracts limits the blast radius of provider changes.

#### Brief explanation

Distinguish compile-time references, runtime calls, data ownership, and deployment coupling. Core policy can own a port while infrastructure implements it and the host wires it. A clean source graph can still have shared tables or synchronous release coupling. Trace real change/failure scenarios and enforce the rules that protect meaningful boundaries.

**Sources:** [Traditional layers and Clean dependency direction](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)

#### Follow-up questions and answers

##### 🟣 Why does direction matter?

If domain code imports a vendor SDK, vendor changes propagate inward. If infrastructure implements a domain/application-owned port, the core remains insulated. Runtime calls can still go outward even when compile-time references point inward.

#### Edge cases

Interfaces do not erase semantic coupling; namespaces alone do not enforce isolation.

#### Trade-offs

Use project/module boundaries proportionate to complexity, not mandatory projects for every concern.

---

### 🔵 25.2 **(S)** What is a leaky abstraction?

#### Interview-ready answer

It requires callers to know hidden provider mechanics or protocols. A repository returning provider-specific exceptions or a query that unexpectedly performs remote I/O leaks essential semantics. Redesign the contract around consumer intent and document unavoidable costs/failures.

#### Brief explanation

An abstraction should hide incidental mechanics, not essential effects. A remote repository must expose deadlines, consistency, and unknown completion so callers can recover correctly. Translate provider DTOs/errors at the adapter while keeping the consumer contract honest. Review casts, call-order rituals, and implementation-specific flags as evidence of leakage.

**Sources:** [Retry safety and failure boundaries](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry) · [Idempotent effects](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record ReserveRequest(string OperationKey, string Sku, int Quantity);
public enum ReservationOutcome { Accepted, Rejected, Unknown }
public sealed record ReservationResult(ReservationOutcome Outcome, string? ReservationId);
public interface IInventoryClient
{
    Task<ReservationResult> ReserveAsync(ReserveRequest request,
        DateTimeOffset deadline, CancellationToken cancellationToken);
    Task<ReservationResult> GetStatusAsync(string operationKey,
        DateTimeOffset deadline, CancellationToken cancellationToken);
}
```

##### How this code relates to the answer

The contract includes a stable logical operation key, deadline, cancellation, and an Unknown outcome. If a response is lost after reservation, callers reconcile by key or retry under the documented idempotency protocol rather than inventing a new operation. This is a contract excerpt, not an implemented transport: validation, authentication, bounded retries, key retention, and durable server deduplication must be implemented and tested by the adapter/server.

#### Follow-up questions and answers

##### 🟣 How would you fix one?

Identify the caller knowledge that leaks, move translation into an adapter, and expose explicit outcomes, ownership, and consistency. Add contract tests across implementations. Do not merely rename the provider exception while retaining an undocumented retry protocol.

##### 🟣 When is a leak acceptable?

When the detail affects correct use, such as a remote deadline or stream lifetime. Make it part of the contract. Hiding essential failure semantics is worse than acknowledging them explicitly.

#### Edge cases

Canceling a wait does not prove server cancellation; retrying a write can duplicate effects without a stable logical key.

#### Trade-offs

Remote services centralize ownership but add latency/availability cost; local libraries avoid network failure but couple versions.

---

### 🔵 25.3 **(S)** What is a consumer-focused contract?

#### Interview-ready answer

It exposes the operations and guarantees a particular consumer role needs rather than reproducing the provider's entire API. For example, IOrderReader.FindSummary is narrower than a generic ORM-shaped repository. Ownership of the abstraction should follow policy, with provider translation outside.

#### Brief explanation

A useful interface defines semantics needed by consumers, not a copy of every public member on an implementation. Modern interfaces can include default/static members but do not own per-instance fields or constructors. Explicit implementation can separate overlapping contracts without widening the class's ordinary API. Test implementations through the contract rather than assuming the compiler proves behavioral equivalence.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record OrderSummary(Guid Id, decimal Total);
public interface IOrderReader
{
    Task<OrderSummary?> FindAsync(Guid id, CancellationToken cancellationToken);
}
public interface IOrderWriter
{
    Task SaveAsync(OrderSummary order, CancellationToken cancellationToken);
}
public sealed class OrderReport
{
    private readonly IOrderReader _reader;
    public OrderReport(IOrderReader reader) =>
        _reader = reader ?? throw new ArgumentNullException(nameof(reader));
    public Task<OrderSummary?> FindAsync(Guid id, CancellationToken cancellationToken)
    {
        if (id == Guid.Empty) throw new ArgumentException("ID required", nameof(id));
        return _reader.FindAsync(id, cancellationToken);
    }
}
```

##### How this code relates to the answer

OrderReport depends only on the reading role, so write/transaction changes do not widen its dependency. Absence is explicit through a nullable summary and cancellation is propagated. Reader/writer are independent capabilities; a provider may implement both. This contract excerpt does not define a full aggregate repository or transaction protocol, and a remote implementation would need additional deadline/consistency semantics.

#### Follow-up questions and answers

##### 🟣 How does it differ from a provider-focused one?

A provider-focused contract mirrors storage/SDK operations and often leaks its types. A consumer-focused contract uses the consumer's language and meaningful result/failure semantics. It can be implemented by different mechanisms without forcing callers to change.

#### Edge cases

Multiple interface inheritance can create default-member conflicts; class inheritance remains single-base.

#### Trade-offs

Interfaces favor independent capabilities; abstract classes favor deliberate shared lifecycle/state, with higher extension coupling.

---

### 🔵 25.4 **(S)** What is premature abstraction?

#### Interview-ready answer

It creates a general contract before stable commonality or variation is understood. The resulting framework often needs flags and exceptions for every new case. Prefer explicit concrete code until a meaningful boundary emerges, except where an external effect already justifies a seam.

#### Brief explanation

Evaluate one real workflow, one failure path, and one likely change. Ask which invariant, variation, ownership, or compatibility boundary each type protects. Use change history, dependency graphs, test setup, and operational evidence. Metrics are prompts for investigation, not proof that a design must be split or generalized.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Follow-up questions and answers

##### 🟣 How would you detect it?

Ask for actual consumers, variation, and the simplest alternative. Watch for one-implementation interfaces mirroring DTOs, unused extension points, and generic names that erase domain meaning. A single implementation is not by itself proof of premature abstraction.

#### Edge cases

A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

#### Trade-offs

Prefer the simplest design meeting constraints, with reversible seams and measured optimized kernels.

---

### 🔵 25.5 **(S)** What is a layered architecture?

#### Interview-ready answer

It organizes responsibilities into layers with explicit dependency rules, such as presentation, application, domain, and infrastructure. Traditional layers may depend downward; Clean-style layering directs core dependencies inward through ports. State the chosen model instead of claiming all layered architectures have identical arrows.

#### Brief explanation

Distinguish compile-time references, runtime calls, data ownership, and deployment coupling. Core policy can own a port while infrastructure implements it and the host wires it. A clean source graph can still have shared tables or synchronous release coupling. Trace real change/failure scenarios and enforce the rules that protect meaningful boundaries.

**Sources:** [Traditional layers and Clean dependency direction](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)

#### Follow-up questions and answers

##### 🟣 What's the direction of dependencies?

In a traditional stack, higher layers commonly reference lower ones. In a dependency-inverted design, application/domain own contracts and infrastructure references them; the host wires concrete implementations. Runtime execution direction and compile-time reference direction are different.

#### Edge cases

Interfaces do not erase semantic coupling; namespaces alone do not enforce isolation.

#### Trade-offs

Use project/module boundaries proportionate to complexity, not mandatory projects for every concern.

---

### 🔵 25.6 **(S)** What is Clean or Hexagonal architecture?

#### Interview-ready answer

They separate core policy from delivery and infrastructure mechanisms through ports/adapters and dependency rules. They help isolate business behavior and make effects replaceable/testable. They do not require microservices or a large number of projects; a modular monolith can use the same principles.

#### Brief explanation

Distinguish compile-time references, runtime calls, data ownership, and deployment coupling. Core policy can own a port while infrastructure implements it and the host wires it. A clean source graph can still have shared tables or synchronous release coupling. Trace real change/failure scenarios and enforce the rules that protect meaningful boundaries.

**Sources:** [Traditional layers and Clean dependency direction](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)

#### Follow-up questions and answers

##### 🟣 What problem does it solve?

It reduces framework/vendor coupling in business policy and makes use cases testable without the real transport/database. It does not solve distributed consistency, bad domain boundaries, or unclear contracts automatically.

#### Edge cases

Interfaces do not erase semantic coupling; namespaces alone do not enforce isolation.

#### Trade-offs

Use project/module boundaries proportionate to complexity, not mandatory projects for every concern.

---

### 🔵 25.7 **(S)** How do you keep domain code independent of infrastructure?

#### Interview-ready answer

Use domain language and pure policies, put provider mappings in adapters, and define only meaningful ports in core/application modules. Avoid vendor types, DbContext, HTTP clients, and service-provider lookup in entities. Enforce references with project boundaries and architecture tests.

#### Brief explanation

Distinguish compile-time references, runtime calls, data ownership, and deployment coupling. Core policy can own a port while infrastructure implements it and the host wires it. A clean source graph can still have shared tables or synchronous release coupling. Trace real change/failure scenarios and enforce the rules that protect meaningful boundaries.

**Sources:** [Traditional layers and Clean dependency direction](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)

#### Edge cases

Interfaces do not erase semantic coupling; namespaces alone do not enforce isolation.

#### Trade-offs

Use project/module boundaries proportionate to complexity, not mandatory projects for every concern.

---

### 🔵 25.8 **(L)** What's your rule for introducing a new abstraction?

#### Interview-ready answer

Require a concrete consumer need, independently varying policy, external effect, or compatibility boundary. Prototype usage and compare direct code. Keep the smallest contract that protects the identified risk and remove it if it becomes a pass-through with no useful semantics.

#### Brief explanation

Evaluate one real workflow, one failure path, and one likely change. Ask which invariant, variation, ownership, or compatibility boundary each type protects. Use change history, dependency graphs, test setup, and operational evidence. Metrics are prompts for investigation, not proof that a design must be split or generalized.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Edge cases

A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

#### Trade-offs

Prefer the simplest design meeting constraints, with reversible seams and measured optimized kernels.

---

### 🔵 25.9 **(A)** How do you govern dependency direction across many teams and services?

#### Interview-ready answer

Publish a small set of module/contract rules, encode them in build/architecture tests, and assign ownership to public boundaries. Use ADRs for exceptions with owners and review dates. Separate compile-time rules from runtime service dependencies and monitor cycles/shared-model coupling across repositories.

#### Brief explanation

Automate critical structural rules and keep human review for semantics. Assign public-contract owners, record decisions/exceptions, and ratchet legacy violations rather than blocking all work. Track source references and runtime/data coupling separately. Let teams choose internal implementations while standardizing cross-team guarantees.

**Sources:** [Traditional layers and Clean dependency direction](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)

#### Edge cases

A reference-only test can miss type/member coupling or shared-database access; prove rules with deliberate violating fixtures.

#### Trade-offs

Guardrails scale consistency; overly broad central approval and stylistic tests create noise and reduce useful autonomy.

---

### Quick Revision

#### 30-second answer

Direct policy toward stable consumer-owned contracts and keep volatile provider mechanics in adapters. Traditional layering and Clean dependency direction differ, so state the chosen rules. Hide incidental details but expose essential effects/failures. Introduce abstractions for real variation or boundaries, and enforce direction with ownership and automated checks.

#### Common interview traps

- Interfaces do not erase semantic coupling; namespaces alone do not enforce isolation.
- Canceling a wait does not prove server cancellation; retrying a write can duplicate effects without a stable logical key.
- Multiple interface inheritance can create default-member conflicts; class inheritance remains single-base.
- A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

---

## 26. Contract Evolution & Versioning

### 🔵 26.1 **(S)** Difference between source and binary compatibility?

#### Interview-ready answer

Source compatibility means existing source recompiles; binary compatibility means existing compiled assemblies still link/call correctly. An optional parameter added by replacing a signature can preserve some source calls but break old binaries. Behavioral and serialization compatibility are separate dimensions requiring tests.

#### Brief explanation

Compatibility has source, binary, behavioral, and data dimensions. Test old binaries as well as recompilation. Default interface members can help only when correct fallback semantics and target-runtime support exist. New capability interfaces/adapters are often safer for new guarantees. Deprecation needs a replacement, adoption evidence, and a published support window.

**Sources:** [Source, binary, and behavioral compatibility](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/breaking-changes) · [Default interface evolution](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System.Threading;
using System.Threading.Tasks;

public interface IDocumentReader
{
    Task<string?> ReadAsync(string key, CancellationToken cancellationToken);
}
public interface IBatchDocumentReader : IDocumentReader
{
    Task<string?[]> ReadManyAsync(string[] keys, CancellationToken cancellationToken);
}
```

##### How this code relates to the answer

The old interface is unchanged, so old implementations remain valid. New consumers can require IBatchDocumentReader or negotiate it at a boundary and use a documented fallback. The new operation must define ordering, partial failure, limits, and cancellation before release. This example uses a new capability rather than pretending every old reader supports a stronger batch guarantee; test old binaries and semantic behavior separately.

#### Edge cases

Optional parameters can preserve source calls while a replaced signature breaks binaries; parameter renames affect named arguments.

#### Trade-offs

Keep low-cost compatibility adapters when useful; a major version signals a break but does not remove migration responsibility.

---

### 🔵 26.2 **(S)** What is semantic versioning?

#### Interview-ready answer

Semantic versioning communicates compatibility through major.minor.patch for a declared public API: major for incompatible changes, minor for compatible additions, patch for compatible fixes. It is a policy promise, not automatic enforcement. Pre-release and pre-1.0 expectations need explicit documentation.

#### Brief explanation

Compatibility has source, binary, behavioral, and data dimensions. Test old binaries as well as recompilation. Default interface members can help only when correct fallback semantics and target-runtime support exist. New capability interfaces/adapters are often safer for new guarantees. Deprecation needs a replacement, adoption evidence, and a published support window.

**Sources:** [Source, binary, and behavioral compatibility](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/breaking-changes) · [Default interface evolution](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions)

**Specification:** [Semantic Versioning 2.0.0](https://semver.org/).

#### Practical example

The explained code under question 26.1 in this section provides the relevant mechanism: The old interface is unchanged, so old implementations remain valid. New consumers can require IBatchDocumentReader or negotiate it at a boundary and use a documented fallback. The new operation must define ordering, partial failure, limits, and cancellation before release. This example uses a new capability rather than pretending every old reader supports a stronger batch guarantee; test old binaries and semantic behavior separately.

#### Follow-up questions and answers

##### 🟣 What counts as a breaking change?

Signature removal/change, new required members/constraints, changed defaults or failure semantics, incompatible payloads, and unsupported target removal can all break consumers. Even a bug fix may break relied-on behavior. Classify source, binary, behavior, and data separately.

#### Edge cases

Optional parameters can preserve source calls while a replaced signature breaks binaries; parameter renames affect named arguments.

#### Trade-offs

Keep low-cost compatibility adapters when useful; a major version signals a break but does not remove migration responsibility.

---

### 🔵 26.3 **(S)** How would you deprecate a public method?

#### Interview-ready answer

Ship the replacement and adapter first, mark Obsolete with actionable migration guidance, and keep behavior stable during the support window. Provide tooling/examples and remove only under the published breaking-release policy. Low-cost adapters may be worth retaining indefinitely.

#### Brief explanation

Compatibility has source, binary, behavioral, and data dimensions. Test old binaries as well as recompilation. Default interface members can help only when correct fallback semantics and target-runtime support exist. New capability interfaces/adapters are often safer for new guarantees. Deprecation needs a replacement, adoption evidence, and a published support window.

**Sources:** [Source, binary, and behavioral compatibility](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/breaking-changes) · [Default interface evolution](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions)

#### Practical example

The explained code under question 26.1 in this section provides the relevant mechanism: The old interface is unchanged, so old implementations remain valid. New consumers can require IBatchDocumentReader or negotiate it at a boundary and use a documented fallback. The new operation must define ordering, partial failure, limits, and cancellation before release. This example uses a new capability rather than pretending every old reader supports a stronger batch guarantee; test old binaries and semantic behavior separately.

#### Follow-up questions and answers

##### 🟣 How do you track adoption?

Combine source/package scans, build-warning reports, consumer feedback, and permitted telemetry. External usage cannot always be measured, so publish clear dates and maintain compatibility where removal cost exceeds benefit.

#### Edge cases

Optional parameters can preserve source calls while a replaced signature breaks binaries; parameter renames affect named arguments.

#### Trade-offs

Keep low-cost compatibility adapters when useful; a major version signals a break but does not remove migration responsibility.

---

### 🔵 26.4 **(S)** What is an adapter for a contract change? When would you use one?

#### Interview-ready answer

It maps the old API into the new implementation while preserving old observable semantics. Use it during migration to avoid duplicated business logic and immediate consumer changes. If semantics cannot be preserved, expose the incompatibility rather than silently approximating the old behavior.

#### Brief explanation

Translate shape and meaning at one boundary. A provider's amount units, statuses, exceptions, and cancellation behavior must map to the application's contract deliberately. A facade may simplify the workflow while an adapter changes the interface. Do not leak SDK DTOs into domain code or erase remote uncertainty behind a local-looking repository.

**Sources:** [Anti-corruption layer](https://learn.microsoft.com/en-us/azure/architecture/patterns/anti-corruption-layer)

#### Code example

Independent type-definition example; imports are included.

```csharp
using System;

public sealed record LegacyAddress(string? CountryCode, string? PostalCode);
public sealed record ShippingAddress(string Country, string PostalCode);
public static class AddressAdapter
{
    public static ShippingAddress Map(LegacyAddress input)
    {
        ArgumentNullException.ThrowIfNull(input);
        if (string.IsNullOrWhiteSpace(input.CountryCode) || string.IsNullOrWhiteSpace(input.PostalCode))
            throw new ArgumentException("Incomplete address", nameof(input));
        return new ShippingAddress(input.CountryCode.Trim().ToUpperInvariant(), input.PostalCode.Trim());
    }
}
```

##### How this code relates to the answer

The adapter translates a legacy payload into a local shape and rejects incomplete data. Normalization is explicit rather than allowing foreign formatting to spread through consumers. This is a boundary-mapping excerpt, not a complete postal validator; country-specific rules and provider failure translation need separate policy/tests. A facade would instead simplify a subsystem workflow, which is a different purpose.

#### Edge cases

Translation can be lossy; unsupported provider statuses need explicit handling and tests.

#### Trade-offs

Adapters isolate vendor change but add mapping and maintenance; keep them where semantics or independent evolution justify them.

---

### 🔵 26.5 **(S)** How do you evolve an abstract base class without breaking subclasses?

#### Interview-ready answer

Keep existing protected/public contracts, add virtual members only with correct defaults, and avoid changing hook order or construction behavior. Adding abstract requirements breaks concrete subclasses. Test old subclass binaries and document supported override protocols; a signature-compatible change can still be behaviorally breaking.

#### Brief explanation

Compatibility has source, binary, behavioral, and data dimensions. Test old binaries as well as recompilation. Default interface members can help only when correct fallback semantics and target-runtime support exist. New capability interfaces/adapters are often safer for new guarantees. Deprecation needs a replacement, adoption evidence, and a published support window.

**Sources:** [Source, binary, and behavioral compatibility](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/breaking-changes) · [Default interface evolution](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions)

#### Practical example

The explained code under question 26.1 in this section provides the relevant mechanism: The old interface is unchanged, so old implementations remain valid. New consumers can require IBatchDocumentReader or negotiate it at a boundary and use a documented fallback. The new operation must define ordering, partial failure, limits, and cancellation before release. This example uses a new capability rather than pretending every old reader supports a stronger batch guarantee; test old binaries and semantic behavior separately.

#### Edge cases

Optional parameters can preserve source calls while a replaced signature breaks binaries; parameter renames affect named arguments.

#### Trade-offs

Keep low-cost compatibility adapters when useful; a major version signals a break but does not remove migration responsibility.

---

### 🔵 26.6 **(S)** What's the difference between adding a virtual member and adding an abstract member?

#### Interview-ready answer

A virtual member provides a default so existing subclasses need not implement it; an abstract member adds a requirement that concrete subclasses must satisfy. Virtual additions can still create name conflicts or behavior changes if invoked unexpectedly. Evaluate compatibility beyond compilation.

#### Brief explanation

Compatibility has source, binary, behavioral, and data dimensions. Test old binaries as well as recompilation. Default interface members can help only when correct fallback semantics and target-runtime support exist. New capability interfaces/adapters are often safer for new guarantees. Deprecation needs a replacement, adoption evidence, and a published support window.

**Sources:** [Source, binary, and behavioral compatibility](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/breaking-changes) · [Default interface evolution](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions)

#### Practical example

The explained code under question 26.1 in this section provides the relevant mechanism: The old interface is unchanged, so old implementations remain valid. New consumers can require IBatchDocumentReader or negotiate it at a boundary and use a documented fallback. The new operation must define ordering, partial failure, limits, and cancellation before release. This example uses a new capability rather than pretending every old reader supports a stronger batch guarantee; test old binaries and semantic behavior separately.

#### Edge cases

Optional parameters can preserve source calls while a replaced signature breaks binaries; parameter renames affect named arguments.

#### Trade-offs

Keep low-cost compatibility adapters when useful; a major version signals a break but does not remove migration responsibility.

---

### 🔵 26.7 **(L)** What's your deprecation and migration policy for a public type?

#### Interview-ready answer

Define supported versions/targets, replacement guidance, adapter availability, warning stages, and removal criteria. Track consumers and test old binaries. Prefer predictable windows and automated migration over surprise breaks; communicate security-driven exceptions explicitly without silently changing the contract.

#### Brief explanation

A public/protected API is a long-lived semantic commitment. Specify construction, effects, ownership, thread safety, errors, cancellation, and versioning. Test realistic external implementations and old compiled consumers. Prefer narrow capabilities and adapters over exposing representation or undocumented lifecycle hooks.

**Sources:** [Source, binary, and behavioral compatibility](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/breaking-changes) · [Default interface evolution](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions)

#### Practical example

The explained code under question 26.1 in this section provides the relevant mechanism: The old interface is unchanged, so old implementations remain valid. New consumers can require IBatchDocumentReader or negotiate it at a boundary and use a documented fallback. The new operation must define ordering, partial failure, limits, and cancellation before release. This example uses a new capability rather than pretending every old reader supports a stronger batch guarantee; test old binaries and semantic behavior separately.

#### Edge cases

Adding overloads can create source ambiguity; changing defaults or hook order can break behavior without a CLR signature change.

#### Trade-offs

Small stable surfaces ease evolution; extensibility adds testing/support burden and should match actual consumer needs.

---

### Quick Revision

#### 30-second answer

Source compatibility means recompilation works; binary compatibility means old assemblies still bind; behavior and payloads need separate tests. SemVer communicates the public compatibility policy. Add correct virtual defaults rather than new abstract requirements, provide adapters and actionable deprecation, and track adoption before planned removal.

#### Common interview traps

- Optional parameters can preserve source calls while a replaced signature breaks binaries; parameter renames affect named arguments.
- Translation can be lossy; unsupported provider statuses need explicit handling and tests.
- Adding overloads can create source ambiguity; changing defaults or hook order can break behavior without a CLR signature change.

---

## 27. Ownership & Lifecycle Boundaries

### 🔵 27.1 **(S)** What is resource ownership?

#### Interview-ready answer

Ownership is the authority and responsibility to manage a resource's lifetime, including disposal and in-flight use. It is separate from merely holding a reference. Make one owner explicit and treat other users as borrowers unless transfer is part of the contract.

#### Brief explanation

Specify borrowed, owned, transferred, and retained references. The owner must wait for relevant asynchronous work before disposal, while borrowers must not end the shared resource's lifetime. Subscription tokens, leases, and operation-specific streams can be owned by a consumer even when the underlying provider is borrowed. Make this visible in documentation and scope structure.

**Sources:** [Dispose implementation and ownership](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/implementing-dispose)

#### Code example

Contract/coordinator excerpt. Requires Microsoft.Extensions.DependencyInjection and a registered scoped IScopedImport implementation; the host owns the container.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
using Microsoft.Extensions.DependencyInjection;

public interface IScopedImport
{
    Task RunAsync(CancellationToken cancellationToken);
}
public sealed class ImportCoordinator
{
    private readonly IServiceScopeFactory _scopes;
    public ImportCoordinator(IServiceScopeFactory scopes) =>
        _scopes = scopes ?? throw new ArgumentNullException(nameof(scopes));
    public async Task RunOnceAsync(CancellationToken cancellationToken)
    {
        await using var scope = _scopes.CreateAsyncScope();
        var import = scope.ServiceProvider.GetRequiredService<IScopedImport>();
        await import.RunAsync(cancellationToken);
    }
}
```

##### How this code relates to the answer

The long-lived coordinator stores only the scope factory, not a scoped worker. Each operation creates an owned async scope and awaits the worker before scope disposal, preventing ordinary scope escape. The container owns the resolved worker; the coordinator does not dispose it separately. Concurrent calls create separate scopes, while shutdown must still await/cancel outstanding operations.

#### Follow-up questions and answers

##### 🟣 How do you decide who disposes what?

The creator or explicit transferee normally owns cleanup; DI containers own instances they create under their lifetime rules. A wrapper disposes owned children but not borrowed dependencies. Define leaveOpen/transfer behavior and await completion before ending the scope.

#### Edge cases

Passing a disposable does not transfer ownership; a shared reference is not permission for multiple independent disposers.

#### Trade-offs

One explicit owner is simplest; reference-counted leases can support sharing but add synchronization and failure complexity.

---

### 🔵 27.2 **(S)** What is shared mutable state? Why is it dangerous?

#### Interview-ready answer

It is state that several execution paths can change or observe through aliases. Without a coherent synchronization protocol, callers can lose updates or observe broken multi-field invariants. Request-specific data in a singleton is particularly dangerous because synchronization does not fix the wrong sharing scope.

#### Brief explanation

Protect the entire invariant, not individual field operations. A concurrent collection or Interlocked counter cannot automatically make a multi-step read/check/write protocol atomic. Use a private lock, single owner, or immutable snapshots with coordinated writers. Avoid I/O/callbacks while holding locks and define reentrancy/disposal semantics.

**Sources:** [Locking and compound invariants](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/lock) · [Managed threading contracts](https://learn.microsoft.com/en-us/dotnet/standard/threading/managed-threading-best-practices)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;

public sealed class InventoryCounter
{
    private readonly object _gate = new();
    private int _available;
    public InventoryCounter(int available)
    {
        if (available < 0) throw new ArgumentOutOfRangeException(nameof(available));
        _available = available;
    }
    public bool TryReserve(int quantity)
    {
        if (quantity <= 0) throw new ArgumentOutOfRangeException(nameof(quantity));
        lock (_gate)
        {
            if (_available < quantity) return false;
            _available -= quantity;
            return true;
        }
    }
    public int Available { get { lock (_gate) return _available; } }
}
```

##### How this code relates to the answer

The entire check-and-decrement transition is under one private lock, and the getter follows the same protocol. With availability 10, two concurrent reservations of 7 cannot both succeed. This protects one in-process instance, not inventory across service replicas; distributed persistence still needs its own concurrency protocol. The lock contains no I/O/callbacks. A dedicated System.Threading.Lock is an option on .NET 9/C# 13+, but object locking keeps this example portable.

#### Edge cases

Request state should not be shared in a singleton even if a lock makes access race-free; scope is part of correctness.

#### Trade-offs

Locks are simple for short transitions; snapshots favor reads; partitioning reduces independent contention but complicates cross-key consistency.

---

### 🔵 27.3 **(S)** What is the difference between isolated and shared state?

#### Interview-ready answer

Isolated state has one owner or execution scope; shared state is visible to several consumers and requires a published coordination contract. Isolation simplifies correctness but may duplicate data/work. Sharing can improve reuse but introduces contention, lifetime, and consistency concerns.

#### Brief explanation

Protect the entire invariant, not individual field operations. A concurrent collection or Interlocked counter cannot automatically make a multi-step read/check/write protocol atomic. Use a private lock, single owner, or immutable snapshots with coordinated writers. Avoid I/O/callbacks while holding locks and define reentrancy/disposal semantics.

**Sources:** [Locking and compound invariants](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/lock) · [Managed threading contracts](https://learn.microsoft.com/en-us/dotnet/standard/threading/managed-threading-best-practices)

#### Practical example

The explained code under question 27.2 in this section provides the relevant mechanism: The entire check-and-decrement transition is under one private lock, and the getter follows the same protocol. With availability 10, two concurrent reservations of 7 cannot both succeed. This protects one in-process instance, not inventory across service replicas; distributed persistence still needs its own concurrency protocol. The lock contains no I/O/callbacks. A dedicated System.Threading.Lock is an option on .NET 9/C# 13+, but object locking keeps this example portable.

#### Follow-up questions and answers

##### 🟣 When would you pick each?

Use isolated state for request/unit-of-work data and mutable calculations. Share immutable configuration or deliberately synchronized caches. Partition mutable state by tenant/key when independence is real; do not split state whose invariant requires coordinated updates.

#### Edge cases

Request state should not be shared in a singleton even if a lock makes access race-free; scope is part of correctness.

#### Trade-offs

Locks are simple for short transitions; snapshots favor reads; partitioning reduces independent contention but complicates cross-key consistency.

---

### 🔵 27.4 **(S)** How do you design async contracts for a class?

#### Interview-ready answer

Return Task/`Task<T>` for owned asynchronous completion, define concurrency/reentrancy and disposal rules, and avoid unobserved fire-and-forget work. Distinguish CPU work from true async I/O. ValueTask is an optimization requiring a consumption contract, not a default replacement for Task.

#### Brief explanation

Async contracts describe completion, cancellation, effects, and lifetime. Await owned work before ending scopes, propagate tokens, and distinguish cancellation before/after irreversible effects. Do not use async void for application-owned operations. A remote timeout can leave an unknown outcome even when the local Task is canceled.

**Sources:** [Retry safety and failure boundaries](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry) · [Idempotent effects](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record ReserveRequest(string OperationKey, string Sku, int Quantity);
public enum ReservationOutcome { Accepted, Rejected, Unknown }
public sealed record ReservationResult(ReservationOutcome Outcome, string? ReservationId);
public interface IInventoryClient
{
    Task<ReservationResult> ReserveAsync(ReserveRequest request,
        DateTimeOffset deadline, CancellationToken cancellationToken);
    Task<ReservationResult> GetStatusAsync(string operationKey,
        DateTimeOffset deadline, CancellationToken cancellationToken);
}
```

##### How this code relates to the answer

The contract includes a stable logical operation key, deadline, cancellation, and an Unknown outcome. If a response is lost after reservation, callers reconcile by key or retry under the documented idempotency protocol rather than inventing a new operation. This is a contract excerpt, not an implemented transport: validation, authentication, bounded retries, key retention, and durable server deduplication must be implemented and tested by the adapter/server.

#### Follow-up questions and answers

##### 🟣 What about cancellation?

Accept and propagate CancellationToken, define cancellation before/after irreversible effects, and preserve cancellation exceptions rather than treating them as ordinary failures. Canceling a local wait does not prove a remote write rolled back; return or reconcile ambiguous outcomes.

#### Edge cases

Fire-and-forget work can use disposed scoped dependencies; ValueTask has stricter consumption rules than a reusable Task.

#### Trade-offs

Task is a clear default; specialized completion types and background queues need measured benefit and explicit ownership.

---

### 🔵 27.5 **(S)** What's the ownership model for a dependency that outlives its consumer?

#### Interview-ready answer

The longer-lived dependency is borrowed from its owner; the short-lived consumer must not dispose it. The consumer does own subscriptions, leases, and operation-specific resources it creates. Ensure callbacks do not retain the consumer after its scope ends.

#### Brief explanation

Specify borrowed, owned, transferred, and retained references. The owner must wait for relevant asynchronous work before disposal, while borrowers must not end the shared resource's lifetime. Subscription tokens, leases, and operation-specific streams can be owned by a consumer even when the underlying provider is borrowed. Make this visible in documentation and scope structure.

**Sources:** [Dispose implementation and ownership](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/implementing-dispose)

#### Practical example

The explained code under question 27.1 in this section provides the relevant mechanism: The long-lived coordinator stores only the scope factory, not a scoped worker. Each operation creates an owned async scope and awaits the worker before scope disposal, preventing ordinary scope escape. The container owns the resolved worker; the coordinator does not dispose it separately. Concurrent calls create separate scopes, while shutdown must still await/cancel outstanding operations.

#### Edge cases

Passing a disposable does not transfer ownership; a shared reference is not permission for multiple independent disposers.

#### Trade-offs

One explicit owner is simplest; reference-counted leases can support sharing but add synchronization and failure complexity.

---

### 🔵 27.6 **(L)** What's your rule for ownership across service boundaries?

#### Interview-ready answer

Each service owns its resources and domain state; callers exchange versioned data/commands rather than live object graphs. Define deadlines, cancellation limits, idempotency, and durable operation status. A remote caller cannot dispose another service's transaction by dropping a local reference.

#### Brief explanation

Model known success, known rejection, and unknown completion distinctly. Define deadlines, consistency, payload limits, retryability, authentication, and idempotency. Keep data contracts separate from live domain graphs. A local transaction cannot roll back a remote side effect; durable state/outbox/reconciliation must coordinate the workflow.

**Sources:** [Retry safety and failure boundaries](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry) · [Idempotent effects](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer)

#### Practical example

The explained code under question 27.4 in this section provides the relevant mechanism: The contract includes a stable logical operation key, deadline, cancellation, and an Unknown outcome. If a response is lost after reservation, callers reconcile by key or retry under the documented idempotency protocol rather than inventing a new operation. This is a contract excerpt, not an implemented transport: validation, authentication, bounded retries, key retention, and durable server deduplication must be implemented and tested by the adapter/server.

#### Edge cases

Canceling a wait does not prove server cancellation; retrying a write can duplicate effects without a stable logical key.

#### Trade-offs

Remote services centralize ownership but add latency/availability cost; local libraries avoid network failure but couple versions.

---

### Quick Revision

#### 30-second answer

Ownership defines who ends a resource lifetime, not who holds a reference. Keep one owner, explicit borrowing/transfer, and scopes that outlive awaited work. Isolate request state and synchronize intentional sharing. Async contracts must define cancellation and irreversible effects; across services, exchange durable operations/data rather than local ownership assumptions.

#### Common interview traps

- Passing a disposable does not transfer ownership; a shared reference is not permission for multiple independent disposers.
- Request state should not be shared in a singleton even if a lock makes access race-free; scope is part of correctness.
- Fire-and-forget work can use disposed scoped dependencies; ValueTask has stricter consumption rules than a reusable Task.
- Canceling a wait does not prove server cancellation; retrying a write can duplicate effects without a stable logical key.

---

## 28. Persistence & Object Models

### 🔵 28.1 **(S)** What is persistence ignorance?

#### Interview-ready answer

Domain behavior does not depend on storage mechanics or ORM APIs. It does not mean ignoring persistence realities such as concurrency and loading cost. Keep mapping in infrastructure and express domain rules independently, with application/persistence boundaries responsible for transactions and rehydration.

#### Brief explanation

Check actual mapping capabilities before exposing setters. EF Core supports backing fields and parameterized constructors for mapped scalar properties, while navigation binding and lazy proxies have constraints. Field materialization can bypass business mutation methods, so validate stored-state assumptions and integration-test rehydration. Separate models when persistence shape materially distorts the domain.

**Sources:** [EF Core constructor binding](https://learn.microsoft.com/en-us/ef/core/modeling/constructors) · [EF Core backing fields](https://learn.microsoft.com/en-us/ef/core/modeling/backing-field)

#### Code example

Entity/configuration excerpt requiring Microsoft.EntityFrameworkCore. The host supplies a DbContext/provider and applies AccountMapping; navigation/proxy mapping is not demonstrated.

```csharp
using System;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;

public sealed class Account
{
    public Guid Id { get; private set; }
    public string Name { get; private set; }
    public Account(Guid id, string name)
    {
        if (id == Guid.Empty) throw new ArgumentException("ID required", nameof(id));
        if (string.IsNullOrWhiteSpace(name)) throw new ArgumentException("Name required", nameof(name));
        (Id, Name) = (id, name);
    }
}
public sealed class AccountMapping : IEntityTypeConfiguration<Account>
{
    public void Configure(EntityTypeBuilder<Account> builder)
    {
        builder.HasKey(x => x.Id);
        builder.Property(x => x.Id).ValueGeneratedNever();
        builder.Property(x => x.Name).IsRequired().HasMaxLength(200);
    }
}
```

##### How this code relates to the answer

EF Core can bind id/name to mapped scalar properties and treat private setters as mapped writable properties. No public setter or parameterless constructor is introduced. ValueGeneratedNever matches the domain-owned nonempty ID policy. IsRequired/HasMaxLength are persistence constraints, not a complete whitespace/domain validator. Apply the configuration in a real DbContext and test materialization with the actual provider.

#### Follow-up questions and answers

##### 🟣 Why is it valuable?

Business tests can run without a database and provider changes affect adapters rather than entities. It also makes domain language clearer. The benefit must justify mapping overhead; simple CRUD can use a simpler persistence-oriented model intentionally.

#### Edge cases

Private setters do not prove loaded data is valid; legacy rows and partial graphs can violate assumptions.

#### Trade-offs

One model reduces mapping; separate models isolate evolution but add translation, allocation, and correctness work.

---

### 🔵 28.2 **(S)** How do ORMs constrain object design?

#### Interview-ready answer

They impose mapping, construction, navigation, proxy, and change-tracking requirements that vary by framework/version. Modern EF Core supports constructor binding, private setters, and backing fields, so public setters are not universally required. Lazy proxies and value-object mappings add specific constraints that need integration tests.

#### Brief explanation

Check actual mapping capabilities before exposing setters. EF Core supports backing fields and parameterized constructors for mapped scalar properties, while navigation binding and lazy proxies have constraints. Field materialization can bypass business mutation methods, so validate stored-state assumptions and integration-test rehydration. Separate models when persistence shape materially distorts the domain.

**Sources:** [EF Core constructor binding](https://learn.microsoft.com/en-us/ef/core/modeling/constructors) · [EF Core backing fields](https://learn.microsoft.com/en-us/ef/core/modeling/backing-field)

#### Practical example

The explained code under question 28.1 in this section provides the relevant mechanism: EF Core can bind id/name to mapped scalar properties and treat private setters as mapped writable properties. No public setter or parameterless constructor is introduced. ValueGeneratedNever matches the domain-owned nonempty ID policy. IsRequired/HasMaxLength are persistence constraints, not a complete whitespace/domain validator. Apply the configuration in a real DbContext and test materialization with the actual provider.

#### Follow-up questions and answers

##### 🟣 What do they force you to expose?

Not necessarily public mutation. EF Core can access configured fields/private setters and bind mapped scalar constructor parameters; navigation construction and proxy accessibility have limits. Check the actual provider rather than weakening all entities based on an outdated assumption.

#### Edge cases

Private setters do not prove loaded data is valid; legacy rows and partial graphs can violate assumptions.

#### Trade-offs

One model reduces mapping; separate models isolate evolution but add translation, allocation, and correctness work.

---

### 🔵 28.3 **(S)** Should the domain model be the same as the persistence model?

#### Interview-ready answer

It can be when mapping fits the domain cleanly and reduces duplication. Separate models when storage shape, legacy schema, loading, or framework requirements distort domain invariants. Evaluate mapping correctness, query cost, identity tracking, and maintenance; neither one-model nor two-model design is universally best.

#### Brief explanation

Check actual mapping capabilities before exposing setters. EF Core supports backing fields and parameterized constructors for mapped scalar properties, while navigation binding and lazy proxies have constraints. Field materialization can bypass business mutation methods, so validate stored-state assumptions and integration-test rehydration. Separate models when persistence shape materially distorts the domain.

**Sources:** [EF Core constructor binding](https://learn.microsoft.com/en-us/ef/core/modeling/constructors) · [EF Core backing fields](https://learn.microsoft.com/en-us/ef/core/modeling/backing-field)

#### Practical example

The explained code under question 28.1 in this section provides the relevant mechanism: EF Core can bind id/name to mapped scalar properties and treat private setters as mapped writable properties. No public setter or parameterless constructor is introduced. ValueGeneratedNever matches the domain-owned nonempty ID policy. IsRequired/HasMaxLength are persistence constraints, not a complete whitespace/domain validator. Apply the configuration in a real DbContext and test materialization with the actual provider.

#### Follow-up questions and answers

##### 🟣 What are the trade-offs?

One model reduces mapping but can leak ORM concerns and loading semantics. Separate models improve isolation but add translation, duplication, and rehydration risks. Keep query projections separate when full domain behavior is unnecessary and measure actual materialization cost.

#### Edge cases

Private setters do not prove loaded data is valid; legacy rows and partial graphs can violate assumptions.

#### Trade-offs

One model reduces mapping; separate models isolate evolution but add translation, allocation, and correctness work.

---

### 🔵 28.4 **(S)** How would you preserve invariants when deserializing?

#### Interview-ready answer

Treat external data as untrusted, deserialize to DTOs, validate, and construct through domain factories. A custom converter can delegate to the same factory when direct domain serialization is intentional. Test missing/null/invalid fields and cross-field rules; generated property assignment alone does not prove validity.

#### Brief explanation

Treat deserialization as a trust boundary. DTOs can represent missing/invalid data; mapping must reject it before creating a domain value. A converter should delegate to the same validated factory rather than duplicate rules. System.Text.Json constructor/member support differs by runtime and reflection/source-generation mode, so test the actual configuration.

**Sources:** [System.Text.Json immutable construction](https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/immutability)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Text.Json;

public sealed record CustomerDto(string? Name);
public sealed class Customer
{
    public string Name { get; }
    public Customer(string name)
    {
        if (string.IsNullOrWhiteSpace(name)) throw new ArgumentException("Name required", nameof(name));
        Name = name.Trim();
    }
}
public static class CustomerBoundary
{
    public static Customer Parse(string json)
    {
        ArgumentNullException.ThrowIfNull(json);
        var dto = JsonSerializer.Deserialize<CustomerDto>(json)
            ?? throw new JsonException("Customer payload required");
        if (string.IsNullOrWhiteSpace(dto.Name)) throw new JsonException("Name required");
        return new Customer(dto.Name);
    }
}
```

##### How this code relates to the answer

JSON first becomes a DTO that can represent missing/null data. The boundary rejects it before constructing Customer, whose constructor independently preserves its invariant. Valid names are normalized once by the domain owner. Malformed JSON propagates JsonException; missing/blank Name produces a boundary error. For ORM rehydration, use the same validated construction semantics or supported mapping and integration tests rather than exposing public setters.

#### Follow-up questions and answers

##### 🟣 What if the ORM needs a parameterless constructor?

Use a restricted materialization constructor only if the ORM needs it, keep application construction validated, and test loaded-state validity. Constructor binding may avoid it for mapped scalar values. If the framework cannot support the model safely, use a separate persistence representation.

#### Edge cases

A constructor is not universally bypassed; do not generalize one serializer's behavior to all frameworks.

#### Trade-offs

DTO mapping is explicit and decoupled; direct converters can reduce layers but couple wire representation to domain evolution.

---

### 🔵 28.5 **(S)** How would you map a domain model with private setters?

#### Interview-ready answer

Configure properties/fields with the ORM's supported mapping API and use constructor binding where appropriate. EF Core can treat private-set properties as mapped properties and access backing fields. Keep configuration outside the domain and test round-trip/concurrency behavior with the real provider.

#### Brief explanation

Check actual mapping capabilities before exposing setters. EF Core supports backing fields and parameterized constructors for mapped scalar properties, while navigation binding and lazy proxies have constraints. Field materialization can bypass business mutation methods, so validate stored-state assumptions and integration-test rehydration. Separate models when persistence shape materially distorts the domain.

**Sources:** [EF Core constructor binding](https://learn.microsoft.com/en-us/ef/core/modeling/constructors) · [EF Core backing fields](https://learn.microsoft.com/en-us/ef/core/modeling/backing-field)

#### Practical example

The explained code under question 28.1 in this section provides the relevant mechanism: EF Core can bind id/name to mapped scalar properties and treat private setters as mapped writable properties. No public setter or parameterless constructor is introduced. ValueGeneratedNever matches the domain-owned nonempty ID policy. IsRequired/HasMaxLength are persistence constraints, not a complete whitespace/domain validator. Apply the configuration in a real DbContext and test materialization with the actual provider.

#### Edge cases

Private setters do not prove loaded data is valid; legacy rows and partial graphs can violate assumptions.

#### Trade-offs

One model reduces mapping; separate models isolate evolution but add translation, allocation, and correctness work.

---

### 🔵 28.6 **(S)** When would you use a separate persistence model?

#### Interview-ready answer

When a legacy schema, proxy requirements, partial loading, or storage-specific shape would weaken domain invariants or contaminate the core. Use explicit mapping and rehydration validation. Do not add a second model merely to satisfy a diagram if the existing mapping is already clean.

#### Brief explanation

Check actual mapping capabilities before exposing setters. EF Core supports backing fields and parameterized constructors for mapped scalar properties, while navigation binding and lazy proxies have constraints. Field materialization can bypass business mutation methods, so validate stored-state assumptions and integration-test rehydration. Separate models when persistence shape materially distorts the domain.

**Sources:** [EF Core constructor binding](https://learn.microsoft.com/en-us/ef/core/modeling/constructors) · [EF Core backing fields](https://learn.microsoft.com/en-us/ef/core/modeling/backing-field)

#### Practical example

The explained code under question 28.1 in this section provides the relevant mechanism: EF Core can bind id/name to mapped scalar properties and treat private setters as mapped writable properties. No public setter or parameterless constructor is introduced. ValueGeneratedNever matches the domain-owned nonempty ID policy. IsRequired/HasMaxLength are persistence constraints, not a complete whitespace/domain validator. Apply the configuration in a real DbContext and test materialization with the actual provider.

#### Edge cases

Private setters do not prove loaded data is valid; legacy rows and partial graphs can violate assumptions.

#### Trade-offs

One model reduces mapping; separate models isolate evolution but add translation, allocation, and correctness work.

---

### 🔵 28.7 **(L)** What's your rule for domain vs persistence models in a codebase?

#### Interview-ready answer

Choose per module based on domain complexity and mapping friction. Keep core rules free of storage APIs, allow one model where it fits, and separate when correctness or independent evolution requires it. Standardize mapping tests and ownership rather than imposing universal duplication.

#### Brief explanation

Check actual mapping capabilities before exposing setters. EF Core supports backing fields and parameterized constructors for mapped scalar properties, while navigation binding and lazy proxies have constraints. Field materialization can bypass business mutation methods, so validate stored-state assumptions and integration-test rehydration. Separate models when persistence shape materially distorts the domain.

**Sources:** [EF Core constructor binding](https://learn.microsoft.com/en-us/ef/core/modeling/constructors) · [EF Core backing fields](https://learn.microsoft.com/en-us/ef/core/modeling/backing-field)

#### Practical example

The explained code under question 28.1 in this section provides the relevant mechanism: EF Core can bind id/name to mapped scalar properties and treat private setters as mapped writable properties. No public setter or parameterless constructor is introduced. ValueGeneratedNever matches the domain-owned nonempty ID policy. IsRequired/HasMaxLength are persistence constraints, not a complete whitespace/domain validator. Apply the configuration in a real DbContext and test materialization with the actual provider.

#### Edge cases

Private setters do not prove loaded data is valid; legacy rows and partial graphs can violate assumptions.

#### Trade-offs

One model reduces mapping; separate models isolate evolution but add translation, allocation, and correctness work.

---

### Quick Revision

#### 30-second answer

Persistence ignorance keeps business behavior independent of storage APIs without ignoring concurrency/loading realities. Check ORM constructor/private-field support before adding public setters. Use one model when mapping fits and separate persistence models when it distorts invariants. Validate rehydration and test real-provider round trips, projections, and concurrency.

#### Common interview traps

- Private setters do not prove loaded data is valid; legacy rows and partial graphs can violate assumptions.
- A constructor is not universally bypassed; do not generalize one serializer's behavior to all frameworks.

---

## 29. Evaluating OOP Designs

### 🔵 29.1 **(S)** What makes a design changeable?

#### Interview-ready answer

Changes remain local because responsibilities, contracts, and ownership align with actual variation. Stable seams and tests support safe replacement. More interfaces do not automatically increase changeability; measure a realistic change and the number of consumers, tests, and deployments it touches.

#### Brief explanation

Evaluate one real workflow, one failure path, and one likely change. Ask which invariant, variation, ownership, or compatibility boundary each type protects. Use change history, dependency graphs, test setup, and operational evidence. Metrics are prompts for investigation, not proof that a design must be split or generalized.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Edge cases

A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

#### Trade-offs

Prefer the simplest design meeting constraints, with reversible seams and measured optimized kernels.

---

### 🔵 29.2 **(S)** What makes a design understandable?

#### Interview-ready answer

Meaningful names, explicit workflows/effects, cohesive types, and a small number of purposeful boundaries let readers predict behavior. Hidden lookup, deep override chains, and pass-through layers increase cognitive load. A design should explain one use case without requiring navigation through dozens of incidental types.

#### Brief explanation

Evaluate one real workflow, one failure path, and one likely change. Ask which invariant, variation, ownership, or compatibility boundary each type protects. Use change history, dependency graphs, test setup, and operational evidence. Metrics are prompts for investigation, not proof that a design must be split or generalized.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Edge cases

A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

#### Trade-offs

Prefer the simplest design meeting constraints, with reversible seams and measured optimized kernels.

---

### 🔵 29.3 **(S)** What makes a design testable?

#### Interview-ready answer

Its meaningful behavior can be exercised deterministically with controlled effects and valid state. Use pure policies, explicit dependencies, and stable observable outcomes. Keep integration tests for provider semantics and avoid mistaking a large mock graph for good isolation.

#### Brief explanation

Test a stable behavior with realistic domain inputs and controlled external effects. Pure rules should usually run with real collaborators, while gateways/clocks can use focused doubles. Contract tests validate interchangeable implementations and integration tests validate provider semantics. Assertions on private helper calls are fragile unless the interaction itself is the promised effect.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Code example

Independent xUnit test excerpt. Requires an xUnit test project/package; no database or external collaborator is involved.

```csharp
using System;
using Xunit;

public static class InvoiceRules
{
    public static decimal Net(decimal subtotal, decimal discount)
    {
        if (subtotal < 0 || discount < 0 || discount > subtotal)
            throw new ArgumentOutOfRangeException(nameof(discount));
        return subtotal - discount;
    }
}
public sealed class InvoiceRulesTests
{
    [Fact]
    public void Net_applies_a_valid_discount() => Assert.Equal(900m, InvoiceRules.Net(1000m, 100m));
    [Fact]
    public void Net_rejects_discount_above_subtotal() =>
        Assert.Throws<ArgumentOutOfRangeException>(() => InvoiceRules.Net(100m, 101m));
}
```

##### How this code relates to the answer

The tests assert business outcomes and rejection boundaries using real values, not private helper calls. Internal refactoring can preserve these expectations without rewriting mocks. The exception parameter is a compact example choice; a production API can distinguish invalid subtotal from discount more precisely. This test excerpt requires xUnit and has not been executed.

#### Edge cases

A fake repository does not reproduce database transactions/collation; passing unit tests does not prove integration correctness.

#### Trade-offs

Favor behavioral tests over internal call-graph mocks; retain interaction assertions for meaningful boundary effects.

---

### 🔵 29.4 **(S)** What is the runtime and operational cost of an abstraction?

#### Interview-ready answer

It may add dispatch, allocation, copying, reflection, configuration, startup work, and diagnostic indirection. A remote abstraction adds latency, retries, partial failure, and operational ownership. Costs can be negligible or substantial; profile and review deployment/incident paths instead of assuming all interfaces are expensive.

#### Brief explanation

Evaluate one real workflow, one failure path, and one likely change. Ask which invariant, variation, ownership, or compatibility boundary each type protects. Use change history, dependency graphs, test setup, and operational evidence. Metrics are prompts for investigation, not proof that a design must be split or generalized.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Edge cases

A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

#### Trade-offs

Prefer the simplest design meeting constraints, with reversible seams and measured optimized kernels.

---

### 🔵 29.5 **(S)** How would you evaluate a design without running it?

#### Interview-ready answer

Trace representative success/failure/change scenarios, inspect dependency direction and invariants, and review ownership/concurrency/compatibility contracts. Static review can expose risks but cannot prove latency or runtime correctness. Identify what must be tested or measured before approval.

#### Brief explanation

Evaluate one real workflow, one failure path, and one likely change. Ask which invariant, variation, ownership, or compatibility boundary each type protects. Use change history, dependency graphs, test setup, and operational evidence. Metrics are prompts for investigation, not proof that a design must be split or generalized.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Follow-up questions and answers

##### 🟣 What questions would you ask the author?

Ask who owns state/resources, what can fail after a side effect, what changes independently, how unknown inputs are handled, and how a new implementation/version is introduced. Request one concrete workflow and one failure path rather than only a class diagram.

#### Edge cases

A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

#### Trade-offs

Prefer the simplest design meeting constraints, with reversible seams and measured optimized kernels.

---

### 🔵 29.6 **(S)** What are the signals of an over-engineered design?

#### Interview-ready answer

Unused extension points, generic frameworks for one use case, pass-through interfaces, and excessive navigation suggest cost without benefit. Validate against real variation and change history. A complex domain can justify complex modeling, so do not equate many types with over-engineering automatically.

#### Brief explanation

Evaluate one real workflow, one failure path, and one likely change. Ask which invariant, variation, ownership, or compatibility boundary each type protects. Use change history, dependency graphs, test setup, and operational evidence. Metrics are prompts for investigation, not proof that a design must be split or generalized.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Follow-up questions and answers

##### 🟣 What about an under-engineered one?

Duplicated rules, invalid public mutation, hidden global state, unsafe casts, and no recovery/ownership protocol indicate missing boundaries. The fix is the smallest meaningful structure protecting correctness, not necessarily a complete architecture framework.

#### Edge cases

A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

#### Trade-offs

Prefer the simplest design meeting constraints, with reversible seams and measured optimized kernels.

---

### 🔵 29.7 **(L)** How do you balance changeability, understandability, and performance?

#### Interview-ready answer

Use explicit constraints and representative scenarios, choose a simple baseline, and protect genuine variation/effects. Measure performance before adding complexity and document trade-offs. Prefer reversible decisions and focused optimizations over universal abstraction or premature low-level tuning.

#### Brief explanation

Evaluate one real workflow, one failure path, and one likely change. Ask which invariant, variation, ownership, or compatibility boundary each type protects. Use change history, dependency graphs, test setup, and operational evidence. Metrics are prompts for investigation, not proof that a design must be split or generalized.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Edge cases

A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

#### Trade-offs

Prefer the simplest design meeting constraints, with reversible seams and measured optimized kernels.

---

### 🔵 29.8 **(A)** How do you evaluate an object model across a large system?

#### Interview-ready answer

Assess context/module boundaries, shared-model coupling, dependency cycles, ownership, consistency, and extension/versioning surfaces. Trace cross-team changes and incidents, not just individual class quality. Use architecture tests and operational evidence, with exceptions owned and reviewed rather than a single rigid score.

#### Brief explanation

Automate critical structural rules and keep human review for semantics. Assign public-contract owners, record decisions/exceptions, and ratchet legacy violations rather than blocking all work. Track source references and runtime/data coupling separately. Let teams choose internal implementations while standardizing cross-team guarantees.

**Sources:** [Traditional layers and Clean dependency direction](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)

#### Edge cases

A reference-only test can miss type/member coupling or shared-database access; prove rules with deliberate violating fixtures.

#### Trade-offs

Guardrails scale consistency; overly broad central approval and stylistic tests create noise and reduce useful autonomy.

---

### Quick Revision

#### 30-second answer

Evaluate changeability, understandability, testability, and cost with one real workflow, failure path, and likely change. Inspect ownership, invariants, dependencies, and compatibility. Metrics and diagrams identify risks but do not prove runtime behavior. Prefer the simplest design meeting constraints and justify specialized complexity with tests and measured operational evidence.

#### Common interview traps

- A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.
- A fake repository does not reproduce database transactions/collation; passing unit tests does not prove integration correctness.
- A reference-only test can miss type/member coupling or shared-database access; prove rules with deliberate violating fixtures.

---

## 30. Limits of OOP

### 🔵 30.1 **(S)** When is procedural design better than OOP?

#### Interview-ready answer

For short linear workflows, scripts, and operations with little enduring state or variation, explicit functions can be clearer than object graphs. Keep effects and validation visible. Procedural design can still be modular and testable; a function is not inherently inferior to a class.

#### Brief explanation

Match style to the problem: objects for identity/lifecycle, pure functions for calculations, data-oriented layouts for bulk kernels, and direct procedural code for simple sequencing. Combine them behind explicit conversion/ownership boundaries. Evaluate clarity and constraints using a representative slice rather than choosing by ideology.

**Sources:** [C# object-oriented techniques](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/)

#### Edge cases

Pure functions do not eliminate external effects; data-oriented kernels still need domain validation at entry.

#### Trade-offs

A mixed design can be pragmatic if each boundary has a purpose; unnecessary model conversion can outweigh the benefit.

---

### 🔵 30.2 **(S)** When is functional design better than OOP?

#### Interview-ready answer

For deterministic transformations, calculations, and concurrency-friendly immutable processing, pure functions reduce hidden state and simplify composition/testing. External effects still need ownership and coordination. A functional core with an OO imperative shell often fits application services well.

#### Brief explanation

Match style to the problem: objects for identity/lifecycle, pure functions for calculations, data-oriented layouts for bulk kernels, and direct procedural code for simple sequencing. Combine them behind explicit conversion/ownership boundaries. Evaluate clarity and constraints using a representative slice rather than choosing by ideology.

**Sources:** [C# object-oriented techniques](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/)

#### Edge cases

Pure functions do not eliminate external effects; data-oriented kernels still need domain validation at entry.

#### Trade-offs

A mixed design can be pragmatic if each boundary has a purpose; unnecessary model conversion can outweigh the benefit.

---

### 🔵 30.3 **(S)** When is data-oriented design better?

#### Interview-ready answer

For bulk homogeneous computation where layout, locality, vectorization, and predictable iteration dominate, arrays/columns can outperform pointer-heavy object graphs. Keep a clear boundary between the optimized kernel and domain contracts. Choose from profiles and workload shape, not paradigm preference.

#### Brief explanation

Measure allocation stacks, survival/live-set size, dispatch/inlining, locality, and contention on representative workloads. Optimize algorithms and layout before broad object-model changes. Structs can improve inline storage but introduce copying/boxing; pools can retain memory and require reliable reset. Compare end-to-end throughput and tail latency, not only a microbenchmark.

**Sources:** [Boxing and unboxing](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/types/boxing-and-unboxing)

#### Edge cases

Value types are not universally stack-allocated; they can be inline in heap objects/arrays or boxed. No fixed size threshold is a language law.

#### Trade-offs

Keep a clear API around an optimized kernel and add regression benchmarks to justify specialized complexity.

---

### 🔵 30.4 **(S)** What are the limits of inheritance?

#### Interview-ready answer

It binds one class hierarchy to shared representation and lifecycle, can mix variation axes, and requires behavioral substitutability. It cannot model every capability combination cleanly. Composition and explicit data cases are alternatives when specialization is not the real relationship.

#### Brief explanation

Treat independent policies as collaborators with explicit ownership. A pricing policy can vary without changing gateway or notification behavior. Assemble them at the root and keep the workflow visible. Delegation forwards calls but does not automatically mean exclusive ownership; a shared injected provider remains borrowed unless the contract transfers lifetime responsibility.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;

public interface IDiscountPolicy
{
    decimal Calculate(decimal subtotal);
}
public sealed class PercentageDiscount : IDiscountPolicy
{
    private readonly decimal _rate;
    public PercentageDiscount(decimal rate)
    {
        if (rate < 0 || rate > 1) throw new ArgumentOutOfRangeException(nameof(rate));
        _rate = rate;
    }
    public decimal Calculate(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        return subtotal * _rate;
    }
}
public sealed class PricingService
{
    private readonly IDiscountPolicy _discount;
    public PricingService(IDiscountPolicy discount) =>
        _discount = discount ?? throw new ArgumentNullException(nameof(discount));
    public decimal Net(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        decimal discount = _discount.Calculate(subtotal);
        if (discount < 0 || discount > subtotal)
            throw new InvalidOperationException("Policy violated discount contract");
        return subtotal - discount;
    }
}
```

##### How this code relates to the answer

PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Follow-up questions and answers

##### 🟣 What about interfaces?

They express capabilities but do not prove semantics, ownership, or remote consistency. Too many provider-shaped interfaces add navigation and compatibility burden. A good interface must document behavior and be tested across implementations.

##### 🟣 What about encapsulation?

It protects ordinary access paths, not malicious reflection/unsafe code or distributed invariants by itself. It can also hide essential effects if the contract is misleading. Combine it with boundary validation, persistence concurrency, and honest documentation.

#### Edge cases

Avoid a collaborator for every trivial helper; fragmented pass-through objects can be harder to maintain than a cohesive concrete class.

#### Trade-offs

Composition improves independent variation/testing; stable framework lifecycle inheritance can still be appropriate.

---

### 🔵 30.5 **(S)** When would you choose simple concrete types over abstraction?

#### Interview-ready answer

When there is no meaningful independent variation, external effect, or compatibility boundary and concrete code remains clear. Keep an extraction path and tests. Do not introduce an interface for every DTO/value simply because another layer uses interfaces.

#### Brief explanation

Evaluate one real workflow, one failure path, and one likely change. Ask which invariant, variation, ownership, or compatibility boundary each type protects. Use change history, dependency graphs, test setup, and operational evidence. Metrics are prompts for investigation, not proof that a design must be split or generalized.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Edge cases

A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

#### Trade-offs

Prefer the simplest design meeting constraints, with reversible seams and measured optimized kernels.

---

### 🔵 30.6 **(S)** A high-throughput component would be simpler as a data pipeline. Would you keep the object model?

#### Interview-ready answer

Not if the object graph adds no needed identity/invariant/lifecycle semantics. Use a data pipeline for the kernel and preserve a small boundary API for validation/ownership. Verify equivalent behavior and representative performance; avoid spreading specialized storage decisions through the entire application.

#### Brief explanation

Match style to the problem: objects for identity/lifecycle, pure functions for calculations, data-oriented layouts for bulk kernels, and direct procedural code for simple sequencing. Combine them behind explicit conversion/ownership boundaries. Evaluate clarity and constraints using a representative slice rather than choosing by ideology.

**Sources:** [C# object-oriented techniques](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/)

#### Edge cases

Pure functions do not eliminate external effects; data-oriented kernels still need domain validation at entry.

#### Trade-offs

A mixed design can be pragmatic if each boundary has a purpose; unnecessary model conversion can outweigh the benefit.

---

### 🔵 30.7 **(L)** How do you decide when to stop abstracting?

#### Interview-ready answer

Stop when another layer does not reduce consumer knowledge, isolate a real change, or protect a correctness boundary. Compare the direct implementation and a realistic extension. Favor understandable workflows and reversible seams over hypothetical universal reuse.

#### Brief explanation

Evaluate one real workflow, one failure path, and one likely change. Ask which invariant, variation, ownership, or compatibility boundary each type protects. Use change history, dependency graphs, test setup, and operational evidence. Metrics are prompts for investigation, not proof that a design must be split or generalized.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Edge cases

A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

#### Trade-offs

Prefer the simplest design meeting constraints, with reversible seams and measured optimized kernels.

---

### 🔵 30.8 **(A)** How do you choose between paradigms for a system?

#### Interview-ready answer

Match the dominant workload and domain: OO for identity/lifecycle, functional for transformations, data-oriented for bulk performance, procedural for simple orchestration. Combine deliberately at boundaries with shared ownership/error conventions. Validate with a representative slice rather than choosing from team ideology.

#### Brief explanation

Match style to the problem: objects for identity/lifecycle, pure functions for calculations, data-oriented layouts for bulk kernels, and direct procedural code for simple sequencing. Combine them behind explicit conversion/ownership boundaries. Evaluate clarity and constraints using a representative slice rather than choosing by ideology.

**Sources:** [C# object-oriented techniques](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/)

#### Edge cases

Pure functions do not eliminate external effects; data-oriented kernels still need domain validation at entry.

#### Trade-offs

A mixed design can be pragmatic if each boundary has a purpose; unnecessary model conversion can outweigh the benefit.

---

### Quick Revision

#### 30-second answer

Use objects for identity, invariants, and lifecycle; functions for deterministic transformations; procedural code for simple sequencing; data-oriented layouts for bulk kernels. Inheritance and interfaces have semantic limits. Stop abstracting when another layer adds no useful boundary, and keep optimized pipelines behind clear validation/ownership contracts.

#### Common interview traps

- Pure functions do not eliminate external effects; data-oriented kernels still need domain validation at entry.
- Value types are not universally stack-allocated; they can be inline in heap objects/arrays or boxed. No fixed size threshold is a language law.
- Avoid a collaborator for every trivial helper; fragmented pass-through objects can be harder to maintain than a cohesive concrete class.
- A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

---

## 31. Mapping Object Models to Architecture

### 🔵 31.1 **(S)** What is a bounded context?

#### Interview-ready answer

A bounded context is the boundary within which a domain model and language have a consistent meaning. It is not automatically one process or microservice. Ordering and Support can both use Customer with different rules and attributes, even when deployed together.

#### Brief explanation

Meaning is local to a bounded context. Customer in Billing can have different rules from Customer in Support while sharing a stable external identity. Exchange versioned contracts and translate into local models. A small shared kernel requires genuine common semantics and joint governance, not just duplicate property names.

**Sources:** [Bounded contexts and domain analysis](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/domain-analysis)

#### Follow-up questions and answers

##### 🟣 How does it relate to an object model?

The object model expresses the rules and vocabulary of one context. Do not force a universal Customer class across contexts with different meanings. Translate through explicit contracts while sharing identity only where the business relationship requires it.

#### Edge cases

One deployment can contain several contexts; one context can span deployments. A shared DTO is not automatically a shared domain model.

#### Trade-offs

Duplicate small context-specific models can preserve autonomy; sharing saves code but couples evolution and meaning.

---

### 🔵 31.2 **(S)** What is a module? What is a change boundary?

#### Interview-ready answer

A module groups cohesive behavior behind a controlled public surface. A change boundary is the region expected to evolve together without forcing unrelated consumers to change. Align modules with business capabilities and ownership, not only technical folders. Assembly boundaries can help enforce the design but do not create cohesion automatically.

#### Brief explanation

Distinguish compile-time references, runtime calls, data ownership, and deployment coupling. Core policy can own a port while infrastructure implements it and the host wires it. A clean source graph can still have shared tables or synchronous release coupling. Trace real change/failure scenarios and enforce the rules that protect meaningful boundaries.

**Sources:** [Traditional layers and Clean dependency direction](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)

#### Edge cases

Interfaces do not erase semantic coupling; namespaces alone do not enforce isolation.

#### Trade-offs

Use project/module boundaries proportionate to complexity, not mandatory projects for every concern.

---

### 🔵 31.3 **(S)** How do you separate business rules from application orchestration?

#### Interview-ready answer

Business rules decide valid states and outcomes; application orchestration loads data, invokes rules, calls ports, and coordinates persistence/recovery. Keep domain decisions in entities/value objects/policies and effects in adapters. A thin handler can coordinate several steps without becoming the owner of every rule.

#### Brief explanation

Keep local business decisions with the state/invariant owner. Application handlers coordinate loading, persistence, and external effects; infrastructure adapters translate mechanisms. A domain service handles a meaningful rule that spans concepts without a natural single owner. Simple CRUD can deliberately use transaction scripts without pretending to be a rich domain model.

**Sources:** [Domain models and invariants](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.Linq;

public sealed class OrderLine
{
    public string Sku { get; }
    public int Quantity { get; }
    public decimal UnitPrice { get; }
    public OrderLine(string sku, int quantity, decimal unitPrice)
    {
        if (string.IsNullOrWhiteSpace(sku)) throw new ArgumentException("SKU required", nameof(sku));
        if (quantity <= 0) throw new ArgumentOutOfRangeException(nameof(quantity));
        if (unitPrice < 0) throw new ArgumentOutOfRangeException(nameof(unitPrice));
        (Sku, Quantity, UnitPrice) = (sku, quantity, unitPrice);
    }
}
public sealed class Order
{
    private readonly List<OrderLine> _lines = new();
    private readonly ReadOnlyCollection<OrderLine> _view;
    public Guid Id { get; }
    public bool IsConfirmed { get; private set; }
    public IReadOnlyList<OrderLine> Lines => _view;
    public decimal Total => _lines.Sum(x => x.UnitPrice * x.Quantity);
    public Order(Guid id)
    {
        if (id == Guid.Empty) throw new ArgumentException("ID required", nameof(id));
        Id = id;
        _view = _lines.AsReadOnly();
    }
    public void AddLine(OrderLine line)
    {
        ArgumentNullException.ThrowIfNull(line);
        if (IsConfirmed) throw new InvalidOperationException("Order already confirmed");
        _lines.Add(line);
    }
    public void Confirm()
    {
        if (IsConfirmed) throw new InvalidOperationException("Order already confirmed");
        if (_lines.Count == 0) throw new InvalidOperationException("At least one line required");
        IsConfirmed = true;
    }
}
```

##### How this code relates to the answer

OrderLine validates before assignment and exposes immutable values. Order owns membership and exposes a wrapper rather than the List itself. AddLine rejects mutation after confirmation; Confirm validates the cross-field state before committing. A line with quantity 2 and unit price 125 contributes 250 to Total. The view is live, not a snapshot, and the type assumes externally serialized use; persistence concurrency and multi-currency rules are outside this example.

#### Follow-up questions and answers

##### 🟣 Where do they belong?

Local invariants belong in their entity/aggregate owner; cross-concept decisions can belong in a domain service. Use-case sequencing belongs in application handlers; SQL/HTTP/serialization belongs in infrastructure. Query projections can bypass rich domain construction when no domain transition is performed.

#### Edge cases

Moving every rule into entities can wrongly pull HTTP/database work into the domain; data-only DTOs are not automatically a smell.

#### Trade-offs

Use rich modeling for complex rules and simpler data/functions for simple workflows; avoid dogmatic uniformity.

---

### 🔵 31.4 **(S)** How do team ownership boundaries influence object design?

#### Interview-ready answer

They identify independently changing policies and contracts. A shared object owned by several teams can force coordinated releases and ambiguous responsibility. Align module/context APIs with ownership while preserving business consistency; do not split one atomic invariant solely because the organization chart has two teams.

#### Brief explanation

Meaning is local to a bounded context. Customer in Billing can have different rules from Customer in Support while sharing a stable external identity. Exchange versioned contracts and translate into local models. A small shared kernel requires genuine common semantics and joint governance, not just duplicate property names.

**Sources:** [Bounded contexts and domain analysis](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/domain-analysis)

#### Edge cases

One deployment can contain several contexts; one context can span deployments. A shared DTO is not automatically a shared domain model.

#### Trade-offs

Duplicate small context-specific models can preserve autonomy; sharing saves code but couples evolution and meaning.

---

### 🔵 31.5 **(S)** What is an anti-corruption layer?

#### Interview-ready answer

It translates an external or legacy model into the local context's language and semantics. It protects the domain from vendor statuses, units, errors, and workflows. It is more than renaming fields: preserve essential failure/consistency facts while preventing foreign concepts from becoming local rules.

#### Brief explanation

Translate shape and meaning at one boundary. A provider's amount units, statuses, exceptions, and cancellation behavior must map to the application's contract deliberately. A facade may simplify the workflow while an adapter changes the interface. Do not leak SDK DTOs into domain code or erase remote uncertainty behind a local-looking repository.

**Sources:** [Anti-corruption layer](https://learn.microsoft.com/en-us/azure/architecture/patterns/anti-corruption-layer)

#### Code example

Independent type-definition example; imports are included.

```csharp
using System;

public sealed record LegacyAddress(string? CountryCode, string? PostalCode);
public sealed record ShippingAddress(string Country, string PostalCode);
public static class AddressAdapter
{
    public static ShippingAddress Map(LegacyAddress input)
    {
        ArgumentNullException.ThrowIfNull(input);
        if (string.IsNullOrWhiteSpace(input.CountryCode) || string.IsNullOrWhiteSpace(input.PostalCode))
            throw new ArgumentException("Incomplete address", nameof(input));
        return new ShippingAddress(input.CountryCode.Trim().ToUpperInvariant(), input.PostalCode.Trim());
    }
}
```

##### How this code relates to the answer

The adapter translates a legacy payload into a local shape and rejects incomplete data. Normalization is explicit rather than allowing foreign formatting to spread through consumers. This is a boundary-mapping excerpt, not a complete postal validator; country-specific rules and provider failure translation need separate policy/tests. A facade would instead simplify a subsystem workflow, which is a different purpose.

#### Follow-up questions and answers

##### 🟣 When would you use one?

When integrating a legacy system or another context with materially different meanings or evolution pressures. A simple compatible DTO mapping may suffice for a thin integration. Add the layer where semantic isolation justifies its maintenance and operational cost.

#### Edge cases

Translation can be lossy; unsupported provider statuses need explicit handling and tests.

#### Trade-offs

Adapters isolate vendor change but add mapping and maintenance; keep them where semantics or independent evolution justify them.

---

### 🔵 31.6 **(S)** What is a shared model across modules? What are the risks?

#### Interview-ready answer

It is a common type/schema used by multiple modules, potentially including domain behavior. It can reduce duplication but couples meaning, versioning, and releases. Shared DTO contracts are different from sharing mutable domain entities; keep the shared surface small and deliberately governed.

#### Brief explanation

Meaning is local to a bounded context. Customer in Billing can have different rules from Customer in Support while sharing a stable external identity. Exchange versioned contracts and translate into local models. A small shared kernel requires genuine common semantics and joint governance, not just duplicate property names.

**Sources:** [Bounded contexts and domain analysis](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/domain-analysis)

#### Edge cases

One deployment can contain several contexts; one context can span deployments. A shared DTO is not automatically a shared domain model.

#### Trade-offs

Duplicate small context-specific models can preserve autonomy; sharing saves code but couples evolution and meaning.

---

### 🔵 31.7 **(S)** Two bounded contexts use different meanings for `Customer`. Should they share a class library?

#### Interview-ready answer

Not the domain Customer type merely because the name matches. Define context-specific models and translate IDs/contracts at the boundary. A small genuinely common primitive can be shared under joint governance, but a universal entity often accumulates optional fields and conflicting rules.

#### Brief explanation

Meaning is local to a bounded context. Customer in Billing can have different rules from Customer in Support while sharing a stable external identity. Exchange versioned contracts and translate into local models. A small shared kernel requires genuine common semantics and joint governance, not just duplicate property names.

**Sources:** [Bounded contexts and domain analysis](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/domain-analysis)

#### Follow-up questions and answers

##### 🟣 What if they're in the same service?

Deployment does not erase semantic boundaries. Use separate modules/namespaces/assemblies as appropriate and exchange explicit contracts. They can share a process while keeping domain types internal and independently understandable.

#### Edge cases

One deployment can contain several contexts; one context can span deployments. A shared DTO is not automatically a shared domain model.

#### Trade-offs

Duplicate small context-specific models can preserve autonomy; sharing saves code but couples evolution and meaning.

---

### 🔵 31.8 **(S)** How do you keep a module's internals from leaking into another module?

#### Interview-ready answer

Expose a small facade/contract, keep implementation types internal, restrict project references, and prevent direct access to another module's tables/entities. Use architecture tests for dependency rules. A namespace convention alone does not prevent accidental coupling.

#### Brief explanation

Distinguish compile-time references, runtime calls, data ownership, and deployment coupling. Core policy can own a port while infrastructure implements it and the host wires it. A clean source graph can still have shared tables or synchronous release coupling. Trace real change/failure scenarios and enforce the rules that protect meaningful boundaries.

**Sources:** [Traditional layers and Clean dependency direction](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)

#### Edge cases

Interfaces do not erase semantic coupling; namespaces alone do not enforce isolation.

#### Trade-offs

Use project/module boundaries proportionate to complexity, not mandatory projects for every concern.

---

### 🔵 31.9 **(L)** How do you enforce module boundaries in a codebase?

#### Interview-ready answer

Use assembly visibility, project-reference rules, API baselines, and architecture tests, plus ownership review for contract changes. Baseline legacy violations and block new ones. Test semantic contracts too: a compile-time clean graph can still share database tables or require synchronized deployment.

#### Brief explanation

Automate critical structural rules and keep human review for semantics. Assign public-contract owners, record decisions/exceptions, and ratchet legacy violations rather than blocking all work. Track source references and runtime/data coupling separately. Let teams choose internal implementations while standardizing cross-team guarantees.

**Sources:** [Traditional layers and Clean dependency direction](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)

#### Edge cases

A reference-only test can miss type/member coupling or shared-database access; prove rules with deliberate violating fixtures.

#### Trade-offs

Guardrails scale consistency; overly broad central approval and stylistic tests create noise and reduce useful autonomy.

---

### Quick Revision

#### 30-second answer

A bounded context gives model terms one consistent meaning and need not match a deployment. Align modules with change and ownership boundaries. Keep business decisions separate from orchestration, translate foreign models through anti-corruption layers, and avoid universal shared entities. Enforce internals with visibility, project rules, and architecture tests.

#### Common interview traps

- One deployment can contain several contexts; one context can span deployments. A shared DTO is not automatically a shared domain model.
- Interfaces do not erase semantic coupling; namespaces alone do not enforce isolation.
- Moving every rule into entities can wrongly pull HTTP/database work into the domain; data-only DTOs are not automatically a smell.
- Translation can be lossy; unsupported provider statuses need explicit handling and tests.

---

## 32. Dependency Direction & Architecture

### 🔵 32.1 **(S)** What is the direction of dependencies in a layered architecture?

#### Interview-ready answer

State the architecture style. Traditional layers often reference downward from UI to business to data access. Dependency-inverted/Clean designs make infrastructure depend on core-owned contracts. Runtime calls can go outward through ports while compile-time references remain inward.

#### Brief explanation

Distinguish compile-time references, runtime calls, data ownership, and deployment coupling. Core policy can own a port while infrastructure implements it and the host wires it. A clean source graph can still have shared tables or synchronous release coupling. Trace real change/failure scenarios and enforce the rules that protect meaningful boundaries.

**Sources:** [Traditional layers and Clean dependency direction](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)

#### Follow-up questions and answers

##### 🟣 What breaks if you reverse it?

Reversing intended rules can introduce cycles, framework coupling, and hard-to-test policy. A core entity referencing an HTTP controller ties domain behavior to delivery. Some host references to infrastructure are intentional at composition; distinguish that exception from business-code leakage.

#### Edge cases

Interfaces do not erase semantic coupling; namespaces alone do not enforce isolation.

#### Trade-offs

Use project/module boundaries proportionate to complexity, not mandatory projects for every concern.

---

### 🔵 32.2 **(S)** What is the difference between abstract and concrete dependencies?

#### Interview-ready answer

An abstract dependency is a contract such as a capability interface; a concrete dependency is a specific implementation. Abstraction helps only when its semantics are stable and appropriately owned. Injecting an interface that exposes vendor DTOs can retain the same provider coupling.

#### Brief explanation

Distinguish compile-time references, runtime calls, data ownership, and deployment coupling. Core policy can own a port while infrastructure implements it and the host wires it. A clean source graph can still have shared tables or synchronous release coupling. Trace real change/failure scenarios and enforce the rules that protect meaningful boundaries.

**Sources:** [Traditional layers and Clean dependency direction](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)

#### Follow-up questions and answers

##### 🟣 Where should each live?

Policy-owned ports belong in the core/application boundary that needs them; concrete SQL/HTTP adapters belong in infrastructure. Pure concrete domain values can live in core without interfaces. The host composition root references implementations to assemble the graph.

#### Edge cases

Interfaces do not erase semantic coupling; namespaces alone do not enforce isolation.

#### Trade-offs

Use project/module boundaries proportionate to complexity, not mandatory projects for every concern.

---

### 🔵 32.3 **(S)** What is the composition root?

#### Interview-ready answer

It is where the application chooses implementations, configuration, lifetimes, and decorators. Keep service-provider access and registration there, not in entities. Scope creation for background units of work is an explicit lifecycle boundary, not an excuse for arbitrary lookup throughout the codebase.

#### Brief explanation

A lifetime choice controls sharing and cleanup, not just creation frequency. Singleton state must tolerate concurrent use; scoped state must not escape its scope; container-owned disposables are cleaned up by the container. A singleton needing scoped work should create an operation scope or use an appropriate factory and await completion inside it.

**Sources:** [DI lifetimes and disposal guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines)

#### Code example

Contract/coordinator excerpt. Requires Microsoft.Extensions.DependencyInjection and a registered scoped IScopedImport implementation; the host owns the container.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
using Microsoft.Extensions.DependencyInjection;

public interface IScopedImport
{
    Task RunAsync(CancellationToken cancellationToken);
}
public sealed class ImportCoordinator
{
    private readonly IServiceScopeFactory _scopes;
    public ImportCoordinator(IServiceScopeFactory scopes) =>
        _scopes = scopes ?? throw new ArgumentNullException(nameof(scopes));
    public async Task RunOnceAsync(CancellationToken cancellationToken)
    {
        await using var scope = _scopes.CreateAsyncScope();
        var import = scope.ServiceProvider.GetRequiredService<IScopedImport>();
        await import.RunAsync(cancellationToken);
    }
}
```

##### How this code relates to the answer

The long-lived coordinator stores only the scope factory, not a scoped worker. Each operation creates an owned async scope and awaits the worker before scope disposal, preventing ordinary scope escape. The container owns the resolved worker; the coordinator does not dispose it separately. Concurrent calls create separate scopes, while shutdown must still await/cancel outstanding operations.

#### Follow-up questions and answers

##### 🟣 What belongs there?

Registration, validated configuration, implementation selection, decorator order, scope/lifetime policy, and startup validation. Business rules and request-time decision logic belong in their owners rather than in a giant registration factory.

#### Edge cases

Externally supplied instances generally remain externally owned; resolving scoped services from the root can prolong them until shutdown.

#### Trade-offs

Prefer lifetimes matching state ownership; use validation to catch mismatches rather than masking them with service lookup.

---

### 🔵 32.4 **(S)** What is dependency inversion?

#### Interview-ready answer

It makes high-level policy depend on its own meaningful abstractions while low-level mechanisms implement them. The goal is independent policy evolution and testability. It is not achieved merely by prefixing a provider-shaped interface with I.

#### Brief explanation

Distinguish compile-time references, runtime calls, data ownership, and deployment coupling. Core policy can own a port while infrastructure implements it and the host wires it. A clean source graph can still have shared tables or synchronous release coupling. Trace real change/failure scenarios and enforce the rules that protect meaningful boundaries.

**Sources:** [Traditional layers and Clean dependency direction](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)

#### Follow-up questions and answers

##### 🟣 How does it differ from dependency injection?

Inversion governs compile-time contract ownership/direction; injection supplies runtime collaborators. Manual construction can satisfy inversion, and container injection of concrete vendor types can leave direction unchanged.

#### Edge cases

Interfaces do not erase semantic coupling; namespaces alone do not enforce isolation.

#### Trade-offs

Use project/module boundaries proportionate to complexity, not mandatory projects for every concern.

---

### 🔵 32.5 **(S)** What is an architecture test?

#### Interview-ready answer

It is an automated assertion about structural rules, such as forbidden references, module cycles, or public-surface constraints. It complements behavior tests and review. Choose meaningful rules with clear ownership; a test that checks folder names alone can miss actual type/member dependencies.

#### Brief explanation

Automate critical structural rules and keep human review for semantics. Assign public-contract owners, record decisions/exceptions, and ratchet legacy violations rather than blocking all work. Track source references and runtime/data coupling separately. Let teams choose internal implementations while standardizing cross-team guarantees.

**Sources:** [Traditional layers and Clean dependency direction](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)

#### Follow-up questions and answers

##### 🟣 How would you write one that catches a layer violation?

Inspect assembly/type dependencies and fail when Domain references Infrastructure or transport/framework types. Use a dependency-analysis library for member-level rules and a project/assembly graph check for cycles. Include a deliberate violating fixture so the rule is proven to detect the failure.

#### Edge cases

A reference-only test can miss type/member coupling or shared-database access; prove rules with deliberate violating fixtures.

#### Trade-offs

Guardrails scale consistency; overly broad central approval and stylistic tests create noise and reduce useful autonomy.

---

### 🔵 32.6 **(L)** How do you keep a large codebase's dependency graph acyclic?

#### Interview-ready answer

Define allowed directions, keep contracts at stable boundaries, and check project/type graphs in CI. Break cycles by extracting the real shared policy or coordinator, not a generic dumping-ground assembly. Track legacy cycles with owners and ratchet against new edges.

#### Brief explanation

Automate critical structural rules and keep human review for semantics. Assign public-contract owners, record decisions/exceptions, and ratchet legacy violations rather than blocking all work. Track source references and runtime/data coupling separately. Let teams choose internal implementations while standardizing cross-team guarantees.

**Sources:** [Traditional layers and Clean dependency direction](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)

#### Edge cases

A reference-only test can miss type/member coupling or shared-database access; prove rules with deliberate violating fixtures.

#### Trade-offs

Guardrails scale consistency; overly broad central approval and stylistic tests create noise and reduce useful autonomy.

---

### 🔵 32.7 **(A)** How do you govern dependency direction across many teams?

#### Interview-ready answer

Agree on a small enforceable policy, assign module/API ownership, and provide templates/tests that teams can adopt. Review cross-team contracts and exceptions with expiry dates. Include runtime dependency maps and shared-database coupling, which source-level checks alone cannot see.

#### Brief explanation

Automate critical structural rules and keep human review for semantics. Assign public-contract owners, record decisions/exceptions, and ratchet legacy violations rather than blocking all work. Track source references and runtime/data coupling separately. Let teams choose internal implementations while standardizing cross-team guarantees.

**Sources:** [Traditional layers and Clean dependency direction](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)

#### Edge cases

A reference-only test can miss type/member coupling or shared-database access; prove rules with deliberate violating fixtures.

#### Trade-offs

Guardrails scale consistency; overly broad central approval and stylistic tests create noise and reduce useful autonomy.

---

### Quick Revision

#### 30-second answer

Distinguish compile-time dependencies from runtime calls. In Clean designs, infrastructure implements core-owned ports and the host wires concrete types. Injection supplies instances; inversion owns direction. Enforce acyclic module graphs and meaningful layer rules in CI, with owned legacy exceptions and checks for runtime/shared-data coupling too.

#### Common interview traps

- Interfaces do not erase semantic coupling; namespaces alone do not enforce isolation.
- Externally supplied instances generally remain externally owned; resolving scoped services from the root can prolong them until shutdown.
- A reference-only test can miss type/member coupling or shared-database access; prove rules with deliberate violating fixtures.

---

## 33. Coupling at the Architecture Level

### 🔵 33.1 **(S)** What is architectural coupling?

#### Interview-ready answer

It is dependence between modules, teams, schemas, services, or deployment units. It includes semantic, temporal, operational, and release coupling, not only source references. A shared database or synchronous call chain can tightly couple services even when each codebase has clean interfaces.

#### Brief explanation

Distinguish compile-time references, runtime calls, data ownership, and deployment coupling. Core policy can own a port while infrastructure implements it and the host wires it. A clean source graph can still have shared tables or synchronous release coupling. Trace real change/failure scenarios and enforce the rules that protect meaningful boundaries.

**Sources:** [Traditional layers and Clean dependency direction](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)

#### Follow-up questions and answers

##### 🟣 What makes it worse than class-level coupling?

Its blast radius spans deployments, owners, availability, and migration schedules. A contract change can require several teams to release together. Evaluate failure propagation and coordinated-change cost, not just the number of imported types.

#### Edge cases

Interfaces do not erase semantic coupling; namespaces alone do not enforce isolation.

#### Trade-offs

Use project/module boundaries proportionate to complexity, not mandatory projects for every concern.

---

### 🔵 33.2 **(S)** What is a shared kernel? When is it appropriate?

#### Interview-ready answer

A shared kernel is a deliberately small jointly governed part of the domain model shared by contexts. It is appropriate when meaning is genuinely identical and teams accept coordinated change. It is not a universal common library for every entity or infrastructure helper.

#### Brief explanation

Meaning is local to a bounded context. Customer in Billing can have different rules from Customer in Support while sharing a stable external identity. Exchange versioned contracts and translate into local models. A small shared kernel requires genuine common semantics and joint governance, not just duplicate property names.

**Sources:** [Bounded contexts and domain analysis](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/domain-analysis)

#### Edge cases

One deployment can contain several contexts; one context can span deployments. A shared DTO is not automatically a shared domain model.

#### Trade-offs

Duplicate small context-specific models can preserve autonomy; sharing saves code but couples evolution and meaning.

---

### 🔵 33.3 **(S)** What is the difference between a shared library and a shared service?

#### Interview-ready answer

A library is versioned code executed in each consumer's process; a service owns a runtime capability/data boundary accessed remotely. Libraries couple package upgrades and semantics; services add availability, latency, security, and operational ownership. Neither is automatically more loosely coupled.

#### Brief explanation

Model known success, known rejection, and unknown completion distinctly. Define deadlines, consistency, payload limits, retryability, authentication, and idempotency. Keep data contracts separate from live domain graphs. A local transaction cannot roll back a remote side effect; durable state/outbox/reconciliation must coordinate the workflow.

**Sources:** [Retry safety and failure boundaries](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry) · [Idempotent effects](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record ReserveRequest(string OperationKey, string Sku, int Quantity);
public enum ReservationOutcome { Accepted, Rejected, Unknown }
public sealed record ReservationResult(ReservationOutcome Outcome, string? ReservationId);
public interface IInventoryClient
{
    Task<ReservationResult> ReserveAsync(ReserveRequest request,
        DateTimeOffset deadline, CancellationToken cancellationToken);
    Task<ReservationResult> GetStatusAsync(string operationKey,
        DateTimeOffset deadline, CancellationToken cancellationToken);
}
```

##### How this code relates to the answer

The contract includes a stable logical operation key, deadline, cancellation, and an Unknown outcome. If a response is lost after reservation, callers reconcile by key or retry under the documented idempotency protocol rather than inventing a new operation. This is a contract excerpt, not an implemented transport: validation, authentication, bounded retries, key retention, and durable server deduplication must be implemented and tested by the adapter/server.

#### Follow-up questions and answers

##### 🟣 What are the coupling trade-offs?

Libraries avoid network failures but can create version drift and transitive dependency conflicts. Services centralize behavior/data but add temporal coupling and remote failure. Choose from ownership and consistency needs, not solely reuse percentage.

#### Edge cases

Canceling a wait does not prove server cancellation; retrying a write can duplicate effects without a stable logical key.

#### Trade-offs

Remote services centralize ownership but add latency/availability cost; local libraries avoid network failure but couple versions.

---

### 🔵 33.4 **(S)** What is a remote call? How does it differ from a local method call?

#### Interview-ready answer

It crosses a process/network boundary with serialization, independent failure, latency, and potentially ambiguous completion. Similar method syntax does not make it local. Use asynchronous contracts with deadlines and explicit result/failure semantics where those facts affect correctness.

#### Brief explanation

Model known success, known rejection, and unknown completion distinctly. Define deadlines, consistency, payload limits, retryability, authentication, and idempotency. Keep data contracts separate from live domain graphs. A local transaction cannot roll back a remote side effect; durable state/outbox/reconciliation must coordinate the workflow.

**Sources:** [Retry safety and failure boundaries](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry) · [Idempotent effects](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer)

#### Practical example

The explained code under question 33.3 in this section provides the relevant mechanism: The contract includes a stable logical operation key, deadline, cancellation, and an Unknown outcome. If a response is lost after reservation, callers reconcile by key or retry under the documented idempotency protocol rather than inventing a new operation. This is a contract excerpt, not an implemented transport: validation, authentication, bounded retries, key retention, and durable server deduplication must be implemented and tested by the adapter/server.

#### Follow-up questions and answers

##### 🟣 What failure modes are missing from a local abstraction?

Timeout after remote commit, lost/duplicated messages, unavailable endpoints, authentication failure, incompatible payloads, throttling, stale reads, and cancellation that does not stop server work. Expose the relevant categories and recovery protocol.

#### Edge cases

Canceling a wait does not prove server cancellation; retrying a write can duplicate effects without a stable logical key.

#### Trade-offs

Remote services centralize ownership but add latency/availability cost; local libraries avoid network failure but couple versions.

---

### 🔵 33.5 **(S)** Why should you not share object models across service boundaries?

#### Interview-ready answer

Sharing rich mutable domain models couples internal rules and releases and encourages remote-object assumptions. Share versioned data contracts, identifiers, and schemas instead, then map to each context's model. A deliberately governed small shared kernel is an exception, not the default.

#### Brief explanation

Meaning is local to a bounded context. Customer in Billing can have different rules from Customer in Support while sharing a stable external identity. Exchange versioned contracts and translate into local models. A small shared kernel requires genuine common semantics and joint governance, not just duplicate property names.

**Sources:** [Bounded contexts and domain analysis](https://learn.microsoft.com/en-us/azure/architecture/microservices/model/domain-analysis)

#### Follow-up questions and answers

##### 🟣 What would you share instead?

Share transport DTO/schema definitions, stable IDs, protocol/error categories, and narrow client contracts where useful. Keep domain entities, ORM navigation graphs, and resource owners local. Validate incoming data even when generated from a shared schema.

#### Edge cases

One deployment can contain several contexts; one context can span deployments. A shared DTO is not automatically a shared domain model.

#### Trade-offs

Duplicate small context-specific models can preserve autonomy; sharing saves code but couples evolution and meaning.

---

### 🔵 33.6 **(S)** A remote service is hidden behind an interface that looks like a local repository. What concerns must the contract expose?

#### Interview-ready answer

Expose async completion, deadlines/cancellation, consistency/staleness, authentication, throttling, idempotency, and ambiguous write outcomes. Document which failures are retryable and how status is reconciled. Do not imply local transaction participation or instant deterministic access through a Get property.

#### Brief explanation

Model known success, known rejection, and unknown completion distinctly. Define deadlines, consistency, payload limits, retryability, authentication, and idempotency. Keep data contracts separate from live domain graphs. A local transaction cannot roll back a remote side effect; durable state/outbox/reconciliation must coordinate the workflow.

**Sources:** [Retry safety and failure boundaries](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry) · [Idempotent effects](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer)

#### Practical example

The explained code under question 33.3 in this section provides the relevant mechanism: The contract includes a stable logical operation key, deadline, cancellation, and an Unknown outcome. If a response is lost after reservation, callers reconcile by key or retry under the documented idempotency protocol rather than inventing a new operation. This is a contract excerpt, not an implemented transport: validation, authentication, bounded retries, key retention, and durable server deduplication must be implemented and tested by the adapter/server.

#### Edge cases

Canceling a wait does not prove server cancellation; retrying a write can duplicate effects without a stable logical key.

#### Trade-offs

Remote services centralize ownership but add latency/availability cost; local libraries avoid network failure but couple versions.

---

### 🔵 33.7 **(L)** How do you decide what becomes a shared library vs a shared service?

#### Interview-ready answer

Use a library for pure/local reusable mechanics with compatible versioning. Use a service when one owner must govern data, policy, security, or independent scaling. Compare release coupling against runtime coupling and total operational cost; do not extract a network service merely to avoid code duplication.

#### Brief explanation

Model known success, known rejection, and unknown completion distinctly. Define deadlines, consistency, payload limits, retryability, authentication, and idempotency. Keep data contracts separate from live domain graphs. A local transaction cannot roll back a remote side effect; durable state/outbox/reconciliation must coordinate the workflow.

**Sources:** [Retry safety and failure boundaries](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry) · [Idempotent effects](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer)

#### Practical example

The explained code under question 33.3 in this section provides the relevant mechanism: The contract includes a stable logical operation key, deadline, cancellation, and an Unknown outcome. If a response is lost after reservation, callers reconcile by key or retry under the documented idempotency protocol rather than inventing a new operation. This is a contract excerpt, not an implemented transport: validation, authentication, bounded retries, key retention, and durable server deduplication must be implemented and tested by the adapter/server.

#### Edge cases

Canceling a wait does not prove server cancellation; retrying a write can duplicate effects without a stable logical key.

#### Trade-offs

Remote services centralize ownership but add latency/availability cost; local libraries avoid network failure but couple versions.

---

### 🔵 33.8 **(A)** How do you design a system where local objects and distributed services coexist without leaking abstractions?

#### Interview-ready answer

Keep local domain objects within consistency/lifetime boundaries and use explicit remote ports with DTOs and outcome protocols. Adapters translate transport details while preserving essential uncertainty. Use durable messaging/idempotency for effects and trace cross-boundary operations. Never promise local object semantics for a distributed transaction.

#### Brief explanation

Model known success, known rejection, and unknown completion distinctly. Define deadlines, consistency, payload limits, retryability, authentication, and idempotency. Keep data contracts separate from live domain graphs. A local transaction cannot roll back a remote side effect; durable state/outbox/reconciliation must coordinate the workflow.

**Sources:** [Retry safety and failure boundaries](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry) · [Idempotent effects](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer)

#### Practical example

The explained code under question 33.3 in this section provides the relevant mechanism: The contract includes a stable logical operation key, deadline, cancellation, and an Unknown outcome. If a response is lost after reservation, callers reconcile by key or retry under the documented idempotency protocol rather than inventing a new operation. This is a contract excerpt, not an implemented transport: validation, authentication, bounded retries, key retention, and durable server deduplication must be implemented and tested by the adapter/server.

#### Edge cases

Canceling a wait does not prove server cancellation; retrying a write can duplicate effects without a stable logical key.

#### Trade-offs

Remote services centralize ownership but add latency/availability cost; local libraries avoid network failure but couple versions.

---

### Quick Revision

#### 30-second answer

Architectural coupling includes schemas, deployments, teams, availability, and semantics. Libraries couple versions; services add remote failure and operational ownership. Share only deliberate small kernels/contracts, not rich mutable entities. Remote ports must expose deadlines, consistency, idempotency, and unknown completion so local-looking syntax does not conceal distributed risks.

#### Common interview traps

- Interfaces do not erase semantic coupling; namespaces alone do not enforce isolation.
- One deployment can contain several contexts; one context can span deployments. A shared DTO is not automatically a shared domain model.
- Canceling a wait does not prove server cancellation; retrying a write can duplicate effects without a stable logical key.

---

## 34. Public API & Framework Design

### 🔵 34.1 **(S)** What makes a stable extension point?

#### Interview-ready answer

It has a cohesive purpose, documented invariants/effects/lifecycle, minimal representation exposure, and compatibility tests with third-party implementations. Its variation axis is real and controlled. A protected hook is a public commitment to subclass authors, even if ordinary callers cannot invoke it.

#### Brief explanation

A public/protected API is a long-lived semantic commitment. Specify construction, effects, ownership, thread safety, errors, cancellation, and versioning. Test realistic external implementations and old compiled consumers. Prefer narrow capabilities and adapters over exposing representation or undocumented lifecycle hooks.

**Sources:** [Source, binary, and behavioral compatibility](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/breaking-changes) · [Default interface evolution](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System.Threading;
using System.Threading.Tasks;

public interface IDocumentReader
{
    Task<string?> ReadAsync(string key, CancellationToken cancellationToken);
}
public interface IBatchDocumentReader : IDocumentReader
{
    Task<string?[]> ReadManyAsync(string[] keys, CancellationToken cancellationToken);
}
```

##### How this code relates to the answer

The old interface is unchanged, so old implementations remain valid. New consumers can require IBatchDocumentReader or negotiate it at a boundary and use a documented fallback. The new operation must define ordering, partial failure, limits, and cancellation before release. This example uses a new capability rather than pretending every old reader supports a stronger batch guarantee; test old binaries and semantic behavior separately.

#### Follow-up questions and answers

##### 🟣 What makes one unstable?

Hooks depending on internal call order, mutable protected fields, provider-shaped types, unspecified ownership/threading, and frequent signature changes. Extension points that require consumers to override undocumented behavior are fragile even when marked virtual.

#### Edge cases

Adding overloads can create source ambiguity; changing defaults or hook order can break behavior without a CLR signature change.

#### Trade-offs

Small stable surfaces ease evolution; extensibility adds testing/support burden and should match actual consumer needs.

---

### 🔵 34.2 **(S)** Inheritance vs composition for extensibility — how would you choose?

#### Interview-ready answer

Use inheritance for a deliberately designed lifecycle/template with limited hooks and contract tests. Use composition for independent policies and providers that should vary without sharing representation. Prefer sealing types not intended for subclassing and expose capabilities through meaningful ports.

#### Brief explanation

A public/protected API is a long-lived semantic commitment. Specify construction, effects, ownership, thread safety, errors, cancellation, and versioning. Test realistic external implementations and old compiled consumers. Prefer narrow capabilities and adapters over exposing representation or undocumented lifecycle hooks.

**Sources:** [Source, binary, and behavioral compatibility](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/breaking-changes) · [Default interface evolution](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions)

#### Practical example

The explained code under question 34.1 in this section provides the relevant mechanism: The old interface is unchanged, so old implementations remain valid. New consumers can require IBatchDocumentReader or negotiate it at a boundary and use a documented fallback. The new operation must define ordering, partial failure, limits, and cancellation before release. This example uses a new capability rather than pretending every old reader supports a stronger batch guarantee; test old binaries and semantic behavior separately.

#### Follow-up questions and answers

##### 🟣 What about interfaces?

They suit cohesive multi-operation extension contracts across unrelated types. Keep them small and versionable, with explicit async/ownership semantics. Default members help only when correct fallback behavior and target-runtime support exist.

##### 🟣 What about delegates?

They suit small callbacks and predicates with a clear invocation contract. Document capture lifetime, threading, errors, and cancellation. Replace a growing bundle of related delegates with a named capability when that makes semantics clearer.

#### Edge cases

Adding overloads can create source ambiguity; changing defaults or hook order can break behavior without a CLR signature change.

#### Trade-offs

Small stable surfaces ease evolution; extensibility adds testing/support burden and should match actual consumer needs.

---

### 🔵 34.3 **(S)** How do you version a framework's extension points?

#### Interview-ready answer

Treat public/protected hooks as supported API, maintain old-extension binary tests, and evolve additively with correct defaults/adapters. Publish target-runtime and deprecation policies. Changing hook order or exception behavior can be breaking without a signature change.

#### Brief explanation

Compatibility has source, binary, behavioral, and data dimensions. Test old binaries as well as recompilation. Default interface members can help only when correct fallback semantics and target-runtime support exist. New capability interfaces/adapters are often safer for new guarantees. Deprecation needs a replacement, adoption evidence, and a published support window.

**Sources:** [Source, binary, and behavioral compatibility](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/breaking-changes) · [Default interface evolution](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions)

#### Practical example

The explained code under question 34.1 in this section provides the relevant mechanism: The old interface is unchanged, so old implementations remain valid. New consumers can require IBatchDocumentReader or negotiate it at a boundary and use a documented fallback. The new operation must define ordering, partial failure, limits, and cancellation before release. This example uses a new capability rather than pretending every old reader supports a stronger batch guarantee; test old binaries and semantic behavior separately.

#### Edge cases

Optional parameters can preserve source calls while a replaced signature breaks binaries; parameter renames affect named arguments.

#### Trade-offs

Keep low-cost compatibility adapters when useful; a major version signals a break but does not remove migration responsibility.

---

### 🔵 34.4 **(S)** What's the difference between a public and a protected member in a framework?

#### Interview-ready answer

Public members are for ordinary consumers; protected members are for subclass authors and define the extension protocol. Both are compatibility commitments. Keep internal helpers private and avoid exposing representation simply to make subclass implementation convenient.

#### Brief explanation

Accessibility is a supported-use boundary, not a security sandbox. Keep representation private, assembly collaboration internal, and extension hooks protected only when designed for external subclass authors. Public members of an internal type remain constrained by the containing type's accessibility. Top-level types default to internal, while ordinary class members default to private.

**Sources:** [C# access modifiers](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/access-modifiers)

#### Follow-up questions and answers

##### 🟣 When would you add a protected virtual?

When a stable template needs a narrow, well-defined variation point with documented inputs, outputs, ordering, and invariants. Test several realistic overrides and failure paths. Do not add it speculatively to every helper.

##### 🟣 When would you seal a type?

When inheritance is not designed/supported or when invariants depend on fixed behavior. Seal overrides when further variation would break the contract. Sealing a released extensible type is a breaking change and needs migration planning.

#### Edge cases

Protected access has receiver restrictions; protected internal is a union, private protected an intersection. File-local types are another option for source-file isolation.

#### Trade-offs

A narrow API is easier to evolve; expanding public/protected surface commits you to compatibility testing.

---

### 🔵 34.5 **(S)** How do you design a plugin architecture?

#### Interview-ready answer

Define a small versioned shared contract, validate capabilities at load time, and isolate dependencies with AssemblyLoadContext where appropriate. Define startup/shutdown, cancellation, resource ownership, and failure handling. Dynamic loading/unloading and AOT compatibility need explicit evaluation.

#### Brief explanation

Share one stable contract assembly identity and validate plugin capabilities before use. AssemblyLoadContext can isolate dependency versions and support collectibility, but references/events/tasks can prevent unloading. It is not a security boundary. Untrusted code requires process/OS isolation and a versioned remote protocol.

**Sources:** [Plugin loading and isolation](https://learn.microsoft.com/en-us/dotnet/core/tutorials/creating-app-with-plugin-support) · [AssemblyLoadContext is not a security boundary](https://learn.microsoft.com/en-us/dotnet/api/system.runtime.loader.assemblyloadcontext?view=net-10.0)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public interface IExportPlugin
{
    Task ExportAsync(string destination, CancellationToken cancellationToken);
}
public static class PluginBoundary
{
    public static IExportPlugin RequireExport(object plugin)
    {
        ArgumentNullException.ThrowIfNull(plugin);
        return plugin is IExportPlugin export
            ? export
            : throw new NotSupportedException("Plugin does not support export capability");
    }
}
```

##### How this code relates to the answer

The pattern checks and binds the required capability once at the plugin boundary. Business code receives IExportPlugin rather than casting to a concrete provider. Unknown types fail with an actionable unsupported-capability outcome before work begins. The host/plugin must share compatible contract assembly identity; this check does not sandbox plugin code or validate all behavioral guarantees.

#### Follow-up questions and answers

##### 🟣 What's the isolation model?

AssemblyLoadContext provides dependency/loading isolation, not security or process-failure isolation. Untrusted or unreliable plugins need an OS/process/container boundary with a remote contract. In-process unloading also requires releasing event handlers, tasks, statics, and references that retain the load context.

#### Edge cases

Two copies of the same-looking contract type can be incompatible across load contexts; inspect assembly identity as well as names.

#### Trade-offs

In-process plugins are efficient but share failure/permissions; out-of-process plugins add transport cost with stronger isolation.

---

### 🔵 34.6 **(L)** What's your checklist for a framework's public API?

#### Interview-ready answer

Review consumer ergonomics, extension invariants, ownership, thread safety, cancellation, errors, equality, nullability, and compatibility. Include target/runtime, serialization, trimming/AOT, and diagnostics. Prototype a real extension and keep old-binary tests before approving the surface.

#### Brief explanation

A public/protected API is a long-lived semantic commitment. Specify construction, effects, ownership, thread safety, errors, cancellation, and versioning. Test realistic external implementations and old compiled consumers. Prefer narrow capabilities and adapters over exposing representation or undocumented lifecycle hooks.

**Sources:** [Source, binary, and behavioral compatibility](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/breaking-changes) · [Default interface evolution](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions)

#### Practical example

The explained code under question 34.1 in this section provides the relevant mechanism: The old interface is unchanged, so old implementations remain valid. New consumers can require IBatchDocumentReader or negotiate it at a boundary and use a documented fallback. The new operation must define ordering, partial failure, limits, and cancellation before release. This example uses a new capability rather than pretending every old reader supports a stronger batch guarantee; test old binaries and semantic behavior separately.

#### Edge cases

Adding overloads can create source ambiguity; changing defaults or hook order can break behavior without a CLR signature change.

#### Trade-offs

Small stable surfaces ease evolution; extensibility adds testing/support burden and should match actual consumer needs.

---

### 🔵 34.7 **(A)** You're designing a public SDK. How do you choose extension points?

#### Interview-ready answer

Start from actual consumer variation: interfaces for capabilities, delegates for small callbacks, composition for independent policies, and abstract classes only for controlled lifecycle reuse. Minimize protected representation, define semantic contracts, and test old/new extensions across supported targets. Avoid exposing every internal helper as an extension point.

#### Brief explanation

A public/protected API is a long-lived semantic commitment. Specify construction, effects, ownership, thread safety, errors, cancellation, and versioning. Test realistic external implementations and old compiled consumers. Prefer narrow capabilities and adapters over exposing representation or undocumented lifecycle hooks.

**Sources:** [Source, binary, and behavioral compatibility](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/breaking-changes) · [Default interface evolution](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions)

#### Practical example

The explained code under question 34.1 in this section provides the relevant mechanism: The old interface is unchanged, so old implementations remain valid. New consumers can require IBatchDocumentReader or negotiate it at a boundary and use a documented fallback. The new operation must define ordering, partial failure, limits, and cancellation before release. This example uses a new capability rather than pretending every old reader supports a stronger batch guarantee; test old binaries and semantic behavior separately.

#### Edge cases

Adding overloads can create source ambiguity; changing defaults or hook order can break behavior without a CLR signature change.

#### Trade-offs

Small stable surfaces ease evolution; extensibility adds testing/support burden and should match actual consumer needs.

---

### Quick Revision

#### 30-second answer

Stable extension points have narrow purpose and explicit invariants, effects, ownership, threading, and compatibility. Prefer composition for independent policies and inheritance only for designed lifecycle hooks. Protected APIs are commitments. Plugin load contexts isolate dependencies, not security; untrusted code needs a process/OS boundary and a versioned contract.

#### Common interview traps

- Adding overloads can create source ambiguity; changing defaults or hook order can break behavior without a CLR signature change.
- Optional parameters can preserve source calls while a replaced signature breaks binaries; parameter renames affect named arguments.
- Protected access has receiver restrictions; protected internal is a union, private protected an intersection. File-local types are another option for source-file isolation.
- Two copies of the same-looking contract type can be incompatible across load contexts; inspect assembly identity as well as names.

---

## 35. Local Objects vs Distributed Services

### 🔵 35.1 **(S)** What are the fundamental differences between a local method call and a remote call?

#### Interview-ready answer

A remote call crosses independent processes and a network, requiring serialization and handling latency, partial failure, versioning, and ambiguous completion. Local calls share memory and usually one process failure domain. Similar generated-client syntax must not hide these differences from contract design.

#### Brief explanation

Model known success, known rejection, and unknown completion distinctly. Define deadlines, consistency, payload limits, retryability, authentication, and idempotency. Keep data contracts separate from live domain graphs. A local transaction cannot roll back a remote side effect; durable state/outbox/reconciliation must coordinate the workflow.

**Sources:** [Retry safety and failure boundaries](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry) · [Idempotent effects](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record ReserveRequest(string OperationKey, string Sku, int Quantity);
public enum ReservationOutcome { Accepted, Rejected, Unknown }
public sealed record ReservationResult(ReservationOutcome Outcome, string? ReservationId);
public interface IInventoryClient
{
    Task<ReservationResult> ReserveAsync(ReserveRequest request,
        DateTimeOffset deadline, CancellationToken cancellationToken);
    Task<ReservationResult> GetStatusAsync(string operationKey,
        DateTimeOffset deadline, CancellationToken cancellationToken);
}
```

##### How this code relates to the answer

The contract includes a stable logical operation key, deadline, cancellation, and an Unknown outcome. If a response is lost after reservation, callers reconcile by key or retry under the documented idempotency protocol rather than inventing a new operation. This is a contract excerpt, not an implemented transport: validation, authentication, bounded retries, key retention, and durable server deduplication must be implemented and tested by the adapter/server.

#### Follow-up questions and answers

##### 🟣 Which failure modes does a local abstraction hide?

A server can commit while the response is lost; a timeout can leave outcome unknown; retries can duplicate effects; cancellation may stop only waiting. Authentication, throttling, schema drift, stale data, and independent deployment are additional concerns.

#### Edge cases

Canceling a wait does not prove server cancellation; retrying a write can duplicate effects without a stable logical key.

#### Trade-offs

Remote services centralize ownership but add latency/availability cost; local libraries avoid network failure but couple versions.

---

### 🔵 35.2 **(S)** What is the fallacies of distributed computing?

#### Interview-ready answer

The classic eight false assumptions are: the network is reliable; latency is zero; bandwidth is infinite; the network is secure; topology does not change; there is one administrator; transport cost is zero; and the network is homogeneous. Design remote boundaries without relying on any of them.

#### Brief explanation

Each fallacy is a warning against local-object assumptions at a network boundary. Use coarse asynchronous operations, bounded payloads, authenticated contracts, discovery, version negotiation, and observable deadlines. Design for independent administrators and deployments. Preserve uncertainty rather than turning every timeout into a false definitive failure.

**Sources:** [The classic eight distributed-computing fallacies](https://en.wikipedia.org/wiki/Fallacies_of_distributed_computing) · [Remote retry implications](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry)

#### Follow-up questions and answers

##### 🟣 How does each affect object design?

Reliability requires explicit failures/idempotency; latency favors coarse async operations; finite bandwidth favors bounded payloads; security requires authentication/validation; topology requires discovery; multiple owners require versioned contracts; transport cost requires batching/observability; heterogeneity requires portable schemas. Do not model remote services as shared in-memory objects.

#### Edge cases

A fast successful local test says little about partitions, lost responses, or independently upgraded consumers.

#### Trade-offs

Distribution buys ownership/scaling isolation at unavoidable coordination and operational cost.

---

### 🔵 35.3 **(S)** What is a service contract?

#### Interview-ready answer

It specifies operations and data plus externally observable guarantees between independently running participants. Include validation, error categories, compatibility, security, consistency, and operational limits. A C# interface is only one local representation of that larger agreement.

#### Brief explanation

Model known success, known rejection, and unknown completion distinctly. Define deadlines, consistency, payload limits, retryability, authentication, and idempotency. Keep data contracts separate from live domain graphs. A local transaction cannot roll back a remote side effect; durable state/outbox/reconciliation must coordinate the workflow.

**Sources:** [Retry safety and failure boundaries](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry) · [Idempotent effects](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer)

#### Practical example

The explained code under question 35.1 in this section provides the relevant mechanism: The contract includes a stable logical operation key, deadline, cancellation, and an Unknown outcome. If a response is lost after reservation, callers reconcile by key or retry under the documented idempotency protocol rather than inventing a new operation. This is a contract excerpt, not an implemented transport: validation, authentication, bounded retries, key retention, and durable server deduplication must be implemented and tested by the adapter/server.

#### Follow-up questions and answers

##### 🟣 What must it include that a local interface doesn't?

Deadlines, ambiguous outcomes, retry/idempotency policy, authentication, throttling, payload limits, versioning, and consistency/staleness. Local interfaces can also need some of these, but a remote boundary makes them unavoidable design considerations.

#### Edge cases

Canceling a wait does not prove server cancellation; retrying a write can duplicate effects without a stable logical key.

#### Trade-offs

Remote services centralize ownership but add latency/availability cost; local libraries avoid network failure but couple versions.

---

### 🔵 35.4 **(S)** How do you design for partial failure?

#### Interview-ready answer

Assume some steps can succeed while others fail. Record durable operation state, use local transactions/outboxes, make retries idempotent, and define compensation or reconciliation. Bound concurrency/retries and expose pending/unknown outcomes rather than claiming the whole workflow rolled back after a timeout.

#### Brief explanation

Model known success, known rejection, and unknown completion distinctly. Define deadlines, consistency, payload limits, retryability, authentication, and idempotency. Keep data contracts separate from live domain graphs. A local transaction cannot roll back a remote side effect; durable state/outbox/reconciliation must coordinate the workflow.

**Sources:** [Retry safety and failure boundaries](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry) · [Idempotent effects](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer)

#### Practical example

The explained code under question 35.1 in this section provides the relevant mechanism: The contract includes a stable logical operation key, deadline, cancellation, and an Unknown outcome. If a response is lost after reservation, callers reconcile by key or retry under the documented idempotency protocol rather than inventing a new operation. This is a contract excerpt, not an implemented transport: validation, authentication, bounded retries, key retention, and durable server deduplication must be implemented and tested by the adapter/server.

#### Edge cases

Canceling a wait does not prove server cancellation; retrying a write can duplicate effects without a stable logical key.

#### Trade-offs

Remote services centralize ownership but add latency/availability cost; local libraries avoid network failure but couple versions.

---

### 🔵 35.5 **(S)** What is idempotency? Why does it matter at a boundary?

#### Interview-ready answer

Repeating the same logical operation has the same intended effect as executing it once. It makes retries/redelivery safe under ambiguous completion. Implement stable keys, request fingerprints, durable deduplication, and atomic effect/record updates where possible; a preliminary existence check alone races.

#### Brief explanation

Use a stable logical key and request fingerprint, and persist the deduplication outcome with the local effect atomically. Concurrent duplicates need a uniqueness/serialization mechanism, not a racy pre-check. For external effects, use provider idempotency and durable reconciliation. Define retention and key scope so later retries have predictable semantics.

**Sources:** [Idempotent consumer guarantees](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer)

#### Edge cases

Exactly-once delivery claims are scoped; broker guarantees do not automatically cover arbitrary external side effects.

#### Trade-offs

Deduplication adds storage/protocol complexity but enables safe retries under ambiguous completion.

---

### 🔵 35.6 **(S)** How do you model a remote call that could time out?

#### Interview-ready answer

Use an async contract with an overall deadline and explicit outcome semantics. For writes, distinguish known rejection from unknown completion and provide an operation/idempotency key plus status lookup. Do not equate OperationCanceledException with remote rollback.

#### Brief explanation

Model known success, known rejection, and unknown completion distinctly. Define deadlines, consistency, payload limits, retryability, authentication, and idempotency. Keep data contracts separate from live domain graphs. A local transaction cannot roll back a remote side effect; durable state/outbox/reconciliation must coordinate the workflow.

**Sources:** [Retry safety and failure boundaries](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry) · [Idempotent effects](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer)

#### Practical example

The explained code under question 35.1 in this section provides the relevant mechanism: The contract includes a stable logical operation key, deadline, cancellation, and an Unknown outcome. If a response is lost after reservation, callers reconcile by key or retry under the documented idempotency protocol rather than inventing a new operation. This is a contract excerpt, not an implemented transport: validation, authentication, bounded retries, key retention, and durable server deduplication must be implemented and tested by the adapter/server.

#### Follow-up questions and answers

##### 🟣 What does the caller do?

Retry only when the contract makes it safe, reusing the same logical key, or query operation status/reconcile. Respect the overall deadline and backoff/throttling policy. Surface pending/unknown status to the workflow instead of blindly repeating a side effect.

#### Edge cases

Canceling a wait does not prove server cancellation; retrying a write can duplicate effects without a stable logical key.

#### Trade-offs

Remote services centralize ownership but add latency/availability cost; local libraries avoid network failure but couple versions.

---

### 🔵 35.7 **(L)** What rules do you set for modeling across service boundaries?

#### Interview-ready answer

Exchange versioned data/commands, not rich shared object graphs. Make ownership, consistency, deadlines, idempotency, and errors explicit. Keep operations coarse enough to avoid chatty coupling, and test duplicate/lost responses and independent version rollout.

#### Brief explanation

Model known success, known rejection, and unknown completion distinctly. Define deadlines, consistency, payload limits, retryability, authentication, and idempotency. Keep data contracts separate from live domain graphs. A local transaction cannot roll back a remote side effect; durable state/outbox/reconciliation must coordinate the workflow.

**Sources:** [Retry safety and failure boundaries](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry) · [Idempotent effects](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer)

#### Practical example

The explained code under question 35.1 in this section provides the relevant mechanism: The contract includes a stable logical operation key, deadline, cancellation, and an Unknown outcome. If a response is lost after reservation, callers reconcile by key or retry under the documented idempotency protocol rather than inventing a new operation. This is a contract excerpt, not an implemented transport: validation, authentication, bounded retries, key retention, and durable server deduplication must be implemented and tested by the adapter/server.

#### Edge cases

Canceling a wait does not prove server cancellation; retrying a write can duplicate effects without a stable logical key.

#### Trade-offs

Remote services centralize ownership but add latency/availability cost; local libraries avoid network failure but couple versions.

---

### Quick Revision

#### 30-second answer

Remote calls have independent failure, serialization, latency, and ambiguous completion. Reject the classic eight distributed-computing assumptions. Define coarse async service contracts with deadlines, security, consistency, and idempotency. Design durable partial-failure recovery and reconcile unknown writes; timeout or local cancellation does not prove remote rollback.

#### Common interview traps

- Canceling a wait does not prove server cancellation; retrying a write can duplicate effects without a stable logical key.
- A fast successful local test says little about partitions, lost responses, or independently upgraded consumers.
- Exactly-once delivery claims are scoped; broker guarantees do not automatically cover arbitrary external side effects.

---

## 36. Large-Scale Lifecycle & Performance

### 🔵 36.1 **(S)** How does object graph size affect memory pressure?

#### Interview-ready answer

Large reachable graphs increase live-set size, promotion, scanning, and retained memory; allocation rate adds separate churn. One small root can retain a large graph. Measure live bytes, object counts, generations, and root paths rather than judging only the root object's shallow size.

#### Brief explanation

Distinguish allocation churn, managed retention, native leaks, and process working set. A growing post-GC live set with stable workload suggests retention; high allocation with a stable live set suggests churn. Compare dumps, identify growing types, and trace roots. Restrict dump access because memory can contain credentials and customer data.

**Sources:** [Dump and GC-root diagnostics](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-dump)

#### Follow-up questions and answers

##### 🟣 How would you detect it?

Compare dumps/live-set snapshots at equivalent load, inspect retained size and roots, and correlate GC counters with latency. Track cache/queue/subscription sizes. Container RSS also includes native memory, stacks, and runtime overhead, so managed heap size is not the whole process.

#### Edge cases

A dump is a point-in-time snapshot; repeated comparable observations and lifecycle evidence are needed to establish a leak.

#### Trade-offs

Counters are cheap screening; dumps/profilers provide root evidence with collection overhead and sensitive-data handling costs.

---

### 🔵 36.2 **(S)** What is the cost of a large object graph load?

#### Interview-ready answer

It includes database round trips, materialization allocations, tracking, pointer traversal, and memory retention. Lazy loading can add hidden N+1 calls. Query only the data needed for a read and load complete state required for a domain transition rather than indiscriminately materializing all navigation properties.

#### Brief explanation

Measure allocation stacks, survival/live-set size, dispatch/inlining, locality, and contention on representative workloads. Optimize algorithms and layout before broad object-model changes. Structs can improve inline storage but introduce copying/boxing; pools can retain memory and require reliable reset. Compare end-to-end throughput and tail latency, not only a microbenchmark.

**Sources:** [Boxing and unboxing](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/types/boxing-and-unboxing)

#### Follow-up questions and answers

##### 🟣 How would you reduce it without exposing invalid partial objects?

Use dedicated read projections, smaller aggregate boundaries, and explicit load contracts. Construct a domain aggregate only when the state needed for its invariants is present. Do not represent a partially loaded entity as fully valid and rely on callers to remember missing fields.

#### Edge cases

Value types are not universally stack-allocated; they can be inline in heap objects/arrays or boxed. No fixed size threshold is a language law.

#### Trade-offs

Keep a clear API around an optimized kernel and add regression benchmarks to justify specialized complexity.

---

### 🔵 36.3 **(S)** How do ownership boundaries affect concurrency?

#### Interview-ready answer

A single owner can serialize mutation and avoid shared aliases; shared ownership requires coordination and careful disposal. Partition by independent business key where possible. Ownership boundaries must align with invariants so cross-owner updates do not become unprotected check-then-act sequences.

#### Brief explanation

Specify borrowed, owned, transferred, and retained references. The owner must wait for relevant asynchronous work before disposal, while borrowers must not end the shared resource's lifetime. Subscription tokens, leases, and operation-specific streams can be owned by a consumer even when the underlying provider is borrowed. Make this visible in documentation and scope structure.

**Sources:** [Dispose implementation and ownership](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/implementing-dispose)

#### Code example

Contract/coordinator excerpt. Requires Microsoft.Extensions.DependencyInjection and a registered scoped IScopedImport implementation; the host owns the container.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
using Microsoft.Extensions.DependencyInjection;

public interface IScopedImport
{
    Task RunAsync(CancellationToken cancellationToken);
}
public sealed class ImportCoordinator
{
    private readonly IServiceScopeFactory _scopes;
    public ImportCoordinator(IServiceScopeFactory scopes) =>
        _scopes = scopes ?? throw new ArgumentNullException(nameof(scopes));
    public async Task RunOnceAsync(CancellationToken cancellationToken)
    {
        await using var scope = _scopes.CreateAsyncScope();
        var import = scope.ServiceProvider.GetRequiredService<IScopedImport>();
        await import.RunAsync(cancellationToken);
    }
}
```

##### How this code relates to the answer

The long-lived coordinator stores only the scope factory, not a scoped worker. Each operation creates an owned async scope and awaits the worker before scope disposal, preventing ordinary scope escape. The container owns the resolved worker; the coordinator does not dispose it separately. Concurrent calls create separate scopes, while shutdown must still await/cancel outstanding operations.

#### Edge cases

Passing a disposable does not transfer ownership; a shared reference is not permission for multiple independent disposers.

#### Trade-offs

One explicit owner is simplest; reference-counted leases can support sharing but add synchronization and failure complexity.

---

### 🔵 36.4 **(S)** How would you profile an allocation-heavy hot path in an OO design?

#### Interview-ready answer

Capture allocation stacks and representative runtime counters/traces, distinguish temporary churn from retained graphs, and measure bytes per operation and survival. Benchmark candidate layout/algorithm changes with realistic inputs/concurrency, then validate request throughput and tail latency on the deployed runtime.

#### Brief explanation

Measure allocation stacks, survival/live-set size, dispatch/inlining, locality, and contention on representative workloads. Optimize algorithms and layout before broad object-model changes. Structs can improve inline storage but introduce copying/boxing; pools can retain memory and require reliable reset. Compare end-to-end throughput and tail latency, not only a microbenchmark.

**Sources:** [Boxing and unboxing](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/types/boxing-and-unboxing)

#### Edge cases

Value types are not universally stack-allocated; they can be inline in heap objects/arrays or boxed. No fixed size threshold is a language law.

#### Trade-offs

Keep a clear API around an optimized kernel and add regression benchmarks to justify specialized complexity.

---

### 🔵 36.5 **(S)** Many requests contend on one shared mutable object. What are your options?

#### Interview-ready answer

Shorten locks, move slow work outside critical sections, batch, publish immutable snapshots, partition by key, or remove shared mutation through ownership redesign. Choose based on consistency and workload evidence. A concurrent dictionary cannot make an arbitrary multi-step invariant atomic.

#### Brief explanation

Protect the entire invariant, not individual field operations. A concurrent collection or Interlocked counter cannot automatically make a multi-step read/check/write protocol atomic. Use a private lock, single owner, or immutable snapshots with coordinated writers. Avoid I/O/callbacks while holding locks and define reentrancy/disposal semantics.

**Sources:** [Locking and compound invariants](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/lock) · [Managed threading contracts](https://learn.microsoft.com/en-us/dotnet/standard/threading/managed-threading-best-practices)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;

public sealed class InventoryCounter
{
    private readonly object _gate = new();
    private int _available;
    public InventoryCounter(int available)
    {
        if (available < 0) throw new ArgumentOutOfRangeException(nameof(available));
        _available = available;
    }
    public bool TryReserve(int quantity)
    {
        if (quantity <= 0) throw new ArgumentOutOfRangeException(nameof(quantity));
        lock (_gate)
        {
            if (_available < quantity) return false;
            _available -= quantity;
            return true;
        }
    }
    public int Available { get { lock (_gate) return _available; } }
}
```

##### How this code relates to the answer

The entire check-and-decrement transition is under one private lock, and the getter follows the same protocol. With availability 10, two concurrent reservations of 7 cannot both succeed. This protects one in-process instance, not inventory across service replicas; distributed persistence still needs its own concurrency protocol. The lock contains no I/O/callbacks. A dedicated System.Threading.Lock is an option on .NET 9/C# 13+, but object locking keeps this example portable.

#### Follow-up questions and answers

##### 🟣 Locking, immutability, partitioning, redesign?

Locking protects short atomic transitions; snapshots favor reads; partitioning isolates independent keys; redesign removes unnecessary sharing. Evaluate key skew and cross-partition operations. Preserve correctness before comparing speed.

#### Edge cases

Request state should not be shared in a singleton even if a lock makes access race-free; scope is part of correctness.

#### Trade-offs

Locks are simple for short transitions; snapshots favor reads; partitioning reduces independent contention but complicates cross-key consistency.

---

### 🔵 36.6 **(S)** What's the difference between latency and throughput pressure on an object model?

#### Interview-ready answer

Latency pressure concerns how long one operation, especially the tail, waits; throughput pressure concerns sustained completed work per time. Batching can improve throughput while increasing latency, and high concurrency can increase queueing/GC. Define both targets and measure saturation rather than optimizing one average.

#### Brief explanation

Measure allocation stacks, survival/live-set size, dispatch/inlining, locality, and contention on representative workloads. Optimize algorithms and layout before broad object-model changes. Structs can improve inline storage but introduce copying/boxing; pools can retain memory and require reliable reset. Compare end-to-end throughput and tail latency, not only a microbenchmark.

**Sources:** [Boxing and unboxing](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/types/boxing-and-unboxing)

#### Edge cases

Value types are not universally stack-allocated; they can be inline in heap objects/arrays or boxed. No fixed size threshold is a language law.

#### Trade-offs

Keep a clear API around an optimized kernel and add regression benchmarks to justify specialized complexity.

---

### 🔵 36.7 **(A)** How do you design object lifetimes for a system with high throughput and low latency?

#### Interview-ready answer

Keep request state isolated and short-lived, share immutable configuration safely, bound queues/caches, and pool only measured expensive resources with explicit leases. Minimize retained graphs and critical sections, align scopes with owned work, and verify tail latency under burst, cancellation, and shutdown conditions.

#### Brief explanation

Measure allocation stacks, survival/live-set size, dispatch/inlining, locality, and contention on representative workloads. Optimize algorithms and layout before broad object-model changes. Structs can improve inline storage but introduce copying/boxing; pools can retain memory and require reliable reset. Compare end-to-end throughput and tail latency, not only a microbenchmark.

**Sources:** [Boxing and unboxing](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/types/boxing-and-unboxing)

#### Edge cases

Value types are not universally stack-allocated; they can be inline in heap objects/arrays or boxed. No fixed size threshold is a language law.

#### Trade-offs

Keep a clear API around an optimized kernel and add regression benchmarks to justify specialized complexity.

---

### Quick Revision

#### 30-second answer

Large reachable graphs increase live memory and GC work; loading also adds I/O, materialization, and tracking. Use projections for reads and complete invariant state for transitions. Bound queues/caches, align scopes with work, and reduce contention through ownership/layout choices. Measure both throughput and tail latency under realistic bursts and shutdown.

#### Common interview traps

- A dump is a point-in-time snapshot; repeated comparable observations and lifecycle evidence are needed to establish a leak.
- Value types are not universally stack-allocated; they can be inline in heap objects/arrays or boxed. No fixed size threshold is a language law.
- Passing a disposable does not transfer ownership; a shared reference is not permission for multiple independent disposers.
- Request state should not be shared in a singleton even if a lock makes access race-free; scope is part of correctness.

---

## 37. Paradigm Choice

### 🔵 37.1 **(S)** When is OOP the right paradigm?

#### Interview-ready answer

It fits identity-rich domains, controlled state transitions, resource lifecycles, and interchangeable collaborators. The value comes from coherent boundaries and contracts, not class count. Use pure functions within the model where stateful objects add no benefit.

#### Brief explanation

Match style to the problem: objects for identity/lifecycle, pure functions for calculations, data-oriented layouts for bulk kernels, and direct procedural code for simple sequencing. Combine them behind explicit conversion/ownership boundaries. Evaluate clarity and constraints using a representative slice rather than choosing by ideology.

**Sources:** [C# object-oriented techniques](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/)

#### Follow-up questions and answers

##### 🟣 When is it wrong?

When the model adds identity and indirection to simple transformations or bulk homogeneous computation without useful invariants/lifetimes. A data pipeline or direct function may be clearer and faster. The wrong choice is forcing the paradigm rather than using it selectively.

#### Edge cases

Pure functions do not eliminate external effects; data-oriented kernels still need domain validation at entry.

#### Trade-offs

A mixed design can be pragmatic if each boundary has a purpose; unnecessary model conversion can outweigh the benefit.

---

### 🔵 37.2 **(S)** When is functional programming a better fit?

#### Interview-ready answer

It fits deterministic calculations, transformations, and immutable state processing where explicit inputs/outputs reduce hidden effects. It can simplify concurrency and testing. External I/O and lifecycle still need a deliberate imperative boundary.

#### Brief explanation

Match style to the problem: objects for identity/lifecycle, pure functions for calculations, data-oriented layouts for bulk kernels, and direct procedural code for simple sequencing. Combine them behind explicit conversion/ownership boundaries. Evaluate clarity and constraints using a representative slice rather than choosing by ideology.

**Sources:** [C# object-oriented techniques](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/)

#### Follow-up questions and answers

##### 🟣 What does it offer that OOP doesn't?

Pure-function composition, referential transparency, and immutable-data reasoning are emphasized directly. OOP languages can implement these techniques too, so the distinction is emphasis and design style rather than an absolute inability of classes to use pure functions.

#### Edge cases

Pure functions do not eliminate external effects; data-oriented kernels still need domain validation at entry.

#### Trade-offs

A mixed design can be pragmatic if each boundary has a purpose; unnecessary model conversion can outweigh the benefit.

---

### 🔵 37.3 **(S)** When is data-oriented design a better fit?

#### Interview-ready answer

When bulk computation is constrained by locality, vectorization, and memory bandwidth, organize data for access patterns rather than object identity. Use contiguous storage/columns where appropriate. Keep domain validation at the boundary and prove the optimization with representative profiles.

#### Brief explanation

Measure allocation stacks, survival/live-set size, dispatch/inlining, locality, and contention on representative workloads. Optimize algorithms and layout before broad object-model changes. Structs can improve inline storage but introduce copying/boxing; pools can retain memory and require reliable reset. Compare end-to-end throughput and tail latency, not only a microbenchmark.

**Sources:** [Boxing and unboxing](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/types/boxing-and-unboxing)

#### Follow-up questions and answers

##### 🟣 What does it offer?

Predictable layout, fewer pointer hops, efficient batching/SIMD, and reduced per-object overhead. It can make evolving heterogeneous behavior harder, so isolate the kernel rather than forcing the entire application into column arrays.

#### Edge cases

Value types are not universally stack-allocated; they can be inline in heap objects/arrays or boxed. No fixed size threshold is a language law.

#### Trade-offs

Keep a clear API around an optimized kernel and add regression benchmarks to justify specialized complexity.

---

### 🔵 37.4 **(S)** Can you combine paradigms in one system?

#### Interview-ready answer

Yes: OO can own lifecycle and invariants, functional code can calculate, and data-oriented kernels can process bulk data. Make conversions and ownership explicit at boundaries. Mixing is useful when each style solves a real problem, not when it introduces competing conventions for the same task.

#### Brief explanation

Match style to the problem: objects for identity/lifecycle, pure functions for calculations, data-oriented layouts for bulk kernels, and direct procedural code for simple sequencing. Combine them behind explicit conversion/ownership boundaries. Evaluate clarity and constraints using a representative slice rather than choosing by ideology.

**Sources:** [C# object-oriented techniques](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/)

#### Follow-up questions and answers

##### 🟣 How do you avoid unnecessary complexity?

Use shared error/ownership conventions, a small number of deliberate boundaries, and simple data conversions. Avoid duplicate models or frameworks unless they isolate a real constraint. Review one end-to-end workflow to ensure the mixed design remains understandable.

#### Edge cases

Pure functions do not eliminate external effects; data-oriented kernels still need domain validation at entry.

#### Trade-offs

A mixed design can be pragmatic if each boundary has a purpose; unnecessary model conversion can outweigh the benefit.

---

### 🔵 37.5 **(S)** What are the signs that an OO model is fighting the domain?

#### Interview-ready answer

Excessive subclasses for data labels, unsupported overrides, constant downcasts, duplicated rules, and large graphs for simple transformations suggest mismatch. Revisit capabilities and consistency boundaries. The remedy may be better OO modeling or a simpler paradigm, not automatically abandoning objects.

#### Brief explanation

Evaluate one real workflow, one failure path, and one likely change. Ask which invariant, variation, ownership, or compatibility boundary each type protects. Use change history, dependency graphs, test setup, and operational evidence. Metrics are prompts for investigation, not proof that a design must be split or generalized.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Edge cases

A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

#### Trade-offs

Prefer the simplest design meeting constraints, with reversible seams and measured optimized kernels.

---

### 🔵 37.6 **(L)** How do you decide the primary paradigm for a new system?

#### Interview-ready answer

Identify dominant domain behavior, state/identity, effects, performance constraints, and team competence. Prototype a representative success/failure slice and compare clarity/testing/cost. Choose a default style while permitting justified local alternatives.

#### Brief explanation

Match style to the problem: objects for identity/lifecycle, pure functions for calculations, data-oriented layouts for bulk kernels, and direct procedural code for simple sequencing. Combine them behind explicit conversion/ownership boundaries. Evaluate clarity and constraints using a representative slice rather than choosing by ideology.

**Sources:** [C# object-oriented techniques](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/)

#### Edge cases

Pure functions do not eliminate external effects; data-oriented kernels still need domain validation at entry.

#### Trade-offs

A mixed design can be pragmatic if each boundary has a purpose; unnecessary model conversion can outweigh the benefit.

---

### 🔵 37.7 **(A)** How do you evaluate a mixed-paradigm design?

#### Interview-ready answer

Trace ownership, data conversion, invariants, and error semantics across boundaries. Check that each paradigm has a clear purpose and does not duplicate rules. Validate operational behavior and maintainability with real changes, not only stylistic consistency.

#### Brief explanation

Evaluate one real workflow, one failure path, and one likely change. Ask which invariant, variation, ownership, or compatibility boundary each type protects. Use change history, dependency graphs, test setup, and operational evidence. Metrics are prompts for investigation, not proof that a design must be split or generalized.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Edge cases

A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

#### Trade-offs

Prefer the simplest design meeting constraints, with reversible seams and measured optimized kernels.

---

### Quick Revision

#### 30-second answer

Choose the dominant style from domain identity, transformations, bulk layout, effects, and constraints. Mixed paradigms are useful when each boundary has a clear purpose. Keep ownership/error conventions consistent and avoid unnecessary model conversion. Prototype representative workflows and evaluate clarity, testing, change cost, and measured performance.

#### Common interview traps

- Pure functions do not eliminate external effects; data-oriented kernels still need domain validation at entry.
- Value types are not universally stack-allocated; they can be inline in heap objects/arrays or boxed. No fixed size threshold is a language law.
- A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

---

## 38. Architectural Governance

### 🔵 38.1 **(S)** What are dependency rules?

#### Interview-ready answer

They specify allowed references and interactions between modules/layers, including public surfaces and ownership. Examples include Domain not referencing Infrastructure and modules communicating through contracts. They should protect meaningful change/correctness boundaries rather than merely enforce folder aesthetics.

#### Brief explanation

Automate critical structural rules and keep human review for semantics. Assign public-contract owners, record decisions/exceptions, and ratchet legacy violations rather than blocking all work. Track source references and runtime/data coupling separately. Let teams choose internal implementations while standardizing cross-team guarantees.

**Sources:** [Traditional layers and Clean dependency direction](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)

#### Follow-up questions and answers

##### 🟣 How do you enforce them?

Use project visibility/reference restrictions, architecture tests, API review, and CI gates. Baseline legacy violations and prevent new ones. Include runtime/shared-database rules that static source checks cannot fully capture.

#### Edge cases

A reference-only test can miss type/member coupling or shared-database access; prove rules with deliberate violating fixtures.

#### Trade-offs

Guardrails scale consistency; overly broad central approval and stylistic tests create noise and reduce useful autonomy.

---

### 🔵 38.2 **(S)** What is an architecture test?

#### Interview-ready answer

It automates structural constraints such as forbidden dependencies, cycles, visibility, and naming/lifecycle rules. It complements behavioral tests and human review. Keep rules small, explain their purpose, and test that a deliberate violation is detected.

#### Brief explanation

Automate critical structural rules and keep human review for semantics. Assign public-contract owners, record decisions/exceptions, and ratchet legacy violations rather than blocking all work. Track source references and runtime/data coupling separately. Let teams choose internal implementations while standardizing cross-team guarantees.

**Sources:** [Traditional layers and Clean dependency direction](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)

#### Follow-up questions and answers

##### 🟣 What should it cover?

Cover critical dependency direction, module isolation, public API restrictions, and cycle prevention. Add selected rules for domain/framework leakage or unsupported extension patterns. Do not encode every stylistic preference as architecture; excessive rules create suppression noise.

#### Edge cases

A reference-only test can miss type/member coupling or shared-database access; prove rules with deliberate violating fixtures.

#### Trade-offs

Guardrails scale consistency; overly broad central approval and stylistic tests create noise and reduce useful autonomy.

---

### 🔵 38.3 **(S)** How do you review an abstraction before it's merged?

#### Interview-ready answer

Ask what consumer need, variation, or failure boundary it protects; inspect real usage and a second implementation/change scenario. Review semantics, ownership, errors, cancellation, and versioning. Compare a direct alternative and reject a pass-through interface with no useful contract.

#### Brief explanation

Evaluate one real workflow, one failure path, and one likely change. Ask which invariant, variation, ownership, or compatibility boundary each type protects. Use change history, dependency graphs, test setup, and operational evidence. Metrics are prompts for investigation, not proof that a design must be split or generalized.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Edge cases

A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

#### Trade-offs

Prefer the simplest design meeting constraints, with reversible seams and measured optimized kernels.

---

### 🔵 38.4 **(S)** How do you review an inheritance hierarchy?

#### Interview-ready answer

Check substitutability, construction, protected representation, hook sequencing, unsupported operations, and extension tests. Trace behavior through a base reference and inspect cross-type equality. Prefer composition when subclasses represent independent policies rather than stable specialization.

#### Brief explanation

Think in consumer guarantees: accepted inputs, successful results, failures, effects, ownership, and state history. A provider that accepts only a narrower subset or disposes a borrowed input can break clients despite identical signatures. Write one reusable contract suite and execute it against each implementation. C# nullability/analyzers help, but semantic rules require tests and review.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public interface IReadDocumentStore
{
    Task<string?> ReadAsync(string key, CancellationToken cancellationToken);
}
public interface IWriteDocumentStore
{
    Task WriteAsync(string key, string content, CancellationToken cancellationToken);
}
public sealed class DocumentPublisher
{
    private readonly IWriteDocumentStore _store;
    public DocumentPublisher(IWriteDocumentStore store) =>
        _store = store ?? throw new ArgumentNullException(nameof(store));
    public Task PublishAsync(string key, string content, CancellationToken cancellationToken)
    {
        if (string.IsNullOrWhiteSpace(key)) throw new ArgumentException("Key required", nameof(key));
        ArgumentNullException.ThrowIfNull(content);
        return _store.WriteAsync(key, content, cancellationToken);
    }
}
```

##### How this code relates to the answer

The consumer requires writing explicitly. A read-only store implements only IReadDocumentStore and cannot be passed to DocumentPublisher through ordinary typed code. This removes the production equivalent of a subtype throwing from every unsupported Fly/Save operation. Contract tests must still prove each writer accepts valid inputs and preserves the documented effects; interface implementation alone does not prove LSP.

#### Edge cases

Exception subtype relationships alone do not prove compatibility; undocumented new failure conditions can break recovery.

#### Trade-offs

Split unsupported capabilities rather than throwing from valid base operations; preserve guarantees when adding stronger behavior.

---

### 🔵 38.5 **(S)** How do you handle a legacy system that violates every rule?

#### Interview-ready answer

Do not block all delivery or rewrite everything. Map risks, baseline violations, add tests around valuable workflows, and establish one safe seam. Ratchet new-code rules and migrate incrementally with compatibility adapters, telemetry, and rollback.

#### Brief explanation

Capture observable behavior before moving code, including failures, effect ordering, ownership, and concurrency. Introduce one seam behind the existing API, migrate a vertical slice, and compare results/telemetry. Keep adapters while consumers move. Separate intentional bug fixes from structural refactoring so regressions can be attributed and rolled back.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;

public interface IDiscountPolicy
{
    decimal Calculate(decimal subtotal);
}
public sealed class PercentageDiscount : IDiscountPolicy
{
    private readonly decimal _rate;
    public PercentageDiscount(decimal rate)
    {
        if (rate < 0 || rate > 1) throw new ArgumentOutOfRangeException(nameof(rate));
        _rate = rate;
    }
    public decimal Calculate(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        return subtotal * _rate;
    }
}
public sealed class PricingService
{
    private readonly IDiscountPolicy _discount;
    public PricingService(IDiscountPolicy discount) =>
        _discount = discount ?? throw new ArgumentNullException(nameof(discount));
    public decimal Net(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        decimal discount = _discount.Calculate(subtotal);
        if (discount < 0 || discount > subtotal)
            throw new InvalidOperationException("Policy violated discount contract");
        return subtotal - discount;
    }
}
```

##### How this code relates to the answer

PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Edge cases

Characterization tests can preserve defects; label known bugs and change them deliberately with new expectations.

#### Trade-offs

Incremental migration reduces risk and preserves delivery; temporary adapters add complexity that needs an owner/removal plan.

---

### 🔵 38.6 **(S)** How do you modernize a legacy object model incrementally?

#### Interview-ready answer

Characterize behavior, clarify ownership, extract one cohesive responsibility, and migrate a vertical slice behind the existing contract. Separate behavior-preserving moves from rule changes. Keep supported consumers working until adoption permits removal.

#### Brief explanation

Capture observable behavior before moving code, including failures, effect ordering, ownership, and concurrency. Introduce one seam behind the existing API, migrate a vertical slice, and compare results/telemetry. Keep adapters while consumers move. Separate intentional bug fixes from structural refactoring so regressions can be attributed and rolled back.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Practical example

The explained code under question 38.5 in this section provides the relevant mechanism: PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Follow-up questions and answers

##### 🟣 What are the first steps?

Inventory use cases, failure incidents, dependencies, and resource lifetimes; add characterization/contract tests around a high-value boundary. Choose a reversible extraction with measurable benefit and an owner. Avoid starting with a universal framework redesign.

##### 🟣 What are the risks?

Undocumented behavior, transaction/effect ordering changes, duplicate remote effects, broken external subclasses, and performance regressions. Mitigate with staged adapters, failure-injection tests, old-binary tests, canaries, and rollback plans.

#### Edge cases

Characterization tests can preserve defects; label known bugs and change them deliberately with new expectations.

#### Trade-offs

Incremental migration reduces risk and preserves delivery; temporary adapters add complexity that needs an owner/removal plan.

---

### 🔵 38.7 **(L)** What governance do you put around public abstractions?

#### Interview-ready answer

Require ownership, semantic documentation, compatibility baselines, realistic consumer examples, and extension tests. Review additions as long-lived commitments, publish deprecation policy, and avoid exposing internals accidentally. Keep approval proportional to risk rather than centralizing every private helper decision.

#### Brief explanation

A public/protected API is a long-lived semantic commitment. Specify construction, effects, ownership, thread safety, errors, cancellation, and versioning. Test realistic external implementations and old compiled consumers. Prefer narrow capabilities and adapters over exposing representation or undocumented lifecycle hooks.

**Sources:** [Source, binary, and behavioral compatibility](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/breaking-changes) · [Default interface evolution](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System.Threading;
using System.Threading.Tasks;

public interface IDocumentReader
{
    Task<string?> ReadAsync(string key, CancellationToken cancellationToken);
}
public interface IBatchDocumentReader : IDocumentReader
{
    Task<string?[]> ReadManyAsync(string[] keys, CancellationToken cancellationToken);
}
```

##### How this code relates to the answer

The old interface is unchanged, so old implementations remain valid. New consumers can require IBatchDocumentReader or negotiate it at a boundary and use a documented fallback. The new operation must define ordering, partial failure, limits, and cancellation before release. This example uses a new capability rather than pretending every old reader supports a stronger batch guarantee; test old binaries and semantic behavior separately.

#### Edge cases

Adding overloads can create source ambiguity; changing defaults or hook order can break behavior without a CLR signature change.

#### Trade-offs

Small stable surfaces ease evolution; extensibility adds testing/support burden and should match actual consumer needs.

---

### 🔵 38.8 **(A)** How do you balance consistency and team autonomy in a large org?

#### Interview-ready answer

Standardize cross-team contracts, dependency direction, security/ownership expectations, and operational interfaces. Let teams choose reversible internal implementations within those boundaries. Use lightweight ADRs, automated guardrails, and owned exceptions instead of enforcing one class structure everywhere.

#### Brief explanation

Automate critical structural rules and keep human review for semantics. Assign public-contract owners, record decisions/exceptions, and ratchet legacy violations rather than blocking all work. Track source references and runtime/data coupling separately. Let teams choose internal implementations while standardizing cross-team guarantees.

**Sources:** [Traditional layers and Clean dependency direction](https://learn.microsoft.com/en-us/dotnet/architecture/modern-web-apps-azure/common-web-application-architectures)

#### Edge cases

A reference-only test can miss type/member coupling or shared-database access; prove rules with deliberate violating fixtures.

#### Trade-offs

Guardrails scale consistency; overly broad central approval and stylistic tests create noise and reduce useful autonomy.

---

### Quick Revision

#### 30-second answer

Govern a small set of meaningful dependency and public-contract rules with CI checks, ownership, and review. Baseline legacy violations and ratchet improvements through tested vertical slices. Keep exceptions explicit and time-bound. Standardize cross-team guarantees while allowing reversible internal choices; governance should reduce risk rather than enforce class-count dogma.

#### Common interview traps

- A reference-only test can miss type/member coupling or shared-database access; prove rules with deliberate violating fixtures.
- A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.
- Exception subtype relationships alone do not prove compatibility; undocumented new failure conditions can break recovery.
- Characterization tests can preserve defects; label known bugs and change them deliberately with new expectations.

---

## 39. Code Reading & Debugging

Read each snippet. What's wrong, and how would you fix it?

### 🔵 39.1 **(S)**

#### Original code

```csharp
class Bird { public virtual void Fly() { } }
class Penguin : Bird { public override void Fly() => throw new NotSupportedException(); }
```

#### What it does

The declarations compile with System imported. No output or exception occurs merely from declaring them. Calling Fly on a Penguin, including through a Bird reference, dispatches to the override and throws NotSupportedException.

#### What's wrong

The hierarchy promises flight at the base level but Penguin rejects it. This is a behavioral substitution defect if Bird.Fly promises supported flight. The empty base method also lacks meaningful semantics; the exception is not a compilation error.

#### Fix

Independent corrected type-definition example; imports are included.

```csharp
using System;

public abstract class Bird { }
public interface IFly { void Fly(); }
public interface ISwim { void Swim(); }
public sealed class Penguin : Bird, ISwim
{
    public void Swim() => Console.WriteLine("Swimming");
}
public sealed class Sparrow : Bird, IFly
{
    public void Fly() => Console.WriteLine("Flying");
}
public sealed class Duck : Bird, IFly, ISwim
{
    public void Fly() => Console.WriteLine("Flying");
    public void Swim() => Console.WriteLine("Swimming");
}
```

##### How the fix works

Bird no longer advertises unsupported flight. Flight callers accept IFly; Penguin cannot satisfy that parameter through ordinary typed code. Duck can combine capabilities without multiple class inheritance. The Console methods illustrate capability dispatch only, not real motion behavior. For production, apply the same split to read/write stores or plugin roles.

#### Verification

Test every IFly implementation through the same contract and verify unsupported types cannot enter flight workflows. Preserve old public APIs through adapters/deprecation before removing Fly from a released Bird contract.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

---

### 🔵 39.2 **(S)**

#### Original code

```csharp
class Base { public Base() { Initialize(); } public virtual void Initialize() { } }
class Derived : Base { private int _value; public override void Initialize() { _value = 42; } }
```

#### What it does

Constructing Derived calls Base, which invokes Derived.Initialize before the derived constructor body. The override sets _value to 42. As shown, it does not dereference null and produces no output.

#### What's wrong

The virtual call during construction is dangerous, but this exact override is not automatically defective at runtime. A later override depending on constructor-body-initialized state can fail. Do not claim the assignment is reset to zero afterward or that every derived field is null.

#### Fix

Independent corrected type-definition example; imports are included.

```csharp
public class Base
{
    public Base() { }
    public virtual void Initialize() { }
}
public sealed class Derived : Base
{
    private readonly int _value;
    public int Value => _value;
    public Derived() { _value = 42; }
}
```

##### How the fix works

Base no longer dispatches during construction. Derived establishes its own value in its constructor body, and Value is 42 after successful creation. The retained Initialize member is a compatibility placeholder with no construction role; remove/deprecate it separately if it has no supported use.

#### Verification

Verify Value is 42 and no override is called from constructors. Enable CA2214 and test a derived type with constructor-injected dependencies. Construction order is deterministic; intermittent production symptoms require additional evidence.

**Sources:** [Constructor execution specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/classes#1511-instance-constructors) · [CA2214](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca2214)

---

### 🔵 39.3 **(S)**

#### Original code

```csharp
class A { public void M() => Console.WriteLine("A"); }
class B : A { public new void M() => Console.WriteLine("B"); }
A a = new B();
a.M();
```

#### What it does

As a complete modern C# file, statements after the class declarations cause CS8803. If the final two lines are placed in Main, the output is A because M is nonvirtual and B.M hides it.

#### What's wrong

Distinguish the file-layout compilation error from legal member hiding. New does not override a virtual slot. If runtime polymorphism was intended, the design is wrong; if hiding was intentional, the behavior is legal and should be documented.

#### Fix

Independent corrected type-definition example; imports are included.

```csharp
using System;

class A { public virtual void M() => Console.WriteLine("A"); }
class B : A { public override void M() => Console.WriteLine("B"); }
class Program
{
    static void Main()
    {
        A a = new B();
        a.M(); // B
    }
}
```

##### How the fix works

Main fixes statement placement. Virtual/override make the selected M slot dispatch to B at runtime through the A reference. If the requirement was intentionally static hiding, keep new and expect A instead; do not change behavior without confirming the intended contract.

#### Verification

Test calls through A and B references, overload selection separately, and source/binary compatibility if changing a public member from nonvirtual to virtual.

**Sources:** [C# polymorphism](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/polymorphism) · [Override and covariant returns](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override)

---

### 🔵 39.4 **(S)**

#### Original code

```csharp
class Order {
    public Guid Id { get; set; }
    public List<Line> Lines { get; set; } = new();
    public void AddLine(Line l) => Lines.Add(l);
    public decimal Total() => Lines.Sum(l => l.Price);
}
```

#### What it does

Assuming Line and imports exist, AddLine appends without validation and Total sums Price for current lines. Empty lines sum to zero. No quantity semantics are shown, so do not assert that multiplication is necessarily missing.

#### What's wrong

Lines can be replaced, cleared, set to null, or mutated directly; Id can change; null/mutable elements can bypass rules. Missing Line/imports are excerpt context, not proof of a domain bug. The type has no explicit identity, line-validity, or lifecycle contract.

#### Fix

Independent corrected type-definition example; imports are included.

```csharp
using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.Linq;

public sealed class OrderLine
{
    public string Sku { get; }
    public int Quantity { get; }
    public decimal UnitPrice { get; }
    public OrderLine(string sku, int quantity, decimal unitPrice)
    {
        if (string.IsNullOrWhiteSpace(sku)) throw new ArgumentException("SKU required", nameof(sku));
        if (quantity <= 0) throw new ArgumentOutOfRangeException(nameof(quantity));
        if (unitPrice < 0) throw new ArgumentOutOfRangeException(nameof(unitPrice));
        (Sku, Quantity, UnitPrice) = (sku, quantity, unitPrice);
    }
}
public sealed class Order
{
    private readonly List<OrderLine> _lines = new();
    private readonly ReadOnlyCollection<OrderLine> _view;
    public Guid Id { get; }
    public bool IsConfirmed { get; private set; }
    public IReadOnlyList<OrderLine> Lines => _view;
    public decimal Total => _lines.Sum(x => x.UnitPrice * x.Quantity);
    public Order(Guid id)
    {
        if (id == Guid.Empty) throw new ArgumentException("ID required", nameof(id));
        Id = id;
        _view = _lines.AsReadOnly();
    }
    public void AddLine(OrderLine line)
    {
        ArgumentNullException.ThrowIfNull(line);
        if (IsConfirmed) throw new InvalidOperationException("Order already confirmed");
        _lines.Add(line);
    }
    public void Confirm()
    {
        if (IsConfirmed) throw new InvalidOperationException("Order already confirmed");
        if (_lines.Count == 0) throw new InvalidOperationException("At least one line required");
        IsConfirmed = true;
    }
}
```

##### How the fix works

OrderLine validates before assignment and exposes immutable values. Order owns membership and exposes a wrapper rather than the List itself. AddLine rejects mutation after confirmation; Confirm validates the cross-field state before committing. A line with quantity 2 and unit price 125 contributes 250 to Total. The view is live, not a snapshot, and the type assumes externally serialized use; persistence concurrency and multi-currency rules are outside this example.

#### Verification

Test empty confirmation, invalid quantities/prices/IDs, null lines, mutation after confirmation, and attempts to mutate the returned collection. Verify persistence rehydration and concurrency separately. The corrected example introduces an explicit quantity/unit-price model rather than claiming the original Line.Price had that meaning.

**Sources:** [Record equality and shallow copying](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/record)

---

### 🔵 39.5 **(S)**

#### Original code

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

#### What it does

As a complete file, the statements after Customer cause CS8803. With them in Main, Contains normally prints False after the name changes, because lookup hashes Bob while insertion hashed Alice. A hash collision can alter the observation, so False is not an unconditional language guarantee.

#### What's wrong

GetHashCode depends on mutable Name while Equals remains reference equality. That alone does not violate equal-implies-equal-hash for two different customers, but it violates key stability while stored. Null Name can also throw. Overriding Equals alone would not repair the mutable hash.

#### Fix

Independent corrected type-definition example; imports are included.

```csharp
using System;
using System.Collections.Generic;

public sealed class Customer
{
    public Guid Id { get; }
    public string Name { get; private set; }
    public Customer(Guid id, string name)
    {
        if (id == Guid.Empty) throw new ArgumentException("ID required", nameof(id));
        Id = id;
        Rename(name);
    }
    public void Rename(string name)
    {
        if (string.IsNullOrWhiteSpace(name)) throw new ArgumentException("Name required", nameof(name));
        Name = name;
    }
}
class Program
{
    static void Main()
    {
        var customer = new Customer(Guid.NewGuid(), "Alice");
        var ids = new HashSet<Guid> { customer.Id };
        customer.Rename("Bob");
        Console.WriteLine(ids.Contains(customer.Id)); // True
    }
}
```

##### How the fix works

The set indexes an immutable ID rather than mutable display state. Rename changes Name but not Id, so lookup remains true. Customer deliberately retains default reference equality; use a separate identity comparer if logical entity equality is needed. The collection still retained the original object in the broken example even when hash lookup failed.

#### Verification

Test rename and unrelated updates, stable key lookup/removal, and comparer consistency. Audit other hash keys for mutable participating fields and avoid persisting hash codes as identity.

**Sources:** [Equals/GetHashCode requirements](https://learn.microsoft.com/en-us/dotnet/api/system.object.gethashcode?view=net-10.0)

---

### 🔵 39.6 **(S)**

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

#### What it does

The interface is legal with System.Collections.Generic and System.Linq.Expressions imported. It has no output by itself and does not inherently fail compilation. Implementers must provide every required member.

#### What's wrong

It mixes query/write roles, transaction ownership, persistence commit, and logging. Find exposes provider expression translation semantics. This can force unsupported methods and large mock setups; the issue is contract cohesion, not that ten methods is automatically invalid.

#### Fix

Independent corrected type-definition example; imports are included.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record OrderSummary(Guid Id, decimal Total);
public interface IOrderReader
{
    Task<OrderSummary?> FindAsync(Guid id, CancellationToken cancellationToken);
}
public interface IOrderWriter
{
    Task SaveAsync(OrderSummary order, CancellationToken cancellationToken);
}
public sealed class OrderReport
{
    private readonly IOrderReader _reader;
    public OrderReport(IOrderReader reader) =>
        _reader = reader ?? throw new ArgumentNullException(nameof(reader));
    public Task<OrderSummary?> FindAsync(Guid id, CancellationToken cancellationToken)
    {
        if (id == Guid.Empty) throw new ArgumentException("ID required", nameof(id));
        return _reader.FindAsync(id, cancellationToken);
    }
}
```

##### How the fix works

OrderReport depends only on the reading role, so write/transaction changes do not widen its dependency. Absence is explicit through a nullable summary and cancellation is propagated. Reader/writer are independent capabilities; a provider may implement both. This contract excerpt does not define a full aggregate repository or transaction protocol, and a remote implementation would need additional deadline/consistency semantics.

#### Verification

Map consumer roles, run contract tests per role, and integration-test expression/transaction semantics if retained. For a public interface, add narrow contracts/adapters first and keep old implementations valid during migration.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

---

### 🔵 39.7 **(S)**

#### Original code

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

#### What it does

With Order available, the excerpt is legal but incomplete. _email is never assigned and defaults to null; nullable analysis may warn. Process contains only a comment, so the shown code does not actually send email or throw from using _email.

#### What's wrong

The comment describes mixed responsibilities and the field shows a hidden concrete dependency with no valid construction. Diagnose the described workflow, but do not invent executed effects. Separate domain rules from orchestration and supply required effects explicitly.

#### Fix

Independent contract/processor excerpt. The host supplies a real IOrderCommitter and outbox worker; no transport/database implementation is claimed.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record Order(Guid Id);
public interface IOrderCommitter
{
    // Contract: atomically persist the order and a notification outbox record.
    Task CommitWithNotificationAsync(Order order, CancellationToken cancellationToken);
}
public sealed class OrderProcessor
{
    private readonly IOrderCommitter _committer;
    public OrderProcessor(IOrderCommitter committer) =>
        _committer = committer ?? throw new ArgumentNullException(nameof(committer));
    public Task ProcessAsync(Order order, CancellationToken cancellationToken)
    {
        ArgumentNullException.ThrowIfNull(order);
        if (order.Id == Guid.Empty) throw new ArgumentException("ID required", nameof(order));
        return _committer.CommitWithNotificationAsync(order, cancellationToken);
    }
}
```

##### How the fix works

The constructor makes the dependency required and the processor coordinates a meaningful commit port. Notification delivery is moved to an outbox worker so a database commit is not falsely presented as atomic with email. This is a contract excerpt: a real committer/worker must implement durable storage, idempotent handling, retries, and observability. Pricing/domain transitions are intentionally not invented from the empty original method.

#### Verification

Test validation and the required commit intent, integration-test atomic order/outbox persistence, and inject worker failure/redelivery. Preserve original effect ordering/compatibility when migrating a real implementation.

**Sources:** [DI lifetimes and disposal guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines)

---

### 🔵 39.8 **(S)**

#### Original code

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

#### What it does

Constructing Subscriber attaches its instance handler to Publisher.E. The publisher shown has no raise method, so no callback/output is demonstrated. Dispose does nothing, leaving the handler attached.

#### What's wrong

A long-lived publisher retains the subscriber through the delegate target. The empty Dispose fails the intended subscription cleanup contract. Nullable warnings on the event/signature are separate from retention. A collectible publisher/subscriber cycle without a live root is not itself a leak.

#### Fix

Independent corrected type-definition example; imports are included.

```csharp
using System;
using System.Threading;

public sealed class Publisher
{
    public event EventHandler? Changed;
    public void Notify() => Changed?.Invoke(this, EventArgs.Empty);
}
public sealed class Subscriber : IDisposable
{
    private Publisher? _publisher;
    public int Notifications { get; private set; }
    public Subscriber(Publisher publisher)
    {
        _publisher = publisher ?? throw new ArgumentNullException(nameof(publisher));
        publisher.Changed += Handle;
    }
    private void Handle(object? sender, EventArgs args) => Notifications++;
    public void Dispose()
    {
        Publisher? publisher = Interlocked.Exchange(ref _publisher, null);
        if (publisher is not null) publisher.Changed -= Handle;
    }
}
```

##### How the fix works

The subscriber retains the publisher needed for unsubscription, and Dispose removes the same named handler. Interlocked.Exchange makes repeated disposal remove it at most once. After disposal, later non-racing Notify calls do not increment Notifications. This example assumes serialized notification/handler use; an already-captured callback may still run during disposal, and Notifications is not a concurrent counter.

#### Verification

Notify before disposal, dispose twice, then notify and verify no later non-racing delivery. Run repeated lifecycle/heap-root tests and define concurrent in-flight callback semantics; unsubscription alone does not cancel a callback already captured for invocation.

**Sources:** [Dump and GC-root diagnostics](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-dump)

---

### Quick Revision

#### 30-second answer

Separate compilation errors from legal-but-misleading behavior, correctness defects, and performance/lifetime risks. Preserve the original snippet, state its actual observable behavior, and fix the root cause separately. Do not invent output from declarations or empty methods. Verify dispatch, invariant ownership, key stability, and deterministic subscription cleanup.

#### Common interview traps

- A constructor virtual call is dangerous, but the supplied assignment-only override does not automatically throw or lose its value.
- Statements after type declarations cause CS8803 as a complete file; method placement must be distinguished from dispatch semantics.
- A mutable-key lookup failure does not mean the object is unreachable by GC, and hash collisions prevent an unconditional output claim.
- A legal broad interface or empty workflow is not proof of an executed runtime failure.

---

## 40. Real-World Scenario Scripts

### 🔵 **S1. The God Object**

An `Order` class validates input, calculates discounts, persists itself, charges a card, and sends email. It's 2,000 lines and every change breaks something.

#### Interview-ready answer

Separate invariant ownership from orchestration and external effects, but preserve existing behavior before redesigning the workflow. Identify independent change reasons and introduce one seam at a time. Payment/persistence/email sequencing has partial-failure semantics, so a class split alone is insufficient: retain idempotency and use durable operation state/outbox where needed.

#### Follow-up questions and answers

##### 🟣 How would you identify the responsibilities?

Map methods, fields, dependencies, commit history, and business owners. Distinguish local order validity, variable pricing, storage, provider charging, and message delivery. Trace both success and failure paths so hidden transaction and retry responsibilities are not lost.

##### 🟣 How would you split them?

Keep Order transitions and local rules together; extract pricing policy, repository, gateway, and notification adapter. Use a thin application handler to coordinate the use case. Do not move all validation into a generic validator if it leaves Order freely mutable.

##### 🟣 How do you preserve behavior during the refactor?

Capture outputs, error conditions, effect ordering, and duplicate-request behavior. Extract one collaborator behind the old API and compare old/new execution. Keep adapters and feature flags for migration; separate intentional rule fixes from structural changes.

##### 🟣 What tests do you need first?

Characterization tests for representative orders and discounts, boundary/invalid-state tests, and failure-injection tests around persistence, payment, and notification. Verify retries do not duplicate effects and a crash between commit and publish is recoverable.

##### 🟣 How do you sequence the change without stopping delivery?

Start with the most isolated responsibility, migrate one vertical slice, release behind a reversible flag, and monitor outcomes. Keep old entry points delegating to new code. Assign removal ownership to temporary adapters so they do not become permanent complexity.

#### Evidence, root causes, and practical fixes

Capture observable behavior before moving code, including failures, effect ordering, ownership, and concurrency. Introduce one seam behind the existing API, migrate a vertical slice, and compare results/telemetry. Keep adapters while consumers move. Separate intentional bug fixes from structural refactoring so regressions can be attributed and rolled back.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Code example

Independent contract/processor excerpt. The host supplies a real IOrderCommitter and outbox worker; no transport/database implementation is claimed.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record Order(Guid Id);
public interface IOrderCommitter
{
    // Contract: atomically persist the order and a notification outbox record.
    Task CommitWithNotificationAsync(Order order, CancellationToken cancellationToken);
}
public sealed class OrderProcessor
{
    private readonly IOrderCommitter _committer;
    public OrderProcessor(IOrderCommitter committer) =>
        _committer = committer ?? throw new ArgumentNullException(nameof(committer));
    public Task ProcessAsync(Order order, CancellationToken cancellationToken)
    {
        ArgumentNullException.ThrowIfNull(order);
        if (order.Id == Guid.Empty) throw new ArgumentException("ID required", nameof(order));
        return _committer.CommitWithNotificationAsync(order, cancellationToken);
    }
}
```

##### How this code relates to the answer

The constructor makes the dependency required and the processor coordinates a meaningful commit port. Notification delivery is moved to an outbox worker so a database commit is not falsely presented as atomic with email. This is a contract excerpt: a real committer/worker must implement durable storage, idempotent handling, retries, and observability. Pricing/domain transitions are intentionally not invented from the empty original method.

#### Edge cases

Characterization tests can preserve defects; label known bugs and change them deliberately with new expectations.

#### Trade-offs

Incremental migration reduces risk and preserves delivery; temporary adapters add complexity that needs an owner/removal plan.

#### Verification

Verify totals/status/effect counts against a golden set, inject failures after each durable step, and canary the new path. Track error rates, duplicate operations, and latency; roll back routing without discarding durable operation records.

---

### 🔵 **S2. The Penguin Problem**

`Penguin` derives from `Bird` but `Fly()` throws `NotSupportedException`. Callers are surprised.

#### Interview-ready answer

The base contract promises a capability not every subtype supports. Separate the taxonomy from behavioral capabilities, so flight callers request IFly rather than Bird. Keep the supplied example for diagnosis, but apply the same reasoning to production read/write stores and plugins. Plan compatibility because removing a public base member breaks existing callers.

#### Follow-up questions and answers

##### 🟣 What's the design flaw?

The advertised base behavior is not substitutable if Fly promises successful flight for valid calls. A subtype that always throws rejects the base contract. If the base explicitly documented optional flight, the issue is a weak/misleading contract rather than that exact LSP promise.

##### 🟣 How would you remodel the types?

Keep Bird for genuinely common state and introduce IFly and ISwim independently. Penguin implements only supported capabilities. Consumers request the operation they need rather than checking concrete species or catching unsupported exceptions.

##### 🟣 What about a `Duck` that swims?

Duck can implement ISwim and IFly if both behaviors are supported. Multiple capability interfaces express independent operations without multiple class inheritance or a subclass for every capability combination.

##### 🟣 What about a `Sparrow` that flies?

Sparrow implements IFly and need not implement ISwim. A flight workflow accepts IFly, so an unsupported type cannot be passed through ordinary typed code.

##### 🟣 How would you evolve this without breaking existing callers?

Add capability contracts and adapters first, migrate flight consumers, and deprecate the misleading API. Keep legacy behavior during the support window; remove/change the old base contract in a planned breaking release if necessary.

#### Evidence, root causes, and practical fixes

Model the operation a caller requires, not a taxonomy that promises unsupported behavior. IFly and ISwim can be independent capabilities; the shared Bird concept need not expose flight. The same principle applies to read/write stores and plugin capabilities. Migrate public contracts with adapters and explicit negotiation rather than surprise runtime throws.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Code example

Independent corrected type-definition example; imports are included.

```csharp
using System;

public abstract class Bird { }
public interface IFly { void Fly(); }
public interface ISwim { void Swim(); }
public sealed class Penguin : Bird, ISwim
{
    public void Swim() => Console.WriteLine("Swimming");
}
public sealed class Sparrow : Bird, IFly
{
    public void Fly() => Console.WriteLine("Flying");
}
public sealed class Duck : Bird, IFly, ISwim
{
    public void Fly() => Console.WriteLine("Flying");
    public void Swim() => Console.WriteLine("Swimming");
}
```

##### How this code relates to the answer

Bird no longer advertises unsupported flight. Flight callers accept IFly; Penguin cannot satisfy that parameter through ordinary typed code. Duck can combine capabilities without multiple class inheritance. The Console methods illustrate capability dispatch only, not real motion behavior. For production, apply the same split to read/write stores or plugin roles.

#### Edge cases

Capability checks belong at boundaries; repeated consumer type tests can recreate the same coupling.

#### Trade-offs

Capabilities avoid false substitution; too many trivial interfaces can still fragment the design.

#### Verification

Run shared capability tests for all supported implementations and compile representative consumers. Verify old APIs remain available during migration and no new implementation is forced to provide an unsupported operation.

---

### 🔵 **S3. The Constructor Virtual Call**

A base constructor calls a virtual method that a derived class overrides. The derived class's fields are still null. Production throws intermittently.

#### Interview-ready answer

The override executes before the derived constructor body completes, so constructor-body-established dependencies/invariants may be unavailable. Not all derived fields are necessarily null because field initializers can already have run. Intermittency needs additional evidence, such as differing subclasses or early publication; the initialization ordering itself is deterministic.

#### Follow-up questions and answers

##### 🟣 Why does this happen?

Virtual dispatch uses the actual derived type even while the base constructor is running. The derived constructor body has not established its state. Inspect which fields are assigned by initializers versus the body and whether this escapes to callbacks/threads.

##### 🟣 How would you restructure initialization?

Remove the overridable call, initialize base-owned state nonvirtually, and inject ready collaborators. Use a factory for fallible/async readiness and return only a valid object. Do not replace the bug with an optional Initialize method callers can forget.

##### 🟣 What's the general rule?

Do not invoke overridable instance behavior from constructors or publish this before valid construction completes. Sealing a derived class does not retroactively make a base-constructor call safe when the override still needs constructor-body state.

##### 🟣 How would you detect this in a codebase?

Enable CA2214 explicitly, inspect constructor call chains, and test representative subclasses whose dependencies are assigned in constructor bodies. Review event subscriptions and callbacks that expose partially constructed objects.

#### Evidence, root causes, and practical fixes

Default initialization, field initializers, constructor bodies, and object initializers are separate stages. A derived field initializer can run before the base constructor body, but derived constructor-body assignments are not complete when the base calls an override. Avoid publishing this or performing overridable callbacks until valid construction is complete.

**Sources:** [Constructor execution specification](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/language-specification/classes#1511-instance-constructors) · [CA2214](https://learn.microsoft.com/en-us/dotnet/fundamentals/code-analysis/quality-rules/ca2214)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;

public abstract class ImportJob
{
    public string Source { get; }
    protected ImportJob(string source)
    {
        if (string.IsNullOrWhiteSpace(source)) throw new ArgumentException("Source required", nameof(source));
        Source = source; // No overridable call.
    }
    public abstract int Parse(string row);
}
public sealed class CsvImportJob : ImportJob
{
    private readonly char _separator;
    public CsvImportJob(string source, char separator) : base(source)
    {
        _separator = separator;
    }
    public override int Parse(string row)
    {
        ArgumentNullException.ThrowIfNull(row);
        return row.Split(_separator).Length;
    }
}
```

##### How this code relates to the answer

The base validates only base-owned data and never dispatches into the derived object during construction. The derived body assigns its separator before Parse can be called by ordinary consumers. Parsing "sku,quantity,price" with comma returns 3 after construction. This is a dispatch/lifecycle example, not a complete CSV parser; quoted-field parsing would require a real parser.

#### Edge cases

The supplied _value = 42 override can succeed; the danger is early dispatch, not an automatic null exception in every example.

#### Trade-offs

Use constructor injection/nonvirtual setup; use a factory for fallible or asynchronous readiness rather than an optional Initialize ritual.

#### Verification

Verify no override executes during construction, enable the analyzer in CI, and test missing/invalid dependencies. If production was intermittent, confirm the additional type/publication path rather than declaring the deterministic ordering alone explains randomness.

---

### 🔵 **S4. The Event Leak**

A singleton publishes an event. Transient subscribers subscribe on construction and never unsubscribe. Memory is 4 GB after a few days.

#### Interview-ready answer

The singleton's event delegates keep subscriber targets reachable, retaining their object graphs beyond the intended lifetime. Confirm the root path and growing subscriber count rather than inferring a leak solely from process memory. Fix deterministic subscription ownership and test repeated create/dispose cycles.

#### Follow-up questions and answers

##### 🟣 Why?

The publisher is a live root and its invocation list strongly references handler targets. GC cannot collect those subscribers while the references remain. Repeated construction can also duplicate notifications and retain scoped resources.

##### 🟣 How would you find it in production?

Compare comparable heap snapshots, identify growing subscriber instances, and inspect roots through the publisher's delegates. Correlate active subscription count with completed scopes and distinguish managed retention from native memory or allocation churn.

##### 🟣 How would you fix it?

Store the publisher/handler or a disposable subscription token and unsubscribe when the subscriber scope ends. Ensure Dispose is actually called by its owner. Define whether an in-flight callback may finish after unsubscription.

##### 🟣 How would you design an event system that doesn't leak by construction?

Make Subscribe return an owned token, align tokens with scopes, and expose subscription metrics. A scoped bus or owned stream consumer can simplify lifetimes. Weak references are optional-delivery tools, not a guarantee for mandatory business processing.

##### 🟣 What if you can't change the publisher?

Wrap subscription in an adapter/token owned by the consumer and remove the named/stored handler on disposal. For a UI event, a suitable weak-event mechanism may help. If no unsubscribe API exists, isolate or replace the integration and bound its lifetime explicitly.

#### Evidence, root causes, and practical fixes

The reference path is often a long-lived root to publisher to delegate to subscriber to its dependencies. Disposing a subscriber only helps if cleanup removes the handler/token. Store the delegate or named handler, align ownership with a scope, and define in-flight callback behavior. Weak subscriptions avoid strong retention but can lose delivery and still need dead-entry cleanup.

**Sources:** [Dump and GC-root diagnostics](https://learn.microsoft.com/en-us/dotnet/core/diagnostics/dotnet-dump)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Threading;

public sealed class Publisher
{
    public event EventHandler? Changed;
    public void Notify() => Changed?.Invoke(this, EventArgs.Empty);
}
public sealed class Subscriber : IDisposable
{
    private Publisher? _publisher;
    public int Notifications { get; private set; }
    public Subscriber(Publisher publisher)
    {
        _publisher = publisher ?? throw new ArgumentNullException(nameof(publisher));
        publisher.Changed += Handle;
    }
    private void Handle(object? sender, EventArgs args) => Notifications++;
    public void Dispose()
    {
        Publisher? publisher = Interlocked.Exchange(ref _publisher, null);
        if (publisher is not null) publisher.Changed -= Handle;
    }
}
```

##### How this code relates to the answer

The subscriber retains the publisher needed for unsubscription, and Dispose removes the same named handler. Interlocked.Exchange makes repeated disposal remove it at most once. After disposal, later non-racing Notify calls do not increment Notifications. This example assumes serialized notification/handler use; an already-captured callback may still run during disposal, and Notifications is not a concurrent counter.

#### Edge cases

A collectible cycle without a live root is not itself a managed leak; a long-lived publisher is the important retention source.

#### Trade-offs

Deterministic tokens give clear ownership; weak events fit optional UI observation, not mandatory business effects.

#### Verification

Run a soak test with repeated subscriber lifecycles, verify subscription counts return to baseline, and inspect retained roots after cleanup. Test concurrent notification/disposal and duplicate subscription behavior.

---

### 🔵 **S5. The Mutable Key**

An object is stored in a `HashSet<T>`. After a property changes, `Contains` returns false. The object is still there but unreachable.

#### Interview-ready answer

Mutation changed the key's equality/hash state after insertion, invalidating the collection's lookup assumptions. The object is not GC-unreachable: the set still retains it and enumeration can find it. Replace the key with an immutable identity/value and test the actual comparer contract.

#### Follow-up questions and answers

##### 🟣 What contract was broken?

Hash/equality state must remain stable while the entry is stored. Equal objects must also have equal hashes. A hash code can change outside key use, but mutation while indexed breaks lookup correctness.

##### 🟣 How would you fix it?

Use an immutable ID/snapshot key or remove the entry before changing relevant state and reinsert under controlled ownership. Do not merely add Equals if the hash still depends on mutable Name.

##### 🟣 How would you detect other instances of this bug?

Audit key types/comparers and mutations of equality fields, add insert-mutate-lookup tests, and log safe key fingerprints around operations. Compare failed lookups with enumeration during diagnosis.

##### 🟣 What's the design rule?

Use stable immutable equality state for keys; keep mutable entity attributes outside hashing. Hashes are not persistent IDs, and concurrent collections do not repair unstable key semantics.

#### Evidence, root causes, and practical fixes

Hash collections store an entry using the hash/equality state at insertion. Mutation can change the lookup path without moving the entry. The object remains reachable through the collection even when Contains fails. Fix the design with an immutable key or controlled remove-before-change/reinsert protocol; changing to ConcurrentDictionary does not repair unstable key semantics.

**Sources:** [Equals/GetHashCode requirements](https://learn.microsoft.com/en-us/dotnet/api/system.object.gethashcode?view=net-10.0)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Collections.Generic;

public sealed class CustomerId : IEquatable<CustomerId>
{
    public Guid Value { get; }
    public CustomerId(Guid value)
    {
        if (value == Guid.Empty) throw new ArgumentException("ID required", nameof(value));
        Value = value;
    }
    public bool Equals(CustomerId? other) => other is not null && Value == other.Value;
    public override bool Equals(object? obj) => obj is CustomerId other && Equals(other);
    public override int GetHashCode() => Value.GetHashCode();
    public static bool operator ==(CustomerId? left, CustomerId? right) =>
        ReferenceEquals(left, right) || (left is not null && left.Equals(right));
    public static bool operator !=(CustomerId? left, CustomerId? right) => !(left == right);
}
public static class IdentityExample
{
    public static bool Lookup(Guid value)
    {
        var keys = new HashSet<CustomerId> { new CustomerId(value) };
        return keys.Contains(new CustomerId(value));
    }
}
```

##### How this code relates to the answer

All equality paths and hashing use the same immutable Guid. Lookup returns true for a nonempty Guid even though insertion and lookup use different reference instances. Sealing prevents a derived type from adding incompatible equality state. Mutable customer attributes should live outside CustomerId; changing a name cannot alter this key. Test null/operator behavior and equal-hash consistency; do not persist GetHashCode as the identifier.

#### Edge cases

Failure is not mathematically guaranteed for every pair because hashes can collide, but correctness cannot depend on a collision.

#### Trade-offs

Use immutable IDs for entities and owned immutable value keys; mutable content equality is unsafe for long-lived key use.

#### Verification

Test typed/object/operator equality, equal-hash consistency, null handling, and lookup/removal after unrelated entity updates. Include collision cases so tests do not confuse hash equality with object equality.

---

### 🔵 **S6. The Shared State Under Load**

A singleton with mutable state returns inconsistent results under load. Restarting fixes it temporarily.

#### Interview-ready answer

First decide whether the state belongs in a singleton. Request/tenant data should be isolated, not merely locked. For genuinely shared state, protect the full invariant with a coherent synchronization/publication protocol. Restart resets symptoms but does not diagnose the race or ownership defect.

#### Follow-up questions and answers

##### 🟣 What's happening?

Likely lost updates, mixed-version reads, unsafe publication, or request-state leakage through aliases. Other causes such as stale cache logic remain possible. Inspect all accesses and the intended scope before choosing a fix.

##### 🟣 How would you confirm?

Use controlled concurrent tests, instance/scope IDs, invariant checks, and traces of read-check-write operations. Reproduce under representative concurrency and examine lock/atomic coverage. Avoid relying on a test that passes once.

##### 🟣 What are your options for making it safe?

Remove unnecessary sharing, use a private lock for compound transitions, publish immutable snapshots with coordinated writers, or partition by independent key. Concurrent collections help only for the operations they guarantee.

##### 🟣 What are the trade-offs?

Locks can contend; snapshots allocate and may expose older complete versions; partitions complicate cross-key consistency and skew. Isolation may duplicate work but is often the correct model for request state.

##### 🟣 How would you prevent it structurally?

Keep per-request state scoped/local, share immutable configuration, define ownership for mutable state, and require concurrency contracts/tests for singletons. Validate DI lifetimes and prevent mutable aliases from escaping.

#### Evidence, root causes, and practical fixes

Protect the entire invariant, not individual field operations. A concurrent collection or Interlocked counter cannot automatically make a multi-step read/check/write protocol atomic. Use a private lock, single owner, or immutable snapshots with coordinated writers. Avoid I/O/callbacks while holding locks and define reentrancy/disposal semantics.

**Sources:** [Locking and compound invariants](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/lock) · [Managed threading contracts](https://learn.microsoft.com/en-us/dotnet/standard/threading/managed-threading-best-practices)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;

public sealed class InventoryCounter
{
    private readonly object _gate = new();
    private int _available;
    public InventoryCounter(int available)
    {
        if (available < 0) throw new ArgumentOutOfRangeException(nameof(available));
        _available = available;
    }
    public bool TryReserve(int quantity)
    {
        if (quantity <= 0) throw new ArgumentOutOfRangeException(nameof(quantity));
        lock (_gate)
        {
            if (_available < quantity) return false;
            _available -= quantity;
            return true;
        }
    }
    public int Available { get { lock (_gate) return _available; } }
}
```

##### How this code relates to the answer

The entire check-and-decrement transition is under one private lock, and the getter follows the same protocol. With availability 10, two concurrent reservations of 7 cannot both succeed. This protects one in-process instance, not inventory across service replicas; distributed persistence still needs its own concurrency protocol. The lock contains no I/O/callbacks. A dedicated System.Threading.Lock is an option on .NET 9/C# 13+, but object locking keeps this example portable.

#### Edge cases

Request state should not be shared in a singleton even if a lock makes access race-free; scope is part of correctness.

#### Trade-offs

Locks are simple for short transitions; snapshots favor reads; partitioning reduces independent contention but complicates cross-key consistency.

#### Verification

Stress the invariant with barriers/repeated runs, compare results to a serial model, and measure p95/p99 latency and throughput. Test shutdown/disposal races and tenant isolation, not only the happy path.

---

### 🔵 **S7. The ObjectDisposedException**

A service intermittently throws `ObjectDisposedException` after a dependency is shared across scopes.

#### Interview-ready answer

The consumer is using a resource after its owner ended the lifetime, often through a captive dependency, manually disposed injection, or background work escaping a scope. Trace creation, resolution, use, and disposal before changing registrations. Retrying the disposed instance does not fix ownership.

#### Follow-up questions and answers

##### 🟣 What's the ownership model here?

Identify the actual creator/container scope as owner and other references as borrowers. Sharing a scoped dependency across scopes is not an implicit ownership transfer. The owner must not dispose while permitted work is still running.

##### 🟣 How would you trace it?

Record safe instance/scope IDs and disposal/use timestamps, capture exception stacks, and inspect singleton fields, callbacks, and fire-and-forget tasks. Enable scope validation and review manually created/disposed services.

##### 🟣 What's the correct design?

Keep the dependency within its owning operation scope, await work before disposal, and use a factory/new scope for each background unit. Borrow long-lived dependencies without disposing them; do not promote a non-thread-safe DbContext to singleton to suppress the symptom.

##### 🟣 How would you prevent it in the future?

Document ownership, validate lifetimes at startup, ban manual disposal of container-owned borrowed services, and test scope escape/shutdown. Use explicit operation scopes and awaitable contracts rather than hidden background tasks.

#### Evidence, root causes, and practical fixes

Specify borrowed, owned, transferred, and retained references. The owner must wait for relevant asynchronous work before disposal, while borrowers must not end the shared resource's lifetime. Subscription tokens, leases, and operation-specific streams can be owned by a consumer even when the underlying provider is borrowed. Make this visible in documentation and scope structure.

**Sources:** [Dispose implementation and ownership](https://learn.microsoft.com/en-us/dotnet/standard/garbage-collection/implementing-dispose)

#### Code example

Contract/coordinator excerpt. Requires Microsoft.Extensions.DependencyInjection and a registered scoped IScopedImport implementation; the host owns the container.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;
using Microsoft.Extensions.DependencyInjection;

public interface IScopedImport
{
    Task RunAsync(CancellationToken cancellationToken);
}
public sealed class ImportCoordinator
{
    private readonly IServiceScopeFactory _scopes;
    public ImportCoordinator(IServiceScopeFactory scopes) =>
        _scopes = scopes ?? throw new ArgumentNullException(nameof(scopes));
    public async Task RunOnceAsync(CancellationToken cancellationToken)
    {
        await using var scope = _scopes.CreateAsyncScope();
        var import = scope.ServiceProvider.GetRequiredService<IScopedImport>();
        await import.RunAsync(cancellationToken);
    }
}
```

##### How this code relates to the answer

The long-lived coordinator stores only the scope factory, not a scoped worker. Each operation creates an owned async scope and awaits the worker before scope disposal, preventing ordinary scope escape. The container owns the resolved worker; the coordinator does not dispose it separately. Concurrent calls create separate scopes, while shutdown must still await/cancel outstanding operations.

#### Edge cases

Passing a disposable does not transfer ownership; a shared reference is not permission for multiple independent disposers.

#### Trade-offs

One explicit owner is simplest; reference-counted leases can support sharing but add synchronization and failure complexity.

#### Verification

Test two overlapping scopes, completion after cancellation, and shutdown with in-flight work. Verify each resource is disposed once by its owner and no operation uses it afterward.

---

### 🔵 **S8. The Growing Switch**

A payment service has a growing switch for payment types. New providers are added frequently. Every addition risks breaking existing code.

#### Interview-ready answer

Frequent independent provider variation justifies extracting adapters behind a stable gateway contract and selecting them through composition. Preserve common validation, unsupported-provider behavior, and remote idempotency. A switch can remain at the selection boundary; the goal is isolating provider behavior, not eliminating every conditional.

#### Follow-up questions and answers

##### 🟣 Would you use polymorphism, composition, or keep the switch?

Use polymorphic provider contracts composed into the workflow when variation is substantial. Keep a small switch/registry for selection if clear. These choices are complementary, not exclusive.

##### 🟣 What signals tell you to change?

Repeated branch edits, provider-specific dependencies, duplicated setup, independent ownership, and regressions in unrelated branches. Measure change/test burden rather than using a branch-count threshold.

##### 🟣 How would you introduce the change safely?

Wrap each existing branch as an adapter, keep the old entry point, and migrate one provider with contract tests. Validate registrations/unknown keys and compare outcomes before removing the old implementation.

##### 🟣 What about the existing tests?

Keep behavioral and provider contract tests, replace assertions tied to switch internals, and add timeout/duplicate/cancellation cases. Do not delete old regression coverage before equivalent new tests exist.

#### Evidence, root causes, and practical fixes

Separate policy execution from selection. A workflow calls a gateway/policy without knowing provider types; a validated registry or composition root chooses the implementation. Preserve common input validation and consistent outcomes. This is especially useful when additions are frequent and independently owned; a small stable switch may remain the best selection mechanism.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;

public interface IDiscountPolicy
{
    decimal Calculate(decimal subtotal);
}
public sealed class PercentageDiscount : IDiscountPolicy
{
    private readonly decimal _rate;
    public PercentageDiscount(decimal rate)
    {
        if (rate < 0 || rate > 1) throw new ArgumentOutOfRangeException(nameof(rate));
        _rate = rate;
    }
    public decimal Calculate(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        return subtotal * _rate;
    }
}
public sealed class PricingService
{
    private readonly IDiscountPolicy _discount;
    public PricingService(IDiscountPolicy discount) =>
        _discount = discount ?? throw new ArgumentNullException(nameof(discount));
    public decimal Net(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        decimal discount = _discount.Calculate(subtotal);
        if (discount < 0 || discount > subtotal)
            throw new InvalidOperationException("Policy violated discount contract");
        return subtotal - discount;
    }
}
```

##### How this code relates to the answer

PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Edge cases

Unknown keys must produce an explicit unsupported outcome, not silently select a provider. Remote retries need idempotency.

#### Trade-offs

Strategies isolate variation but add registrations/navigation; extract them when real change pressure justifies it.

#### Verification

Run one contract suite for every provider and test unknown/duplicate registration. Inject lost responses and ensure retries reuse a stable logical key rather than repeating an uncontrolled effect.

---

### 🔵 **S9. The Bloated Interface**

An interface has ten methods but most implementations use only three. Consumers mock the whole interface in tests.

#### Interview-ready answer

Determine whether methods are unsupported by providers or merely unused by particular consumers. Split by cohesive roles such as reading, writing, and transaction coordination, not arbitrary method counts. Keep adapters for migration and avoid a default implementation that hides unsupported behavior by throwing.

#### Follow-up questions and answers

##### 🟣 What's wrong with the design?

The contract likely mixes capabilities and forces consumers/implementers to depend on irrelevant operations. Large mock setup is evidence of coupling, not proof by itself. Identify which methods form meaningful roles.

##### 🟣 How would you split it?

Map usage and implementation support, define narrow reader/writer roles, and move logging/transaction ownership to appropriate boundaries. Preserve multi-operation protocols that protect one invariant.

##### 🟣 How would you migrate existing implementations?

Let the current provider implement the new narrow contracts or use adapters, migrate consumers incrementally, and retain the broad facade temporarily. Keep one underlying implementation to avoid duplicated business/storage logic.

##### 🟣 What if it's a public interface?

Do not remove/change members immediately. Add capability contracts/adapters, publish migration guidance, test old binaries, and deprecate under a support policy. Default members help only with correct fallback semantics and runtime support.

#### Evidence, root causes, and practical fixes

Map consumer usage before splitting. Reading, writing, transaction coordination, and diagnostics often have different lifecycles and owners. A narrow reader can be implemented by the existing repository through an adapter while consumers migrate. Preserve a cohesive multi-operation protocol when its methods protect one invariant; segregation is not mandatory one-method fragmentation.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record OrderSummary(Guid Id, decimal Total);
public interface IOrderReader
{
    Task<OrderSummary?> FindAsync(Guid id, CancellationToken cancellationToken);
}
public interface IOrderWriter
{
    Task SaveAsync(OrderSummary order, CancellationToken cancellationToken);
}
public sealed class OrderReport
{
    private readonly IOrderReader _reader;
    public OrderReport(IOrderReader reader) =>
        _reader = reader ?? throw new ArgumentNullException(nameof(reader));
    public Task<OrderSummary?> FindAsync(Guid id, CancellationToken cancellationToken)
    {
        if (id == Guid.Empty) throw new ArgumentException("ID required", nameof(id));
        return _reader.FindAsync(id, cancellationToken);
    }
}
```

##### How this code relates to the answer

OrderReport depends only on the reading role, so write/transaction changes do not widen its dependency. Absence is explicit through a nullable summary and cancellation is propagated. Reader/writer are independent capabilities; a provider may implement both. This contract excerpt does not define a full aggregate repository or transaction protocol, and a remote implementation would need additional deadline/consistency semantics.

#### Edge cases

Unused by one consumer is different from unsupported by an implementation; diagnose which problem exists.

#### Trade-offs

Narrow contracts reduce change coupling; too many tiny roles can obscure a workflow and increase navigation.

#### Verification

Test each role through a shared contract suite, compile representative old/new consumers, and run old implementation binaries against the supported package. Verify unsupported operations are no longer required by new roles.

---

### 🔵 **S10. The 15 Dependencies**

A service has 15 constructor dependencies. Every change touches the constructor.

#### Interview-ready answer

Treat the count as a design signal and map actual responsibility clusters. Extract cohesive business capabilities while keeping a clear coordinator. Do not hide the same graph in IServiceProvider, a dependency bag, or a generic facade that adds no policy boundary.

#### Follow-up questions and answers

##### 🟣 What does this indicate?

Possibly multiple reasons to change, broad orchestration, or overly fragmented collaborators. Inspect methods/dependency usage and change history. A legitimate coordinator may have several ports, so diagnosis must precede splitting.

##### 🟣 How would you identify new responsibility boundaries?

Cluster methods by invariant, business owner, lifecycle, and collaborators. Pricing, persistence, payment, and notification often differ; related order transitions may belong together. Trace one change to see where coupling actually propagates.

##### 🟣 How would you split the class?

Move behavior with its data into cohesive policies/services and retain an explicit use-case handler. Keep external I/O at ports. Avoid merely grouping constructor arguments into an object while all decisions remain in the original service.

##### 🟣 How would you handle the tests?

Add behavior tests at the current boundary, extract focused policy tests, and reduce internal mocks. Keep integration/contract tests for effects. Migrate coverage before removing brittle implementation-coupled tests.

#### Evidence, root causes, and practical fixes

Use business ownership and change history to find responsibility clusters. Pricing, storage, and email presentation can change independently, while an order's related state transitions belong together. Keep a use-case coordinator explicit after extracting policies. A dependency bag or service locator reduces constructor length without reducing actual responsibility or coupling.

**Sources:** [DI lifetimes and disposal guidelines](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection-guidelines)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;

public interface IDiscountPolicy
{
    decimal Calculate(decimal subtotal);
}
public sealed class PercentageDiscount : IDiscountPolicy
{
    private readonly decimal _rate;
    public PercentageDiscount(decimal rate)
    {
        if (rate < 0 || rate > 1) throw new ArgumentOutOfRangeException(nameof(rate));
        _rate = rate;
    }
    public decimal Calculate(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        return subtotal * _rate;
    }
}
public sealed class PricingService
{
    private readonly IDiscountPolicy _discount;
    public PricingService(IDiscountPolicy discount) =>
        _discount = discount ?? throw new ArgumentNullException(nameof(discount));
    public decimal Net(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        decimal discount = _discount.Calculate(subtotal);
        if (discount < 0 || discount > subtotal)
            throw new InvalidOperationException("Policy violated discount contract");
        return subtotal - discount;
    }
}
```

##### How this code relates to the answer

PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Edge cases

Line counts and dependency counts are warning signals, not automatic proof of SRP violations.

#### Trade-offs

Extract cohesive behavior with its data; avoid turning one readable workflow into dozens of pass-through services.

#### Verification

Compare before/after change locality and test setup, verify the same outputs/effect order, and inspect whether the new coordinator still exposes hidden service lookup or cycles.

---

### 🔵 **S11. The Interface for Everything**

A team creates an interface for every class, including DTOs and value objects. There are 500 interfaces with one implementation each.

#### Interview-ready answer

Keep interfaces that express real capabilities, external effects, or stable extension points; remove mechanical mirrors of concrete data types where no boundary exists. One implementation is not automatically a reason to delete a contract. Evaluate semantics and consumer need, then migrate with compatibility awareness.

#### Follow-up questions and answers

##### 🟣 Which interfaces would you keep?

Keep provider ports, independently varying policies, consumer-focused roles, and public extension contracts. A clock or gateway can justify an interface before a second production implementation exists.

##### 🟣 Which would you delete?

Delete internal DTO/value-object mirrors and pass-through contracts that add no independent semantics, after checking consumers. Keep public contracts until a supported migration plan exists.

##### 🟣 What's the cost of the current approach?

Navigation, duplicated surface, registrations, compatibility obligations, and mocks tied to implementation. Runtime dispatch may matter in a hot path but is usually not the main maintenance cost.

##### 🟣 How would you introduce the change?

Inventory usage, start with internal data-only types, update consumers/tests, and retain public adapters where needed. Establish a convention requiring a concrete boundary justification for new interfaces.

#### Evidence, root causes, and practical fixes

A useful interface defines semantics needed by consumers, not a copy of every public member on an implementation. Modern interfaces can include default/static members but do not own per-instance fields or constructors. Explicit implementation can separate overlapping contracts without widening the class's ordinary API. Test implementations through the contract rather than assuming the compiler proves behavioral equivalence.

**Sources:** [C# interface contracts](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/interface)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record OrderSummary(Guid Id, decimal Total);
public interface IOrderReader
{
    Task<OrderSummary?> FindAsync(Guid id, CancellationToken cancellationToken);
}
public interface IOrderWriter
{
    Task SaveAsync(OrderSummary order, CancellationToken cancellationToken);
}
public sealed class OrderReport
{
    private readonly IOrderReader _reader;
    public OrderReport(IOrderReader reader) =>
        _reader = reader ?? throw new ArgumentNullException(nameof(reader));
    public Task<OrderSummary?> FindAsync(Guid id, CancellationToken cancellationToken)
    {
        if (id == Guid.Empty) throw new ArgumentException("ID required", nameof(id));
        return _reader.FindAsync(id, cancellationToken);
    }
}
```

##### How this code relates to the answer

OrderReport depends only on the reading role, so write/transaction changes do not widen its dependency. Absence is explicit through a nullable summary and cancellation is propagated. Reader/writer are independent capabilities; a provider may implement both. This contract excerpt does not define a full aggregate repository or transaction protocol, and a remote implementation would need additional deadline/consistency semantics.

#### Edge cases

Multiple interface inheritance can create default-member conflicts; class inheritance remains single-base.

#### Trade-offs

Interfaces favor independent capabilities; abstract classes favor deliberate shared lifecycle/state, with higher extension coupling.

#### Verification

Run source/API compatibility checks and behavior tests, compare navigation/registration burden, and ensure removal does not couple domain code directly to volatile infrastructure.

---

### 🔵 **S12. The Remote Repository**

A remote service is hidden behind an interface that looks like a local repository. Callers don't handle timeouts or retries. Production incidents are frequent.

#### Interview-ready answer

The abstraction hides essential distributed semantics. Redesign around coarse asynchronous operations with explicit deadlines, consistency, retryability, idempotency, and unknown completion. Keep transport details in the adapter but expose facts callers need for correctness. Migrate callers through a compatibility facade rather than adding blind retries.

#### Follow-up questions and answers

##### 🟣 What failure modes are missing from the contract?

Lost responses after commit, timeout/unknown outcome, duplicate requests, throttling, authentication, schema drift, stale reads, and cancellation that only stops local waiting. Define which failures are safe to retry.

##### 🟣 How would you redesign the interface?

Use Task-based operations with CancellationToken/deadline, typed results, stable operation/idempotency keys, and status lookup for ambiguous writes. Document consistency and payload limits; avoid implying participation in a local transaction.

##### 🟣 How would you educate callers?

Provide one success/failure/unknown-outcome example, a retry decision table, and failure-injection contract tests. Explain that timeout is not rollback and a new key on retry is a new logical operation.

##### 🟣 What about existing code?

Add an adapter and explicit migration diagnostics, move critical callers first, and preserve old behavior during the support window where possible. Do not silently change synchronous methods into hidden background work.

#### Evidence, root causes, and practical fixes

Model known success, known rejection, and unknown completion distinctly. Define deadlines, consistency, payload limits, retryability, authentication, and idempotency. Keep data contracts separate from live domain graphs. A local transaction cannot roll back a remote side effect; durable state/outbox/reconciliation must coordinate the workflow.

**Sources:** [Retry safety and failure boundaries](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry) · [Idempotent effects](https://learn.microsoft.com/en-us/azure/architecture/patterns/idempotent-consumer)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public sealed record ReserveRequest(string OperationKey, string Sku, int Quantity);
public enum ReservationOutcome { Accepted, Rejected, Unknown }
public sealed record ReservationResult(ReservationOutcome Outcome, string? ReservationId);
public interface IInventoryClient
{
    Task<ReservationResult> ReserveAsync(ReserveRequest request,
        DateTimeOffset deadline, CancellationToken cancellationToken);
    Task<ReservationResult> GetStatusAsync(string operationKey,
        DateTimeOffset deadline, CancellationToken cancellationToken);
}
```

##### How this code relates to the answer

The contract includes a stable logical operation key, deadline, cancellation, and an Unknown outcome. If a response is lost after reservation, callers reconcile by key or retry under the documented idempotency protocol rather than inventing a new operation. This is a contract excerpt, not an implemented transport: validation, authentication, bounded retries, key retention, and durable server deduplication must be implemented and tested by the adapter/server.

#### Edge cases

Canceling a wait does not prove server cancellation; retrying a write can duplicate effects without a stable logical key.

#### Trade-offs

Remote services centralize ownership but add latency/availability cost; local libraries avoid network failure but couple versions.

#### Verification

Inject response loss after server commit, throttle/unavailable responses, cancellation, and incompatible payloads. Verify bounded retry budgets, same-key reuse, and durable reconciliation rather than duplicate effects.

---

### 🔵 **S13. The Mocked-to-Death Test Suite**

A test suite mocks nearly every method and breaks after any internal refactoring. Developers avoid touching the class.

#### Interview-ready answer

The tests likely encode the implementation call graph and the model may have artificial boundaries. Establish stable behavior tests with real domain collaborators and a few controlled external ports. Keep meaningful interaction checks, but stop asserting private decomposition that consumers do not observe.

#### Follow-up questions and answers

##### 🟣 What does this reveal?

Possible excessive indirection, hidden effects, and tests coupled to helper sequencing. It does not prove all mocks are wrong. Identify which interactions are actual requirements and which are incidental implementation.

##### 🟣 How would you restructure the object boundaries?

Combine pass-through internal helpers, extract pure cohesive policies, and isolate real I/O. Keep an explicit workflow and test it with real internal objects. Avoid interfaces created only to mock private steps.

##### 🟣 What tests would you keep?

Keep business outcome/invariant tests, required boundary-effect assertions, provider contract tests, and integration tests. Replace internal call-count/order checks unless those calls are the observable contract.

##### 🟣 How would you migrate?

Add replacement behavioral coverage first, refactor one slice, and retire brittle tests only after equivalent regressions are caught. Track mutation/failure coverage rather than only test count.

#### Evidence, root causes, and practical fixes

Test a stable behavior with realistic domain inputs and controlled external effects. Pure rules should usually run with real collaborators, while gateways/clocks can use focused doubles. Contract tests validate interchangeable implementations and integration tests validate provider semantics. Assertions on private helper calls are fragile unless the interaction itself is the promised effect.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Code example

Independent xUnit test excerpt. Requires an xUnit test project/package; no database or external collaborator is involved.

```csharp
using System;
using Xunit;

public static class InvoiceRules
{
    public static decimal Net(decimal subtotal, decimal discount)
    {
        if (subtotal < 0 || discount < 0 || discount > subtotal)
            throw new ArgumentOutOfRangeException(nameof(discount));
        return subtotal - discount;
    }
}
public sealed class InvoiceRulesTests
{
    [Fact]
    public void Net_applies_a_valid_discount() => Assert.Equal(900m, InvoiceRules.Net(1000m, 100m));
    [Fact]
    public void Net_rejects_discount_above_subtotal() =>
        Assert.Throws<ArgumentOutOfRangeException>(() => InvoiceRules.Net(100m, 101m));
}
```

##### How this code relates to the answer

The tests assert business outcomes and rejection boundaries using real values, not private helper calls. Internal refactoring can preserve these expectations without rewriting mocks. The exception parameter is a compact example choice; a production API can distinguish invalid subtotal from discount more precisely. This test excerpt requires xUnit and has not been executed.

#### Edge cases

A fake repository does not reproduce database transactions/collation; passing unit tests does not prove integration correctness.

#### Trade-offs

Favor behavioral tests over internal call-graph mocks; retain interaction assertions for meaningful boundary effects.

#### Verification

Perform a harmless internal refactor and verify behavior tests remain green, then introduce a deliberate business defect to ensure they fail. Keep real-provider integration coverage for semantics fakes cannot reproduce.

---

### 🔵 **S14. The Pure Domain vs the ORM**

The domain model uses private setters, value objects, and no parameterless constructors. The ORM can't map it without hacks.

#### Interview-ready answer

Verify actual ORM capabilities before weakening the domain. EF Core supports private setters, backing fields, and mapped-scalar constructor binding, though navigations/proxies/value mappings have constraints. If supported mapping still distorts the model, use a separate persistence representation and explicit validated rehydration.

#### Follow-up questions and answers

##### 🟣 What are your options?

Use supported constructor/field mapping, value converters/owned or complex types as appropriate, disable unnecessary proxies, or introduce a separate persistence model. Check provider/version behavior with a real round-trip test.

##### 🟣 Would you add a separate persistence model?

Yes when schema/framework constraints materially weaken invariants or loading semantics; not automatically for every entity. Compare mapping complexity against the benefit of keeping domain behavior independent.

##### 🟣 How would you map between them?

Use explicit mapper/factory code that validates identity, values, and complete aggregate state. Separate rehydration from new-entity side effects. Test legacy invalid rows and concurrency/version fields.

##### 🟣 What about performance?

Measure query count, projection size, materialization, mapping allocations, and tracking. Database I/O may dominate, but large graphs can make mapping significant. Use read projections instead of constructing full aggregates for reports.

#### Evidence, root causes, and practical fixes

Check actual mapping capabilities before exposing setters. EF Core supports backing fields and parameterized constructors for mapped scalar properties, while navigation binding and lazy proxies have constraints. Field materialization can bypass business mutation methods, so validate stored-state assumptions and integration-test rehydration. Separate models when persistence shape materially distorts the domain.

**Sources:** [EF Core constructor binding](https://learn.microsoft.com/en-us/ef/core/modeling/constructors) · [EF Core backing fields](https://learn.microsoft.com/en-us/ef/core/modeling/backing-field)

#### Code example

Entity/configuration excerpt requiring Microsoft.EntityFrameworkCore. The host supplies a DbContext/provider and applies AccountMapping; navigation/proxy mapping is not demonstrated.

```csharp
using System;
using Microsoft.EntityFrameworkCore;
using Microsoft.EntityFrameworkCore.Metadata.Builders;

public sealed class Account
{
    public Guid Id { get; private set; }
    public string Name { get; private set; }
    public Account(Guid id, string name)
    {
        if (id == Guid.Empty) throw new ArgumentException("ID required", nameof(id));
        if (string.IsNullOrWhiteSpace(name)) throw new ArgumentException("Name required", nameof(name));
        (Id, Name) = (id, name);
    }
}
public sealed class AccountMapping : IEntityTypeConfiguration<Account>
{
    public void Configure(EntityTypeBuilder<Account> builder)
    {
        builder.HasKey(x => x.Id);
        builder.Property(x => x.Id).ValueGeneratedNever();
        builder.Property(x => x.Name).IsRequired().HasMaxLength(200);
    }
}
```

##### How this code relates to the answer

EF Core can bind id/name to mapped scalar properties and treat private setters as mapped writable properties. No public setter or parameterless constructor is introduced. ValueGeneratedNever matches the domain-owned nonempty ID policy. IsRequired/HasMaxLength are persistence constraints, not a complete whitespace/domain validator. Apply the configuration in a real DbContext and test materialization with the actual provider.

#### Edge cases

Private setters do not prove loaded data is valid; legacy rows and partial graphs can violate assumptions.

#### Trade-offs

One model reduces mapping; separate models isolate evolution but add translation, allocation, and correctness work.

#### Verification

Round-trip valid aggregates with the real provider, reject invalid persisted values, test private-field mapping and concurrency conflicts, and benchmark representative graph sizes.

---

### 🔵 **S15. The Anemic Domain Model**

All the business logic is in service classes. Domain objects are DTOs with public getters and setters. Every rule is duplicated.

#### Interview-ready answer

For a complex domain, duplicated rules and unrestricted mutation indicate missing invariant ownership. Move local decisions and transitions into entities/value objects while keeping loading, persistence, and external effects in application services. Preserve behavior incrementally; simple CRUD can remain intentionally data-oriented.

#### Follow-up questions and answers

##### 🟣 What's wrong?

Rules have no authoritative owner, callers can create invalid state, and changes require synchronized edits across services. Data-only boundary DTOs are not the problem; using them as unrestricted domain entities is.

##### 🟣 How would you move behavior into the domain?

Choose one repeated invariant, add a validated operation/factory, migrate callers, and restrict mutation after adoption. Keep pure calculations near their data or in cohesive policies. Do not move database/HTTP calls into entities.

##### 🟣 What are the risks of the migration?

Changing validation timing, serializer/ORM mapping, exception behavior, and transaction ordering can break consumers. Add characterization and integration tests and separate intended rule fixes from structural moves.

##### 🟣 When would an anemic model be acceptable?

For simple CRUD, reporting, integration payloads, and transaction scripts with limited rules. Keep validation explicit and avoid a rich hierarchy that adds no useful business behavior.

#### Evidence, root causes, and practical fixes

Keep local business decisions with the state/invariant owner. Application handlers coordinate loading, persistence, and external effects; infrastructure adapters translate mechanisms. A domain service handles a meaningful rule that spans concepts without a natural single owner. Simple CRUD can deliberately use transaction scripts without pretending to be a rich domain model.

**Sources:** [Domain models and invariants](https://learn.microsoft.com/en-us/dotnet/architecture/microservices/microservice-ddd-cqrs-patterns/microservice-domain-model)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Collections.Generic;
using System.Collections.ObjectModel;
using System.Linq;

public sealed class OrderLine
{
    public string Sku { get; }
    public int Quantity { get; }
    public decimal UnitPrice { get; }
    public OrderLine(string sku, int quantity, decimal unitPrice)
    {
        if (string.IsNullOrWhiteSpace(sku)) throw new ArgumentException("SKU required", nameof(sku));
        if (quantity <= 0) throw new ArgumentOutOfRangeException(nameof(quantity));
        if (unitPrice < 0) throw new ArgumentOutOfRangeException(nameof(unitPrice));
        (Sku, Quantity, UnitPrice) = (sku, quantity, unitPrice);
    }
}
public sealed class Order
{
    private readonly List<OrderLine> _lines = new();
    private readonly ReadOnlyCollection<OrderLine> _view;
    public Guid Id { get; }
    public bool IsConfirmed { get; private set; }
    public IReadOnlyList<OrderLine> Lines => _view;
    public decimal Total => _lines.Sum(x => x.UnitPrice * x.Quantity);
    public Order(Guid id)
    {
        if (id == Guid.Empty) throw new ArgumentException("ID required", nameof(id));
        Id = id;
        _view = _lines.AsReadOnly();
    }
    public void AddLine(OrderLine line)
    {
        ArgumentNullException.ThrowIfNull(line);
        if (IsConfirmed) throw new InvalidOperationException("Order already confirmed");
        _lines.Add(line);
    }
    public void Confirm()
    {
        if (IsConfirmed) throw new InvalidOperationException("Order already confirmed");
        if (_lines.Count == 0) throw new InvalidOperationException("At least one line required");
        IsConfirmed = true;
    }
}
```

##### How this code relates to the answer

OrderLine validates before assignment and exposes immutable values. Order owns membership and exposes a wrapper rather than the List itself. AddLine rejects mutation after confirmation; Confirm validates the cross-field state before committing. A line with quantity 2 and unit price 125 contributes 250 to Total. The view is live, not a snapshot, and the type assumes externally serialized use; persistence concurrency and multi-currency rules are outside this example.

#### Edge cases

Moving every rule into entities can wrongly pull HTTP/database work into the domain; data-only DTOs are not automatically a smell.

#### Trade-offs

Use rich modeling for complex rules and simpler data/functions for simple workflows; avoid dogmatic uniformity.

#### Verification

Test every migrated rule through the domain API and old use-case boundary, verify duplicate implementations are removed, and integration-test persistence/serialization after restricting setters.

---

### 🔵 **S16. The Deep Hierarchy**

A deep inheritance hierarchy spans many layers. Changes to a base class break unrelated features.

#### Interview-ready answer

Diagnose the effective extension contract and independent variation axes. Add shared contract/characterization tests, extract one policy into composition, and keep old subclasses as adapters. Depth is a symptom; protected state and undocumented hook sequencing are the likely coupling mechanisms.

#### Follow-up questions and answers

##### 🟣 How would you diagnose the problem?

Map override chains, base calls to virtual hooks, protected fields, and regression history. Trace one affected feature through ancestors and identify assumptions about order/state that are not documented.

##### 🟣 How would you modernize incrementally?

Extract one variable behavior behind a collaborator, delegate from the existing base/subclass API, and migrate one feature. Compare old/new behavior and retain adapters until consumers move.

##### 🟣 What would you replace inheritance with?

Composed strategies/capabilities for independent behavior, pure helpers for reuse, and explicit state transitions where hierarchy encoded lifecycle. Retain a small stable base if genuine substitution/shared lifecycle remains useful.

##### 🟣 How would you keep behavior the same?

Capture outputs, effects, errors, and hook order, then run shared tests against old/new implementations. Separate bug fixes from refactoring and use canary telemetry/rollback for operational changes.

#### Evidence, root causes, and practical fixes

The extension contract includes hook order, invariants, and super-call expectations, not only public signatures. A base algorithm that starts calling a virtual hook twice can break subclasses without changing their code. Characterize existing implementations, keep state private, and extract independently varying behavior into a policy behind the old API.

**Sources:** [C# polymorphism](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/object-oriented/polymorphism) · [Override and covariant returns](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/override)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;

public interface IDiscountPolicy
{
    decimal Calculate(decimal subtotal);
}
public sealed class PercentageDiscount : IDiscountPolicy
{
    private readonly decimal _rate;
    public PercentageDiscount(decimal rate)
    {
        if (rate < 0 || rate > 1) throw new ArgumentOutOfRangeException(nameof(rate));
        _rate = rate;
    }
    public decimal Calculate(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        return subtotal * _rate;
    }
}
public sealed class PricingService
{
    private readonly IDiscountPolicy _discount;
    public PricingService(IDiscountPolicy discount) =>
        _discount = discount ?? throw new ArgumentNullException(nameof(discount));
    public decimal Net(decimal subtotal)
    {
        if (subtotal < 0) throw new ArgumentOutOfRangeException(nameof(subtotal));
        decimal discount = _discount.Calculate(subtotal);
        if (discount < 0 || discount > subtotal)
            throw new InvalidOperationException("Policy violated discount contract");
        return subtotal - discount;
    }
}
```

##### How this code relates to the answer

PricingService composes and borrows a policy rather than inheriting each algorithm. PercentageDiscount validates its rate; Net checks the shared policy postcondition before using the result. With rate 0.10 and subtotal 1000, Net returns 900. A new policy changes the injected collaborator, not the workflow. This excerpt deliberately omits currency/rounding, which a production pricing contract must define.

#### Edge cases

Adding a virtual member can be signature-additive yet behaviorally breaking if the base starts invoking it in new situations.

#### Trade-offs

Adapters allow gradual migration; a rewrite can remove complexity but risks losing undocumented behavior and consumer compatibility.

#### Verification

Test every supported subclass through the base contract, include old binaries for public frameworks, and verify extracted policies do not change ordering, ownership, or allocation-sensitive behavior.

---

### 🔵 **S17. The Over-Engineered Design**

A design follows SOLID but requires navigating dozens of tiny classes for one workflow. New developers take weeks to understand it.

#### Interview-ready answer

The design may optimize formal decomposition rather than useful change boundaries. Trace the workflow, merge pass-through types with the same reason to change, and keep meaningful policies and external ports. Preserve invariants and test coverage so simplification does not become a new god object.

#### Follow-up questions and answers

##### 🟣 What's wrong?

Indirection adds cognitive and maintenance cost without isolating independent behavior. SOLID does not mandate maximum class/interface count. Validate with onboarding/change evidence rather than dismissing complexity solely from a diagram.

##### 🟣 How would you simplify it?

Inline pass-through layers, consolidate cohesive internal steps, and make the use-case sequence explicit. Keep pure rule components and genuine provider/lifecycle boundaries. Remove speculative extension points with no supported consumers.

##### 🟣 What would you keep?

Keep invariant owners, meaningful external-effect ports, compatibility adapters still in use, and focused behavior tests. Preserve abstractions that actually localize change or failure.

##### 🟣 How would you avoid over-correcting?

Simplify one workflow at a time, compare change locality and tests, and retain boundaries with proven value. Do not replace all interfaces with global static services or combine unrelated policies into one class.

#### Evidence, root causes, and practical fixes

Evaluate one real workflow, one failure path, and one likely change. Ask which invariant, variation, ownership, or compatibility boundary each type protects. Use change history, dependency graphs, test setup, and operational evidence. Metrics are prompts for investigation, not proof that a design must be split or generalized.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Edge cases

A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

#### Trade-offs

Prefer the simplest design meeting constraints, with reversible seams and measured optimized kernels.

#### Verification

Measure navigation/setup effort on a representative change, verify outputs/effects, and review whether independent provider/policy changes remain local after consolidation.

---

### 🔵 **S18. The Contended Singleton**

Many requests contend on one shared mutable object. Throughput is limited by lock contention.

#### Interview-ready answer

Confirm lock wait/hold time and whether the shared state is necessary. Remove I/O/callbacks from critical sections, batch, publish read snapshots, partition independent keys, or redesign ownership. Preserve the invariant while comparing alternatives under representative key skew and load.

#### Follow-up questions and answers

##### 🟣 What are your options?

Shorter locks, batching, immutable snapshots, per-key partitions, single-owner queues, or eliminating shared state. Atomics help only for an invariant that fits their operations; a concurrent collection is not a universal replacement.

##### 🟣 How would you decide between locking, immutability, partitioning, and redesign?

Use consistency requirements and read/write ratio. Locks fit short compound transitions; snapshots fit read-mostly versions; partitions fit independent keys; redesign fits unnecessary sharing. Cross-key rules and hot-key skew can invalidate a naive partition plan.

##### 🟣 What would you measure?

Wait/hold time, throughput, p95/p99 latency, queue length, allocation/live memory, CPU, and skew. Compare correctness against a serial model and include saturation/burst behavior.

##### 🟣 How would you introduce the change?

Add invariant tests and baseline metrics, implement one reversible alternative, canary it, and compare under realistic load. Keep rollback and avoid changing consistency semantics silently.

#### Evidence, root causes, and practical fixes

Protect the entire invariant, not individual field operations. A concurrent collection or Interlocked counter cannot automatically make a multi-step read/check/write protocol atomic. Use a private lock, single owner, or immutable snapshots with coordinated writers. Avoid I/O/callbacks while holding locks and define reentrancy/disposal semantics.

**Sources:** [Locking and compound invariants](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/lock) · [Managed threading contracts](https://learn.microsoft.com/en-us/dotnet/standard/threading/managed-threading-best-practices)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;

public sealed class InventoryCounter
{
    private readonly object _gate = new();
    private int _available;
    public InventoryCounter(int available)
    {
        if (available < 0) throw new ArgumentOutOfRangeException(nameof(available));
        _available = available;
    }
    public bool TryReserve(int quantity)
    {
        if (quantity <= 0) throw new ArgumentOutOfRangeException(nameof(quantity));
        lock (_gate)
        {
            if (_available < quantity) return false;
            _available -= quantity;
            return true;
        }
    }
    public int Available { get { lock (_gate) return _available; } }
}
```

##### How this code relates to the answer

The entire check-and-decrement transition is under one private lock, and the getter follows the same protocol. With availability 10, two concurrent reservations of 7 cannot both succeed. This protects one in-process instance, not inventory across service replicas; distributed persistence still needs its own concurrency protocol. The lock contains no I/O/callbacks. A dedicated System.Threading.Lock is an option on .NET 9/C# 13+, but object locking keeps this example portable.

#### Edge cases

Request state should not be shared in a singleton even if a lock makes access race-free; scope is part of correctness.

#### Trade-offs

Locks are simple for short transitions; snapshots favor reads; partitioning reduces independent contention but complicates cross-key consistency.

#### Verification

Stress concurrent updates and disposal, verify no lost updates, and benchmark read/write/skew combinations. A throughput gain is insufficient if tail latency or consistency worsens.

---

### 🔵 **S19. The Downcast That Fails in Production**

A downcast works in tests but throws `InvalidCastException` in production. The type comes from a plugin.

#### Interview-ready answer

The host assumed a concrete type not guaranteed by the plugin contract, or loaded incompatible copies of the contract assembly. Inspect runtime type and assembly/load-context identity. Negotiate capabilities at load time and use a stable typed port afterward, with explicit unsupported handling.

#### Follow-up questions and answers

##### 🟣 How would you remove the unsafe assumption?

Request the required interface/capability and validate it once at the plugin boundary. If optional, use a pattern and return an explicit unsupported result. Do not catch the cast and continue with a null dependency.

##### 🟣 What would you do differently?

Test several implementations, proxies, unknown capabilities, and load-context/version combinations. Share the contract assembly identity correctly and avoid concrete provider references in consumer code.

##### 🟣 How would you make the contract explicit?

Define the operation, inputs/results, cancellation, ownership, and version/capability negotiation in the shared contract. Validate plugins before accepting traffic and expose actionable load errors.

##### 🟣 How would you handle unknown types?

Reject unsupported required capabilities cleanly or route optional behavior through an explicit fallback. Do not infer support from class names or silently pick a default provider. Isolate untrusted plugins out of process.

#### Evidence, root causes, and practical fixes

A reference cast changes the view of an existing object. Pattern matching can combine a compatibility test and binding without repeating a cast. Plugin failures may involve not only a different implementation but also duplicated contract assemblies/load contexts, so inspect runtime type and assembly identity. Keep negotiation at the boundary and use a stable shared capability afterward.

**Sources:** [C# patterns](https://learn.microsoft.com/en-us/dotnet/csharp/fundamentals/patterns/pattern-matching)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Threading;
using System.Threading.Tasks;

public interface IExportPlugin
{
    Task ExportAsync(string destination, CancellationToken cancellationToken);
}
public static class PluginBoundary
{
    public static IExportPlugin RequireExport(object plugin)
    {
        ArgumentNullException.ThrowIfNull(plugin);
        return plugin is IExportPlugin export
            ? export
            : throw new NotSupportedException("Plugin does not support export capability");
    }
}
```

##### How this code relates to the answer

The pattern checks and binds the required capability once at the plugin boundary. Business code receives IExportPlugin rather than casting to a concrete provider. Unknown types fail with an actionable unsupported-capability outcome before work begins. The host/plugin must share compatible contract assembly identity; this check does not sandbox plugin code or validate all behavioral guarantees.

#### Edge cases

Null casts to reference types remain null; as cannot perform user-defined conversions and is limited to reference/nullable targets.

#### Trade-offs

Use patterns for expected alternatives and explicit casts for proven contracts; avoid exceptions as routine feature detection.

#### Verification

Load representative old/new/unknown plugins, test duplicated contract identity, and verify no unsafe cast remains in business paths. Test shutdown/unload for retained event/task references.

---

### 🔵 **S20. The Invariant-Violating Deserialization**

JSON deserialization creates objects that violate constructor invariants. Invalid state leaks into the domain.

#### Interview-ready answer

Treat JSON as boundary data and construct the domain through its validated factory. Determine the actual serializer configuration rather than assuming every deserializer bypasses constructors. DTO mapping or a converter can centralize validation; required/nullability metadata alone does not enforce all semantic rules.

#### Follow-up questions and answers

##### 🟣 How would you preserve valid state?

Deserialize to a DTO, validate shape and semantic values, then call the domain factory. Reject invalid payloads with clear boundary errors and do not publish partially constructed domain instances.

##### 🟣 What about a DTO layer?

It intentionally represents untrusted/missing data and decouples wire evolution from domain rules. Mapping owns validation and normalization. Keep DTO validation and domain invariant enforcement complementary, with one authoritative rule implementation.

##### 🟣 What about a custom converter?

Use one when direct domain serialization is intentional, and delegate creation to the same factory. Test reflection/source-generation and runtime configuration. Avoid duplicating rules inside the converter or recursively invoking itself accidentally.

##### 🟣 What tests would you write?

Missing/null/empty fields, invalid ranges/currencies, cross-field conflicts, unknown enum values, round trips, and malformed payloads. Verify failure creates no usable invalid domain object and test the actual serializer options.

#### Evidence, root causes, and practical fixes

Treat deserialization as a trust boundary. DTOs can represent missing/invalid data; mapping must reject it before creating a domain value. A converter should delegate to the same validated factory rather than duplicate rules. System.Text.Json constructor/member support differs by runtime and reflection/source-generation mode, so test the actual configuration.

**Sources:** [System.Text.Json immutable construction](https://learn.microsoft.com/en-us/dotnet/standard/serialization/system-text-json/immutability)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System;
using System.Text.Json;

public sealed record CustomerDto(string? Name);
public sealed class Customer
{
    public string Name { get; }
    public Customer(string name)
    {
        if (string.IsNullOrWhiteSpace(name)) throw new ArgumentException("Name required", nameof(name));
        Name = name.Trim();
    }
}
public static class CustomerBoundary
{
    public static Customer Parse(string json)
    {
        ArgumentNullException.ThrowIfNull(json);
        var dto = JsonSerializer.Deserialize<CustomerDto>(json)
            ?? throw new JsonException("Customer payload required");
        if (string.IsNullOrWhiteSpace(dto.Name)) throw new JsonException("Name required");
        return new Customer(dto.Name);
    }
}
```

##### How this code relates to the answer

JSON first becomes a DTO that can represent missing/null data. The boundary rejects it before constructing Customer, whose constructor independently preserves its invariant. Valid names are normalized once by the domain owner. Malformed JSON propagates JsonException; missing/blank Name produces a boundary error. For ORM rehydration, use the same validated construction semantics or supported mapping and integration tests rather than exposing public setters.

#### Edge cases

A constructor is not universally bypassed; do not generalize one serializer's behavior to all frameworks.

#### Trade-offs

DTO mapping is explicit and decoupled; direct converters can reduce layers but couple wire representation to domain evolution.

#### Verification

Run the payload matrix against production serializer settings, including source generation if used, and verify DTO-to-domain mapping cannot bypass factory validation.

---

### 🔵 **S21. The Public Interface Break**

A new member is added to a public interface and breaks many implementers. Some are external.

#### Interview-ready answer

Restore compatibility and evolve through a new capability or correct default implementation on supported runtimes. External implementers make old-binary testing and migration communication essential. Do not use a default that throws for normal usage merely to make compilation pass.

#### Follow-up questions and answers

##### 🟣 How would you evolve the contract safely?

Keep the old interface, add a new capability/adapters, and migrate consumers incrementally. Test old compiled implementations and publish a support window. Introduce stronger guarantees only through an explicit contract change.

##### 🟣 What about default interface members?

They help when fallback behavior can be correctly derived from existing members and all targets support dispatch. They cannot add per-instance state and can create ambiguity/behavioral surprises. Validate semantics, not only source compatibility.

##### 🟣 What about a new interface?

It makes the new capability explicit and lets old implementations remain valid. Consumers negotiate or require it at a boundary. Avoid version suffix proliferation when a meaningful capability name is clearer.

##### 🟣 How would you deprecate the old one?

Ship replacement/adapters and actionable Obsolete guidance, track adoption where possible, and remove only under the published breaking-release policy. Low-cost compatibility can remain longer for widely used SDKs.

#### Evidence, root causes, and practical fixes

Compatibility has source, binary, behavioral, and data dimensions. Test old binaries as well as recompilation. Default interface members can help only when correct fallback semantics and target-runtime support exist. New capability interfaces/adapters are often safer for new guarantees. Deprecation needs a replacement, adoption evidence, and a published support window.

**Sources:** [Source, binary, and behavioral compatibility](https://learn.microsoft.com/en-us/dotnet/standard/library-guidance/breaking-changes) · [Default interface evolution](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/interface-implementation/default-interface-methods-versions)

#### Code example

Independent type-definition example. Add the displayed imports; no other examples are required.

```csharp
using System.Threading;
using System.Threading.Tasks;

public interface IDocumentReader
{
    Task<string?> ReadAsync(string key, CancellationToken cancellationToken);
}
public interface IBatchDocumentReader : IDocumentReader
{
    Task<string?[]> ReadManyAsync(string[] keys, CancellationToken cancellationToken);
}
```

##### How this code relates to the answer

The old interface is unchanged, so old implementations remain valid. New consumers can require IBatchDocumentReader or negotiate it at a boundary and use a documented fallback. The new operation must define ordering, partial failure, limits, and cancellation before release. This example uses a new capability rather than pretending every old reader supports a stronger batch guarantee; test old binaries and semantic behavior separately.

#### Edge cases

Optional parameters can preserve source calls while a replaced signature breaks binaries; parameter renames affect named arguments.

#### Trade-offs

Keep low-cost compatibility adapters when useful; a major version signals a break but does not remove migration responsibility.

#### Verification

Compile old/new consumers, load old implementation binaries, and run semantic contract tests across supported targets. Verify default dispatch and fallback behavior for implementations that never knew the new member.

---

### 🔵 **S22. The Misused Pattern**

A teammate proposes a design pattern for every problem. The codebase is unreadable.

#### Interview-ready answer

Discuss the concrete problem and costs rather than criticizing pattern knowledge. Patterns are useful when they isolate real variation, ownership, or integration semantics. Compare a direct implementation and keep the smallest design that meets current requirements and credible change pressure.

#### Follow-up questions and answers

##### 🟣 Where is this wrong?

It treats pattern names as goals and creates speculative flexibility, indirection, and configuration without a demonstrated need. A factory or interface that only forwards one constructor/call may add no useful boundary.

##### 🟣 How would you push back?

Ask for the consumer need, expected change, failure mode, and simpler alternative. Walk through one real use case together and compare test/setup/navigation cost. Keep the discussion evidence-based and respectful.

##### 🟣 What patterns would you keep?

Keep strategies for actual policy variation, adapters for semantic/provider boundaries, decorators for composable concerns, and factories for meaningful readiness/ownership. Remove unused/generalized machinery while preserving the guarantees it was intended to protect.

##### 🟣 How would you establish a convention?

Require a short rationale and usage example for new abstractions, review against real variation/effects, and periodically simplify pass-through layers. Provide examples where direct code is preferred and measure outcomes rather than class/pattern counts.

#### Evidence, root causes, and practical fixes

Evaluate one real workflow, one failure path, and one likely change. Ask which invariant, variation, ownership, or compatibility boundary each type protects. Use change history, dependency graphs, test setup, and operational evidence. Metrics are prompts for investigation, not proof that a design must be split or generalized.

**Sources:** [Behavior-focused unit testing](https://learn.microsoft.com/en-us/dotnet/core/testing/unit-testing-best-practices)

#### Edge cases

A diagram cannot prove latency or concurrency correctness; identify the required tests/profiles before approval.

#### Trade-offs

Prefer the simplest design meeting constraints, with reversible seams and measured optimized kernels.

#### Verification

Refactor one workflow with behavior tests, compare navigation and change locality, and confirm meaningful provider/invariant boundaries remain intact. Use the result as a team convention example rather than a blanket ban on patterns.

---

### Quick Revision

#### 30-second answer

Diagnose the contract and ownership defect before choosing a pattern. Gather concrete evidence, protect invariants and lifecycle, and preserve behavior with characterization/contract tests. Make remote uncertainty and retry safety explicit. Migrate through narrow seams and adapters, verify failure/concurrency paths, and use staged rollout with telemetry and rollback rather than a rewrite.

#### Common interview traps

- Restarting or adding retries can hide symptoms without fixing shared-state or ownership defects.
- Splitting classes does not make database and remote effects atomic; durable recovery and idempotency need explicit design.
- A default interface method that merely throws can preserve compilation while violating the intended behavioral contract.
- Simplification should remove useless indirection, not erase meaningful invariant, provider, or lifecycle boundaries.
