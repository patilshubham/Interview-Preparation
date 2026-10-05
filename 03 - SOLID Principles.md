# SOLID Principles — Complete Interview Questions

Practical questions only. No repetition. Levels: **J** Junior · **M** Mid · **S** Senior · **L** Lead · **A** Architect. Follow-ups indented where they naturally occur in a real interview.

---

## 1. SOLID Fundamentals

- **(J)** What does SOLID stand for?
  - Which principle is the hardest to apply in practice?
  - Which one is most often misunderstood?
- **(J)** Is SOLID a set of rules or guidelines?
  - What's the difference in practice?
  - What happens when a team treats them as rules?
- **(M)** What problem was SOLID introduced to solve?
  - What problem does it not solve?
- **(M)** Which SOLID principles reinforce each other?
  - Which ones conflict?
- **(M)** Which principle is violated most often in real codebases, and why?
- **(S)** When does applying SOLID make a system worse?
  - Give a concrete example.
- **(L)** How would you teach SOLID without it becoming dogma?

---

## 2. Single Responsibility Principle (SRP)

- **(J)** What does SRP say?
  - What does "one reason to change" mean?
  - What is a "reason"?
- **(M)** How do you identify the responsibilities of a class?
  - What signals tell you a class has more than one?
- **(M)** Can a large class satisfy SRP?
  - Can a small class violate it?
- **(M)** What is a god class?
  - How would you recognize one before it's too late?
- **(S)** How do business actors help identify class responsibilities?
  - Give an example where two actors share a class.
- **(S)** What's the difference between responsibility and method count?
  - What about class size?
- **(S)** What is "divergent change"? How does it relate to SRP?
- **(S)** What is "shotgun surgery"? How does it relate to SRP?
- **(S)** How do you separate business logic from persistence, presentation, and infrastructure?
  - Where does orchestration belong?
- **(S)** An `OrderProcessor` validates an order, calculates discounts, saves it, charges a card, writes audit logs, and sends email. Which responsibilities and change actors are present?
  - How would you refactor it?
  - What would you keep together?
  - What if two of those responsibilities always change together?
- **(S)** How would you refactor a 2,000-line class that changes weekly?
  - What tests do you need first?
  - How do you sequence the change?
- **(L)** How do you decide whether a class has too many responsibilities?
  - What evidence would you collect?
- **(A)** How do you establish SRP boundaries across a large system with many teams?

---

## 3. Open/Closed Principle (OCP)

- **(J)** What does OCP say?
  - What does "open for extension" mean?
  - What does "closed for modification" mean?
- **(M)** How do you extend behavior without modifying code?
  - What mechanisms enable this in C#?
- **(M)** Does OCP mean existing code must never change?
  - What's the intent?
- **(M)** When is polymorphism preferable to conditional logic?
  - When is a `switch` compatible with OCP?
- **(S)** What is the strategy pattern? How does it relate to OCP?
  - What is the decorator pattern?
  - What is the factory method pattern?
- **(S)** A payment service contains a growing `switch` over provider names. New providers arrive monthly.
  - How would you redesign it?
  - Where would provider selection belong?
  - What about the existing tests?
- **(S)** A stable tax calculation has three fixed categories represented by a `switch` expression.
  - Would you replace it with polymorphism?
  - Justify the trade-off.
  - What signals tell you to change?
- **(S)** What is a speculative extension point?
  - Why is it harmful?
  - How would you detect it?
- **(S)** What is the difference between OCP and speculative generality?
  - How do you tell them apart?
- **(L)** How do you decide when a class should be open for extension?
  - What evidence tells you a change is coming?
- **(A)** How do you design a public SDK where extension points are stable and versioned?

---

## 4. Liskov Substitution Principle (LSP)

- **(J)** What does LSP say?
  - What does "substitutable" mean?
- **(M)** What makes a subtype behaviorally substitutable for its base type?
  - Is it just method signatures?
- **(M)** What are preconditions and postconditions?
  - How do they interact with inheritance?
- **(M)** Can a derived class strengthen a precondition?
  - Weaken a postcondition?
  - Throw a more general exception?
