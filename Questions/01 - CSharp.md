# C# Interview Questions — Complete Master List

Practical questions only. No repetition. Levels: **J** Junior · **M** Mid · **S** Senior · **L** Lead · **A** Architect. Follow-ups indented where they naturally occur in a real interview.

---

## 1. Type System & Fundamentals

- **(J)** Difference between value types and reference types?
  - Where do boxed values live?
  - Where does a captured local variable live?
  - Where does a struct field inside a class live?
- **(M)** Is "value types live on the stack" accurate?
  - Give three cases where a value type is on the heap.
  - Does placement affect semantics?
- **(M)** What is boxing? What does it cost beyond allocation?
  - Where does boxing happen implicitly?
  - How do generic collections avoid it?
  - Where does it still happen with generics?
- **(S)** Can a value type have reference semantics? Can a reference type have value semantics?
- **(S)** What is a `ref struct`? Why can't it be boxed or used across `await`?
  - What type crosses the await boundary instead?
  - What do you give up?
- **(S)** Difference between `Span<T>` and `Memory<T>`?
  - Why does one exist when the other does?
  - When would `Span<T>` be wrong?
- **(M)** Difference between `default(T)` for a struct vs a reference type?
- **(S)** What is a `Nullable<T>` at the runtime level?
- **(S)** What is the runtime cost difference between a generic instantiated with a struct type argument vs a class type argument?

---

## 2. Variables, Constants & Initialization

- **(J)** Difference between `const` and `readonly`?
- **(M)** Difference between `static readonly` and `const`?
- **(S)** A public `const` in a library changes value. Consumer isn't recompiled. What happens?
  - Why doesn't this affect `static readonly`?
  - What about enum values?
  - What's your rule for public constants?
- **(S)** What is `beforefieldinit` and how does it affect static initialization timing?
- **(S)** Two types reference each other's static fields. What can go wrong?
  - When would you prefer `Lazy<T>`?
  - What's the cost of `Lazy<T>`?
- **(M)** Why does the compiler require definite assignment?
- **(M)** What is `var`? Is it a type?

---

## 3. Operators, Conversion & Overflow

- **(J)** Difference between implicit and explicit conversion?
- **(M)** Difference between `is`, `as`, and a cast?
  - When would you use each?
  - What does each cost?
  - Which would you prefer in a hot loop?
- **(M)** What does `checked`/`unchecked` do? What's the default for integer overflow?
- **(S)** If you overload `==`, what else must you change?
  - What happens if you don't?
- **(S)** What are user-defined conversions? When do they backfire?
  - How do they interact with overload resolution?
- **(M)** `a == b` vs `a.Equals(b)` for strings — which would you use and why?
- **(S)** What is the difference between `Convert.ToInt32`, `int.Parse`, and a cast?
- **(M)** What does `??=` do? When does the right-hand side evaluate?
- **(S)** What is the difference between a reference conversion and a boxing conversion?

---

## 4. Control Flow & Pattern Matching

- **(J)** Difference between a switch statement and a switch expression?
- **(M)** What is fall-through? How does C# restrict it?
- **(M)** What is a property pattern? A relational pattern? A list pattern?
  - How does a list pattern lower to IL?
  - What's the evaluation order in `and`/`or`/`not`?
- **(S)** What does exhaustiveness mean in a switch expression?
  - What happens when a new enum value is added?
  - How do you make it a compile-time failure?
  - What about a sealed hierarchy?
- **(S)** When does a switch on a string compile to a jump table vs a series of comparisons?
- **(M)** What does `goto case` do, and when would you use it?
- **(S)** When would you use pattern matching vs polymorphism?
  - What signals tell you to switch?
  - What's the cost of each?

---

## 5. Methods & Parameters

- **(J)** What is a method signature?
- **(M)** Difference between `ref`, `out`, and `in`?
  - When would `in` hurt performance?
  - What's a defensive copy, and when does `in` cause one?
- **(S)** Why can't `ref` cross an `await`?
- **(M)** What is `params`? How does it allocate?
  - How would you avoid the allocation?
- **(S)** Difference between a local function and a lambda?
  - What about a static local function?
- **(S)** What is overload resolution? What makes two overloads ambiguous?
  - Why is adding an optional parameter a source-breaking change?
- **(M)** What is the difference between passing a reference type by value and by `ref`?
- **(S)** How would you refactor a method with nine parameters?
  - What if it's public with 500 callers?

---

## 6. Classes, Structs & Object Model

- **(J)** Difference between a class and a struct?
- **(M)** When would you pick a struct over a class?
  - What if it's larger than 16 bytes?
  - What if it must implement an interface?
- **(S)** What is a `readonly struct`? What does it prevent?
- **(S)** What is a defensive copy? When does the compiler emit one silently?
  - How would you detect it in a hot loop?
  - How do you avoid it?
- **(S)** Why are mutable structs considered harmful?
- **(S)** What happens when you call a mutating method on `list[0]` where `T` is a struct?
  - Why?
  - How would you make the mutation stick?
- **(M)** Difference between a field and a property?
  - When would you expose a field instead?
- **(S)** What is the object layout of a class with three int fields and two string fields?
  - How does it differ from a struct with the same fields?

---

## 7. Inheritance, Interfaces & Polymorphism

