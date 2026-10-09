# Design Patterns — Complete Interview Questions

Practical questions only. No repetition. Levels: **J** Junior · **M** Mid · **S** Senior · **L** Lead · **A** Architect. Follow-ups indented where they naturally occur in a real interview.

---

## 1. Pattern Fundamentals

- **(J)** What is a design pattern?
  - What is it not?
  - How does it differ from an algorithm?
  - How does it differ from a library or framework?
- **(J)** Why are design patterns useful?
  - What do they give a team beyond the code?
- **(M)** What are the drawbacks of design patterns?
  - When do they hurt?
- **(M)** What are the three pattern categories?
  - Give one example of each.
- **(M)** How do SOLID principles relate to design patterns?
  - Which patterns directly implement which principles?
- **(M)** How do you choose a pattern for a problem?
  - What's your starting point?
- **(S)** What signals tell you a pattern is over-engineering?
  - Give a concrete example.
- **(S)** Can multiple patterns solve the same problem?
  - How do you pick?
- **(S)** When does a pattern become an anti-pattern?
  - What changes?
- **(L)** How do you build a shared vocabulary of patterns on a team without dogmatism?
- **(A)** How do design patterns differ from architectural patterns?
  - Where does each belong?

---

## 2. Creational Patterns

### Factory Method & Simple Factory

- **(J)** What problem does a factory solve?
  - What does it hide?
- **(M)** Difference between Simple Factory and Factory Method?
  - When would you use each?
- **(M)** When is a factory unnecessary?
  - What's the cost?
- **(S)** A payment service contains a growing `switch` for payment providers added every month.
  - Which pattern would you choose?
  - Where would selection and construction live?
  - What about the existing tests?
- **(S)** How do you handle a factory that needs to create objects with different lifetimes?
- **(S)** What is the difference between a factory and dependency injection?
  - When would you use each?
- **(S)** A factory uses reflection to instantiate arbitrary configured types.
  - What are the risks?
  - How would you make it safe?
  - What about trimming and AOT?
- **(L)** When would you introduce a factory vs construct directly?

### Abstract Factory

- **(M)** What problem does Abstract Factory solve?
  - When would you use one over Factory Method?
- **(M)** What is a product family?
  - Why does consistency matter?
- **(S)** How would you ensure a family of objects is created consistently?
  - What if a new product is added to the family?
- **(S)** How does Abstract Factory interact with DI?
  - When would you use one over DI?
- **(S)** A reflection-based abstract factory increases startup time.
  - When would compiled factories or source generation be justified?
  - What would you measure?

### Builder

- **(M)** What problem does Builder solve?
  - When would you use one?
- **(M)** Difference between Builder, constructor with defaults, and object initializer?
  - When would you pick each?
- **(S)** A report object has many optional settings and invalid combinations.
  - Would you use a Builder, factory method, or validated constructor?
  - What invariants must the builder enforce?
  - What if a required field is missing at `Build()`?
- **(S)** What is a fluent builder?
  - What are the trade-offs?
- **(S)** How do you handle nested builders?
- **(S)** How do you make a builder thread-safe?
- **(S)** Can a builder produce invalid partial objects?
  - How would you prevent it?

### Singleton

- **(M)** What problem does Singleton solve?
  - What does it not solve?
- **(M)** Why is Singleton often criticized?
  - What problems does it introduce?
- **(S)** Difference between the Singleton pattern and a singleton DI lifetime?
  - Which would you prefer?
  - Why?
- **(S)** What are the thread-safe ways to implement Singleton in C#?
  - Which would you use?
  - What about `Lazy<T>`?
- **(S)** A singleton cache occasionally corrupts state under load.
  - How would you separate lifetime choice from thread-safety requirements?
  - What are your options?
- **(S)** A Singleton is implemented manually even though the application uses DI.
  - Which construction, disposal, testability, and lifetime concerns favor container ownership?
- **(S)** How do you test code that depends on a Singleton?
  - What's the design fix?
- **(L)** When is Singleton the right call?
  - When is it never the right call?

### Prototype

- **(M)** What is the Prototype pattern?
  - When would you use it?
- **(S)** Difference between shallow and deep cloning?
  - What goes wrong with a shallow clone?
- **(S)** How would you implement a deep clone in C#?
  - What are the trade-offs of each approach?
- **(S)** When is `with` on a record a form of Prototype?
  - What about `ICloneable`?
  - Why is `ICloneable` discouraged?

---

## 3. Structural Patterns

### Adapter

- **(J)** What problem does Adapter solve?
  - What does it hide?
- **(M)** Difference between Adapter and Facade?
  - Give an example of each.
- **(S)** A third-party shipping SDK exposes types and operations that don't match the domain.
  - How would an Adapter protect the application?
  - What happens when the SDK changes?
  - What would you test?
- **(S)** How is an Anti-Corruption Layer related to Adapter?
  - When would you use one?
- **(S)** What's the cost of an adapter chain?
  - When is it too much?

### Decorator