- **(M)** What is the rectangle-square problem?
  - How would you model it correctly?
- **(S)** Why does throwing `NotSupportedException` from an implemented interface member often indicate an LSP violation?
  - When is it acceptable?
- **(S)** A `Penguin` inherits from `Bird` but `Fly()` throws.
  - How would you remodel the hierarchy?
  - What about a `Duck` that swims?
  - What about a `Sparrow` that flies?
  - How would you evolve this without breaking callers?
- **(S)** A repository subtype adds caching and may return stale data while the base contract implies current data.
  - Is it substitutable?
  - How should the contract or design change?
- **(S)** How can nullability break LSP?
  - What about mutable collections?
  - What about exceptions?
  - What about side effects?
- **(S)** How can async and cancellation behavior break LSP?
  - One implementation ignores `CancellationToken`.
  - Another throws `OperationCanceledException` after committing data.
  - How would you define a substitutable cancellation contract?
- **(S)** What are the invariants of a base class?
  - Who is responsible for maintaining them?
- **(S)** How does array covariance in C# relate to LSP?
  - What's the hazard?
- **(S)** Can a subclass override `Equals` in a way that breaks LSP?
  - Give an example.
- **(L)** How would you enforce behavioral subtyping across a codebase?
  - What tests would you write?
- **(A)** How do you govern LSP across a public SDK where subclasses are written by consumers?

---

## 5. Interface Segregation Principle (ISP)

- **(J)** What does ISP say?
  - What is a fat interface?
- **(M)** What makes an interface cohesive?
  - How would you split a bloated one?
- **(M)** Who should own an interface — the consumer or the implementation?
  - Why does it matter?
- **(M)** What is the difference between ISP and simply creating small interfaces?
  - When does splitting go too far?
- **(S)** An `IReportService` requires PDF export, Excel export, printing, scheduling, and email delivery. Most implementations support only two operations.
  - How would you redesign the interfaces?
  - How would you migrate existing implementations?
  - What if it's a public interface?
- **(S)** An interface has ten methods but most implementations use only three. Consumers mock the whole interface in tests.
  - What's wrong with the design?
  - How would you split it?
  - What about the tests?
- **(S)** A shared library interface is implemented by 20 services. Adding one member breaks all of them.
  - How would ISP, contract versioning, and adapters reduce the impact?
  - What about default interface members?
- **(S)** What is interface fragmentation?
  - How would you detect it?
  - How would you fix it?
- **(S)** What is interface-per-class design?
  - When is it justified?
  - When is it a smell?
- **(S)** A team adds an interface for every class, including immutable value objects and DTOs.
  - Which abstractions would you keep?
  - Which would you remove?
  - What's the cost of the current approach?
- **(L)** What's your rule for when a class should implement multiple interfaces?
- **(A)** How do you manage interface contracts across many teams and services?

---

## 6. Dependency Inversion Principle (DIP)

- **(J)** What does DIP say?
  - What is a high-level module?
  - What is a low-level module?
- **(M)** What does "depend on abstractions" mean?
  - What's the alternative?
- **(M)** What is the difference between DIP, dependency injection, and inversion of control?
  - Can you apply one without the others?
- **(M)** Can depending on an interface still violate DIP?
  - Give an example.
- **(M)** When is depending directly on a concrete type appropriate?
  - What signals tell you to invert?
- **(M)** What is a composition root?
  - What belongs there?
- **(S)** A controller directly creates `SqlConnection`, `SmtpClient`, and a payment SDK client.
  - How would you invert these dependencies?
  - Without creating meaningless wrappers?
  - What if the SDK has a static API?
- **(S)** Business code calls `IServiceProvider.GetRequiredService<T>()` based on runtime conditions.
  - How would you replace this service-locator design?
  - What's the impact on testability?
- **(S)** Why is injecting `IServiceProvider` into business logic usually a design smell?
  - When is it acceptable?
- **(S)** A service has 14 constructor dependencies.
  - Would parameter grouping solve the problem?
  - Or does the class need different responsibility boundaries?
  - How would you decide?