- **(J)** Difference between an interface and an abstract class?
- **(M)** When would you pick one over the other?
- **(S)** What are default interface members? Why were they added?
  - What are their limitations?
  - What's the binary compatibility impact?
- **(S)** Difference between `virtual`, `abstract`, `override`, `new`, and `sealed`?
  - What happens when `new` is called through a base reference?
  - When is `sealed` a breaking change?
- **(M)** Why is `override` generally preferred over `new`?
- **(S)** What is the fragile base class problem?
  - How do you design a base class that's evolvable?
- **(S)** Can an interface have static members? Static abstract members?
  - What problem do static abstract interface members solve?
- **(S)** What is explicit interface implementation? When is it useful?
- **(S)** How does the runtime dispatch a virtual call vs an interface call?
- **(M)** What is polymorphism?

---

## 8. Encapsulation & Access

- **(J)** List the access modifiers and what they do.
- **(M)** Difference between `internal` and `private`?
- **(S)** Difference between `protected internal` and `private protected`?
- **(S)** What does `InternalsVisibleTo` do? What are its risks?
  - How would you scope it narrowly?
- **(S)** How does `internal` behave across assemblies?
- **(L)** What's your rule for choosing between `public`, `internal`, and `private`?
- **(A)** A library exposes too much surface and can't evolve. How do you reduce it without breaking consumers?

---

## 9. Properties & Fields

- **(J)** What is a property? What is an auto-property?
- **(M)** What is an init-only property?
- **(S)** What is a `required` member?
- **(S)** What is a `field`-backed property in C# 14? What problem does it solve?
- **(S)** What is a computed property? When would you avoid one?
- **(M)** What is a collection initializer? An object initializer?
- **(S)** How does a property with a backing field differ from an auto-property at the IL level?
- **(S)** What is null-conditional assignment? When does the right-hand side evaluate?

---

## 10. Constructors & Initialization

- **(J)** What is a constructor?
- **(M)** What is constructor chaining with `this` and `base`?
- **(S)** What is a primary constructor on a class?
  - What does it not guarantee compared to a record?
  - How does it interact with closure allocation?
- **(S)** What is the order of field initializers, base constructor, and constructor body?
- **(S)** Why is calling a virtual method from a constructor dangerous?
- **(S)** What happens if a constructor throws?
  - What state is the object in?
- **(S)** How do you prevent a type from being constructed in an invalid state?
- **(L)** What's your rule for constructors in a domain model?

---

## 11. Equality, Hashing & Comparison

- **(J)** Difference between reference equality and value equality?
- **(M)** What is the `Equals`/`GetHashCode` contract?
  - What happens if you break it?
  - How would you test it?
- **(S)** Why are mutable dictionary keys dangerous?
  - How would you detect this in production?
  - How would you prevent it structurally?
- **(S)** Why doesn't `List<T>` override `Equals` for structural comparison?
- **(M)** What is `IEquatable<T>` and why does it exist?
- **(S)** Difference between `IComparable<T>` and `IComparer<T>`?
- **(S)** How do you define equality across an inheritance hierarchy?
- **(S)** How would you implement a stable `GetHashCode` for a type with a collection member?
  - What if the collection is unordered?
- **(S)** What's wrong with `==` on `double`? What would you use instead?
- **(S)** How does `string.GetHashCode` randomization work? What does it mean for persisted hashes?

---

## 12. Records & Immutability

- **(M)** What is a record? How does it differ from a class?
- **(M)** What is a `with` expression?
- **(S)** What is a record struct? How does its equality differ from a record class?
- **(S)** A record has an `IReadOnlyList<T>` member. What's wrong with its equality?
  - How would you fix it?
  - What if the collection must be mutable?
- **(S)** How does record equality behave with inheritance?
- **(M)** What are `init`-only and `required` members?
- **(S)** How do you make a type deeply immutable when it holds a collection?
- **(S)** What is `ImmutableArray<T>` and how does it differ from `T[]`?
- **(S)** What does a `with` expression cost for a large record?
- **(L)** When would you deliberately make a type not value-equal?

---

## 13. Generics

- **(J)** Why are generics better than `object`?
- **(M)** What are generic constraints? List the common ones.
- **(S)** What is covariance and contravariance?
  - Why can't `IList<T>` be covariant?
  - Give an example of each in the BCL.
- **(S)** Difference between `where T : class` and `where T : class?`?
- **(S)** What is generic math? What are static abstract interface members?
- **(S)** What's the runtime cost of instantiating a generic type with many struct type arguments?
- **(S)** What is `unmanaged`? When would you use it?
- **(S)** What is `new()` and when is it needed?

---

## 14. Delegates, Lambdas, Closures & Events

- **(J)** What is a delegate? What is a lambda?
- **(M)** Difference between `Action`, `Func`, and `Predicate`?
- **(S)** What is a closure? What does the compiler generate for one?
  - When does it not allocate?
  - What happens if it captures `this`?
  - How would you find a closure-related leak?
- **(S)** What does this print, and why is it different between `for` and `foreach`?
  ```csharp
  var actions = new List<Action>();
  for (int i = 0; i < 3; i++) actions.Add(() => Console.WriteLine(i));
  foreach (var a in actions) a();
  ```
- **(S)** Difference between `event` and a public delegate field?
- **(S)** A singleton holds an event and transient services subscribe. What's the risk?
  - How would you fix it?
  - Why can't you unsubscribe a lambda?
  - What if the subscriber is registered as transient in DI?