- **(J)** What problem does Decorator solve?
  - How does it differ from inheritance?
- **(M)** How does Decorator differ from Proxy?
  - Give an example of each.
- **(S)** Logging, metrics, caching, retries, and authorization are duplicated across services.
  - Which behaviors belong in decorators?
  - What order should they run in?
  - Why does order matter?
- **(S)** A decorator retries a non-idempotent payment command and creates duplicate charges.
  - Which contracts were missed?
  - How would you fix the ordering?
  - How would you test for it?
- **(S)** Authentication passes when an authorization decorator is registered outside a caching decorator, leaking cached data.
  - How would you reason about decorator order?
  - How would you enforce it?
- **(S)** A decorator disposes an inner service it doesn't own.
  - How would you define ownership across the chain?
  - What's the ownership contract?
- **(S)** How is ASP.NET Core's middleware a decorator?
  - What about HTTP delegating handlers?
  - What about Streams?
- **(S)** A decorator must preserve cancellation, exception, and disposal behavior.
  - Which contract tests would you write?
- **(L)** What's your rule for when a cross-cutting concern belongs in a decorator?

### Facade

- **(M)** What problem does Facade solve?
  - What does it not hide?
- **(S)** A subsystem requires calls to six classes in a specific order.
  - Would a Facade help?
  - What behavior should it own?
  - What behavior should it not own?
- **(S)** Difference between a Facade and a Mediator?
  - When would you use each?
- **(S)** When does a Facade become a god object?
  - How would you detect it?

### Proxy

- **(M)** What problem does Proxy solve?
  - What's the difference from a Decorator?
- **(S)** A Proxy makes a remote call appear local. Callers omit timeouts and cancellation.
  - How would you make latency and failure visible in the contract?
  - What would you change about the interface?
- **(S)** A Proxy cache improves reads but returns stale security-sensitive data.
  - Which operations should bypass caching?
  - How should invalidation work?
- **(S)** Which concerns can a Proxy hide dangerously?
  - How would you expose them?
- **(S)** What's the difference between a Proxy and a lazy-loading wrapper?
  - What about a virtual proxy?
- **(S)** How does a Proxy interact with DI?
  - What about interception frameworks?

### Composite

- **(M)** What problem does Composite solve?
  - When would you use one?
- **(S)** A document tree contains files and folders that clients should traverse uniformly.
  - How would Composite model the structure?
  - What are the invariants?
  - What operations belong on the composite interface?
- **(S)** A Composite recursively traverses a very deep tree and exhausts the stack.
  - How would traversal strategy and Iterator design help?
  - What about an explicit stack?
- **(S)** When does Composite make an API harder to use?
  - What's the trade-off?
- **(S)** How would you test a Composite structure?
  - What about a malformed tree?

### Bridge

- **(M)** What problem does Bridge solve?
  - How does it differ from Adapter?
- **(S)** When would you use Bridge instead of inheritance?
  - Give an example.
- **(S)** How does Bridge relate to Strategy?
  - What's the difference?
- **(S)** When is Bridge over-engineering?

### Flyweight

- **(M)** What problem does Flyweight solve?
  - What's the intrinsic vs extrinsic state distinction?
- **(S)** When would you use Flyweight in a C# application?
  - What about string interning as a form of Flyweight?
- **(S)** What's the cost of Flyweight?
  - When would you avoid it?

---

## 4. Behavioral Patterns

### Strategy

- **(J)** What problem does Strategy solve?
  - What does it replace?
- **(M)** When would you use Strategy over a conditional?
  - When would you keep the conditional?
- **(S)** A tax calculation has three stable cases and no expected extension.
  - Would Strategy improve the design or add unnecessary indirection?
  - What signals tell you it's worth it?
- **(S)** A strategy has one stateless method.
  - Would you implement it as an interface, delegate, static function, or class?
  - What's the trade-off?
- **(S)** Difference between Strategy and State?
  - How do you tell them apart?
  - Give an example where the choice matters.
- **(S)** How does Strategy relate to Template Method?
  - When would you replace one with the other?
- **(S)** When can a C# delegate replace a Strategy class?
  - When can't it?
- **(S)** How would you test a Strategy?
  - What about testing the selection logic?

### State

- **(M)** What problem does State solve?
  - When would you use State instead of an enum?
- **(S)** An order behaves differently in Draft, Paid, Shipped, and Cancelled states.
  - When is State better than an enum with a switch?
  - How would you model transitions?
  - Where does transition validation live?
- **(S)** A State object permits transitions that violate business rules.
  - Where should transition validation live?
  - What about concurrency protection?
  - How would you prevent invalid transitions at compile time?
- **(S)** Difference between State and Strategy?
  - Why does the distinction matter?
- **(S)** How do you test a state machine?
  - What about a state with many transitions?
- **(S)** How would you persist state across a restart?
  - What about distributed state?

### Command

- **(M)** What problem does Command solve?
  - When would you use one?