- **(S)** What is a stable dependency vs a volatile dependency?
  - Why does direction matter?
- **(S)** What is the difference between an abstract and a concrete dependency?
  - Where should each live in a layered architecture?
- **(L)** How do you decide when to introduce an abstraction for a dependency?
- **(A)** How do you govern DIP across a large system with multiple teams?

---

## 7. SOLID Interactions & Trade-offs

- **(M)** How do OCP and DIP reinforce each other?
  - What about LSP and ISP?
- **(S)** Which SOLID principles can conflict?
  - Give a concrete example.
  - How would you resolve the conflict?
- **(S)** How does SRP interact with DRY?
  - When do they conflict?
- **(S)** How does OCP interact with simplicity?
  - When does OCP lead to over-engineering?
- **(S)** How does ISP interact with cohesion?
  - When does interface splitting reduce cohesion?
- **(S)** How does DIP interact with performance?
  - When does indirection cost too much?
- **(S)** Which two principles are most often in tension in real codebases?
  - Why?
- **(L)** How do you decide which principle takes priority when they conflict?
- **(A)** How do you document principled exceptions to SOLID in a codebase?

---

## 8. C# Type Choices for SOLID

- **(M)** When should a C# design use an interface vs an abstract class vs a delegate vs a concrete class?
  - What does each enable?
  - What does each cost?
- **(S)** How do covariance and contravariance relate to LSP?
  - Give an example of each.
- **(S)** When would you use a generic constraint instead of an interface?
  - What's the trade-off?
- **(S)** When would you use a record instead of a class for a domain concept?
  - How does that affect substitutability?
- **(S)** When would you use a struct instead of a class?
  - How does that affect polymorphism?
- **(S)** How does sealed affect LSP and OCP?
  - When would you seal a class that others might want to extend?
- **(S)** How do default interface members affect SOLID?
  - What problems do they solve?
  - What problems do they create?
- **(L)** How do you choose between an interface, an abstract class, and a delegate when designing a new abstraction?

---

## 9. Dependency Injection & Composition

- **(M)** What are the DI lifetimes? What are the risks of each?
- **(S)** What is a captive dependency?
  - What's the symptom?
  - How would you detect it at startup?
- **(S)** A singleton service receives a scoped `DbContext` through constructor injection.
  - What failure modes can occur?
  - How would you correct the lifetime design?
- **(S)** A `BackgroundService` directly injects a scoped repository.
  - How should scopes and disposal be handled for each iteration?
  - What if the work is long-running?
- **(S)** Two application services depend on each other, causing a circular DI registration.
  - What responsibility or workflow problem might this reveal?
  - How would you break the cycle?
- **(S)** What belongs in a composition root?
  - What doesn't?
- **(S)** What is a service locator?
  - Why is it an anti-pattern?
  - When might it be acceptable?
- **(S)** How do you handle environment-specific composition?
  - What about feature-flagged implementations?
- **(S)** How would you validate a DI graph at startup?
  - What would you check?
- **(L)** What's your DI convention for lifetimes and scoping?
- **(A)** How do you design a composition root for a large multi-module application?

---

## 10. Decorators, Middleware & Cross-Cutting Concerns

- **(M)** What is a decorator? How does it relate to SOLID?
- **(S)** When are decorators preferable to adding logging, caching, retries, or authorization directly to a service?
  - What's the cost?
  - What ordering concerns arise?
- **(S)** A notification pipeline requires logging, retry, metrics, authorization, and caching.
  - How would decorators or middleware preserve SRP?
  - What order should they run in?
  - How would you test each independently?
- **(S)** How do you handle a cross-cutting concern that needs to run on both sync and async paths?
- **(S)** What's the difference between a decorator and a middleware?
  - When would you pick each?
- **(S)** How would you apply a cross-cutting concern to a sealed third-party type?
- **(L)** What cross-cutting concerns belong in infrastructure vs decorators vs the domain?
- **(A)** How do you design a pipeline that allows teams to add cross-cutting behavior without modifying core code?

---

## 11. Contract Evolution & Versioning