- **(S)** A handler in a multicast delegate throws. What happens to the others?
  - How do you isolate handler failures?
  - What about `async void` handlers?
- **(S)** What is a method group? When is it converted to a delegate?
- **(S)** Difference between a delegate field, an interface, and a generic struct callback in a hot path?

---

## 15. LINQ & Iterators

- **(M)** What is deferred execution?
  - What happens if you enumerate a query twice?
  - How would you detect multiple enumeration?
  - When is it actually fine?
- **(S)** Difference between `IEnumerable<T>` and `IQueryable<T>`?
  - What happens if a client-side method is used in an `IQueryable` query?
  - How would you detect unsupported translations?
- **(M)** Difference between `First`, `FirstOrDefault`, `Single`, `SingleOrDefault`?
- **(S)** What does `yield return` compile to?
  - Why can't it appear inside a `try` with a `catch`?
  - What happens to a disposable if enumeration stops early?
- **(S)** When does LINQ hurt performance?
  - How would you rewrite it in a hot path?
  - When would that be premature?
- **(S)** How do expression trees differ from delegates? What does a LINQ provider receive?
- **(S)** What happens if a LINQ query is enumerated inside a loop over a large dataset?
- **(S)** How would you page over an `IQueryable<T>` safely with a stable sort key?

---

## 16. Nullability

- **(M)** What are nullable reference types? What does the compiler actually enforce?
- **(S)** What is null-state flow analysis?
- **(S)** What does the `!` operator do? When is it a smell?
- **(M)** What do `[NotNullWhen]`, `[MaybeNull]`, and `[MemberNotNull]` do?
- **(S)** How do you handle a third-party library that isn't annotated?
- **(S)** What happens with nullable annotations in generic code?
- **(L)** How would you migrate a 150-project solution to nullable reference types?
  - Why enable annotations before warnings?
  - How do you stop new `!` usage?
  - How do you measure whether it actually improved correctness?

---

## 17. Tuples & Deconstruction

- **(J)** What is a tuple? What is a value tuple?
- **(M)** Difference between a value tuple and `System.Tuple`?
- **(M)** What is deconstruction?
- **(S)** When would you use a tuple vs a dedicated type?
  - What about in a public API?
  - What about serialization?
- **(S)** What is a discard?
- **(S)** Why are tuple element names not part of the runtime signature?

---

## 18. Strings & Culture

- **(J)** Why are strings immutable?
- **(M)** When would you use `StringBuilder`?
- **(S)** What's the difference between culture-sensitive and ordinal comparison?
  - When would you use each?
  - What's wrong with `ToLower()` for case-insensitive comparison?
  - How would you choose a comparer for a case-insensitive dictionary?
- **(S)** What does `string.Intern` do? When would you use it?
- **(S)** What does `string.GetHashCode` randomization mean for persisted hashes?
- **(S)** How would you parse a large string without allocating substrings?
- **(S)** What is a raw string literal? When is it useful?
- **(S)** What are interpolated string handlers? What problem do they solve?
- **(S)** What are UTF-8 string literals?

---

## 19. Collections

- **(M)** Difference between `List<T>`, `T[]`, `HashSet<T>`, and `Dictionary<TKey, TValue>`?
- **(S)** Difference between `IReadOnlyList<T>`, `ReadOnlyCollection<T>`, and `ImmutableArray<T>`?
- **(S)** What happens when a collection is modified during enumeration?
  - How would you fix it safely?
- **(S)** What collection would you return from a public API?
  - Why not `List<T>`?
  - What if callers need to mutate it?
- **(S)** Difference between `ConcurrentDictionary`, `Dictionary`, and `ImmutableDictionary`?
- **(S)** What is a collection expression? When would you use one?
- **(S)** When would you use a `Queue<T>` vs a `Stack<T>` vs a `Channel<T>`?
- **(S)** How would you choose a collection by access pattern and concurrency model?
- **(S)** What is the difference between `HashSet<T>` and `SortedSet<T>`?

---

## 20. Exceptions

- **(J)** What does `try/catch/finally` do?
- **(M)** Difference between `throw;` and `throw ex;`?
- **(S)** What are exception filters? Why are they better than catch-and-rethrow?
  - What's the risk of side effects in a filter?
  - What if the filter logs?
- **(S)** When would you use a result type instead of an exception?
- **(S)** Why are exceptions expensive?
  - When does the cost matter?
  - What's the alternative in a hot path?
- **(S)** What happens if an exception is thrown in a `finally` block?
- **(S)** What is a first-chance exception?
- **(S)** How do you preserve the stack trace when wrapping an exception?
- **(S)** What is the difference between `catch` and `catch when` in terms of observable behavior?
- **(L)** What's your team's exception policy?

---

## 21. Disposal & Resource Ownership

- **(M)** What is `IDisposable`? What does `using` do?
- **(S)** Difference between disposal and finalization?
- **(S)** What is `SafeHandle` and why is it preferred over a finalizer?
- **(S)** If a disposable is passed into a method, who owns it?
  - How would you document the ownership?
- **(S)** What is `IAsyncDisposable` and when would you use it?
- **(S)** What is the full `IDisposable` pattern?
  - Why is `GC.SuppressFinalize` called in `Dispose`?
- **(S)** What happens to a disposable inside an iterator when the consumer stops enumerating early?
- **(S)** What is object resurrection? When does it happen?
- **(L)** What's your rule for ownership of disposable resources?

