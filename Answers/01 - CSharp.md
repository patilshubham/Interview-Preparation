# C# Technical Interview Question Bank

**Purpose:** A consolidated, interview-ready question bank for C# and .NET interviews at Junior through Architect levels. Questions are organized by topic, progress from fundamentals to advanced reasoning, and include realistic scenario-based questions with structured follow-ups. Main questions are independently understandable; follow-ups explore depth, trade-offs, failure modes, and production implications.

**How to use:** Levels indicate the depth of reasoning expected — [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Questions marked **(Scenario)** describe a realistic engineering situation. Short alternatives are optional, more conversational ways to open the same topic.

---

## Table of Contents

1. [Type System & Fundamentals](#1-type-system--fundamentals)
2. [Variables, Constants & Static Initialization](#2-variables-constants--static-initialization)
3. [Operators, Conversions & Overflow](#3-operators-conversions--overflow)
4. [Control Flow & Pattern Matching](#4-control-flow--pattern-matching)
5. [Methods & Parameters](#5-methods--parameters)
6. [Classes, Structs & the Object Model](#6-classes-structs--the-object-model)
7. [Inheritance, Interfaces & Polymorphism](#7-inheritance-interfaces--polymorphism)
8. [Encapsulation & Access Control](#8-encapsulation--access-control)
9. [Properties, Fields & Initialization](#9-properties-fields--initialization)
10. [Constructors & Object Creation](#10-constructors--object-creation)
11. [Equality, Hashing & Comparison](#11-equality-hashing--comparison)
12. [Records & Immutability](#12-records--immutability)
13. [Generics](#13-generics)
14. [Delegates, Lambdas, Closures & Events](#14-delegates-lambdas-closures--events)
15. [LINQ & Iterators](#15-linq--iterators)
16. [Nullability](#16-nullability)
17. [Tuples & Deconstruction](#17-tuples--deconstruction)
18. [Strings, Text & Culture](#18-strings-text--culture)
19. [Collections](#19-collections)
20. [Exceptions & Error Handling](#20-exceptions--error-handling)
21. [Disposal & Resource Management](#21-disposal--resource-management)
22. [Async/Await & Task Programming](#22-asyncawait--task-programming)
23. [Concurrency & Parallelism](#23-concurrency--parallelism)
24. [Memory Management & the Garbage Collector](#24-memory-management--the-garbage-collector)
25. [Performance Engineering & Benchmarking](#25-performance-engineering--benchmarking)
26. [Reflection, Source Generation & AOT](#26-reflection-source-generation--aot)
27. [Expression Trees & Dynamic](#27-expression-trees--dynamic)
28. [Interop & Unsafe Code](#28-interop--unsafe-code)
29. [Date, Time & Time Zones](#29-date-time--time-zones)
30. [Serialization & Data Contracts](#30-serialization--data-contracts)
31. [Public API Design & Versioning](#31-public-api-design--versioning)
32. [Language & Runtime Versioning](#32-language--runtime-versioning)
33. [Domain Modeling](#33-domain-modeling)
34. [Dependency Injection & Hosting](#34-dependency-injection--hosting)
35. [Configuration & Secrets](#35-configuration--secrets)
36. [Observability & Production Debugging](#36-observability--production-debugging)
37. [Distributed Systems & Resilience](#37-distributed-systems--resilience)
38. [Security](#38-security)
39. [Modernization & Migration](#39-modernization--migration)
40. [Engineering & Architecture Governance](#40-engineering--architecture-governance)
41. [Code Reading & Debugging](#41-code-reading--debugging)
42. [Scenario-Based Interviews](#42-scenario-based-interviews)

---

## 1. Type System & Fundamentals

**Q1.1 [J–M]** C# types divide into value types and reference types. Beyond the usual "one lives on the stack" answer, what is the real semantic difference between them — what differs in assignment, comparison, and parameter passing?

- **Q1.1.1:** Where does a boxed value live, and what does boxing change about the value's identity?
- **Q1.1.2:** A lambda captures a local int variable. Where does that variable now live, and why did it move?
- **Q1.1.3:** A class has a field of struct type. Where does that struct instance live?

**Q1.2 [M]** Is the statement "value types live on the stack" accurate? Give at least three situations where a value type is actually allocated on the heap.

- **Q1.2.1:** Does where a value type is stored change its observable behavior, or only its performance characteristics?

**Q1.3 [M]** What is boxing, and what does it cost beyond the single allocation?

- **Q1.3.1:** Where does boxing occur implicitly in everyday C# code?
- **Q1.3.2:** How do generic collections eliminate boxing for value types?
- **Q1.3.3:** Where can boxing still occur even when you're using generics?

**Q1.4 [S]** Can a value type exhibit reference semantics, and can a reference type exhibit value semantics? Give a concrete example of each from the BCL or real code you've written.

**Q1.5 [S]** What is a `ref struct`, and why is it forbidden from being boxed, stored as a field of a normal class, or held across an `await`?

- **Q1.5.1:** When a `ref struct` needs to survive an await, what type typically crosses the boundary instead?
- **Q1.5.2:** What capabilities do you give up by adopting `ref struct` constraints into an API?

**Q1.6 [S]** What is the practical difference between `Span<T>` and `Memory<T>`, and why does the latter exist when the former is cheaper?

- **Q1.6.1:** In what situations would `Span<T>` be the wrong choice even though it's available?

**Q1.7 [M]** What does `default(T)` produce for a struct, a class, and `Nullable<T>` respectively, and how does the runtime actually represent `Nullable<int>`?

**Q1.8 [S]** At the runtime level, what is the cost difference between instantiating a generic type with a struct type argument versus a class type argument, and why does the JIT treat them differently?

---

## 2. Variables, Constants & Static Initialization

**Q2.1 [J–M]** What is the difference between `const`, `static readonly`, and an instance `readonly` field, and when would you choose each?

**Q2.2 [S] (Scenario)** You maintain a library that exposes `public const int MaxRetries = 3;`. You change the value to 5 and publish a new version of the library. A consumer running the new library DLL was compiled against the old one and has not recompiled. What value do they observe, and why?

- **Q2.2.1:** Why does the same change behave differently with `static readonly`?
- **Q2.2.2:** Do enum member values have the same problem?
- **Q2.2.3:** What is your rule for when a public constant is acceptable?

**Q2.3 [S]** What does the `beforefieldinit` flag do, and how does it change when a type's static initialization runs relative to `beforefieldinit`-free types?

**Q2.4 [S] (Scenario)** Two types' static constructors each read a static field of the other type. Under some startup orderings, initialization throws or hangs. What is happening, and how do you break the cycle?

- **Q2.4.1:** When would you introduce `Lazy<T>` here, and what does it cost you?

**Q2.5 [M]** Why does the C# compiler enforce definite assignment before a local variable can be read? What category of bug is it preventing?

**Q2.6 [M]** What does `var` mean to the compiler, and how is it fundamentally different from `dynamic`?

---

## 3. Operators, Conversions & Overflow

**Q3.1 [J]** What is the difference between an implicit and an explicit conversion in C#?

**Q3.2 [M]** You need to convert an object reference to a derived type. When would you use a cast, the `as` operator, and a pattern-matching `is` check, and what does each do when the conversion isn't valid?

- **Q3.2.1:** What is the performance cost of each approach?
- **Q3.2.2:** Which would you use in a hot loop that processes mostly-correctly-typed items, and why?

**Q3.3 [M]** What do the `checked` and `unchecked` keywords do, and what is the default behavior for integer overflow in a typical release build?

**Q3.4 [S]** If you overload the `==` operator on a type, what else must you change for the type to behave consistently, and what breaks if you don't?

- **Q3.4.1:** What does `Dictionary<TKey, TValue>` do if your equality story is inconsistent between `Equals` and `GetHashCode`?

**Q3.5 [S]** What are user-defined conversions, and when have they caused real problems in code you've seen or written?

- **Q3.5.1:** How do user-defined conversions interact with overload resolution in ways that surprise people?

**Q3.6 [M]** For two strings, when would you use `==` versus `a.Equals(b)`, and is there any practical difference between them for strings?

**Q3.7 [S]** What is the difference between `Convert.ToInt32`, `int.Parse`, and a direct cast when converting a string or object to an int?

**Q3.8 [M]** What does the `??=` operator do, and when exactly does its right-hand side get evaluated?

**Q3.9 [S]** What is the difference between a reference conversion and a boxing conversion at the IL level, and why does that distinction matter for performance?

---

## 4. Control Flow & Pattern Matching

**Q4.1 [J]** What is the difference between a switch statement and a switch expression, and when does each read better?

**Q4.2 [M]** C# forbids implicit fall-through between switch sections. Why did the language make that choice, and what do you do when two cases genuinely need to share logic?

**Q4.3 [M–S]** Explain the property, relational, and list patterns. Give one realistic example where each earns its place.

- **Q4.3.1:** How does a list pattern with a length check lower to IL — is it doing anything smarter than indexing?
- **Q4.3.2:** In a compound pattern using `and`, `or`, and `not`, what evaluation order can the candidate rely on?

**Q4.4 [S]** What does exhaustiveness checking mean for a switch expression, and what happens — silently — when someone later adds a new member to an enum you're switching over?

- **Q4.4.1:** How would you turn "an unhandled new enum value" into a compile-time failure?
- **Q4.4.2:** How does exhaustiveness behave differently over a closed, sealed class hierarchy?

**Q4.5 [S]** When the compiler lowers a switch over many string constants, it can produce something better than a linear chain of comparisons. What does it generate, and when does it fall back to plain comparisons?

**Q4.6 [M]** What does `goto case` do, and when is it a reasonable tool rather than a code smell?

**Q4.7 [S]** When would you model behavior with pattern matching instead of polymorphism, and what signals in the design tell you to switch from one to the other?

- **Q4.7.1:** What is the maintenance cost of each approach when a new variant is added?

---

## 5. Methods & Parameters

**Q5.1 [J–M]** What makes up a method signature in C#, and what is deliberately excluded from it? Why do those choices matter when overloading?

**Q5.2 [M]** Explain `ref`, `out`, and `in` parameters, and when each is appropriate.

- **Q5.2.1:** When can passing a large readonly struct with `in` actually hurt performance?
- **Q5.2.2:** What is a defensive copy, and when does the compiler silently emit one?

**Q5.3 [S]** Why can't a `ref` local or `ref` parameter be used across an `await`, and what would you do when the data genuinely needs to outlive the suspension point?

**Q5.4 [M]** How does the `params` modifier work at the call site, and when does it allocate? How would you avoid the allocation in a performance-sensitive path?

**Q5.5 [S]** What is the difference between a local function and a lambda expression, and when does that difference become a performance or correctness issue?

- **Q5.5.1:** What does `static` on a local function or lambda change, and why was that keyword introduced?

**Q5.6 [S]** Walk me through how the compiler resolves an overloaded call. What makes two otherwise-plausible overloads ambiguous?

- **Q5.6.1:** Why can *adding* an optional parameter to an existing method be a source-breaking change for consumers?

**Q5.7 [M]** When you pass a reference-type argument by value versus by `ref`, what can the callee change in each case? Illustrate with a method that tries to replace the object.

**Q5.8 [S] (Scenario)** You're reviewing code and find a public method that takes nine parameters, three of them optional. How would you refactor it, and how does your answer change if it has several hundred callers you don't control?

---

## 6. Classes, Structs & the Object Model

**Q6.1 [J–M]** When would you choose a struct over a class? Your answer should go beyond "it's small" — what properties must the type have for struct semantics to be correct?

- **Q6.1.1:** What if the data is small but the type must implement an interface and be used polymorphically everywhere?
- **Q6.1.2:** At what size does "it's small" stop being a good argument, and why?

**Q6.2 [S]** What does `readonly struct` guarantee, and what silent cost can it introduce when the struct is large and passed around?

**Q6.3 [S] (Scenario)** A colleague reports that calling a method on a readonly field of struct type is unexpectedly slow, and a struct copy shows up in the profiler on a path where they never wrote a copy operation. What is happening, and how do you confirm and fix it?

- **Q6.3.1:** How would you design the struct so the compiler never needs to emit the hidden copy?

**Q6.4 [S]** Why are mutable structs considered harmful? Give a concrete failure case a team could hit without realizing structs were the cause.

**Q6.5 [S] (Scenario)** `List<MyStruct>` holds items. Code calls `list[0].Mutate()` and the list still contains the old value. Explain exactly why, then show how to make the mutation stick.

- **Q6.5.1:** Why is the "fix" often worse than redesigning the struct as immutable?

**Q6.6 [M]** What is the real difference between exposing a field and exposing a property, and when would you deliberately expose a field?

**Q6.7 [S]** Roughly how is a class instance with three int fields and two string reference fields laid out in memory, and how does that differ from a struct with the same fields?

---

## 7. Inheritance, Interfaces & Polymorphism

**Q7.1 [J–M]** When would you choose an interface over an abstract class, and vice versa? Assume the type will be consumed by other teams.

**Q7.2 [S]** What are default interface members, what problem were they added to solve, and what do they *not* solve?

- **Q7.2.1:** What is the binary compatibility story when a default member is added to a shipped interface?
- **Q7.2.2:** What limitations remain for state and accessibility?

**Q7.3 [S]** Explain what `virtual`, `abstract`, `override`, `new`, and `sealed` each do on a method, and trace what happens when a method hidden with `new` is invoked through a base-class reference.

- **Q7.3.1:** When can sealing an override become a breaking change for consumers?

**Q7.4 [M]** Why is `override` almost always preferable to `new` when a derived class wants different behavior?

**Q7.5 [S] (Scenario)** You add an innocent-looking method to a widely used base class, and a consumer's build starts behaving differently — or their derived class silently stops being called. What is the fragile base class problem, and how do you design a base class that stays evolvable?

**Q7.6 [S]** Can an interface declare static members? What do static abstract interface members enable, and which everyday BCL feature depends on them?

**Q7.7 [S]** What is explicit interface implementation, and when is it the right tool?

**Q7.8 [S]** How does the runtime dispatch a virtual method call differently from an interface call, and why were interface dispatch costs historically a concern for generic collections?

---

## 8. Encapsulation & Access Control

**Q8.1 [J]** Walk through C#'s access modifiers — `public`, `protected`, `internal`, `private`, `protected internal`, and `private protected` — and give a one-line rule for when each is appropriate.

**Q8.2 [M]** When you build a library used by other teams, what is the practical difference between `internal` and `private` in terms of what you're committing to support?

**Q8.3 [S]** `protected internal` and `private protected` are easy to confuse. State precisely who can access a member under each.

**Q8.4 [S] (Scenario)** Your tests need access to internals, so someone adds `InternalsVisibleTo` for the test assembly. Over time, other assemblies are added too, and internals start leaking into production code. What are the risks, and how would you scope and police this?

**Q8.5 [L–A]** A shipped library exposes far more public surface than intended, and now every change is a potential breaking change for someone. How do you reduce the exposed surface without breaking existing consumers, and how do you prevent the same drift in the future?

---

## 9. Properties, Fields & Initialization

**Q9.1 [M]** What does an init-only setter guarantee, and what does it still not protect against?

**Q9.2 [S]** What does the `required` member feature add that init-only properties don't?

**Q9.3 [S]** C# 13/14 introduced `field`-backed properties. What problem do they solve, and what did people do before they existed?

**Q9.4 [S]** When is a computed property the right design, and when does it become a hidden performance or correctness problem?

- **Q9.4.1:** What would make you convert a computed property into a method?

**Q9.5 [M]** What is the difference between a property with an explicit backing field and an auto-property at the IL level, and why can that matter for binary compatibility when you later add logic?

**Q9.6 [S]** In `obj?.Property = value`, when does the right-hand side evaluate, and what pitfall does that create?

---

## 10. Constructors & Object Creation

**Q10.1 [M]** When a derived-class constructor runs, what is the exact order of: instance field initializers, the base constructor, and the derived constructor body?

**Q10.2 [S] (Scenario)** A base class constructor calls a virtual method, and a derived class overrides it and touches derived state. The override runs before the derived fields are initialized. Walk me through what goes wrong and how you would restructure the design.

**Q10.3 [S]** What happens if a constructor throws? What state is the half-constructed object in, and who can still observe it?

**Q10.4 [S] (Scenario)** A domain type can currently be constructed with an empty name and a negative quantity, and invalid objects travel deep into the system before anyone notices. How do you change the type so an invalid instance cannot exist?

- **Q10.4.1:** Where do you draw the line between constructor validation and a separate factory or validator?

**Q10.5 [S]** What is a primary constructor on a class, and how does it differ from a positional record in the guarantees it gives you?

- **Q10.5.1:** When can a primary constructor parameter quietly turn into a closure allocation?

**Q10.6 [L]** In a domain model, what is your rule for what a constructor may do — validation, I/O, publishing events — and why?

---

## 11. Equality, Hashing & Comparison

**Q11.1 [J–M]** What is the difference between reference equality and value equality, and which one does the default `object.Equals` provide?

**Q11.2 [M]** State the contract between `Equals` and `GetHashCode`, and describe a concrete failure you get when the contract is broken.

- **Q11.2.1:** How would you test a hand-written equality implementation?

**Q11.3 [S] (Scenario)** A type used as a dictionary key has a mutable property included in `GetHashCode`. In production, lookups intermittently fail for keys that are definitely present. What is happening, how would you detect it, and how would you prevent it structurally?

**Q11.4 [M]** Why doesn't `List<T>` implement value equality, and what should you do when you need structural comparison of collections?

**Q11.5 [M]** Why does `IEquatable<T>` exist when `object.Equals` is already available?

**Q11.6 [S]** When would you implement `IComparable<T>` versus write an `IComparer<T>`, and what does each imply about ownership of the ordering logic?

**Q11.7 [S]** What goes wrong when you try to define sensible value equality across an inheritance hierarchy, and what are your options?

**Q11.8 [S]** How would you implement `GetHashCode` for a type containing a collection member, and what changes if that collection is unordered?

**Q11.9 [S]** What is wrong with comparing `double` values with `==`, and what would you use instead in real code?

**Q11.10 [S]** .NET randomizes string hash codes per process. What does that break if you relied on the old behavior, and what is the correct approach for hashes that must survive restarts?

---

## 12. Records & Immutability

**Q12.1 [M]** What does declaring a record give you over a class, and what does the `with` expression actually do?

**Q12.2 [S]** How does equality differ between a record class and a record struct, and why does the record struct default surprise people coming from structs?

**Q12.3 [S] (Scenario)** A record has an `IReadOnlyList<T>` member. Two records with identical data compare unequal, and when the same records are used as dictionary keys, lookups fail. Explain both failures and how you would fix the design.

- **Q12.3.1:** What if the collection genuinely must be mutable?

**Q12.4 [S]** How does record equality behave when record types participate in an inheritance hierarchy, and when does that become a problem?

**Q12.5 [S]** How do you make a type *deeply* immutable when it holds a collection, and which BCL types would you reach for?

**Q12.6 [S]** What is `ImmutableArray<T>` and how does it differ from `T[]` and `ReadOnlyCollection<T>` — including the traps around default instances?

**Q12.7 [S]** What does a `with` expression cost for a large record, and when would that push you toward a different design?

**Q12.8 [L]** When would you deliberately design a type so it does *not* have value equality, even though a record makes that easy?

---

## 13. Generics

**Q13.1 [J–M]** Why are generics preferable to accepting and returning `object`? Your answer should cover more than "you avoid casts."

**Q13.2 [M]** Walk through the common generic constraints — `class`, `struct`, `new()`, base class, interface — and give a situation where each is genuinely needed.

**Q13.3 [S]** Explain covariance and contravariance in generic interfaces. Why can `IEnumerable<Derived>` be used as `IEnumerable<Base>` but `IList<Derived>` can never be an `IList<Base>`?

- **Q13.3.1:** Name one BCL interface that is covariant and one that is contravariant, and explain the design reasoning behind each.

**Q13.4 [S]** What is the difference between `where T : class` and `where T : class?`, and what does the compiler do differently inside the generic body?

**Q13.5 [S]** What are static abstract interface members, and which "generic math" scenario do they unlock?

**Q13.6 [S]** What does the `unmanaged` constraint mean and guarantee, and when would you require it?

**Q13.7 [S]** What is the trade-off when a generic type is instantiated with many different struct type arguments — what does the JIT generate, and what are the memory and startup consequences?

---

## 14. Delegates, Lambdas, Closures & Events

**Q14.1 [J–M]** What is a delegate, and how do `Action`, `Func`, and `Predicate` relate to it?

**Q14.2 [S]** What is a closure, what does the compiler generate for one, and when does capturing fail to allocate?

- **Q14.2.1:** What is the effect of capturing `this` in a lambda?
- **Q14.2.2:** How would you track down a closure-related memory leak in production?

**Q14.3 [S] (Code)** What does this code print, and why does the answer differ between a `for` loop and a `foreach` loop?

```csharp
var actions = new List<Action>();
for (int i = 0; i < 3; i++) actions.Add(() => Console.WriteLine(i));
foreach (var a in actions) a();
```

- **Q14.3.1:** Show the minimal change that prints 0, 1, 2, and explain what the compiler does differently.

**Q14.4 [S]** What does the `event` keyword add over exposing a delegate field as `public`?

**Q14.5 [S] (Scenario)** A long-lived singleton exposes an event; short-lived services subscribe via lambdas in their constructors. After a few days the process is consuming gigabytes, and the event's invocation list has tens of thousands of entries. Walk me through why, how you'd confirm it in a dump, and how you'd fix it.

- **Q14.5.1:** Why can't the service unsubscribe the lambda it subscribed?
- **Q14.5.2:** What is a design that can't leak this way by construction?

**Q14.6 [S] (Scenario)** One subscriber in a multicast event throws. What happens to the remaining subscribers, and how would you isolate handler failures so one bad subscriber can't break the others?

- **Q14.6.1:** Why is this problem worse with `async void` event handlers, and what's the recovery model?

**Q14.7 [S]** On a very hot code path, what are the trade-offs between invoking through a delegate field, an interface method, and a generic struct callback — and when does each win?

---

## 15. LINQ & Iterators

**Q15.1 [M]** What is deferred execution in LINQ, and what are its two most common traps?

- **Q15.1.1:** What happens if a deferred query is enumerated twice against an `IQueryable<T>`?
- **Q15.1.2:** How would you detect accidental multiple enumeration in a code review or with tooling?

**Q15.2 [M]** When do you use `First`, `FirstOrDefault`, `Single`, and `SingleOrDefault`, and what does each communicate to the reader — and to the database?

**Q15.3 [S]** What does `yield return` compile into, and why is it forbidden inside a `try` block that has a `catch`?

- **Q15.3.1:** If enumeration of an iterator stops early, what happens to the `IDisposable` it was using, and when can that bite you?

**Q15.4 [S] (Scenario)** A method that runs on every request builds several LINQ queries over a few-thousand-item collection, and a profile shows the GC consuming a significant share of request time. How do you find the allocation sources, and how do you rewrite the hot path without making the whole codebase unreadable?

- **Q15.4.1:** When is replacing LINQ with loops premature optimization, and how do you draw that line on a team?

**Q15.5 [S]** What is the difference between `IEnumerable<T>` and `IQueryable<T>` from the perspective of the code executing your query?

- **Q15.5.1:** What happens at runtime when a method with no database translation is used inside an `IQueryable<T>` query, and how do you detect these cases before production?

**Q15.6 [S]** How do expression trees differ from compiled delegates, and what does a LINQ provider actually receive and do with the tree?

**Q15.7 [S]** How would you page over a large `IQueryable<T>` safely, and why does the choice of sort key matter?

---

## 16. Nullability

**Q16.1 [M]** What do nullable reference types actually change at runtime, and what does the compiler's null-state analysis give you in practice?

**Q16.2 [S]** What is null-state flow analysis, and where does it lose precision in ways that surprise developers?

**Q16.3 [M–S]** What does the null-forgiving `!` operator do, and when does its use become a smell that hides real design problems?

**Q16.4 [M]** What do the `[NotNullWhen]`, `[MaybeNull]`, and `[MemberNotNull]` attributes let you express that the flow analyzer can't infer on its own?

**Q16.5 [S] (Scenario)** A large dependency your code relies on ships without nullable annotations. What is your strategy for consuming it safely without drowning in warnings?

**Q16.6 [S]** What extra complications arise when nullability annotations meet generic code, and how do `T?`, `where T : class?`, and `[MaybeNull]` interact?

**Q16.7 [L–A] (Scenario)** You're leading the migration of a 150-project solution to nullable reference types. A previous attempt stalled after developers sprinkled `!` everywhere to silence warnings. How do you run this migration so it actually lands and improves correctness?

- **Q16.7.1:** Why enable annotations project-by-project before turning on warnings?
- **Q16.7.2:** How do you stop new `!` usage from creeping in after the migration?
- **Q16.7.3:** How do you measure whether the migration actually reduced null-related bugs rather than just quieting the compiler?

---

## 17. Tuples & Deconstruction

**Q17.1 [J–M]** What is the difference between `System.Tuple` and the modern value tuple, and why did the language switch?

**Q17.2 [M]** What is deconstruction, and which types support it?

**Q17.3 [S]** When would you return a tuple from a method versus defining a dedicated type, and how does your answer change for a public API versus internal code?

- **Q17.3.1:** Why are tuple element names not part of the runtime type, and what problem does that cause across assembly boundaries?

**Q17.4 [S]** What is a discard, and when is discarding a value meaningful rather than just ignoring an out parameter?

---

## 18. Strings, Text & Culture

**Q18.1 [J–M]** Why are strings immutable, and what does that immutability buy the runtime?

**Q18.2 [M]** When does `StringBuilder` actually pay off, and when is it a pessimization over simple concatenation?

**Q18.3 [S]** What is the difference between ordinal and culture-sensitive string comparison, and how would you choose a comparer for a case-insensitive dictionary?

- **Q18.3.1:** Why is `ToLower()` a bad way to get case-insensitive comparison?
- **Q18.3.2:** Why is culture-sensitive comparison dangerous for security decisions like file names or tokens?

**Q18.4 [S]** What does `string.Intern` do, and when — if ever — is interning a reasonable memory optimization?

**Q18.5 [S]** How would you parse a very large string without allocating a substring for every field?

**Q18.6 [M–S]** What are interpolated string handlers, and what allocation problem do they solve compared to a plain `$"..."` in a conditional logging call?

**Q18.7 [S]** What are UTF-8 string literals, and in what kind of application do they earn their place?

---

## 19. Collections

**Q19.1 [M]** For each of `List<T>`, `T[]`, `HashSet<T>`, and `Dictionary<TKey, TValue>`: what is its fundamental strength, and what operation on it is deceptively expensive?

**Q19.2 [S]** What is the real difference between exposing `IReadOnlyList<T>`, `ReadOnlyCollection<T>`, `ImmutableArray<T>`, and `IEnumerable<T>` from a public API — and which one would you return by default?

**Q19.3 [S] (Scenario)** Under load, a service intermittently throws `InvalidOperationException: Collection was modified` even though "nobody writes to that collection." Enumerate the plausible causes and how you'd narrow it down.

**Q19.4 [S]** What actually happens when a collection is modified during enumeration, and what are the safe patterns for removing items while iterating?

**Q19.5 [S]** When would you use `ConcurrentDictionary<TKey, TValue>`, a plain `Dictionary<TKey, TValue>` with locking, and `ImmutableDictionary<TKey, TValue>`? The answer should include a workload for each.

**Q19.6 [S]** When does a check-then-act pattern break even with `ConcurrentDictionary<TKey, TValue>`, why can `GetOrAdd`'s value factory run more than once, and how do you make initialization exactly once when it matters?

**Q19.7 [S]** When would you choose `Queue<T>`, `Stack<T>`, and `Channel<T>` — and which of them gives you backpressure for free?

**Q19.8 [M–S]** What is a collection expression (`[1, 2, 3]`), and what does the compiler do with it for arrays, spans, and lists?

---

## 20. Exceptions & Error Handling

**Q20.1 [J–M]** Walk through what `try`, `catch`, and `finally` each guarantee, including the case where the try block returns early.

**Q20.2 [M]** What is the difference between `throw;` and `throw ex;`, and what does each do to the stack trace?

**Q20.3 [S]** What are exception filters (`catch when`), and why are they preferable to catching, testing, and rethrowing?

- **Q20.3.1:** What can go wrong if the filter expression itself throws or performs logging with side effects?
- **Q20.3.2:** What is the observable difference between filtering and catch-and-rethrow when a debugger or monitoring tool is attached?

**Q20.4 [S]** When would you model a failure as a result type instead of throwing an exception, and where do you draw the boundary between the two in an API?

**Q20.5 [S]** Why are exceptions expensive, where does the cost actually land, and what is the idiomatic alternative in a genuinely hot path?

**Q20.6 [S]** What happens when an exception is thrown from inside a `finally` block, and what does the runtime do with the original exception?

**Q20.7 [S]** What is a first-chance exception, and how is it useful when diagnosing a problem that never surfaces to your catch blocks?

**Q20.8 [L] (Scenario)** Your service logs every caught exception at error level, including expected validation failures. On-call engineers now ignore the alerts because most are noise, and a real incident last week went unnoticed for hours. How do you restructure error handling and alerting so signal survives?

- **Q20.8.1:** How do you preserve the original stack trace when an exception legitimately crosses a layer boundary?
- **Q20.8.2:** What is the risk profile of a blanket `catch (Exception)` in framework-level code, and how do you keep it safe?

---

## 21. Disposal & Resource Management

**Q21.1 [M]** What does `IDisposable` represent, and what does the `using` statement translate into?

**Q21.2 [S]** What is the difference between disposal and finalization, and why can't you rely on finalizers for timely resource release?

**Q21.3 [S]** What is `SafeHandle`, and why is it preferred over writing a finalizer that calls a native close function directly?

**Q21.4 [S] (Scenario)** A method receives an open `DbConnection` as a parameter. Should it dispose it? How do you decide, and how do you document ownership so the next maintainer doesn't get it wrong?

**Q21.5 [S]** When do you need `IAsyncDisposable` instead of `IDisposable`, and what does the corresponding `await using` guarantee?

**Q21.6 [S]** Write or describe the full disposable pattern for a class that owns both a managed disposable and an unmanaged handle. Explain each element, including why `GC.SuppressFinalize` is called from `Dispose`.

**Q21.7 [S] (Scenario)** An iterator method wraps a disposable resource with `using`, but consumers often take only the first few items. What guarantees does the language give you about disposal here, and where do those guarantees fail?

**Q21.8 [S]** What is object resurrection, how can it happen, and why is it almost always a design mistake?

**Q21.9 [L]** What is your team's rule for ownership of disposable resources — who creates, who disposes, how is it documented — and how do you enforce it in review?

---

## 22. Async/Await & Task Programming

**Q22.1 [J–M]** What does `await` actually do when the awaited operation isn't complete yet, and where does execution resume?

**Q22.2 [M]** Does marking a method `async` create a new thread? Explain what actually executes your code.

**Q22.3 [S]** What is a `SynchronizationContext`, and how does it produce the classic sync-over-async deadlock in UI and legacy ASP.NET applications?

- **Q22.3.1:** Does `ConfigureAwait(false)` fix a sync-over-async deadlock, and what does it actually change?
- **Q22.3.2:** In ASP.NET Core there is no `SynchronizationContext`. What symptom do you get instead of a deadlock when code blocks on async work, and how do you confirm it in a dump?

**Q22.4 [S]** Why is `async void` dangerous, and in which two places is it nonetheless the required or acceptable signature?

**Q22.5 [S]** If you `await Task.WhenAll` over several tasks and more than one faults, what exception do you receive, and how do you observe all of them?

**Q22.6 [S]** What is `ValueTask<T>`, when is it the right return type, and what obligations does it impose on callers?

- **Q22.6.1:** What happens if a `ValueTask<T>` is awaited twice, and why is the result sometimes wrong rather than always throwing?

**Q22.7 [S]** How do you propagate cancellation through a call chain correctly, and what does "cooperative cancellation" mean in practice for a long-running method?

**Q22.8 [S]** What is `IAsyncEnumerable<T>`, and how does it differ from pushing items through a `Channel<T>`?

**Q22.9 [S] (Scenario)** You find `Task.Run` inside a library method wrapping a blocking call. Is that a bug, and how does your answer depend on what the library is and who its callers are?

- **Q22.9.1:** How does library-level `Task.Run` contribute to thread-pool starvation that surfaces in *unrelated* parts of the application, and how would you find it?

**Q22.10 [S]** When is a task allowed to complete synchronously, and why does that matter for `ValueTask` and for deadlock analysis?

**Q22.11 [S]** What is an unobserved task exception, and why did this become a bigger deal again with fire-and-forget patterns?

**Q22.12 [S]** How do you implement a timeout that composes correctly with a caller-provided cancellation token, so both the caller's cancellation and your timeout work?

**Q22.13 [M–S]** What is the real difference between wrapping blocking I/O in `Task.Run` and using genuinely asynchronous I/O APIs?

**Q22.14 [L–A] (Scenario)** A legacy service is mostly synchronous and can't be rewritten at once. During a partial migration to async, you start seeing thread-pool starvation under load. How do you stage the migration to keep the service stable — which call sites do you fix first, and what interim patterns do you allow or forbid?

---

## 23. Concurrency & Parallelism

**Q23.1 [J–M]** What is a race condition? Give an example that involves a single line of C# that is not atomic.

**Q23.2 [M]** What does `lock` guarantee, what does it explicitly not guarantee, and what does the language-level `lock` compile into?

- **Q23.2.1:** What do lock-free readers still need to know about memory visibility and reordering in .NET?

**Q23.3 [S]** When would you use `lock`, `Monitor`, `SemaphoreSlim`, and `Interlocked`, and what are the limits of what `Interlocked` can express?

**Q23.4 [S]** What does the `volatile` keyword guarantee about reads and writes, and which classic synchronization problem does it still not solve?

**Q23.5 [S] (Scenario)** Two threads both call `if (!cache.ContainsKey(k)) cache[k] = Compute(k);` against a shared cache, and under load the expensive computation runs twice and both results are stored. What is the general class of bug, how do you fix it here, and why might `ConcurrentDictionary.GetOrAdd` not fully solve it?

- **Q23.5.1:** Why can the `GetOrAdd` value factory execute more than once, and when does that matter?
- **Q23.5.2:** How do you guarantee initialization happens exactly once?

**Q23.6 [S] (Scenario)** A service deadlocks intermittently under load. You have a process dump. Walk me through how you'd confirm it's a lock-ordering deadlock from the dump, and what design rules prevent it.

**Q23.7 [S]** You need to run thousands of operations against an external API with bounded concurrency — at most 50 in flight — and one failure must not cancel the rest. Sketch the implementation.

- **Q23.7.1:** How do you choose the concurrency limit in practice?
- **Q23.7.2:** How do you collect and report the per-operation outcomes?

**Q23.8 [S]** What is backpressure, and how does a bounded `Channel<T>` give you a natural backpressure mechanism where an unbounded collection doesn't?

**Q23.9 [S]** What is the ABA problem, and why does it matter even in a language with a GC?

**Q23.10 [S]** How would you implement per-key serialization — operations for the same key run one at a time, different keys run in parallel — without unbounded memory growth?

**Q23.11 [S] (Scenario)** Throughput slowly degrades over hours and a restart fixes it. Investigation shows a `SemaphoreSlim` whose CurrentCount trends toward zero and never recovers. What happened, how would you have detected it earlier, and how do you make the release unconditional?

**Q23.12 [L]** What is the difference between a type being thread-safe and thread-compatible, and how would you document which one your type is?

**Q23.13 [A]** You're designing a new subsystem where correctness under concurrency is critical. What architectural choices minimize shared mutable state from the start, and when do you still accept locks?

---

## 24. Memory Management & the Garbage Collector

**Q24.1 [M]** What are GC generations, what is the Large Object Heap, and why do those two design decisions exist?

**Q24.2 [S]** What counts as a GC root, and why does understanding roots matter when diagnosing a memory leak?

**Q24.3 [S] (Scenario)** A service's memory climbs steadily over days and never comes back down. How do you determine from a dump whether this is a true leak or just high allocation churn, and once you know, how do you find the root path keeping the objects alive?

**Q24.4 [S]** What is the difference between workstation and server GC, and what workload characteristics should drive the choice?

**Q24.5 [S]** What is `stackalloc`, and when is using it unsafe or misleading?

**Q24.6 [S]** How does `ArrayPool<T>` work, and what is the one rule callers violate most often — with what consequence?

- **Q24.6.1:** When would you clear a pooled array — on rent or on return — and what security issue makes this decision critical?

**Q24.7 [S]** Name the common hidden allocation sources in everyday C# — the ones that don't appear as obvious `new` expressions in the code.

**Q24.8 [S]** What is a `ref return`, when is it valid to return a reference, and why is it dangerous to return a reference to a local?

**Q24.9 [S]** Describe the interaction between finalizers, the finalization queue, and process shutdown. When can a finalizer fail to run at all?

**Q24.10 [S] (Scenario)** A latency-sensitive service shows GC pauses eating into its tail latency. Enumerate your options for reducing pause impact, ordered from least to most invasive.

---

## 25. Performance Engineering & Benchmarking

**Q25.1 [M]** What is the difference between benchmarking and profiling, and at what point in an optimization effort do you need each?

**Q25.2 [S]** Why can a microbenchmark lie to you? Cover JIT warm-up, dead-code elimination, and GC effects.

**Q25.3 [S]** When do you reach for `dotnet-counters`, `dotnet-trace`, and a full memory dump — what question is each one the right tool for?

**Q25.4 [S]** What does an allocation profile tell you that a CPU profile doesn't, and vice versa?

**Q25.5 [S]** How would you find and eliminate hidden allocations in a hot loop without degrading the readability of the code around it?

**Q25.6 [S] (Scenario)** A benchmark shows a 5× speedup, but after shipping, production metrics show no improvement. Walk me through the plausible explanations and how you'd test each one.

**Q25.7 [S]** When is object pooling a net loss rather than a win?

**Q25.8 [L]** How would you build a performance regression gate for CI that catches real regressions without flooding the team with flaky failures?

**Q25.9 [A] (Scenario)** A service benchmarks fast but degrades badly under real load. What do you investigate first, and how does your approach differ from tuning a microbenchmark?

---

## 26. Reflection, Source Generation & AOT

**Q26.1 [M]** What is reflection, and where do its costs actually come from — allocation, invocation overhead, or something else?

**Q26.2 [S]** How does source generation differ from reflection in the mechanism, the performance profile, and the correctness guarantees?

**Q26.3 [S]** What does trimming do, and why does it silently break reflection-based code?

- **Q26.3.1:** How do you tell the trimmer what to keep, and what does `[DynamicallyAccessedMembers]` buy you?

**Q26.4 [S]** What constraints does Native AOT impose on a codebase, beyond what trimming alone requires?

**Q26.5 [S]** What is the difference between trimming, single-file publishing, and Native AOT — which problems overlap and which are distinct?

**Q26.6 [S]** When would you choose `dynamic`, reflection, expression trees, and source generation for the same "call this by name" problem, and what makes you rule each out?

**Q26.7 [A] (Scenario)** Migrating a service to Native AOT would cut cold-start time dramatically, but several dependencies rely on reflection and would break. How would you evaluate the trade-off, and how would you sequence the migration so you can ship incrementally?

---

## 27. Expression Trees & Dynamic

**Q27.1 [M]** What is an expression tree, and name two real systems where expression trees are the core mechanism.

**Q27.2 [S]** How does an expression tree differ from a delegate at the point of creation, and what can a receiver do with a tree that it can't do with a delegate?

**Q27.3 [S]** When does `dynamic` bind — and what is the performance cost of that binding on repeated calls?

**Q27.4 [S]** When is `dynamic` a design smell in application code, and when is it a legitimate tool?

---

## 28. Interop & Unsafe Code

**Q28.1 [M]** What is P/Invoke, what is marshalling, and where do the costs of crossing the managed/unmanaged boundary come from?

**Q28.2 [S]** What is pinning, when does the runtime need to pin, and how do you minimize pinning around native calls?

**Q28.3 [S]** When is `unsafe` code justified in a business application, and how would you isolate and contain it?

**Q28.4 [S] (Scenario)** A team proposes using `unsafe` pointer code to hit a performance target. What would you require before approving it — measurement, containment, tests — and what alternatives must be ruled out first?

**Q28.5 [L]** What policy would you set for unsafe code in a codebase that allows it: review requirements, testing requirements, where it may live?

---

## 29. Date, Time & Time Zones

**Q29.1 [M]** What is the difference between `DateTime`, `DateTimeOffset`, `DateOnly`, and `TimeOnly` — and which one do you reach for for each of: an API timestamp, a calendar date, and a wall-clock time of day?

**Q29.2 [M]** Why should timestamps be stored and transmitted in UTC?

**Q29.3 [S]** What is `DateTimeKind`, and what silently goes wrong when a value with `Kind = Unspecified` flows through code that assumes UTC?

**Q29.4 [S] (Scenario)** A daily job is scheduled to run at "2:00 AM local time" per customer. On the DST fall-back day it runs twice; on the spring-forward day it doesn't run at all. Explain both failures and design a scheduling model that behaves correctly.

- **Q29.4.1:** How do you make the job idempotent so a double-run is harmless?
- **Q29.4.2:** How do you test this without waiting six months for the next DST transition?

**Q29.5 [S]** What is `TimeProvider`, and how does injecting it make a service that reads the current time testable?

**Q29.6 [S]** When is `DateTimeOffset` the wrong choice for representing an event time?

**Q29.7 [S]** What is the difference between a duration and an instant, and which .NET types model each?

**Q29.8 [A]** A distributed system uses wall-clock timestamps to order events across machines. What are the risks, and what ordering mechanisms would you consider instead?

---

## 30. Serialization & Data Contracts

**Q30.1 [M]** What is version tolerance in serialization, and which design decisions in a contract determine whether old and new versions interoperate?

**Q30.2 [S]** How does serialization interact with constructors — when do constructors run, and when can an object exist that no constructor ever validated?

**Q30.3 [S]** What are the risks of deserializing untrusted input, and which serializers are dangerous by default?

- **Q30.3.1:** How would you audit an existing codebase for unsafe deserialization?

**Q30.4 [S] (Scenario)** Two services share a set of domain types directly as their message contracts. A field rename in a shared refactoring silently breaks message compatibility in production. What went wrong, and how should message contracts be structured instead?

- **Q30.4.1:** What is your rule for when a type is a DTO versus a domain type?

**Q30.5 [S]** What happens on the receiving side when a serialized field is removed — or its type changes — and how do you design contracts so evolution is safe by default?

**Q30.6 [S]** How do nullable reference annotations interact with serializers, and where do the tools disagree with the compiler?

---

## 31. Public API Design & Versioning

**Q31.1 [M]** What is the difference between source compatibility and binary compatibility for a library, and give an example of a change that breaks one but not the other.

**Q31.2 [S]** Why is *adding* an optional parameter to an existing method a binary breaking change, and what is the safe way to add that capability?

**Q31.3 [S] (Scenario)** A public method accepts five optional parameters, consumers pass arguments positionally, and a recent insertion of a parameter in the middle silently broke callers. Diagnose the design flaw and propose a redesign that existing callers can migrate to incrementally.

- **Q31.3.1:** What is your deprecation and removal strategy for the old method, and how do you handle consumers who can't migrate for a year?

**Q31.4 [S]** Why is returning `List<T>` (or `T[]`) from a public API usually wrong, and what would you return instead?

**Q31.5 [S]** How do nullable annotations affect your API's compatibility story, and what mistakes do library authors make when annotating existing APIs?

**Q31.6 [S]** What is type forwarding, and when is it needed during assembly restructuring?

**Q31.7 [S]** Why is exposing a public mutable struct an API design hazard?

**Q31.8 [L]** What is on your API review checklist before a type becomes public — and what do you check specifically before shipping a *breaking* change?

**Q31.9 [A]** You own a public API surface with a multi-year lifecycle and many external consumers. How do you govern it — review process, tooling to detect accidental breaks, communication of deprecations?

---

## 32. Language & Runtime Versioning

**Q32.1 [M]** What is the difference between a C# language version and a .NET runtime version, and why can you use a new compiler with an old runtime (and vice versa, within limits)?

**Q32.2 [S]** What does `LangVersion` control, and when would you deliberately pin or advance it in a large solution?

**Q32.3 [S]** Which C# features require runtime support versus being pure compiler features, and why does that distinction matter when multi-targeting?

**Q32.4 [S]** What is the difference between LTS and STS releases, and how should that drive an upgrade policy for services versus libraries?

**Q32.5 [S] (Scenario)** You need to multi-target a library across .NET Framework, .NET 8, and .NET 10. How do you structure the project, and how do you handle APIs that only exist on the newer targets?

**Q32.6 [A] (Scenario)** A 200-project solution must move from .NET 6 to .NET 10, and a dozen dependencies have no compatible version. How do you sequence the upgrade, isolate the blockers, and keep the system shippable throughout?

---

## 33. Domain Modeling

**Q33.1 [M]** What is the difference between a value object and an entity, and how does that difference drive their design in C#?

**Q33.2 [S]** How would you implement a value object in C# so that equality, hash codes, and immutability are all correct? Which language features would you lean on?

- **Q33.2.1:** Where does validation live in a value object, and what happens to callers who try to create an invalid one?

**Q33.3 [S]** How would you model optionality in a domain model without passing nulls around, and what does the calling code look like?

**Q33.4 [S]** How would you model a state machine in C# such that adding a new state forces the compiler to point at every place that must handle it?

**Q33.5 [S]** How would you model a discriminated union in modern C#, and what are the trade-offs of each approach?

**Q33.6 [L]** In a domain model, when do you choose a record, a class, and a struct — and which of your past modeling decisions would you revisit with modern C#?

**Q33.7 [A] (Scenario)** Multiple services in your organization are starting to share domain types via a common library, and changes to that library now require coordinated deploys across teams. How do you break this coupling?

---


## 34. Dependency Injection & Hosting

**Q34.1 [M]** What are the three standard DI lifetimes, and what is the specific risk attached to each one?

**Q34.2 [S] (Scenario)** A singleton service depends on a scoped service. It works in development but in production the scoped service holds stale request data that bleeds across users. What is a captive dependency, and how would you detect it at startup rather than in production?

- **Q34.2.1:** What is the correct pattern when a singleton genuinely needs scoped work — and when is `IServiceScopeFactory` the answer?

**Q34.3 [S]** How does the DI container track and dispose of created services, and what goes wrong when a transient disposable is resolved from the root scope?

**Q34.4 [S] (Scenario)** A hosted service starts doing work before the application is fully ready, and on shutdown it abandons in-flight operations, causing duplicate processing on the next deploy. How do you make startup and shutdown correct?

- **Q34.4.1:** How do you ensure in-flight requests finish during a rolling deployment, and what timeout policy do you set?

**Q34.5 [L]** What is your team's convention for choosing lifetimes, and how do you keep services from drifting toward singleton for convenience?

---

## 35. Configuration & Secrets

**Q35.1 [M]** What is the difference between `IOptions<T>`, `IOptionsSnapshot<T>`, and `IOptionsMonitor<T>`, and which one do you inject in a typical scoped service?

**Q35.2 [S]** Why is injecting `IConfiguration` and reading keys by string throughout a service a design problem, and what do you do instead?

**Q35.3 [S] (Scenario)** A configuration value is updated at runtime, and behavior becomes inconsistent — some requests see the old value, some the new, and one component never picks it up. How do you diagnose this, and how would you design the value flow so reloads are consistent?

**Q35.4 [S]** How do you handle secrets in configuration — where they live, how they reach the process, and how rotation is handled without redeploying?

**Q35.5 [L]** What is your team's configuration convention — binding, validation at startup, naming — and which misconfigurations do you refuse to let reach production?

---

## 36. Observability & Production Debugging

**Q36.1 [M]** What is the difference between logs, metrics, and traces, and what kind of question is each one designed to answer?

**Q36.2 [S]** What is structured logging, and why does it fundamentally change what you can do during an incident compared to formatted strings?

**Q36.3 [S] (Scenario)** An API is slow only under load; CPU is moderate and no exceptions are logged. Walk me through your diagnostic sequence, naming the tools and what each one would tell you.

**Q36.4 [S] (Scenario)** Memory climbs at a constant rate. How do you distinguish a leak from allocation churn within the first hour of investigation?

**Q36.5 [S] (Scenario)** A service intermittently hangs with low CPU. What do you capture, and what are the top three causes you'd check first?

**Q36.6 [S]** What would you alert on for an API service, and why is "oldest message age" a better queue alert than "queue depth"?

**Q36.7 [S] (Scenario)** A distributed trace ends at service B, and service C appears as a separate trace. What is missing, and how does trace context propagation work for async and fire-and-forget work?

**Q36.8 [S] (Scenario)** A new metric label exploded in cardinality and took down the metrics backend. What happened, and what guardrails prevent it?

**Q36.9 [L] (Scenario)** A serious incident occurred and not a single alert fired. Walk me through how you'd design the alerting so this class of failure pages someone next time.

---

## 37. Distributed Systems & Resilience

**Q37.1 [S]** You need to guarantee an operation can be retried safely without duplicate effects. What makes an operation idempotent, where does the idempotency key live, and how long must you keep it?

**Q37.2 [S]** What is the outbox pattern, and what failure does it solve that "save to the database, then publish the event" doesn't?

**Q37.3 [S] (Scenario)** A downstream service has a brief outage. All your instances retry immediately, and the downstream never recovers — your retries are keeping it down. How do you design retry behavior so clients don't amplify the outage?

- **Q37.3.1:** What is exponential backoff with jitter, and why is the jitter part non-optional?
- **Q37.3.2:** How do you bound total retry time so a request doesn't wait forever?
- **Q37.3.3:** How do you avoid retrying failures that will never succeed?

**Q37.4 [S]** What is a circuit breaker, and how do you decide its scope — global, per downstream, or per tenant?

**Q37.5 [S] (Scenario)** A circuit breaker is scoped globally. One tenant's traffic is bad enough to open the breaker, and now every tenant is failing. How do you rescope it, and what is the cost of per-tenant breakers?

**Q37.6 [S]** How do you propagate a client's cancellation through your service and into downstream calls, so an impatient caller doesn't leave work running everywhere?

**Q37.7 [S] (Scenario)** A long-running saga completes three of its five steps and then a step fails. Walk me through your options for getting the system back to consistency.

**Q37.8 [S] (Scenario)** Two requests read the same row, each modifies it, and both write — the second silently overwrites the first. How does optimistic concurrency with a row version fix this, what does the caller do on a conflict, and when would you choose pessimistic locking instead?

---

## 38. Security

**Q38.1 [M]** When is integer overflow a security vulnerability rather than a correctness bug, and what do you do about it at the language level?

**Q38.2 [S]** What is a timing attack, and how do you compare secrets in code so the comparison doesn't leak information?

**Q38.3 [S] (Scenario)** An attacker submits a crafted payload; the service deserializes it and attacker-controlled code runs on the server. Which serializers make this possible by default, and how do you deserialize untrusted input safely?

**Q38.4 [S]** What is the risk of resolving and invoking types by name from user input, and how do real exploits of this look?

**Q38.5 [S] (Scenario)** A compliance audit finds user email addresses in application logs — some in log messages, some inside exception data thrown by third-party libraries. How do you find all the PII sources, redact at the logging layer, and deal with logs that already exist?

**Q38.6 [S]** How do you handle cryptographic secrets in memory so they don't linger in strings and managed heaps longer than necessary?

**Q38.7 [L]** What security checks do you enforce in code review — a short list your team actually applies, not a standards document?

---

## 39. Modernization & Migration

**Q39.1 [S] (Scenario)** A core service on .NET Framework must move to modern .NET. What breaks first, what do you assess before touching code, and how do you sequence the migration so the service ships continuously?

**Q39.2 [L] (Scenario)** Leadership wants the whole codebase moved from sync to async "without a rewrite." How do you approach a staged migration — which seams do you fix first, and which interim patterns do you explicitly forbid?

**Q39.3 [L] (Scenario)** You want to introduce a new analyzer that reports thousands of existing violations. How do you roll it out so it improves code without stalling every team's sprint?

**Q39.4 [L] (Scenario)** A subsystem has a deep inheritance hierarchy that everyone fears touching. How do you modernize it incrementally — composition, records, pattern matching — without a big-bang rewrite?

**Q39.5 [A] (Scenario)** A large legacy codebase needs sustained modernization, but the business can't pause shipping. How do you structure the work — strangler patterns, budgeting, measurement — so modernization compounds instead of stalling?

---

## 40. Engineering & Architecture Governance

**Q40.1 [S]** What does "dependency direction" mean in a layered or hexagonal architecture, and how do you enforce it so the rule survives real project schedules?

**Q40.2 [S]** How would you write an architecture test that fails the build when a forbidden dependency is introduced?

**Q40.3 [L]** When would you share code through a library versus through a service, and what forces the decision one way?

**Q40.4 [L]** How do you balance readability against performance when they conflict, and who gets to make that call on your team?

**Q40.5 [L]** How do you decide which decisions become shared platform guidance and which stay with individual teams?

**Q40.6 [A]** How do you choose between object-oriented, functional, and data-oriented designs for a subsystem — and what would make you mix them?

**Q40.7 [A]** How do you measure maintainability in a way that reflects reality rather than vanity metrics?

---

## 41. Code Reading & Debugging

For each snippet: read it aloud, state what it does, identify what is wrong or risky, and propose the fix.

**Q41.1 [S]** What does this do, and why is it broken?

```csharp
foreach (var x in list)
    if (x < 0) list.Remove(x);
```

**Q41.2 [S]** What is wrong with this pattern, and what should it be? Consider both a plain dictionary and a `ConcurrentDictionary`.

```csharp
if (!dict.ContainsKey(k)) dict[k] = Compute(k);
```

**Q41.3 [M]** What does the author probably intend here, and what is the subtle cost of `throw ex;`?

```csharp
try { F(); } catch (Exception ex) { throw ex; }
```

**Q41.4 [S]** This event handler is `async void`. What happens to the exception, and who (if anyone) can observe it?

```csharp
button.Click += async (s, e) => { await DoWorkAsync(); throw new Exception(); };
```

**Q41.5 [S]** Consumers usually read only the first lines. What is the resource-lifetime problem, and what guarantees does the language actually provide?

```csharp
IEnumerable<string> ReadLines(string path) {
    using var reader = new StreamReader(path);
    while (!reader.EndOfStream) yield return reader.ReadLine();
}
var first = ReadLines("f.txt").First();
```

**Q41.6 [S]** Why is resolving configuration once in the constructor a problem for this service, and what should it depend on instead?

```csharp
public class Svc {
    public Svc(IConfiguration config) { _url = config["Url"]; }
}
```

**Q41.7 [S]** This registration compiles and runs. What is the lifetime bug, and how would you detect it at startup?

```csharp
services.AddSingleton<Cache>();
services.AddScoped<RequestContext>();
services.AddSingleton<Service>(); // Service depends on both
```

**Q41.8 [S]** What are the risks of invoking a method by name on a runtime-resolved type, and how would you make this safe for trimming and hostile input?

```csharp
var t = Type.GetType(name);
var method = t.GetMethod("Run");
method.Invoke(instance, null);
```

**Q41.9 [S]** What is wrong with using the input length as the stackalloc size here, and what failure mode does that invite?

```csharp
Span<byte> buffer = stackalloc byte[input.Length];
```

**Q41.10 [S]** What does this print, and why? Then explain how `new` differs from `override` for maintainability.

```csharp
class A { public virtual void M() => Console.WriteLine("A"); }
class B : A { public new void M() => Console.WriteLine("B"); }
A a = new B();
a.M();
```

**Q41.11 [S]** What will the three actions print, and what is the standard fix?

```csharp
var actions = new List<Action>();
for (int i = 0; i < 3; i++) actions.Add(() => Console.WriteLine(i));
foreach (var a in actions) a();
```

**Q41.12 [S]** The setter validates, and the class also defines `==` and `GetHashCode` using `Name`. What breaks, and what is the design flaw?

```csharp
public string Name
{
    get => _name;
    set => _name = value ?? throw new ArgumentNullException();
}
```

**Q41.13 [S]** Do these two records compare equal? Why or why not, and what does that imply for using this record as a dictionary key?

```csharp
record Order(Guid Id, IReadOnlyList<Line> Lines);
var a = new Order(id, new List<Line> { l1 });
var b = new Order(id, new List<Line> { l1 });
Console.WriteLine(a == b);
```

**Q41.14 [S]** This method is called on every request. What are the costs, and when is this shape justified?

```csharp
public Task<Result> ProcessAsync(Order o)
{
    return Task.Run(() => HeavySyncWork(o));
}
```

**Q41.15 [S]** Trace what happens to the semaphore and the unobserved tasks in this loop. What fails under an exception in `ProcessAsync`?

```csharp
var sem = new SemaphoreSlim(10);
foreach (var item in items)
{
    await sem.WaitAsync();
    _ = ProcessAsync(item);
}
```

**Q41.16 [M–S]** A new `HttpClient` is created per call. What are the two failure modes this causes, and what is the fix?

```csharp
public async Task<string> GetAsync()
{
    using var client = new HttpClient();
    return await client.GetStringAsync(_url);
}
```

---

## 42. Scenario-Based Interviews

Long-form scenarios for a 20–40 minute interview conversation. Each opens with a realistic situation; follow-ups explore diagnosis, trade-offs, and prevention.

**Q42.1 [S] (Scenario)** A `HashSet<Order>` is supposed to deduplicate orders, but records with identical data are being treated as distinct. `Order` is a record with an `IReadOnlyList<OrderLine>` member. Walk me through what you would check, in order.

- **Q42.1.1:** How does record equality treat the list member, and what would make two line collections compare equal?
- **Q42.1.2:** If lines arrive in a different order, should the orders be equal? How does your hashing answer have to match your equality answer?
- **Q42.1.3:** If an `Order` used as a dictionary key is mutated afterward, what breaks and why?
- **Q42.1.4:** How would you redesign the type so this class of bug cannot occur?

**Q42.2 [S] (Scenario)** An ASP.NET Core service hangs under load: CPU is low, no exceptions are logged, and the team suspects a deadlock. Code review found a few `.Result` and `.Wait()` calls. Is that the cause in ASP.NET Core, how would you confirm with a dump, and how do you fix it?

- **Q42.2.1:** What is the difference between a deadlock and thread-pool starvation, and how do they look different in a dump?
- **Q42.2.2:** How do you prevent reintroduction — review discipline, analyzers, or API design?

**Q42.3 [S] (Scenario)** A consumer processes messages by firing an unbounded task per message, each calling a downstream API. Under burst load the downstream returns 429s, then times out, then the consumer OOMs. Diagnose the failure chain and redesign the consumer.

- **Q42.3.1:** How do you bound concurrency, and how do you choose the limit?
- **Q42.3.2:** What should happen when the downstream is fully down versus merely slow?
- **Q42.3.3:** If ordering per entity matters, how do you preserve it while still parallelizing across entities?
- **Q42.3.4:** How do you test this behavior — burst, outage, and slow-downstream cases?

**Q42.4 [S] (Scenario)** A pricing method runs per request, GC time is ~20% of request time, and the method uses LINQ plus a lambda over a few thousand items. Walk me through finding and fixing the allocation sources.

- **Q42.4.1:** You find iterator allocations from deferred LINQ. What are your options?
- **Q42.4.2:** You find closure allocations. What do you change, and what readability cost are you accepting?
- **Q42.4.3:** You reduce allocations substantially but GC time barely drops. Why might that be?
- **Q42.4.4:** How do you keep this from regressing?

**Q42.5 [S] (Scenario)** A zero-copy parser works on `ReadOnlySpan<byte>` and now needs to call an async API mid-parse; the compiler rejects holding the span across the await. Why, and what are your options?

- **Q42.5.1:** How do you choose between `Memory<T>`, buffering the data, and `System.IO.Pipelines`?
- **Q42.5.2:** What is `ReadOnlySequence<T>` and when do you encounter multi-segment data?
- **Q42.5.3:** What failure mode results from advancing the reader incorrectly?

**Q42.6 [S] (Scenario)** A mutable struct lives in a `List<T>`; code calls a mutating method and the list still shows the old value. Explain why, fix it, and then argue for the better design.

- **Q42.6.2:** What is a defensive copy, when does the compiler emit one silently, and what is its performance impact?
- **Q42.6.3:** If this type is genuinely performance-critical, how would you design a high-performance mutable alternative?

**Q42.7 [S] (Scenario)** A singleton publishes an event; transient services subscribe with lambdas in their constructors. After days, memory reaches several GB and the invocation list holds tens of thousands of entries. Walk me through the leak.

- **Q42.7.1:** How would you confirm it in production — what dump analysis shows the root path?
- **Q42.7.2:** Why can't the service unsubscribe the lambda it added, and what subscription pattern avoids that?
- **Q42.7.3:** How would you design an event or pub-sub mechanism that cannot leak this way by construction?

**Q42.8 [S] (Scenario)** A billing job runs daily at "2 AM local" per customer. On the DST fall-back day it ran twice; on spring-forward it didn't run. Fix the scheduling model, make the job safe to run twice, and design the tests.

- **Q42.8.1:** How do you test this without waiting for the next DST transition?
- **Q42.8.2:** What happens when a government changes DST rules after you've deployed?

**Q42.9 [S] (Scenario)** A widely used public method has five optional parameters; consumers pass arguments positionally and broke when a parameter was inserted; there's also no cancellation support. Diagnose the design problem and propose a path forward.

- **Q42.9.1:** Why is adding an optional parameter a binary break? What's the safe evolution pattern?
- **Q42.9.2:** What is your deprecation strategy for consumers who can't migrate for a year?
- **Q42.9.3:** How do you validate the replacement API before shipping it?

**Q42.10 [L] (Scenario)** A 150-project nullable migration stalled last time because developers added `!` everywhere to silence warnings. How do you run it so it lands and actually improves correctness?

- **Q42.10.1:** Why enable annotations before warnings, and why migrate leaf projects first?
- **Q42.10.2:** How do you handle unannotated third-party dependencies?
- **Q42.10.3:** How do you stop new `!` from creeping in, and how do you measure real improvement?

**Q42.11 [S] (Scenario)** A shared in-memory cache has a check-then-act race: two threads both see a missing key and both run the expensive computation. Fix it, and compare the candidate fixes.

- **Q42.11.1:** Why can `ConcurrentDictionary.GetOrAdd`'s factory run twice, and when does that matter?
- **Q42.11.2:** How do you decide between a lock, `Lazy<T>`, immutable snapshots, and per-partition caching?

**Q42.12 [S] (Scenario)** A reflection-heavy library must support Native AOT, and half its reflection paths break under trimming. What breaks, how do you diagnose it, and how do you migrate?

- **Q42.12.1:** How do trim warnings surface, and how do you turn them into CI failures?
- **Q42.12.2:** What is `[DynamicallyAccessedMembers]` and when is it sufficient versus when is source generation the right move?
- **Q42.12.3:** How do you test AOT compatibility, and how do you keep a reflection path for consumers who still need it?

**Q42.13 [L] (Scenario)** A service logs every exception at error level, expected validation failures drown real incidents, and on-call now ignores alerts. How do you restructure error handling and logging so the signal returns?

- **Q42.13.1:** Which failures become result types instead of exceptions, and why?
- **Q42.13.2:** How do exception filters and proper stack-trace preservation fit in?
- **Q42.13.3:** How do you enforce the policy across the team?

**Q42.14 [S] (Scenario)** A singleton depends on a scoped service; it works in dev, but in production the scoped service carries stale request data across requests. Explain the captive dependency and fix it.

- **Q42.14.1:** How would you detect this class of bug at startup?
- **Q42.14.2:** When is `IServiceScopeFactory` the correct pattern, and what does it cost you?

**Q42.15 [S] (Scenario)** A downstream service has a 30-second outage. Every client retries at once; the downstream recovers briefly and is hammered back down. Design retry behavior that doesn't participate in the outage.

- **Q42.15.1:** Why is jitter a required part of exponential backoff?
- **Q42.15.2:** How do you bound total retry time and avoid retrying permanent failures?

**Q42.16 [S] (Scenario)** Distributed traces stop at service B — service C always appears as a separate trace. How does trace context propagation work, and how do you fix it across synchronous calls, async work, and fire-and-forget tasks?

- **Q42.16.1:** How do you test propagation end to end?

**Q42.17 [L] (Scenario)** A compliance audit finds user email addresses in logs — some in application log messages, some in exception data from third-party libraries. How do you identify all PII sources and redact at the logging layer?

- **Q42.17.1:** What do you do about exception messages from libraries you don't control?
- **Q42.17.2:** What do you do about the logs already stored?

**Q42.18 [S] (Scenario)** Under load, a shared cache occasionally returns one tenant's data to another tenant. Keys were tenant-scoped conceptually but the cache key never included the tenant. Fix it and prevent it structurally.

- **Q42.18.1:** What API design makes cross-tenant leakage impossible rather than merely unlikely?
- **Q42.18.2:** How do you test specifically for cross-tenant leakage?

**Q42.19 [S] (Scenario)** Two requests read the same row, modify different fields, and write; one update silently overwrites the other. How does optimistic concurrency with a row version fix this, what does the caller do on conflict, and when would you prefer pessimistic locking?

**Q42.20 [S] (Scenario)** A global circuit breaker opens because of one tenant's bad traffic, and every tenant goes down. Where should breakers be scoped, what does per-tenant scoping cost, and how do you handle a tenant that is always failing?

**Q42.21 [S] (Scenario)** An attacker sends a crafted payload; the service deserializes it and executes attacker-controlled code. Which serializers allow this by default, and how do you fix deserialization of untrusted input?

- **Q42.21.1:** How would you audit the existing codebase for this vulnerability class?

**Q42.22 [S] (Scenario)** Enabling trimming makes the app crash at startup — the serializer can't find a type. Explain what trimming did and how you make serialization work under trimming and AOT.

- **Q42.22.1:** When is source-generated serialization the right answer, and how do you test trim/AOT compatibility in CI?

**Q42.23 [S] (Scenario)** A background hosted service keeps running after the app begins shutting down; in-flight work is abandoned and the next deploy causes duplicate processing. Explain the hosted-service lifecycle and design correct startup/shutdown.

- **Q42.23.1:** How do you drain work on shutdown, what timeout do you set, and how do you test graceful shutdown?

**Q42.24 [S] (Scenario)** A method returns a `ValueTask<int>` backed by a cache. A caller awaits it twice and the second await returns wrong data or throws. Why, and when is a `ValueTask` API appropriate at all?

- **Q42.24.1:** What must callers of a `ValueTask`-returning API do differently?

**Q42.25 [S] (Scenario)** A library wraps a blocking call in `Task.Run`. Under load, thread-pool starvation appears in unrelated parts of the application. How do you find the library as the cause, and when is internal `Task.Run` ever acceptable?

**Q42.26 [S] (Scenario)** A service's throughput degrades over hours; restart fixes it. A `SemaphoreSlim` used to bound concurrency is never released on one error path. How do you make the release unconditional, and how is this different from a memory leak in the dump?

**Q42.27 [S] (Scenario)** A correlation ID set in middleware is missing from logs produced by some background work. How does `AsyncLocal<T>` propagation work, which patterns break it, and how do you fix each?

**Q42.28 [S] (Scenario)** Two types' static constructors each reference the other's static fields; under some conditions initialization deadlocks or throws. Explain the mechanism, the role of `beforefieldinit`, and how you break the cycle.

**Q42.29 [S] (Scenario)** A pooled buffer occasionally causes a response to contain a previous request's data. Root cause is a missing array reset. When should pooled arrays be cleared — on rent or on return — and what makes this a security issue rather than just a correctness bug?

**Q42.30 [S] (Scenario)** A service runs fine in development but OOMs in a container with a 1 GB memory limit, with GC running constantly. What is the LOH's role, how do large buffers fragment the heap, and what are your options?

- **Q42.30.1:** How would you measure and confirm fragmentation versus genuine growth?

**Q42.31 [S] (Scenario)** A feature flag is evaluated on every request through a remote call, and latency spikes under load. How do you cache the evaluation, propagate flag changes, and handle per-user flags?

**Q42.32 [S] (Scenario)** A liveness probe checks the database; the database slows down; the orchestrator kills every pod and the service goes down entirely. What is wrong, what should liveness versus readiness checks each cover, and how do you avoid the cascading failure?

**Q42.33 [L] (Scenario)** An upgrade from .NET 6 to .NET 10 breaks a dozen dependencies, and some have no compatible version. How do you isolate the blockers, handle the unmigratable dependencies, and sequence the upgrade?

**Q42.34 [S] (Scenario)** A benchmark shows a 5× speedup but production shows no improvement. What is missing from the benchmark, and what would you measure instead?

---

*End of question bank.*