- **(S)** What is a backward-compatible change to an interface?
  - What about a breaking change?
- **(S)** How do default interface members help versioning?
  - What are their limitations?
- **(S)** How does semantic versioning relate to SOLID?
- **(S)** How would you deprecate a public method?
  - How do you track adoption?
  - When is it safe to remove?
- **(S)** What is an adapter for a contract change?
  - When would you use one?
- **(S)** What is a versioned interface?
  - When would you use one vs evolving in place?
- **(L)** What's your deprecation and migration policy for a public interface?
- **(A)** How do you evolve a public SDK across versions without breaking consumers?

---

## 12. Architectural Dependency Direction

- **(S)** What is the dependency rule in Clean Architecture?
  - What does it protect?
- **(S)** What is policy-mechanism separation?
  - Give an example.
- **(S)** What are ports and adapters?
  - How do they relate to DIP?
- **(S)** What is framework isolation?
  - Why does it matter?
- **(S)** What is persistence ignorance?
  - Why is it valuable?
- **(S)** How would you keep domain code independent of infrastructure?
  - What if the ORM requires public setters?
- **(S)** How do you handle an external API client that mixes transport, retries, authentication, mapping, and domain decisions?
  - How would you separate these responsibilities?
  - How would you preserve failure semantics?
- **(L)** How do you enforce dependency direction across a large codebase?
- **(A)** How do you balance domain purity against framework and infrastructure requirements?

---

## 13. SOLID at Module and Service Boundaries

- **(S)** How does SRP apply at the module level?
  - At the service level?
- **(S)** Is a microservice automatically compliant with SRP because it's small?
  - What else matters?
- **(S)** Business rules are duplicated across an API, a background worker, and a desktop client.
  - Where should the high-level policy live?
  - Which dependencies should point toward it?
- **(S)** A modular monolith has circular project references between Sales, Billing, and Shipping.
  - How would you identify ownership boundaries?
  - How would you reverse the dependencies?
- **(S)** A company splits every responsibility into a separate microservice to follow SRP.
  - What operational and coupling problems could result?
  - What would you have done instead?
- **(S)** What is a bounded context?
  - How does it relate to SRP?
- **(S)** How do team ownership boundaries influence SOLID design?
- **(L)** How do you decide what becomes a module vs a service vs a library?
- **(A)** How do you govern SOLID across an organization with many teams and services?

---

## 14. SOLID in Common Architectures

- **(S)** How does SOLID apply to a layered architecture?
  - What's the direction of dependencies?
- **(S)** How does SOLID apply to Clean Architecture?
  - What's the dependency rule?
- **(S)** How does SOLID apply to Hexagonal Architecture?
  - What's the role of ports and adapters?
- **(S)** How does SOLID apply to a modular monolith?
  - What's the unit of cohesion?
- **(S)** How does SOLID apply to microservices?
  - What's the difference between SRP at the class level and at the service level?
- **(L)** How do you choose between a layered, clean, and hexagonal architecture?
  - What signals tell you to change?
- **(A)** How do you apply SOLID to an event-driven architecture?

---

## 15. Testability & SOLID

- **(M)** How does SOLID affect testability?
- **(S)** What is a dependency seam?
  - How does DIP create one?
- **(S)** Why can excessive mocking indicate poor responsibility boundaries?
  - What would you change?
- **(S)** Unit tests mock every collaborator and fail after harmless internal refactoring.
  - What does this indicate about test boundaries?
  - About the design?
  - How would you restructure?
- **(S)** What is the difference between testing behavior and testing implementation?
  - How does SOLID affect the choice?
- **(S)** How would you test a class that has many dependencies?
  - What if the dependencies are interfaces but there are 15 of them?
- **(S)** How do you test an LSP violation?
  - What tests would you write?
- **(S)** What is a characterization test?
  - When would you write one?
- **(L)** What's your rule for when a class should be testable vs when tests should go through a public API?
- **(A)** How do you balance test coverage against design simplicity?

---

## 16. Refactoring Toward SOLID