---

## 22. Async / Await

- **(J)** What does `await` do?
- **(M)** Does `async` create a thread?
- **(S)** What is a synchronization context?
  - What causes a sync-over-async deadlock?
  - Does `ConfigureAwait(false)` fix it?
  - What's the difference between a deadlock and thread-pool starvation?
- **(S)** Why is `async void` dangerous?
  - When is it acceptable?
- **(S)** What does `Task.WhenAll` throw if multiple tasks fail?
  - How do you get all exceptions?
- **(S)** What is `ValueTask`? When should an API return it?
  - What must callers do differently?
  - What happens if it's awaited twice?
- **(S)** How do you propagate cancellation correctly?
  - What does "cooperative cancellation" mean?
- **(S)** What is `IAsyncEnumerable<T>`?
  - How does it differ from `Channel<T>`?
  - How does it handle backpressure?
- **(S)** A library method has `Task.Run` inside it. Is that a bug?
- **(S)** What does the async state machine look like at the IL level?
- **(S)** When is a task completed synchronously?
- **(S)** What is an unobserved task exception?
- **(S)** How do you implement a timeout that composes with an external cancellation token?
- **(S)** What is the difference between `Task.Run` and an async I/O call?
- **(L)** What are your team's async conventions?
- **(A)** A legacy service can't be fully async. How do you prevent thread-pool starvation during a partial migration?

---

## 23. Concurrency

- **(J)** What is a race condition?
- **(M)** What does `lock` guarantee?
  - What does it not guarantee?
  - What about visibility and ordering?
- **(S)** Difference between `lock`, `Monitor`, `SemaphoreSlim`, and `Interlocked`?
  - When is `Interlocked` not enough?
- **(S)** What does `volatile` guarantee and not guarantee?
- **(S)** `ConcurrentDictionary` — is a check-then-act still safe?
  - Why can `GetOrAdd`'s factory run twice?
  - How do you make initialization exactly once?
- **(S)** What is a deadlock? How do you diagnose one from a thread dump?
  - How do you prevent lock-ordering deadlocks?
  - What about lock-free code?
- **(S)** How would you implement bounded concurrency across thousands of operations?
  - How do you handle one failure without stopping the rest?
  - How do you choose the limit?
- **(S)** What's backpressure? How does a bounded `Channel<T>` provide it?
- **(S)** What is the ABA problem?
- **(S)** What is `System.Threading.Lock` in modern C#?
- **(S)** How would you implement per-key serialization while allowing parallelism across keys?
- **(S)** What is a `SemaphoreSlim` leak? How would you detect one?
- **(L)** How would you document a type as thread-safe vs thread-compatible?
- **(A)** How would you architect to minimize shared mutable state?

---

## 24. Memory & GC

- **(M)** What are GC generations? What is the LOH?
- **(S)** What are GC roots?
- **(S)** How would you find a memory leak from a dump?
  - How do you distinguish a leak from allocation pressure?
  - How would you find the GC root path?
- **(S)** Difference between workstation and server GC?
  - What workload does each suit?
- **(S)** What is `stackalloc`? When is it unsafe?
- **(S)** What is `ArrayPool<T>`? What's the reset requirement?
- **(S)** What are hidden allocations in C#? Where do they come from?
  - LINQ, closures, boxing, string interpolation, `params object[]`
- **(S)** What's a defensive copy and how does it hurt performance?
- **(S)** What is `ref return`? When is it valid?
- **(S)** What is the interaction between finalizers, the finalization queue, and shutdown?
- **(S)** How would you reduce GC pauses in a latency-sensitive service?

---

## 25. Performance & Benchmarking

- **(M)** Difference between benchmarking and profiling?
- **(S)** Why can a microbenchmark mislead?
  - What about JIT warm-up?
  - What about GC pressure?
- **(S)** When would you use `dotnet-counters` vs `dotnet-trace` vs a dump?
- **(S)** What's an allocation profile? What does it tell you that a CPU profile doesn't?
- **(S)** How would you find and fix hidden allocations in a hot loop?
- **(S)** A benchmark shows a 5× speedup but production shows none. How do you explain it?
- **(S)** When is object pooling a net loss?
- **(L)** How would you design a performance regression gate for CI that isn't flaky?
- **(A)** A service is fast in benchmarks but slow under load. What would you investigate?

---

## 26. Reflection, Source Generation & AOT

- **(M)** What is reflection? What's the cost?
- **(S)** Difference between reflection and source generation?
- **(S)** What is trimming? Why does it break reflection?
  - How do you fix it?
- **(S)** What is Native AOT? What constraints does it impose?
- **(S)** What is `[DynamicallyAccessedMembers]` and when would you use it?
- **(S)** What is the difference between trimming, single-file publishing, and Native AOT?
- **(S)** When would you use `dynamic` vs reflection vs expression trees vs source generation?
- **(A)** A migration to Native AOT would cut cold-start but break dependencies. How would you evaluate and sequence it?
- **(S)** How do Roslyn analyzers change a codebase?

---

## 27. Expression Trees & Dynamic

- **(M)** What is an expression tree? When would you use one?
- **(S)** How does an expression tree differ from a delegate?
- **(S)** When does `dynamic` bind — compile time or runtime? What's the cost?
- **(S)** How does a LINQ provider consume an expression tree?
- **(S)** When is `dynamic` a design smell?
- **(L)** What's your rule for `dynamic` in a codebase?