- **(S)** Operations must be queued, retried, audited, and sometimes undone.
  - How would Command support those requirements?
  - What about idempotency?
  - What about ordering?
- **(S)** A command object is allocated for every item in a high-throughput stream.
  - Would delegates, structs, batching, or pooling improve the design?
  - What would you measure?
- **(S)** When is a delegate sufficient instead of a Command object?
  - When isn't it?
- **(S)** Difference between Command and Event?
  - Why does the distinction matter in a distributed system?
- **(S)** How do you handle a command that fails halfway through?
  - What about compensation?
- **(S)** How do you version a command?
  - What if the schema changes?

### Chain of Responsibility

- **(M)** What problem does Chain of Responsibility solve?
  - When would you use one?
- **(S)** Validation rules must run in order and may stop processing.
  - How would you design a Chain without hiding failures?
  - What about partial validation?
- **(S)** A Chain handler forgets to invoke the next handler, and requests disappear without errors.
  - How would you improve pipeline diagnostics?
  - What tests would catch it?
- **(S)** How is ASP.NET Core middleware a Chain of Responsibility?
  - What about a message handler pipeline?
- **(S)** Difference between Chain of Responsibility and Decorator?
  - When would you use each?
- **(S)** How do you handle an exception in the middle of a chain?
  - What about short-circuiting?

### Template Method

- **(M)** What problem does Template Method solve?
  - When would you use one?
- **(S)** A base class defines an algorithm with a few overridable steps, but subclasses are becoming fragile.
  - Would Strategy be a better replacement?
  - What signals tell you?
- **(S)** Difference between Template Method and Strategy?
  - How do you choose?
- **(S)** How does Template Method interact with the Liskov Substitution Principle?
  - What are common violations?
- **(S)** How do you prevent a subclass from breaking the template's invariants?
  - What about `sealed`?

### Mediator

- **(M)** What problem does Mediator solve?
  - When would you use one?
- **(S)** Dozens of components communicate through one Mediator, making behavior difficult to follow.
  - How would you decide which interactions should become direct?
  - What signals tell you the Mediator is overused?
- **(S)** When does Mediator become a god object?
  - How would you detect it?
- **(S)** How do you test a Mediator?
  - What about a Mediator with many participants?
- **(S)** Difference between Mediator and Facade?
  - When would you use each?

### Observer

- **(J)** What problem does Observer solve?
  - How does C#'s `event` implement it?
- **(M)** Difference between Observer and publish-subscribe?
  - What changes when a broker is involved?
- **(S)** Event subscribers are never garbage-collected because a long-lived publisher retains them.
  - How would you diagnose it?
  - How would you fix it?
  - How would you design so it can't happen?
- **(S)** One Observer handler throws and prevents later handlers from running.
  - How should failure isolation and execution order be defined?
  - What about `async void` handlers?
- **(S)** An Observer publishes to thousands of slow subscribers synchronously.
  - How would you redesign fan-out, backpressure, and failure isolation?
  - When would you use a message broker instead?
- **(S)** What is observer reentrancy?
  - Why is it dangerous?
  - How would you prevent it?
- **(S)** How do you handle subscription lifetime in a DI container?
  - What about transient subscribers?
- **(L)** When would you use `IObservable<T>` over events?
  - When would you use channels?

### Iterator

- **(M)** What problem does Iterator solve?
  - How does `IEnumerable<T>` implement it?
- **(S)** How does `yield return` implement the Iterator pattern?
  - What's the state machine underneath?
- **(S)** Difference between `IEnumerable<T>` and `IEnumerator<T>`?
  - Why does the distinction matter?
- **(S)** When does Iterator have performance implications?
  - What about multiple enumeration?
- **(S)** How would you implement a custom iterator over a tree?
  - What about a lazy iterator?

### Visitor

- **(S)** What problem does Visitor solve?
  - When would you use one?
- **(S)** Difference between Visitor and pattern matching?
  - When would you prefer each?
- **(S)** What is double dispatch?
  - How does Visitor achieve it in C#?
- **(S)** When would Visitor be over-engineering?
  - What's the alternative?
- **(S)** How do you add a new operation to a Visitor hierarchy?
  - What about a new type?
- **(L)** C# pattern matching can replace a Visitor hierarchy. How would expected type and operation changes guide the choice?

### Memento

- **(M)** What problem does Memento solve?
  - When would you use one?
- **(S)** Difference between Memento and Command undo?
  - When would you use each?
- **(S)** How would you implement Memento without exposing internal state?
- **(S)** What are the memory concerns with Memento?
  - How would you bound them?

---

## 5. Pattern Comparisons

- **(M)** Strategy vs State — how do you choose?
  - Give an example where the wrong choice causes pain.
- **(M)** Decorator vs Proxy — how do you choose?
  - Give an example of each.
