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

### Q1.1 [J–M] — Value Types vs. Reference Types

**What are the fundamental differences between value types and reference types in C#?**

- How do assignment, equality comparisons, and argument passing differ between the two categories?
- When a reference-type variable is copied, what is copied: the object or the reference to the object?
- How can a reference type implement value-based equality, and why does the distinction between storage category and equality semantics matter?

### Q1.2 [M] — Value-Type Storage and Memory Allocation

**Is it correct to say that value types are always allocated on the stack and reference types are always allocated on the heap? Explain why or why not.**

- Where can a value-type value be stored when it is a local variable, a field of a class, an element of an array, or part of a boxed object?
- How does the storage of a struct field inside a class differ from a class field that holds a reference to another object?
- Why should you distinguish language-level semantics from implementation details such as stack placement and JIT optimizations?

### Q1.3 [M] — Boxing and Its Costs

**What is boxing in C#, and what happens when a value type is converted to `object` or to an interface it implements?**

- What happens to the value during boxing and unboxing, and what allocation or copying costs may be involved?
- Which common operations can introduce implicit boxing, such as object-typed APIs, interface conversions, and formatting or logging calls?
- Why can `List<int>` store integers without boxing each element, whereas `ArrayList` typically boxes them?
- Can boxing still occur when using generics? Give an example and explain how you would identify and eliminate unnecessary boxing in a measured hot path.

### Q1.4 [S] — Value Semantics vs. Reference Semantics

**Can a value type exhibit reference-like behavior, or can a reference type provide value-based behavior? Give a concrete example of each.**

- How can copying a struct that contains a reference-type field produce a new struct that still refers to the same underlying object?
- How can a class implement value equality even though it remains a reference type?
- What implications do these distinctions have for mutation, copying, and API design?

### Q1.5 [S] — `ref struct` and Lifetime Safety

**What is a `ref struct` in C#, and how do its restrictions help enforce memory and lifetime safety?**

- Why can't a `ref struct` normally be stored in a class field, boxed, or captured by a lambda?
- How do restrictions vary across C# versions, particularly with C# 13 support for interface implementation, generic use through `allows ref struct`, and ref-struct locals in asynchronous methods?
- Suppose an asynchronous method needs to process data with `Span<T>` before and after an `await`. How would you structure the code so that the span is not used across the suspension point, and what alternatives could preserve the data across that boundary?
- What API-design trade-offs arise when using a `ref struct` in generic code, interfaces, collections, or asynchronous workflows?

### Q1.6 [S] — `Span<T>` vs. `Memory<T>`

**What are the differences between `Span<T>` and `Memory<T>`, and how do those differences affect API design?**

- When would you choose `Span<T>` for synchronous, allocation-conscious processing and `Memory<T>` for data that must survive beyond the current method call?
- Why can `Memory<T>` be stored in objects or carried across asynchronous operations when a `Span<T>` generally cannot?
- Give an example where using a span would be inappropriate even though it could perform the required memory operation. How would `Memory<T>` or another representation solve the problem?

### Q1.7 [M] — Default Values and Nullable Value Types

**What does `default(T)` produce for a struct, a reference type, and `Nullable<T>`?**

- What values do uninitialized fields of these types receive by default, and how does this differ from the definite-assignment rules for local variables?
- How does `Nullable<int>` distinguish between a stored integer value and the absence of a value?
- What are the differences between `default(int?)`, `null`, `HasValue`, and accessing `Value` when no value is present?

### Q1.8 [S] — Generic Runtime Behavior and Performance

**How does the .NET runtime handle generic code differently when its type argument is a value type versus a reference type?**

- Explain generic code sharing for reference types and specialization for value-type instantiations.
- How can these differences affect boxing, JIT compilation, generated code size, startup time, and memory usage?
- Why should you measure the actual workload rather than assume that generics are always faster or always produce a separate implementation?

---

## 2. Variables, Constants & Static Initialization

### Q2.1 [J–M] — `const` vs. `static readonly` vs. `readonly`

**What are the differences between `const`, `static readonly`, and instance `readonly` fields in C#?**

- When and where can each be initialized, and what restrictions apply to the values that can be assigned?
- When would you choose each option in application code or a reusable library?
- How do compile-time constants differ from values that are read from the field at runtime?

### Q2.2 [S] (Scenario) — Public Constants and Binary Compatibility

A library exposes `public const int MaxRetries = 3`. You change the value to `5` and publish a new library version. A consumer replaces the old library DLL with the new one but does not recompile its application.

**What value will the consumer observe, and why?**

- How would the behavior differ if the member were declared as `public static readonly int`?
- Why can changing a public enum member's underlying value create a similar issue for previously compiled consumers?
- What guidelines would you follow when exposing constants from reusable libraries, particularly when values may change between releases?

### Q2.3 [S] — Static Initialization and `beforefieldinit`

**What does the `beforefieldinit` flag mean in .NET, and how does it affect when static initialization can execute?**

- How do the runtime's initialization guarantees differ between types with and without an explicit static constructor?
- Why should code avoid relying on a precise initialization moment when the type's metadata allows the runtime more freedom?
- How would you investigate a bug caused by unexpected static initialization timing?

### Q2.4 [S] (Scenario) — Circular Static Initialization

Two types have static constructors that access static fields on each other. During startup, some fields contain unexpected default values, or initialization hangs.

**How can circular static initialization cause partially initialized state or deadlocks, and how would you investigate and redesign the dependency?**

- What distinguishes reading a field before its intended initialization from a genuine deadlock involving multiple threads or locks?
- When would `Lazy<T>` help break an initialization dependency cycle?
- What trade-offs would you consider, including deferred execution, exception caching, thread safety, and the possibility of introducing another dependency cycle?

### Q2.5 [M] — Definite Assignment

**Why does C# require local variables to be definitely assigned before they are read?**

- What kinds of programming errors does definite-assignment analysis prevent?
- How does the compiler determine whether a variable has been assigned on every reachable control-flow path?
- Why do the rules for local variables differ from those for fields, which receive default values?

### Q2.6 [M] — `var` vs. `dynamic`

**What is the difference between `var` and `dynamic` in C#?**

- When is the type of a `var` variable determined, and can its type change later?
- When is member access on a `dynamic` value resolved, and what happens if that member does not exist at runtime?
- How do the two approaches affect compile-time type checking, overload resolution, and runtime errors?

---

## 3. Operators, Conversions & Overflow

### Q3.1 [J] — Implicit vs. Explicit Conversions

**What is the difference between implicit and explicit conversions in C#?**

- Give examples of each and explain why some conversions require an explicit cast even when the types are related.
- How do possible data loss, overflow, ambiguity, and runtime failure influence whether a conversion should be implicit or explicit?
- How do built-in conversions differ from user-defined conversions?

### Q3.2 [M] (Scenario) — Choosing Between Casts and Pattern Matching

You are processing a collection of objects that can represent several derived types, and most objects are expected to be of one particular type.

**How would you choose between a direct cast, the `as` operator, and `is` with pattern matching?**

- What happens when the object is `null` or is incompatible with the target type?
- Which approaches express a required type versus an optional type check most clearly?
- If this code is on a performance-critical path, how would you compare the alternatives without assuming one is always faster?

### Q3.3 [M] — Integer Overflow and Checked Arithmetic

**What do `checked` and `unchecked` do in C#, and what happens when integer arithmetic overflows?**

- How do checked and unchecked contexts affect integral arithmetic and explicit numeric conversions?
- What is the typical default behavior for runtime integer arithmetic in a release build, and how can project settings affect it?
- Why might compile-time constant expressions have different overflow behavior from runtime calculations?
- When would you explicitly use checked arithmetic in production code?

### Q3.4 [S] — Operator Overloading and Equality Contracts

**When overloading equality operators for a custom type, how should you keep the operators consistent with the type's equality implementation?**

- What roles do `==`, `!=`, `Equals`, `GetHashCode`, and `IEquatable<T>` play?
- What behavior should comparisons have for `null`, instances of different types, and equal instances?
- What problems arise if the operator and `Equals` disagree, or if equal objects return inconsistent hash codes?
- When should you avoid operator overloading and provide a named comparison method instead?

### Q3.5 [S] — User-Defined Conversions

**How do you define implicit and explicit user-defined conversions in C#, and when is either appropriate for a domain type?**

- What risks do implicit conversions introduce into API readability, data loss, and unexpected behavior?
- How can user-defined conversions affect overload resolution or make a method call ambiguous?
- How would you design conversions for a domain type such as a validated identifier or monetary value?

### Q3.6 [M] — String Equality and Comparison

**How do `==` and `string.Equals` behave when comparing strings in C#?**

- How do they handle `null`, and what equality semantics do they use by default?
- When should you use an overload that specifies `StringComparison` instead of the default comparison?
- Why is string equality a separate concern from culture-sensitive sorting and searching?

### Q3.7 [S] — Converting Values to Integers

**How do `Convert.ToInt32`, `int.Parse`, `int.TryParse`, and a direct cast differ when converting values to `int`?**

- How does each approach handle invalid input, `null`, overflow, and values whose runtime type differs from `int`?
- How do parsing text, converting an existing numeric value, and casting an object differ?
- What rounding or truncation behavior should you expect when converting floating-point values?
- Which approach would you choose when processing untrusted input, and why?

### Q3.8 [M] — Null-Coalescing Assignment

**What does the `??=` operator do in C#, and how does it differ from an ordinary assignment?**

- Under what conditions is the left-hand side assigned, and when is the right-hand side evaluated?
- How can this operator simplify lazy initialization?
- What thread-safety concerns remain when multiple threads can initialize or access the same field?

### Q3.9 [S] — Reference Conversions vs. Boxing

**What is the difference between a reference conversion and a boxing conversion, and what happens at runtime in each case?**

- How do the two conversions differ in the representation of the resulting value?
- What can the generated IL reveal about boxing, and what should you avoid assuming about the exact native code?
- Why can boxing affect performance in collections, interface calls, and generic code?

---

## 4. Control Flow & Pattern Matching

### Q4.1 [J] — Switch Statements vs. Switch Expressions

**What are the differences between a `switch` statement and a `switch` expression in C#?**

- When is each form more readable, and how do they differ in control flow and producing a result?
- How do switch expressions handle unmatched inputs at compile time and runtime?
- What makes switch expressions useful for mapping input states to domain results?

### Q4.2 [M] — Switch Fall-Through

**Why does C# restrict implicit fall-through between non-empty `case` sections in a `switch` statement?**

- How would you share logic between multiple cases without duplicating code?
- When should you group case labels, extract a method, or use an explicit transfer such as `goto case`?
- How would you keep the resulting control flow easy to understand and maintain?

### Q4.3 [M–S] — Pattern Matching

**What are property patterns, relational patterns, and list patterns in C#, and when would you use each?**

- Give an example where each pattern simplifies validation or branching compared with nested `if` statements.
- What members or operations must a type support for a list pattern to work?
- How do `and`, `or`, and `not` combine patterns, and why should pattern-matched properties avoid side effects or dependencies on an assumed evaluation order?
- How would you inspect the generated IL if a pattern appeared in a performance-critical path?

### Q4.4 [S] — Switch Exhaustiveness and Future Values

**What does exhaustiveness mean for a C# switch expression, and how does the compiler detect potentially unhandled inputs?**

- What warnings and runtime behavior can occur when a switch expression does not cover every possible input?
- If a new enum member is added, how can you make omissions more likely to be detected during compilation?
- What is the trade-off between handling every known case explicitly and including a catch-all arm?
- How do exhaustiveness considerations differ for enums, nullable values, and class hierarchies?

### Q4.5 [S] — String Switch Optimization

**How might the C# compiler optimize a switch over many constant string values?**

- Why might the generated code use hashing and string comparisons rather than a simple chain of source-level comparisons?
- How would you inspect the generated IL or native code for a specific compiler and runtime version?
- Why should you avoid relying on a particular compiler optimization as a language guarantee?

### Q4.6 [M] — `goto case`

**What does `goto case` do in a C# switch statement, and when is it useful?**

- Give an example where transferring to another case is clearer than duplicating logic.
- When would grouping labels or extracting common logic be a better design?
- What readability risks arise when a switch relies heavily on explicit jumps?

### Q4.7 [S] — Pattern Matching vs. Polymorphism

**An application must perform different operations based on the concrete type of an object. How would you decide between pattern matching and polymorphism through virtual methods or interfaces?**

- How does each approach handle adding a new type versus adding a new operation?
- How do sealed hierarchies, external types, and evolving domain models affect the decision?
- When might pattern matching be a better fit than introducing another inheritance hierarchy?

---

## 5. Methods & Parameters

### Q5.1 [J–M] — Method Signatures and Overloading

**What constitutes a method signature in C#, and how does it affect method overloading?**

- Which declaration details distinguish overloads, and which do not—including return types, parameter names, parameter types, and passing modifiers?
- How do generic type parameters and parameter-passing modes affect the distinction between overloads?
- Why can changing a return type alone not be used to create an overload?

### Q5.2 [M] — `ref`, `out`, and `in`

**What are the differences between `ref`, `out`, and `in` parameters, and when would you use each?**

- What assignment requirements apply to the caller and the method for each modifier?
- How does each affect argument passing and the ability to replace or modify the caller's value?
- Can using `in` with a large readonly struct ever be slower than passing it by value? Explain the role of defensive copies, JIT optimizations, and measurement.

### Q5.3 [S] — By-Reference Values Across `await`

**Why can't a by-reference value be used across an `await` suspension point without restrictions?**

- What lifetime and state-machine concerns explain the restrictions on `ref` locals, `ref` parameters, and `ref struct` values?
- How have the rules changed in C# 13 for ref-struct locals in asynchronous methods?
- If data must be processed both before and after an `await`, how would you structure the code to keep by-reference use within safe synchronous regions?

### Q5.4 [M] — The `params` Modifier

**How does `params` affect method calls, and when can it introduce allocations?**

- How do calls that pass individual arguments differ from calls that pass an existing array or collection?
- How do `params` arrays differ from the additional collection forms supported by C# 13?
- If a method using `params` appears in a hot path, how would you reduce unnecessary allocations without making the API cumbersome?

### Q5.5 [S] — Local Functions vs. Lambda Expressions

**How do local functions and lambda expressions differ in C#, and when would you prefer one over the other?**

- Compare their use with delegates, recursion, variable capture, and expression-tree conversion.
- What does the `static` modifier prevent when applied to a local function or lambda?
- How would you verify an allocation or performance difference rather than assume one construct is always faster?

### Q5.6 [S] — Overload Resolution

**When a method call matches multiple overloads, how does the C# compiler determine which overload to invoke?**

- How do implicit conversions, generic type inference, optional parameters, named arguments, and `params` affect overload resolution?
- How can adding an overload make an existing call ambiguous or cause it to select a different overload after recompilation?
- What source- and binary-compatibility risks arise when evolving a public method signature in a library?

### Q5.7 [M] — Passing a Reference-Type Variable by Value vs. `ref`

**When you pass a reference-type variable normally versus passing it with `ref`, what changes can the called method make?**

- How can the method mutate the referenced object's state in both cases?
- How does `ref` allow the method to replace the caller's variable with a different object?
- When would exposing this ability to replace the caller's reference improve an API, and when would it make the code harder to understand?

### Q5.8 [S] (Scenario) — Refactoring Methods with Too Many Parameters

You maintain a public method with nine parameters, three of which are optional.

**How would you decide whether the method needs redesign, and which alternatives would you consider?**

- When would a parameter object, overloads, or named arguments improve readability?
- How would you avoid creating an oversized parameter object that merely relocates the complexity?
- If hundreds of consumers depend on the current signature, how would you evolve the API without unnecessarily breaking source or binary compatibility?

---

## 6. Classes, Structs & the Object Model

### Q6.1 [J–M] — Choosing Between Structs and Classes

**When would you choose a struct instead of a class in C#?**

- How do value semantics, identity, mutability, copying, and expected usage influence the decision?
- If a small type implements an interface and is used polymorphically, what trade-offs arise around boxing and generic constraints?
- Is there a universal size threshold beyond which a struct becomes less efficient than a class? How would you benchmark the alternatives?

### Q6.2 [S] — Readonly Structs

**What does declaring a type as `readonly struct` guarantee, and what does it not guarantee?**

- How does it constrain mutation of the struct's own instance state?
- Can a readonly struct still reference and mutate a separate mutable object?
- How can readonly structs reduce defensive-copy risks, and when can copying a large struct remain expensive?

### Q6.3 [S] (Scenario) — Defensive Copies of Structs

A profiler suggests that method calls on a struct stored in a `readonly` field introduce unexpected copying overhead.

**What could cause these defensive copies, how would you confirm the cause, and how would you redesign the struct or its callers?**

- How can readonly receivers and non-readonly instance members contribute to defensive copying?
- What changes could remove unnecessary copies without weakening the intended immutability guarantees?
- How would you verify that the change improves the measured hot path?

### Q6.4 [S] — Mutable Structs

**Why are mutable structs difficult to use correctly, and how can copying cause a mutation to be lost?**

- Give an example where a method modifies a struct copy instead of the value stored by the caller.
- How can property or indexer access hide that a copy is being modified?
- When would an immutable struct or a reference type provide a clearer design?

### Q6.5 [S] (Scenario) — Mutating Structs in Collections

Consider the following code, where `MyStruct` is a mutable struct with a method called `Mutate()`:

```csharp
var list = new List<MyStruct>();
list.Add(new MyStruct());

list[0].Mutate();
```

**Does calling `Mutate()` update the struct stored in the list? Explain the behavior and show a correct way to persist the modification.**

- Why is a value returned by the `List<T>` indexer not a writable variable that can be directly modified through the indexer?
- How does copying the element to a local variable, mutating it, and assigning it back work?
- When might redesigning the struct as immutable be preferable?

### Q6.6 [M] — Fields vs. Properties

**What are the differences between exposing a public field and exposing a property in C#?**

- How do properties support validation, encapsulation, and changing implementation details?
- What source- and binary-compatibility issues can arise when replacing a public field with a property?
- How can serialization frameworks or reflection-based consumers affect the decision?
- When, if ever, is deliberately exposing a field appropriate?

### Q6.7 [S] — Class and Struct Memory Layout

**Consider a class and a struct that each contain three `int` fields and two `string` reference fields. How can their memory layouts and storage differ?**

- How does the struct's storage differ when it is a local, a field inside another object, or an array element?
- What additional memory does a class instance require for object metadata and references to its fields?
- How do alignment, runtime implementation details, and JIT optimizations affect actual layout?
- Why should you avoid treating source declarations as a guaranteed physical memory layout?

---

## 7. Inheritance, Interfaces & Polymorphism

### Q7.1 [J–M] — Interfaces vs. Abstract Classes

**When designing an extensible library, how would you decide between an interface and an abstract class?**

- Compare contracts, shared implementation, instance state, multiple interface implementation, testing, and API evolution.
- How do default interface implementations affect the decision?
- When would an abstract base class be a better fit even if an interface could express the required members?

### Q7.2 [S] — Default Interface Members

**What are default interface members in C#, and which interface-evolution problems do they help solve?**

- What happens when an interface gains a default implementation and an existing implementation is used with the updated interface?
- What limitations remain around state, accessibility, and compatibility compared with abstract classes?
- Why should default implementations not be treated as a universal replacement for abstract base classes?

### Q7.3 [S] — Virtual, Abstract, Override, New, and Sealed

**How do `virtual`, `abstract`, `override`, `new`, and `sealed` affect methods in a class hierarchy?**

- What is the difference between overriding a virtual method and hiding a base-class method with `new`?
- What happens when a hidden method is called through a base-class reference versus a derived-class reference?
- How can sealing an override affect consumers that derive from a public class, and what compatibility risks should a library author consider?

### Q7.4 [M] — Overriding vs. Hiding in Practice

**A derived class needs to provide different behavior for a method declared in its base class. How would you decide whether to use `override` or `new`?**

- How does each choice affect runtime dispatch through a base-class reference?
- When might hiding be intentional, and why can it create surprising behavior for callers?
- How would you test a class hierarchy to detect accidental hiding?

### Q7.5 [S] (Scenario) — Fragile Base Class Problem

You maintain a public base class. After adding a method or changing its implementation, a consumer application behaves differently because of the way its derived class interacts with the base class.

**What is the fragile base class problem, and how would you design and evolve the hierarchy to reduce this risk?**

- How can inherited implementation details and virtual-method interactions create unintended behavior?
- What design alternatives might reduce coupling between base and derived classes?
- What compatibility tests would you use before releasing a change to a widely consumed library?

### Q7.6 [S] — Static Interface Members and Generic Math

**What are static abstract and static virtual interface members, and how do they enable generic algorithms to use static behavior through a type parameter?**