- **(S)** What is Extract Class? When would you apply it?
- **(S)** What is Replace Conditional with Polymorphism? When would you avoid it?
- **(S)** What is Replace Inheritance with Delegation? When would you apply it?
- **(S)** What is Extract Interface? When is it the wrong move?
- **(S)** What is branch by abstraction?
  - How does it help with legacy modernization?
- **(S)** A legacy 5,000-line class has no tests and changes weekly.
  - What is the safest sequence for characterization testing and incremental extraction?
  - What are the risks?
  - How would you sequence the change without stopping delivery?
- **(S)** How would you introduce SOLID into legacy code without a large rewrite?
  - What's the first step?
  - What would you avoid?
- **(S)** How would you remove a dependency cycle between two modules?
  - What are the options?
  - What's the cost of each?
- **(L)** What's your playbook for modernizing a legacy system incrementally?
- **(A)** How do you govern SOLID refactoring across a large codebase with many teams?

---

## 17. Over-Application of SOLID

- **(S)** What are common signs that SOLID has been over-applied?
  - Give three.
- **(S)** What is an interface-per-class design?
  - When is it justified?
  - When is it a smell?
- **(S)** What is excessive indirection?
  - How would you detect it?
- **(S)** What are "too many tiny types"?
  - How would you consolidate?
- **(S)** What is premature extensibility?
  - How does it differ from speculative generality?
- **(S)** A design follows all five principles but requires navigating 30 types to understand one workflow.
  - How would you simplify it?
  - What would you keep?
- **(S)** Removing a conditional would require six tiny strategy classes with no independent behavior.
  - Which design is clearer and easier to change?
  - What signals tell you to keep the conditional?
- **(S)** A codebase has a mock-heavy architecture where every test mocks 20 collaborators.
  - What's wrong?
  - How would you fix it?
- **(L)** How would you identify over-engineering in a code review?
  - What questions would you ask the author?
- **(A)** How do you prevent over-application of SOLID across an organization?

---

## 18. Limits of SOLID

- **(S)** What are the limits of SOLID as design guidance?
  - When does it stop helping?
- **(S)** When should simplicity take precedence over a theoretically more SOLID design?
  - Give a concrete example.
- **(S)** When is a concrete dependency appropriate?
  - When would DIP be overkill?
- **(S)** When is a `switch` the right answer instead of polymorphism?
  - What signals tell you?
- **(S)** When is inheritance the right call?
  - When is it wrong?
- **(S)** When would you use a struct instead of a class, even if it means losing polymorphism?
- **(L)** How do you balance SOLID against performance and simplicity?
- **(A)** How do you decide when to stop abstracting?

---

## 19. Performance & SOLID

- **(S)** What performance costs do abstractions introduce?
  - Virtual dispatch, allocation, indirection, DI resolution
- **(S)** DIP introduces indirection on a performance-critical path.
  - What measurements would guide the decision?
  - What alternatives exist?
- **(S)** A calculation creates millions of small class instances and causes heavy GC.
  - How would SOLID influence your design decisions?
  - When would you sacrifice a principle?
- **(S)** Profiling shows interface dispatch inside a hot loop.
  - What evidence would you require before changing the design?
- **(S)** How do DI startup and resolution costs affect a large application?
  - How would you measure?
- **(L)** How do you balance SOLID against performance in a system with strict latency requirements?
- **(A)** How do you decide where abstractions add value vs where they add cost?

---

## 20. Production Troubleshooting

- **(S)** DI activation fails at startup after a refactor.
  - How would you diagnose it?
  - How would you prevent it?
- **(S)** A service intermittently throws `ObjectDisposedException` after a lifetime refactor.
  - What lifetime defect is likely?
  - How would you trace it?
- **(S)** A circular DI registration causes startup failure.
  - What does it reveal about the design?
  - How would you break the cycle?
- **(S)** A contract version mismatch between a library and a consumer causes runtime failure.
  - How would you detect it before deployment?
  - How would you prevent it?
- **(S)** A captive dependency causes stale data across requests in production.
  - What's the symptom?
  - How would you detect it at startup?
  - How would you fix it?