- **(M)** Adapter vs Facade — how do you choose?
- **(M)** Template Method vs Strategy — how do you choose?
- **(M)** Factory Method vs Abstract Factory — how do you choose?
- **(M)** Builder vs Factory — how do you choose?
- **(M)** Observer vs publish-subscribe — how do you choose?
- **(M)** Dependency Injection vs Service Locator — why is one preferred?
- **(S)** Chain of Responsibility vs Decorator — how do you choose?
  - What about a pipeline that both processes and transforms?
- **(S)** Command vs Event — how do you choose in a distributed system?
- **(S)** Repository vs DAO — what's the difference?
- **(S)** Mediator vs Facade vs Adapter — how do you choose?
- **(L)** When do you decide a pattern comparison is not the right framing?

---

## 6. C# & .NET Implementation Decisions

- **(M)** How do interfaces, delegates, and abstract classes affect pattern implementation?
- **(M)** How does DI support Strategy, Decorator, and Factory?
  - What does it not solve?
- **(M)** Why is Service Locator considered an anti-pattern?
  - When might it be acceptable?
- **(S)** How do open generics support decorators in .NET DI?
  - What are the limitations?
- **(S)** Several `IHandler<T>` implementations must be discovered and decorated through DI.
  - How would you register them without Service Locator?
  - What about ordering?
  - What about keyed selection?
- **(S)** An ASP.NET Core middleware component needs scoped dependencies.
  - How would conventional middleware and `IMiddleware` differ?
  - What are the lifetime implications?
- **(S)** A command handler starts background work that outlives its DI scope.
  - How would you redesign task and resource ownership?
  - What about cancellation?
- **(S)** An EF Core application adds a generic Repository and Unit of Work over `DbContext`.
  - What value must those abstractions provide to justify themselves?
  - When do they hurt?
- **(S)** How do records help model commands and events?
  - What about mutable state?
- **(S)** When is pattern matching simpler than polymorphism?
  - When is it worse?
- **(S)** How do trimming and Native AOT affect reflection-based factories and proxies?
  - What are the alternatives?
- **(S)** How would you test a pipeline of decorators or handlers?
  - What would you assert?
  - What would you not assert?
- **(S)** How should async and cancellation behavior flow through decorators and handlers?
  - What contracts must each preserve?
- **(S)** How should disposal ownership work in a decorated chain?
  - What's the rule?

---

## 7. Pattern Composition

- **(S)** How would you compose a Factory that selects Strategies?
- **(S)** How would you compose Decorators around a Strategy?
- **(S)** How would you compose Commands processed through a Chain?
- **(S)** How would you compose State transitions that produce domain events?
- **(S)** How would you compose a Facade over multiple Adapters?
- **(S)** How would you compose a Mediator with Commands and Handlers?
- **(S)** When does pattern composition become a problem?
  - How would you detect it?
- **(L)** What's your rule for how many patterns can coexist in one component?

---

## 8. Async & Concurrency Patterns

- **(S)** How do you design an async Strategy?
  - What about cancellation?
- **(S)** How do you design an async Command?
  - What about idempotency?
- **(S)** How do you design a thread-safe Observer?
  - What about handler failure isolation?
- **(S)** How do you bound command processing?
  - What happens when the queue fills?
- **(S)** What are alternatives to Singleton for async initialization?
  - When would you use one?
- **(S)** How do you avoid locks across awaited work?
  - What are the failure modes?
- **(S)** A resilience pipeline retries at several nested layers and creates a traffic storm.
  - Where should timeout, retry, and circuit-breaker policies live?
  - What about composition?
- **(S)** How do you compose async decorators without leaking `ConfigureAwait` assumptions?
- **(L)** What's your rule for async contracts in a patterned design?

---

## 9. Lifecycle & Ownership

- **(S)** How do you handle disposal through a decorator chain?
  - Who owns the inner service?
- **(S)** How do you handle disposal through a proxy?
- **(S)** How do you handle event unsubscription in an Observer?
  - What about `WeakEventManager`?
- **(S)** Who owns resources created by a factory?
  - How would you document it?
- **(S)** When would you use a shared vs per-operation instance?
  - What drives the choice?
- **(S)** How does object-pool ownership interact with patterns?
  - What are the risks?
- **(S)** What happens when an object outlives its DI scope?
  - How would you detect it?
- **(L)** What's your rule for ownership across patterned designs?

---

## 10. Correctness Issues

- **(S)** How can a decorator change observable contract behavior?
  - Give an example.
- **(S)** How can a proxy hide latency or failure?
  - How would you expose them?
- **(S)** How can a state object allow invalid transitions?
  - Where should validation live?
- **(S)** How can a chain silently swallow requests?
  - How would you prevent it?
- **(S)** What is observer reentrancy?
  - How would you prevent it?
- **(S)** How can a builder produce invalid partial objects?
  - How would you enforce invariants?
- **(S)** How can a factory create objects that violate domain invariants?
  - Where should validation live?
- **(S)** What happens when a decorator retries a non-idempotent operation?
  - How would you fix it?
- **(S)** What happens when a state machine allows concurrent transitions?
  - How would you serialize them?
- **(L)** What contract tests would you write for a patterned design?

---