- How do these members differ from ordinary static interface methods?
- How does .NET generic math use static abstract interface members to support operations such as addition and comparison across numeric types?
- What constraints must a generic algorithm declare to use these operations safely?

### Q7.7 [S] — Explicit Interface Implementation

**What is explicit interface implementation, and when is it useful?**

- How does it differ from providing a public implementation of an interface member?
- How can it resolve naming conflicts when a class implements multiple interfaces with similarly named members?
- What are the trade-offs for discoverability, testing, and access through the concrete type versus the interface?

### Q7.8 [S] — Virtual and Interface Dispatch

**How do virtual method calls and interface method calls differ conceptually at runtime?**

- How does the runtime resolve each call, and under what circumstances can the JIT optimize dispatch through devirtualization or inlining?
- How can interface calls involving value types introduce boxing, and how can constrained generic calls avoid it?
- How would you benchmark these alternatives before changing an API or introducing more complex callback patterns?

---

## 8. Encapsulation & Access Control

### Q8.1 [J] — C# Access Modifiers

**What are the six common access modifiers for C# members: `public`, `private`, `protected`, `internal`, `protected internal`, and `private protected`?**

- Who can access a member declared with each modifier?
- How do assembly boundaries and inheritance affect access?
- How does the `file` modifier for top-level types differ from these member access modifiers?

### Q8.2 [M] — Internal vs. Private in Library Design

**When designing a library used by multiple teams, how do `private` and `internal` differ in their encapsulation boundaries?**

- When would `internal` be useful for sharing implementation details among classes in the same assembly?
- Why does exposing a member publicly create stronger compatibility expectations than keeping it internal?
- How would you decide whether related components belong in the same assembly or should communicate through a public contract?

### Q8.3 [S] — `protected internal` vs. `private protected`

**What is the precise difference between `protected internal` and `private protected`?**

- How do their access rules combine assembly membership and inheritance?
- What happens when a derived class is located in another assembly?
- How would you choose the narrower access modifier when designing an extensible library?

### Q8.4 [S] (Scenario) — `InternalsVisibleTo` and Assembly Boundaries

A test assembly accesses internal members through `InternalsVisibleTo`. Over time, additional assemblies receive the same access, and production code begins depending on implementation details that were never intended to be public.

**What risks does this create, and how would you control friend-assembly access?**

- How does `InternalsVisibleTo` affect encapsulation, refactoring freedom, and dependency boundaries?
- What additional requirements apply when working with strong-named assemblies?
- How would you prevent test-specific access from becoming an informal production contract?

### Q8.5 [L–A] — Managing the Public API Surface

A library's public API has grown beyond its original design. Other teams now depend on types and members that were intended only for internal use, making routine changes risky.

**How would you reduce the public API surface while preserving compatibility for existing consumers?**

- How would you identify safe candidates for removal, deprecation, or replacement?
- How would you communicate migration paths and enforce API review in future releases?
- What automated tests or tooling would help detect accidental additions to the public API?

---

## 9. Properties, Fields & Initialization

### Q9.1 [M] — Init-Only Properties

**What does an `init` accessor guarantee, and how does it differ from `set`?**

- At which stages of object creation can an init-only property be assigned?
- Why does `init` not make the entire object deeply immutable?
- How would you choose between `init`, `set`, and constructor parameters when defining a public model?

### Q9.2 [S] — Required Members

**What problem do C# `required` members solve, and how do they differ from init-only properties?**

- What does the compiler check when an object is created with required members?
- Why does `required` not itself guarantee non-null values or valid domain state at runtime?
- How do constructors and `SetsRequiredMembersAttribute` affect the compiler's required-member checks?

### Q9.3 [S] — Field-Backed Properties

**What problem does the `field` keyword solve in C# 14 field-backed properties?**

- How can it support validation or transformation logic without requiring an explicitly declared backing field?
- How was the same behavior typically implemented before this feature?
- What language-version and compatibility considerations apply when introducing it into a codebase?

### Q9.4 [S] — Computed Properties

**When should a computed value be exposed as a property rather than a method?**

- How should expected cost, side effects, repeatability, and observable state influence the decision?
- What characteristics might make a property surprising or better represented by a method?
- How would you redesign an expensive or state-changing computed property without making the API harder to understand?

### Q9.5 [M] — Auto-Properties vs. Explicit Backing Fields

**When should you replace an auto-property with a property that uses an explicit backing field?**

- How can explicit accessors enable validation, lazy computation, change notification, or custom assignment behavior?
- Why does changing a property's implementation normally preserve the property-level API if its signature remains unchanged?
- What risks arise for reflection-based code, field-based serializers, or consumers that rely on compiler-generated backing-field details?

### Q9.6 [S] — Null-Conditional Assignment

**How does null-conditional assignment, such as `obj?.Property = GetValue()`, work in C# 14?**

- What happens when `obj` is `null`, and is the right-hand side evaluated?
- How does this differ from ordinary assignment and from the earlier null-conditional access syntax?
- What language-version constraints matter when maintaining code that uses this feature?

---

## 10. Constructors & Object Creation

### Q10.1 [M] — Constructor Execution Order

**What is the initialization order when constructing an instance of a derived class in C#?**

- Explain when derived and base instance field initializers run relative to the base-constructor body and derived-constructor body.
- How do `base(...)` and `this(...)` constructor initializers affect the sequence?
- Why is it important to distinguish declaration-time field initialization from assignments made in a constructor body?

### Q10.2 [S] (Scenario) — Virtual Calls from Constructors

A base-class constructor calls a virtual method. The derived override reads one field initialized at declaration and another assigned in the derived constructor body.

**Which values are available when the override runs, what risks remain, and how would you redesign the classes?**

- Why can derived field initializers already have run even though the derived constructor body has not?
- What can go wrong if the override relies on derived state that has not yet been assigned?
- How could non-virtual initialization methods or factory methods avoid exposing a partially established object invariant?

### Q10.3 [S] — Constructor Failure and Partially Constructed Objects

**What happens when an instance constructor throws an exception?**

- Does the caller receive a usable reference to the object through the failed construction expression?
- Under what circumstances could other code still observe the partially constructed instance, such as when `this` escapes through a callback, event, or static reference?
- What should you know about finalizable objects when a constructor fails?

### Q10.4 [S] (Scenario) — Enforcing Domain Invariants

A domain object can be created with an empty name or a negative quantity, allowing invalid objects to travel deep into the application before the problem is detected.

**How would you redesign the type so that supported creation paths enforce its invariants?**

- When should validation occur in the constructor, and when would a factory method be more appropriate?
- Why is a separate validator insufficient if callers can still construct invalid instances?
- How would you handle input validation errors, domain errors, and object creation failures consistently?

### Q10.5 [S] — Class Primary Constructors vs. Records

**What is a class primary constructor in C# 12 or later, and how does it differ from a positional record?**

- Which properties, fields, deconstruction methods, and equality members are synthesized by a positional record but not automatically generated for an ordinary class primary constructor?
- When does referencing a primary-constructor parameter from instance members require compiler-generated storage?
- How would you inspect generated code and evaluate any associated allocation or object-lifetime implications instead of assuming a closure is always allocated?

### Q10.6 [L] — Constructor Responsibilities in Domain Models

**What responsibilities should a constructor have in a domain model, and where should the boundary between object creation and application workflow lie?**

- Which tasks belong in a constructor, such as validation and establishing invariants?
- Why are I/O, network calls, and publishing external events generally poor constructor responsibilities?
- How would you coordinate domain-event creation and publication so that failed construction or failed persistence does not produce misleading external side effects?

---

## 11. Equality, Hashing & Ordering

### Q11.1 [J–M] — Reference Equality vs. Value Equality

**What is the difference between reference equality and value equality in C#?**

- What does the default `object.Equals` implementation provide for ordinary reference types and for value types?
- How can a class customize equality, and how do records differ from ordinary classes?
- Why should the intended equality semantics be established explicitly when designing domain types?

### Q11.2 [M] — The `Equals` and `GetHashCode` Contract

**What contracts must `Equals` and `GetHashCode` satisfy, and why do hash-based collections depend on them?**

- What equality properties should you test, including reflexivity, symmetry, and transitivity?
- Why must equal objects return equal hash codes, even though unequal objects are allowed to collide?
- How would you test null handling, type compatibility, consistency, and hash-code behavior in a hand-written equality implementation?

### Q11.3 [S] (Scenario) — Mutable Dictionary Keys

A type used as a dictionary key has a mutable property that participates in equality and hashing. After that property changes, lookups fail even though the key was previously added.

**Explain the mechanism, how you would reproduce and diagnose the problem, and how you would prevent it by design.**

- Why can changing equality-relevant state leave an entry in a bucket that no longer matches the key's current hash code?
- How would immutable keys or stable identity-based keys prevent the problem?
- What tests would verify that the chosen key design remains safe?

### Q11.4 [M] — Equality for Collections

**Why does `List<T>` not provide structural value equality by default, and how would you compare collections when value-based comparison is required?**

- When would you use sequence comparison, set comparison, or a custom equality comparer?
- How should the comparison account for ordering, duplicates, and element equality?
- Why is a custom comparer often preferable to changing the equality semantics of the collection type itself?

### Q11.5 [M] — `IEquatable<T>`

**Why does `IEquatable<T>` exist when `object.Equals` already provides an equality method?**

- How can strongly typed equality avoid boxing in common value-type scenarios?
- How does `EqualityComparer<T>.Default` use available equality implementations?
- When would a custom comparer still be preferable to implementing `IEquatable<T>` on the type?

### Q11.6 [S] — Natural Ordering vs. External Comparers

**When should a type implement `IComparable<T>`, and when should ordering be supplied through `IComparer<T>`?**

- How do natural ordering and context-specific ordering differ?
- How can a comparer that treats distinct values as equivalent affect a `SortedSet<T>` or `SortedDictionary<TKey, TValue>`?
- What consistency should exist between ordering and equality, and when might the collection's comparer intentionally use a different definition of equivalence?

### Q11.7 [S] — Equality Across Inheritance

**Why is implementing value equality across an inheritance hierarchy difficult?**

- Use a base-class and derived-class example to explain how symmetry or transitivity can be violated.
- How does a record class address runtime type identity in its generated equality behavior?
- When would you prefer a sealed value type, composition, or an explicit equality design over cross-hierarchy value equality?

### Q11.8 [S] — Hashing Types with Collection Members

**How would you implement `GetHashCode` for a type that contains a collection?**

- How should hashing differ between ordered sequences and unordered collections?
- How must the hash calculation account for duplicates, element equality, and the collection's ordering rules?
- What risks arise when the collection or its elements are mutable after the containing object has been used as a key?

### Q11.9 [S] — Floating-Point Equality

**When is `double ==` appropriate, and why can it be unsuitable for comparing computed floating-point results?**

- How do floating-point representation and accumulated rounding errors affect comparisons?
- When would you use exact equality, and how would you choose an absolute or relative tolerance for approximate comparison?
- How should the comparison handle `NaN`, positive and negative infinity, and values near zero?

### Q11.10 [S] — Stable Hashing Across Processes

**Why should you not rely on `string.GetHashCode()` producing the same value across process restarts, machines, or runtime versions?**

- Why are in-memory hash codes unsuitable as persistent identifiers or cross-service contracts?
- What should you use when a stable hash is required for persisted data, cache keys, or communication between services?
- When is a cryptographic hash necessary, and how would you define a stable input encoding to avoid ambiguity?

---

## 12. Records, Value Equality & Immutability

### Q12.1 [M] — Records and `with` Expressions

**What functionality does a record provide compared with an ordinary class, and what does a `with` expression actually do?**

- Which equality, hashing, string representation, and deconstruction members does a positional record synthesize?
- How does a `with` expression create a shallow copy, and what happens to nested reference-type members?
- When could shallow copying create unexpected aliasing or mutation problems?

### Q12.2 [S] — Record Class vs. Record Struct

**How do record classes and record structs differ in storage category, equality, and copying behavior?**

- What does the compiler synthesize for a record struct that an ordinary struct does not provide, particularly equality operators and strongly typed equality members?
- How does this differ from the default field-based equality supplied by `ValueType.Equals`?
- When would you choose a record class over a record struct, or vice versa?

### Q12.3 [S] (Scenario) — Records Containing Collections

A record contains an `IReadOnlyList<T>` property. Two separately created records contain the same elements in the same order, but compare unequal. A dictionary lookup using a newly created equivalent record also fails.

**Why does this happen, and how would you design the type to support the intended value semantics?**

- Why does an `IReadOnlyList<T>` property not automatically provide structural equality?
- How would you implement sequence-aware equality and matching hash codes?
- What if the collection genuinely needs to be mutable? How would you keep dictionary keys reliable while allowing updates?

### Q12.4 [S] — Record Equality in Inheritance Hierarchies

**How does equality work when record classes participate in an inheritance hierarchy, and when can this behavior complicate domain modeling?**

- Why do a base record and a derived record not become equal merely because their shared properties match?
- How do the runtime record type and synthesized equality contract influence the result?
- When would you prefer a sealed record or composition instead of record inheritance?

### Q12.5 [S] — Deep Immutability

**How would you design a deeply immutable type that contains a collection?**

- Compare `ImmutableArray<T>`, `ImmutableList<T>`, `ImmutableDictionary<TKey, TValue>`, and read-only wrappers in terms of mutation and sharing.
- Why does preventing changes to a collection not automatically make its elements immutable?
- How would you prevent callers from mutating internal state through references to the original collection or its elements?

### Q12.6 [S] — `ImmutableArray<T>` vs. Arrays and Read-Only Wrappers

**How does `ImmutableArray<T>` differ from `T[]` and `ReadOnlyCollection<T>` in mutation guarantees and API design?**

- What are the differences between an uninitialized default `ImmutableArray<T>` and `ImmutableArray<T>.Empty`?
- Why can a read-only wrapper still reflect changes made through another reference to its underlying collection?
- Which representation would you choose for an API that needs predictable immutable collection semantics, and why?

### Q12.7 [S] — Copying Large Records

**What is the cost of using a `with` expression on a large record, and how does that cost differ for record classes and record structs?**

- What is copied by default, and how can nested reference-type members remain shared?
- How can a custom record copy constructor change copy behavior?
- When would immutable data structures, smaller value objects, or a different update model be more appropriate?

### Q12.8 [L] — Records vs. Entity Classes

**When would you deliberately use a regular class rather than a record for a type that primarily contains data?**

- How do entity identity, value equality, mutable state, and domain invariants affect the choice?
- What risks arise from value equality when instances are mutable or used as dictionary keys?
- How can frameworks such as Entity Framework Core influence the design without being the sole deciding factor?

---

## 13. Generics, Constraints & Variance

### Q13.1 [J–M] — Why Use Generics?

**Why are generics preferable to accepting and returning `object`?**

- How do generics improve compile-time type safety, API contracts, reuse, and type inference?
- How can they avoid casts, boxing, and unboxing in common scenarios?
- Why does using a generic API not guarantee that every operation inside it is free of boxing or allocation?

### Q13.2 [M] — Generic Constraints

**What are the common generic constraints in C#, and when would each be useful?**

- Explain `class`, `struct`, `new()`, base-class constraints, and interface constraints with practical examples.
- What does each constraint guarantee to the compiler, and which operations become available inside the generic implementation?
- How do nullable-reference-type constraints such as `class?` and the `unmanaged` constraint extend these choices?
- Why can't `struct` and `new()` simply be combined as independent constraints?

### Q13.3 [S] — Covariance and Contravariance

**What are covariance and contravariance in generic interfaces, and why are they useful?**

- Why can `IEnumerable<Derived>` be converted to `IEnumerable<Base>`, while the corresponding variance conversion from `IList<Derived>` to `IList<Base>` is not allowed?
- How does the ability to consume and produce values influence whether a generic interface can be variant?
- Give an example of a covariant BCL interface, such as `IEnumerable<T>`, and a contravariant one, such as `IComparer<T>`.
- Why do variance conversions generally apply to reference-type arguments rather than value-type arguments?

### Q13.4 [S] — Nullable Generic Constraints

**In a nullable-reference-types-enabled context, what is the difference between `where T : class` and `where T : class?`?**

- Which type arguments does each constraint permit?
- How does the distinction affect the meaning of `T?` and the compiler's nullable warnings inside a generic implementation?
- How can `[MaybeNull]` or related nullability attributes express results that may be null even when `T` is not a nullable reference type?
- How would you design a generic API whose nullability contract remains clear for both reference-type and value-type arguments?

### Q13.5 [S] — Static Abstract Interface Members and Generic Math

**What are static abstract interface members, and how do they enable generic algorithms to use static operations through a type parameter?**

- How do they differ from ordinary static interface methods?
- How does .NET generic math use them to express arithmetic or comparison operations across multiple numeric types?
- What constraints does a generic method need to declare to perform the operations supported by the interface?

### Q13.6 [S] — The `unmanaged` Constraint

**What does the `unmanaged` generic constraint guarantee, and how does it differ from `struct`?**

- What does the constraint imply about the fields of the permitted value type?
- When is it useful for low-level memory operations, interop, or APIs that require unmanaged data?
- Why does it not guarantee a particular memory layout, platform-independent native representation, or marshaling behavior?

### Q13.7 [S] — Generic Specialization and Code Size

**What happens when a generic type or method is instantiated with many different struct types, and how can that affect performance?**

- How does the JIT generally handle value-type instantiations compared with code sharing for reference-type instantiations?
- What are the potential consequences for JIT compilation, startup latency, generated code size, instruction-cache pressure, and memory usage?
- How would you determine whether generic specialization is a real performance issue in an application?

---

## 14. Delegates, Lambdas, Closures & Events

### Q14.1 [J–M] — Delegates, `Action`, `Func`, and `Predicate<T>`

**What is a delegate in C#, and how do `Action`, `Func`, and `Predicate<T>` relate to it?**

- How do their signatures and return types differ?
- When is a built-in delegate suitable, and when would a named custom delegate provide a clearer API contract?
- What does invoking a delegate mean when it has multiple registered targets?

### Q14.2 [S] — Closures and Variable Capture

**What is a closure, and how does the compiler preserve captured variables used by a lambda or local function?**

- What does it mean for a local variable to outlive the method scope in which it was declared?
- How can capturing state introduce allocations or extend an object's lifetime, and why are allocation details implementation-dependent?
- What does a `static` lambda or local function prevent, and when is that restriction useful?

**Discussion points:**

- What happens when a lambda captures `this`, and how can that indirectly retain a large object graph?
- How would you investigate closure-related memory retention in production using a memory dump, GC roots, and delegate references?

### Q14.3 [S] (Code) — Capturing Loop Variables

**What does the following code print, and why? How would its behavior differ if the callbacks captured a `foreach` iteration variable instead?**

```csharp
var actions = new List<Action>();

for (int i = 0; i < 3; i++)
{
    actions.Add(() => Console.WriteLine(i));
}

foreach (var action in actions)
{
    action();
}
```

- What minimal change makes the code print `0`, `1`, and `2` on separate lines?
- How does introducing a per-iteration local change the captured state?
- How does the behavior of `foreach` variable capture differ in modern C# from older language versions?

### Q14.4 [S] — Events vs. Public Delegate Fields

**What does the `event` keyword add over exposing a delegate field as `public`?**

- Which operations can external code perform on an event, and how do those permissions differ from a public delegate field?
- How do event accessors allow custom subscription behavior?
- What design and encapsulation benefits do events provide?

### Q14.5 [S] (Scenario) — Memory Retention Through Event Subscriptions

A long-lived singleton publishes an event. Short-lived services subscribe using lambdas in their constructors. After several days, the process consumes gigabytes of memory and the event's invocation list contains tens of thousands of handlers.

**What is the likely cause, how would you confirm the retention path, and how would you redesign subscription lifetime management?**

- How can a publisher's delegate keep subscribers or captured object graphs alive?
- Why may writing a textually similar lambda in `-=` fail to remove the original subscription, and why is retaining the original delegate instance often safer?
- How could disposable subscription tokens, scoped publishers, or weak-event patterns help, and what trade-offs would each introduce?

### Q14.6 [S] (Scenario) — Exceptions in Multicast Events

A multicast event has several subscribers, and one handler throws an exception.

**What happens to the remaining handlers, and how would you isolate failures so one subscriber cannot prevent others from receiving the notification?**

- Why does an unhandled exception during synchronous multicast delegate invocation stop the normal invocation sequence?
- How would you invoke subscribers individually while handling each failure?
- Why are `async void` event handlers particularly difficult to manage, and how would you design asynchronous notification and error handling when completion must be awaited?

### Q14.7 [S] — Callback Performance