---

## 28. Interop & Unsafe

- **(M)** What is P/Invoke? What is marshalling?
- **(S)** What is pinning? When is it needed?
- **(S)** What is `unsafe` code? When is it justified?
- **(S)** What is the cost of marshalling across the managed/unmanaged boundary?
- **(S)** How would you isolate unsafe code in a codebase?
- **(L)** What rules would you set for unsafe code?

---

## 29. Time

- **(M)** Difference between `DateTime`, `DateTimeOffset`, `DateOnly`, and `TimeOnly`?
- **(M)** Why should timestamps be stored in UTC?
- **(S)** What is `DateTimeKind`? What goes wrong with `Unspecified`?
- **(S)** What happens during a DST transition?
  - What's the spring-forward gap?
  - What's the fall-back overlap?
  - How would you schedule a job at "9am local" correctly?
- **(S)** What is `TimeProvider` and why is it useful?
  - How would you make a service testable that calls `DateTime.UtcNow` directly?
- **(S)** How would you handle a job scheduled at "2am local" that runs twice on the fall-back day?
- **(S)** When is `DateTimeOffset` the wrong choice?
- **(S)** What's the difference between a duration and an instant?
- **(A)** A system relies on wall-clock time for ordering. What are the risks?

---

## 30. Serialization

- **(M)** What is serialization? What is a data contract?
- **(S)** What is version tolerance? How do you design for it?
- **(S)** How does serialization interact with constructors?
- **(S)** How does serialization interact with nullable annotations?
- **(S)** What are the risks of deserializing untrusted input?
- **(S)** Difference between a DTO and a domain type?
  - Why not share domain types between services?
- **(S)** How would you design a message contract that survives evolution?
- **(S)** What happens when a serialized field is removed?
- **(L)** What's your rule for DTOs vs domain types?

---

## 31. Public API Design & Versioning

- **(M)** Difference between source compatibility and binary compatibility?
- **(S)** Why is adding an optional parameter a binary breaking change?
  - What's the safe way to add a parameter?
- **(S)** Why is returning `List<T>` from a public API usually wrong?
  - What would you return instead?
- **(S)** How would you redesign a method with too many optional parameters?
  - What if 500 consumers can't all migrate at once?
- **(S)** How do you deprecate a widely used public method?
  - How do you track adoption?
  - When is it safe to remove?
- **(S)** What is type forwarding and when is it needed?
- **(S)** How do nullable annotations affect API compatibility?
- **(S)** What is the risk of a public mutable struct?
- **(L)** What's your API review checklist?
- **(A)** How do you govern a public contract over a multi-year lifecycle?

---

## 32. Language Versioning & Target Frameworks

- **(M)** Difference between a language version and a runtime version?
- **(S)** What is `LangVersion`? When would you set it?
- **(S)** What is the difference between LTS and STS releases?
- **(S)** Which C# features require runtime support vs compiler support?
- **(S)** How would you multi-target a library across .NET Framework, .NET 8, and .NET 10?
- **(L)** What is your language and framework version policy?
- **(A)** How do you sequence a framework upgrade across a large solution?

---

## 33. Domain Modeling

- **(M)** What is a value object? What is an entity?
- **(S)** How would you model a value object in C#?
  - What about equality and validation?
- **(S)** How would you model an entity in C#?
- **(S)** How do you prevent an object from being constructed in an invalid state?
- **(S)** How would you model a discriminated union in C#?
- **(S)** How would you model optionality without nulls?
- **(S)** How would you model a state machine so adding a new state is caught at compile time?
- **(L)** When would you use a record vs a class vs a struct in a domain model?
- **(A)** How do you avoid coupling between services through shared domain types?

---

## 34. Dependency Injection & Hosting

- **(M)** What are the DI lifetimes? What are the risks of each?
- **(S)** What is a captive dependency?
  - What's the symptom?
  - How would you detect it at startup?
- **(S)** How does the DI container manage disposal?
  - What if a transient is resolved from the root scope?
- **(S)** What is a hosted service? What lifecycle does it follow?
- **(S)** A hosted service starts before the app is ready and stops without draining. How would you fix it?
- **(S)** How would you ensure in-flight requests finish during a rolling deployment?
- **(S)** A singleton needs a scoped resource. How do you structure it?
- **(L)** What's your DI convention for lifetimes?

---

## 35. Configuration

- **(M)** Difference between `IOptions<T>`, `IOptionsSnapshot<T>`, and `IOptionsMonitor<T>`?
- **(S)** Why is reading `IConfiguration` directly in a service a problem?
- **(S)** A config value changes at runtime and behavior becomes inconsistent across requests. How would you diagnose it?
- **(S)** How do you handle secrets in configuration?
  - What about rotation?
- **(S)** How would you design a value that changes at runtime to take effect without restarting?
- **(L)** What's your convention for configuration?

---

## 36. Observability & Production Debugging

- **(M)** Difference between logging, metrics, and traces?
- **(S)** What is structured logging? Why does it matter?
- **(S)** A service is slow under load. How would you diagnose it?
- **(S)** A service is consuming memory at a constant rate. How would you distinguish a leak from churn?
- **(S)** A service intermittently hangs with low CPU. What would you check?
- **(S)** What would you alert on for an API service?
  - Why is "oldest message age" better than "queue depth"?