## 11. Performance Implications

- **(S)** What performance costs do patterns introduce?
  - Indirection, allocation, virtual dispatch, reflection
- **(S)** A request passes through dozens of decorators and mediator behaviors.
  - How would you measure whether the pipeline is a bottleneck?
  - What alternatives exist?
- **(S)** A command object is allocated for every item in a high-throughput stream.
  - Would delegates, structs, batching, or pooling improve the design?
  - What would you measure?
- **(S)** A reflection-based abstract factory increases startup time.
  - When would compiled factories or source generation be justified?
  - What would you measure?
- **(S)** An Observer publishes to thousands of slow subscribers synchronously.
  - How would you redesign fan-out?
  - What about backpressure?
- **(S)** A Composite recursively traverses a very deep tree and exhausts the stack.
  - How would traversal strategy and Iterator design help?
- **(L)** How do you balance pattern use against performance?
- **(A)** How do you decide when a pattern's cost is worth its benefit?

---

## 12. Security Implications

- **(S)** How would you use a decorator for authorization?
  - What must it not do?
- **(S)** Why is client-side authorization insufficient?
  - Where must checks live?
- **(S)** How would you validate an untrusted command?
  - Where would validation live?
- **(S)** What are the risks of a factory that activates types from configuration?
  - How would you limit it?
- **(S)** What are the risks of sensitive data in Command or Observer payloads?
  - How would you handle it?
- **(S)** A proxy cache returns stale security-sensitive data.
  - Which operations should bypass caching?
  - How would you test for it?
- **(L)** What security rules would you set for patterned designs?

---

## 13. Refactoring To Patterns

- **(S)** How would you replace a conditional with polymorphism?
  - When would that be wrong?
- **(S)** How would you replace a constructor with a factory?
- **(S)** How would you replace inheritance with delegation?
- **(S)** How would you introduce a decorator for cross-cutting behavior?
  - What's the order of changes?
- **(S)** How would you introduce an adapter at an external boundary?
- **(S)** How would you introduce a strategy without breaking callers?
- **(S)** What is branch by abstraction?
  - How does it help?
- **(S)** How do you sequence a pattern refactor safely?
  - What tests do you need first?
- **(S)** A legacy system has no tests. How would you refactor toward a pattern?
- **(L)** What's your playbook for refactoring to a pattern incrementally?

---

## 14. Refactoring Away From Patterns

- **(S)** When would you replace a one-implementation interface?
  - What's the cost of leaving it?
- **(S)** When would you collapse pass-through layers?
- **(S)** When would you replace a class hierarchy with functions or data?
- **(S)** When would you remove a premature extension point?
- **(S)** A pattern-rich codebase requires navigating 30 types for one use case.
  - How would you identify abstractions that no longer pay for themselves?
  - What would you consolidate?
- **(S)** When would you replace a Mediator with direct calls?
- **(S)** When would you replace a Repository with direct `DbContext` usage?
- **(L)** How do you decide a pattern is no longer earning its keep?
- **(A)** How do you simplify a pattern-heavy codebase without breaking behavior?

---

## 15. Anti-Patterns

- **(S)** What is the Service Locator anti-pattern?
  - Why is it harmful?
  - What replaces it?
- **(S)** What is a god object?
  - How do patterns sometimes create one?
- **(S)** What is Singleton as global mutable state?
  - Why is it dangerous?
- **(S)** What is an abstraction with no meaningful contract?
  - Give an example.
- **(S)** What happens when you apply a pattern to every class?
- **(S)** What is excessive Mediator indirection?
- **(S)** What is a generic Repository without a useful contract?
  - When does it help?
- **(S)** What is the "pattern for pattern's sake" trap?
  - How would you detect it?
- **(L)** How would you identify anti-patterns in a code review?

---

## 16. Pattern Selection by Change Pressure

- **(S)** How do you decide between a stable and volatile behavior?
  - What about runtime vs compile-time variation?
- **(S)** How does extension need influence pattern choice?
  - What about current simplicity?
- **(S)** How does team comprehension affect pattern choice?
- **(S)** When would you choose a simpler design over a pattern, even if the pattern is "correct"?
- **(L)** What's your rule for when to introduce a pattern?

---

## 17. Framework & Library Extension Design

- **(S)** What makes a stable extension point?
  - What makes one unstable?
- **(S)** How would you design a plugin contract?
  - What patterns would you use?
- **(S)** How do you version an extension point?
- **(S)** How do you design default behavior with optional customization?
- **(S)** When would you use composition over inheritance for extensibility?
- **(S)** How do you prevent a shared extension point from becoming a coupling point?
- **(L)** What's your checklist for a public extension point?
- **(A)** How do you govern extension points across versions and consumers?

---

## 18. Enterprise Application Patterns

- **(S)** What problem does Repository solve?
  - When does it add value?
  - When does it hurt?
- **(S)** What problem does Unit of Work solve?
  - Does EF Core already implement it?
- **(S)** What is the Specification pattern?
  - When would you use one?