**On a very hot execution path, how would you compare invoking through a delegate, calling an interface method, and using a generic struct callback constrained by an interface?**

- How can allocations, boxing, indirect calls, devirtualization, inlining, and generic specialization affect the cost of each approach?
- What trade-offs arise around code size, maintainability, and JIT optimization?
- How would you benchmark the actual workload and decide whether the complexity of a struct callback is justified?

---


## 15. LINQ & Iterators

### Q15.1 [M] — Deferred vs. Immediate Execution

**What is deferred execution in LINQ, and how does it differ from immediate execution?**

- Why can enumerating a deferred query multiple times repeat work or side effects?
- Why does a deferred query generally reflect the source when it is enumerated rather than represent a snapshot taken when the query was created?
- When should you materialize a query with `ToList()` or `ToArray()`, and when would doing so waste memory?

**Scenario:** The same deferred `IQueryable<T>` query is enumerated twice against a database.

- How many database executions might occur, and why could the two results differ?
- How would you detect accidental multiple enumeration in code review, static analysis, or profiling?

### Q15.2 [M] — Choosing LINQ Cardinality Operators

**When should you use `First`, `FirstOrDefault`, `Single`, and `SingleOrDefault`?**

- How does each behave when there are zero, one, or multiple matching elements?
- What assumptions about the data does each operator communicate?
- How might a database provider translate these operations, and why should you not assume identical SQL across providers?
- Why must you specify ordering when the application requires a deterministic first result?

### Q15.3 [S] — Iterator State Machines and `yield return`

**What does the C# compiler generate for an iterator method that uses `yield return`, and how does the generated state machine support deferred execution?**

- Why is `yield return` prohibited inside a `try` block with a corresponding `catch` block, but permitted inside certain `try`/`finally` structures?
- How does the iterator preserve its execution state between calls to `MoveNext()`?
- How does iterator disposal execute pending `finally` blocks?

**Scenario:** An iterator acquires an `IDisposable` resource and yields multiple elements, but the consumer stops early.

- What happens when a `foreach` loop exits early?
- What responsibility does a consumer have when it manually obtains an enumerator?
- How could failing to dispose an enumerator leak a file handle, database reader, or other resource?

### Q15.4 [S] (Scenario) — Optimizing LINQ Allocations

A method executes on every request and builds several LINQ queries over collections containing a few thousand items. Profiling shows that allocation and garbage-collection overhead significantly affect request latency.

**How would you identify the actual allocation sources and optimize the hot path without making the code unnecessarily difficult to maintain?**

- How would you distinguish iterator or delegate overhead from allocations caused by intermediate collections and repeated materialization?
- Which profiling tools and benchmarks would you use?
- When is replacing LINQ with explicit loops premature optimization, and what measurable improvement would justify the additional complexity?

### Q15.5 [S] — `IEnumerable<T>` vs. `IQueryable<T>`

**How do `IEnumerable<T>` and `IQueryable<T>` differ in how LINQ queries are represented and executed?**

- What roles do delegates, expression trees, and query providers play?
- How can changing the query's static type or calling `AsEnumerable()` change which subsequent operations run locally?
- What happens when an operation that cannot be translated into SQL appears inside an `IQueryable<T>` query?
- How does Entity Framework Core handle non-translatable expressions in the top-level projection versus other query parts, and how would you detect translation problems before production?

### Q15.6 [S] — Expression Trees and LINQ Providers

**What is the difference between an expression tree such as `Expression<Func<T, bool>>` and a compiled delegate such as `Func<T, bool>`?**

- What information can a provider inspect in an expression tree that it cannot recover from an ordinary compiled delegate?
- How does a LINQ provider translate a supported expression into its target query language?
- Why can a syntactically valid C# expression still be unsupported by a particular provider?
- How would you distinguish a provider-translation problem from an ordinary LINQ-to-Objects problem?

### Q15.7 [S] — Reliable Pagination

**How would you implement reliable pagination over a large `IQueryable<T>`?**

- Why does pagination require deterministic ordering with a unique tie-breaker?
- Compare offset pagination using `Skip()` and `Take()` with keyset (seek-based) pagination.
- How do concurrent inserts, deletes, and updates affect the consistency of paginated results?
- How would composite keys and database indexes support an efficient pagination strategy?

---

## 16. Nullability

### Q16.1 [M] — Nullable Reference Types

**What do nullable reference types change in C#, and what do they not enforce at runtime?**

- How do `string` and `string?` differ in an enabled nullable context?
- What does compiler null-state analysis provide, and what happens when a runtime value violates its nullable annotation?
- How do nullable annotations influence API contracts and the metadata consumed by other compilers and tooling?

### Q16.2 [S] — Nullable Flow Analysis

**How does nullable flow analysis determine whether an expression is considered not-null or maybe-null at a particular point in the code?**

- Where can the analysis be limited, such as with mutable fields, repeated property access, calls into unannotated APIs, or relationships the compiler cannot infer?
- How can concurrency or external mutation make a value become null after a check?
- How would you make the code and its API contracts easier to analyze without suppressing legitimate warnings?

### Q16.3 [M–S] — The Null-Forgiving Operator

**What does the null-forgiving operator (`!`) do, and why does it not provide a runtime null check?**

- When is it justified because the compiler cannot infer a genuine invariant?
- When does it hide a missing null check, an incorrect API contract, or an underlying design problem?
- How would you review and reduce unnecessary null-forgiving operators in a large codebase?

### Q16.4 [M] — Nullability Contract Attributes

**How do `[NotNullWhen]`, `[MaybeNull]`, and `[MemberNotNull]` express nullability contracts that the compiler might not infer?**

- What does each attribute communicate to callers or nullable flow analysis?
- Give a practical use case for each, such as a conditional `TryGet` method or a method that initializes a member.
- How would you verify that an attribute accurately describes runtime behavior rather than merely silencing warnings?

### Q16.5 [S] (Scenario) — Unannotated Dependencies

A large third-party library does not provide nullable annotations. Some of its APIs return null even though their signatures do not communicate that possibility.

**How would you consume this library safely without spreading nullable warnings, excessive `!` operators, or repetitive defensive checks throughout your application?**

- How would you establish a clear validation boundary around the dependency?
- When would you introduce an adapter or wrapper with accurate nullable annotations?
- How would you handle library upgrades and changes in the dependency's actual nullability behavior?

### Q16.6 [S] — Nullability in Generic APIs

**How do nullable reference types interact with generic type parameters?**

- How do `T?`, `where T : class`, and `where T : class?` differ?
- How does the meaning of `T?` depend on the constraints and nullable context?
- How can `[MaybeNull]` express a result that may be null even when the generic type argument is normally non-nullable?
- How would you design a generic API that supports reference and value types while keeping its nullability contract clear?

### Q16.7 [L–A] (Scenario) — Migrating a Large Solution to Nullable Reference Types

You are leading the migration of a 150-project solution. A previous attempt stalled because developers added `!` throughout the codebase to silence warnings.

**How would you plan, execute, and govern the migration so it improves correctness without overwhelming delivery teams?**

- Why might you enable nullable annotations separately from nullable warnings, then progressively enable analysis?
- How would you handle project dependencies, public API contracts, CI enforcement, team ownership, and legacy code?
- How would you prevent unnecessary `!` operators and warning suppressions from creeping back into the codebase?
- How would you measure whether the migration reduced null-related defects rather than merely reducing compiler warnings?

---

## 17. Tuples & Deconstruction

### Q17.1 [J–M] — Reference Tuples vs. Value Tuples

**What is the difference between `System.Tuple<T1, ...>` and modern value tuple syntax such as `(T1, T2)`?**

- How do their runtime representations, value versus reference semantics, mutability, and element access differ?
- How do allocation behavior and deconstruction support differ?
- Why did C# introduce value tuples, and when might `System.Tuple` still be appropriate?

### Q17.2 [M] — Deconstruction

**What is deconstruction in C#, and how is it implemented?**

- How does deconstruction differ from ordinary tuple element access?
- Which types support deconstruction directly, and how can a class or struct provide a `Deconstruct` method?
- When can extension-based deconstruction be useful for types you do not own?
- How do discards help when only some of the deconstructed values are needed?

### Q17.3 [S] — Tuples vs. Dedicated Result Types

**When would you return a tuple from a method instead of defining a dedicated class, struct, or record?**

- How does the choice differ for short-lived internal operations and public APIs?
- When does a result have enough domain meaning, validation requirements, or expected evolution to justify a dedicated type?
- Why are tuple element names not part of the underlying runtime type identity?
- What source-compatibility and binary-compatibility considerations arise when tuple element names change across assembly boundaries?

### Q17.4 [S] — Discards

**What is a discard in C#, and when does it improve clarity?**

- How can discards be used in tuple deconstruction, `out` arguments, pattern matching, and discard assignments?
- Why does discarding a return value not prevent the invoked method from executing?
- When might a discard hide a meaningful status result, error condition, or unnecessary computation?
- How should you distinguish a discard from an ordinary variable named `_` in contexts where that distinction matters?

---

## 18. Strings, Text & Culture

### Q18.1 [J–M] — String Immutability

**Why are strings immutable in .NET?**

- What benefits does immutability provide for safe sharing, thread safety, reliable hash-based collections, and runtime optimizations?
- What performance costs arise when an application repeatedly modifies strings?
- How does string immutability influence the design of text-processing code, and what techniques help manage those costs?

### Q18.2 [M] — String Concatenation vs. `StringBuilder`

**When should you use `StringBuilder` instead of string concatenation or interpolation?**

- Why can concatenation be efficient for a small, fixed number of strings but expensive when repeatedly performed inside a loop?
- How do intermediate string allocations and compiler optimizations affect the performance of each approach?
- When can `StringBuilder` be slower or unnecessarily complicate the code?
- How would you benchmark the alternatives and decide whether a change is justified?

### Q18.3 [S] — String Comparison and Culture

**How do ordinal and culture-sensitive string comparisons differ, and how do you choose the correct comparison strategy for a given scenario?**

- When would you use ordinal comparison, culture-sensitive comparison, or a case-insensitive comparer?
- How would you choose a comparer for user-facing text, protocol identifiers, and a case-insensitive dictionary?
- Why should the comparison strategy reflect the meaning of the data rather than simply optimize for speed?
- Why is converting strings with `ToLower()` or `ToUpper()` before comparing them generally inferior to using an appropriate case-insensitive comparison API?
- How can case conversion introduce unnecessary allocations or culture-dependent behavior, and why must equality and hashing use consistent semantics for dictionary keys?

**Scenario:** You are implementing authentication-token validation and file-path authorization.

- How would you choose comparison rules for machine-defined tokens and file paths?
- Why can culture-sensitive comparison create security or correctness problems for tokens, identifiers, and allowlists?
- Why must file-path authorization account for path normalization, traversal, symlinks where relevant, and the underlying filesystem's name-resolution rules?

### Q18.4 [S] — String Interning

**What does `string.Intern` do, and how does string interning affect reference identity and memory usage?**

- How does interning allow equal strings to share a canonical instance, and how is this different from ordinary string value equality?
- Under what circumstances can interning reduce memory consumption?
- Why can manually interning high-cardinality or user-generated strings increase long-term memory retention?
- How would you determine whether interning is beneficial for a real application?

### Q18.5 [S] (Scenario) — Allocation-Efficient String Parsing

A service parses millions of delimited records, and its implementation creates a new substring for every field. Profiling shows significant allocation pressure.

**How would you redesign the parser to reduce allocations?**

- How would you use `ReadOnlySpan<char>`, range slicing, `IndexOf`, and span-compatible parsing APIs?
- When can a span refer directly to the original string, and when must you allocate a new string?
- What lifetime restrictions apply to spans, and how would the design change if parsed fields had to be retained in objects or returned to callers?
- How would you measure whether the revised parser improves throughput and memory usage?

### Q18.6 [M–S] (Scenario) — Interpolated String Handlers

A logging call runs frequently even though debug logging is disabled in production:

```csharp
LogDebug($"Result: {ComputeExpensiveValue()}");
```

**How can interpolated string handlers, introduced in C# 10, help avoid unnecessary string construction and evaluation of interpolation expressions?**

- Why does `ComputeExpensiveValue()` execute when `LogDebug` accepts an ordinary `string`, even if the method subsequently discards the message?
- What must the logging API support to let the compiler evaluate whether formatting is needed before evaluating interpolation expressions?
- How do handler-aware logging APIs compare with source-generated logging approaches?
- What should you consider if interpolation expressions have side effects or if structured logging is required?

### Q18.7 [S] — UTF-8 String Literals

**What are UTF-8 string literals in C# (`"text"u8`), and when are they useful for performance-sensitive applications?**

- How do they differ from ordinary UTF-16 `string` literals in encoding and resulting type?
- How can UTF-8 literals work with `ReadOnlySpan<byte>` to process fixed protocol tokens without repeatedly encoding strings at runtime?
- How do their allocation characteristics and limitations affect their use with APIs that expect a `string` or mutable `byte[]`?
- When would converting the bytes back into a regular string negate the benefit?

---

## 19. Collections

### Q19.1 [M] — Choosing Collection Types

**What is the main strength of `List<T>`, `T[]`, `HashSet<T>`, and `Dictionary<TKey, TValue>`, and which operations can become unexpectedly expensive?**

- Compare indexed access, resizing, insertion and removal, membership testing, and key lookup.
- What are the typical time complexities, and what worst-case or allocation costs should you consider?
- How do ordering, uniqueness, and key equality requirements affect your choice?

### Q19.2 [S] — Collection Types in Public APIs

**How do `IReadOnlyList<T>`, `ReadOnlyCollection<T>`, `ImmutableArray<T>`, and `IEnumerable<T>` differ as public API return types?**

- Which type communicates indexed access, a read-only view, immutable collection structure, or deferred enumeration?
- Why does `IReadOnlyList<T>` not guarantee that the underlying collection cannot change?
- How do ownership, defensive copying, repeated enumeration, and compatibility influence the choice?
- What would you return by default, and when would that default be inappropriate?

### Q19.3 [S] (Scenario) — Unexpected Collection Modification

A service intermittently throws `InvalidOperationException: Collection was modified` during enumeration, even though developers believe the collection is not being written to.

**How would you investigate the real source of the mutation?**

- How might aliases, callbacks, event handlers, re-entrant code, or another thread modify the collection indirectly?
- How would you determine whether the collection is being mutated on the same thread or concurrently?
- What synchronization, snapshotting, or ownership changes would address the underlying problem?

### Q19.4 [S] — Safe Mutation During Enumeration

**What happens when a collection is modified during enumeration, and what are safe ways to remove or update elements while iterating?**

- Why do many collection enumerators detect modification and throw, while behavior differs across collection types?
- When would you iterate backward, remove items after filtering, build a new collection, or use a concurrent collection?
- Why is replacing the collection with a concurrent collection not automatically sufficient for every consistency requirement?

### Q19.5 [S] — Thread-Safe Collection Choices

**When would you choose `ConcurrentDictionary<TKey, TValue>`, a `Dictionary<TKey, TValue>` protected by a lock, or `ImmutableDictionary<TKey, TValue>`?**

- Give a workload suited to each design.
- How do contention, read/write ratios, update patterns, and snapshot requirements influence the decision?
- How does immutability affect safe sharing and the cost of producing updated dictionaries?

### Q19.6 [S] — Atomic Dictionary Operations and Exactly-Once Initialization

**Why can a check-then-act pattern fail even when using `ConcurrentDictionary<TKey, TValue>`?**

- Why can the `GetOrAdd` value factory execute more than once even though only one value is stored?
- How would you prevent duplicate expensive initialization when that matters?
- When would storing `Lazy<T>` values be appropriate, and how would exception caching and retry behavior affect the design?

### Q19.7 [S] — Queue, Stack, and Channel

**When would you choose `Queue<T>`, `Stack<T>`, or `Channel<T>`?**

- How do their access patterns and concurrency characteristics differ?
- How does a bounded channel provide backpressure when configured to wait for capacity?
- Why does an unbounded queue or channel risk uncontrolled memory growth under sustained producer-consumer imbalance?

### Q19.8 [M–S] — Collection Expressions

**What are collection expressions such as `[1, 2, 3]`, introduced in C# 12, and how does the target type determine their meaning?**

- How can collection expressions initialize arrays, spans, lists, and types supported by collection builders?
- How does the spread element (`..`) incorporate values from another collection?
- What allocation and performance assumptions should you avoid making solely from the compact syntax?

---

## 20. Exceptions & Error Handling

### Q20.1 [J–M] — `try`, `catch`, and `finally`

**What do `try`, `catch`, and `finally` guarantee in C#, including when control leaves a `try` block early?**

- What happens when a method returns or throws from inside a `try` block?
- Under what circumstances might cleanup in `finally` not run, such as abrupt process termination?
- Why is `finally` useful for cleanup but not a substitute for deterministic resource ownership through `using`?

### Q20.2 [M] — `throw;` vs. `throw ex;`

**What is the difference between `throw;` and `throw ex;` inside a catch block?**

- How does each affect the exception's stack trace?
- How would you rethrow an exception while preserving its original diagnostic information?
- When would `ExceptionDispatchInfo` be appropriate for capturing and rethrowing an exception later?

### Q20.3 [S] — Exception Filters

**What are exception filters (`catch when`), and when are they preferable to catching an exception, testing a condition, and rethrowing it?**

- Why are filters evaluated during exception-handler search, before stack unwinding?
- What happens if a filter expression itself throws, and why should filters avoid side effects?
- How can filters help inspect local state or select a handler without altering the normal exception search?
- What debugging or monitoring differences can result from filtering versus catch-and-rethrow?

### Q20.4 [S] — Exceptions vs. Result Types

**When would you model a failure using a result type rather than throwing an exception?**

- How do expected business outcomes differ from unexpected failures?
- How does the choice affect API clarity, callers, observability, and control flow?
- Where would you draw the boundary between result-based errors and exceptions in a layered application?

### Q20.5 [S] — Exception Costs and Hot Paths

**What are the performance costs of exceptions in .NET, and why should they generally not be used for routine control flow?**

- How does the cost of a `try` block with no exception differ from the cost of throwing and handling an exception?
- Why can frequent exceptions increase CPU cost and allocation pressure?
- What alternatives would you use for expected, frequently occurring conditions on a hot path?

### Q20.6 [S] — Exceptions Thrown During Cleanup

**What happens when an exception is thrown from a `finally` block while another exception is already propagating?**

- Which exception reaches the caller, and what diagnostic information can be lost?
- How would you design cleanup so that it does not unnecessarily hide the original failure?
- How should cleanup failures be reported when both the primary operation and resource disposal fail?

### Q20.7 [S] — First-Chance Exceptions

**What is a first-chance exception, and how can it help diagnose a problem that never reaches your catch blocks?**

- When is the first-chance notification raised relative to exception handling?
- Why can a high volume of caught exceptions still affect performance?
- How would you use first-chance diagnostics without introducing excessive overhead or noisy telemetry?

### Q20.8 [L] (Scenario) — Production Error Handling and Alert Fatigue

Your service logs every caught exception at error level, including expected validation failures. Alerts have become noisy, and a genuine incident recently went unnoticed.

**How would you redesign error handling, logging, and alerting so meaningful failures remain visible?**

- How would you distinguish expected business outcomes, recoverable failures, and unexpected defects?
- Where should exceptions be logged, and how would you avoid duplicate logging at every layer?
- How would you preserve the original stack trace when an exception legitimately crosses a layer boundary?
- What risks does a blanket `catch (Exception)` introduce, and when is a top-level catch still appropriate?

---

## 21. Disposal & Resource Management

### Q21.1 [M] — `IDisposable` and `using`

**What does `IDisposable` represent, and what does the `using` statement guarantee?**

- How does a `using` statement or declaration ensure disposal when control leaves its scope?
- How does the generated cleanup behave when an exception is thrown?
- What is the difference between deterministic disposal and garbage collection?

### Q21.2 [S] — Disposal vs. Finalization

**What is the difference between disposing an object and finalizing it?**

- Why is disposal deterministic while finalization depends on the garbage collector and finalization process?
- Why should finalizers not be used as the primary mechanism for timely release of file handles, database resources, or other external resources?
- What responsibilities remain when disposal and finalization both exist?

### Q21.3 [S] — `SafeHandle`

**What is `SafeHandle`, and why is it generally preferred to implementing a finalizer that directly releases a native handle?**

- How does `SafeHandle` help protect against resource leaks and handle-lifetime problems?
- What role does it play when managed code calls native APIs?
- When should an application wrap a native resource in `SafeHandle` instead of implementing custom finalization logic?

### Q21.4 [S] (Scenario) — Resource Ownership

A method receives an already-open `DbConnection` as a parameter.

**Should the method dispose the connection, and how would you establish the ownership contract?**