- **(S)** A decorator chain has the wrong order, causing caching to happen before authorization.
  - How would you detect it?
  - How would you enforce order?
- **(L)** What startup validation would you add to catch SOLID-related wiring mistakes?

---

## 21. Code Reading & Review

Read each snippet. What SOLID principles are violated, and how would you fix it?

**(S)**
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

**(S)**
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

**(S)**
```csharp
class Bird { public virtual void Fly() { } }
class Penguin : Bird { public override void Fly() => throw new NotSupportedException(); }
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
class EmailService {
    public void Send(string to, string body) {
        var smtp = new SmtpClient("smtp.example.com");
        // ...
    }
}
```

**(S)**
```csharp
class ReportGenerator {
    public void GeneratePdf(Report r) { }
    public void GenerateExcel(Report r) { }
    public void Print(Report r) { }
    public void Schedule(Report r) { }
    public void Email(Report r) { }
}
```

**(S)**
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

**(S)**
```csharp
class Program {
    static void Main() {
        var service = new OrderService();
        var result = service.Process(order);
    }
}
// OrderService internally does: new SqlConnection(), new SmtpClient(), new PaymentClient()
```

**(S)**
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

**(S)**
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

**(S)**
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

---

## 22. Real-World Scenario Scripts

**S1. The God Object**
An `OrderProcessor` validates, calculates discounts, saves to the database, charges a card, writes audit logs, and sends email. It's 2,000 lines and every change breaks something.
- Which responsibilities and change actors are present?
- How would you refactor it?
- What tests do you need first?
- How do you sequence the change without stopping delivery?
- What would you keep together?

**S2. The Growing Switch**
A payment service contains a growing `switch` over provider names. New providers arrive monthly. Every addition risks breaking existing code.
- How would you redesign it?
- Where would provider selection belong?
- What about existing tests?
- What signals tell you to change now vs later?

**S3. The Stable Switch**
A stable tax calculation has three fixed categories represented by a `switch` expression. A teammate wants to replace it with polymorphism.
- Would you?
- Justify the trade-off.
- What signals tell you it's worth the abstraction?

**S4. The Penguin Problem**
`Penguin` derives from `Bird` but `Fly()` throws `NotSupportedException`. Callers are surprised.
- What's the design flaw?
- How would you remodel the types?
- How would you evolve this without breaking callers?

**S5. The Stale Cache Repository**
A repository subtype adds caching and may return stale data while the base contract implies current data.
- Is it substitutable?
- How should the contract change?
- How would you test for it?
- What if callers can't handle staleness?

**S6. The Bloated Report Interface**
`IReportService` requires PDF export, Excel export, printing, scheduling, and email delivery. Most implementations support only two operations. Consumers mock the whole interface.
- How would you redesign the interfaces?
- How would you migrate existing implementations?
- What if it's a public interface?

**S7. The Direct-Dependency Controller**
A controller directly creates `SqlConnection`, `SmtpClient`, and a payment SDK client. Tests can't run without a database and an SMTP server.
- How would you invert these dependencies?
- Without creating meaningless wrappers?
- What if the SDK has a static API?
- How would you test without the SDK?

**S8. The 14-Dependency Service**
A service has 14 constructor dependencies. Every change touches the constructor.
- Would parameter grouping solve the problem?
- Or does the class need different responsibility boundaries?
- How would you decide?
- How would you handle the tests?

**S9. The Interface for Everything**
A team adds an interface for every class, including immutable value objects and DTOs. There are 500 interfaces with one implementation each.
- Which abstractions would you keep?
- Which would you remove?
- What's the cost of the current approach?
- How would you introduce the change?

**S10. The Captive `DbContext`**
A singleton service receives a scoped `DbContext` through constructor injection. Data is stale across requests.
- What failure modes can occur?
- How would you correct the lifetime design?
- How would you detect it at startup?
- What's the correct pattern?

**S11. The Scoped Repository in a Background Service**
A `BackgroundService` directly injects a scoped repository. It works in tests but misbehaves in production.
- How should scopes and disposal be handled?
- What if the work is long-running?
- What if it fails halfway through?