- **(S)** What is Identity Map?
  - What about Change Tracking?
- **(S)** What is Data Mapper?
  - When would you use one over Active Record?
- **(S)** When does an ORM already implement a pattern?
  - When should you stop abstracting?
- **(L)** What's your rule for enterprise patterns in a codebase?

---

## 19. Messaging Patterns

- **(S)** Difference between Command and Event in a distributed system?
  - Why does the distinction matter?
- **(S)** What is Competing Consumers?
  - What are the trade-offs?
- **(S)** What is an Idempotent Consumer?
  - How would you implement one?
- **(S)** What is the Transactional Outbox pattern?
  - What problem does it solve?
- **(S)** What is an Inbox pattern?
  - What about deduplication?
- **(S)** What is a Process Manager or Saga?
  - When would you use one?
- **(S)** Difference between orchestration and choreography?
  - When would you pick each?
- **(S)** A workflow spans payment, inventory, and shipping services.
  - Would you use orchestration, choreography, or a Saga?
  - What about failure and compensation?
- **(L)** How do you decide which messaging pattern fits a workflow?

---

## 20. Resilience Patterns

- **(S)** What problem does Retry solve?
  - What does it not solve?
- **(S)** Why must retry behavior account for idempotency?
- **(S)** What is Timeout?
  - Where should it live?
- **(S)** What is Circuit Breaker?
  - What are the states?
  - What about half-open?
- **(S)** What is Bulkhead?
  - When would you use one?
- **(S)** What is Rate Limiting?
  - What about throttling?
- **(S)** What is Fallback?
  - What about graceful degradation?
- **(S)** How do you compose these patterns safely?
  - Why does order matter?
- **(S)** A resilience pipeline retries at several nested layers and creates a traffic storm.
  - Where should each policy live?
  - How would you prevent duplication?
- **(L)** What's your resilience standard for a service?

---

## 21. Pattern Governance

- **(S)** How do you build a shared vocabulary of patterns on a team?
- **(S)** How do you provide reference implementations without forcing adoption?
- **(S)** How do you document pattern decisions?
  - What's an architecture decision record?
- **(S)** How do you review pattern use in code review?
- **(S)** How do you decide when a pattern should be removed?
- **(S)** A team proposes mandating CQRS, Mediator, Repository, and Unit of Work in every service.
  - How would you challenge and scope the standard?
  - What would you standardize?
- **(S)** A shared internal framework hides all DI, messaging, retries, and logging behind conventions.
  - How would you balance consistency with debuggability?
- **(L)** What's your pattern governance model?
- **(A)** How do you prevent shared pattern libraries from coupling teams?

---

## 22. Legacy Modernization With Patterns

- **(S)** How would you find accidental patterns and coupling in a legacy codebase?
- **(S)** How would you use adapters around legacy systems?
- **(S)** What is the Strangler pattern?
  - How does it help with migration?
- **(S)** How would you incrementally extract responsibility from a god class?
- **(S)** How would you replace an inheritance-heavy framework?
  - What patterns would you use?
- **(S)** A legacy system uses deep Template Method hierarchies.
  - How would you migrate toward composition without a risky rewrite?
- **(S)** How would you introduce a new pattern without stopping delivery?
- **(L)** What's your playbook for pattern-driven modernization?

---

## 23. Architectural Patterns

- **(S)** Difference between a design pattern and an architectural pattern?
  - Where does each live?
- **(S)** What is Layered Architecture?
- **(S)** What is Hexagonal or Ports and Adapters?
- **(S)** What is Clean Architecture?
  - What's the dependency rule?
- **(S)** What is a Modular Monolith?
- **(S)** What is Event-Driven Architecture?
- **(S)** What is CQRS?
  - When does separating read and write models add value?
- **(S)** When would you avoid each of these?
- **(L)** How do you decide which architectural pattern fits a system?
- **(A)** How do you apply design patterns within architectural boundaries without coupling them?

---

## 24. Boundary Patterns

- **(S)** How would you use a Facade for a subsystem entry point?
- **(S)** How would you use an Adapter or Anti-Corruption Layer for external systems?
- **(S)** How would you use a Repository at persistence boundaries?
  - When would you skip it?
- **(S)** What is an API Gateway?
  - What about a Backend for Frontend?
- **(S)** A bounded context must integrate with a frequently changing vendor model.
  - Which boundary and translation patterns would isolate the change?
  - What would you test?
- **(L)** How do you choose boundary patterns for a system?

---

## 25. Distributed Workflow Patterns

- **(S)** What is synchronous orchestration?
  - What are the trade-offs?
- **(S)** What is event choreography?
  - What are the trade-offs?
- **(S)** What is a Saga?
  - What is compensation?
- **(S)** What is Outbox?
  - What about idempotency?
- **(S)** What are the consistency trade-offs between these patterns?
- **(S)** An event-driven system loses traceability because behavior flows through many handlers.
  - Which observability and ownership patterns would you add?
  - How would you correlate events?