- How do you distinguish borrowing a resource from taking ownership of it?
- How should ownership transfer be documented and tested?
- How would your design change if the method created the connection itself or returned a resource to the caller?

### Q21.5 [S] — Asynchronous Disposal

**When should a type implement `IAsyncDisposable` rather than only `IDisposable`?**

- Why might releasing a resource require asynchronous work?
- What does `await using` guarantee about invoking asynchronous disposal when control leaves the scope?
- How would you decide whether to implement both disposal interfaces, and how should one delegate to the other?

### Q21.6 [S] — Designing a Disposable Type

**How would you implement resource cleanup for a class that owns managed disposable objects and unmanaged resources?**

- When is the full disposable pattern required, particularly for a base class intended for inheritance?
- Why is `SafeHandle` preferable to directly implementing a finalizer for many unmanaged handles?
- What roles do `Dispose(bool)`, `GC.SuppressFinalize`, and an optional finalizer play?
- How would you make disposal safe against repeated calls and partially initialized state?

### Q21.7 [S] (Scenario) — Disposal in Iterator Methods

An iterator method wraps a disposable resource in `using`, but consumers frequently take only the first few items.

**What happens to the resource when enumeration stops early, and where can cleanup fail to occur?**

- How does `foreach` dispose its enumerator when the loop exits early?
- What happens if a caller manually obtains an enumerator and fails to dispose it?
- How can the iterator's `using` scope and `finally` logic ensure that resource cleanup occurs when the enumerator is disposed?

### Q21.8 [S] — Object Resurrection

**What is object resurrection, how can it happen during finalization, and why is it usually a design mistake?**

- How can a finalizer make an object reachable again?
- What unusual lifetime and cleanup problems can this create?
- Why should ordinary resource ownership not depend on resurrection behavior?

### Q21.9 [L] — Resource Ownership Policy

**What rules would you establish for ownership of disposable resources across a team or codebase?**

- How would you document who creates, owns, transfers, and disposes a resource?
- What review or static-analysis practices could catch incorrect ownership?
- How would you handle ownership in asynchronous workflows, iterators, dependency injection, and APIs that return disposable objects?

---

## 22. Async/Await & Task Programming

### Q22.1 [J–M] — What `await` Actually Does

**What happens when an awaited operation is incomplete, and where does execution resume?**

- How does the async state machine preserve the method's state across suspension?
- What happens when the awaited operation has already completed?
- How does the captured synchronization context or task scheduler influence continuation scheduling?

### Q22.2 [M] — Async Methods and Threads

**Does marking a method `async` create a new thread? Explain what actually executes its code.**

- On which thread does an async method begin executing?
- What is the difference between awaiting asynchronous I/O and offloading CPU-bound work?
- Why can an async method complete synchronously without suspending?

### Q22.3 [S] — `SynchronizationContext` and Sync-over-Async Deadlocks

**What is a `SynchronizationContext`, and how can blocking on asynchronous work cause a deadlock in UI or classic ASP.NET applications?**

- How can `.Result`, `.Wait()`, or similar blocking calls prevent a captured continuation from running?
- Does `ConfigureAwait(false)` universally fix sync-over-async deadlocks, and what does it actually change?
- How does this differ in ASP.NET Core, where the classic request `SynchronizationContext` is generally absent?
- How would you identify thread-pool starvation from a dump when blocking creates latency without the classic context deadlock?

### Q22.4 [S] — `async void`

**Why is `async void` dangerous, and when is it appropriate or required?**

- Why can callers not await an `async void` method or catch its later asynchronous exceptions through a returned task?
- Why are event handlers a common legitimate use case?
- What other callback contracts may require a `void` signature, and how would you handle error reporting and lifetime management in those cases?

### Q22.5 [S] — Exceptions from `Task.WhenAll`

**What happens when you await `Task.WhenAll` and multiple tasks fault?**

- What exception does the `await` expression propagate?
- How can you inspect all faulted task exceptions through the completed `WhenAll` task?
- How do cancellation and mixed success/failure outcomes affect the result?
- How would you design aggregate error reporting without losing per-operation context?

### Q22.6 [S] — `ValueTask<T>`

**What is `ValueTask<T>`, when is it useful, and what additional obligations does it impose on callers?**

- How can it reduce allocations when an operation often completes synchronously?
- Why can it be more complex or slower than `Task<T>` in other cases?
- Why should a `ValueTask<T>` generally be consumed once unless its implementation explicitly supports reuse?
- What risks arise when a value task is backed by a reusable `IValueTaskSource<T>`?

### Q22.7 [S] — Cancellation Propagation

**How should cancellation be propagated through a chain of asynchronous operations?**

- What does cooperative cancellation mean, and how should a long-running operation respond to a `CancellationToken`?
- Why should a method generally pass the caller's token to supported downstream operations?
- How do you distinguish caller-requested cancellation from an internal timeout or another failure?
- What cleanup is required when cancellation occurs after resources have been acquired?

### Q22.8 [S] — `IAsyncEnumerable<T>` vs. `Channel<T>`

**How does `IAsyncEnumerable<T>` differ from `Channel<T>` for asynchronous data processing?**

- How does pull-based asynchronous iteration differ from a producer-consumer channel?
- When do buffering, multiple consumers, synchronization, and backpressure influence the choice?
- How does early termination or cancellation affect the producer and resource lifetime?

### Q22.9 [S] (Scenario) — `Task.Run` in Library Code

A library method wraps a blocking call in `Task.Run`. Its callers include a UI application and an ASP.NET Core service.

**Is this necessarily a bug, and how does the answer depend on the operation and its callers?**

- Why does `Task.Run` not convert blocking I/O into genuinely asynchronous I/O?
- When is offloading CPU-bound work useful, and when might wrapping blocking work only consume more thread-pool resources?
- Why can library-level `Task.Run` contribute to starvation elsewhere in the application?
- How would you diagnose starvation and decide whether to offload, implement true async I/O, or keep the operation synchronous?

### Q22.10 [S] — Synchronous Completion and Reentrancy

**Why should code not assume that every `await` suspends the current method?**

- How can an already-completed task allow execution to continue synchronously?
- How can synchronous completion create reentrancy or unexpected operation ordering?
- Why should asynchronous code remain correct regardless of whether the awaited operation completes synchronously or asynchronously?

### Q22.11 [S] — Unobserved Task Exceptions

**What is an unobserved task exception, and how can it arise from fire-and-forget work?**

- Why can a task fault without a caller awaiting or otherwise observing its failure?
- How does the runtime's unobserved-exception behavior differ from a structured error-handling strategy?
- How would you monitor, log, or supervise background work so failures do not silently disappear?

### Q22.12 [S] — Timeouts and Cancellation

**How would you implement a timeout that composes correctly with a caller-provided cancellation token?**

- How would you distinguish caller-requested cancellation from expiration of the operation's timeout?
- When would you use a linked `CancellationTokenSource`, `CancelAfter`, or `Task.WaitAsync`?
- What happens to the underlying operation when a wait times out, and how do you prevent abandoned work from continuing indefinitely?

### Q22.13 [M–S] — CPU-Bound vs. I/O-Bound Work

**How should you decide whether to use `Task.Run` or a genuinely asynchronous API for an operation?**

- How do CPU-bound computation, blocking I/O, and non-blocking I/O differ?
- Why does wrapping synchronous I/O in `Task.Run` consume a worker thread while the call is blocked?
- When might `Task.Run` be useful for keeping a UI responsive, and why should server-side libraries avoid making that decision blindly for their callers?

### Q22.14 [L–A] (Scenario) — Incremental Async Migration

A legacy service is mostly synchronous. During a partial migration to async, thread-pool starvation begins appearing under load.

**How would you stage the migration to keep the service stable?**

- Which call paths would you investigate and convert first?
- How would you avoid sync-over-async boundaries and unnecessary thread-pool work?
- Which interim patterns would you permit or prohibit?
- How would you use load tests, thread-pool metrics, and latency measurements to decide whether each stage is safe?

---

## 23. Concurrency & Parallelism

### Q23.1 [J–M] — Race Conditions

**What is a race condition, and how can it occur even when individual C# statements appear simple?**

- Give an example involving an operation such as `counter++` that is not atomic as a whole.
- How can thread scheduling make the result nondeterministic?
- What would you use to reproduce, diagnose, and correct the race?

### Q23.2 [M] — `lock`, `Monitor`, and Mutual Exclusion

**What does `lock` guarantee, what does it not guarantee, and how does its implementation depend on the target type and C# version?**

- How does a normal `lock` protect a critical section and provide memory-visibility guarantees?
- How does traditional `lock` behavior relate to `Monitor.Enter` and `Monitor.Exit`?
- How does C# 13 treat a `System.Threading.Lock` instance differently from an ordinary object?
- What happens if you lock on an object that other code can also lock, or hold a lock while calling untrusted code?

**Discussion point:** What must code using lock-free readers still understand about memory visibility, atomicity, and reordering?

### Q23.3 [S] — Choosing Synchronization Primitives

**When would you use `lock`/`Monitor`, `SemaphoreSlim`, and `Interlocked`?**

- Which coordination problems are best suited to mutual exclusion, asynchronous waiting, or atomic primitive operations?
- Why can't `Interlocked` directly replace every multi-step critical section?
- Why is `SemaphoreSlim` often more suitable than `lock` when asynchronous waiting is required?
- How would contention and critical-section duration influence the decision?

### Q23.4 [S] — The `volatile` Keyword

**What does `volatile` guarantee about reads and writes, and what concurrency problems does it not solve?**

- How does it affect visibility and ordering of memory operations?
- Why does `volatile` not make a compound operation such as `counter++` atomic?
- When would you use a lock, `Interlocked`, or a carefully designed synchronization protocol instead?

### Q23.5 [S] (Scenario) — Check-Then-Act on a Shared Cache

Two threads execute a check-then-act pattern against a shared cache:

```csharp
if (!cache.ContainsKey(key))
{
    cache[key] = ComputeValue(key);
}
```

Under load, the computation runs multiple times and multiple results may be produced.

**What is the general class of bug, how would you fix it, and what changes if the cache is a `ConcurrentDictionary<TKey, TValue>`?**

- Why is the combined check and update not atomic?
- What additional risks arise if the original cache is a regular `Dictionary<TKey, TValue>` accessed concurrently without synchronization?
- Why can `ConcurrentDictionary.GetOrAdd` execute its value factory more than once?
- How would you use `Lazy<T>` or another synchronization strategy when exactly-once initialization of the stored value matters?

### Q23.6 [S] (Scenario) — Diagnosing a Deadlock

A service deadlocks intermittently under load, and you have a process dump.

**How would you confirm whether this is a lock-ordering deadlock?**

- How would you inspect thread stacks, lock ownership, and wait relationships?
- How would you distinguish a deadlock from thread-pool starvation or a long-running operation?
- What design rules, such as consistent lock ordering and avoiding calls to unknown code under a lock, could prevent recurrence?

### Q23.7 [S] (Scenario) — Bounded Concurrency with Independent Failures

You need to execute thousands of operations against an external API, with at most 50 operations in flight. One failed operation must not cancel the remaining work.

**How would you implement bounded concurrency and collect the results safely?**

- Would you use `Parallel.ForEachAsync`, a bounded `Channel<T>` with fixed workers, or another approach?
- How would you choose the concurrency limit based on API quotas, latency, and resource usage?
- How would you handle per-operation exceptions, retries, cancellation, and final result aggregation?

### Q23.8 [S] — Backpressure

**What is backpressure, and how can a bounded `Channel<T>` provide it?**

- How does a bounded channel configured to wait for capacity slow producers when consumers fall behind?
- What risks arise from unbounded buffering?
- How would you choose the capacity and full-mode behavior for a production producer-consumer pipeline?

### Q23.9 [S] — The ABA Problem

**What is the ABA problem, and why can it occur even in a garbage-collected language?**

- How can a value change from A to B and back to A without a simple equality check noticing the intervening change?
- Why does that matter for compare-and-swap and lock-free data structures?
- What approaches, such as version counters or tagged state, can reduce the risk?

### Q23.10 [S] — Per-Key Serialization

**How would you ensure that operations for the same key run one at a time while operations for different keys can run concurrently?**

- What designs could you use, such as per-key semaphores, keyed locks, partitioned workers, or actors?
- How could a naïve `ConcurrentDictionary<TKey, SemaphoreSlim>` grow without bound?
- How would you safely remove unused per-key synchronization state without allowing concurrent callers to obtain different locks for the same key?

### Q23.11 [S] (Scenario) — `SemaphoreSlim` Count Never Recovers

Throughput slowly degrades over hours, and restarting the service temporarily fixes it. A `SemaphoreSlim`'s `CurrentCount` trends toward zero and never recovers.

**What could have happened, how would you diagnose it, and how would you ensure the semaphore is released correctly?**

- Which code paths could fail to call `Release`, including exceptions and cancellation?
- Why should semaphore acquisition and release be structured with `try`/`finally`?
- How would you monitor permit usage and detect a leak before it becomes an incident?

### Q23.12 [S] — Thread-Safety Contracts

**How would you distinguish a thread-safe type from a type that requires external synchronization, and why must the contract be explicit?**

- What guarantees should callers expect for concurrent reads, writes, and compound operations?
- How does thread safety of an individual method differ from safety of a sequence of method calls?
- How would you document the contract and validate it with tests?

### Q23.13 [L] — Architecting for Concurrency

**When designing a concurrency-critical subsystem, which architectural choices reduce shared mutable state from the beginning?**

- How can immutability, message passing, ownership, partitioning, and bounded queues simplify correctness?
- When are locks still the clearest and most reliable solution?
- How would you balance throughput, latency, complexity, and the cost of coordinating shared state?

---

## 24. Memory Management & the Garbage Collector

### Q24.1 [M] — GC Generations and the Large Object Heap

**What are GC generations, and why does .NET use a Large Object Heap?**

- What makes an object eligible for collection, and how do Gen 0, Gen 1, and Gen 2 collections differ?
- Why are large objects treated differently, and how can large-object allocation patterns affect memory usage and pause times?
- How do allocation lifetime and object size influence memory-management performance?

### Q24.2 [S] — GC Roots and Object Reachability

**What counts as a GC root, and why does understanding roots matter when diagnosing memory retention?**

- How can static fields, stack references, handles, and active task or event references keep objects alive?
- How does a GC-root path differ from simply finding objects with high allocation counts?
- How would you use a memory dump to identify why an object cannot be collected?

### Q24.3 [S] (Scenario) — Investigating Growing Memory Usage

A service's memory usage climbs steadily over several days and does not return to its previous level.

**How would you determine whether this is a memory leak, high allocation churn, or expected caching, and then identify the objects responsible?**

- Which runtime counters and heap measurements would you collect first?
- How would you compare heap snapshots and trace retention paths back to GC roots?
- How would you distinguish a live-object retention problem from temporary allocation pressure?

### Q24.4 [S] — Workstation GC vs. Server GC

**What is the difference between workstation GC and server GC, and how should workload characteristics influence the choice?**

- How do CPU availability, throughput, concurrent requests, memory footprint, and pause time affect the decision?
- Why is server GC not automatically better for every application?
- How would you validate the choice through load testing and runtime metrics?

### Q24.5 [S] — `stackalloc`

**What is `stackalloc`, and when can using it be unsafe or misleading?**

- Why must stack allocation sizes be bounded and why must the memory be initialized before reading it?
- What risks arise from allocating large buffers or placing stack allocations inside repeated loops?
- How would you decide between `stackalloc`, arrays, spans, and `ArrayPool<T>`?

### Q24.6 [S] — `ArrayPool<T>`

**How does `ArrayPool<T>` reduce allocation pressure, and what responsibilities does it place on callers?**

- Why must a rented array be returned to the appropriate pool and not used again after it is returned?
- Why might the rented array be larger than the requested size?
- When should pooled buffers be cleared, and how can failing to clear sensitive data cause a security problem?
- How would you prevent double returns, use-after-return bugs, and incorrect handling of partially filled buffers?

### Q24.7 [S] — Hidden Allocations

**What common C# constructs can allocate memory even when no explicit `new` expression appears in the source code?**

- Consider closures, boxing, delegate creation, `params` arrays, LINQ pipelines, iterator state machines, string operations, and asynchronous operations.
- Which constructs allocate only under certain conditions or may be optimized by the compiler or JIT?
- How would you find and prioritize hidden allocations in a real application rather than rely on assumptions about syntax?

### Q24.8 [S] — Ref Returns and Lifetime Safety

**What is a `ref return`, and under what circumstances can a method safely return a reference to existing storage?**

- Why can't a method return a reference to an ordinary local variable that ceases to exist when the method returns?
- How can references to array elements or fields have different lifetimes?
- What lifetime and aliasing hazards can arise when callers use ref returns?

### Q24.9 [S] — Finalization and Process Shutdown

**How do finalizers, the finalization queue, and process shutdown interact?**

- Why can a finalizable object remain alive longer than an ordinary object?
- Under what circumstances might a finalizer not run before a process exits?
- Why should external resources not depend on finalizer timing for normal cleanup?

### Q24.10 [S] (Scenario) — GC Pauses and Tail Latency

A latency-sensitive service has GC pauses that noticeably affect tail latency.

**How would you investigate and reduce the impact, starting with the least invasive changes?**

- How would you distinguish allocation rate, large-object pressure, long-lived retention, and time spent in GC?
- Which application-level optimizations would you consider before changing GC configuration?
- When might server GC, a latency mode, pooling, or reduced allocation be appropriate, and how would you verify the result?

---

## 25. Performance Engineering & Benchmarking

### Q25.1 [M] — Benchmarking vs. Profiling

**What is the difference between benchmarking and profiling, and when do you need each during an optimization effort?**

- How does a benchmark measure a defined operation under controlled conditions?
- How does profiling identify where a real application spends CPU time or allocates memory?
- How would you move from a production symptom to a reproducible benchmark and then validate the improvement?

### Q25.2 [S] — Misleading Microbenchmarks

**Why can a microbenchmark report a misleading result?**

- How can JIT warm-up, dead-code elimination, constant folding, GC activity, and runtime tiering affect measurements?
- How can input selection and benchmark setup accidentally exclude work performed in production?
- How would you use BenchmarkDotNet or another controlled harness to improve confidence in the result?

### Q25.3 [S] — Choosing .NET Diagnostic Tools

**When would you use `dotnet-counters`, `dotnet-trace`, or a full memory dump, and what question is each tool best suited to answer?**

- Which tool would you start with to investigate CPU usage, GC activity, allocation rate, or thread-pool starvation?
- When would a time-based trace reveal information that aggregate counters cannot?
- When do you need a heap dump to identify object retention, locks, or thread states?

### Q25.4 [S] — CPU vs. Allocation Profiles

**What does an allocation profile tell you that a CPU profile does not, and vice versa?**

- How can frequent short-lived allocations cause GC overhead even when the allocating methods do not dominate CPU samples?
- Why can a CPU-intensive operation perform few allocations, or an allocation-heavy operation consume little direct CPU time?
- How would you correlate both profiles to select the next optimization target?

### Q25.5 [S] — Optimizing a Hot Loop

**How would you identify and eliminate hidden allocations in a hot loop without making surrounding code substantially less readable?**

- What tools would you use to establish the allocation source and quantify its impact?
- When would you consider spans, avoiding boxing, reusing buffers, changing collection choices, or restructuring asynchronous work?
- How would you test both correctness and performance after the change?

### Q25.6 [S] (Scenario) — Benchmark Improvement Does Not Reach Production

A benchmark shows a fivefold speedup, but production metrics show no improvement after the change is deployed.

**What could explain the discrepancy, and how would you investigate each possibility?**

- How might the production workload, bottleneck, concurrency, contention, or I/O behavior differ from the benchmark?
- Could the optimized code path be rarely executed, or could another component dominate end-to-end latency?
- How would you compare before-and-after traces, realistic load tests, and production metrics?

### Q25.7 [S] — When Object Pooling Loses

**When can object pooling become a net performance loss rather than a win?**

- How can synchronization, reset logic, retained memory, and pool contention outweigh allocation savings?
- What risks arise from stale state or incorrect reuse?
- How would you determine the workload and object lifetime for which pooling actually helps?

### Q25.8 [L] — Performance Regression Gates in CI

**How would you build a performance regression gate for CI that catches meaningful regressions without flooding the team with flaky failures?**

- How would you select stable benchmarks and representative test environments?
- What baselines, measurement tolerances, repeated runs, and statistical criteria would you use?
- How would you distinguish a meaningful regression from normal environmental noise?
- How would you handle investigation, approvals, and updating baselines after legitimate design changes?

### Q25.9 [A] (Scenario) — Fast Benchmarks, Poor Production Performance