- **(S)** How would you find which requests are causing high GC pressure?
- **(S)** A trace breaks at a service boundary. What's happening?
- **(S)** Logs from different services can't be correlated. How would you fix it?
- **(S)** A metric exploded cardinality and took down the backend. What happened?
- **(S)** An incident happened and no alert fired. How would you design alerts so this doesn't happen?

---

## 37. Distributed Patterns

- **(S)** How would you make an operation idempotent?
  - Where does the idempotency key live?
  - How long do you keep it?
- **(S)** What's the outbox pattern and why would you use it?
- **(S)** How would you handle retries without causing a retry storm?
  - What's jitter and why does it matter?
- **(S)** What is a circuit breaker? Where would you scope it?
  - Per downstream? Per tenant? Global?
- **(S)** How would you propagate cancellation from a client through to a downstream API?
- **(S)** How do you handle a saga that partially fails halfway through?
- **(S)** How do you handle optimistic concurrency with row versions?

---

## 38. Security

- **(M)** What is integer overflow and when is it dangerous?
- **(S)** What is a timing attack? How do you compare secrets safely?
- **(S)** What's unsafe deserialization? How would you prevent it?
- **(S)** What are the risks of reflection invoked on user-controlled type names?
- **(S)** How do you avoid leaking sensitive data in logs or exceptions?
- **(S)** How do you handle cryptographic secrets in memory?
- **(L)** What security rules would you enforce in code review?

---

## 39. Modernization & Migration

- **(S)** How would you migrate a legacy .NET Framework service to .NET 10?
  - What breaks first?
  - How do you sequence it?
- **(L)** How would you enable nullable reference types across a large solution?
- **(L)** How would you move a service from sync to async without a rewrite?
- **(L)** How would you introduce a new analyzer to a codebase with thousands of existing violations?
- **(L)** How would you modernize a deep inheritance hierarchy incrementally?
- **(A)** A large legacy codebase needs modernization but can't stop shipping. How do you sequence it?

---

## 40. Engineering & Architecture Governance

- **(S)** What does "dependency direction" mean and how do you enforce it?
- **(S)** How would you write an architecture test?
- **(L)** When would you use a shared library vs a shared service?
- **(L)** How do you balance readability against performance?
- **(A)** How do you decide between OO, functional, and data-oriented design?
- **(A)** How do you balance consistency and team autonomy in a large org?
- **(L)** How do you decide what becomes shared platform guidance vs team discretion?
- **(A)** How do you measure maintainability without vanity metrics?

---

## 41. Code Reading & Debugging

Read each snippet. What does it do, what's wrong, and how would you fix it?

**(S)**
```csharp
foreach (var x in list)
    if (x < 0) list.Remove(x);
```

**(S)**
```csharp
if (!dict.ContainsKey(k)) dict[k] = Compute(k);
```

**(S)**
```csharp
try { F(); } catch (Exception ex) { throw ex; }
```

**(S)**
```csharp
button.Click += async (s, e) => { await DoWorkAsync(); throw new Exception(); };
```

**(S)**
```csharp
IEnumerable<string> ReadLines(string path) {
    using var reader = new StreamReader(path);
    while (!reader.EndOfStream) yield return reader.ReadLine();
}
var first = ReadLines("f.txt").First();
```

**(S)**
```csharp
if (!cache.ContainsKey(k)) cache[k] = ExpensiveCompute(k);
```

**(S)**
```csharp
public class Svc {
    public Svc(IConfiguration config) { _url = config["Url"]; }
}
```

**(S)**
```csharp
services.AddSingleton<Cache>();
services.AddScoped<RequestContext>();
services.AddSingleton<Service>(); // Service depends on both
```

**(S)**
```csharp
var t = Type.GetType(name);
var method = t.GetMethod("Run");
method.Invoke(instance, null);
```

**(S)**
```csharp
Span<byte> buffer = stackalloc byte[input.Length];
```

**(S)**
```csharp
public class Order {
    public Guid Id { get; set; }
    public List<Line> Lines { get; set; } = new();
}
```

**(S)**
```csharp
class A { public virtual void M() => Console.WriteLine("A"); }
class B : A { public new void M() => Console.WriteLine("B"); }
A a = new B();
a.M();
```

**(S)**
```csharp
var actions = new List<Action>();
for (int i = 0; i < 3; i++) actions.Add(() => Console.WriteLine(i));
```

**(S)**
```csharp
public string Name
{
    get => _name;
    set => _name = value ?? throw new ArgumentNullException();
}
```
*(Same class also defines `==` and `GetHashCode` using `Name`.)*

**(S)**
```csharp
record Order(Guid Id, IReadOnlyList<Line> Lines);
var a = new Order(id, new List<Line> { l1 });
var b = new Order(id, new List<Line> { l1 });
Console.WriteLine(a == b);
```

**(S)**
```csharp
public Task<Result> ProcessAsync(Order o)
{
    return Task.Run(() => HeavySyncWork(o));
}
```

**(S)**
```csharp
var sem = new SemaphoreSlim(10);
foreach (var item in items)
{
    await sem.WaitAsync();
    _ = ProcessAsync(item);
}
```

**(S)**
```csharp
public async Task<string> GetAsync()
{
    using var client = new HttpClient();
    return await client.GetStringAsync(_url);
}
```