**S12. The Service Locator in Business Logic**
Business code calls `IServiceProvider.GetRequiredService<T>()` based on runtime conditions.
- How would you replace this design?
- What's the impact on testability?
- What if the type is genuinely chosen at runtime?

**S13. The Circular DI Registration**
Two application services depend on each other, causing a startup failure.
- What responsibility or workflow problem might this reveal?
- How would you break the cycle?
- What if the cycle is inherent to the domain?

**S14. The Cancellation Contract Violation**
One implementation of an interface ignores `CancellationToken`. Another throws `OperationCanceledException` after committing data.
- How would you define a substitutable cancellation contract?
- How would you enforce it?
- How would you test it?

**S15. The Cross-Cutting Pipeline**
A notification pipeline requires logging, retry, metrics, authorization, and caching.
- How would decorators or middleware preserve SRP?
- What order should they run in?
- How would you test each independently?
- What about a decorator that needs to run on both sync and async paths?

**S16. The Mocked-to-Death Test Suite**
Unit tests mock every collaborator and fail after harmless internal refactoring. Developers avoid touching the class.
- What does this indicate about test boundaries?
- About the design?
- How would you restructure?
- What would you change first?

**S17. The Duplicated Business Rules**
Business rules are duplicated across an API, a background worker, and a desktop client.
- Where should the high-level policy live?
- Which dependencies should point toward it?
- How would you consolidate without a rewrite?
- What about the desktop client that can't use the shared library?

**S18. The Circular Module Graph**
A modular monolith has circular project references between Sales, Billing, and Shipping.
- How would you identify ownership boundaries?
- How would you reverse the dependencies?
- What if the cycle is needed for a legitimate workflow?
- How would you enforce the new boundaries?

**S19. The Microservice-per-Responsibility**
A company splits every responsibility into a separate microservice to follow SRP. Operations become complex. Latency increases.
- What operational and coupling problems result?
- What would you have done instead?
- How would you consolidate without a full rewrite?

**S20. The Shared Library Break**
A shared library interface is implemented by 20 services. Adding one member breaks all of them. Some are external.
- How would ISP, contract versioning, and adapters reduce the impact?
- What about default interface members?
- How would you deprecate the old interface?

**S21. The Mixed-Responsibility API Client**
An external API client mixes transport, retries, authentication, mapping, and domain decisions. Failures are hard to reason about.
- How would you separate these responsibilities?
- How would you preserve failure semantics?
- What would the new design look like?

**S22. The 5,000-Line Legacy Class**
A legacy 5,000-line class has no tests and changes weekly. The team is afraid to touch it.
- What is the safest sequence for characterization testing and incremental extraction?
- What are the risks?
- How would you sequence the change without stopping delivery?

**S23. The Over-Engineered Design**
A design follows all five principles but requires navigating 30 types to understand one workflow. New developers take weeks to onboard.
- How would you simplify it?
- What would you keep?
- How would you avoid over-correcting?

**S24. The Tiny Strategy Classes**
Removing a conditional would require six tiny strategy classes with no independent behavior.
- Which design is clearer?
- Which is easier to change?
- What signals tell you to keep the conditional?

**S25. The Performance-Critical Indirection**
DIP introduces indirection on a performance-critical path. Every request now goes through three interfaces.
- What measurements would guide the decision?
- What alternatives exist?
- How would you know when the indirection costs too much?

**S26. The Startup DI Failure**
DI activation fails at startup after a refactor. The error message is unhelpful.
- How would you diagnose it?
- How would you prevent it?
- What startup validation would you add?

**S27. The Wrong Decorator Order**
A decorator chain has the wrong order — caching happens before authorization. A user sees another user's cached data.
- How would you detect it?
- How would you enforce order?
- How would you test for it?

**S28. The Legacy Modernization**
A legacy system violates every SOLID principle. The team wants to rewrite it. Leadership wants to keep shipping features.
- What's your sequence?
- What would you modernize first?
- What would you leave alone?
- How would you measure progress?

---