A service benchmarks quickly but degrades badly under realistic traffic.

**What would you investigate first, and how would your approach differ from tuning a microbenchmark?**

- How would you examine contention, queueing, thread-pool starvation, allocation pressure, network latency, and dependencies?
- How would you reproduce realistic request distributions and concurrency?
- How would you use end-to-end traces and load tests to identify the actual bottleneck?

---

## 26. Reflection, Source Generation & AOT

### Q26.1 [M] — Reflection and Its Costs

**What is reflection in .NET, and where do its performance costs arise?**

- How can member discovery, metadata access, late-bound invocation, boxing, and repeated lookup affect performance?
- When can caching reflection results reduce overhead?
- Why is reflection not automatically too expensive, and how would you benchmark its use in a real workload?

### Q26.2 [S] — Reflection vs. Source Generation

**How does source generation differ from reflection in execution mechanism, performance, and maintainability?**

- How does compile-time code generation move work out of runtime execution?
- What benefits can source generation provide for diagnostics, trimming, and AOT compatibility?
- What trade-offs arise around build complexity, generated code size, debugging, and keeping generated behavior correct?

### Q26.3 [S] — Trimming and Reflection

**What does trimming do to a .NET application, and why can it affect reflection-based code?**

- How does the trimmer determine which types and members appear unused?
- Why can dynamically accessed members be removed even when application logic expects them to be present?
- What build warnings and tests help identify trimming incompatibilities before deployment?

**Discussion point:** How do `[DynamicallyAccessedMembers]`, `DynamicDependency`, and other preservation mechanisms communicate requirements to the trimmer, and what risks arise from preserving more metadata than necessary?

### Q26.4 [S] — Native AOT Constraints

**What constraints does Native AOT impose beyond ordinary trimming, and how would you assess whether a codebase is ready for it?**

- How do runtime code generation, dynamic loading, reflection metadata, generic instantiations, and third-party dependencies affect compatibility?
- Which reflection scenarios remain possible when the required metadata is preserved?
- How would you validate startup time, memory usage, binary size, and runtime behavior before committing to Native AOT?

### Q26.5 [S] — Trimming vs. Single-File Publishing vs. Native AOT

**How do trimming, single-file publishing, and Native AOT differ, and which concerns overlap?**

- What does each feature change about deployment, unused code, metadata, or native compilation?
- Which combinations are supported, and why should you not treat the three features as interchangeable?
- How would you choose an approach based on deployment simplicity, startup performance, binary size, and application compatibility?

### Q26.6 [S] — Choosing a Runtime Mechanism

**You need to invoke or select behavior based on a name discovered at runtime. How would you choose between `dynamic`, reflection, expression trees, and source generation?**

- Which approach best fits runtime type discovery, dynamic binding, reusable executable logic, or known-at-build-time metadata?
- How do performance, diagnostics, trimming, AOT support, and type safety affect the choice?
- What information must be known at build time for source generation to be a good fit?

### Q26.7 [A] (Scenario) — Migrating to Native AOT

Migrating a service to Native AOT could substantially improve cold-start time, but several dependencies rely on reflection and may not work without changes.

**How would you assess the trade-off and sequence the migration so that you can deliver incremental value?**

- How would you identify incompatible dependencies and reflection patterns?
- What would you measure in the existing deployment to validate the expected benefit?
- How would you prioritize dependency replacements, source generation, trimming annotations, and fallback deployment options?

---

## 27. Expression Trees & Dynamic

### Q27.1 [M–S] — Building Expression Trees

**How would you construct an expression tree dynamically when a filter's fields and operators are known only at runtime?**

- How do `ParameterExpression`, `MemberExpression`, `ConstantExpression`, and `Expression` factory methods contribute to the tree?
- How do you ensure the resulting expression has the correct types and parameter relationships?
- When would you build an expression tree instead of composing ordinary delegates?

### Q27.2 [S] — Composing Expression Trees

**How would you combine multiple `Expression<Func<T, bool>>` predicates into one reusable expression tree?**

- Why can't you always combine the bodies directly when they declare different parameter expressions?
- How can parameter substitution or an expression visitor produce a consistent tree?
- Why can calling `Compile()` solve execution locally but make a query unsuitable for translation by a remote provider?
- How would you test both the logical correctness of the combined predicate and its translation by the intended provider?

### Q27.3 [S] — Dynamic Binding

**When does C# `dynamic` bind member access and method calls, and what are the costs of that runtime binding?**

- How does runtime binding differ from compile-time overload resolution?
- What happens when the runtime object does not support the requested member or conversion?
- How can repeated dynamic calls benefit from runtime call-site caching, and why should you measure performance rather than assume a particular cost?

### Q27.4 [S] — When `dynamic` Is Appropriate

**When is `dynamic` a design smell in application code, and when is it a legitimate tool?**

- How can it weaken compile-time guarantees and move errors to runtime?
- When might it simplify interop, scripting, or working with genuinely dynamic data?
- What alternatives—such as interfaces, pattern matching, generics, reflection, or source generation—would you consider before adopting it?

---

## 28. Interop & Unsafe Code

### Q28.1 [M] — P/Invoke and Marshalling

**What is P/Invoke, what does marshalling do, and where do costs arise when crossing the managed/unmanaged boundary?**

- How do calling conventions, data layout, string encoding, and conversions affect correctness?
- What costs can arise from transitions, marshalling, copying, and pinning?
- When would source-generated interop, such as `[LibraryImport]` where supported, be useful?

### Q28.2 [S] — Pinning Managed Memory

**What is pinning, when is it necessary, and how can excessive pinning affect garbage collection?**

- Why does pinning prevent the GC from relocating a managed object?
- How can long-lived pins contribute to heap fragmentation or reduce GC flexibility?
- How would you minimize pinning duration around native calls and choose between pinned buffers, copying, and other interop patterns?

### Q28.3 [S] — Justifying Unsafe Code

**When is `unsafe` code justified in a business application, and how would you isolate its risks?**

- What evidence should demonstrate that safer managed alternatives are insufficient?
- How would you limit pointer operations to a small, well-defined boundary?
- What tests, invariants, code review, and diagnostics would help validate the implementation?

### Q28.4 [S] (Scenario) — Reviewing an Unsafe Optimization

A team proposes using unsafe pointer code to meet a performance target.

**What would you require before approving the change, and what alternatives should be ruled out first?**

- How would you verify the bottleneck and quantify the expected improvement?
- What correctness risks arise from bounds errors, lifetime mistakes, pinning, or concurrent mutation?
- How would you isolate the change, test edge cases, and compare it with spans, pooling, or source-generated interop?

### Q28.5 [L] — Unsafe-Code Policy

**What policy would you establish for unsafe code in a codebase that permits it?**

- Where should unsafe code be located and how should it be exposed to the rest of the application?
- Which review, testing, documentation, and performance-evidence requirements would you enforce?
- How would you prevent unsafe implementation details from leaking into unrelated business logic?

---

## 29. Date, Time & Time Zones

### Q29.1 [M] — Choosing Date and Time Types

**What are the differences between `DateTime`, `DateTimeOffset`, `DateOnly`, and `TimeOnly`, and when would you use each?**

- Which type would you choose for an API timestamp, a calendar date, and a local wall-clock time?
- Why does `DateTimeOffset` represent an instant with an offset but not preserve the originating time-zone identity and its future daylight-saving rules?
- What additional information is needed to represent a future local appointment reliably?

### Q29.2 [M] — UTC and Time-Zone Identity

**Why are UTC timestamps generally a good representation for instants in storage and communication, and when is UTC alone insufficient?**

- How does UTC reduce ambiguity when systems operate across time zones?
- When must you also preserve the original offset, time-zone identifier, or local wall-clock intent?
- How does the design differ between recording a past event and scheduling a future event at a customer's local time?

### Q29.3 [S] — `DateTimeKind` and Unspecified Values

**What is `DateTimeKind`, and what can go wrong when `DateTimeKind.Unspecified` flows through code that assumes UTC or local time?**

- How do `Utc`, `Local`, and `Unspecified` affect conversion APIs?
- Why can an implicit assumption turn a correct timestamp into a shifted or ambiguous instant?
- How would you define explicit contracts at API, persistence, and system-integration boundaries?

### Q29.4 [S] (Scenario) — Daylight-Saving Transitions

A daily job must run at "2:00 AM local time" for each customer. During the fall-back transition, a local time may occur twice; during the spring-forward transition, a local time may not exist.

**How would you design a scheduling model that handles both situations intentionally?**

- Why must the schedule preserve the customer's time-zone identity instead of only an offset?
- What policy should determine whether an ambiguous time runs once or twice and what happens when the scheduled local time does not exist?
- How would you make the job idempotent and test the transitions without waiting for the calendar to reach them?

### Q29.5 [S] — `TimeProvider` and Testable Time

**What is `TimeProvider`, and how does injecting it make time-dependent code easier to test?**

- How can it replace direct dependencies on the current time and real timers?
- How would you use a fake time provider to test expirations, timeouts, scheduled jobs, or retry logic?
- Why should elapsed-time measurement generally use a monotonic timestamp source rather than subtracting wall-clock timestamps?

### Q29.6 [S] — When `DateTimeOffset` Is Insufficient

**When is `DateTimeOffset` insufficient for representing a date or scheduled event?**

- Why does an offset not identify a time zone or preserve its daylight-saving rules?
- What additional representation would you use for recurring local schedules or future appointments?
- How would you distinguish the identity of an instant from the user's intended local time?

### Q29.7 [S] — Instants vs. Durations

**What is the difference between an instant and a duration, and which .NET types or APIs should model each?**

- How do `DateTimeOffset`, `TimeSpan`, and monotonic timestamp APIs serve different purposes?
- Why can using wall-clock time to measure elapsed execution produce misleading results?
- How would you measure a timeout, a business deadline, and the duration between two recorded events?

### Q29.8 [A] — Ordering Events Across Machines

**A distributed system uses wall-clock timestamps to order events across machines. What risks arise, and what alternatives would you consider?**

- How can clock skew, adjustment, and synchronization errors distort apparent event order?
- When would sequence numbers, database ordering, Lamport clocks, or causal metadata be appropriate?
- What ordering guarantees does the system actually need, and how would you avoid paying for stronger guarantees than required?

---

## 30. Serialization & Data Contracts

### Q30.1 [M] — Version-Tolerant Serialization

**What is version tolerance in serialization, and which data-contract decisions determine whether old and new versions interoperate?**

- How do added, removed, renamed, or type-changed fields affect compatibility?
- What role do defaults, optional fields, stable names, and explicit versioning play?
- How would you evolve a contract consumed by independently deployed services?

### Q30.2 [S] — Serialization and Constructor Validation

**How does deserialization interact with constructors and domain invariants, and why must the behavior be evaluated for the specific serializer?**

- Under what conditions does a serializer invoke a parameterless or parameterized constructor, use setters, or populate members through other mechanisms?
- Why should you not assume that constructor validation always protects an object created through deserialization?
- How would you validate untrusted input and map a deserialized DTO into a valid domain object?

### Q30.3 [S] — Secure Deserialization

**What are the security risks of deserializing untrusted input, particularly when the payload can influence the types or object graph being created?**

- Why is unrestricted polymorphic or type-name-based deserialization dangerous?
- Why must even commonly used formats be configured with payload-size limits, depth limits, and appropriate type restrictions?
- What is the status of `BinaryFormatter` in modern .NET, and how should existing applications migrate away from it?

**Discussion point:** How would you audit a codebase for unsafe deserialization, including serializer configuration, legacy APIs, polymorphic metadata, and dependencies?

### Q30.4 [S] (Scenario) — Domain Types Used as Message Contracts

Two services share domain types directly as message contracts. A refactoring renames a field, and production message compatibility breaks.

**What went wrong, and how would you redesign the contract boundary?**

- Why can internal domain-model changes unintentionally become integration-contract changes?
- When should you introduce dedicated DTOs or versioned message schemas?
- How would you evolve producers and consumers independently while retaining compatibility during rollout?
- What rule would you establish for deciding when a type is a DTO versus a domain model?

### Q30.5 [S] — Removing or Changing Serialized Fields

**What can happen when a serialized field is removed or its type changes, and how would you design contracts to evolve safely?**

- How do the consequences differ across formats and serializer configurations?
- How would you handle unknown fields, defaults, renamed properties, and incompatible type changes?
- How would you introduce a new contract version while supporting deployed consumers that cannot migrate immediately?

### Q30.6 [S] — Nullable Annotations and Serialization

**How do nullable reference annotations interact with serializers, and where can the compiler's assumptions differ from deserialization behavior?**

- Why do nullable annotations not universally guarantee that a deserialized object contains valid non-null values?
- How do constructor behavior, required members, serializer options, and validation influence the result?
- How would you enforce required fields and domain invariants at the deserialization boundary?

---


## 31. Public API Design & Versioning

### Q31.1 [M] — Source vs. Binary Compatibility

**What is the difference between source compatibility and binary compatibility for a .NET library?**

- Give an example of a change that breaks previously compiled consumers but may work after recompilation, and one that breaks source code while preserving an existing binary signature.
- How do method signatures, overloads, access modifiers, nullable annotations, and default parameter values affect compatibility?
- Why should library authors test both source compatibility and binary compatibility before releasing changes?

### Q31.2 [S] — Evolving Methods with Optional Parameters

**Why can adding an optional parameter to an existing public method break binary compatibility even when existing source calls appear unchanged?**

- How does the compiler handle optional argument values when compiling a consumer?
- Why can replacing a method signature cause an already-compiled caller to fail at runtime?
- How could adding an overload preserve the original signature, and what source-compatibility risks can arise from overload resolution?
- How would you evolve the method when existing consumers cannot be recompiled immediately?

### Q31.3 [S] (Scenario) — Designing Methods with Many Parameters

A public method has five optional parameters. Consumers pass arguments positionally, and adding new options makes the method increasingly difficult to use and evolve.

**How would you redesign the API while preserving compatibility for existing consumers?**

- When would a dedicated options type, parameter object, overload, or named arguments improve the design?
- How would you handle validation and defaults in an options type without creating another source of inconsistent configuration?
- How would you introduce the replacement API, deprecate the old method, and support consumers who cannot migrate immediately?

### Q31.4 [S] — Collection Types in Public APIs

**How should you choose a collection return type for a public .NET API?**

- What contracts do `List<T>`, `T[]`, `IReadOnlyList<T>`, `IEnumerable<T>`, and immutable collections communicate?
- Why does returning `IReadOnlyList<T>` not guarantee that the underlying collection cannot change?
- How do mutation rights, snapshot semantics, deferred execution, ownership, and implementation flexibility influence the choice?
- When is exposing a concrete collection type appropriate rather than an unnecessary compatibility constraint?

### Q31.5 [S] — Nullable Annotations and API Compatibility

**How do nullable reference annotations affect the source-compatibility and behavioral contracts of a public API?**

- Why can changing `string` to `string?` affect compiler warnings without changing the underlying CLR method signature?
- How can incorrect annotations mislead consumers about whether values may be null?
- How would you annotate an existing library incrementally while preserving accurate contracts and avoiding unnecessary warning churn?
- How would you test that the runtime behavior actually matches the published nullability contract?

### Q31.6 [S] — Type Forwarding

**What is type forwarding in .NET, and when is it useful during assembly restructuring?**

- How can forwarding allow a previously defined type to be resolved from a different assembly?
- Under what conditions can it preserve compatibility for previously compiled consumers?
- What limitations remain when changing assembly identities, type identities, dependencies, or public signatures?
- How would you validate an assembly restructuring before releasing it?

### Q31.7 [S] — Public Mutable Structs

**Why can exposing a public mutable struct create correctness and compatibility problems?**

- How can copying cause callers to modify a copy rather than the value stored by the original owner?
- Why can changing a struct's layout, equality behavior, or public members be particularly risky for consumers?
- When would an immutable struct, class, or record be a better public representation?
- How would performance requirements influence the choice without making struct usage a default optimization?

### Q31.8 [L] — Public API Review

**What would you include in a public API review before a type becomes part of a reusable library?**

- How would you review naming, accessibility, nullability, ownership, mutability, extensibility, equality, exceptions, and collection contracts?
- What would you check specifically for source compatibility, binary compatibility, serialization, trimming, and Native AOT?
- How would API analyzers and compatibility tests detect accidental public API additions or breaking changes?

### Q31.9 [A] (Scenario) — Governing a Long-Lived Public API

You own a public API used by many external consumers, some of whom can upgrade only once or twice a year.

**How would you establish an API governance process that allows the library to evolve without unnecessary breaking changes?**

- How would you organize design reviews, compatibility checks, versioning, and approval for breaking changes?
- How would you communicate deprecation dates, migration paths, and support timelines?
- How would you decide when a breaking change is justified despite its migration cost?
- Which tooling and policies would help teams detect and manage compatibility risks continuously?

---

## 32. Language & Runtime Versioning

### Q32.1 [M] — C# Language Version vs. .NET Runtime

**What is the difference between the C# language version, the compiler/SDK version, the target framework, and the runtime version used to execute an application?**

- How do the compiler and reference assemblies determine which syntax and APIs are available during compilation?
- Why can some newer C# features compile to existing runtime capabilities, while others require new framework APIs or runtime support?
- Why is using a newer compiler with an older target framework not equivalent to upgrading the runtime?
- What compatibility limitations arise when the deployed runtime differs from the runtime targeted during development?

### Q32.2 [S] — Managing `LangVersion`

**What does the `LangVersion` project setting control, and how would you manage language-version consistency across a large solution?**

- When should you use the target framework's default language version rather than pinning a version explicitly?
- Why can setting `LangVersion` to `latest` produce inconsistent builds across development machines and CI?
- How would you introduce a newer language version gradually across multiple projects and target frameworks?
- How would you ensure local development and CI use consistent SDK and compiler versions?

### Q32.3 [S] — Compiler Features vs. Runtime Features

**How do you determine whether a C# language feature requires runtime or framework support, rather than only compiler support?**

- Give examples of features that require additional framework APIs or runtime capabilities.
- How can compiler-generated code, helper types, and reference assemblies affect compatibility with older target frameworks?
- How would you identify and handle features that work on a modern target framework but not on an older one?
- How should these constraints influence multi-targeting, testing, and deployment?

### Q32.4 [S] — LTS vs. STS Release Strategy

**What is the difference between Long Term Support (LTS) and Standard Term Support (STS) releases of .NET, and how should support policy influence an upgrade strategy?**

- How do support windows, patching obligations, dependency compatibility, and organizational release cadence affect the choice?
- Why should you evaluate the cost of skipping upgrades rather than considering only the immediate migration effort?
- How would you choose an upgrade target for a production service versus a reusable library?
- How would you verify the current support lifecycle instead of relying on remembered release dates?

### Q32.5 [S] (Scenario) — Multi-Targeting a Library

You need to support a reusable library on .NET Framework, .NET 8, and .NET 10, but some APIs are available only on newer targets.

**How would you structure the project and manage target-specific functionality?**

- How would you use `TargetFrameworks`, shared source, conditional compilation, and target-specific package references?
- When would you isolate differences behind separate implementations or partial classes rather than spreading `#if` directives throughout the codebase?
- How would you handle missing APIs, compatibility packages, and target-specific behavior?
- What build and test matrix would give you confidence that the library works on every supported target?

### Q32.6 [A] (Scenario) — Upgrading a Large Solution

A 200-project solution must move from .NET 6 to .NET 10, and a dozen dependencies do not have directly compatible versions.

**How would you sequence the upgrade, isolate blockers, and keep the system shippable throughout the migration?**

- How would you inventory target frameworks, dependencies, runtime-specific APIs, deployment requirements, and unsupported packages?
- Which projects would you upgrade first, and how would you establish a compatible integration path between upgraded and legacy components?
- How would you address blockers through dependency upgrades, replacement libraries, adapters, or temporary multi-targeting?
- What automated tests, deployment stages, and rollback criteria would you use to keep the migration reversible?
- How would you decide when the remaining compatibility cost makes replacing a dependency preferable to maintaining a workaround?

---

## 33. Domain Modeling

### Q33.1 [M] — Entities vs. Value Objects

**What is the difference between an entity and a value object, and how does that distinction influence their design in C#?**

- How do identity, equality, mutability, and lifecycle differ between the two?
- When would a record be appropriate for a value object, and why is a record not automatically a good entity type?
- How should identifiers and invariants be represented so that they cannot be accidentally bypassed?

### Q33.2 [S] — Implementing Value Objects

**How would you implement a value object in C# so that equality, hashing, immutability, and validation remain consistent?**