- **(L)** How do you decide between orchestration and choreography for a workflow?

---

## 26. Cross-Cutting Platform Patterns

- **(S)** What is a middleware pipeline?
  - What patterns does it use?
- **(S)** What is a decorator chain?
  - When would you prefer one over the other?
- **(S)** What is policy-based authorization?
  - What pattern does it use?
- **(S)** What are resilience handlers?
  - How are they composed?
- **(S)** How do you establish central standards without hidden global behavior?
- **(L)** What belongs in a shared platform layer?
  - What doesn't?

---

## 27. Evaluating Pattern Value

- **(S)** How do you measure whether a pattern reduced change cost?
- **(S)** How do you measure whether a pattern improved testability?
- **(S)** How do you measure whether a pattern made collaboration clearer?
- **(S)** How do you measure the runtime and operational overhead?
- **(S)** What evidence would you require before standardizing a pattern?
- **(L)** How do you evaluate a pattern-rich design?
- **(A)** How do you govern pattern adoption across an organization?

---

## 28. Code Reading & Review

Read each snippet. What pattern is present or missing, what's wrong, and how would you fix it?

**(S)**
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

**(S)**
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

**(S)**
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

**(S)**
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

**(S)**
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
*(Three separate loggers; caller picks one.)*

**(S)**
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

**(S)**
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

**(S)**
```csharp
public class Config {
    private static Config _instance;
    public static Config Instance => _instance ??= new Config();
    private Config() { }
    public Dictionary<string, string> Values { get; } = new();
}
```

**(S)**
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

**(S)**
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

**(S)**
```csharp
public class Order {
    public Guid Id { get; }
    public List<Line> Lines { get; } = new();
    public decimal Total { get; private set; }
    public void AddLine(Line l) { Lines.Add(l); Total += l.Price; }
}
```
*(Domain logic is complete, but callers must construct `Order` with a public parameterless constructor — no factory, no validation.)*

**(S)**
```csharp
public class NotificationService {
    public NotificationService(
        ICustomerRepo r1, IOrderRepo r2, IEmailSvc e, ISmsSvc s,
        ILogger l, ICache c, IPaymentGateway p, IShippingSvc sh,
        ITaxCalc t, IInventorySvc i, INotifSvc n, IAuditSvc a,
        IMetricsSvc m, IConfig cfg) { }
}
```

---

## 29. Real-World Scenario Scripts

**S1. The Growing Switch**
A payment service contains a growing `switch` over payment provider names. New providers arrive monthly. Every addition risks breaking existing code.
- Which pattern would you choose?
- Where would selection and construction live?
- What about existing tests?
- What signals tell you to change now vs later?

**S2. The Stable Switch**
A tax calculation has three stable cases and no expected extension. A teammate wants to replace the switch with Strategy.
- Would you?
- Justify the trade-off.
- What signals tell you it's worth the abstraction?

**S3. The Duplicated Cross-Cutting Concerns**
Logging, metrics, caching, retries, and authorization are duplicated across services.
- Which behaviors belong in decorators?
- Which belong in middleware?
- Which belong in the services themselves?
- What order should they run in?
- Why does order matter?

**S4. The Non-Idempotent Retry**
A decorator retries a non-idempotent payment command and creates duplicate charges.
- Which contracts were missed?
- How would you fix the ordering?
- How would you test for it?
- What would you change about the design?

**S5. The Leaking Authorization Decorator**
Authentication passes when an authorization decorator is registered outside a caching decorator, leaking cached data across users.
- How would you reason about decorator order?
- How would you enforce it?
- How would you test for it?

**S6. The Corrupted Singleton Cache**
A singleton cache occasionally corrupts state under load.
- How would you separate lifetime choice from thread-safety requirements?
- What are your options?
- What would you measure?

**S7. The Event Leak**
Event subscribers are never garbage-collected because a long-lived publisher retains them.
- How would you diagnose it?
- How would you fix it?
- How would you design so it can't happen?

**S8. The Throwing Observer**
One Observer handler throws and prevents later handlers from running.
- How should failure isolation and execution order be defined?
- What about `async void` handlers?
- How would you test for it?

**S9. The Leaky Remote Proxy**
A Proxy makes a remote call appear local. Callers omit timeouts and cancellation.
- How would you make latency and failure visible in the contract?
- What would you change about the interface?
- What about existing callers?

**S10. The Silent Chain**
A Chain handler forgets to invoke the next handler, and requests disappear without errors.
- How would you improve pipeline diagnostics?
- What tests would catch it?
- How would you prevent it structurally?

**S11. The Reflection-Based Factory**
A factory uses reflection to instantiate arbitrary configured types and fails only after trimming.
- What are the risks?
- How would you redesign activation for safety and compatibility?
- What about AOT?

**S12. The Invalid State Transition**
A State object permits transitions that violate business rules.
- Where should transition validation live?
- What about concurrency protection?
- How would you prevent invalid transitions at compile time?