---

## 42. Real-World Scenario Scripts

Each scenario is a 20–40 minute interview conversation with natural follow-ups.

**S1. The Hashset That Silently Duplicated**
A `HashSet<Order>` is supposed to deduplicate orders. Records with identical data are being treated as distinct. `Order` has an `IReadOnlyList<OrderLine>` member.
- What do you check first?
- How does record equality interact with the list member?
- What about `GetHashCode`?
- What if lines are in a different order?
- What if `Order` is used as a key in a `ConcurrentDictionary` and mutated?
- How would you design the type so this can't happen?

**S2. The Service That Hangs Under Load**
An ASP.NET Core service hangs under load. CPU is low. No exceptions. Team suspects a deadlock. You find `.Result` in a few places.
- Is that the cause in ASP.NET Core?
- How would you confirm with a dump?
- What's the difference between deadlock and thread-pool starvation?
- How do you fix it?
- How do you prevent reintroduction?

**S3. The Consumer That Overwhelmed the Downstream**
A consumer fires a task per message and calls a downstream API. Under burst load the downstream returns 429s, then times out, then the consumer OOMs.
- What's the root cause?
- How do you bound concurrency?
- How do you choose the limit?
- What happens when the downstream is fully down?
- How do you preserve ordering per entity?
- How do you test this?

**S4. The Hot Loop That Allocates**
A pricing method runs per request. GC time is 20% of request time. The method uses LINQ and a lambda over a few thousand items.
- How do you find the allocation source?
- You find iterator allocations. What are your options?
- You find closure allocations. What do you do?
- You find boxing. Where could it come from?
- You reduce allocations but GC time barely drops. Why?
- How do you prevent regression?

**S5. The Parser That Can't Await**
A zero-copy parser uses `ReadOnlySpan<byte>`. It needs to call an async API mid-parse. The compiler rejects holding the span across the await.
- Why?
- What are your options?
- How would you choose between `Memory<T>`, buffering, and pipelines?
- What is `ReadOnlySequence<T>` and when do you get multiple segments?
- How would you test a parser that operates on spans?
- What's the failure mode if the reader is advanced incorrectly?

**S6. The Struct That Won't Stay Changed**
A mutable struct is stored in a `List<T>`. A method mutates a field. The list still has the old value.
- Why?
- How do you fix it?
- What is a defensive copy?
- When does the compiler emit one silently?
- What's the performance impact?
- How would you design a high-performance mutable type?

**S7. The Event That Never Dies**
A singleton publishes an event. Transient services subscribe on construction. Memory is 4 GB after a few days. The singleton's invocation list has tens of thousands of entries.
- Why?
- How would you find it in production?
- Why can't you unsubscribe a lambda?
- How do you fix it?
- What if the subscriber is registered as transient in DI?
- How would you design an event system that doesn't leak by construction?

**S8. The DST That Billed Twice**
A billing job runs daily at "2am local" per customer. During fall-back DST it ran twice. During spring-forward it didn't run at all.
- Why?
- How do you fix the scheduling model?
- How do you make it idempotent?
- How do you test it?
- What happens when a government changes DST rules?

**S9. The Public API That Can't Evolve**
A public method has five optional parameters. Consumers report confusion. Some pass `correlationId` positionally and break when parameters are inserted. No cancellation support.
- What's the core problem?
- Why is adding an optional parameter a binary break?
- How do you redesign without breaking consumers?
- What's your deprecation strategy?
- What about consumers who can't migrate for a year?
- How do you validate the new API before shipping?

**S10. The Nullable Migration That Stalled**
A 150-project solution needs nullable reference types. The last attempt added `!` everywhere. How do you run this so it lands?
- Why enable annotations before warnings?
- Why fix leaves first?
- How do you handle unannotated third-party libraries?
- How do you stop new `!` usage?
- How do you measure whether it actually improved correctness?

**S11. The Cache That Lost Updates**
A shared in-memory cache has a check-then-act bug. Two threads both see a missing key and both compute.
- How would you fix it?
- Why can `ConcurrentDictionary.GetOrAdd`'s factory run twice?
- When does that matter?
- How do you make initialization exactly once?
- How do you decide between locks, immutable snapshots, and partitioning?

**S12. The Reflection Library Under AOT**
A reflection-based library must support Native AOT. Half the reflection paths break under trimming.
- What breaks?
- How do you diagnose trim warnings?
- What is `[DynamicallyAccessedMembers]`?
- When is source generation a better fit?
- How do you test AOT compatibility?
- How do you keep a reflection path for consumers who need it?

**S13. The Exception Policy That Drowned the Signal**
A service logs every exception at error level. Expected validation failures are drowning real incidents. On-call ignores alerts.
- How do you restructure error handling?
- When would you model a failure as a result type?
- What are exception filters and why are they useful?
- How do you preserve stack traces across layers?
- What are the risks of catching `Exception`?
- How do you enforce the policy across a team?

**S14. The Captive Dependency**
A singleton depends on a scoped service. In dev it works. In production the scoped service holds stale data across requests.
- What's happening?
- How would you detect it at startup?
- What's the correct pattern?
- What about `IServiceScopeFactory`?
- How would you prevent it structurally?

**S15. The Retry Storm**
A downstream has a brief outage. All clients retry immediately. The downstream never recovers.
- What's the fix?
- What's exponential backoff?
- Why does jitter matter?
- How do you bound total retry time?
- How do you avoid retrying non-transient failures?