- Which members or properties should participate in equality, and how should `GetHashCode` follow the same equality rules?
- When would you use a record, readonly struct, or custom class with explicit equality?
- Where should validation occur, and how would you prevent callers from constructing an invalid value object?
- How would you ensure that nested collections or mutable references do not undermine the intended value semantics?

### Q33.3 [S] — Modeling Optionality and Absence

**How would you model optional data in a domain model without allowing ambiguous or invalid states?**

- When is a nullable property appropriate, and when should the domain use a more explicit type representing absence or a set of possible outcomes?
- How do you distinguish a missing value from an invalid value, an unknown value, and a value that has not yet been loaded?
- How would the calling code handle each case without scattering null checks throughout the application?
- What trade-offs arise from introducing a custom `Option<T>` or result type when the language already supports nullable types?

### Q33.4 [S] — Modeling Domain State Machines

**How would you model a domain state machine so that invalid transitions are rejected and adding a new state is less likely to leave behavior incomplete?**

- When would you use an enum with explicit transition logic, a state pattern, or a hierarchy of state types?
- How can pattern matching and switch expressions expose missing cases, and why do ordinary class hierarchies not provide complete compile-time exhaustiveness guarantees?
- How would you represent legal transitions and prevent callers from placing an object into an invalid state?
- What tests would verify both valid transitions and rejected transitions?

### Q33.5 [S] — Discriminated Unions in Modern C#

**How would you model a discriminated union in modern C#, given that the language does not provide a general built-in discriminated-union type?**

- When would you use a sealed hierarchy of records, an enum with a payload, a result type, or a dedicated union library?
- How would you prevent invalid combinations of state and payload?
- How would consumers distinguish the cases, and what happens when a new case is introduced?
- What are the trade-offs in type safety, exhaustiveness, serialization, and ease of evolution?

### Q33.6 [L] — Choosing Classes, Records, and Structs for Domain Models

**When would you choose a class, record class, record struct, or ordinary struct for a domain model?**

- How do identity, equality, mutability, lifecycle, expected copy behavior, and object size influence the choice?
- Which designs would you reconsider when using modern C# features, and why?
- How would persistence frameworks, serialization, and public API requirements constrain the available options?
- How would you recognize when a type's representation is obscuring the domain rather than clarifying it?

### Q33.7 [A] (Scenario) — Decoupling Domain Models Across Services

Multiple services in your organization share domain types through a common library. Changes to the library now require coordinated deployments across teams.

**How would you reduce this coupling while preserving clear contracts between services?**

- Which types, if any, should remain in a shared library, and which should become service-owned models or message contracts?
- How would you use explicit DTOs, schema versioning, and mapping boundaries to separate domain behavior from integration contracts?
- How would you prevent independent services from accidentally sharing internal implementation details?
- What migration strategy would let teams move at different speeds without breaking production integrations?

---

## 34. Dependency Injection & Hosting

### Q34.1 [M] — Dependency Injection Lifetimes

**What are the three standard .NET dependency-injection lifetimes—transient, scoped, and singleton—and what risks are associated with each?**

- When is each service created, and when does the container dispose of it?
- Why must singleton services be thread-safe when they hold mutable state?
- What is a captive dependency, and how can a longer-lived service accidentally retain a shorter-lived dependency?
- How do allocation cost, resource ownership, and service state influence lifetime selection?

### Q34.2 [S] (Scenario) — Captive Dependencies

A singleton service depends on a scoped request-context service. It works in development but production behavior shows stale request data leaking across users.

**What is a captive dependency, why does it cause this behavior, and how would you detect it before production?**

- How would you enable and test DI scope validation?
- Why can the same dependency graph appear to work when validation is disabled but still be incorrect?
- How would you redesign the services so request-specific state cannot be retained by a singleton?

**Discussion point:** When a singleton genuinely needs scoped work, how would you use `IServiceScopeFactory` or a suitable factory abstraction to create and dispose a scope for each operation?

### Q34.3 [S] — Service Disposal and Root Scopes

**How does the built-in .NET DI container track and dispose services it creates, and what can go wrong when a disposable transient is resolved from the root provider?**

- How does container-managed disposal differ for transient, scoped, and singleton services?
- Why can disposable transient services resolved from the root scope remain tracked until application shutdown?
- How would you prevent resource retention and clarify ownership when a service needs a short-lived disposable object?
- When should a caller use a factory to create and dispose a resource rather than resolve it from the root provider?

### Q34.4 [S] (Scenario) — Hosted-Service Lifecycle and Graceful Shutdown

A hosted service begins processing before the application is ready. During shutdown, it abandons in-flight operations, leading to duplicate processing after the next deployment.

**How would you make startup, readiness, background processing, and shutdown behave correctly?**

- What work belongs in `StartAsync`, `ExecuteAsync`, or a post-start readiness phase?
- How should the service respond to the stopping cancellation token and the configured shutdown deadline?
- How would you stop accepting new work, drain in-flight work, and persist progress or retry state?
- Why must important work remain safe across abrupt termination, even when graceful shutdown is implemented correctly?

**Discussion point:** During a rolling deployment, how would you coordinate readiness, request draining, worker shutdown, orchestration termination grace, and timeout policies?

### Q34.5 [L] — Dependency-Lifetime Governance

**What conventions would you establish for choosing DI lifetimes, and how would you prevent services from drifting toward singleton lifetime for convenience?**

- Which service characteristics should determine a lifetime?
- How would code reviews, scope validation, tests, and registration conventions enforce the rules?
- How would you handle exceptions where a longer-lived orchestration service genuinely needs shorter-lived operations?
- What guidance would you provide for stateful services, background workers, database contexts, and disposable resources?

---

## 35. Configuration & Secrets

### Q35.1 [M] — The Options Interfaces

**What are the differences between `IOptions<T>`, `IOptionsSnapshot<T>`, and `IOptionsMonitor<T>`, and when would you choose each?**

- How do their lifetimes and value-refresh behavior differ?
- Why is `IOptionsSnapshot<T>` suitable for scoped or transient consumers but unsuitable for injection into a singleton?
- How can `IOptionsMonitor<T>` support change notifications and access to updated values?
- Why should the choice depend on the required consistency and lifetime semantics rather than a fixed rule about which interface is best?

### Q35.2 [S] — Strongly Typed Configuration

**Why can injecting `IConfiguration` and reading arbitrary string keys throughout a service be a design problem, and how would you improve it?**

- How do strongly typed options improve discoverability, refactoring, and validation?
- When would you validate options at startup, and when would validation need to occur when configuration changes?
- How would you handle defaults, required values, and environment-specific configuration without spreading configuration logic across business code?

### Q35.3 [S] (Scenario) — Inconsistent Runtime Configuration Reloads

A configuration value changes at runtime, but behavior becomes inconsistent: some requests use the old value, some use the new one, and another component never observes the update.

**How would you diagnose the refresh behavior and design a clear consistency model for configuration changes?**

- How would you distinguish a configuration provider that does not reload from a consumer that cached a value during construction?
- How do `IOptionsSnapshot<T>`, `IOptionsMonitor<T>`, and direct configuration reads differ in refresh behavior?
- If multiple components must switch settings consistently, how would you publish and consume a versioned, immutable settings snapshot?
- How would you handle invalid updates, partially refreshed state, and failures during configuration reload?

### Q35.4 [S] — Secret Storage and Rotation

**How would you manage secrets in a production .NET application from storage and delivery through rotation and revocation?**

- Where should secrets live, and how should the process obtain them without embedding them in source code or container images?
- How would managed identity or workload identity reduce the need for long-lived credentials?
- How would you rotate credentials while minimizing downtime, including refreshing dependent clients or connection pools?
- How would you prevent secrets from appearing in logs, diagnostic dumps, exception messages, or configuration diagnostics?

### Q35.5 [L] — Configuration Standards

**What configuration standards would you establish for a team, and which misconfigurations should block production deployment?**

- How would you standardize binding, naming, validation, defaults, and environment-specific overrides?
- What should fail fast at startup versus remain dynamically reloadable?
- How would you manage secret references, configuration ownership, and changes that require coordination across services?
- What automated checks would prevent missing, invalid, or unsafe settings from reaching production?

---

## 36. Observability & Production Debugging

### Q36.1 [M] — Logs, Metrics, and Traces

**What are the differences between logs, metrics, and distributed traces, and what types of questions is each signal best suited to answer?**

- When are logs useful for understanding an individual event, metrics useful for trends and alerting, and traces useful for following a request across components?
- How can the three signals be correlated using trace IDs, span IDs, and structured attributes?
- What are the costs and limitations of each signal, including sampling, retention, and cardinality?

### Q36.2 [S] — Structured Logging

**What is structured logging, and why is it more useful during an incident than logging only formatted strings?**

- How do named properties allow logs to be queried, aggregated, and correlated?
- How do you distinguish structured properties from text that happens to contain the same values?
- What information should be included in a useful log event without exposing secrets or personally identifiable information?
- How would you avoid logging the same exception redundantly at every layer?

### Q36.3 [S] (Scenario) — Slow API Under Load

An API becomes slow only under load. CPU usage remains moderate, and no exceptions appear in the logs.

**Walk through your diagnostic sequence, naming the signals and tools you would use and explaining what each could reveal.**

- How would you compare latency percentiles, request rates, queueing, thread-pool metrics, and downstream dependency latency?
- When would you use runtime counters, traces, CPU profiling, or a process dump?
- How would you identify whether the bottleneck is thread-pool starvation, lock contention, connection-pool exhaustion, dependency latency, or request queueing?
- How would you test the suspected cause and verify the fix under representative load?

### Q36.4 [S] (Scenario) — Interpreting Growing Memory

A service's memory usage climbs at a steady rate, but the available dashboards do not yet establish whether objects are being retained or rapidly allocated and collected.

**How would you use production telemetry to narrow the cause before deciding whether to capture a heap dump?**

- Which runtime metrics would you compare, such as allocation rate, GC activity, heap size, and working set?
- How would you distinguish likely allocation churn from growing live-object retention?
- What evidence would justify moving from counters to traces or a memory dump?
- How would you avoid treating process working-set growth alone as proof of a memory leak?

### Q36.5 [S] (Scenario) — Service Hangs with Low CPU

A service intermittently stops making progress while CPU usage stays low.

**What would you capture first, and how would you distinguish the leading causes?**

- How would you inspect thread stacks, thread-pool state, lock ownership, pending tasks, and blocked I/O?
- What evidence would differentiate a deadlock from thread-pool starvation or a slow downstream dependency?
- Which counters, traces, or dumps would you collect, and how would you use them to avoid guessing from symptoms alone?

### Q36.6 [S] — Actionable Service Alerts

**Which signals would you alert on for an API service, and how would you make the alerts actionable?**

- How would you define alerts around user-visible failures, latency objectives, saturation, and service-level objectives?
- When is oldest-message age more actionable than queue depth, and what complementary metrics are needed to understand backlog?
- How would you prevent alerts for transient noise while still detecting sustained degradation?
- How would you ensure that each page has an owner, a clear symptom, and a plausible first response?

### Q36.7 [S] (Scenario) — Broken Distributed Trace Context

A distributed trace ends at service B, while activity from service C appears as an unrelated trace even though the request path should connect them.

**What could be missing, and how would you diagnose and restore trace-context propagation?**

- How does trace context travel across HTTP boundaries, and how can instrumentation propagate it through asynchronous execution?
- How can fire-and-forget work, message queues, custom transports, or missing instrumentation affect causal relationships?
- When should background work continue the original trace, start a new trace linked to it, or be treated as independent work?
- How would you verify propagation across services without adding high-cardinality or sensitive trace attributes?

### Q36.8 [S] (Scenario) — Metrics Cardinality Explosion

A new metric label contains a user-specific or request-specific value. The number of unique time series explodes, overwhelming the metrics backend.

**What caused the problem, and what guardrails would you introduce?**

- Why can identifiers, raw URL paths, and unbounded string values create high cardinality?
- How would you replace those dimensions with bounded values such as route templates, status classes, or predefined categories?
- How would you discover which instruments or labels caused the increase?
- What review, testing, and operational limits would prevent a recurrence?

### Q36.9 [L] (Scenario) — Incident Without an Alert

A serious production incident occurs, but no alert fires until users report the problem.

**How would you redesign the observability and alerting strategy to detect this class of failure promptly?**

- How would you start from customer-visible symptoms and service-level objectives rather than simply alerting on every internal metric?
- How would you build and validate symptom-based alerts, burn-rate alerts, and synthetic checks where appropriate?
- How would you test notification routing, ownership, escalation, and the operational usefulness of each alert?
- How would you use the incident review to turn the missing signal into a measurable improvement?

---

## 37. Distributed Systems & Resilience

### Q37.1 [S] — Idempotency and Safe Retries

**What makes an operation idempotent, and how would you design a retry-safe API that must not apply the same business effect twice?**

- Where should the idempotency key be supplied and stored, and how should it be scoped to an operation or caller?
- How would you ensure the idempotency record and business effect remain consistent if the process crashes partway through?
- How long should the key be retained relative to retry, replay, and business requirements?
- What should happen if a client reuses the same key with a different payload?

### Q37.2 [S] — The Transactional Outbox Pattern

**What problem does the transactional outbox pattern solve that saving to a database and then publishing an event does not?**

- How does writing the business change and outbox record in one transaction close the database/message-broker dual-write gap?
- How does the relay publish pending records, and what happens if publishing succeeds but marking the record complete fails?
- Why should consumers still be idempotent when the outbox relay can publish a message more than once?
- When would you use an outbox rather than distributed transactions or another coordination mechanism?

### Q37.3 [S] (Scenario) — Retry Storms During an Outage

A downstream service experiences a brief outage. Every instance retries immediately, increasing its load and preventing recovery.

**How would you design retry behavior to improve recovery rather than amplify the failure?**

- How do exponential backoff and jitter reduce synchronized retry bursts?
- How would you bound retry count, elapsed retry time, and total request deadline?
- Which failures are transient enough to retry, and which should fail immediately?
- How would you prevent retries at multiple layers from multiplying into excessive downstream traffic?
- What metrics would tell you whether retries are helping or worsening the outage?

### Q37.4 [S] — Circuit Breaker Scope

**What does a circuit breaker protect against, and how would you choose its scope?**

- How do closed, open, and half-open states affect outgoing calls?
- When would you scope a breaker by downstream endpoint, operation, tenant, or another partition?
- What trade-offs arise between isolating failures and creating too many independently maintained breaker states?
- How do timeouts, retry policies, concurrency limits, and fallback behavior interact with a breaker?

### Q37.5 [S] (Scenario) — Cross-Tenant Failure Isolation

A global circuit breaker opens after one tenant generates a high rate of failures, causing requests from every other tenant to fail as well.

**How would you redesign the isolation strategy without creating an unbounded number of breaker instances?**

- Which failures indicate a shared downstream outage versus a tenant-specific quota or payload problem?
- When would per-tenant rate limiting or bulkheading be more appropriate than a separate circuit breaker for every tenant?
- How would you limit state growth while preserving fair isolation?
- How would you test that one tenant's failures do not unnecessarily affect healthy tenants?

### Q37.6 [S] — Cancellation Across Service Boundaries

**How should cancellation propagate from an incoming request through application code to downstream calls?**

- How would you pass cancellation tokens through async methods and supported HTTP, database, or messaging APIs?
- What resources and operations should stop when the caller cancels?
- Why should cancellation of a request not automatically cancel durable background work that the system has already accepted?
- How would you distinguish caller cancellation from an internal timeout and ensure cleanup or compensating actions still occur?

### Q37.7 [S] (Scenario) — Recovering a Partially Completed Saga

A long-running saga completes three of five steps, then a later step fails.

**What recovery strategies would you consider, and how would you bring the business process back to a valid state?**

- When is compensating action appropriate, and when should the process use forward recovery or manual intervention?
- Why must saga steps, retries, and compensations be designed for idempotency?
- How would you persist progress, handle duplicate messages, and recover after a service restart?
- What trade-offs exist between orchestration and choreography for this workflow?

### Q37.8 [S] (Scenario) — Lost Updates and Optimistic Concurrency

Two requests read the same database row, modify it independently, and write their results. The second silently overwrites the first.

**How would optimistic concurrency prevent the lost update, and what should the application do when a conflict occurs?**

- How does a row version, concurrency token, or conditional update detect that the stored state has changed?
- Should the application automatically retry, re-read and merge, or return a conflict to the caller?
- When might pessimistic locking be preferable, and what costs can it introduce?
- How would you test concurrent updates and ensure that no successful request silently discards another update?

---

## 38. Security

### Q38.1 [M] — Integer Overflow as a Security Risk

**When can integer overflow become a security vulnerability rather than merely a correctness bug?**

- How can overflow in length calculations, allocation sizes, offsets, or bounds checks lead to unsafe behavior?
- When are `checked` arithmetic and explicit range validation appropriate?
- Why does checked arithmetic not automatically protect every conversion, custom operation, or downstream API?
- How would you test arithmetic involving untrusted input and extreme values?

### Q38.2 [S] — Timing-Safe Secret Comparison

**What is a timing attack, and how should code compare cryptographic secrets without leaking information through early-exit comparison behavior?**

- Why can ordinary equality checks reveal information about how much of a secret matched?
- When would you use `CryptographicOperations.FixedTimeEquals`, and what input representation and length considerations remain?
- Why should encoding, normalization, and validation rules be established before performing the comparison?
- How would you avoid assuming that a fixed-time comparison alone makes the entire authentication path timing-safe?

### Q38.3 [S] (Scenario) — Unsafe Deserialization

An attacker submits a crafted payload, and the service deserializes it in a way that allows an attacker-controlled object graph or behavior to cause serious harm.

**What design choices can make this possible, and how would you deserialize untrusted input safely?**

- Why is unrestricted type-name-based or polymorphic deserialization dangerous?
- What risks are associated with `BinaryFormatter`, and why is switching to a different serializer not sufficient unless the input contract and type handling are also designed safely?
- How would you enforce an allowlist of permitted types, validate input, limit payload size and depth, and reject unexpected data?
- How would you audit an existing application and its dependencies for unsafe deserialization paths?

### Q38.4 [S] — Runtime Type Resolution from Untrusted Input

**What security risks arise when an application resolves and invokes types or methods using names supplied by a caller?**

- How can unrestricted type resolution expose unintended operations or increase the attack surface?
- Why are allowlisted operations or explicit dispatch usually safer than arbitrary reflection based on input?
- How would you validate the permitted type, method, arguments, and caller authorization?
- How do trimming and Native AOT constraints affect reflection-based designs?

### Q38.5 [S] (Scenario) — Personally Identifiable Information in Logs

A compliance audit finds user email addresses in application logs and exception data from third-party libraries.

**How would you trace, prevent, and remediate the disclosure?**

- How would you identify PII entering through structured properties, message templates, exception details, request bodies, and dependency logs?
- Where should redaction or data minimization occur, and why is a logging sink filter alone insufficient?
- How would you handle logs already stored in aggregators, backups, and downstream security tools?
- How would you balance incident investigation, retention requirements, access controls, and deletion obligations?

### Q38.6 [S] — Secret Material in Memory

**How would you minimize the exposure and lifetime of cryptographic secrets in a managed .NET application?**

- Why can immutable strings and garbage-collected memory make reliable zeroization difficult?
- When are short-lived byte buffers, spans, or `CryptographicOperations.ZeroMemory` useful, and what limitations remain?
- How would you prevent secret duplication through logging, exception messages, diagnostics, and unnecessary object retention?
- Why must in-memory handling be combined with secure storage, access control, rotation, and minimizing the time secrets remain available?

### Q38.7 [L] — Practical Security Review

**What security checks would you require in everyday code review, and how would you make the list practical enough that teams consistently apply it?**

- How would you review authorization, input validation, secret handling, safe deserialization, cryptographic operations, and sensitive logging?
- Which checks should be automated through analyzers, dependency scanning, secret scanning, or security tests?
- When is a threat model or specialist review required?
- How would you track findings and verify that security fixes address the underlying risk rather than suppressing the warning?

---

## 39. Modernization & Migration

### Q39.1 [S] (Scenario) — Migrating from .NET Framework

A core service running on .NET Framework must move to modern .NET, but it has legacy libraries, deployment constraints, and limited tolerance for downtime.

**What would you assess before changing the code, and how would you sequence the migration so the service can continue shipping?**

- How would you inventory frameworks, APIs, third-party packages, operating-system dependencies, hosting assumptions, and deployment requirements?
- Which compatibility tools, tests, and representative workloads would help identify blockers early?
- How would you decide between direct migration, multi-targeting, adapters, dependency replacement, or staged extraction?
- How would you structure deployment, rollback, observability, and performance verification?

### Q39.2 [L] (Scenario) — Incremental Async Modernization