**S13. The Disposing Decorator**
A decorator disposes an inner service it doesn't own. Callers get `ObjectDisposedException`.
- How would you define ownership across the chain?
- What's the ownership contract?
- How would you test for it?

**S14. The Overbuilt Pipeline**
A request passes through dozens of decorators and mediator behaviors. Latency is up. Debugging is hard.
- How would you measure whether the pipeline is a bottleneck?
- What alternatives exist?
- How would you simplify without breaking behavior?

**S15. The Command Storm**
A command object is allocated for every item in a high-throughput stream.
- Would delegates, structs, batching, or pooling improve the design?
- What would you measure?
- What would you change first?

**S16. The Sync Observer Fan-Out**
An Observer publishes to thousands of slow subscribers synchronously. One slow subscriber delays all others.
- How would you redesign fan-out?
- What about backpressure?
- What about failure isolation?
- When would you use a message broker instead?

**S17. The Slow Reflection Factory**
A reflection-based abstract factory increases startup time.
- When would compiled factories or source generation be justified?
- What would you measure?
- What about AOT compatibility?

**S18. The Stale Proxy Cache**
A Proxy cache improves reads but returns stale security-sensitive data.
- Which operations should bypass caching?
- How should invalidation work?
- How would you test for it?

**S19. The Deep Tree Stack Overflow**
A Composite recursively traverses a very deep tree and exhausts the stack.
- How would traversal strategy and Iterator design help?
- What about an explicit stack?
- When would you switch to a non-recursive traversal?

**S20. The Nested Resilience Pipeline**
A resilience pipeline retries at several nested layers and creates a traffic storm.
- Where should timeout, retry, and circuit-breaker policies live?
- Why does nesting create a problem?
- How would you compose safely?

**S21. The Scoped Middleware**
An ASP.NET Core middleware component needs scoped dependencies but is registered as a singleton.
- How would conventional middleware and `IMiddleware` differ?
- What are the lifetime implications?
- How would you fix it?

**S22. The Outliving Command Handler**
A command handler starts background work that outlives its DI scope. Data is lost or corrupted.
- How would you redesign task and resource ownership?
- What about cancellation?
- What about a hosted service?

**S23. The Generic Repository Over EF Core**
An EF Core application adds a generic Repository and Unit of Work over `DbContext`. Queries become harder to write.
- What value must those abstractions provide to justify themselves?
- When do they hurt?
- What would you remove?

**S24. The Manual Singleton**
A Singleton is implemented manually even though the application uses DI.
- Which construction, disposal, testability, and lifetime concerns favor container ownership?
- What would you change?
- What if the class is used before the container starts?

**S25. The Command That Outlives Its Scope**
A command handler starts background work that outlives its DI scope.
- How would you redesign task and resource ownership?
- What about cancellation?
- What about a hosted service?

**S26. The Pattern-Rich Codebase**
A pattern-rich codebase requires navigating 30 types for one use case. New developers take weeks to onboard.
- How would you identify abstractions that no longer pay for themselves?
- What would you consolidate?
- What would you keep?
- How would you sequence the simplification?

**S27. The Mandated Patterns**
A team proposes mandating CQRS, Mediator, Repository, and Unit of Work in every service.
- How would you challenge and scope the standard?
- What would you standardize?
- What would you leave to team discretion?

**S28. The Hidden Framework**
A shared internal framework hides all DI, messaging, retries, and logging behind conventions. Debugging is hard.
- How would you balance consistency with debuggability?
- What would you expose?
- What would you document?

**S29. The Legacy Template Method**
A legacy system uses deep Template Method hierarchies. Adding behavior requires modifying the base.
- How would you migrate toward composition without a risky rewrite?
- What patterns would you use?
- What tests do you need first?
- How would you sequence the change?

**S30. The Distributed Workflow**
A workflow spans payment, inventory, and shipping services. Failures leave inconsistent state.
- Would you use orchestration, choreography, or a Saga?
- What about compensation?
- What about idempotency?
- How would you test for partial failure?

**S31. The Untraceable Event Flow**
An event-driven system loses traceability because behavior flows through many handlers.
- Which observability and ownership patterns would you add?
- How would you correlate events?
- What would you change about the design?

**S32. The Copied Resilience Code**
Teams copy different versions of the same resilience patterns.
- What should become a shared platform capability?
- What should remain service-specific?
- How would you migrate?

**S33. The Pattern-for-Pattern's-Sake**
Every class implements a pattern. The codebase is unreadable. Onboarding takes months.
- How would you identify abstractions that add no value?
- What would you consolidate?
- What would you keep?
- How would you prevent this in the future?

**S34. The Async Command Without Cancellation**
An async command handler doesn't propagate cancellation. Long-running operations can't be stopped.
- What contract must the command preserve?
- How would you fix it?
- How would you test it?

**S35. The Observer Reentrancy**
An Observer handler publishes an event that triggers the same handler again. Infinite loop.
- What is observer reentrancy?
- How would you prevent it?
- What about a re-entrancy guard?

---