**S16. The Trace That Broke at a Boundary**
Distributed tracing shows the trace stopping at service B. Service C is a separate trace.
- How do you propagate trace context?
- What about async background work?
- What about fire-and-forget tasks?
- How do you test propagation?

**S17. The PII in the Logs**
A compliance audit finds user email addresses in logs. Some are in messages, some in exception data.
- How do you identify PII fields?
- How do you redact at the logging layer?
- What about existing logs?
- What about exception messages from libraries?

**S18. The Multi-Tenant Cache Leak**
A shared cache returns another tenant's data under load. Keys are tenant-scoped but the cache key doesn't include tenant.
- How would you fix it?
- How would you prevent it structurally?
- What about a per-tenant cache with a shared backing store?
- How would you test for cross-tenant leakage?

**S19. The Optimistic Concurrency That Lost an Update**
Two requests read the same row, modify it, and write. One update overwrites the other silently.
- How does optimistic concurrency fix this?
- What does the row version look like?
- What does the caller do on conflict?
- When would you use pessimistic locking instead?

**S20. The Circuit Breaker That Took Everyone Down**
A circuit breaker is scoped globally. One tenant's failures open the breaker for all tenants.
- Where should the breaker be scoped?
- What's the cost of per-tenant breakers?
- How do you handle a tenant that's always failing?
- How do you handle a slow recovery?

**S21. The Deserialization That Ran Code**
An attacker sends a crafted payload. The service deserializes it. Code runs on the server.
- What serializers are unsafe by default?
- How do you deserialize untrusted input safely?
- What about type resolution?
- How would you audit existing deserialization code?

**S22. The Trimming That Broke Serialization**
Publishing with trimming enabled makes the app crash on startup. The serializer can't find a type.
- What does trimming do?
- How do you tell it what to keep?
- When would you use source generation instead?
- How do you test trimming compatibility?

**S23. The Hosted Service That Outlived the App**
A background service keeps running after shutdown. In-flight work is abandoned. The next deploy causes duplicate processing.
- What lifecycle does a hosted service follow?
- How do you drain on shutdown?
- How do you handle the timeout?
- How would you test graceful shutdown?

**S24. The `ValueTask` Awaited Twice**
A method returns `ValueTask<int>` from a cache. A caller awaits it twice. The second await returns wrong data or throws.
- Why?
- When is it safe to await twice?
- When should an API return `ValueTask`?
- What should callers do differently?

**S25. The `Task.Run` That Starved the Pool**
A library method uses `Task.Run` internally around a blocking call. Under load, thread-pool starvation appears in an unrelated part of the app.
- How would you find it?
- Why is `Task.Run` in a library usually wrong?
- When is it acceptable?
- How would you fix it?

**S26. The Semaphore That Never Released**
A service's throughput slowly degrades over hours. Restarting fixes it. A `SemaphoreSlim` was used to limit concurrency.
- How would you detect it?
- How would you make the release guaranteed?
- What's the difference from a memory leak?

**S27. The `AsyncLocal` That Didn't Propagate**
A correlation ID is set in middleware. Some background work loses it. Logs can't be correlated.
- How does `AsyncLocal` propagate?
- What about `Task.Run`?
- What about `ConfigureAwait(false)`?
- What's the fix?

**S28. The Static Init Deadlock**
Two types reference each other's static fields. Under some conditions the type initializer throws or hangs.
- What's happening?
- What is `beforefieldinit`?
- When does the CLR run a static constructor?
- How would you break the cycle?
- When would you prefer `Lazy<T>`?

**S29. The ArrayPool That Returned Dirty Data**
A pooled buffer still contains the previous request's data. Occasionally a response contains another user's data.
- What's the root cause?
- When would you reset — on rent or on return?
- How would you test for this?
- What's the security implication?

**S30. The LOH Fragmentation OOM**
A service runs fine in dev but OOMs in a container with a 1 GB limit. GC runs constantly.
- What's the LOH?
- How do large buffers fragment the heap?
- What are your options?
- How would you measure it?

**S31. The Feature Flag Per-Request**
A feature flag is checked on every request. Under load, latency spikes.
- What's happening?
- How would you cache the evaluation?
- How do you handle flag changes?
- What if the flag is per-user?

**S32. The Health Check That Caused an Outage**
A liveness probe checks the database. The database is slow. The orchestrator kills all pods. The service goes down entirely.
- What's wrong?
- Difference between liveness and readiness?
- What should each check?
- How do you avoid cascading failure?

**S33. The Framework Upgrade That Broke Everything**
An upgrade from .NET 6 to .NET 10 breaks a dozen dependencies. Some have no compatible version.
- What's the risk?
- How do you isolate the blockers?
- What if a dependency can't be upgraded?
- How do you sequence the upgrade?

**S34. The Benchmark vs Production Gap**
A benchmark shows a 5× speedup but production shows no improvement.
- How would you explain it?
- What's missing from the benchmark?
- What would you measure instead?

**S35. The Record with a Mutable Collection Key**
A record with a `List<T>` member is used as a dictionary key. Two "equal" records aren't equal. Then someone mutates the list and the hash changes.
- What's wrong?
- How would you fix equality?
- How would you fix hashing?
- What if the collection must be mutable?

---