Leadership wants synchronous code converted to asynchronous code without a large rewrite.

**How would you stage the migration to improve scalability while preserving correctness and delivery speed?**

- How would you identify the main blocking boundaries and prioritize true asynchronous I/O APIs?
- How would you avoid sync-over-async and prevent `Task.Run` from becoming a superficial substitute for asynchronous I/O?
- How would you migrate through explicit seams while maintaining cancellation, timeout, exception, and resource-disposal behavior?
- How would you measure progress through throughput, latency, thread-pool behavior, and failure rates?

### Q39.3 [L] (Scenario) — Rolling Out an Analyzer Across Many Projects

A new analyzer reports thousands of existing violations across your solution.

**How would you introduce the analyzer so code quality improves without blocking every team's delivery?**

- How would you establish a baseline and distinguish legacy violations from newly introduced ones?
- When would you begin with informational messages, warnings, or errors?
- How would you enforce clean new code while teams remediate existing violations incrementally?
- How would you govern suppressions, assign ownership, measure reduction, and avoid making the baseline permanent?

### Q39.4 [L] (Scenario) — Modernizing a Deep Inheritance Hierarchy

A subsystem has a deep inheritance hierarchy that teams are afraid to change because behavior is distributed across multiple base and derived classes.

**How would you modernize it incrementally without a big-bang rewrite?**

- How would you establish characterization tests to document current behavior before refactoring?
- Which responsibilities would you move into composition, interfaces, smaller domain types, or explicit state handling?
- When would modern records or pattern matching help, and when would they be inappropriate replacements for behavioral polymorphism?
- How would you migrate callers gradually while avoiding a new abstraction that merely reproduces the original complexity?

### Q39.5 [A] (Scenario) — Sustained Legacy Modernization

A large legacy codebase needs ongoing modernization, but the business cannot pause feature delivery.

**How would you structure a multi-quarter modernization program so progress compounds rather than repeatedly stalling?**

- How would you prioritize work based on delivery friction, reliability, security exposure, operational cost, and business risk?
- How would you use incremental replacement, strangler patterns, adapters, and explicit boundaries to reduce migration risk?
- How would you reserve capacity for modernization while maintaining delivery commitments?
- Which outcome measures would demonstrate improvement in lead time, failure rates, maintainability, and operating cost?

---

## 40. Engineering & Architecture Governance

### Q40.1 [S] — Dependency Direction

**What does dependency direction mean in layered or hexagonal architecture, and how would you enforce it in a real solution?**

- How should references flow between domain, application, infrastructure, and interface layers?
- How can dependency inversion allow implementations to depend on abstractions owned by higher-level policy?
- How would you prevent new project references from gradually reversing the intended dependency direction?
- What trade-offs arise when enforcing architecture rules across a large legacy solution?

### Q40.2 [S] — Architecture Tests in CI

**How would you write an architecture test that fails the build when a forbidden dependency is introduced?**

- What project-reference, namespace, assembly, or type-level rules would you validate?
- When would you use a dedicated architecture-testing library, custom Roslyn analyzer, or build validation?
- How would you keep the tests resistant to false positives while ensuring violations cannot be bypassed accidentally?
- How would you handle legitimate exceptions and prevent them from becoming permanent loopholes?

### Q40.3 [L] — Shared Library vs. Service Boundary

**When should two teams share code through a library, and when should the capability become a separately deployed service?**

- How do deployment coupling, runtime coupling, latency, consistency, ownership, and failure isolation influence the choice?
- Which types of shared functionality are reasonable to package as a library, and which should remain behind a service contract?
- How would you avoid introducing a distributed system merely to eliminate code duplication?
- What costs arise when a library becomes a common dependency that every team must upgrade together?

### Q40.4 [L] — Readability vs. Performance

**How would you resolve a genuine conflict between code readability and measured performance?**

- What evidence should establish that the performance concern matters to users or operational objectives?
- How would you compare a straightforward implementation with a more complex optimization?
- Who should approve the trade-off, and how would you document the reason and its performance target?
- How would you prevent low-value micro-optimizations from accumulating as permanent maintenance costs?

### Q40.5 [L] — Shared Platform Guidance vs. Team Autonomy

**How would you decide which engineering decisions should become shared platform guidance and which should remain with individual teams?**

- Which capabilities benefit from standardization, such as security, observability, deployment, and resilience?
- How would you provide a paved road without forcing every application into the same design regardless of context?
- What process would allow teams to request justified exceptions?
- How would you detect when shared guidance has become an unnecessary constraint or has fallen behind the platform's needs?

### Q40.6 [A] — Choosing a Programming Paradigm

**How would you decide whether a subsystem should use object-oriented, functional, or data-oriented design, and when would you deliberately combine them?**

- How do state ownership, behavior variation, data transformation, performance, and testability influence the decision?
- Which problems are naturally expressed through immutable transformations, polymorphism, or explicit data layouts?
- How would you avoid applying a paradigm mechanically rather than solving the actual problem?
- How would you explain the choice to other teams and preserve consistency where several approaches are reasonable?

### Q40.7 [A] — Measuring Maintainability

**How would you measure maintainability using evidence that reflects engineering reality rather than vanity metrics?**

- Which delivery and reliability indicators might help, such as change lead time, change-failure rate, recovery time, and recurring defect patterns?
- How could code complexity, dependency structure, test effectiveness, and developer feedback complement delivery metrics?
- Why are line counts, coverage percentages, and code-churn metrics insufficient on their own?
- How would you detect whether a metric is improving the system or merely encouraging teams to optimize the measurement?

---

## 41. Code Reading & Debugging

For each question, explain the observed behavior, identify the underlying language or runtime mechanism, propose a correct solution, and discuss when the issue would matter in production.

### Q41.1 [S] — Modifying a Collection During Enumeration

**What happens when this code runs, why is the approach unsafe, and how would you remove the negative values correctly?**

```csharp id="hj7b2g"
foreach (var x in list)
{
    if (x < 0)
    {
        list.Remove(x);
    }
}
```

- Why can modifying a `List<T>` invalidate its enumerator?
- How would you rewrite the code using a backward loop, `RemoveAll`, or a filtered replacement collection?
- Which approach would you choose if removal order, performance, or side effects mattered?

### Q41.2 [S] — Non-Atomic Check-Then-Act

**What is wrong with this pattern, and how would the fix differ for a regular `Dictionary<TKey, TValue>` and a `ConcurrentDictionary<TKey, TValue>`?**

```csharp id="6jg0cg"
if (!dict.ContainsKey(key))
{
    dict[key] = Compute(key);
}
```

- Why is the combined check and update not atomic?
- What additional problems arise if multiple threads access a regular `Dictionary<TKey, TValue>` without synchronization?
- How would you use an atomic dictionary API, and why might its value factory still execute more than once?
- What would you use when duplicate computation is unacceptable?

### Q41.3 [M–S] — Rethrowing Exceptions

**What is the subtle problem with this exception-handling code, and how would you correct it?**

```csharp id="x8p3fd"
try
{
    F();
}
catch (Exception ex)
{
    throw ex;
}
```

- How does `throw ex;` affect the stack trace compared with `throw;`?
- When does catching and rethrowing add useful information, and when should the catch block be removed?
- How would you preserve the original diagnostic context when an exception must cross a layer boundary?

### Q41.4 [S] — Exceptions from `async void` Event Handlers

**What happens when this asynchronous event handler throws after its first incomplete `await`, and who can observe the failure?**

```csharp id="4f7p5a"
button.Click += async (sender, args) =>
{
    await DoWorkAsync();
    throw new Exception("Failed");
};
```

- Why does the event publisher have no returned `Task` to await?
- How can an exception thrown after the `await` escape through the captured synchronization context or become an unhandled application exception?
- How would you handle errors explicitly and manage completion when the event contract requires `void`?

### Q41.5 [S] — Resource Lifetime in an Iterator

**Does this code leak the file reader when the caller requests only the first line, and what resource-lifetime guarantees does the language provide?**

```csharp id="m8q3vt"
IEnumerable<string> ReadLines(string path)
{
    using var reader = new StreamReader(path);

    while (!reader.EndOfStream)
    {
        var line = reader.ReadLine();

        if (line is null)
        {
            yield break;
        }

        yield return line;
    }
}

var first = ReadLines("f.txt").First();
```

- Why does `First()` dispose the enumerator when it finishes, and how does the iterator's generated cleanup dispose the reader?
- What happens if a caller manually obtains the enumerator and fails to dispose it after early termination?
- How would you document the resource lifetime and test both complete and partial enumeration?

### Q41.6 [S] — Configuration Read Once at Construction

**This service reads configuration during construction. Why might this be incorrect if the URL is expected to change at runtime, and how would you redesign it?**

```csharp id="z5p9rg"
public sealed class Service
{
    private readonly string? _url;

    public Service(IConfiguration configuration)
    {
        _url = configuration["Url"];
    }
}
```

- Why does storing the value in a field capture the value observed at construction rather than automatically tracking later configuration changes?
- When would a strongly typed options object be preferable to reading string keys directly?
- When would `IOptionsMonitor<T>` be appropriate, and how would you avoid inconsistent behavior while a new configuration value is being applied?
- Why is reading configuration once not inherently wrong when the setting is intentionally fixed for the service's lifetime?

### Q41.7 [S] — Captive Dependency in DI

**What is the lifetime bug in this registration when `Service` constructor-injects both `Cache` and `RequestContext`?**

```csharp id="q0f8mv"
services.AddSingleton<Cache>();
services.AddScoped<RequestContext>();
services.AddSingleton<Service>();
```

- Why can the singleton retain a scoped instance beyond the intended request lifetime?
- How would scope validation detect the dependency when it is enabled?
- How would you redesign the service if it genuinely needs scoped work for each operation?
- Why is changing every dependency to a singleton not a valid general solution?

### Q41.8 [S] — Reflection Based on Untrusted Input

**What risks exist in this runtime type-resolution code, and how would you make the behavior safer and more compatible with trimming or Native AOT?**

```csharp id="b9t1cw"
var type = Type.GetType(name);
var method = type?.GetMethod("Run");

if (type is not null && method is not null)
{
    method.Invoke(instance, null);
}
```

- Why is unrestricted type or method selection based on user input dangerous?
- What errors can arise from ambiguous overloads, incompatible target objects, missing arguments, or invocation failures?
- How would an explicit allowlist or command registry reduce the risk?
- How would you preserve the required metadata and verify compatibility if reflection remains necessary?

### Q41.9 [S] — Unbounded `stackalloc`

**What is wrong with using externally controlled input length as the stack allocation size, and how would you redesign this code?**

```csharp id="2a7p9k"
Span<byte> buffer = stackalloc byte[input.Length];
```

- Why can a large input length cause stack exhaustion?
- How would the risk change if the `stackalloc` occurs repeatedly inside a loop?
- When would you use a fixed bounded stack buffer, a managed array, or `ArrayPool<T>` instead?
- How would you establish size limits and preserve correctness for inputs larger than the chosen buffer?

### Q41.10 [S] — Hiding vs. Overriding

**What does this code print, and why does using `new` instead of `override` change the behavior?**

```csharp id="g6b3kv"
class A
{
    public virtual void M() => Console.WriteLine("A");
}

class B : A
{
    public new void M() => Console.WriteLine("B");
}

A a = new B();
a.M();
```

- How does virtual dispatch work through a base-class reference?
- Why does the derived method hide rather than override the virtual base method?
- What would change if `B.M()` were declared with `override`?
- What maintainability risks arise when a method is hidden unintentionally?

### Q41.11 [S] — Captured Loop Variable

**What does this code print, why, and what is the standard fix?**

```csharp id="c6t8nw"
var actions = new List<Action>();

for (int i = 0; i < 3; i++)
{
    actions.Add(() => Console.WriteLine(i));
}

foreach (var action in actions)
{
    action();
}
```

- How does each lambda capture the same `for` loop variable?
- What minimal change makes the actions print `0`, `1`, and `2`?
- How does variable capture differ for a `foreach` iteration variable in modern C#?

### Q41.12 [S] — Mutable Equality Key

**A class validates its `Name` property against null, but its equality and hash code also depend on `Name`. What can still go wrong when an instance is used as a dictionary key?**

```csharp id="w3j1an"
public string Name
{
    get => _name;
    set => _name = value ?? throw new ArgumentNullException(nameof(value));
}
```

- Why does null validation not prevent a non-null `Name` from changing after the object becomes a dictionary key?
- How can mutation of equality-relevant state make a key unreachable through normal lookups?
- How would you redesign the type using immutability, stable identity, or a separate immutable key?

### Q41.13 [S] — Record Equality with Collection Members

**Do these two records compare equal, and what does the result imply when they are used as dictionary keys?**

```csharp id="b0g4ps"
record Order(Guid Id, IReadOnlyList<Line> Lines);

var a = new Order(id, new List<Line> { l1 });
var b = new Order(id, new List<Line> { l1 });

Console.WriteLine(a == b);
```

- Why does the record's synthesized equality compare the `Lines` members using the collection's equality behavior rather than automatically comparing their elements?
- Why can the two records compare unequal even when both lists contain the same element reference?
- How would you implement structural equality and a matching hash code if sequence-based value semantics were required?
- What additional risks arise if the collection can mutate after the record is used as a key?

### Q41.14 [S] — Wrapping Synchronous Work in `Task.Run`

**This method runs on every request. When is wrapping synchronous work in `Task.Run` justified, and when can it reduce server scalability?**

```csharp id="y2n0ac"
public Task<Result> ProcessAsync(Order order)
{
    return Task.Run(() => HeavySyncWork(order));
}
```

- Why does `Task.Run` not make `HeavySyncWork` inherently asynchronous?
- When might offloading CPU-bound work improve responsiveness, and why might it add unnecessary thread-pool scheduling in a server application?
- How would you decide whether to retain the synchronous method, offload work, or redesign the operation?
- What metrics and load tests would show whether the current approach is limiting throughput?

### Q41.15 [S] — Semaphore Leak and Unobserved Tasks

**Trace what happens in this loop. Why can it stop progressing, and what happens to failures from the unawaited tasks?**

```csharp id="d3q5kv"
var semaphore = new SemaphoreSlim(10);

foreach (var item in items)
{
    await semaphore.WaitAsync();
    _ = ProcessAsync(item);
}
```

- Why can the loop block permanently after consuming all permits when no code releases them?
- Why does discarding the task returned by `ProcessAsync` make failures and completion difficult to manage?
- How would you release permits in `finally`, retain and await the tasks, and bound concurrency without creating an unbounded list of pending work?
- When would a bounded `Channel<T>` or `Parallel.ForEachAsync` provide a clearer design?

### Q41.16 [S] — `HttpClient` Lifetime

**What are the problems with creating and disposing a new `HttpClient` for every request, and how does that differ from keeping a client forever without connection-lifetime management?**

```csharp id="s4j7qd"
public async Task<string> GetAsync()
{
    using var client = new HttpClient();
    return await client.GetStringAsync(_url);
}
```

- Why can repeatedly creating clients and their connection pools contribute to socket exhaustion and connection churn?
- Why can a long-lived client fail to observe DNS changes promptly if its connections are never recycled?
- How would you use `IHttpClientFactory` or a long-lived client configured with an appropriate `PooledConnectionLifetime`?
- How would you choose between these patterns for a typed client, a singleton service, and an application that needs different client configurations?



---

# 42. Scenario-Based Interviews

These scenarios are designed for 20–40 minute interview discussions. Each begins with a realistic engineering problem and uses focused discussion points to explore diagnosis, technical trade-offs, corrective action, and prevention.

### Q42.1 [S] (Scenario) — Record Equality and Collection Members

A `HashSet<Order>` is supposed to deduplicate orders, but records containing logically identical data are treated as distinct. `Order` is a record with an `IReadOnlyList<OrderLine>` member.

**How would you investigate the equality behavior and redesign the type to provide the intended deduplication semantics?**

- How does synthesized record equality treat the list member, and why does `IReadOnlyList<T>` not guarantee structural equality?
- Should two orders compare equal when their lines contain the same values in different orders? How would that decision affect both `Equals` and `GetHashCode`?
- What happens if an order is mutated after being inserted into a `HashSet<Order>` or used as a dictionary key?
- How would you design immutable order data, collection-aware equality, and matching hashing so that the intended behavior is enforced consistently?

### Q42.2 [S] (Scenario) — Diagnosing a Hung ASP.NET Core Service

An ASP.NET Core service hangs under load. CPU usage is low, no exceptions are logged, and code review has identified several `.Result` and `.Wait()` calls.

**How would you determine whether the problem is a deadlock, thread-pool starvation, blocked I/O, or another bottleneck, and how would you fix it?**

- Why does blocking on asynchronous work frequently cause thread-pool starvation in ASP.NET Core, even though the classic ASP.NET synchronization-context deadlock is generally not present?
- What would you examine in a process dump, including thread stacks, blocked operations, thread-pool workers, and lock ownership?
- How would you identify the original blocking call when its impact appears in unrelated requests?
- How would you prevent recurrence through code-review standards, analyzers, asynchronous API design, and production diagnostics?

### Q42.3 [S] (Scenario) — Unbounded Message Processing

A consumer starts an unbounded task for every incoming message. Each task calls a downstream API. During a traffic burst, the API returns `429` responses, then begins timing out, and eventually the consumer runs out of memory.

**Diagnose the failure chain and redesign the consumer for bounded concurrency, backpressure, and controlled recovery.**

- How would you limit concurrent operations, and how would you choose a limit based on downstream capacity, quotas, latency, and resource usage?
- How would you respond differently to rate limiting, transient outages, and sustained slowdowns? When should the consumer honor `Retry-After`?
- How would you bound queued work, retries, and total processing time without losing accepted messages?
- If ordering matters for a particular entity, how would you serialize that entity's operations while allowing different entities to process concurrently?
- How would you test burst traffic, extended outages, slow downstream responses, cancellation, and consumer restarts?

### Q42.4 [S] (Scenario) — Diagnosing Allocation Pressure in a Pricing Path

A pricing method runs on every request over a few thousand items. Profiling shows that garbage collection consumes approximately 20% of request-processing time, and the method uses LINQ queries and lambdas.

**How would you identify the actual allocation sources and optimize the hot path without sacrificing maintainability?**

- Which allocation profiles and traces would you use to distinguish iterator and delegate allocations from intermediate collections, boxing, closures, and repeated materialization?
- If LINQ iterator allocations are significant, when would you simplify the query, fuse operations into a loop, or materialize results?
- If closures are responsible, how would you determine whether removing captures or reusing delegates is worthwhile, and what readability cost would you accept?
- If allocations fall substantially but GC time barely changes, what other causes would you investigate, including long-lived retention, large objects, CPU time outside GC, and misleading measurements?
- How would you establish representative benchmarks and CI regression checks to keep the optimization from being lost?

### Q42.5 [S] (Scenario) — Zero-Copy Parsing Across an Async Boundary

A zero-copy parser uses `ReadOnlySpan<byte>` to process incoming data. The parser now needs to call an asynchronous API in the middle of parsing, and the compiler rejects keeping the span in use across the `await`.

**Why does this restriction exist, and how would you redesign the parser while minimizing copying?**

- How do the lifetime restrictions on `Span<T>` and other `ref struct` values relate to asynchronous state machines?
- How would you choose between parsing synchronously before `await`, retaining suitable data in `Memory<T>`, copying a small portion of the input, and using `System.IO.Pipelines`?
- What is `ReadOnlySequence<T>`, and why must a parser not assume that its data is stored in one contiguous segment?
- When using `PipeReader`, what do the consumed and examined positions mean, and what can go wrong if `AdvanceTo` is called incorrectly?
- How would you verify correctness under partial input, multiple segments, buffer reuse, cancellation, and large payloads?

### Q42.6 [S] (Scenario) — Mutable Structs and Collection Copies

A mutable struct is stored in a `List<T>`. Code invokes a mutating instance method on an element, but the updated value is not reflected in the list.

**Explain the behavior, show how to make the update persist, and determine whether a mutable struct is the right design.**

- Why does the `List<T>` indexer return a value rather than a writable reference to its internal element?
- How can a mutating method operate on a temporary copy, while assignments directly to a member of an indexer result can instead produce a compiler error?
- How would you copy the element to a local variable, mutate it, and assign it back to the list?
- What is a defensive copy, when can the compiler introduce one, and how would you verify its performance impact?
- If the type is genuinely performance-critical, when would you choose an immutable struct, a reference type, or a different data-oriented representation?

### Q42.7 [S] (Scenario) — Memory Retention Through Event Subscriptions

A singleton publishes an event. Transient services subscribe using lambdas in their constructors. After several days, memory usage reaches several gigabytes and the event's invocation list contains tens of thousands of handlers.

**Walk through the retention mechanism, confirm it with diagnostics, and redesign subscription management around explicit lifetimes.**

- How can a long-lived publisher retain a short-lived subscriber through a delegate target or captured closure?
- How would you use a memory dump, GC-root paths, and delegate references to confirm the actual retention chain?
- Why may recreating a similar lambda during unsubscription fail to remove the original handler?
- How would you use a retained delegate, named handler, or disposable subscription token to make unsubscription reliable?
- What publisher or subscription architecture would bound retention by design, and what trade-offs would you consider for scoped publishers, explicit ownership, or weak-event patterns?

### Q42.8 [S] (Scenario) — Recurring Jobs and Daylight-Saving Transitions

A billing job is scheduled at a customer's local wall-clock time. In time zones where the scheduled time falls within a daylight-saving overlap, it runs twice; in time zones where it falls within a daylight-saving gap, it does not run at the expected time.

**How would you design the scheduling model, make executions safe to repeat, and test the edge cases?**

- Why must the schedule preserve the customer's time-zone identity and local-time intent rather than only a UTC offset?
- What explicit policy would you define for ambiguous local times and nonexistent local times?
- How would you make billing idempotent so that retries, duplicate scheduler invocations, or overlapping executions do not charge a customer twice?
- How would you test daylight-saving transitions deterministically without waiting for a real calendar transition?
- What happens when a government changes time-zone rules after deployment, and how would your scheduler adapt to updated time-zone data?

### Q42.9 [S] (Scenario) — Evolving a Public Method Safely

A widely used public method has five optional parameters. Consumers pass arguments positionally, and inserting another parameter has caused compilation or overload-resolution problems. The method also lacks cancellation support.

**Diagnose the API-design problem and propose a migration path that preserves existing consumers while improving the contract.**

- Why can replacing an existing method signature with a version that includes another optional parameter break binary compatibility?
- How would you introduce cancellation support without removing the original signature or inadvertently creating ambiguous overloads?
- When would a dedicated options type be preferable to additional optional parameters?
- How would you deprecate the old method, communicate migration guidance, and support consumers that cannot migrate for a year?
- How would you test source compatibility, binary compatibility, overload resolution, and cancellation behavior before shipping?

### Q42.10 [L–A] (Scenario) — A Failed Nullable Reference Type Migration

A 150-project solution previously attempted to enable nullable reference types. The migration stalled because developers added `!` throughout the codebase to suppress compiler warnings.

**How would you plan and govern a migration that improves correctness rather than merely silencing the compiler?**

- Why might annotations be introduced separately from warnings, and how would you sequence projects based on their dependency graph rather than blindly choosing a project order?
- How would you annotate foundational libraries and public API contracts so that consumers receive useful nullability information?
- How would you isolate unannotated third-party dependencies behind validated wrappers or adapters?
- How would you prevent new `!` operators and suppressions from accumulating through code-review policies, analyzer rules, and CI enforcement?
- Which indicators would demonstrate that null-related defects have actually fallen, rather than just the warning count?

### Q42.11 [S] (Scenario) — Duplicate Initialization in a Shared Cache

A shared in-memory cache uses check-then-act logic. Two threads observe the same missing key and both execute an expensive computation.

**How would you fix the race, and how would you choose between different synchronization strategies?**

- Why does a check followed by an update not constitute an atomic operation?
- Why can `ConcurrentDictionary.GetOrAdd` invoke its value factory more than once, even though only one value becomes the stored entry?
- How could storing `Lazy<T>` values with `LazyThreadSafetyMode.ExecutionAndPublication` prevent multiple callers from executing the stored lazy value's initialization?
- When would a lock, per-key synchronization, immutable snapshots, or partitioned caching be more appropriate?
- What does exactly-once initialization mean within a single process, and how would your design differ if initialization must remain safe across process crashes or multiple service instances?

### Q42.12 [S] (Scenario) — Migrating a Reflection-Heavy Library to Native AOT

A reflection-heavy library must support Native AOT, and several operations fail or lose required metadata under trimming.

**How would you identify incompatible reflection paths and migrate the library while preserving required functionality?**

- What is the difference between a trimming problem caused by removed metadata and a Native AOT limitation involving runtime code generation or other dynamic behavior?
- How would you use trim warnings, publish diagnostics, and targeted tests to identify the failing call paths?
- When is `[DynamicallyAccessedMembers]` sufficient to preserve statically identifiable members, and when would source generation or an architectural change be more appropriate?
- How would you configure CI to publish and test the actual trimmed or Native AOT artifact rather than merely compile the project?
- If some consumers still need a reflection-based path, how would you expose it without compromising the compatibility and correctness of the AOT-supported path?

### Q42.13 [L] (Scenario) — Exception Noise and Alert Fatigue

A service logs every caught exception at error level, including expected validation failures. The alerts have become noisy, and on-call engineers overlook a real incident.

**How would you restructure error handling, logging, and alerting so genuine failures remain visible?**

- Which failures should be represented as result types or ordinary validation outcomes rather than exceptions, and where should unexpected failures still use exceptions?
- Where should exceptions be logged across application layers, and how would you avoid duplicate logs for the same failure?
- How do exception filters, `throw;`, and deliberate exception translation affect diagnosis and stack-trace preservation?
- What rules would you establish for severity, structured fields, sensitive data, and alert creation?
- How would you enforce the policy through shared libraries, analyzers, code review, and tests without preventing legitimate exceptions from being recorded?

### Q42.14 [S] (Scenario) — Captive Dependency in Dependency Injection

A singleton service depends on a scoped service. The application works in development, but production behavior shows stale request data leaking across requests.

**Explain the captive dependency, diagnose why it occurs, and redesign the dependency graph.**

- How can a singleton retain a scoped instance beyond its intended request lifetime?
- How would you enable scope validation and ensure the problem is detected during application startup or testing?
- When is `IServiceScopeFactory` appropriate for a singleton that must perform scoped work?
- How would you create, use, and dispose the scope safely for each operation?
- What are the costs and risks of this pattern, and when would separating the operation into a distinct scoped workflow be clearer?

### Q42.15 [S] (Scenario) — Retry Storm During a Downstream Outage

A downstream service experiences a 30-second outage. All clients retry immediately when failures occur; the downstream recovers briefly, receives another synchronized burst, and fails again.

**Design retry behavior that supports recovery instead of amplifying the outage.**

- How do exponential backoff and jitter reduce synchronized retries, and why is jitter usually important in a distributed fleet?
- How would you bound retry count, total retry time, and the overall request deadline?
- When should clients respect `Retry-After`, use a circuit breaker, or apply a concurrency limit?
- Which failures are transient enough to retry, and how would you avoid retrying permanent failures or non-idempotent operations unsafely?
- How would you test the policy under simultaneous failures, partial recovery, rate limiting, and sustained downstream degradation?

### Q42.16 [S] (Scenario) — Broken Distributed Trace Propagation

Distributed traces stop at service B, while service C appears as a separate trace even though the request should connect the services.

**How would you diagnose and fix trace-context propagation across synchronous requests, asynchronous work, and fire-and-forget processing?**

- How does trace context propagate across HTTP requests, messaging boundaries, and ordinary asynchronous execution?
- How can missing instrumentation, custom transports, context suppression, or detached background work break the causal relationship?
- When should background work continue an existing trace, create a new trace linked to the original, or be treated as independent?
- How would you preserve correlation without accidentally retaining request-specific state or sensitive information?
- How would you test propagation end to end and confirm that traces remain correctly correlated across service boundaries?

### Q42.17 [L] (Scenario) — PII Leakage Through Logs

A compliance audit finds user email addresses in application log messages and in exception data produced by third-party libraries.

**How would you identify the sources, prevent further disclosure, and manage logs that already contain PII?**

- How would you find PII originating from message templates, structured properties, request data, exception messages, and dependency logs?
- Why is redaction only at the final logging sink insufficient, and where should data minimization and redaction occur?
- How would you handle exception messages from libraries you cannot change without losing essential diagnostic information?
- What would you do about existing logs in aggregators, backups, exports, and downstream monitoring systems?
- How would you verify that access controls, retention policies, audit requirements, and deletion procedures are consistently applied?

### Q42.18 [S] (Scenario) — Cross-Tenant Cache Leakage

A shared in-memory cache occasionally returns one tenant's data to another. The code conceptually treats the data as tenant-scoped, but the cache key does not include tenant identity.

**How would you correct the cache design and prevent cross-tenant leakage structurally?**

- How would you redesign cache keys so tenant identity is an explicit, unavoidable part of the lookup contract?
- Could a dedicated `TenantCacheKey` type or tenant-aware cache abstraction reduce the risk of accidental omission?
- Why must cache-key partitioning complement, rather than replace, authorization checks?
- How would you handle tenant changes, shared global data, background operations, and cache invalidation?
- What integration, isolation, and adversarial tests would verify that one tenant cannot observe another tenant's data?

### Q42.19 [S] (Scenario) — Concurrent Database Updates

Two requests read the same database row, modify different fields, and write their changes. One update silently overwrites the other.

**How would optimistic concurrency control prevent the lost update, and how should the application respond to a conflict?**

- How does a row version, concurrency token, or conditional update detect that the row has changed?
- When should the application re-read and merge, retry the operation, or return a conflict to the caller?
- When would pessimistic locking be preferable, and what contention, blocking, and deadlock risks would it introduce?
- How would you test overlapping updates and verify that successful operations do not silently lose another request's changes?

### Q42.20 [S] (Scenario) — Circuit Breaker Causing Cross-Tenant Failure

A global circuit breaker opens because of one tenant's failing traffic, causing requests from healthy tenants to fail as well.

**How would you redesign failure isolation without creating unbounded breaker state?**

- How would you distinguish a shared downstream outage from tenant-specific throttling, invalid requests, or quota exhaustion?
- When should protection be applied at a shared downstream level versus a tenant-specific rate limit or bulkhead?
- What are the memory, configuration, observability, and lifecycle costs of maintaining one breaker per tenant?
- How would you prevent a persistently failing tenant from monopolizing shared capacity while keeping healthy tenants operational?
- How would you test isolation during both tenant-specific faults and genuine shared-dependency outages?

### Q42.21 [S] (Scenario) — Unsafe Deserialization and Remote Code Execution

An attacker submits a crafted serialized payload, and investigation suggests the deserialization path allowed attacker-controlled object behavior to execute on the server.

**How could unsafe deserialization lead to remote code execution or other serious impact, and how would you secure the input boundary?**

- What makes unrestricted type-name-based or polymorphic deserialization dangerous?
- Why is it inaccurate to assume that every serializer executes attacker-controlled code by default, and how do dangerous serializer capabilities or configurations change the risk?
- What is the status of `BinaryFormatter` in modern .NET, and why should applications migrate away from it rather than re-enable its unsafe behavior?
- How would you constrain permitted types, validate payloads, limit resource consumption, and prevent attacker-controlled input from selecting arbitrary operations?
- How would you audit the existing codebase and its dependencies for this vulnerability class?

### Q42.22 [S] (Scenario) — Serialization Fails After Trimming

An application works in development but crashes at startup after trimming is enabled. A serializer can no longer discover a type or members that were previously found through reflection.

**How would you diagnose the missing metadata and make serialization work reliably under trimming and, where required, Native AOT?**

- How would you distinguish types or members removed by trimming from unsupported dynamic code generation?
- How would trim warnings and publish diagnostics help locate the unsafe reflection path?
- When would you use serializer source generation instead of preserving metadata through annotations or dependencies?
- How would you validate the published artifact in CI, including serialization, deserialization, and representative production payloads?
- If runtime discovery is genuinely required, how would you define and test the supported type set without silently depending on metadata that trimming may remove?

### Q42.23 [S] (Scenario) — Hosted-Service Shutdown and Duplicate Processing

A background hosted service keeps running after application shutdown begins. In-flight work is abandoned, and the next deployment causes some messages to be processed again.

**How would you design startup, readiness, cancellation, shutdown, and message completion so the worker recovers safely?**

- How should a hosted service respond to cancellation and the host's shutdown deadline?
- How would you stop accepting new work, drain active operations, and persist progress where appropriate?
- When should a message be acknowledged relative to committing its business effect?
- Why must message processing remain idempotent even when graceful shutdown is implemented correctly?
- How would you test graceful shutdown, forced termination, interrupted persistence, and restart recovery?

### Q42.24 [S] (Scenario) — Reusing a `ValueTask<T>`

A method returns `ValueTask<int>` backed by a cache or reusable asynchronous source. One caller awaits it twice, and the second consumption throws or produces unexpected behavior.

**Explain why reuse can be unsafe, distinguish the possible backing implementations, and decide whether `ValueTask<T>` is justified for this API.**

- Why can a `ValueTask<T>` backed by an ordinary `Task<T>` be consumed differently from one backed by a reusable `IValueTaskSource<T>`?
- What single-consumption restrictions can apply to source-backed operations?
- What must callers know about awaiting, converting to a task, caching, or passing the value task to other methods?
- When would the simpler `Task<T>` API be preferable despite potential allocation savings from `ValueTask<T>`?

### Q42.25 [S] (Scenario) — Hidden Thread-Pool Starvation from a Library

A library wraps a blocking call in `Task.Run`. Under load, thread-pool starvation appears in unrelated parts of the application.

**How would you identify the library as the source and determine whether internal use of `Task.Run` is justified?**

- Which runtime counters, traces, and thread-stack patterns would indicate thread-pool starvation?
- How would you connect blocked worker threads to calls inside the library or its dependencies?
- Why does `Task.Run` not convert blocking I/O into genuinely asynchronous I/O?
- When might `Task.Run` be useful for CPU-bound work or keeping a UI responsive, and why should reusable server-side libraries be cautious about selecting scheduling policy for their callers?
- What alternatives would you consider, including genuine asynchronous APIs, bounded workers, or explicit synchronous APIs?

### Q42.26 [S] (Scenario) — Leaked Semaphore Permits

A service's throughput degrades over hours and restarting it temporarily restores performance. A `SemaphoreSlim` used to bound concurrency is not released along one exception path.

**How would you confirm the permit leak, ensure every successful acquisition is paired with a release, and distinguish this problem from a managed-memory leak?**

- Why must release occur in `finally` after successful acquisition, and why must the code not release when `WaitAsync` throws before acquiring a permit?
- How can an error path, cancellation, or early return cause the release to be skipped?
- How would a dump reveal blocked waiters and their stacks, and what can `CurrentCount` tell you without proving the cause on its own?
- What instrumentation or tests would detect a permit leak before throughput collapses?
- How does a semaphore permit leak differ from a memory leak in terms of retained objects, blocked progress, and diagnostic evidence?

### Q42.27 [S] (Scenario) — Missing Correlation Context in Background Work

A correlation ID is set in middleware, but logs produced by some background work lack the expected identifier. Other background operations unexpectedly retain the originating request's context.

**How does `AsyncLocal<T>` and execution-context propagation work, and how would you design reliable correlation across request and background boundaries?**

- How does ambient context normally flow across `await` and ordinary task scheduling?
- Which patterns can suppress or bypass execution-context flow, and how can custom queues or detached work lose the intended context?
- Why is inheriting a request's ambient context not always appropriate for durable or long-running background work?
- When should correlation metadata be passed explicitly and when should the background operation create a new trace linked to the originating request?
- How would you test both missing propagation and accidental context retention?

### Q42.28 [S] (Scenario) — Circular Static Initialization

Two types have static constructors that access each other's static fields. Depending on the execution path, initialization exposes default values or application startup hangs.

**Explain how circular initialization can lead to partially initialized state or deadlock, and how you would redesign the dependency.**

- What can happen when one type accesses another type while initialization is still in progress on the same thread?
- How can two threads initializing different types and waiting on each other's initialization create a deadlock?
- What does `beforefieldinit` change about permitted initialization timing, and why is it not itself a general explanation for every circular-initialization problem?
- How would you investigate the issue and eliminate the cycle using explicit initialization, a single composition root, or carefully designed lazy initialization?

### Q42.29 [S] (Scenario) — Sensitive Data in Pooled Buffers

A pooled buffer occasionally causes a response to contain data from a previous request. Investigation points to a missing buffer reset, and some previous contents may include sensitive information.

**How would you correct buffer ownership and clearing, and when does this become a security vulnerability rather than only a correctness defect?**

- Why does `ArrayPool<T>.Rent` not guarantee that the returned array contains zeros?
- Which portions of the buffer must be initialized before reading, even when only part of the array is used?
- When should a buffer be cleared before it is returned, and when is `ArrayPool<T>.Return(array, clearArray: true)` appropriate?
- Why must a caller stop using the array after returning it, and what risks arise from double return or use after return?
- How would you test that one request can never expose another request's data, including after exceptions and early exits?

### Q42.30 [S] (Scenario) — Memory Pressure in a Constrained Container

A service runs well in development but approaches an out-of-memory failure inside a container with a 1 GB memory limit. GC activity is high, and the application allocates large buffers.

**How would you determine whether large-object allocation, fragmentation, high allocation churn, retained objects, native memory, or the container's memory limit is the main cause?**

- How would you compare managed heap size, allocation rate, LOH usage, GC pause time, process working set, and container memory measurements?
- How would you distinguish LOH fragmentation from genuine live-object growth or allocations outside the managed heap?
- When would buffer pooling, bounded buffering, reduced concurrency, or smaller allocations help, and when could pooling retain too much memory?
- How would you evaluate GC heap limits and collection behavior under the actual container constraints?
- What evidence would justify changing GC configuration rather than fixing the application's allocation or retention patterns?

### Q42.31 [S] (Scenario) — Remote Feature-Flag Evaluation on Every Request

A service calls a remote feature-flag provider on every request. Latency spikes under load, and updates must still become visible promptly for global and per-user flags.

**How would you redesign feature-flag evaluation, caching, and update propagation?**

- When would a local evaluation SDK or cached configuration snapshot be preferable to a remote call on every request?
- How would you choose refresh intervals, change notifications, stale-value behavior, and failure defaults?
- How would you handle user-specific evaluation context without accidentally sharing decisions between users or creating unbounded cache cardinality?
- How would you apply updates consistently when an operation depends on several related flags?
- What safeguards would you use when a flag controls security-sensitive or business-critical behavior?

### Q42.32 [S] (Scenario) — Liveness and Readiness Probes

A liveness probe checks the database. The database becomes slow, the orchestrator repeatedly restarts every pod, and the service becomes completely unavailable.

**What is wrong with the probe design, and how would you separate liveness, readiness, and startup checks to avoid a cascading failure?**

- What should liveness prove about the process, and why should a transient shared-dependency failure not automatically trigger restarts?
- What should readiness measure about the instance's ability to serve traffic, and why can marking every replica unready also create an outage?
- When is a startup probe useful, and how do probe timeouts and restart thresholds affect recovery?
- How would you use graceful degradation, dependency timeouts, circuit breakers, and cached responses where appropriate?
- How would you test probe behavior during a database slowdown, a process deadlock, a startup delay, and partial dependency recovery?

### Q42.33 [L–A] (Scenario) — An Unmaintained Dependency Blocks a Runtime Upgrade

A service is being upgraded from .NET 6 to .NET 10. Most dependencies have been updated, but one package has no compatible release and uses APIs that are unavailable or unsuitable on the new target.

**How would you decide whether to replace, fork, isolate, or temporarily retain this dependency, and how would you keep the upgrade shippable?**

- How would you establish which incompatibilities are compile-time API gaps, runtime behavior changes, unsupported platforms, or trimming/AOT limitations?
- What evidence would justify replacing the package rather than investing in a compatibility adapter or maintained fork?
- When would isolating the dependency behind a process, service, or narrow interface provide a useful migration boundary, and what operational costs would that add?
- How would you assess security posture, maintenance ownership, test coverage, licensing, and future upgrade risk for a forked package?
- How would you roll out the migration in stages, validate behavior under production-like workloads, and preserve a rollback path?

### Q42.34 [S] (Scenario) — An Allocation Optimization Worsens Tail Latency

A performance change reduces measured allocations substantially, but production p99 latency becomes worse after deployment. The change introduced pooled buffers and shared reusable state.

**How would you determine whether the optimization introduced contention, retained excessive memory, changed workload behavior, or moved the bottleneck elsewhere?**

- How would you compare throughput, p50/p95/p99 latency, allocation rate, GC pauses, lock contention, and buffer-pool behavior before and after the deployment?
- Why can lower allocation volume fail to improve GC time or end-to-end latency?
- How would you distinguish contention caused by pooling from a change in request concurrency or downstream queueing?
- What rollback, canary, or controlled-load strategy would you use to verify the suspected cause?
- How would you decide whether to revert the optimization, redesign it, or retain it with a documented performance trade-off?

