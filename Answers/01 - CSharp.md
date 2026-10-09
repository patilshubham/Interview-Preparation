# C# & .NET Technical Interview Preparation

Reviewed and standardized: 9 October 2026.

**Question markers:** 🔵 Main questions and scenario titles · 🟣 Follow-up questions. Answers and code retain their existing formatting.

## How to Use This Guide

- **Question headings:** Every original main question remains in its original section and order. Numbering is standardized as section.question. Original difficulty markers are retained where supplied; none are invented for earlier sections.
- **Answer first:** Read the interview-ready answer, then the explanation, examples, execution reasoning, follow-ups, edge cases, and trade-offs that apply to that question. Optional subsections are included when useful rather than padded with empty templates.
- **Revision:** Each topic has a 30-second section recap. Existing detailed answers and explanations remain; recaps do not replace them.
- **Debugging:** Section 41 preserves each original snippet and separates behavior, root cause, and corrected code.
- **Scenarios:** Section 42 preserves every scenario title, description, and follow-up question. Each follow-up now has an adjacent direct answer, followed by the detailed interview script and code.
- **Code context:** Examples are independent excerpts. Domain collaborators and framework imports are assumed unless explicitly declared. Deliberately invalid examples are labeled. The stable baseline is C# 14/.NET 10; earlier-version and preview distinctions are called out where relevant. Code received a static review, not a full compilation/integration-test run.
- **Markdown:** Native headings, lists, tables, and fenced code are used. Literal `&`, `<`, and `>` are retained rather than HTML-encoded. Sources are linked near relevant corrections, with no separate reference appendix.

## Table of Contents

- [1. Type System & Fundamentals](#1-type-system--fundamentals)
- [2. Variables, Constants & Initialization](#2-variables-constants--initialization)
- [3. Operators, Conversion & Overflow](#3-operators-conversion--overflow)
- [4. Control Flow & Pattern Matching](#4-control-flow--pattern-matching)
- [5. Methods & Parameters](#5-methods--parameters)
- [6. Classes, Structs & Object Model](#6-classes-structs--object-model)
- [7. Inheritance, Interfaces & Polymorphism](#7-inheritance-interfaces--polymorphism)
- [8. Encapsulation and Access](#8-encapsulation-and-access)
- [9. Properties and Fields](#9-properties-and-fields)
- [10. Constructors and Initialization](#10-constructors-and-initialization)
- [11. Equality, Hashing, and Comparison](#11-equality-hashing-and-comparison)
- [12. Records and Immutability](#12-records-and-immutability)
- [13. Generics](#13-generics)
- [14. Delegates, Lambdas, Closures, and Events](#14-delegates-lambdas-closures-and-events)
- [15. LINQ and Iterators](#15-linq-and-iterators)
- [16. Nullability](#16-nullability)
- [17. Tuples & Deconstruction](#17-tuples--deconstruction)
- [18. Strings & Culture](#18-strings--culture)
- [19. Collections](#19-collections)
- [20. Exceptions](#20-exceptions)
- [21. Disposal & Resource Ownership](#21-disposal--resource-ownership)
- [22. Async / Await](#22-async--await)
- [23. Concurrency](#23-concurrency)
- [24. Memory & GC](#24-memory--gc)
- [25. Performance & Benchmarking](#25-performance--benchmarking)
- [26. Reflection, Source Generation & AOT](#26-reflection-source-generation--aot)
- [27. Expression Trees & Dynamic](#27-expression-trees--dynamic)
- [28. Interop & Unsafe](#28-interop--unsafe)
- [29. Time](#29-time)
- [30. Serialization](#30-serialization)
- [31. Public API Design & Versioning](#31-public-api-design--versioning)
- [32. Language Versioning & Target Frameworks](#32-language-versioning--target-frameworks)
- [33. Domain Modeling](#33-domain-modeling)
- [34. Dependency Injection & Hosting](#34-dependency-injection--hosting)
- [35. Configuration](#35-configuration)
- [36. Observability & Production Debugging](#36-observability--production-debugging)
- [37. Distributed Patterns](#37-distributed-patterns)
- [38. Security](#38-security)
- [39. Modernization & Migration](#39-modernization--migration)
- [40. Engineering & Architecture Governance](#40-engineering--architecture-governance)
- [41. Code Reading & Debugging](#41-code-reading--debugging)
- [42. Real-World Scenario Scripts](#42-real-world-scenario-scripts)

---

## 1. Type System & Fundamentals

### 🔵 1.1 Difference between value types and reference types

#### Interview-ready answer

A **value-type variable contains its value directly**, whereas a **reference-type variable contains a reference to an object**. Assigning a value type normally copies the complete value, so the variables become independent. Assigning a reference type copies the reference, so both variables can point to the same object.

The key distinction is **copy behavior, representation, and identity**, not simply stack versus heap.

#### Brief explanation

- Value types include structs, enums, numeric types, and `bool`.
- Reference types include classes, arrays, strings, delegates, and interfaces.
- A value type can be stored on the stack, in a register, inside an array, or inline inside a heap object.
- A reference-type variable contains a reference. The referenced object is normally on the managed heap.

#### Example

```csharp
public struct Point
{
    public int X;
}

public sealed class Customer
{
    public string Name { get; set; } = string.Empty;
}

Point p1 = new() { X = 10 };
Point p2 = p1;
p2.X = 20;

Console.WriteLine(p1.X); // 10

Customer c1 = new() { Name = "Shubham" };
Customer c2 = c1;
c2.Name = "Patil";

Console.WriteLine(c1.Name); // Patil
```

##### How this code relates to the answer

The first half demonstrates **value-copy behavior**. `p2 = p1` copies the complete `Point`, so changing `p2.X` does not affect `p1.X`.

The second half demonstrates **reference-copy behavior**. `c2 = c1` copies the reference, not the `Customer` object. Both variables therefore point to the same object, so changing `c2.Name` is visible through `c1`.

##### Step-by-step execution

1. `p1` contains a `Point` whose `X` is `10`.
2. `p2 = p1` creates an independent copy.
3. Updating `p2.X` changes only the copy.
4. `c1` refers to one `Customer` object.
5. `c2 = c1` makes `c2` refer to that same object.
6. Updating the object through `c2` is observable through `c1`.

This directly proves that the main distinction is **what assignment copies**, not simply where data is stored.

#### 🟣 Follow-up 1: Where do boxed values live?

A boxed value lives inside an object on the **managed heap**. Boxing allocates an object and copies the value into it.

```csharp
int number = 42;
object boxed = number;

number = 100;

Console.WriteLine(number); // 100
Console.WriteLine(boxed);  // 42
```

##### How this code relates to the answer

The assignment `object boxed = number` triggers boxing. The runtime creates a managed object and copies the current integer value, `42`, into it. Changing `number` afterward changes only the original variable. The boxed object still contains the earlier copied value, which is why it prints `42`.

This example proves that boxing creates a **separate boxed copy**, rather than making the object refer back to the original local variable.

The original value and boxed copy are independent.

#### 🟣 Follow-up 2: Where does a captured local variable live?

A captured local is normally transformed into a field of a compiler-generated **closure object**. If the closure escapes the method, that object lives on the managed heap.

```csharp
static Func<int> CreateCounter()
{
    int count = 0;
    return () => ++count;
}
```

##### How this code relates to the answer

`count` would normally stop existing when `CreateCounter` returns. However, the returned lambda still needs it. The compiler therefore promotes the captured variable into a field of a compiler-generated closure object. The delegate refers to that closure, allowing `count` to remain available after the method finishes.

If the returned function is called twice, the same captured field is incremented twice, producing `1` and then `2`. This demonstrates that a lambda captures the **variable and its continuing state**, not only the value `0`.

The lambda captures the variable, not just a snapshot of its value. Runtime optimizations may eliminate an allocation when the closure does not escape.

#### 🟣 Follow-up 3: Where does a struct field inside a class live?

It is stored **inline inside the class object**. If the class instance is on the heap, the struct field is part of that heap object. The struct is not separately boxed.

```csharp
public struct Coordinates
{
    public int X;
    public int Y;
}

public sealed class Location
{
    public Coordinates Position;
}
```

##### How this code relates to the answer

`Location` is a class, so a `Location` instance is normally a managed object. Its `Position` field is a struct and is stored inline as part of that object. There is no independent `Coordinates` object and no boxing merely because the struct is inside a class.

This example disproves the common claim that every struct must be stored on the stack.

#### Key takeaways

- Value versus reference type describes representation and copy behavior.
- It does not directly mean stack versus heap.
- Boxing creates a separate heap object containing a copy of a value.

---

### 🔵 1.2 Is “value types live on the stack” accurate?

#### Interview-ready answer

No. That statement is an oversimplification. Value types live wherever their containing storage lives. A local value may be in a stack frame or CPU register, while a struct field can be embedded in a heap object or array.

A better statement is: **A value type is normally stored inline in its containing storage location.**

#### Three cases where a value type is on the heap

1. **A struct field inside a class**

   The struct is embedded in the heap-allocated class object.

2. **An element in an array of value types**

   ```csharp
   Point[] points = new Point[100];
   ```

   The array is a heap object, and its struct elements are stored inline.

3. **A boxed value**

   ```csharp
   int number = 42;
   object boxed = number;
   ```

Other examples include a captured value-type local in a closure and a value-type field in an async state machine.

#### 🟣 Follow-up: Does placement affect semantics?

Normally, no. A struct retains value-type semantics whether it is in a stack frame, register, array, or heap object. Ordinary assignment still copies its value.

```csharp
public struct Point
{
    public int X;
}

public sealed class Holder
{
    public Point Point;
}

Holder holder = new() { Point = new Point { X = 10 } };
Point copy = holder.Point;
copy.X = 50;

Console.WriteLine(holder.Point.X); // 10
```

Using `ref` is different because it creates an alias to existing storage:

```csharp
ref Point alias = ref holder.Point;
alias.X = 50;

Console.WriteLine(holder.Point.X); // 50
```

##### How this code relates to the answer

The first example copies `holder.Point` into `copy`. Changing the copy leaves the original field unchanged, even though the field is located inside a heap object. This shows that heap placement does not change normal value semantics.

The second example uses `ref` to create an alias to the field itself. Updating `alias.X` modifies the original storage, so `holder.Point.X` becomes `50`. The changed behavior comes from `ref` aliasing, not from heap placement.

#### Key takeaway

Storage location is a lifetime and implementation concern. Value versus reference type is primarily a type-system and semantic concern.

---

### 🔵 1.3 What is boxing? What does it cost beyond allocation?

#### Interview-ready answer

Boxing converts a value type to `object` or to an interface implemented by that value type. The runtime creates an object on the managed heap and copies the value into it. Unboxing checks the runtime type and extracts the value.

Beyond allocation, boxing can cause:

- Value copying
- Garbage-collection pressure
- Additional memory indirection
- Runtime type checking during unboxing
- Reduced cache locality
- Possible interface or virtual-dispatch overhead
- `InvalidCastException` when unboxed incorrectly

#### Code example

```csharp
int number = 42;
object boxed = number;      // Boxing
int unboxed = (int)boxed;   // Unboxing
```

Unboxing requires the exact boxed value type:

```csharp
object boxed = 42;

// long invalid = (long)boxed; // InvalidCastException
int number = (int)boxed;
long valid = number;
```

##### How this code relates to the answer

`object boxed = 42` allocates a box containing an `int`. The cast `(int)boxed` performs the required runtime type check and extracts the `int` value.

Casting the boxed object directly to `long` fails because unboxing requires the **exact boxed value type**. Numeric conversion is a separate operation. The correct sequence is therefore: unbox as `int`, then convert the resulting integer to `long`.

This demonstrates both the allocation/copy involved in boxing and the runtime type-checking cost involved in unboxing.

#### 🟣 Follow-up 1: Where does boxing happen implicitly?

Common examples include:

```csharp
object value = 42;                    // Value type to object
IComparable comparable = 42;         // Value type to interface
AcceptObject(42);                     // Object parameter
object[] values = { 1, true, 3.14 }; // Object-based storage

static void AcceptObject(object value) { }
```

##### How this code relates to the answer

Each statement forces a value type into an object-shaped destination. The compiler inserts the boxing conversion automatically, which is why it is called implicit boxing. Although no `new` keyword appears, a managed object may still be allocated for each boxed value.

The example teaches an important performance-review habit: inspect the **destination type and selected method overload**, not only the visible syntax.

It also occurs in non-generic collections such as `ArrayList` and can occur in formatting or logging APIs that accept `object` or `object[]`.

#### 🟣 Follow-up 2: How do generic collections avoid boxing?

A generic collection retains the actual element type. For example, `List<int>` stores integers directly instead of storing them as `object`.

```csharp
List<int> numbers = new();
numbers.Add(10);
int first = numbers[0];
```

A non-generic collection boxes value-type elements:

```csharp
using System.Collections;

ArrayList numbers = new();
numbers.Add(10);               // Boxing
int first = (int)numbers[0];  // Unboxing
```

#### 🟣 Follow-up 3: Where does boxing still happen with generics?

Boxing can still occur when generic code crosses an object-based or interface-based boundary.

```csharp
static object Box<T>(T value)
{
    return value!;
}

object result = Box(42); // Boxes int
```

##### How this code relates to the answer

Inside this invocation, `T` is `int`, so the parameter itself can remain an unboxed integer. However, the return type is `object`. Returning `value` therefore crosses from the generic, strongly typed representation into an object-based representation and boxes the integer.

This demonstrates that generics avoid boxing only while the code preserves `T`. An explicit conversion to `object` can still introduce boxing.

It can also occur when:

- A generic value is stored in `object[]`.
- Generic code calls an API accepting `object`.
- A value is exposed through a non-generic interface.
- Code explicitly casts a value-type `T` to `object` or an interface.

A constrained generic interface call does not necessarily box because the runtime can use a constrained call.

#### Key takeaways

- Boxing means allocate, wrap, and copy.
- Repeated boxing in hot code increases GC pressure.
- Generics avoid boxing only while operations retain the actual type.

---

### 🔵 1.4 Can a value type have reference semantics? Can a reference type have value semantics?

#### Interview-ready answer

A value type can have reference-like access through `ref`, `in`, or `out`, because those mechanisms can alias existing storage instead of copying it. It still remains a value type.

A reference type can implement value-based equality, meaning different objects compare equal based on their contents. It still remains a reference type because assignment copies references.

#### Value type with reference-like aliasing

```csharp
public struct Counter
{
    public int Value;
}

Counter counter = new() { Value = 1 };
ref Counter alias = ref counter;
alias.Value++;

Console.WriteLine(counter.Value); // 2
```

#### Reference type with value-based equality

```csharp
public sealed record Money(decimal Amount, string Currency);

Money first = new(100, "INR");
Money second = new(100, "INR");

Console.WriteLine(first == second);                // True
Console.WriteLine(ReferenceEquals(first, second)); // False
```

##### How this code relates to the answer

The `Counter` example uses `ref`, so `alias` and `counter` access the same storage. This gives a value type reference-like **aliasing behavior**, although `Counter` remains a struct.

The `Money` example creates two different record objects. Record equality compares their component values, so `first == second` is `true`. `ReferenceEquals` is `false` because they are still separate objects. This gives a reference type **value-based equality**, while assignment still uses references.

Together, the examples separate type category from aliasing and equality behavior.

#### Key takeaway

Do not confuse:

- Value/reference type category
- Passing and aliasing behavior
- Mutability
- Identity
- Equality semantics

---

### 🔵 1.5 What is a `ref struct`? Why can’t it be boxed or used across `await`?

#### Interview-ready answer

A `ref struct` is a value type restricted to stack-safe contexts. It may contain references to temporary or stack-based memory, so the compiler prevents it from escaping to the managed heap.

It cannot be boxed because boxing would place it in a heap object. It cannot remain live across `await` because async locals that survive suspension are stored in a compiler-generated state machine, which may live on the heap.

`Span<T>` and `ReadOnlySpan<T>` are common examples.

#### Example

```csharp
public readonly ref struct ParsedHeader
{
    public ParsedHeader(ReadOnlySpan<char> name)
    {
        Name = name;
    }

    public ReadOnlySpan<char> Name { get; }
}
```

The following operations are not allowed:

```csharp
Span<int> values = stackalloc int[10];

// object boxed = values; // Cannot box a ref struct
```

##### How this code relates to the answer

`values` can refer to memory created with `stackalloc`. That memory is valid only for the current stack frame. Boxing `values` would place the span descriptor in a heap object that could outlive the stack memory it references. The compiler rejects the conversion to prevent a dangling managed reference.

The restriction exists for memory safety, not merely as an arbitrary language rule.

A `Span<T>` also cannot be stored as a normal field in a class.

#### Why it cannot cross `await`

An async method is transformed into a state machine. A variable needed after an `await` becomes a field of that state machine. A stack-only type cannot safely become such a field.

Modern C# allows some `ref struct` usage inside async methods when the value is not live across an `await`, but it still cannot cross the suspension boundary.

#### 🟣 Follow-up 1: What type crosses the `await` boundary instead?

Use `Memory<T>` or `ReadOnlyMemory<T>` when the buffer view must survive across an `await`.

```csharp
static async Task<int> CountZerosAsync(
    ReadOnlyMemory<byte> memory,
    CancellationToken cancellationToken)
{
    await Task.Delay(10, cancellationToken);

    ReadOnlySpan<byte> span = memory.Span;
    int count = 0;

    foreach (byte value in span)
    {
        if (value == 0)
        {
            count++;
        }
    }

    return count;
}
```

##### How this code relates to the answer

`ReadOnlyMemory<byte>` is accepted by the async method because it can safely be stored in the async state machine while `Task.Delay` is pending. After the `await` completes, `memory.Span` creates a temporary synchronous view for iteration.

The span is created and consumed only after suspension. It is not kept across another `await`. This demonstrates the usual pattern: **carry `Memory<T>` across asynchronous boundaries, then use `Span<T>` during synchronous processing**.

Arrays, strings, and buffer-owner objects can also cross the boundary.

#### 🟣 Follow-up 2: What do you give up?

Compared with `Span<T>`, `Memory<T>`:

- Cannot directly represent `stackalloc` memory.
- Requires obtaining `.Span` for synchronous element access.
- Requires careful ownership management for pooled memory.
- Does not provide the same stack-only lifetime guarantee.

The benefit is that it can be stored and used by asynchronous workflows.

#### Key takeaway

Use `Span<T>` for temporary synchronous processing. Use `Memory<T>` when memory must be retained or cross asynchronous boundaries.

---

### 🔵 1.6 Difference between `Span<T>` and `Memory<T>`

#### Interview-ready answer

Both represent a contiguous region of memory without copying its contents.

`Span<T>` is a stack-only `ref struct` designed for immediate synchronous processing. It can represent arrays, `stackalloc` memory, and unmanaged memory. It cannot be stored in a class or remain live across `await`.

`Memory<T>` is a normal struct that can be stored in heap objects and used across async boundaries. During synchronous processing, its `.Span` property provides a `Span<T>` view.

#### Main differences

- `Span<T>` is a `ref struct`; `Memory<T>` is a regular struct.
- `Span<T>` cannot be a class field; `Memory<T>` can.
- `Span<T>` cannot cross `await`; `Memory<T>` can.
- `Span<T>` can directly wrap `stackalloc` memory; `Memory<T>` cannot.
- `Span<T>` is designed for immediate access; `Memory<T>` is designed for storage and longer-lived handoff.

#### Code example

```csharp
static int Sum(ReadOnlySpan<int> numbers)
{
    int total = 0;

    foreach (int number in numbers)
    {
        total += number;
    }

    return total;
}

static async Task<int> SumAsync(
    ReadOnlyMemory<int> numbers,
    CancellationToken cancellationToken)
{
    await Task.Delay(10, cancellationToken);
    return Sum(numbers.Span);
}
```

##### How this code relates to the answer

`Sum` accepts `ReadOnlySpan<int>` because it performs immediate synchronous processing and does not retain the input. `SumAsync` accepts `ReadOnlyMemory<int>` because its input must survive while the method is suspended at `await`.

After the asynchronous delay, `numbers.Span` creates a short-lived view and passes it to the synchronous helper. No element data is copied. The example shows why the two types complement each other rather than compete.

#### 🟣 Follow-up 1: Why does one exist when the other does?

`Span<T>` provides efficient and safe access to stack, managed, or unmanaged memory, but its lifetime restrictions prevent it from being stored.

`Memory<T>` exists for scenarios where a buffer view must be stored, queued, transferred between components, or retained across an asynchronous operation.

#### 🟣 Follow-up 2: When would `Span<T>` be wrong?

It is wrong when:

- The operation is asynchronous.
- The buffer must be stored in a class.
- The data must outlive the current call.
- A buffer is put into a queue or pipeline.
- Ownership or a lease must be transferred.

```csharp
public sealed class PendingWrite
{
    public ReadOnlyMemory<byte> Data { get; init; }
}
```

##### How this code relates to the answer

`PendingWrite` must retain the buffer after the method that created it has returned, perhaps while it waits in a queue. A class cannot contain a `Span<byte>` field because a span is stack-restricted. `ReadOnlyMemory<byte>` is valid because it has a heap-safe representation.

The code therefore illustrates a concrete case where `Span<T>` would be the wrong API type and `Memory<T>` is appropriate.

#### Real-world scenario

A network component can retain incoming data as `ReadOnlyMemory<byte>` while awaiting I/O. After the `await`, it obtains `.Span` and performs fast synchronous parsing without copying the buffer.

#### Key takeaway

`Memory<T>` handles storage and lifetime. `Span<T>` handles fast synchronous access.

---

### 🔵 1.7 Difference between `default(T)` for a struct and a reference type

#### Interview-ready answer

For a struct, `default(T)` creates a zero-initialized value in which every field has its default value. For a reference type, `default(T)` is `null`. For `Nullable<T>`, the default represents no value, so `HasValue` is `false`.

#### Struct example

```csharp
public struct Measurement
{
    public int Count;
    public bool IsValid;
    public string? Description;
}

Measurement value = default;

Console.WriteLine(value.Count);               // 0
Console.WriteLine(value.IsValid);             // False
Console.WriteLine(value.Description is null); // True
```

#### Reference-type example

```csharp
Customer? customer = default;
Console.WriteLine(customer is null); // True
```

#### Important constructor nuance

`default(SomeStruct)` performs zero initialization. It does not mean that a user-defined parameterless struct constructor is executed.

```csharp
public struct Sample
{
    public int Value;

    public Sample()
    {
        Value = 10;
    }
}

Sample constructed = new Sample();
Sample defaulted = default;

Console.WriteLine(constructed.Value); // 10
Console.WriteLine(defaulted.Value);   // 0
```

##### How this code relates to the answer

`new Sample()` invokes the explicitly declared parameterless constructor, so `Value` becomes `10`. `default` does not invoke that constructor; it zero-initializes the struct storage, so `Value` becomes `0`.

This demonstrates why `default(T)` for a struct means a zero-initialized value, not necessarily the value produced by calling `new T()` in modern C#.

#### Key takeaway

- Struct default: zero-initialized value.
- Reference-type default: `null`.
- Nullable value-type default: no value.

---

### 🔵 1.8 What is a `Nullable<T>` at the runtime level?

#### Interview-ready answer

`Nullable<T>` is a generic value type restricted to non-nullable value-type arguments. Conceptually, it stores a value of type `T` and a Boolean indicating whether the value is present. The `T?` syntax for a value type is shorthand for `Nullable<T>`.

Conceptually:

```csharp
public struct Nullable<T> where T : struct
{
    private bool hasValue;
    private T value;
}
```

#### Example

```csharp
int? first = 42;
int? second = null;

Console.WriteLine(first.HasValue);  // True
Console.WriteLine(first.Value);     // 42
Console.WriteLine(second.HasValue); // False
```

##### How this code relates to the answer

`first` conceptually contains `HasValue = true` and `Value = 42`. `second` conceptually contains `HasValue = false`, which represents the nullable value `null`.

The example shows that `Nullable<int>` is still a value type carrying both the integer storage and presence information. It is not an ordinary object reference that becomes `null`.

Accessing `.Value` when `HasValue` is false throws `InvalidOperationException`.

#### Special boxing behavior

```csharp
int? withValue = 42;
int? withoutValue = null;

object? first = withValue;
object? second = withoutValue;

Console.WriteLine(first?.GetType()); // System.Int32
Console.WriteLine(second is null);   // True
```

##### How this code relates to the answer

Boxing `withValue` does not create a boxed `Nullable<int>`. It boxes the underlying `int`, so `GetType()` reports `System.Int32`. Boxing `withoutValue` produces a null reference.

These special rules allow a nullable value to behave naturally when passed through APIs that accept `object`.

- When a nullable contains a value, boxing boxes the underlying `T`.
- When it has no value, boxing produces `null`.

#### `Nullable<T>` versus nullable reference types

```csharp
int? number = null;  // Runtime Nullable<int>
string? name = null; // Compiler nullability annotation
```

A nullable reference annotation does not wrap the object in `Nullable<T>`.

#### Key takeaway

`Nullable<T>` is a value plus a presence indicator, with special language and boxing behavior.

---

### 🔵 1.9 Runtime cost of a generic instantiated with a struct versus a class type argument

#### Interview-ready answer

For a value-type argument such as `List<int>`, the runtime generally creates native code specialized for that value type. This avoids boxing and lets the JIT work with the exact size and layout, but many value-type instantiations can increase native-code size.

For reference-type arguments such as `List<Customer>` and `List<Order>`, the runtime generally shares native code because references have a common representation. This reduces code duplication, although generic context information may still be supplied at runtime.

#### Struct type argument

Typical characteristics:

- Native code is generally specialized for the value type.
- Values are stored inline.
- Normal generic operations avoid boxing.
- Copy cost depends on struct size.
- Contiguous storage can improve data locality.
- Many instantiations may cause native-code growth.

#### Class type argument

Typical characteristics:

- Native code is generally shared across reference types.
- Collections store references inline, not complete objects.
- Assignment and parameter passing copy only a reference.
- Objects can require separate heap allocations.
- Access may involve pointer indirection and weaker cache locality.
- Elements can be `null`.

#### Example

```csharp
List<int> numbers = new();
List<long> largeNumbers = new();

List<Customer> customers = new();
List<Order> orders = new();
```

##### How this code relates to the answer

`List<int>` and `List<long>` store differently sized values inline, so the runtime generally needs specialized native code for each value-type instantiation. That specialization avoids boxing and lets the JIT understand each type’s exact layout.

`List<Customer>` and `List<Order>` both store object references of a common machine-level representation. Their native implementation can therefore generally be shared, with runtime generic context identifying the logical type.

The code illustrates the trade-off between **value-type specialization** and **reference-type code sharing**.

Conceptually, `List<int>` and `List<long>` can receive separate specialized native implementations, while `List<Customer>` and `List<Order>` can generally share reference-type code.

#### Large-struct consideration

```csharp
public struct LargeData
{
    public long A;
    public long B;
    public long C;
    public long D;
}
```

Passing a large struct by value can be expensive because it may be copied. Passing it by `in` can reduce copying in suitable cases:

```csharp
static void Process<T>(in T value)
{
}
```

##### How this code relates to the answer

A normal by-value parameter may require copying the entire struct. An `in` parameter passes a read-only reference to the caller’s storage, which can avoid copying a large struct.

This is relevant to generic runtime cost because a generic `T` might be a small reference or a large value type. It also highlights a trade-off: `in` is not automatically faster, and defensive copies or JIT decisions can affect the result, so performance should be measured.

Measure the result because access patterns, defensive copies, and JIT optimization can affect performance.

#### Practical trade-off

Prefer a struct when the type is:

- Small
- Logically one value
- Preferably immutable
- Suitable for inline storage
- Frequently used in large collections where locality matters

Prefer a class when the type:

- Has meaningful identity
- Is relatively large
- Is shared or frequently mutated
- Participates in inheritance
- Would be expensive to copy

#### Key takeaway

Struct generic arguments favor specialization, inline storage, and avoiding boxing. Class generic arguments favor code sharing and cheap reference copies. Actual performance depends on the workload and should be measured.

---

### Quick Revision

#### 30-second answer

A value type contains its data directly, while a reference-type variable contains a reference to an object. Value types do not always live on the stack; they can be embedded in heap objects, arrays, closures, or boxes. Boxing allocates and copies a value into an object. Generic collections avoid boxing while preserving the actual element type. `Span<T>` is a stack-restricted synchronous view, while `Memory<T>` can be stored and cross `await`. `Nullable<T>` is conceptually a value plus a presence flag. Generic code is generally specialized for value-type arguments and shared for reference-type arguments.

#### Common interview traps

1. **Incorrect:** Structs always live on the stack.
   **Correct:** Struct values are stored inline in their containing storage.

2. **Incorrect:** A struct inside a heap object gets reference semantics.
   **Correct:** Its ordinary assignment still copies the struct.

3. **Incorrect:** Generics always prevent boxing.
   **Correct:** Conversion to `object`, an interface, or an object-based API can still box.

4. **Incorrect:** `Memory<T>` is simply an asynchronous `Span<T>`.
   **Correct:** `Memory<T>` is a heap-safe, storable representation whose `.Span` supports synchronous access.

5. **Incorrect:** `T?` always means `Nullable<T>`.
   **Correct:** It means `Nullable<T>` for value types, while for reference types it normally represents a nullability annotation.

6. **Incorrect:** Every generic instantiation produces separate native code.
   **Correct:** Value-type instantiations are generally specialized, while reference-type instantiations generally share code.

---

## 2. Variables, Constants & Initialization

### 🔵 2.1 Difference between `const` and `readonly`

#### Interview-ready answer

`const` represents a value known completely at compile time. It must be initialized at its declaration, is implicitly static, supports only compile-time constant types and expressions, and the compiler substitutes its value directly into consuming code.

`readonly` represents a field that can be assigned at runtime, either at its declaration or in the appropriate constructor. An instance `readonly` field can differ per object. A `static readonly` field has one value per closed type and can be initialized in a static constructor.

The important library-versioning difference is that a public `const` value is copied into the consumer assembly, while a `readonly` value is read from the defining assembly at runtime.

#### Comparison

| Aspect | `const` | `readonly` |
|---|---|---|
| Evaluation | Compile time | Runtime |
| Initialization | At declaration only | At declaration or constructor |
| Static behavior | Implicitly static | Instance unless `static` is specified |
| Supported values | Constant expressions of supported built-in types, enums, strings, or `null` | Any field type |
| Per-instance value | No | Yes, for instance `readonly` |
| Consumer embeds value | Yes | No |
| Can hold an object reference | Only `string` or `null` as constants | Yes |
| Makes referenced object immutable | Not applicable | No, only prevents replacing the field reference |

#### Code example

```csharp
public sealed class ApiClient
{
    public const int DefaultRetryCount = 3;

    private readonly string _baseUrl;
    private readonly HttpClient _httpClient;

    public ApiClient(string baseUrl, HttpClient httpClient)
    {
        _baseUrl = baseUrl;
        _httpClient = httpClient;
    }
}
```

##### How this code relates to the answer

- `DefaultRetryCount` is known at compile time, so it can be declared as `const`. Every caller sees the same compile-time value.
- `_baseUrl` is supplied when an `ApiClient` object is created, so it cannot be a `const`. Declaring it `readonly` allows the constructor to assign it once for that particular instance.
- `_httpClient` is a reference type. `readonly` prevents the field from being changed to refer to another `HttpClient`, but it does not make the referenced client object immutable.

This example shows that the choice is not simply “both cannot change.” The key questions are **when the value becomes known**, **whether it differs per instance**, and **whether consumers should embed it**.

#### Important nuance: `readonly` reference does not mean immutable object

```csharp
public sealed class Configuration
{
    public readonly List<string> Servers = new();

    public void AddServer(string server)
    {
        Servers.Add(server);           // Allowed
        // Servers = new List<string>(); // Not allowed here
    }
}
```

##### How this code relates to the answer

The `Servers` field must continue referring to the same list after construction, but the list itself remains mutable. Calling `Add` changes the object, not the field reference. This is why `readonly` should not be described as deep immutability.

#### Key takeaways

- Use `const` for genuine compile-time constants that will never change as the library evolves.
- Use `readonly` when initialization requires runtime information or differs per object.
- `readonly` protects the field assignment, not the internal state of a referenced object.

---

### 🔵 2.2 Difference between `static readonly` and `const`

#### Interview-ready answer

Both expose one shared value for a type, but they are initialized and consumed differently.

A `const` is evaluated at compile time, is implicitly static, and is embedded into calling assemblies. A `static readonly` field is initialized at runtime and accessed as a field from the defining assembly. It can use constructors, method calls, configuration, or other runtime expressions and can hold any type.

For public library APIs, I usually prefer `static readonly` unless the value is a permanent language- or protocol-level constant.

#### Code example

```csharp
public static class RequestDefaults
{
    public const int MaximumHeaderCount = 100;

    public static readonly TimeSpan Timeout = TimeSpan.FromSeconds(30);
    public static readonly Guid ApplicationId = Guid.NewGuid();
}
```

##### How this code relates to the answer

- `MaximumHeaderCount` is an integer literal that the compiler can fully evaluate. Consumer assemblies substitute `100` into their own IL.
- `TimeSpan.FromSeconds(30)` is a method call, so it is not a compile-time constant expression. It must be initialized at runtime and therefore uses `static readonly`.
- `Guid.NewGuid()` is inherently a runtime operation. The field is assigned once when the type initializes.

The code demonstrates that `static readonly` supports richer runtime initialization, while `const` is restricted to compile-time expressions.

#### Trade-offs

##### `const` advantages

- Can be used in other constant expressions.
- Can be used in attributes, `case` labels, optional parameter defaults, and other compile-time contexts.
- Has no runtime field read at the use site because the value is embedded.

##### `const` disadvantages

- Creates a binary-versioning risk across assembly boundaries.
- Supports only compile-time constant values.
- Cannot use runtime logic.

##### `static readonly` advantages

- Consumers observe the value from the currently loaded library.
- Supports any type and runtime initialization.
- Can preserve object identity for shared instances.

##### `static readonly` disadvantages

- Cannot be used where the language requires a compile-time constant.
- Requires type initialization and a field access.
- An exposed mutable reference can still allow callers to mutate the referenced object.

#### Key takeaway

> `const` is a compile-time substitution. `static readonly` is a runtime field whose assignment is restricted after type initialization.

---

### 🔵 2.3 A public `const` in a library changes value. The consumer is not recompiled. What happens?

#### Interview-ready answer

The existing consumer continues using the old value. When the consumer was compiled, the compiler copied the public constant's literal value into the consumer's IL. Replacing only the library DLL does not rewrite the already compiled consumer assembly.

The consumer sees the new value only after it is recompiled against the updated library.

#### Library version 1

```csharp
public static class Limits
{
    public const int MaximumItems = 100;
}
```

#### Consumer compiled against version 1

```csharp
Console.WriteLine(Limits.MaximumItems);
```

#### Library version 2

```csharp
public static class Limits
{
    public const int MaximumItems = 200;
}
```

##### How this code relates to the answer

When the consumer is originally compiled, its generated code conceptually becomes:

```csharp
Console.WriteLine(100);
```

If only the library is upgraded to version 2, the consumer still contains `100`. It does not dynamically read `Limits.MaximumItems`. After recompilation, the compiler sees the new declaration and embeds `200`.

This is called the **const versioning** or **constant inlining** problem.

#### 🟣 Follow-up 1: Why does this not affect `static readonly`?

A `static readonly` field is not a compile-time constant. The consumer emits a field access and reads the value from the loaded library at runtime.

```csharp
public static class Limits
{
    public static readonly int MaximumItems = 200;
}
```

##### How this code relates to the answer

The consumer's compiled code retains a reference to the `Limits.MaximumItems` field instead of embedding the number. When the updated library is loaded, the field is initialized to `200`, and the unchanged consumer reads that value.

This assumes the field's binary contract remains compatible, including its declaring type, name, accessibility, and field type.

#### 🟣 Follow-up 2: What about enum values?

Enum members are named integral constants, so their numeric values can also be embedded into consumer code. Changing an existing public enum member's numeric value can therefore create the same stale-value problem, and it can be even more dangerous when values are stored externally.

```csharp
public enum OrderStatus
{
    Pending = 1,
    Paid = 2,
    Cancelled = 3
}
```

##### How this code relates to the answer

If a consumer was compiled with `OrderStatus.Paid == 2`, changing `Paid` to `5` in the library does not reliably update already compiled consumer logic. More importantly, databases, JSON messages, queues, logs, and other services may already persist the numeric value `2`.

For public or persisted enums:

- Assign explicit numeric values.
- Do not renumber existing members.
- Do not reuse retired numeric values for a new meaning.
- Add new values rather than changing existing ones.
- Include a zero value such as `None = 0` when that meaning is valid.
- Treat externally exchanged numeric values as part of the protocol contract.

#### 🟣 Follow-up 3: What is your rule for public constants?

My rule is:

1. Use `public const` only for values that are truly permanent and part of a stable compile-time contract.
2. Use `public static readonly` when the value could change between library versions.
3. Use a property when implementation flexibility, validation, calculation, or future API evolution is important.
4. Avoid exposing mutable objects through public `static readonly` fields.
5. Never use a public constant for configuration, pricing, limits controlled by operations, product names, feature flags, endpoints, or version numbers expected to change.

#### Better API choices

```csharp
public static class ServiceOptions
{
    public static readonly TimeSpan DefaultTimeout = TimeSpan.FromSeconds(30);

    public static int RecommendedBatchSize => 500;
}
```

##### How this code relates to the answer

`DefaultTimeout` is read at runtime, so updating the library changes what existing consumers observe. `RecommendedBatchSize` is exposed through a property, giving the library author freedom to calculate, validate, or source it differently later without changing the caller-facing syntax significantly.

#### Key takeaway

> If changing the value should be visible without recompiling consumers, do not expose it as `public const`.

---

### 🔵 2.4 What is `beforefieldinit`, and how does it affect static initialization timing?

#### Interview-ready answer

`beforefieldinit` is a CLI type metadata flag that gives the runtime relaxed timing for executing the type initializer. If a type is marked `beforefieldinit`, its static field initialization may run at any time at or before the first access to a static field defined on that type. The runtime may initialize it earlier than the exact field access.

In normal C# compilation, a type with static field initializers but no explicit static constructor is generally marked `beforefieldinit`. Adding an explicit static constructor removes that relaxed timing and gives stricter initialization triggers.

I do not rely on exact eager timing. If correctness requires controlled initialization, I use an explicit static constructor or, more commonly for deferred expensive work, `Lazy<T>`.

#### Example without an explicit static constructor

```csharp
public static class RelaxedInitialization
{
    public static readonly string Value = Initialize();

    private static string Initialize()
    {
        Console.WriteLine("Initialized");
        return "Ready";
    }

    public static void Ping()
    {
        Console.WriteLine("Ping");
    }
}
```

##### How this code relates to the answer

Because there is no explicit static constructor, the compiler can mark this type `beforefieldinit`. The runtime is allowed to run the initializer before the first read of `Value`, potentially when related code is JIT-compiled or at another permitted point before the field access.

Calling `Ping()` must not be used as a portable way to predict whether the `Value` initializer has already run. The precise timing may differ by runtime implementation and optimization mode.

#### Example with an explicit static constructor

```csharp
public static class PreciseInitialization
{
    public static readonly string Value = Initialize();

    static PreciseInitialization()
    {
    }

    private static string Initialize()
    {
        Console.WriteLine("Initialized");
        return "Ready";
    }

    public static void Ping()
    {
        Console.WriteLine("Ping");
    }
}
```

##### How this code relates to the answer

The empty explicit static constructor changes the type's initialization semantics even though its body performs no work. The type is no longer given relaxed `beforefieldinit` behavior by the C# compiler. Its type initializer must run before the relevant first use guaranteed by the runtime.

However, this does not mean application code should build fragile dependencies on console-output order across unrelated types. The robust rule is to make initialization self-contained and free from cyclic dependencies.

#### Important static-constructor behavior

- A static constructor runs at most once for a type in a runtime context.
- The runtime synchronizes type initialization.
- Other threads normally wait while one thread initializes the type.
- If a static constructor throws, the type generally remains unusable in that runtime context, and later access commonly throws `TypeInitializationException`.
- Blocking inside static initialization is dangerous because runtime initialization locks are involved.

#### Key takeaway

> `beforefieldinit` permits earlier initialization. An explicit static constructor provides stricter triggering, but static initialization should still not depend on incidental timing.

---

### 🔵 2.5 Two types reference each other's static fields. What can go wrong?

#### Interview-ready answer

Circular static initialization can expose partially initialized state. The runtime first zero-initializes static fields, then runs field initializers and the type initializer. If type `A` initializes by reading type `B`, while `B` initializes by reading `A`, one side may observe a default value such as `0` or `null` instead of the intended final value.

With multiple threads, circular initialization combined with blocking can also cause lock contention or deadlock-like situations. The runtime has rules intended to avoid deadlocking type initialization, but those rules can allow code to observe incomplete state. The safe design is to remove the cycle rather than depend on initialization order.

#### Problematic code example

```csharp
public static class First
{
    public static readonly int Value = Second.Value + 1;
}

public static class Second
{
    public static readonly int Value = First.Value + 1;
}

Console.WriteLine(First.Value);
Console.WriteLine(Second.Value);
```

##### How this code relates to the answer

A possible execution path is:

1. Reading `First.Value` starts initialization of `First`.
2. `First` tries to calculate its value by reading `Second.Value`.
3. That starts initialization of `Second`.
4. `Second` tries to read `First.Value`, but `First` has not finished assigning it.
5. `First.Value` can still contain its zero-initialized default, `0`.
6. `Second.Value` becomes `1`.
7. `First.Value` then becomes `2`.

The final values can therefore reflect partial initialization rather than the apparent mathematical relationship. Exact timing should not be treated as a contract.

#### Better design: centralize initialization

```csharp
public sealed record Settings(int FirstValue, int SecondValue);

public static class ApplicationSettings
{
    public static readonly Settings Current = Create();

    private static Settings Create()
    {
        const int firstValue = 2;
        const int secondValue = 1;

        return new Settings(firstValue, secondValue);
    }
}
```

##### How this code relates to the answer

Both related values are created in one initialization path. Neither type must access another type that is currently being initialized. The returned record is fully constructed before it is published through `Current`, removing the circular dependency.

This pattern is clearer when the values form one logical configuration unit.

#### 🟣 Follow-up 1: When would you prefer `Lazy<T>`?

I prefer `Lazy<T>` when:

- Creation is expensive and the value may never be used.
- Initialization must be deferred until first demand.
- I need built-in thread-safe publication.
- I want the factory and lifetime to be explicit.
- Eager static initialization would slow startup.
- Deferring initialization helps remove unnecessary coupling between startup paths.

```csharp
public static class MetadataCache
{
    private static readonly Lazy<IReadOnlyDictionary<string, string>> Cache =
        new(BuildCache, LazyThreadSafetyMode.ExecutionAndPublication);

    public static IReadOnlyDictionary<string, string> Instance => Cache.Value;

    private static IReadOnlyDictionary<string, string> BuildCache()
    {
        Console.WriteLine("Building metadata cache");

        return new Dictionary<string, string>
        {
            ["Environment"] = "Production"
        };
    }
}
```

##### How this code relates to the answer

Declaring `Cache` creates the lightweight `Lazy<T>` wrapper, not the dictionary. The first access to `Instance` calls `Cache.Value`, which runs `BuildCache`. With `ExecutionAndPublication`, only one thread performs successful initialization while other callers wait and receive the same published object.

This solves deferred thread-safe creation. It does **not automatically solve a logical cycle** if `BuildCache` recursively accesses `MetadataCache.Instance` or another lazy value that loops back to it. Circular factories must still be redesigned.

#### 🟣 Follow-up 2: What is the cost of `Lazy<T>`?

`Lazy<T>` has several costs:

- Allocation of the `Lazy<T>` wrapper.
- Usually a stored value-factory delegate, which may itself allocate if it captures state.
- State checks on each `.Value` access.
- Synchronization or interlocked operations, depending on the thread-safety mode.
- Contention when multiple threads reach expensive initialization simultaneously.
- Storage for initialization state, the created value, and possibly a cached exception.
- More complicated exception and recursion behavior than direct initialization.

After successful initialization, `.Value` is usually inexpensive but still not identical to a direct field read.

#### Thread-safety mode trade-offs

- `ExecutionAndPublication`: Usually the safest default. One thread initializes, and other threads wait. Factory exceptions are generally cached when a factory is supplied.
- `PublicationOnly`: Multiple threads may run the factory, but only one result is published. Useful when duplicate construction is safe and waiting should be reduced. Factory exceptions are not cached in the same way.
- `None`: Avoids synchronization overhead but is safe only when access is guaranteed to be single-threaded.

#### When not to use `Lazy<T>`

Do not add it automatically when:

- Initialization is cheap and always needed.
- A direct `static readonly` field is clearer.
- The factory performs blocking I/O. Prefer an explicit asynchronous initialization design rather than blocking on async work inside `Lazy<T>`.
- Application composition or dependency injection should own creation.
- The lazy factory participates in a dependency cycle.

#### Key takeaway

> `Lazy<T>` is useful for deferred, thread-safe publication, but it adds an object, access checks, synchronization behavior, and failure semantics. Use it when deferred creation provides real value.

---

### 🔵 2.6 Why does the compiler require definite assignment?

#### Interview-ready answer

Definite assignment is a compile-time flow-analysis rule that prevents code from reading a local variable or `out` parameter before every possible control-flow path has assigned it.

It improves type safety and program predictability by preventing accidental use of uninitialized local storage. Fields and array elements are automatically initialized to their type's default value, but local variables are not treated as automatically initialized by the C# language.

#### Invalid example

```csharp
int score;

if (DateTime.Now.DayOfWeek == DayOfWeek.Monday)
{
    score = 100;
}

// Console.WriteLine(score); // Compile-time error
```

##### How this code relates to the answer

The compiler evaluates all reachable control-flow paths. On Monday, `score` is assigned. On every other day, execution reaches `Console.WriteLine` without assigning `score`. Because assignment is not guaranteed on every path, reading it is rejected.

The compiler does not attempt to guess runtime conditions. It requires a proof based on language-defined flow analysis.

#### Corrected example

```csharp
int score;

if (DateTime.Now.DayOfWeek == DayOfWeek.Monday)
{
    score = 100;
}
else
{
    score = 0;
}

Console.WriteLine(score);
```

##### How this code relates to the answer

Both branches assign `score`, so every path reaching `Console.WriteLine` has established a value. The variable is therefore definitely assigned at the read.

#### `out` parameter example

```csharp
public static bool TryParsePort(string text, out int port)
{
    if (!int.TryParse(text, out port))
    {
        port = 0;
        return false;
    }

    return port is >= 1 and <= 65535;
}
```

##### How this code relates to the answer

An `out` parameter is considered unassigned when the method starts and must be assigned before every normal return. `int.TryParse` assigns `port` on both success and failure, and the explicit `port = 0` makes the failure result clear.

The compiler enforces the caller's guarantee that an `out` argument has a value once the method returns normally.

#### Why fields behave differently

```csharp
public sealed class Job
{
    private int _retryCount;

    public void PrintRetryCount()
    {
        Console.WriteLine(_retryCount); // Prints 0 initially
    }
}
```

##### How this code relates to the answer

When a `Job` object is allocated, the runtime zero-initializes its fields before constructor logic runs. Therefore `_retryCount` begins as `0` and is safe to read.

A local variable has a shorter, flow-controlled lifetime and may map to reused stack or register storage. C# requires explicit assignment before reading it rather than exposing unspecified prior contents.

#### Benefits

- Prevents reading undefined local state.
- Catches missing branches at compile time.
- Guarantees `out` parameters are assigned on normal return.
- Makes control-flow intent explicit.
- Helps maintain verifiable and type-safe managed code.

#### Key takeaway

> Definite assignment means the compiler can prove that every path to a read has already assigned the variable.

---

### 🔵 2.7 What is `var`? Is it a type?

#### Interview-ready answer

`var` is a contextual keyword that asks the compiler to infer a local variable's static type from its initializer. It is not a runtime type, it is not dynamic typing, and it does not mean `object`.

After compilation, the variable has the same strong static type as if that type had been written explicitly. The type cannot later change.

#### Basic example

```csharp
var count = 10;
var name = "Shubham";
var customers = new List<Customer>();

// count = "ten"; // Compile-time error
```

##### How this code relates to the answer

The compiler infers:

```csharp
int count = 10;
string name = "Shubham";
List<Customer> customers = new List<Customer>();
```

`count` is statically typed as `int`, so assigning a string later is illegal. No runtime inference occurs, and no type flexibility is added.

#### `var` versus `dynamic`

```csharp
var staticallyTyped = 10;
dynamic dynamicallyTyped = 10;

// staticallyTyped.DoesNotExist(); // Compile-time error
dynamicallyTyped.DoesNotExist();  // Compiles, then fails at runtime
```

##### How this code relates to the answer

For `var`, member binding and type checking occur at compile time because the inferred type is `int`. For `dynamic`, the compiler postpones member resolution until runtime. The invalid call on `dynamic` compiles but throws a runtime binder exception when executed.

This is why `var` should be described as **implicit static typing**, not dynamic typing.

#### Where `var` is useful

Use `var` when:

- The type is obvious from the right-hand side.
- The explicit type would be noisy or duplicated.
- LINQ produces an anonymous type, whose name cannot be written directly.
- It improves readability without hiding important information.

```csharp
var orderIds = orders
    .Where(order => order.IsPaid)
    .Select(order => order.Id)
    .ToList();
```

##### How this code relates to the answer

The compiler infers the exact generic result type from the LINQ chain. `var` removes repetitive syntax while retaining full compile-time checking. Hovering over the variable in an IDE reveals the inferred type.

#### Anonymous-type example

```csharp
var summary = new
{
    CustomerName = "Shubham",
    OrderCount = 5
};

Console.WriteLine(summary.CustomerName);
```

##### How this code relates to the answer

The compiler creates an anonymous type with strongly typed `CustomerName` and `OrderCount` properties. Because the generated type has no source-level name that can be written in the declaration, `var` is required for a local variable holding it.

#### Main restrictions

A `var` local generally requires an initializer because the compiler needs an expression from which to infer the type.

```csharp
// var value;          // Invalid: no initializer
// var value = null;   // Invalid: no inferable concrete type
var value = (string?)null; // Valid: inferred as string?
```

##### How this code relates to the answer

Bare `null` does not provide a unique type, so the compiler cannot infer one. The cast `(string?)null` supplies the missing static type information.

`var` is primarily used for local variables and related local constructs. It does not mean that public API signatures lose their declared types.

#### Style guidance

Prefer `var` when the inferred type is clear:

```csharp
var customer = new Customer();
```

Consider an explicit type when it communicates useful information that is not obvious:

```csharp
IReadOnlyDictionary<string, Customer> customers = LoadCustomers();
```

In the second example, the interface type documents the intended abstraction and may be more informative than `var`.

#### Key takeaway

> `var` removes redundant type spelling; it does not remove static typing.

---

### Quick Revision

#### 30-second answer

`const` is a compile-time value that is implicitly static and embedded into consumer assemblies. `readonly` is a runtime field assignable at declaration or in a constructor, while `static readonly` gives one runtime-initialized value per type. Changing a public constant does not update consumers until they are recompiled, and public enum numeric values have similar compatibility risks. `beforefieldinit` allows relaxed, potentially earlier static initialization. Circular static initializers can observe default, partially initialized values, so remove the cycle or centralize initialization. `Lazy<T>` defers creation and can provide thread-safe publication at the cost of a wrapper, checks, synchronization, and special exception behavior. Definite assignment prevents reading locals before all paths assign them. `var` is compile-time type inference, not a runtime type or dynamic typing.

#### Common interview traps

1. **Incorrect:** `readonly` makes an object immutable.
   **Correct:** It prevents replacing the field after permitted initialization; the referenced object may remain mutable.

2. **Incorrect:** `const` and `static readonly` are interchangeable.
   **Correct:** One is embedded at compile time, while the other is read as a runtime field.

3. **Incorrect:** Updating a library constant updates all applications using the DLL.
   **Correct:** Previously compiled consumers retain the old embedded value.

4. **Incorrect:** Enum member numbers can be freely reordered.
   **Correct:** Public or persisted numeric values are compatibility contracts.

5. **Incorrect:** Static fields initialize in whatever source order seems intuitive across types.
   **Correct:** Cross-type cycles can expose partial initialization and default values.

6. **Incorrect:** `Lazy<T>` automatically fixes circular dependencies.
   **Correct:** It defers creation, but recursively dependent factories can still fail or deadlock.

7. **Incorrect:** `var` means `dynamic` or `object`.
   **Correct:** The compiler infers a fixed static type.

8. **Incorrect:** Locals automatically receive their type's default value.
   **Correct:** C# requires locals to be definitely assigned before they are read.

---

## 3. Operators, Conversion & Overflow

### 🔵 3.1 Difference between implicit and explicit conversion

#### Interview-ready answer

An **implicit conversion** requires no cast syntax because the compiler considers it safe under the language rules. It normally succeeds without losing the source value, such as converting `int` to `long` or a derived-class reference to a base-class reference.

An **explicit conversion** requires cast syntax because information might be lost or the conversion might fail. Examples include `long` to `int`, `double` to `int`, and a base-class reference to a derived-class reference.

#### Code example

```csharp
int itemCount = 100;
long widened = itemCount;       // Implicit numeric conversion

double price = 19.95;
int wholePrice = (int)price;    // Explicit numeric conversion

Animal animal = new Dog();      // Implicit reference conversion
Dog dog = (Dog)animal;          // Explicit reference conversion
```

##### How this code relates to the answer

- Every `int` value fits in a `long`, so `itemCount` can be widened automatically.
- Converting `19.95` to `int` discards the fractional part, producing `19`. The explicit cast makes that potential information loss visible.
- A `Dog` is always an `Animal`, so the upcast is safe and implicit.
- Not every `Animal` is a `Dog`, so the downcast requires an explicit cast and can throw `InvalidCastException` if the runtime object is another subtype.

#### Important nuance

“Implicit” does not universally mean “no precision loss.” Some language-defined numeric conversions, such as `int` to `float`, can lose precision even though they are implicit. The language guarantees that the conversion is available without cast syntax, not that every bit of numeric precision is preserved.

#### Key takeaway

> Implicit means the compiler permits the conversion automatically. Explicit means the programmer must acknowledge possible loss or failure.

---

### 🔵 3.2 Difference between `is`, `as`, and a cast

#### Interview-ready answer

- `is` tests runtime type compatibility and returns `bool`. With pattern matching, it can test and capture the converted value in one operation.
- `as` attempts a reference or nullable conversion and returns `null` when it fails.
- A cast requests an explicit conversion and normally throws when an incompatible runtime value is converted.

For most conditional type checks, I prefer an `is` pattern because it is clear, null-safe, and combines testing with capture. I use a cast when failure indicates a programming error and should throw. I use `as` when a nullable result naturally fits the control flow.

#### Comparison

| Mechanism | Success result | Failure result | Typical use |
|---|---|---|---|
| `value is T item` | `true` and typed variable | `false` | Conditional type handling |
| `value as T` | Converted reference | `null` | Optional reference conversion |
| `(T)value` | Converted value/reference | Usually exception for an invalid runtime cast | Conversion expected to succeed |

#### `is` pattern example

```csharp
static decimal GetDiscount(object value)
{
    if (value is PremiumCustomer customer)
    {
        return customer.DiscountRate;
    }

    return 0m;
}
```

##### How this code relates to the answer

`is PremiumCustomer customer` performs the compatibility test and makes a strongly typed `customer` variable available only in the successful branch. It also returns false for `null`. This avoids testing first and casting again later.

#### `as` example

```csharp
PremiumCustomer? customer = value as PremiumCustomer;

if (customer is not null)
{
    ApplyDiscount(customer.DiscountRate);
}
```

##### How this code relates to the answer

If `value` refers to a `PremiumCustomer`, `customer` receives that reference. If not, it receives `null`; no `InvalidCastException` is thrown. The caller must distinguish conversion failure from a valid reference.

`as` is limited to reference, nullable, and applicable type-parameter conversions. It does not invoke user-defined conversions.

#### Cast example

```csharp
PremiumCustomer customer = (PremiumCustomer)value;
ApplyDiscount(customer.DiscountRate);
```

##### How this code relates to the answer

This code states that the programmer expects `value` to be a `PremiumCustomer`. If that invariant is false, execution fails immediately with `InvalidCastException`. A cast can also perform numeric and user-defined conversions, which `as` cannot.

#### 🟣 Follow-up 1: When would you use each?

##### Use `is` when

- Branching based on runtime type.
- Combining a type test and typed variable.
- Using property, relational, list, or other patterns.
- Failure is an expected branch rather than an exception.

##### Use `as` when

- Working with reference or nullable conversions.
- A nullable result is a natural representation of failure.
- Existing code needs the converted variable outside the immediate condition.

##### Use a cast when

- The conversion is required and expected to succeed.
- Failure means the program violated an invariant.
- Performing numeric conversion.
- Invoking a user-defined conversion operator.

#### 🟣 Follow-up 2: What does each cost?

For ordinary reference conversions:

- `is` performs a runtime compatibility check. An `is` pattern can reuse the successful result.
- `as` performs a runtime compatibility check and returns either the same object reference viewed as the target type or `null`.
- A cast performs a runtime compatibility check and must take the exception path if incompatible.
- Successful reference conversions do not clone the object.
- Failed exception-throwing casts are much more expensive than a normal false/null result.

Exact costs depend on the JIT, target type, inheritance/interface shape, generic context, and surrounding code.

#### Avoid the double-check pattern

```csharp
if (value is PremiumCustomer)
{
    PremiumCustomer customer = (PremiumCustomer)value;
    ApplyDiscount(customer.DiscountRate);
}
```

Prefer:

```csharp
if (value is PremiumCustomer customer)
{
    ApplyDiscount(customer.DiscountRate);
}
```

##### How this code relates to the answer

The first version expresses a type test and then a separate cast. The second asks the compiler for one pattern operation and directly exposes the typed reference. It is clearer and gives the compiler/JIT the best opportunity to avoid redundant work.

#### 🟣 Follow-up 3: Which would you prefer in a hot loop?

I would first avoid repeated runtime type discrimination by improving the design, for example through polymorphism, generics, or pre-grouping values. If a runtime check is genuinely necessary, I usually prefer one `is T item` pattern per iteration.

```csharp
foreach (object item in items)
{
    if (item is Order order)
    {
        total += order.Amount;
    }
}
```

##### How this code relates to the answer

Each iteration performs one conditional type operation and reuses the captured reference. It does not throw for non-orders and does not perform a second explicit cast.

Do not choose solely from folklore. Benchmark representative data because interface checks, class checks, branch predictability, and the distribution of runtime types can dominate the result.

#### Key takeaway

> Prefer `is T value` for conditional processing, `as` for nullable failure, and a cast when success is required or another conversion category is needed.

---

### 🔵 3.3 What do `checked` and `unchecked` do? What is the default for integer overflow?

#### Interview-ready answer

`checked` and `unchecked` control overflow checking for integral arithmetic and integral conversions.

In a `checked` context, overflow throws `OverflowException` at runtime. In an `unchecked` context, excess high-order bits are discarded, so ordinary two's-complement integer operations wrap. The default runtime context for non-constant integral arithmetic is normally unchecked, although project/compiler settings can enable overflow checking globally.

Constant expressions are checked at compile time by default, so a provably overflowing constant expression causes a compilation error unless explicitly placed in an `unchecked` context.

#### Code example

```csharp
int maximum = int.MaxValue;

int wrapped = unchecked(maximum + 1);
Console.WriteLine(wrapped); // -2147483648

try
{
    int result = checked(maximum + 1);
}
catch (OverflowException)
{
    Console.WriteLine("Overflow detected");
}
```

##### How this code relates to the answer

`int.MaxValue + 1` cannot be represented by `int`.

- `unchecked` keeps only the low 32 bits, resulting in `int.MinValue`.
- `checked` detects that the mathematical result is outside the `int` range and throws.

This demonstrates why silent wraparound can corrupt counters, quantities, offsets, or monetary minor-unit calculations.

#### Conversion example

```csharp
long source = 3_000_000_000;

int truncated = unchecked((int)source);

try
{
    int validated = checked((int)source);
}
catch (OverflowException)
{
    Console.WriteLine("The value does not fit in Int32");
}
```

##### How this code relates to the answer

The explicit cast is required because `long` has a wider range than `int`. `unchecked` permits truncation of the high bits. `checked` converts only when the runtime value is representable and otherwise throws.

#### Important boundaries

- `checked` primarily affects integral arithmetic and integral/enum conversions.
- It does not make floating-point arithmetic throw on overflow; floating-point operations can produce infinity or `NaN`.
- Division of an integer by zero throws regardless of `checked`.
- `int.MinValue / -1` is a special integral overflow case that throws.
- User-defined checked operators can define custom behavior, so do not assume they exactly mirror built-in operators.

#### Practical rule

Use checked arithmetic at trust boundaries and where silent wraparound would violate correctness. If intentional wraparound is part of a hashing, cryptographic, bit-manipulation, or ring-buffer algorithm, use `unchecked` explicitly to document that intent.

---

### 🔵 3.4 If you overload `==`, what else must you change?

#### Interview-ready answer

If I overload `==`, I also overload `!=` because C# requires that pair. I then implement consistent equality across:

- `Equals(object?)`
- `IEquatable<T>.Equals(T?)`
- `GetHashCode()`

The equality members must agree: if two values compare equal, they must return the same hash code. For reference types, the operators should also handle `null` correctly.

#### Correct example

```csharp
public sealed class ProductId : IEquatable
{
    public ProductId(Guid value) => Value = value;

    public Guid Value { get; }

    public bool Equals(ProductId? other) =>
        other is not null && Value == other.Value;

    public override bool Equals(object? obj) =>
        obj is ProductId other && Equals(other);

    public override int GetHashCode() => Value.GetHashCode();

    public static bool operator ==(ProductId? left, ProductId? right) =>
        EqualityComparer.Default.Equals(left, right);

    public static bool operator !=(ProductId? left, ProductId? right) =>
        !(left == right);
}
```

##### How this code relates to the answer

- `IEquatable` provides a strongly typed equality path and avoids treating the other operand merely as `object`.
- `Equals(object?)` delegates to the same value comparison.
- `GetHashCode()` derives from the same `Value` used by equality.
- `==` and `!=` are logical opposites and use the same equality definition.
- `EqualityComparer<T>.Default` safely handles both-null and one-null cases without recursively invoking `ProductId.operator ==`.

The result is one coherent equality contract across operators, direct calls, generic collections, and hash-based collections.

#### 🟣 Follow-up: What happens if you do not?

- If `==` is declared without `!=`, the code does not compile; they must be declared as a pair.
- If operators and `Equals` disagree, different APIs produce contradictory answers.
- If equal objects return different hash codes, `Dictionary<TKey,TValue>` and `HashSet<T>` can fail to find logically equal keys or store duplicates.
- The compiler warns when a type overloads equality operators without overriding `Equals` and `GetHashCode`.
- Mutable equality fields can make an object unreachable in a hash-based collection after insertion.

#### Broken-behavior example

```csharp
var first = new ProductId(Guid.Parse("11111111-1111-1111-1111-111111111111"));
var second = new ProductId(Guid.Parse("11111111-1111-1111-1111-111111111111"));

Console.WriteLine(first == second);       // Should be true
Console.WriteLine(first.Equals(second));  // Must also be true

var set = new HashSet { first };
Console.WriteLine(set.Contains(second));  // Must be true
```

##### How this code relates to the answer

The two instances have different identities but represent the same domain value. The operator, `Equals`, and hash code must all use that domain value. Otherwise, code changes behavior depending on whether it uses an operator, an equality comparer, or a hash-based collection.

#### Key takeaway

> Equality is a contract, not one operator. Implement the complete, consistent contract.

---

### 🔵 3.5 What are user-defined conversions? When do they backfire?

#### Interview-ready answer

User-defined conversions are `public static implicit` or `explicit operator` members that define conversions to or from a user-defined type.

An implicit conversion should be unsurprising, non-throwing, and not lose meaningful information. If conversion can fail, be expensive, perform I/O, or lose information, it should usually be explicit or replaced by a named factory/parse method.

They backfire when hidden conversions make overload selection surprising, introduce accidental allocations or work, throw from apparently harmless assignments, lose data, or create ambiguity between multiple conversion paths.

#### Code example

```csharp
public readonly struct Percentage
{
    private readonly decimal _value;

    public Percentage(decimal value)
    {
        if (value is < 0m or > 100m)
        {
            throw new ArgumentOutOfRangeException(nameof(value));
        }

        _value = value;
    }

    public static implicit operator decimal(Percentage value) => value._value;

    public static explicit operator Percentage(decimal value) => new(value);
}
```

##### How this code relates to the answer

Converting `Percentage` to `decimal` is implicit because every valid percentage already contains a decimal and the operation cannot fail or lose information.

Converting arbitrary `decimal` to `Percentage` is explicit because validation can throw when the value is outside `0` to `100`. Cast syntax makes that risk visible to the caller.

```csharp
Percentage discount = (Percentage)15m;
decimal numericDiscount = discount;
```

#### When conversions backfire

##### Hidden failure

```csharp
public static implicit operator Percentage(decimal value) => new(value);
```

An assignment such as `Percentage value = 500m;` would look harmless but throw. That violates normal expectations for an implicit conversion.

##### Hidden allocation or expensive work

An implicit conversion that parses text, opens a connection, queries a service, or creates a large object hides meaningful cost behind assignment or method-call syntax.

##### Lossy conversion

Implicitly converting a high-precision domain value into a lower-precision primitive can silently change its meaning.

##### API ambiguity

Multiple conversions can make it unclear which overload should be selected or can cause compilation ambiguity after a new overload is added.

#### 🟣 Follow-up: How do they interact with overload resolution?

User-defined implicit conversions participate when the compiler builds the candidate set and determines which function member is better. Standard conversions are generally preferred over paths requiring user-defined conversion, but competing user-defined paths can still make calls surprising or ambiguous.

```csharp
public readonly struct CustomerNumber
{
    private readonly int _value;

    public CustomerNumber(int value) => _value = value;

    public static implicit operator int(CustomerNumber value) => value._value;
    public static implicit operator string(CustomerNumber value) => value._value.ToString();
}

static void Print(int value) => Console.WriteLine("int");
static void Print(string value) => Console.WriteLine("string");

CustomerNumber number = new(42);
// Print(number); // Can be ambiguous: both conversions are available
```

##### How this code relates to the answer

The argument is neither already an `int` nor already a `string`. The compiler can reach both overloads through a user-defined implicit conversion, and neither target is necessarily better. The convenience operators make a simple call ambiguous.

A clearer design might expose `number.Value`, `number.ToString()`, or named conversion methods instead of two broad implicit conversions.

#### Additional rules

- The source or target must be the user-defined type declaring the conversion.
- You cannot redefine an existing standard conversion between the same source and target.
- `is` and `as` do not invoke user-defined conversions.
- A cast expression can invoke a user-defined explicit conversion.
- Avoid conversion chains that force readers to understand several hidden steps.

#### Key takeaway

> User-defined conversions should model an obvious representation change, not hide validation, business logic, I/O, or substantial work.

---

### 🔵 3.6 `a == b` versus `a.Equals(b)` for strings: which would you use and why?

#### Interview-ready answer

For a simple null-safe ordinal equality check, `a == b` is perfectly valid because `string` overloads `==` to compare contents, not references.

For production code where comparison rules matter, I prefer `string.Equals(a, b, StringComparison.Ordinal)` or `OrdinalIgnoreCase`. It states the intended comparison explicitly, handles both operands being null, and avoids accidental culture-sensitive behavior.

I avoid `a.Equals(b)` when `a` might be null because it throws `NullReferenceException`.

#### Code example

```csharp
string? first = GetFirstValue();
string? second = GetSecondValue();

bool operatorResult = first == second;
bool explicitResult = string.Equals(
    first,
    second,
    StringComparison.Ordinal);
```

##### How this code relates to the answer

Both expressions are null-safe and compare string contents. The second is more explicit about comparison rules. `Ordinal` compares the underlying code-unit sequence and is usually appropriate for identifiers, keys, protocol tokens, paths under a specified convention, and other non-linguistic data.

#### 🟣 Why not instance `Equals` when null is possible?

```csharp
string? first = null;
string? second = "value";

// bool result = first.Equals(second); // NullReferenceException
bool safe = string.Equals(first, second, StringComparison.Ordinal);
```

##### How this code relates to the answer

The instance call requires an object on which to invoke `Equals`. The static method accepts two nullable references and therefore handles null safely.

#### When to use other comparison modes

- `Ordinal`: machine identifiers and exact technical values.
- `OrdinalIgnoreCase`: case-insensitive technical values when ordinal rules match the domain.
- `CurrentCulture`: text presented and sorted for the current user.
- `InvariantCulture`: limited culture-aware scenarios requiring stable linguistic behavior.

Use the same comparison semantics for equality, ordering, and hashing. For example, pass `StringComparer.OrdinalIgnoreCase` to dictionaries that use case-insensitive keys.

#### Key takeaway

> `==` is concise and content-based for strings. `string.Equals` with `StringComparison` is preferable when the comparison contract should be explicit.

---

### 🔵 3.7 Difference between `Convert.ToInt32`, `int.Parse`, and a cast

#### Interview-ready answer

They solve different conversion problems:

- A **cast** uses language-defined or user-defined conversions between compatible runtime types. It does not parse numeric text.
- `int.Parse` parses a string or character span as an integer and throws for null, invalid format, or out-of-range input.
- `Convert.ToInt32` converts supported base types, strings, or `IConvertible` objects. Its overload behavior differs by source type. For example, a null string converts to `0`, and floating-point values are rounded rather than simply truncated.

For untrusted text, I normally use `int.TryParse` instead of exception-driven control flow.

#### Code example

```csharp
double value = 12.7;

int castResult = (int)value;
int convertResult = Convert.ToInt32(value);
int parseResult = int.Parse("12");

Console.WriteLine(castResult);    // 12
Console.WriteLine(convertResult); // 13
Console.WriteLine(parseResult);   // 12
```

##### How this code relates to the answer

- `(int)value` performs an explicit numeric conversion and truncates the fractional part toward zero.
- `Convert.ToInt32(double)` rounds to the nearest 32-bit integer, using midpoint-to-even behavior.
- `int.Parse` interprets numeric characters. It starts from text, not from the binary `double` value.

The methods are therefore not interchangeable even if all produce an `int`.

#### Null behavior

```csharp
string? text = null;

int converted = Convert.ToInt32(text); // 0
// int parsed = int.Parse(text!);       // ArgumentNullException
```

##### How this code relates to the answer

The string overload of `Convert.ToInt32` defines null as zero. `int.Parse` requires text representing an integer and rejects null. This difference can hide missing data if `Convert.ToInt32` is used without deliberate null handling.

#### A cast does not parse a string

```csharp
object value = "123";

// int number = (int)value; // InvalidCastException
int parsed = int.Parse((string)value);
```

##### How this code relates to the answer

The object contains a `string`, not a boxed `int`. Casting does not interpret the characters. The code must first treat the object as a string and then parse its textual content.

#### Safer input example

```csharp
if (int.TryParse(input, out int number))
{
    Process(number);
}
else
{
    ReportValidationError("Enter a valid whole number.");
}
```

##### How this code relates to the answer

Invalid user input is expected, so `TryParse` returns `false` instead of throwing. This makes the validation path explicit and avoids using exceptions for routine control flow.

#### Practical selection rule

- Use a cast when the source is already a compatible numeric/reference value and cast semantics are intended.
- Use `Parse` when valid text is required and invalid text is exceptional.
- Use `TryParse` for user input and other expected validation failures.
- Use `Convert` when intentionally converting among supported base types, while accounting for its null and rounding rules.

---

### 🔵 3.8 What does `??=` do? When does the right-hand side evaluate?

#### Interview-ready answer

The null-coalescing assignment operator `??=` assigns its right-hand value only when the left-hand operand is currently null. If the left side is non-null, the right-hand expression is not evaluated.

The left side must be an assignable variable, property, or indexer element. The operator is useful for lazy fallback assignment, but it is not by itself a general thread-safe initialization mechanism.

#### Code example

```csharp
List<string>? names = null;

names ??= CreateNames();
names ??= CreateNames();

static List<string> CreateNames()
{
    Console.WriteLine("Creating list");
    return new List<string>();
}
```

##### How this code relates to the answer

- On the first statement, `names` is null, so `CreateNames()` runs and its result is assigned.
- On the second statement, `names` is already non-null, so `CreateNames()` is skipped.
- “Creating list” is printed once.

This short-circuiting matters when the right-hand side allocates, performs work, or has side effects.

#### Equivalent intent

```csharp
if (names is null)
{
    names = CreateNames();
}
```

`??=` expresses this intent more compactly. For properties and indexers, the language also avoids treating the construct as a naive textual expansion that repeatedly evaluates the left-side receiver/index expression.

#### Concurrency warning

```csharp
private static ExpensiveService? _service;

public static ExpensiveService Service =>
    _service ??= new ExpensiveService();
```

##### How this code relates to the answer

This is concise lazy initialization, but two threads can both observe `_service` as null and create two instances. One eventually remains assigned, but duplicate construction and side effects may occur.

Use `Lazy<T>`, locking, dependency injection, or appropriate interlocked publication when exactly-once thread-safe initialization is required.

#### Key takeaway

> `??=` evaluates and assigns the right side only when the left side is null; it does not automatically provide synchronization.

---

### 🔵 3.9 Difference between a reference conversion and a boxing conversion

#### Interview-ready answer

A **reference conversion** changes the compile-time view of an existing object reference. It does not copy the object or create a new object. Examples include derived-to-base, class-to-interface, and reference-to-`object` conversions.

A **boxing conversion** takes a value type, allocates an object representation on the managed heap, and copies the value into that object. The result is a reference to the new box.

#### Reference-conversion example

```csharp
Dog dog = new();
Animal animal = dog;
object value = animal;

Console.WriteLine(ReferenceEquals(dog, animal)); // True
Console.WriteLine(ReferenceEquals(animal, value)); // True
```

##### How this code relates to the answer

All three variables refer to the same `Dog` object. The conversions only change the static type through which the object is viewed. There is no additional `Dog` allocation and no copy of its fields.

#### Boxing example

```csharp
int number = 42;
object boxed = number;

number = 100;

Console.WriteLine(number); // 100
Console.WriteLine(boxed);  // 42
```

##### How this code relates to the answer

`object boxed = number` cannot merely reinterpret a reference because `number` contains the integer value directly. The runtime creates a box and copies `42` into it. Changing the original variable later does not change the boxed copy.

#### Interface contrast

```csharp
Dog dog = new();
IRunnable runningDog = dog; // Reference conversion; no boxing

int number = 42;
IComparable comparable = number; // Boxing conversion
```

##### How this code relates to the answer

`Dog` is already a reference-type object, so converting its reference to an implemented interface only changes the reference's view. `int` is a value type, so representing it as the `IComparable` interface requires an object reference and therefore boxes it.

Constrained generic calls can sometimes invoke a value type's interface implementation without boxing, which is one reason generic algorithms can outperform object/interface-based non-generic code.

#### Cost comparison

##### Reference conversion

- Usually no allocation.
- No object-data copy.
- May require a runtime compatibility check for downcasts.
- Interface dispatch can have its own runtime cost.

##### Boxing conversion

- Usually allocates a managed object.
- Copies the value into the box.
- Adds GC pressure and indirection.
- Unboxing later requires an exact-type check and value extraction.

#### Key takeaway

> A reference conversion reuses an existing object reference. Boxing creates an object representation and copies a value into it.

---

### Quick Revision

#### 30-second answer

Implicit conversions need no syntax because the language considers them safe enough to apply automatically; explicit conversions require a cast because they may lose information or fail. Use `is T value` for conditional type handling, `as` for nullable reference-conversion failure, and a cast when conversion must succeed or numeric/user-defined conversion is required. `checked` throws on integral overflow, while the usual runtime default is unchecked wraparound. If `==` is overloaded, implement `!=`, `Equals`, `IEquatable<T>`, and a consistent `GetHashCode`. User-defined implicit conversions should not fail, lose data, or hide expensive work. For strings, `==` is content-based and null-safe, but `string.Equals` with `StringComparison` makes semantics explicit. Casts convert compatible values, `Parse` interprets text, and `Convert` applies its own base-type, null, and rounding rules. `??=` evaluates the right side only when the left side is null. Reference conversions reuse an existing object; boxing allocates and copies a value.

#### Common interview traps

1. **Incorrect:** Every implicit numeric conversion preserves exact precision.
   **Correct:** Some implicit floating-point conversions can lose precision.

2. **Incorrect:** `is` followed by a cast is always the best pattern.
   **Correct:** Prefer `is T value` to test and capture together.

3. **Incorrect:** Integer overflow always throws.
   **Correct:** Ordinary runtime integer arithmetic is usually unchecked unless configured or explicitly checked.

4. **Incorrect:** Overloading `==` alone defines complete equality.
   **Correct:** Equality operators, `Equals`, and `GetHashCode` must form one consistent contract.

5. **Incorrect:** Implicit user-defined conversions are merely convenient syntax.
   **Correct:** They participate in overload resolution and can create ambiguity or hidden work.

6. **Incorrect:** String `==` compares references.
   **Correct:** `string` overloads it to compare contents.

7. **Incorrect:** `(int)"123"` parses text.
   **Correct:** Use `Parse` or `TryParse`; casting does not interpret characters.

8. **Incorrect:** `Convert.ToInt32(double)` behaves like `(int)double`.
   **Correct:** `Convert` rounds, while the cast truncates toward zero.

9. **Incorrect:** `??=` guarantees exactly-once initialization across threads.
   **Correct:** It short-circuits on non-null but does not provide general synchronization.

10. **Incorrect:** Converting any value to an interface is just a reference conversion.
    **Correct:** A value type normally boxes when converted to an interface; a reference type does not.

---

## 4. Control Flow & Pattern Matching

### 🔵 4.1 Difference between a switch statement and a switch expression

#### Interview-ready answer

A **switch statement** chooses a block of statements to execute. It is appropriate when each case performs commands, contains multiple steps, changes state, exits a loop, or needs statement-oriented control flow.

A **switch expression** evaluates to a value. Each arm contains a pattern, an optional `when` guard, and a result expression. It is usually more concise for mapping one input to one output and encourages exhaustive handling.

#### Comparison

| Area | Switch statement | Switch expression |
|---|---|---|
| Purpose | Execute statements | Produce a value |
| Syntax | `case`, colon, statements | Pattern, `=>`, result expression |
| Result | No direct value | Entire construct has a value |
| Exhaustiveness | `default` usually optional | Compiler analyzes completeness and warns when non-exhaustive |
| Multiple actions | Natural | Usually delegate to a method or use a block outside the expression |
| Fall-through | Restricted; explicit `goto case` is possible | No fall-through between arms |
| Best fit | Workflow and side effects | Classification and transformation |

#### Switch statement example

```csharp
static void ProcessOrder(Order order)
{
    switch (order.Status)
    {
        case OrderStatus.Pending:
            ReserveInventory(order);
            SendConfirmation(order);
            break;

        case OrderStatus.Cancelled:
            ReleaseInventory(order);
            break;

        default:
            LogNoAction(order);
            break;
    }
}
```

##### How this code relates to the answer

Each case performs one or more operations with side effects. The purpose is not to compute a single value, so a statement is the clearer form. `break` completes the selected case and exits the switch.

#### Switch expression example

```csharp
static decimal GetDiscount(Customer customer) => customer switch
{
    { IsVip: true } => 0.20m,
    { YearsActive: >= 5 } => 0.10m,
    _ => 0m
};
```

##### How this code relates to the answer

The expression maps one `Customer` to one `decimal`. Arms are tested from top to bottom, so a VIP receives `20%` even if also active for five years. `_` handles every remaining input and makes the expression exhaustive.

#### Practical rule

Use a switch expression when the sentence is “given this input, return this value.” Use a switch statement when the sentence is “given this input, perform these actions.”

---

### 🔵 4.2 What is fall-through? How does C# restrict it?

#### Interview-ready answer

Fall-through means execution finishes one case body and continues directly into the next case body without another match test.

Unlike C and C++, C# prohibits implicit fall-through from a non-empty case section into another case. Every reachable non-empty section must end with a control transfer such as `break`, `return`, `throw`, `goto case`, or `goto default`.

C# does allow multiple case labels to share one body when there are no statements between those labels.

#### Shared-body example

```csharp
switch (day)
{
    case DayOfWeek.Saturday:
    case DayOfWeek.Sunday:
        Console.WriteLine("Weekend");
        break;

    default:
        Console.WriteLine("Weekday");
        break;
}
```

##### How this code relates to the answer

`Saturday` and `Sunday` share the same statement section. This is legal because the first label has no body that can accidentally continue into the second. Both labels route into the `Weekend` body.

#### Illegal implicit fall-through

```csharp
switch (status)
{
    case Status.New:
        Console.WriteLine("New");
        // Compilation error if execution can continue into the next case.

    case Status.Active:
        Console.WriteLine("Active");
        break;
}
```

##### How this code relates to the answer

After printing `New`, execution could reach the next label. C# rejects this because it is often accidental and difficult to maintain. The programmer must state the intended transfer explicitly.

#### Why the restriction is useful

- Prevents missing-`break` defects.
- Makes control flow visible.
- Keeps adding or reordering cases safer.
- Still permits deliberate reuse through grouped labels or `goto case`.

---

### 🔵 4.3 What is a property pattern, relational pattern, and list pattern?

#### Interview-ready answer

A **property pattern** reads properties or fields and recursively matches their values. A **relational pattern** compares its input with a constant using `<`, `<=`, `>`, or `>=`. A **list pattern** matches the shape and elements of an indexable sequence, optionally using a slice pattern such as `..`.

Patterns describe the type, value, or shape required for a match and can be nested and combined.

#### Property pattern

```csharp
static bool CanShip(Order? order) => order is
{
    Customer.IsActive: true,
    Address.CountryCode: "IN",
    Total: > 0m
};
```

##### How this code relates to the answer

The pattern checks several pieces of object shape in one expression:

1. `order` must be non-null.
2. `Customer` and `Address` must support the nested member access required for a successful match.
3. `Customer.IsActive` must be `true`.
4. `Address.CountryCode` must equal `"IN"`.
5. `Total` must satisfy the nested relational pattern `> 0m`.

It tests data without manually writing a chain of temporary variables and null checks.

#### Relational and logical patterns

```csharp
static string ClassifyTemperature(int value) => value switch
{
    < 0 => "Freezing",
    >= 0 and < 20 => "Cool",
    >= 20 and <= 30 => "Comfortable",
    > 30 => "Hot"
};
```

##### How this code relates to the answer

Each relational pattern compares `value` with a constant. `and` combines two constraints into a range. The arms cover every integer, so no discard arm is needed.

#### List pattern

```csharp
static string Classify(int[] values) => values switch
{
    [] => "Empty",
    [0] => "Single zero",
    [1, 2, 3] => "Exact sequence",
    [0, .., 0] => "Starts and ends with zero",
    [_, _] => "Any two elements",
    _ => "Other"
};
```

##### How this code relates to the answer

- `[]` requires length zero.
- `[0]` requires length one and element zero.
- `[1, 2, 3]` requires exact length and element values.
- `[0, .., 0]` requires at least two items, with zero at both ends; `..` accepts the middle portion.
- `[_, _]` accepts any sequence of exactly two elements.

Arms are checked in source order, so more specific shapes should normally appear before broader ones.

#### 🟣 Follow-up 1: How does a list pattern lower to IL?

There is no dedicated “list pattern” IL instruction. The C# compiler lowers it into ordinary operations supported by the input type, typically:

1. Evaluate the input once.
2. Check for null when required.
3. Read `Length` or `Count`.
4. Compare the required length or minimum length.
5. Access needed elements through an indexer, such as `[0]` and `[Length - 1]`.
6. Apply nested patterns to those element values.
7. Materialize or expose a slice only when the slice is captured and the type supports the required range/slice operation.
8. Branch according to success or failure.

Conceptually, this:

```csharp
bool IsFramed(int[] values) => values is [0, .., 0];
```

resembles:

```csharp
bool IsFramed(int[] values)
{
    return values is not null
        && values.Length >= 2
        && values[0] == 0
        && values[values.Length - 1] == 0;
}
```

##### How this code relates to the answer

The conceptual form demonstrates that an uncaptured `..` does not require the middle elements to be copied. The pattern only needs the length and boundary-element checks. Exact generated IL is compiler-version and input-type dependent, so do not promise a specific instruction sequence.

For custom list-pattern-compatible types, property getters and indexers may execute user code. They should be predictable and inexpensive when patterns are used frequently.

#### Slice-capture consideration

```csharp
if (values is [0, .. var middle, 0])
{
    Process(middle);
}
```

##### How this code relates to the answer

Because the slice is captured, the compiler must obtain a representation of the middle portion using operations supported by the input type. Depending on that type, slicing can create a view or allocate/copy. Measure when it is within a hot path.

#### 🟣 Follow-up 2: What is the evaluation order in `and`, `or`, and `not`?

The first rule is precedence:

1. `not`
2. `and`
3. `or`

Therefore:

```csharp
not >= 0 and < 10
```

parses as:

```csharp
(not (>= 0)) and (< 10)
```

Use parentheses whenever the intended grouping is not immediately clear.

The second rule is more subtle: do not rely on left-to-right evaluation of sibling subpatterns in a logical pattern. The language/compiler can reorder certain pattern tests, particularly to optimize type tests and relational checks. Patterns should therefore be observational tests, not a mechanism for sequencing side effects.

#### Safe example

```csharp
bool IsPercentage(int value) => value is >= 0 and <= 100;

bool IsOutsidePercentage(int value) =>
    value is < 0 or > 100;

bool IsNotZero(int value) => value is not 0;
```

##### How this code relates to the answer

Each subpattern performs a pure comparison, so reordering does not change observable behavior. Parentheses can be added for communication even when precedence already gives the intended parse.

#### Design warning

Property getters and indexers used by patterns should not rely on a particular sibling-test order. Avoid getters that mutate state, consume streams, advance iterators, or return different values on repeated access.

---

### 🔵 4.4 What does exhaustiveness mean in a switch expression?

#### Interview-ready answer

A switch expression is **exhaustive** when at least one arm can handle every possible input value. The compiler analyzes the patterns and warns when it can identify an uncovered case.

If a non-exhaustive switch expression receives an unmatched value at runtime, it throws `SwitchExpressionException` on modern .NET runtimes. I usually add an explicit fallback that throws a more meaningful exception at a boundary, especially for enums whose underlying integral type permits unnamed values.

#### Exhaustive Boolean example

```csharp
static string Describe(bool value) => value switch
{
    true => "Enabled",
    false => "Disabled"
};
```

##### How this code relates to the answer

A non-nullable `bool` has only two possible values. The two arms cover both, so the expression is exhaustive without `_`.

#### Enum example

```csharp
public enum PaymentStatus
{
    Pending,
    Completed,
    Failed
}

static string Describe(PaymentStatus status) => status switch
{
    PaymentStatus.Pending => "Pending",
    PaymentStatus.Completed => "Completed",
    PaymentStatus.Failed => "Failed",
    _ => throw new ArgumentOutOfRangeException(nameof(status), status, null)
};
```

##### How this code relates to the answer

The named members are covered, while `_` protects against unnamed values such as `(PaymentStatus)999`. Enums can contain underlying integral values that have no declared member, so named members alone do not represent every runtime value.

#### 🟣 Follow-up 1: What happens when a new enum value is added?

If the switch lists all known enum members and has no catch-all arm, recompiling the consumer against the updated enum typically produces a non-exhaustiveness warning. If the old consumer is not recompiled, it cannot gain a new arm automatically; receiving the new value can reach the runtime unmatched-value behavior.

If the switch has `_`, it remains exhaustive and no compiler diagnostic tells you that a new enum member deserves explicit behavior. The fallback handles it, possibly by throwing.

#### Versioning example

```csharp
static decimal Fee(PaymentMethod method) => method switch
{
    PaymentMethod.Card => 10m,
    PaymentMethod.BankTransfer => 5m,
    _ => throw new ArgumentOutOfRangeException(nameof(method), method, null)
};
```

##### How this code relates to the answer

Adding `PaymentMethod.Wallet` does not make this source non-exhaustive because `_` already covers it. At runtime, `Wallet` throws until the mapping is updated. This is safe failure behavior, but it is not a compile-time notification.

#### 🟣 Follow-up 2: How do you make it a compile-time failure?

C# reports non-exhaustive switch expressions as warnings, not universally as language errors. To make the build fail, promote the relevant diagnostic to an error in project configuration.

```xml
<PropertyGroup>
  <WarningsAsErrors>$(WarningsAsErrors);CS8509</WarningsAsErrors>
</PropertyGroup>
```

Then omit a catch-all arm when you intentionally want the compiler to validate the known closed set:

```csharp
static decimal Fee(PaymentMethod method) => method switch
{
    PaymentMethod.Card => 10m,
    PaymentMethod.BankTransfer => 5m
};
```

##### How this code relates to the answer

When another named value is added and this project recompiles, warning `CS8509` becomes a build error. However, enum values outside the named members are still possible at runtime. There is a design tension:

- Omitting `_` improves update detection during recompilation.
- Adding `_ => throw ...` gives explicit runtime defense and a clearer exception.

Teams often use tests or analyzers to combine explicit-member enforcement with a defensive runtime fallback.

#### 🟣 Follow-up 3: What about a sealed hierarchy?

A sealed class is closed for derivation, but a base type with several known sealed subclasses is not automatically a language-level closed union. Assemblies can evolve, and C# generally cannot prove that a type-pattern switch over the base reference lists every possible runtime subtype.

```csharp
public abstract record PaymentResult;
public sealed record Success(string TransactionId) : PaymentResult;
public sealed record Failure(string Error) : PaymentResult;

static string Message(PaymentResult result) => result switch
{
    Success success => $"Completed: {success.TransactionId}",
    Failure failure => $"Failed: {failure.Error}",
    null => throw new ArgumentNullException(nameof(result)),
    _ => throw new UnreachableException()
};
```

##### How this code relates to the answer

Although the two current subclasses are sealed, `PaymentResult` itself is abstract rather than sealed and another subtype can be added later. `_` is needed for robust exhaustiveness. C# records plus inheritance do not automatically create a discriminated union with compiler-enforced closed-case exhaustiveness.

If compile-time closed-union behavior is essential, use a representation the compiler can fully analyze, employ a dedicated union type/source generator/analyzer, or centralize dispatch in the hierarchy through abstract members.

#### Key takeaway

> Exhaustiveness means every possible input matches. Enums and class hierarchies have openness/versioning details that make a defensive fallback important.

---

### 🔵 4.5 When does a switch on a string compile to a jump table versus a series of comparisons?

#### Interview-ready answer

A string switch does not directly use the IL `switch` jump-table instruction on string references, because that instruction dispatches on integral values. The compiler lowers a string switch using an implementation-dependent decision structure.

For a small number of cases, this is often a sequence or tree of ordinal string comparisons. For larger or favorable case sets, the compiler may discriminate by a string hash, length, or selected characters and then confirm the full string to handle collisions. An integral jump table may appear inside that generated discriminator, but there is no stable source-level threshold or guarantee.

#### Small switch example

```csharp
static int ParseCommand(string command) => command switch
{
    "start" => 1,
    "stop" => 2,
    "status" => 3,
    _ => 0
};
```

##### How this code relates to the answer

The compiler can efficiently lower a small set into a few ordinal equality tests. Building or calculating a more complex discriminator could cost more than the comparisons it avoids.

#### Larger dispatch concept

For many literals, generated logic might conceptually resemble:

```csharp
switch (command.Length)
{
    case 4:
        // Further character tests, then full string equality.
        break;
    case 5:
        // Further character tests, then full string equality.
        break;
}
```

or a compiler-generated hash followed by full equality checks.

##### How this code relates to the answer

Length, character, or hash checks narrow the candidates. A final equality comparison is still necessary to guarantee correctness because different strings can share the same length, selected characters, or hash.

#### Interview correction

Do not answer with a fixed rule such as “seven cases use a dictionary” or “strings always become a hash table.” Those observations have varied across compiler versions and are implementation details. <Entity>Roslyn</Entity> can change its lowering strategy, and the JIT can further transform generated IL.

#### Hot-path guidance

- First choose a readable switch.
- Benchmark the exact target framework, compiler, and realistic input distribution.
- Inspect IL and native code when results matter.
- Consider `FrozenDictionary`, `Dictionary`, a parser, trie, or generated lookup only when measurements justify it.
- Include string length and comparison cost in the analysis, not only case count.

---

### 🔵 4.6 What does `goto case` do, and when would you use it?

#### Interview-ready answer

`goto case` explicitly transfers control from one switch section to another case label in the same switch. `goto default` transfers to the default section.

It is C#'s explicit alternative to implicit fall-through. I use it rarely, only when multiple inputs genuinely share a common processing tail and extracting that shared behavior into a method would be less clear.

#### Code example

```csharp
switch (command)
{
    case "reset-and-start":
        ResetState();
        goto case "start";

    case "start":
        StartService();
        break;

    case "stop":
        StopService();
        break;

    default:
        ReportUnknownCommand(command);
        break;
}
```

##### How this code relates to the answer

`"reset-and-start"` first resets state and then deliberately transfers to the `"start"` case, reusing `StartService()`. The transfer is visible and explicit, unlike accidental C-style fall-through.

#### When to avoid it

Avoid `goto case` when:

- The target case contains unrelated assumptions.
- Several cases jump in multiple directions.
- Refactoring one case could silently change another.
- A named helper method would better explain the shared operation.

#### Clearer alternative

```csharp
case "reset-and-start":
    ResetState();
    StartService();
    break;
```

or:

```csharp
case "reset-and-start":
    ResetAndStart();
    break;
```

##### How this code relates to the answer

A small amount of duplication or a well-named helper can be easier to understand than non-local transfer. Use `goto case` only when it makes the control flow more obvious, not merely shorter.

---

### 🔵 4.7 When would you use pattern matching versus polymorphism?

#### Interview-ready answer

I use **pattern matching** when the operation belongs to the consumer, the set of operations changes more often than the data variants, or I am classifying external/data-carrier shapes that I do not control.

I use **polymorphism** when behavior is intrinsic to each subtype, new subtypes are expected, and each subtype should own its implementation behind a stable virtual or interface contract.

This is an expression-problem trade-off:

- Pattern matching makes adding a new operation easy but adding a new variant requires updating switches.
- Polymorphism makes adding a new subtype easy but adding a new operation can require changing the abstraction and implementations.

#### Pattern-matching example

```csharp
public abstract record Shape;
public sealed record Circle(double Radius) : Shape;
public sealed record Rectangle(double Width, double Height) : Shape;

static double Area(Shape shape) => shape switch
{
    Circle circle => Math.PI * circle.Radius * circle.Radius,
    Rectangle rectangle => rectangle.Width * rectangle.Height,
    null => throw new ArgumentNullException(nameof(shape)),
    _ => throw new NotSupportedException($"Unsupported shape: {shape.GetType().Name}")
};
```

##### How this code relates to the answer

The consumer owns the `Area` operation and selects behavior by runtime shape. This is compact when the variants are simple data records and there are only a few centralized operations.

The weakness appears when many parts of the system repeat switches over `Shape`. Adding `Triangle` then requires finding and updating every relevant switch.

#### Polymorphic example

```csharp
public abstract record Shape
{
    public abstract double Area { get; }
}

public sealed record Circle(double Radius) : Shape
{
    public override double Area => Math.PI * Radius * Radius;
}

public sealed record Rectangle(double Width, double Height) : Shape
{
    public override double Area => Width * Height;
}
```

##### How this code relates to the answer

Each subtype owns the behavior that depends on its own state. Calling `shape.Area` uses virtual dispatch and does not require the caller to know the concrete type. Adding `Triangle` requires implementing `Area`, and the compiler enforces that obligation for the abstract member.

The trade-off is that adding many unrelated operations can bloat the base abstraction or require visitor-style designs.

#### 🟣 Follow-up 1: What signals tell you to switch from pattern matching to polymorphism?

Move toward polymorphism when:

- The same type switch appears in several places.
- Every new subtype requires edits across many switches.
- Branches mostly call subtype-specific behavior.
- The base abstraction is under your control.
- Subtypes have stable invariants and behavior.
- You want subtype authors to be forced to implement an operation.
- Open extension by new implementations matters.

Move toward pattern matching when:

- Types are external, generated, DTO-like, or otherwise cannot be changed.
- You need an operation that should not belong to the domain object.
- Data variants are stable but new projections/operations are frequent.
- Matching combines type with properties, ranges, nulls, and sequence shapes.
- Behavior belongs to an application boundary such as serialization, UI formatting, or protocol translation.
- A virtual method would couple the domain to infrastructure concerns.

#### Repeated-switch smell

```csharp
static double Area(Shape shape) => shape switch { /* cases */ };
static double Perimeter(Shape shape) => shape switch { /* same type cases */ };
static void Draw(Shape shape) => /* another switch over the same types */;
```

##### How this code relates to the answer

Repeating the same variant list is a signal that behavior may belong with the subtype or that a visitor/strategy is needed. A new subtype can otherwise cause scattered modifications and forgotten cases.

It is only a signal, not an automatic rule. Serialization and UI projections may validly remain outside the domain model.

#### 🟣 Follow-up 2: What is the cost of each?

##### Pattern matching costs

- Runtime type tests, property/indexer access, comparisons, and branches.
- Branch-prediction cost when input variants are unpredictable.
- Possible slice/materialization cost for some list patterns.
- Larger centralized methods can hurt maintainability and sometimes code generation.
- No allocation is inherently required by the pattern itself, although getters, deconstruction, conversions, or captured slices may allocate.

##### Polymorphism costs

- Virtual or interface dispatch can add indirection and inhibit inlining when the JIT cannot devirtualize.
- Interface calls on value types can box in non-generic/interface-typed scenarios.
- Object-oriented designs may introduce more objects, indirection, and allocation depending on representation.
- Modern JITs can devirtualize and inline calls when the concrete type is known or type profiles permit optimization.

#### Hot-loop guidance

Neither technique is universally faster. A compact type switch can outperform unpredictable virtual dispatch, while devirtualized polymorphism can be extremely cheap. Data layout, allocation, cache locality, branch predictability, and JIT knowledge often matter more than the syntax.

For performance-sensitive code:

1. Choose the clearest correct design.
2. Remove avoidable allocations.
3. Benchmark realistic type distributions.
4. Inspect JIT-generated assembly where necessary.
5. Change the design only when measurements show meaningful benefit.

#### Hybrid design

A practical system often combines both:

- Polymorphism for core domain behavior.
- Pattern matching at boundaries for parsing, API mapping, logging, UI rendering, and exceptional cross-cutting projections.

#### Key takeaway

> Use polymorphism to put stable intrinsic behavior behind an extensible type contract. Use pattern matching to classify known shapes for consumer-owned operations.

---

### Quick Revision

#### 30-second answer

A switch statement executes statements, while a switch expression maps an input to a value and is analyzed for exhaustiveness. C# blocks implicit fall-through from non-empty cases but permits grouped labels and explicit `goto case`. Property patterns inspect members, relational patterns compare with constants, and list patterns check length and indexed elements; they lower to ordinary checks and branches rather than special IL. Logical-pattern precedence is `not`, then `and`, then `or`, and code should not depend on sibling-test evaluation order. An exhaustive switch covers every possible input; enum and hierarchy versioning still require care. String-switch lowering is a compiler implementation detail and may use comparisons, hashes, lengths, characters, or internal integral dispatch. Use pattern matching for consumer-owned operations on known shapes, and polymorphism when behavior belongs to extensible subtypes.

#### Common interview traps

1. **Incorrect:** A switch expression is just shorter statement syntax.
   **Correct:** It is a value-producing expression with arm-based pattern matching.

2. **Incorrect:** C# supports normal C-style fall-through.
   **Correct:** Non-empty sections cannot fall through implicitly.

3. **Incorrect:** List patterns enumerate every sequence.
   **Correct:** They use supported length/count and indexing semantics; they do not work over arbitrary `IEnumerable<T>` merely by enumerating it.

4. **Incorrect:** `and` and `or` should be used to sequence side effects.
   **Correct:** Patterns should be pure tests; do not depend on sibling-test order.

5. **Incorrect:** Covering every named enum member covers every runtime enum value.
   **Correct:** An enum can contain unnamed underlying integral values.

6. **Incorrect:** Adding `_` ensures the compiler reports future enum members.
   **Correct:** `_` already covers them, so no missing-arm warning is produced.

7. **Incorrect:** A base type with sealed children is a compiler-enforced closed union.
   **Correct:** The hierarchy can usually gain another subtype unless represented/enforced by another mechanism.

8. **Incorrect:** A string switch always becomes a jump table or dictionary after a fixed number of cases.
   **Correct:** Lowering is compiler-version-dependent and selected heuristically.

9. **Incorrect:** `goto case` is accidental fall-through.
   **Correct:** It is an explicit control transfer to another case in the same switch.

10. **Incorrect:** Polymorphism is always faster than pattern matching, or vice versa.
    **Correct:** JIT optimization, branches, data layout, and workload determine performance.

---

## 5. Methods & Parameters

### 🔵 5.1 What is a method signature?

#### Interview-ready answer

For C# member overloading, a method signature consists mainly of the **method name**, the **number of type parameters**, and the **type and parameter-passing mode of each parameter in order**.

The return type, parameter names, accessibility, `static`, and `async` are not enough to distinguish overloads. You therefore cannot overload methods only by changing the return type.

There is an important nuance: `ref`, `in`, and `out` participate in signature and overload rules, but C# does not allow overloads that differ only between `ref` and `out`. It does allow an overload passed by value to differ from one passed by reference.

#### Code example

```csharp
public sealed class Calculator
{
    public int Calculate(int value) => value * 2;

    public int Calculate(string value) => int.Parse(value) * 2;

    public int Calculate<T>(T value) => value?.GetHashCode() ?? 0;

    public void Normalize(int value) { }

    public void Normalize(ref int value) { }
}
```

##### How this code relates to the answer

- The first two `Calculate` methods differ by parameter type.
- The generic `Calculate<T>` also differs by generic arity.
- The two `Normalize` methods differ because one takes an ordinary value parameter and the other takes a by-reference parameter.

The following is illegal because the return type alone does not distinguish an overload:

```csharp
// public string Calculate(int value) => value.ToString();
```

The following pair is also illegal in C# because methods cannot differ only by `ref` versus `out`:

```csharp
// public void Update(ref int value) { }
// public void Update(out int value) => value = 0;
```

#### Important distinction

The return type is not part of the signature for overload selection, but it matters when checking whether a method is compatible with a delegate or interface contract.

#### Key takeaway

> Callers must be able to select an overload from the method name and arguments. The expected return type alone is not used to choose between normal method overloads.

---

### 🔵 5.2 Difference between `ref`, `out`, and `in`

#### Interview-ready answer

All three pass an argument by reference, so the method accesses storage belonging to the caller rather than receiving a normal value copy.

- `ref`: The caller must initialize the variable. The method can read it, modify it, and reassign it.
- `out`: The caller does not need to initialize the variable. The method must assign it before returning normally.
- `in`: The caller must provide an initialized value. The method receives a read-only reference and cannot reassign it through that parameter.

I use `ref` for intentional two-way mutation, `out` mainly for the `TryXxx` pattern, and `in` only when profiling shows that avoiding copies of a sufficiently large struct is beneficial.

#### Comparison

| Modifier | Caller initializes first | Method must assign | Method can reassign through parameter | Common purpose |
|---|---:|---:|---:|---|
| `ref` | Yes | No | Yes | Read and update caller storage |
| `out` | No | Yes | Yes | Return an additional value or Try-pattern result |
| `in` | Yes | No | No | Read a value by reference |

#### Code example

```csharp
static void Increment(ref int value)
{
    value++;
}

static bool TryGetPort(string text, out int port)
{
    return int.TryParse(text, out port)
        && port is >= 1 and <= 65535;
}

static decimal CalculateTotal(in PriceBreakdown price)
{
    return price.Subtotal + price.Tax - price.Discount;
}
```

##### How this code relates to the answer

- `Increment` changes the caller's variable because `value` aliases that variable.
- `TryGetPort` assigns `port` before returning. The caller receives both a success flag and an output value.
- `CalculateTotal` reads `PriceBreakdown` through a read-only alias, potentially avoiding a complete struct copy.

Example call sites:

```csharp
int count = 5;
Increment(ref count);          // count becomes 6

if (TryGetPort("443", out int port))
{
    Console.WriteLine(port);   // 443
}

PriceBreakdown price = new(100m, 18m, 5m);
decimal total = CalculateTotal(in price);
```

The modifiers at the call site make aliasing explicit for `ref` and commonly for `in`; `out` explicitly shows that the method produces the variable's value.

#### 🟣 Follow-up 1: When would `in` hurt performance?

`in` can be slower when:

- The struct is small enough that copying it is cheaper than passing and dereferencing an address.
- The JIT loses optimization or enregistration opportunities because the value is aliased.
- The struct is mutable and method/property calls require defensive copies.
- The method accesses the value repeatedly through indirection.
- The argument is a temporary expression, so the compiler must create a temporary storage location.
- The API uses `in` everywhere without evidence that copies are a real bottleneck.

For small structs, ordinary by-value passing is often clearer and as fast or faster. Microsoft performance guidance recommends measuring hot paths rather than automatically introducing ref-based APIs.

#### Performance contrast

```csharp
public readonly record struct Point(double X, double Y);

static double DistanceByValue(Point point) =>
    Math.Sqrt((point.X * point.X) + (point.Y * point.Y));

static double DistanceByReference(in Point point) =>
    Math.Sqrt((point.X * point.X) + (point.Y * point.Y));
```

##### How this code relates to the answer

`Point` contains only two `double` values and is immutable. Copying it might already be cheap, while `in` introduces by-reference access. The second method is not automatically faster. Only a benchmark in the actual call pattern can establish whether it helps.

#### 🟣 Follow-up 2: What is a defensive copy, and when does `in` cause one?

A **defensive copy** is a compiler-generated copy created to preserve read-only guarantees.

An `in` parameter is a read-only variable. If it refers to a mutable struct and code calls an instance member that is not declared `readonly`, that member could theoretically modify `this`. The compiler therefore copies the struct and invokes the member on the copy so that the original caller storage cannot be changed.

#### Defensive-copy example

```csharp
public struct Counter
{
    public int Value;

    public int GetAndIncrement()
    {
        return Value++;
    }
}

static int Read(in Counter counter)
{
    return counter.GetAndIncrement();
}
```

##### How this code relates to the answer

`GetAndIncrement` is a mutating instance method. The `in` parameter promises not to modify the caller's `Counter`. To uphold that promise, the compiler invokes the method on a temporary copy. The returned value comes from the copy, and the original counter remains unchanged.

The copy can remove the performance benefit that motivated `in`, especially if the struct is large or the member is called repeatedly.

#### Avoiding unintended defensive copies

Prefer `readonly struct` for immutable value types:

```csharp
public readonly record struct Measurement(
    double Temperature,
    double Humidity)
{
    public double Average => (Temperature + Humidity) / 2;
}

static double ReadAverage(in Measurement measurement) =>
    measurement.Average;
```

##### How this code relates to the answer

Because the type is readonly, its members cannot mutate its instance state. The compiler does not need a defensive copy merely to protect an `in` parameter from mutation.

#### Key takeaway

> `in` avoids one visible by-value copy, but aliasing and defensive copies can offset the benefit. It is a measured optimization for suitable structs, not a default style rule.

---

### 🔵 5.3 Why can't `ref` cross an `await`?

#### Interview-ready answer

A `ref` local is an alias to a specific storage location, such as a local, array element, or field. An async method can suspend at `await`, return control to its caller, resume later on another thread, and move locals that survive suspension into a heap-based state machine.

The referenced storage might have a shorter lifetime than the suspended operation, and a managed by-reference alias cannot be stored as an ordinary field of a heap-resident state machine. GC movement alone is not the reason: the GC tracks valid managed interior references. C# ref-safety rules therefore prevent a managed reference from remaining live across an `await` boundary.

Modern C# can allow ref locals or ref-struct values inside an async method when their lifetime is entirely contained in a synchronous region and does not cross `await`.

#### Invalid conceptual example

```csharp
static async Task IncrementLaterAsync(int[] values)
{
    ref int first = ref values[0];

    await Task.Delay(100);

    // first++; // A ref local cannot remain live across this await.
}
```

##### How this code relates to the answer

`first` aliases one array element. To use it after suspension, the compiler would have to preserve that managed interior reference inside the async state machine. Ref-safety rules reject that lifetime.

Store a heap-safe owner or ordinary data across the boundary, then reacquire the reference afterward:

```csharp
static async Task IncrementLaterAsync(int[] values)
{
    await Task.Delay(100);

    ref int first = ref values[0];
    first++;
}
```

##### How this code relates to the answer

The array reference safely survives across `await`. After resumption, the code creates a new short-lived alias to the element and consumes it without another suspension. The `ref` itself never crosses the boundary.

#### API-design implication

Async methods cannot normally expose `ref`, `in`, or `out` parameters as a way to communicate results across suspension. Return a value through `Task<T>`, use a result object/tuple, or mutate an explicitly shared object when that design is appropriate.

```csharp
static async Task<(bool Success, int Port)> TryGetPortAsync(string text)
{
    await Task.Yield();

    bool success = int.TryParse(text, out int port);
    return (success, port);
}
```

##### How this code relates to the answer

The result values become fields/state managed by the async state machine and are returned when the task completes. No by-reference alias to caller stack storage must survive suspension.

#### Key takeaway

> Carry the owner or value across `await`, then reacquire a short-lived `ref` afterward. Do not carry the alias itself.

---

### 🔵 5.4 What is `params`? How does it allocate?

#### Interview-ready answer

`params` allows callers to supply zero or more arguments in expanded form without explicitly constructing the parameter collection.

Traditionally, a declaration such as `params int[]` causes the compiler to create an array at the call site for expanded arguments. Passing an existing array directly avoids creating another params array. Modern C# also supports params collections such as `ReadOnlySpan<T>`, which can let APIs avoid the implicit heap array in suitable calls.

#### Array-based example

```csharp
static int Sum(params int[] values)
{
    int total = 0;

    foreach (int value in values)
    {
        total += value;
    }

    return total;
}

int result = Sum(10, 20, 30);
```

##### How this code relates to the answer

For the expanded call, the compiler conceptually supplies an array:

```csharp
int result = Sum(new int[] { 10, 20, 30 });
```

That array is normally a managed heap allocation. Repeating such calls in a hot loop can create avoidable garbage-collection pressure.

#### Passing an existing array

```csharp
int[] values = { 10, 20, 30 };
int result = Sum(values);
```

##### How this code relates to the answer

The existing array is passed directly. The compiler does not need to create a second array just for the `params` call. The original array allocation still exists, but there is no additional params-array allocation at that call.

#### 🟣 Follow-up: How would you avoid the allocation?

Options include:

1. Pass an existing array instead of expanded arguments.
2. Provide fixed-arity overloads for very common small argument counts.
3. Accept `ReadOnlySpan<T>` and pass stack, array, or span-backed data.
4. With a compatible modern language/runtime, expose `params ReadOnlySpan<T>`.
5. Accept an existing collection when ownership and lifetime fit.
6. Do nothing unless profiling shows the allocation matters.

#### Span-based API

```csharp
static int Sum(ReadOnlySpan<int> values)
{
    int total = 0;

    foreach (int value in values)
    {
        total += value;
    }

    return total;
}

Span<int> values = stackalloc[] { 10, 20, 30 };
int result = Sum(values);
```

##### How this code relates to the answer

The elements are stored in stack-allocated memory, and `ReadOnlySpan<int>` provides a view over them. No params array is allocated. This is useful for synchronous hot paths, but spans cannot be retained or carried across an `await`.

#### Modern `params` span example

```csharp
static int Sum(params ReadOnlySpan<int> values)
{
    int total = 0;

    foreach (int value in values)
    {
        total += value;
    }

    return total;
}

int result = Sum(10, 20, 30);
```

##### How this code relates to the answer

C# 13 expanded `params` beyond arrays to supported collection types, including `ReadOnlySpan<T>`. A params-span API can avoid the traditional implicit array allocation in suitable expanded calls. API compatibility, expression trees, language version, and overload-resolution changes still need consideration.

#### Fixed-arity overload option

```csharp
static int Sum(int first, int second) => first + second;
static int Sum(ReadOnlySpan<int> values) { /* general implementation */ return 0; }
```

##### How this code relates to the answer

A very common two-item call can bind to the fixed overload with no collection construction. This increases API surface and maintenance, so it is justified only when measurements show value.

#### Key takeaway

> `params` improves call-site convenience. With an array parameter, expanded calls normally trade that convenience for an implicit array allocation.

---

### 🔵 5.5 Difference between a local function and a lambda

#### Interview-ready answer

A local function is a named method declared inside another member. A lambda is an anonymous function expression converted to a delegate or expression tree.

I prefer a local function for reusable implementation logic private to one method, especially when I want recursion, generic type parameters, iterator syntax, attributes, or method-like readability. I prefer a lambda when passing behavior as data to LINQ, callbacks, events, APIs expecting delegates, or expression trees.

Both can capture outer variables. Capture and delegate conversion can introduce allocations depending on how they are used and optimized.

#### Local-function example

```csharp
static int Factorial(int value)
{
    if (value < 0)
    {
        throw new ArgumentOutOfRangeException(nameof(value));
    }

    return Calculate(value);

    static int Calculate(int current)
    {
        return current <= 1
            ? 1
            : current * Calculate(current - 1);
    }
}
```

##### How this code relates to the answer

`Calculate` has a name and can call itself directly, making recursion natural. It is visible only inside `Factorial`. Because it is `static`, it cannot capture surrounding locals or instance state.

#### Lambda example

```csharp
int minimumTotal = 100;

IEnumerable<Order> selected = orders.Where(
    order => order.Total >= minimumTotal);
```

##### How this code relates to the answer

`Where` requires behavior in the form of a delegate. The lambda is converted to the expected `Func<Order, bool>`. It captures `minimumTotal`, so that variable may be stored in a compiler-generated closure object.

#### Practical differences

- A local function has an explicit name and return type.
- Local functions support natural recursion without first initializing a delegate variable.
- Local functions can be iterators using `yield`.
- Local functions can be generic independently.
- Lambdas are naturally converted to delegates or expression trees.
- Lambdas are ideal inline arguments to higher-order APIs.
- A local function can sometimes be invoked directly without creating a delegate.
- Converting either construct to a delegate can still create a delegate object.

#### 🟣 Follow-up: What about a static local function?

A static local function cannot capture local variables, parameters, or instance state from its containing context. All required data must be passed explicitly.

```csharp
static decimal CalculateInvoice(
    IReadOnlyList<InvoiceLine> lines,
    decimal taxRate)
{
    decimal subtotal = Sum(lines);
    return subtotal + (subtotal * taxRate);

    static decimal Sum(IReadOnlyList<InvoiceLine> source)
    {
        decimal total = 0m;

        foreach (InvoiceLine line in source)
        {
            total += line.Amount;
        }

        return total;
    }
}
```

##### How this code relates to the answer

`Sum` receives `source` explicitly and captures nothing. The compiler enforces that boundary. This prevents accidental closure capture and makes dependencies visible.

A static local function does not mean every use is allocation-free. If it is converted to a delegate, a delegate representation is still involved, though non-capturing delegates can often be cached or optimized.

#### Key takeaway

> Use local functions for named, method-like implementation details. Use lambdas when an API needs a function value. Use static local functions to prevent accidental capture.

---

### 🔵 5.6 What is overload resolution? What makes two overloads ambiguous?

#### Interview-ready answer

Overload resolution is the compile-time process that selects the best applicable member for a call.

The compiler builds a candidate set, checks which methods are applicable to the supplied arguments, performs type inference and allowed conversions, and then applies “better function member” rules. A call is ambiguous when two or more candidates are applicable but none is better under those rules.

Ambiguity often comes from equally good conversions, optional parameters, `params`, generic inference, null literals, method groups, or user-defined conversions.

#### Unambiguous example

```csharp
static void Print(int value) => Console.WriteLine("int");
static void Print(long value) => Console.WriteLine("long");

Print(10);
```

##### How this code relates to the answer

The literal `10` is an `int` by default. `Print(int)` is an identity conversion, while `Print(long)` needs an implicit numeric conversion. The identity conversion is better, so `Print(int)` is selected.

#### Ambiguous null example

```csharp
static void Send(string value) { }
static void Send(Uri value) { }

// Send(null); // Ambiguous
```

##### How this code relates to the answer

`null` converts implicitly to both `string` and `Uri`. Neither unrelated reference type is a better conversion target, so the compiler cannot choose.

The caller can make intent explicit:

```csharp
Send((string)null!);
```

#### Optional-parameter ambiguity

```csharp
static void Log(string message, int eventId = 0) { }
static void Log(string message, string category = "General") { }

// Log("Started"); // Ambiguous
```

##### How this code relates to the answer

Both overloads are applicable with one supplied argument because each second parameter is optional. The first argument is an identity conversion in both candidates, and neither method is better. The defaults do not help the compiler choose.

#### 🟣 Follow-up: Why is adding an optional parameter a source-breaking change?

The precise answer depends on the change:

1. **Replacing an existing signature with one that has an extra optional parameter** can preserve source calls after recompilation, but it is a **binary-breaking change** because already compiled callers reference the old metadata signature.
2. **Adding a new overload containing optional parameters** can be a **source-breaking change** because previously valid calls may become ambiguous or bind to a different overload when recompiled.
3. Named arguments can break if parameter names are changed because names are part of source call syntax even though they do not distinguish overload signatures.
4. Optional default values are embedded at the call site, so changing only the default does not update already compiled callers.

#### Source-breaking overload example

Version 1:

```csharp
static void Save(string path)
{
}

Save("orders.json");
```

Version 2 adds:

```csharp
static void Save(string path, bool overwrite = false)
{
}
```

##### How this code relates to the answer

Depending on the complete overload set and language rules, introducing optional overloads can alter applicability and best-member selection. A clearer guaranteed ambiguity is:

```csharp
static void Save(string path, bool overwrite = false) { }
static void Save(string path, int retryCount = 0) { }

// Save("orders.json"); // Ambiguous
```

Both methods accept the one-argument call, and neither optional second parameter makes one better. Existing source can stop compiling after the new overload is introduced.

#### Safer API evolution

- Preserve the original overload for binary compatibility.
- Add a clearly distinct overload whose required parameters disambiguate it.
- Prefer an options object as optional settings grow.
- Avoid changing published parameter names used by named callers.
- Treat default-value changes as call-site versioning changes.
- Compile compatibility tests against representative consumer source and old binaries.

#### Key takeaway

> Overload resolution is based on applicability and conversion quality, not developer intent. Optional parameters enlarge the applicable candidate set and can therefore create ambiguity or change binding.

---

### 🔵 5.7 Difference between passing a reference type by value and by `ref`

#### Interview-ready answer

When a reference type is passed by value, the method receives a **copy of the object reference**. The caller and method can mutate the same object, but reassigning the parameter changes only the method's local copy of the reference.

When passed by `ref`, the method receives an alias to the caller's reference variable. It can mutate the object and also replace the caller's reference so that it points to another object or `null`.

#### Code example

```csharp
public sealed class Customer
{
    public string Name { get; set; } = string.Empty;
}

static void ChangeByValue(Customer customer)
{
    customer.Name = "Updated";
    customer = new Customer { Name = "Replacement" };
}

static void ChangeByReference(ref Customer customer)
{
    customer = new Customer { Name = "Replacement" };
}
```

##### How this code relates to the answer

Consider this call:

```csharp
Customer customer = new() { Name = "Original" };

ChangeByValue(customer);
Console.WriteLine(customer.Name); // Updated

ChangeByReference(ref customer);
Console.WriteLine(customer.Name); // Replacement
```

Step by step:

1. `ChangeByValue` receives a copy of the reference.
2. `customer.Name = "Updated"` mutates the shared object, so the caller observes it.
3. Reassigning the method parameter makes only its copied reference point to a new object; the caller still refers to the original object.
4. `ChangeByReference` aliases the caller's variable itself.
5. Reassignment therefore replaces the caller's reference with the new `Customer`.

#### Common misconception

“Classes are passed by reference” is inaccurate. By default, a class reference is passed **by value**. The value being copied happens to be a reference.

#### Design guidance

Use `ref` with reference types sparingly. A returned value often communicates replacement more clearly:

```csharp
static Customer CreateReplacement(Customer current)
{
    return new Customer { Name = "Replacement" };
}

customer = CreateReplacement(customer);
```

The assignment is visible at the call site and usually easier to reason about.

---

### 🔵 5.8 How would you refactor a method with nine parameters?

#### Interview-ready answer

I would first determine why the method needs nine inputs instead of mechanically hiding them. A long parameter list often signals mixed responsibilities, primitive obsession, missing domain concepts, or configuration that belongs together.

Typical refactorings are:

1. Group cohesive values into a parameter object or value object.
2. Separate required data from optional behavior/settings.
3. Split the method if it performs multiple jobs.
4. Move behavior to the object that owns the data.
5. Inject stable services through the constructor rather than passing them per call.
6. Preserve validation and avoid turning the parameter object into an unstructured property bag.

#### Before refactoring

```csharp
public Receipt CreateOrder(
    Guid customerId,
    string productCode,
    int quantity,
    decimal unitPrice,
    decimal discount,
    string currency,
    string shippingAddress,
    bool expressShipping,
    DateTime requestedDate)
{
    // Validation, pricing, shipping, and persistence logic...
}
```

#### Problems shown by this code

- Several primitive values jointly describe money, shipping, and order intent.
- Call sites can accidentally swap arguments of the same type.
- Adding another option extends an already fragile signature.
- The method may be handling validation, pricing, shipping, and orchestration together.

#### Refactored request model

```csharp
public sealed record CreateOrderRequest(
    Guid CustomerId,
    ProductSelection Product,
    ShippingRequest Shipping,
    DateTime RequestedDate);

public sealed record ProductSelection(
    string ProductCode,
    int Quantity,
    Money UnitPrice,
    decimal DiscountPercentage);

public sealed record ShippingRequest(
    Address Destination,
    ShippingSpeed Speed);

public readonly record struct Money(
    decimal Amount,
    string Currency);

public Receipt CreateOrder(CreateOrderRequest request)
{
    Validate(request);

    Money total = _pricing.Calculate(request.Product);
    Shipment shipment = _shipping.Plan(request.Shipping);

    return _orders.Create(request, total, shipment);
}
```

##### How this code relates to the answer

- Related values now form named domain concepts.
- `Money` prevents amount and currency from becoming independent arguments.
- `ShippingRequest` makes shipping intent explicit instead of using a Boolean flag.
- Stable collaborators such as pricing, shipping, and repository services can be constructor dependencies.
- The orchestration method is shorter and its responsibilities are visible.

The goal is not merely to change nine parameters into one bag. The new types should encode valid concepts, validation, immutability, and meaningful names.

#### Alternative: split responsibilities

If the original method validates, calculates, saves, sends email, and schedules shipping, split those operations behind focused components:

```csharp
public Receipt CreateOrder(CreateOrderRequest request)
{
    ValidatedOrder validated = _validator.Validate(request);
    PricedOrder priced = _pricing.Price(validated);
    Order order = _repository.Save(priced);

    _events.Publish(new OrderCreated(order.Id));

    return Receipt.From(order);
}
```

##### How this code relates to the answer

The parameter count was a symptom of orchestration and responsibility mixing. Each component now receives the representation appropriate to its stage, and the main method describes the workflow.

#### 🟣 Follow-up: What if it is public with 500 callers?

I would use a staged, compatibility-first migration rather than changing all callers at once.

##### Step 1: Add the new API

```csharp
public Receipt CreateOrder(CreateOrderRequest request)
{
    // New implementation
}
```

##### Step 2: Keep the old overload as an adapter

```csharp
[Obsolete("Use CreateOrder(CreateOrderRequest).")]
public Receipt CreateOrder(
    Guid customerId,
    string productCode,
    int quantity,
    decimal unitPrice,
    decimal discount,
    string currency,
    string shippingAddress,
    bool expressShipping,
    DateTime requestedDate)
{
    var request = new CreateOrderRequest(
        customerId,
        new ProductSelection(
            productCode,
            quantity,
            new Money(unitPrice, currency),
            discount),
        new ShippingRequest(
            Address.Parse(shippingAddress),
            expressShipping ? ShippingSpeed.Express : ShippingSpeed.Standard),
        requestedDate);

    return CreateOrder(request);
}
```

##### How this code relates to the answer

Existing source and already compiled callers retain the old signature. Its adapter translates arguments into the new model and delegates to one implementation, preventing duplicated business logic.

The `[Obsolete]` attribute guides gradual migration. It can begin as a warning and later become an error in a planned major release.

##### Step 3: Migrate safely

- Add characterization tests before changing behavior.
- Track usage through IDE tooling, analyzers, telemetry, or repository search.
- Migrate internal callers first.
- Publish examples and a migration guide.
- Preserve parameter names and defaults while the old API remains supported.
- Apply semantic versioning and a documented deprecation window.
- Remove the old overload only in an allowed breaking release.

##### Important public-API considerations

- Changing the existing signature can be binary-breaking even when new parameters are optional.
- Adding overloads can alter overload resolution for source consumers.
- Parameter names matter to callers using named arguments.
- Default optional values are compiled into call sites.
- Serialization or remote-procedure boundaries need independent contract versioning.

#### Key takeaway

> With 500 callers, preserve the old method as a thin compatibility adapter, centralize behavior in the new API, and migrate consumers incrementally.

---

### Quick Revision

#### 30-second answer

A method signature identifies an overload by name, generic arity, and ordered parameter types and passing modes; return type alone does not distinguish overloads. `ref` reads and writes caller storage, `out` must assign caller storage, and `in` provides read-only by-reference access. `in` can hurt small structs or trigger defensive copies for non-readonly members. A `ref` cannot remain live across `await` because async state must survive in a state machine, so carry the owner and reacquire the reference. Array-based expanded `params` calls normally allocate an array; existing arrays, spans, or modern params-span APIs can avoid it. Local functions are named nested methods, while lambdas are function expressions commonly converted to delegates or expression trees. Overload resolution chooses the best applicable member and fails when no candidate is better. Passing a class by value copies its reference; `ref` aliases the caller's reference variable. For nine parameters, introduce meaningful request/value objects and split responsibilities; for a public API, keep the old signature as a migration adapter.

#### Common interview traps

1. **Incorrect:** Return type differentiates overloads.
   **Correct:** Return type alone is not used for normal overload selection.

2. **Incorrect:** `in` is always faster for structs.
   **Correct:** Small values, aliasing, and defensive copies can make it slower.

3. **Incorrect:** `in` guarantees no copy under all circumstances.
   **Correct:** Mutable-struct member access and temporary arguments can require copies or temporary storage.

4. **Incorrect:** A `ref` can be saved in the async state machine like an ordinary value.
   **Correct:** Managed references have restricted lifetimes and cannot remain live across suspension.

5. **Incorrect:** Every `params` call allocates.
   **Correct:** Passing an existing array does not create another params array, and modern span-based forms can avoid heap arrays.

6. **Incorrect:** Local functions never allocate.
   **Correct:** Capture and delegate conversion can still introduce runtime objects depending on usage.

7. **Incorrect:** Optional parameters only improve compatibility.
   **Correct:** Added optional overloads can create source ambiguity, and changed signatures can break old binaries.

8. **Incorrect:** Classes are passed by reference by default.
   **Correct:** The object reference is passed by value unless the parameter itself is `ref`, `in`, or `out`.

9. **Incorrect:** A parameter object is automatically a good refactoring.
   **Correct:** It should model cohesive concepts and invariants, not become a nine-property bag.

10. **Incorrect:** A public long-parameter method should be replaced immediately.
    **Correct:** Preserve it as an adapter and migrate callers through a planned compatibility process.

---

## 6. Classes, Structs & Object Model

### 🔵 6.1 Difference between a class and a struct

#### Interview-ready answer

A **class** is a reference type. A class variable contains a reference to an object, so assignment copies that reference and multiple variables can refer to the same object.

A **struct** is a value type. A struct variable contains the value itself, so assignment, ordinary parameter passing, and returning normally copy the complete value.

Classes support inheritance, identity, shared mutable state, and finalizers. Structs cannot inherit from another class or struct, but they can implement interfaces. Structs are best for small, value-like data and should usually be immutable.

The distinction is about **semantics and representation**, not simply “class means heap and struct means stack.” A struct can live inline inside a heap object, array, or box.

#### Comparison

| Area | Class | Struct |
|---|---|---|
| Type category | Reference type | Value type |
| Variable contains | Reference to an object | Value data directly |
| Assignment | Copies the reference | Copies the complete value |
| Identity | Usually meaningful | Usually modeled as a value |
| Inheritance | Supports class inheritance | Cannot inherit from classes or structs |
| Interfaces | Can implement interfaces | Can implement interfaces |
| Default value | `null` | Zero-initialized value |
| Boxing | Not needed for normal object/interface conversion | Can box when converted to `object` or an interface |
| Typical design | Entities and shared behavior | Small values and data-centric concepts |

#### Code example

```csharp
public sealed class Customer
{
    public string Name { get; set; } = string.Empty;
}

public struct Point
{
    public int X;
    public int Y;
}

Customer firstCustomer = new() { Name = "Shubham" };
Customer secondCustomer = firstCustomer;
secondCustomer.Name = "Updated";

Point firstPoint = new() { X = 10, Y = 20 };
Point secondPoint = firstPoint;
secondPoint.X = 99;

Console.WriteLine(firstCustomer.Name); // Updated
Console.WriteLine(firstPoint.X);       // 10
```

##### How this code relates to the answer

`secondCustomer = firstCustomer` copies the object reference. Both variables point to one `Customer`, so mutation through one variable is visible through the other.

`secondPoint = firstPoint` copies both integer fields. `secondPoint` is independent, so changing it does not affect `firstPoint`.

This demonstrates that the main distinction is **what assignment copies**.

#### Key takeaway

> Choose a class for identity and sharing. Choose a struct for an independent value whose complete state should be copied.

---

### 🔵 6.2 When would you pick a struct over a class?

#### Interview-ready answer

I choose a struct when the type represents one logical value, is small, is preferably immutable, has no meaningful identity, and benefits from inline storage or avoiding a separate object allocation.

Typical examples are coordinates, date/time-like values, identifiers, ranges, colors, and small measurements. I choose a class when identity, shared mutation, inheritance, polymorphic lifetime, or cheap reference copying is more important.

I do not choose a struct only to avoid allocation. I consider copy frequency, collection density, boxing, interface use, default-value validity, and API ergonomics.

#### Good struct example

```csharp
public readonly record struct Money(decimal Amount, Currency Currency)
{
    public Money Add(Money other)
    {
        if (Currency != other.Currency)
        {
            throw new InvalidOperationException("Currencies must match.");
        }

        return new Money(Amount + other.Amount, Currency);
    }
}
```

##### How this code relates to the answer

`Money` represents a value rather than an entity with identity. Two instances containing the same amount and currency should behave as equal values. It is immutable, and `Add` returns a new value rather than mutating shared state.

A record struct also supplies value-oriented equality members, though domain validation and equality semantics still require deliberate design.

#### Struct-selection checklist

Prefer a struct when most answers are yes:

- Is it one logical value?
- Should assignment create an independent copy?
- Is it small enough to copy frequently?
- Can it be immutable?
- Is its all-zero `default` state valid or safely detectable?
- Will it often be stored densely in arrays or generic collections?
- Can object/interface conversions and boxing be avoided in hot paths?

#### 🟣 Follow-up 1: What if it is larger than 16 bytes?

Sixteen bytes is a guideline, not a language or runtime limit. A larger struct can still be correct, especially when it is rarely copied, passed by `in`/`ref`, or kept in dense arrays where locality matters.

However, larger structs increase the cost of:

- Assignment
- Passing by value
- Returning by value
- Collection element movement
- Resizing and copying arrays
- Defensive copies
- Boxing

#### Large-struct example

```csharp
public readonly struct Matrix2x2
{
    public Matrix2x2(double m11, double m12, double m21, double m22)
    {
        M11 = m11;
        M12 = m12;
        M21 = m21;
        M22 = m22;
    }

    public double M11 { get; }
    public double M12 { get; }
    public double M21 { get; }
    public double M22 { get; }
}

static double Trace(in Matrix2x2 matrix) => matrix.M11 + matrix.M22;
```

##### How this code relates to the answer

The struct contains four `double` values, so its raw field data is 32 bytes. Ordinary assignment copies that data. The `in` parameter can avoid a call-boundary copy, but it is useful only if measurement supports it and access does not introduce defensive copies or harmful indirection.

A class may be better if the value is copied frequently, shared widely, or mutated. A struct may remain better for dense numeric processing because an array stores values inline and can provide good cache locality.

#### 🟣 Follow-up 2: What if it must implement an interface?

A struct can implement interfaces. The key concern is **how it is consumed**.

```csharp
public readonly struct Temperature : IFormattable
{
    public Temperature(double celsius) => Celsius = celsius;

    public double Celsius { get; }

    public string ToString(
        string? format,
        IFormatProvider? formatProvider) =>
        Celsius.ToString(format, formatProvider);
}
```

##### How this code relates to the answer

`Temperature` can implement `IFormattable` normally. However, assigning it to an interface-typed variable generally boxes it:

```csharp
Temperature temperature = new(25);
IFormattable formattable = temperature; // Boxing
```

The runtime creates an object containing a copy of the struct so it can be represented by an interface reference.

A constrained generic method can often avoid boxing:

```csharp
static string Format<T>(T value)
    where T : IFormattable
{
    return value.ToString(null, null);
}

string text = Format(temperature);
```

The generic code preserves `T` as `Temperature`, and the runtime can use a constrained call rather than requiring an interface box.

#### Decision rule for interfaces

- Occasional interface boxing outside hot paths may be acceptable.
- Frequent storage as `IInterface`, `object`, or in non-generic APIs can remove the allocation advantage of a struct.
- Constrained generic APIs are preferable when performance and value-type support matter.
- If the object will primarily live behind an interface and has identity or mutable behavior, a class may be the clearer design.

---

### 🔵 6.3 What is a `readonly struct`? What does it prevent?

#### Interview-ready answer

A `readonly struct` declares that its instance state cannot be changed after construction.

Its instance fields must be `readonly`, and its properties must be get-only or init-only. Instance members are treated as readonly, so they cannot assign to instance state. This also helps the compiler avoid defensive copies when the struct is accessed through a readonly location.

It does not provide deep immutability. A readonly struct can contain a reference to a mutable object; the reference cannot be replaced through the struct, but the referenced object may still be mutated.

#### Code example

```csharp
public readonly struct Coordinate
{
    public Coordinate(double latitude, double longitude)
    {
        Latitude = latitude;
        Longitude = longitude;
    }

    public double Latitude { get; }
    public double Longitude { get; }

    public double DistanceSquaredFromOrigin() =>
        (Latitude * Latitude) + (Longitude * Longitude);
}
```

##### How this code relates to the answer

Both properties can be initialized by the constructor but cannot be reassigned afterward. `DistanceSquaredFromOrigin` reads state and cannot mutate `this`.

The type-level declaration tells callers and the compiler that every instance member respects read-only instance semantics.

#### What it prevents

A readonly struct prevents:

- Reassigning instance fields after construction.
- Writable auto-properties.
- Instance methods modifying the struct's own fields.
- Field-like events whose generated backing fields would be mutable.
- Accidental mutation through `this` in normal instance members.

#### What it does not prevent

```csharp
public readonly struct Tags
{
    public Tags(List<string> values) => Values = values;

    public List<string> Values { get; }
}

var tags = new Tags(new List<string>());
tags.Values.Add("urgent"); // Allowed
```

##### How this code relates to the answer

The `Values` reference stored inside `tags` cannot be replaced through the readonly struct, but the `List<string>` object remains mutable. `readonly` is shallow with respect to referenced objects.

For stronger immutability, use immutable collections, defensive copies, or APIs that expose read-only abstractions without leaking mutable owners.

---

### 🔵 6.4 What is a defensive copy? When does the compiler emit one silently?

#### Interview-ready answer

A defensive copy is a compiler-generated copy of a struct made to preserve read-only semantics.

If a struct is accessed through a readonly location, such as an `in` parameter, a `readonly` field, a `ref readonly` value, or a readonly instance member, calling a non-readonly instance member could mutate that location. The compiler therefore copies the struct and invokes the member on the temporary copy.

The call appears valid, but mutation affects only the temporary, and repeated copies can hurt a hot loop.

#### Example with an `in` parameter

```csharp
public struct Accumulator
{
    public long Total;

    public long ReadAndIncrement()
    {
        return Total++;
    }
}

static long Read(in Accumulator accumulator)
{
    return accumulator.ReadAndIncrement();
}
```

##### How this code relates to the answer

`accumulator` is a read-only alias. `ReadAndIncrement` is not readonly and can modify `this`. The compiler creates a temporary `Accumulator`, calls the method on that copy, and leaves the caller's value unchanged.

The method name suggests mutation, but no persistent mutation occurs because it is applied to the defensive copy.

#### Other common defensive-copy locations

```csharp
public sealed class Holder
{
    public readonly Accumulator Value;

    public long Read() => Value.ReadAndIncrement();
}
```

A non-readonly method called through a readonly struct field can require a copy.

```csharp
public struct Report
{
    private Accumulator _value;

    public readonly long Read() => _value.ReadAndIncrement();
}
```

A readonly struct member cannot allow nested state mutation through its `this`, so calling a non-readonly member can require copying.

#### 🟣 Follow-up 1: How would you detect it in a hot loop?

I would use several layers of evidence:

1. **Compiler diagnostics and analyzers**: Warning `CS8656` identifies some implicit-copy cases involving readonly members.
2. **IL inspection**: Use a decompiler or IL viewer to look for copies into temporary locals and calls using the temporary's address.
3. **JIT assembly inspection**: Use BenchmarkDotNet's disassembly diagnostics, SharpLab, or runtime disassembly settings to inspect generated native code.
4. **Benchmarking**: Compare mutable versus readonly struct/member forms with realistic data and call patterns.
5. **Profiling**: Defensive copies do not normally allocate on the managed heap, so allocation profilers alone may miss them. Look at CPU time, memory traffic, generated code, and hardware counters.

#### Benchmark shape

```csharp
[Benchmark]
public long ReadMutableMembers()
{
    long total = 0;

    foreach (LargeStruct item in _items)
    {
        total += Consume(in item);
    }

    return total;
}
```

##### How this code relates to the answer

The benchmark should exercise the real loop and compare implementations rather than assuming `in` is better. Generated-code inspection can reveal whether `Consume` or a property call copies each `LargeStruct` iteration.

A copied struct is stack/register memory traffic, not necessarily a GC allocation. That is why both timing and disassembly matter.

#### 🟣 Follow-up 2: How do you avoid it?

- Prefer `readonly struct` for immutable value types.
- Mark non-mutating struct members `readonly`.
- Avoid calling mutating members through readonly variables.
- Pass small structs by value when that is simpler and faster.
- Copy once intentionally into a mutable local when mutation is required.
- Reconsider whether a frequently mutated large type should be a class.
- Avoid unnecessary interface boxing while fixing copy costs.

#### Corrected struct

```csharp
public struct Measurement
{
    public double X;
    public double Y;

    public readonly double Magnitude() =>
        Math.Sqrt((X * X) + (Y * Y));
}
```

##### How this code relates to the answer

`Magnitude` explicitly promises not to modify `this`. The compiler can safely call it through a readonly location without first copying merely to protect the original.

An even stronger design is:

```csharp
public readonly record struct Measurement(double X, double Y)
{
    public double Magnitude() => Math.Sqrt((X * X) + (Y * Y));
}
```

Now the entire type communicates immutable value semantics.

---

### 🔵 6.5 Why are mutable structs considered harmful?

#### Interview-ready answer

Mutable structs combine mutation with copy semantics. A struct can be copied silently by assignment, parameter passing, property return, indexing, boxing, interface conversion, or defensive-copy rules. Code may mutate one copy while the developer believes it is changing the original value.

This creates surprising behavior, lost updates, equality and collection problems, and performance uncertainty. Immutable structs are easier to reason about because every “change” creates and assigns a new value explicitly.

#### Surprising-copy example

```csharp
public struct Position
{
    public int X;
    public int Y;

    public void MoveRight() => X++;
}

Position first = new() { X = 10, Y = 20 };
Position second = first;

second.MoveRight();

Console.WriteLine(first.X);  // 10
Console.WriteLine(second.X); // 11
```

##### How this code relates to the answer

`second = first` copies the struct. `MoveRight` mutates only `second`. That is valid value semantics, but it is easy to overlook when the type has object-like mutating methods.

#### Property-copy problem

```csharp
public sealed class Player
{
    public Position Position { get; set; }
}

var player = new Player
{
    Position = new Position { X = 10, Y = 20 }
};

player.Position.MoveRight(); // Compiles; changes only a temporary copy.
// player.Position.X++; // CS1612: direct field assignment is rejected.
```

##### How this code relates to the answer

A normal property getter returns `Position` by value. Calling `MoveRight()` is legal but changes only a temporary copy. Direct field/property assignment such as `player.Position.X++` is rejected with CS1612. A mutating method call and direct member assignment are different language operations.

The correct copy-update-assign form is explicit:

```csharp
Position position = player.Position;
position.MoveRight();
player.Position = position;
```

A more value-oriented immutable design returns a replacement:

```csharp
public readonly record struct Position(int X, int Y)
{
    public Position MoveRight() => this with { X = X + 1 };
}

player.Position = player.Position.MoveRight();
```

#### Other risks

- A boxed mutable struct mutates the boxed copy, not other copies.
- A mutable struct used as a dictionary key can become unfindable if its equality fields change after insertion.
- Interface calls may operate on boxed copies.
- Readonly access may trigger silent defensive copies.
- Concurrent mutation remains unsafe; value type does not mean thread-safe.

#### Key takeaway

> Mutable structs make it difficult to know which copy is being changed. Prefer immutable value types with replacement-style operations.

---

### 🔵 6.6 What happens when you call a mutating method on `list[0]` where `T` is a struct?

#### Interview-ready answer

For `List<T>`, the indexer returns `T` by value, not by `ref`. When `T` is a struct, `list[0]` therefore produces a copy of the element.

A mutating instance-method call such as `list[0].Increment()` can compile, but changes only a temporary copy. Direct field/property assignment such as `list[0].Value++` is rejected with CS1612. To persist a change, copy the element to a local, mutate it, and assign it back.

#### Problem example

```csharp
public struct Counter
{
    public int Value;

    public void Increment() => Value++;
}

var counters = new List<Counter>
{
    new Counter { Value = 10 }
};

counters[0].Increment(); // Legal, but only the temporary changes.
Console.WriteLine(counters[0].Value); // 10
// counters[0].Value++; // CS1612: direct field assignment is rejected.
```

##### How this code relates to the answer

`List<Counter>.this[int]` returns a `Counter` value. It does not return an alias to the list's internal array element. The legal `Increment()` call changes only the returned temporary, and the list still contains `10`.

C# rejects direct field/property assignment on the non-variable result, but does not reject an instance-method call merely because it mutates `this`. The lost update is therefore a real runtime-semantic trap.

#### 🟣 Follow-up 1: Why?

A property or indexer is method-like. Its getter can compute and return a value rather than expose storage. Unless it is specifically declared as a ref-returning member, the language cannot treat the returned struct as the original location.

`List<T>` also needs freedom to resize and move its internal array. Exposing long-lived ordinary references to its elements through the standard indexer would create safety and versioning problems.

#### 🟣 Follow-up 2: How would you make the mutation stick?

##### Safe general approach: copy, mutate, assign back

```csharp
Counter counter = counters[0];
counter.Increment();
counters[0] = counter;

Console.WriteLine(counters[0].Value); // 11
```

##### How this code relates to the answer

The local receives a copy, mutation changes that copy, and the final assignment writes the updated value back into the list's storage.

##### Prefer replacement-style immutable values

```csharp
public readonly record struct Counter(int Value)
{
    public Counter Incremented() => new(Value + 1);
}

counters[0] = counters[0].Incremented();
```

##### How this code relates to the answer

The API makes copying explicit and cannot accidentally mutate a discarded temporary. The updated value is assigned back in one clear statement.

##### Advanced hot-path option: obtain a span over list storage

```csharp
using System.Runtime.InteropServices;

Span<Counter> span = CollectionsMarshal.AsSpan(counters);
span[0].Increment();
```

##### How this code relates to the answer

`Span<T>` has a ref-returning indexer, so `span[0]` aliases the actual element in the list's backing array and mutation sticks.

This is an advanced optimization. Do not add or remove list items while the span is in use, do not let it escape, and benchmark before introducing the tighter coupling to internal storage behavior.

##### Alternative: use a class element

If elements represent mutable entities with identity, change `Counter` to a class. Then `list[0]` returns a copied reference to the same object, and calling a mutating method changes that object.

#### Important nuance

An array or `Span<T>` element is addressable storage; a normal `List<T>` indexer result is a value copy. See [CS1612](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/compiler-messages/cs1612) and [struct method invocation](https://stackoverflow.com/questions/5895458/method-invocation-on-a-struct).

---

### 🔵 6.7 Difference between a field and a property

#### Interview-ready answer

A field is a storage location. A property is an accessor-based member that looks like field syntax to callers but compiles to getter and/or setter methods.

Properties preserve encapsulation. They can validate, compute, log, notify, change implementation, restrict setting, participate in interfaces, and support data-binding or serialization conventions. Public fields expose storage directly and greatly restrict future API evolution.

I use private fields for implementation storage and properties for most public data members.

#### Code example

```csharp
public sealed class BankAccount
{
    private decimal _balance;

    public decimal Balance => _balance;

    public string AccountName { get; private set; }

    public BankAccount(string accountName)
    {
        AccountName = string.IsNullOrWhiteSpace(accountName)
            ? throw new ArgumentException("Name is required.", nameof(accountName))
            : accountName;
    }
}
```

##### How this code relates to the answer

`_balance` is private storage. `Balance` exposes read access without giving callers permission to assign the value. `AccountName` uses an accessor with a restricted setter, so the class controls updates.

The public API can later change the implementation of a property without exposing its backing storage directly.

#### Important differences

- A property can be part of an interface; a field cannot.
- A property accessor can contain logic; a field access cannot.
- A property cannot generally be passed as a normal `ref`/`out` storage argument unless it returns by reference.
- Reflection distinguishes fields from properties.
- Changing a public field into a property is a binary-breaking API change, even when source syntax looks the same.
- Properties should normally avoid surprising heavy work because callers perceive them as inexpensive member access.

#### 🟣 Follow-up: When would you expose a field instead?

Public fields are appropriate in limited cases:

- `public const` values that are truly permanent compile-time contracts.
- Carefully designed `public static readonly` immutable values, subject to versioning and mutability review.
- Low-level interop types requiring a precise unmanaged layout.
- Specialized high-performance or ref-like data structures where direct field access is an intentional contract.
- Internal/private implementation details where encapsulation boundaries are controlled.

#### Interop example

```csharp
[StructLayout(LayoutKind.Sequential)]
public struct NativePoint
{
    public int X;
    public int Y;
}
```

##### How this code relates to the answer

For native interop, the managed declaration may need fields that map directly to an unmanaged structure's data layout. This is a specialized boundary, not a general recommendation for domain APIs.

#### Key takeaway

> Fields expose storage. Properties expose an abstraction over access. Favor properties for public APIs.

---

### 🔵 6.8 What is the object layout of a class with three `int` fields and two `string` fields?

#### Interview-ready answer

There is no single portable byte layout guaranteed by C#. For a normal managed class, the object contains runtime header data plus its instance fields. The three `int` fields are stored inline, while the two string fields store object references; the string character data lives in separate string objects.

On a typical 64-bit .NET runtime with pointer compression not changing the model, a useful estimate is:

- Object header: commonly 16 bytes in total for synchronization/type metadata concepts.
- Two references: 16 bytes total.
- Three `int` fields: 12 bytes total.
- Padding/alignment: commonly 4 bytes.
- Estimated class object size: about 48 bytes, excluding the two string objects and excluding any variable runtime/accounting effects.

This is an illustration, not an ABI contract. The runtime may reorder auto-layout fields, architecture changes reference size, and alignment policies differ.

#### Example type

```csharp
public sealed class SampleClass
{
    public int A;
    public int B;
    public int C;
    public string? First;
    public string? Second;
}
```

#### Conceptual 64-bit layout

```text
SampleClass object
+-------------------------------+
| Object/runtime header         |  typically 16 bytes
+-------------------------------+
| Reference to First string     |  typically 8 bytes
+-------------------------------+
| Reference to Second string    |  typically 8 bytes
+-------------------------------+
| A                             |  4 bytes
+-------------------------------+
| B                             |  4 bytes
+-------------------------------+
| C                             |  4 bytes
+-------------------------------+
| Alignment padding             |  often 4 bytes
+-------------------------------+
Approximate object size: 48 bytes
```

##### How this code relates to the answer

The class object does not contain the characters of `First` and `Second`. It stores two references. If both fields refer to existing strings, those string objects are separate managed allocations and can also be shared or interned.

Each `SampleClass` instance has object identity and header overhead, and variables referring to it add separate references wherever those variables are stored.

#### 🟣 How does a struct with the same fields differ?

```csharp
public struct SampleStruct
{
    public int A;
    public int B;
    public int C;
    public string? First;
    public string? Second;
}
```

The struct contains only its field payload and alignment padding. It does not carry a separate object header when stored unboxed. On a typical 64-bit layout, its inline size is often approximately:

- Two references: 16 bytes.
- Three integers: 12 bytes.
- Alignment padding: often 4 bytes.
- Approximate inline size: 32 bytes.

#### Conceptual struct layout

```text
SampleStruct value
+-------------------------------+
| Reference to First string     |  typically 8 bytes
+-------------------------------+
| Reference to Second string    |  typically 8 bytes
+-------------------------------+
| A                             |  4 bytes
+-------------------------------+
| B                             |  4 bytes
+-------------------------------+
| C                             |  4 bytes
+-------------------------------+
| Alignment padding             |  often 4 bytes
+-------------------------------+
Approximate inline size: 32 bytes
```

##### How this code relates to the answer

The complete struct payload is embedded wherever the value lives:

- A local or register, subject to JIT decisions.
- Inline in a containing class object.
- Repeated inline in an array.
- Inside a box if converted to `object` or an interface.

Assignment copies the two references and three integers. It does not clone either referenced string because copying a reference field copies only the reference.

#### Array consequence

```csharp
SampleClass[] classes = new SampleClass[1_000];
SampleStruct[] structs = new SampleStruct[1_000];
```

##### How this code relates to the answer

`classes` stores 1,000 references inline. Each non-null `SampleClass` normally requires a separate object allocation elsewhere.

`structs` stores 1,000 complete struct payloads inline in one array object. This can improve locality and reduce per-element object overhead, but copying or resizing the array moves much more data.

#### Boxing consequence

```csharp
SampleStruct value = default;
object boxed = value;
```

##### How this code relates to the answer

Boxing creates a managed object with object-header overhead plus a copy of the struct payload. Once boxed, the representation has both the object overhead and the struct's fields.

#### Measuring carefully

- `Unsafe.SizeOf<T>()` can report the managed size representation of a value type but is not a complete object-size tool for classes.
- `Marshal.SizeOf<T>()` is primarily about unmanaged/marshalled layout and should not be treated as the exact managed heap size of arbitrary objects.
- Profilers, SOS/WinDbg, `dotnet-dump`, object-layout tools, and controlled benchmarks are better for runtime-specific investigations.
- `StructLayout` can control layout for supported scenarios, especially interop, but should not be used casually to assume a universal managed-object ABI.

#### Key takeaway

> A class instance adds object identity, header overhead, and indirection. A struct carries its field payload inline and is copied as a complete value. Exact byte layout is runtime-specific.

---

### Quick Revision

#### 30-second answer

A class is a reference type with identity and reference-copy semantics; a struct is a value type copied as a complete value. Choose a struct for a small, immutable, value-like concept when inline storage is useful, but consider copy size and boxing. A `readonly struct` prevents its own instance state from changing, though referenced objects can remain mutable. Defensive copies protect readonly struct locations when non-readonly members are called, and they can silently add work in hot loops. Mutable structs are risky because mutation may affect only a copy. `List<T>` returns struct elements by value, so mutate a local and assign it back, use an immutable replacement, or carefully use a span for a measured hot path. Fields are storage; properties are accessor abstractions. A class object has header and reference indirection, while a struct stores the same field payload inline and gains an object header only when boxed.

#### Common interview traps

1. **Incorrect:** Classes live on the heap and structs live on the stack.
   **Correct:** Storage depends on the containing context; the semantic difference is reference versus value behavior.

2. **Incorrect:** A struct larger than 16 bytes is always wrong.
   **Correct:** Sixteen bytes is a guideline; copy frequency, locality, and API usage determine the trade-off.

3. **Incorrect:** A struct cannot implement an interface.
   **Correct:** It can, but conversion to an interface generally boxes unless a constrained generic call avoids it.

4. **Incorrect:** `readonly struct` makes the entire object graph immutable.
   **Correct:** It prevents mutation of the struct's own fields, not necessarily objects referenced by those fields.

5. **Incorrect:** Defensive copies always appear in allocation profiles.
   **Correct:** They are value copies and typically create CPU/memory traffic without managed heap allocation.

6. **Incorrect:** Calling a mutating method on a struct always changes the original.
   **Correct:** It may change a copy obtained from assignment, a property, an indexer, boxing, or readonly access.

7. **Incorrect:** `list[0].Mutate()` changes a struct element.
   **Correct:** A mutating method call can change a discarded temporary; direct field assignment is rejected. Copy, mutate, and assign back.

8. **Incorrect:** A public field and an auto-property are interchangeable ABI contracts.
   **Correct:** They are different metadata members, and changing one to the other can break binaries.

9. **Incorrect:** String fields store string characters inline in the containing class or struct.
   **Correct:** They store references to separate string objects.

10. **Incorrect:** `Marshal.SizeOf` always reports exact managed heap object size.
    **Correct:** It describes marshalled/unmanaged layout and is not a universal managed object-size measurement.

---

## 7. Inheritance, Interfaces & Polymorphism

### 🔵 7.1 Difference between an interface and an abstract class

#### Interview-ready answer

An **interface** defines a contract or capability that classes, records, and structs can implement. A type can implement multiple interfaces. Interfaces are ideal for abstraction across unrelated types and for dependency inversion.

An **abstract class** is a partially implemented base class. It can contain instance fields, constructors, protected members, implemented methods, abstract members, and shared state. A class can inherit from only one base class.

Modern interfaces can contain default implementations and static members, but they still do not replace abstract classes when derived objects need common instance state, constructor-enforced invariants, or protected implementation infrastructure.

#### Comparison

| Area | Interface | Abstract class |
|---|---|---|
| Main purpose | Contract or capability | Shared base abstraction and implementation |
| Multiple use | A type can implement many | A class can inherit only one base class |
| Implemented by structs | Yes | No |
| Instance fields | No | Yes |
| Instance constructors | No | Yes |
| Protected implementation state | Limited member support, but no instance state | Yes |
| Default behavior | Default interface members | Concrete/virtual members |
| Abstract members | Yes | Yes |
| Object identity/lifetime | Does not define base object state | Can control common object state and construction |
| Best fit | Roles used across unrelated types | Closely related types sharing state and behavior |

#### Interface example

```csharp
public interface INotificationSender
{
    Task SendAsync(
        Notification notification,
        CancellationToken cancellationToken);
}

public sealed class EmailSender : INotificationSender
{
    public Task SendAsync(
        Notification notification,
        CancellationToken cancellationToken)
    {
        return SendEmailAsync(notification, cancellationToken);
    }
}

public sealed class SmsSender : INotificationSender
{
    public Task SendAsync(
        Notification notification,
        CancellationToken cancellationToken)
    {
        return SendSmsAsync(notification, cancellationToken);
    }
}
```

##### How this code relates to the answer

`EmailSender` and `SmsSender` may have unrelated implementations and dependencies, but both offer the `INotificationSender` capability. A consumer can depend on that contract without inheriting shared state or implementation.

The interface also supports substitution in dependency injection and testing.

#### Abstract-class example

```csharp
public abstract class PaymentProcessor
{
    private readonly ILogger _logger;

    protected PaymentProcessor(ILogger logger)
    {
        _logger = logger;
    }

    public async Task<PaymentResult> ProcessAsync(
        Payment payment,
        CancellationToken cancellationToken)
    {
        Validate(payment);
        _logger.LogInformation("Processing payment {Id}", payment.Id);

        return await ProcessCoreAsync(payment, cancellationToken);
    }

    protected virtual void Validate(Payment payment)
    {
        ArgumentNullException.ThrowIfNull(payment);
    }

    protected abstract Task<PaymentResult> ProcessCoreAsync(
        Payment payment,
        CancellationToken cancellationToken);
}
```

##### How this code relates to the answer

The base class owns common state through `_logger`, enforces constructor injection, and provides a template workflow in `ProcessAsync`. Derived processors implement only the variable step, `ProcessCoreAsync`.

An interface alone cannot provide per-instance backing fields or force implementers to call a particular base constructor.

#### Key takeaway

> Use an interface to model a capability. Use an abstract class to model a family with shared state, construction rules, and implementation.

---

### 🔵 7.2 When would you pick an interface over an abstract class, or vice versa?

#### Interview-ready answer

I choose an interface when callers need a stable contract, implementations may be unrelated, structs may participate, multiple capabilities must be composed, or I am applying dependency inversion.

I choose an abstract class when implementations are closely related and need shared instance state, protected helpers, constructor-enforced invariants, or a template-method workflow.

Often the best design uses both: a small public interface for consumers and an optional abstract base class that helps some implementers reuse code.

#### Choose an interface when

- Multiple inheritance of capabilities is needed.
- Implementations are unrelated.
- Value types must implement the contract.
- Consumers should depend only on behavior.
- Dependency injection, mocking, decorators, or adapters are important.
- The contract must avoid forcing shared storage or lifecycle.

#### Choose an abstract class when

- Derived types form a genuine “is-a” hierarchy.
- They need common fields and constructors.
- The base class must maintain invariants.
- Protected extension points are required.
- A shared workflow needs a few customizable steps.
- You control the hierarchy and can document inheritance rules.

#### Combined design

```csharp
public interface IReportRenderer
{
    Task<Stream> RenderAsync(
        Report report,
        CancellationToken cancellationToken);
}

public abstract class ReportRendererBase : IReportRenderer
{
    protected ReportRendererBase(ILogger logger)
    {
        Logger = logger;
    }

    protected ILogger Logger { get; }

    public async Task<Stream> RenderAsync(
        Report report,
        CancellationToken cancellationToken)
    {
        ArgumentNullException.ThrowIfNull(report);
        Logger.LogInformation("Rendering {Name}", report.Name);

        return await RenderCoreAsync(report, cancellationToken);
    }

    protected abstract Task<Stream> RenderCoreAsync(
        Report report,
        CancellationToken cancellationToken);
}
```

##### How this code relates to the answer

Consumers depend on `IReportRenderer`, so implementations remain substitutable and easy to decorate. Implementers that benefit from the standard validation and logging workflow can derive from `ReportRendererBase`. Another implementation can implement the interface directly without accepting the base-class design.

#### Design warning

Do not choose inheritance only to reuse a few lines of code. Composition through a helper or injected strategy often creates less coupling and avoids exposing protected implementation details.

---

### 🔵 7.3 What are default interface members? Why were they added?

#### Interview-ready answer

A default interface member is an interface member with an implementation body. It was added mainly to let library authors evolve published interfaces by adding behavior without forcing every existing implementation to add the new member immediately.

Implementing types can provide a more specific implementation. Otherwise, calls made through the interface can use the default implementation.

#### Code example

```csharp
public interface ICustomer
{
    decimal TotalPurchases { get; }

    decimal CalculateDiscount()
    {
        return TotalPurchases >= 100_000m ? 0.10m : 0m;
    }
}

public sealed class Customer : ICustomer
{
    public decimal TotalPurchases { get; init; }
}
```

##### How this code relates to the answer

`Customer` implements the required property but does not declare `CalculateDiscount`. Existing implementers can therefore remain valid after this default method is added.

The default member is normally accessed through the interface:

```csharp
ICustomer customer = new Customer
{
    TotalPurchases = 120_000m
};

Console.WriteLine(customer.CalculateDiscount()); // 0.10
```

A variable statically typed as `Customer` does not automatically gain a normal class member named `CalculateDiscount`. The implementation belongs to the interface contract and is resolved through that interface.

#### 🟣 Follow-up 1: What are their limitations?

Important limitations and cautions include:

- Interfaces cannot contain ordinary per-instance fields, so defaults cannot rely on interface-owned instance state.
- Interfaces cannot define instance constructors that enforce initialization.
- A default member is not automatically callable as a public class member through the concrete type.
- Multiple inherited interfaces can provide competing defaults, creating ambiguity that a derived interface or implementing type must resolve.
- Default members can complicate interface hierarchies and make behavior less obvious.
- They should not be used to turn an interface into a stateful base class.
- Runtime/platform support matters for consumers targeting older runtimes.
- Reflection, proxies, mocking tools, AOT/trimming scenarios, and cross-language consumers need compatibility testing.
- Adding a default does not guarantee semantic compatibility if the behavior violates assumptions of an existing implementation.

#### Conflict example

```csharp
public interface IReadable
{
    string Describe() => "Readable";
}

public interface IWritable
{
    string Describe() => "Writable";
}

public sealed class Document : IReadable, IWritable
{
    string IReadable.Describe() => "Readable document";
    string IWritable.Describe() => "Writable document";
}
```

##### How this code relates to the answer

Both interfaces define a default with the same signature. `Document` explicitly resolves the meaning for each interface rather than relying on an ambiguous inherited default.

```csharp
IReadable readable = new Document();
IWritable writable = new Document();

Console.WriteLine(readable.Describe()); // Readable document
Console.WriteLine(writable.Describe()); // Writable document
```

#### 🟣 Follow-up 2: What is the binary compatibility impact?

Historically, adding an abstract member to an already published interface was both a source and binary compatibility problem for existing implementers. Providing a default body lets compatible runtimes dispatch existing implementations to the new default without requiring those implementation assemblies to be rebuilt.

However, “binary compatible” does not mean “risk free”:

- Old runtimes that do not support default interface implementations cannot execute the new contract correctly.
- A new member can conflict with members from other interfaces or future members on implementation types.
- Recompiled source can resolve calls differently because the candidate member set changed.
- Changing or removing a default implementation can change behavior for every implementation that relies on it.
- Adding an abstract interface member without a default still breaks existing implementers.

#### Safe versioning rule

Use a default interface member for small, sensible fallback behavior that can be expressed using the existing contract. If the new operation needs new state, new invariants, or implementation-specific knowledge, consider a new derived interface instead.

```csharp
public interface IAdvancedCustomer : ICustomer
{
    decimal CalculatePersonalizedDiscount(DiscountContext context);
}
```

##### How this code relates to the answer

A new derived interface makes the additional capability explicit. Existing `ICustomer` implementations remain unchanged, and consumers that require personalized behavior can ask specifically for `IAdvancedCustomer`.

---

### 🔵 7.4 Difference between `virtual`, `abstract`, `override`, `new`, and `sealed`

#### Interview-ready answer

- `virtual` provides a base implementation that derived classes may override.
- `abstract` declares a member with no implementation and requires a concrete derived class to implement it.
- `override` replaces an inherited virtual or abstract member in the same virtual dispatch slot.
- `new` hides an inherited member and creates an independent member selected primarily from the compile-time type.
- `sealed override` provides an override but prevents further derived classes from overriding that member. A `sealed` class prevents all inheritance.

#### Code example

```csharp
public abstract class Document
{
    public virtual string Format() => "Generic";

    public abstract void Save();

    public void Print() => Console.WriteLine("Document.Print");
}

public class PdfDocument : Document
{
    public override string Format() => "PDF";

    public override void Save()
    {
        Console.WriteLine("Saving PDF");
    }

    public new void Print() => Console.WriteLine("PdfDocument.Print");
}

public sealed class SecuredPdfDocument : PdfDocument
{
    public sealed override string Format() => "Secured PDF";
}
```

##### How this code relates to the answer

- `Document.Format` supplies reusable behavior and permits replacement.
- `Document.Save` requires every concrete derived type to define saving.
- `PdfDocument.Format` participates in virtual dispatch.
- `PdfDocument.Print` hides the non-virtual base member. It does not replace a virtual slot.
- `SecuredPdfDocument.Format` is the final override; another derived class cannot override it.
- `SecuredPdfDocument` is sealed, so it cannot be inherited at all.

#### 🟣 Follow-up 1: What happens when `new` is called through a base reference?

The base member is called because member hiding is based on the reference's compile-time type rather than virtual runtime dispatch.

```csharp
PdfDocument pdf = new();
Document document = pdf;

pdf.Print();      // PdfDocument.Print
document.Print(); // Document.Print

Console.WriteLine(pdf.Format());      // PDF
Console.WriteLine(document.Format()); // PDF
```

##### How this code relates to the answer

`Print` is hidden with `new`, so `pdf.Print()` binds to the derived member while `document.Print()` binds to the base member.

`Format` is overridden, so both references dispatch according to the runtime object's most-derived override and print `PDF`.

#### 🟣 Follow-up 2: When is `sealed` a breaking change?

Adding `sealed` to a previously inheritable public class is breaking for any consumer that derives from it. Their source no longer compiles, and existing derived binaries can fail to load or execute correctly against the changed library.

Adding `sealed` to a previously overridable member is breaking for consumers that override it. Removing `sealed` is usually less restrictive, but it can change optimization assumptions and extension behavior.

#### Versioning example

Library version 1:

```csharp
public class Exporter
{
    public virtual void Export() { }
}
```

Consumer:

```csharp
public sealed class CustomExporter : Exporter
{
    public override void Export() { }
}
```

Library version 2:

```csharp
public sealed class Exporter
{
    public void Export() { }
}
```

##### How this code relates to the answer

`CustomExporter` depended on `Exporter` being inheritable and `Export` being virtual. Sealing the class removes that extension contract and breaks the consumer.

#### Practical guidance

Default to sealed classes unless inheritance is a deliberate, documented, tested extension point. Designing a safe base class is a long-term compatibility commitment.

---

### 🔵 7.5 Why is `override` generally preferred over `new`?

#### Interview-ready answer

`override` preserves polymorphism. The method selected depends on the runtime object, so callers receive the derived behavior even through a base reference.

`new` only hides a member. Behavior changes with the variable's compile-time type, which is often surprising and can violate substitutability. I use `new` only when hiding is deliberate and both members represent independent APIs.

#### Code example

```csharp
public class BaseFormatter
{
    public virtual string Format() => "Base";

    public string Name() => "Base formatter";
}

public class JsonFormatter : BaseFormatter
{
    public override string Format() => "JSON";

    public new string Name() => "JSON formatter";
}

BaseFormatter formatter = new JsonFormatter();

Console.WriteLine(formatter.Format()); // JSON
Console.WriteLine(formatter.Name());   // Base formatter
```

##### How this code relates to the answer

`Format` remains polymorphic because the derived implementation overrides the base virtual member. `Name` is statically selected from `BaseFormatter`, so the hidden derived method is ignored through the base reference.

Most callers expect an object assigned to a base variable to keep its specialized behavior. `override` supports that expectation; `new` does not.

#### When `new` can be justified

- A base library later adds a member whose name collides with an existing derived member.
- The derived member intentionally has unrelated semantics.
- Source compatibility requires keeping both members.
- The hiding behavior is documented and tested.

Even then, renaming or redesigning is often clearer when you control both types.

---

### 🔵 7.6 What is the fragile base class problem?

#### Interview-ready answer

The fragile base class problem occurs when changes to a base class unexpectedly break derived classes, even when the base change appears compatible.

Derived classes can depend on protected state, virtual-call order, constructor behavior, undocumented invariants, exception behavior, or which methods call which virtual hooks. Adding a member can also collide with a derived member. Because inheritance exposes implementation details, the base and derived classes become tightly coupled across versions.

#### Constructor virtual-call problem

```csharp
public abstract class Report
{
    protected Report()
    {
        Title = BuildTitle();
    }

    public string Title { get; }

    protected abstract string BuildTitle();
}

public sealed class SalesReport : Report
{
    private readonly string _region;

    public SalesReport(string region)
    {
        _region = region;
    }

    protected override string BuildTitle() =>
        $"Sales for {_region.ToUpperInvariant()}";
}
```

##### How this code relates to the answer

The base constructor calls the virtual `BuildTitle` before the derived constructor body assigns `_region`. Runtime dispatch reaches `SalesReport.BuildTitle`, which observes partially initialized derived state and can throw `NullReferenceException`.

The base class has exposed a dangerous lifecycle assumption to every derived implementation.

#### Safer construction

```csharp
public abstract class Report
{
    protected Report(string title)
    {
        Title = title;
    }

    public string Title { get; }
}

public sealed class SalesReport : Report
{
    public SalesReport(string region)
        : base($"Sales for {Validate(region).ToUpperInvariant()}")
    {
    }

    private static string Validate(string region) =>
        string.IsNullOrWhiteSpace(region)
            ? throw new ArgumentException("Region is required.", nameof(region))
            : region;
}
```

##### How this code relates to the answer

The derived type computes the required value before passing it to the base constructor. No overridable method runs on a partially initialized object.

#### 🟣 Follow-up: How do you design an evolvable base class?

1. Prefer composition unless inheritance models a stable “is-a” relationship.
2. Keep the public/protected surface small.
3. Seal members that are not intentional extension points.
4. Avoid public or protected mutable fields.
5. Never call overridable members from constructors or finalizers.
6. Document virtual-member call order, preconditions, postconditions, and whether base implementations must be called.
7. Use the template-method pattern with narrow hooks rather than making everything virtual.
8. Keep invariants private and validate at boundaries.
9. Prefer protected methods over exposing internal data structures.
10. Make overrides independently callable where possible, rather than depending on hidden sequencing.
11. Add contract tests for third-party-style derived classes.
12. Consider an interface plus composition/delegation for open extension.
13. Follow semantic versioning and treat new abstract members, sealing, and changed virtual behavior as breaking changes.

#### Narrow-hook example

```csharp
public abstract class MessageHandler
{
    public async Task HandleAsync(
        Message message,
        CancellationToken cancellationToken)
    {
        ArgumentNullException.ThrowIfNull(message);

        await BeforeHandleAsync(message, cancellationToken);
        await HandleCoreAsync(message, cancellationToken);
        await AfterHandleAsync(message, cancellationToken);
    }

    protected virtual Task BeforeHandleAsync(
        Message message,
        CancellationToken cancellationToken) => Task.CompletedTask;

    protected abstract Task HandleCoreAsync(
        Message message,
        CancellationToken cancellationToken);

    protected virtual Task AfterHandleAsync(
        Message message,
        CancellationToken cancellationToken) => Task.CompletedTask;
}
```

##### How this code relates to the answer

The non-virtual public workflow preserves the base invariant and gives derived classes specific, documented hooks. The base controls sequencing while allowing targeted customization.

The hooks still form a compatibility contract, so their ordering and semantics should remain stable.

---

### 🔵 7.7 Can an interface have static members? Static abstract members?

#### Interview-ready answer

Yes. Interfaces can contain static members with implementations, as well as `static abstract` and `static virtual` members.

A normal static interface member belongs to the interface itself. A `static abstract` member requires each implementing type to provide a static member. Generic code can then call that member through a constrained type parameter.

This solves the long-standing problem of expressing static capabilities, especially operators, identities, factories, and parsing, in generic constraints. It enables generic math without relying on `dynamic`, reflection, or per-type delegates.

#### Static concrete member

```csharp
public interface IFileFormat
{
    static string NormalizeExtension(string extension) =>
        extension.StartsWith('.') ? extension : $".{extension}";
}

string extension = IFileFormat.NormalizeExtension("json");
```

##### How this code relates to the answer

`NormalizeExtension` has one implementation owned by the interface and is called through the interface type. Implementing types do not need to provide it.

#### Static abstract factory

```csharp
public interface IParsableValue<TSelf>
    where TSelf : IParsableValue<TSelf>
{
    static abstract TSelf Parse(string text);
}

public readonly record struct OrderId(Guid Value)
    : IParsableValue<OrderId>
{
    public static OrderId Parse(string text) =>
        new(Guid.Parse(text));
}

static T ParseValue<T>(string text)
    where T : IParsableValue<T>
{
    return T.Parse(text);
}
```

##### How this code relates to the answer

The constraint guarantees that `T` provides a static `Parse` operation returning its own type. Generic code can call `T.Parse` at compile time without reflection or a factory object.

#### Operator/generic-math example

```csharp
static T Add<T>(T left, T right)
    where T : System.Numerics.IAdditionOperators<T, T, T>
{
    return left + right;
}
```

##### How this code relates to the answer

The constraint states that `T` supplies a static addition operator with the required operand and result types. The generic algorithm can use `+` directly and remain strongly typed.

#### Limitations and trade-offs

- Static abstract members are used through constrained type parameters, not normal interface instances.
- They require supported language/runtime versions.
- The self-type pattern such as `IThing<TSelf>` adds conceptual complexity.
- Adding a new required static abstract member to a published interface can break implementers.
- Static virtual defaults can reduce that break but still require semantic and tooling compatibility review.
- They are best for truly type-level operations, not as a replacement for ordinary instance polymorphism or dependency injection.

#### Key takeaway

> Instance interfaces abstract operations on objects. Static abstract interface members abstract operations supplied by the type itself.

---

### 🔵 7.8 What is explicit interface implementation? When is it useful?

#### Interview-ready answer

Explicit interface implementation defines a member using the qualified interface name, such as `void IDisposable.Dispose()`. The member is accessible only through a reference of that interface type, not directly through the class's public surface.

It is useful when two interfaces have conflicting members, when each interface needs different behavior for the same signature, or when an interface member should not appear as a normal public operation on the concrete type.

#### Code example

```csharp
public interface IReadable
{
    string Open();
}

public interface IWritable
{
    string Open();
}

public sealed class Document : IReadable, IWritable
{
    string IReadable.Open() => "Opened for reading";

    string IWritable.Open() => "Opened for writing";
}
```

##### How this code relates to the answer

The two contracts use the same signature but require different meanings. Qualification gives each interface its own implementation.

```csharp
var document = new Document();

// document.Open(); // Not available directly

Console.WriteLine(((IReadable)document).Open()); // Opened for reading
Console.WriteLine(((IWritable)document).Open()); // Opened for writing
```

The caller selects behavior by viewing the object through the intended contract.

#### Hiding an advanced contract member

```csharp
public sealed class Resource : IDisposable
{
    public void Close()
    {
        // Friendly domain operation.
    }

    void IDisposable.Dispose()
    {
        Close();
    }
}
```

##### How this code relates to the answer

The concrete API emphasizes `Close`, while `IDisposable.Dispose` remains available to `using` and interface-based infrastructure. The interface obligation is fulfilled without adding another prominent public method to the class API.

#### Limitations

- Explicit members cannot be called directly through the concrete type.
- They do not declare ordinary access modifiers.
- Overuse can make an API difficult to discover.
- Casting to the interface may be necessary.
- If a value type is converted to an interface reference, boxing may occur.

---

### 🔵 7.9 How does the runtime dispatch a virtual call versus an interface call?

#### Interview-ready answer

A virtual call targets a known class-hierarchy slot. Conceptually, the runtime obtains the object's method-table information and selects the most-derived implementation for that virtual slot.

An interface call starts from an interface contract rather than one fixed class slot. The runtime must resolve the object's implementation of that interface member, often through interface maps, dispatch cells, caches, or stubs.

Interface dispatch can require more resolution machinery, but modern .NET dynamically caches targets and can devirtualize or inline both virtual and interface calls when the concrete type is known or sufficiently predictable. The exact cost must be measured.

#### Virtual-call example

```csharp
public abstract class Animal
{
    public abstract string Speak();
}

public sealed class Dog : Animal
{
    public override string Speak() => "Woof";
}

static string MakeSound(Animal animal) => animal.Speak();
```

##### How this code relates to the answer

The call site is associated with the `Animal.Speak` virtual contract. For a `Dog` object, runtime dispatch selects the `Dog.Speak` implementation in that virtual slot.

Because `Dog` is sealed, the JIT may sometimes prove the target and replace the indirect dispatch with a direct call or inline the method.

#### Interface-call example

```csharp
public interface ISpeaker
{
    string Speak();
}

public sealed class Dog : ISpeaker
{
    public string Speak() => "Woof";
}

static string MakeSound(ISpeaker speaker) => speaker.Speak();
```

##### How this code relates to the answer

The runtime must map `ISpeaker.Speak` to the implementation supplied by the object's concrete type. Different unrelated types can implement the same interface member, so resolution is not based only on one inheritance slot.

#### Performance considerations

- Both forms are usually cheap enough for normal application code.
- Tiered compilation and profile-guided optimization can optimize common targets.
- Sealed classes/methods and known concrete types improve devirtualization opportunities.
- Highly polymorphic call sites are harder to inline.
- Interface calls on structs can box when the value is first converted to an interface reference.
- Constrained generic interface calls can avoid boxing and may specialize by value type.
- Data locality and allocations often matter more than the dispatch difference.

#### Constrained generic example

```csharp
static string Speak<T>(T speaker)
    where T : ISpeaker
{
    return speaker.Speak();
}
```

##### How this code relates to the answer

When `T` is a struct implementing `ISpeaker`, constrained generic dispatch can invoke the implementation without first converting the value to an interface object. For class types, the JIT may also use type information to optimize the call.

#### Hot-path rule

Do not replace a clean abstraction merely because interface dispatch might be slower. Benchmark representative implementations and inputs, then inspect JIT output if dispatch appears in a measured bottleneck.

---

### 🔵 7.10 What is polymorphism?

#### Interview-ready answer

Polymorphism means one contract can represent multiple concrete forms, and the appropriate behavior is selected for the actual implementation.

In C#, runtime polymorphism is commonly achieved through virtual/abstract members and interfaces. Compile-time polymorphism also appears through overloads, generics, and static abstract interface members.

The design benefit is that callers depend on an abstraction and do not need type-specific conditionals for every implementation.

#### Interface-polymorphism example

```csharp
public interface IPaymentMethod
{
    Task<PaymentResult> PayAsync(
        Money amount,
        CancellationToken cancellationToken);
}

public sealed class CardPayment : IPaymentMethod
{
    public Task<PaymentResult> PayAsync(
        Money amount,
        CancellationToken cancellationToken)
    {
        return ChargeCardAsync(amount, cancellationToken);
    }
}

public sealed class BankTransfer : IPaymentMethod
{
    public Task<PaymentResult> PayAsync(
        Money amount,
        CancellationToken cancellationToken)
    {
        return InitiateTransferAsync(amount, cancellationToken);
    }
}

public sealed class CheckoutService
{
    public Task<PaymentResult> CheckoutAsync(
        IPaymentMethod paymentMethod,
        Money total,
        CancellationToken cancellationToken)
    {
        return paymentMethod.PayAsync(total, cancellationToken);
    }
}
```

##### How this code relates to the answer

`CheckoutService` knows only the `IPaymentMethod` contract. At runtime, the call executes either card or bank-transfer behavior according to the concrete object. Adding another implementation does not require a `switch` inside `CheckoutService`.

#### Polymorphism is not merely inheritance

Polymorphism also includes:

- Interface substitution across unrelated classes or structs.
- Generic algorithms working with different type arguments.
- Static abstract interface members for type-level behavior.
- Overload selection at compile time.

In interviews, clarify whether the question asks specifically about runtime subtype polymorphism or the broader concept.

#### Trade-offs

Benefits:

- Lower coupling.
- Open extension through new implementations.
- Easier substitution, testing, decoration, and composition.
- Behavior can live with the type that owns it.

Costs:

- Additional abstraction and navigation.
- Virtual/interface dispatch may inhibit some inlining.
- Poorly designed hierarchies can create fragile base classes.
- Too many tiny interfaces can fragment the model.
- Runtime substitution does not automatically guarantee semantic substitutability.

#### Liskov-substitution reminder

A subtype must preserve the meaningful expectations of its base contract, not merely compile. It should not strengthen preconditions, weaken promised postconditions, violate invariants, or introduce surprising exceptions for valid base-contract inputs.

#### Key takeaway

> Polymorphism lets callers use one stable abstraction while implementations provide different behavior. Good polymorphism requires both mechanical dispatch and a consistent behavioral contract.

---

### Quick Revision

#### 30-second answer

An interface models a capability and supports multiple implementations across classes and structs; an abstract class models a related family with shared state, constructors, and implementation. Default interface members were added mainly to evolve interfaces more compatibly, but they have state, ambiguity, runtime-support, and semantic limitations. `virtual` permits replacement, `abstract` requires it, `override` participates in runtime dispatch, `new` hides by compile-time type, and `sealed` closes inheritance or an override. Prefer `override` because it preserves polymorphism. The fragile base class problem comes from derived types depending on base implementation details, so keep extension points narrow and never call overridable methods from constructors. Static abstract interface members enable generic algorithms over operators, factories, and type-level behavior. Explicit interface implementation resolves conflicts or hides contract-specific members. Virtual and interface calls use different dispatch machinery, but the JIT can optimize both. Polymorphism means using one contract with multiple concrete behaviors.

#### Common interview traps

1. **Incorrect:** Interfaces contain no implementations.
   **Correct:** Modern interfaces can contain default and static implementations.

2. **Incorrect:** Default interface members turn interfaces into normal base classes.
   **Correct:** Interfaces still lack ordinary per-instance fields and constructor-controlled state.

3. **Incorrect:** Adding any default member is automatically risk free.
   **Correct:** It can create conflicts, source rebinding, runtime compatibility, or semantic problems.

4. **Incorrect:** `new` is another form of `override`.
   **Correct:** `new` creates an independently selected hidden member.

5. **Incorrect:** Calling a hidden member through a base reference executes the derived member.
   **Correct:** The base member is selected from the reference's compile-time type.

6. **Incorrect:** Sealing a public type is a harmless optimization.
   **Correct:** It breaks consumers that derive from the type or override the sealed member.

7. **Incorrect:** Protected access makes a base class easy to evolve.
   **Correct:** Every protected member becomes part of the inheritance compatibility surface.

8. **Incorrect:** Calling virtual methods from a constructor is safe because the object has the derived runtime type.
   **Correct:** Derived fields may not yet be initialized.

9. **Incorrect:** Static abstract interface members are called on interface instances.
   **Correct:** They are normally invoked through constrained generic type parameters.

10. **Incorrect:** Explicit interface implementations are ordinary public class members.
    **Correct:** They are available through the relevant interface view.

11. **Incorrect:** Interface dispatch is always much slower than virtual dispatch.
    **Correct:** Modern runtimes cache, devirtualize, specialize, and inline where possible; measure the actual site.

12. **Incorrect:** Inheritance alone guarantees valid polymorphism.
    **Correct:** Implementations must also preserve the behavioral contract.

---

## 8. Encapsulation and Access

### 🔵 8.1 List the access modifiers and what they do

#### Interview-ready answer

C# provides six main accessibility levels:

- `public`: Accessible from any assembly, subject to the containing type's accessibility.
- `private`: Accessible only inside the containing class or struct.
- `protected`: Accessible inside the containing type and derived types.
- `internal`: Accessible anywhere in the same assembly.
- `protected internal`: Accessible from the same assembly **or** from a derived type in another assembly.
- `private protected`: Accessible from the containing type or a derived type, but only while that code is in the same assembly.

A top-level type can also be declared `file`, which restricts it to the current source file. Top-level types otherwise support `public` or `internal`; nested types support the full member accessibility set.

#### Example

```csharp
public class Account
{
    public string Id { get; init; } = string.Empty;
    private decimal _balance;
    protected virtual void Validate() { }
    internal void RebuildSnapshot() { }
    protected internal void WriteAuditEntry() { }
    private protected void UpdateInvariant() { }
}

file sealed class AccountMappingHelper
{
}
```

##### How this code relates to the answer

- `Id` is part of the public contract.
- `_balance` is hidden implementation state.
- `Validate` is available to derived classes, including external derived classes.
- `RebuildSnapshot` is available only within the assembly.
- `WriteAuditEntry` uses the broader OR-style access of `protected internal`.
- `UpdateInvariant` is restricted to the same assembly's inheritance hierarchy.
- `AccountMappingHelper` is visible only in its source file.

#### Key takeaway

> Accessibility is constrained by both the member and its containing types. A `public` member inside an `internal` type is not public outside the assembly.

---

### 🔵 8.2 Difference between `internal` and `private`

#### Interview-ready answer

`private` limits access to the containing type. `internal` allows access from any code in the same assembly.

I use `private` for implementation details owned by one type. I use `internal` for collaboration between types inside one component when those members must not become part of the external contract.

#### Example

```csharp
internal sealed class OrderRepository
{
    private readonly DbConnection _connection;

    internal OrderRepository(DbConnection connection)
    {
        _connection = connection;
    }

    private DbCommand CreateCommand(string sql)
    {
        return _connection.CreateCommand();
    }
}
```

##### How this code relates to the answer

Other code in the assembly can construct and use `OrderRepository`, but external assemblies cannot. Only `OrderRepository` itself can call `CreateCommand` or access `_connection`.

`internal` is therefore assembly encapsulation, while `private` is type encapsulation.

---

### 🔵 8.3 Difference between `protected internal` and `private protected`

#### Interview-ready answer

`protected internal` means **same assembly OR derived type**. A non-derived type in the same assembly can access it, and a derived type in another assembly can access it through the inheritance rules.

`private protected` means **same assembly AND containing/derived type**. It is for inheritance collaboration that must not be exposed to external subclasses.

#### Example

```csharp
public class BaseProcessor
{
    protected internal void BroadHook() { }
    private protected void AssemblyHook() { }
}

public sealed class SameAssemblyHelper
{
    public void Run(BaseProcessor processor)
    {
        processor.BroadHook();
        // processor.AssemblyHook(); // Not derived, so not accessible.
    }
}

public class SameAssemblyDerived : BaseProcessor
{
    public void Run()
    {
        BroadHook();
        AssemblyHook();
    }
}
```

##### How this code relates to the answer

The helper can call `BroadHook` because it is in the same assembly even though it is not derived. Only the derived type can call `AssemblyHook`, and an external derived type would still be blocked because `private protected` also requires same-assembly access.

#### Memory aid

- `protected internal`: protected **OR** internal.
- `private protected`: protected **AND** internal.

---

### 🔵 8.4 What does `InternalsVisibleTo` do? What are its risks?

#### Interview-ready answer

`InternalsVisibleTo` grants a named friend assembly access to the declaring assembly's `internal` types and members. It is commonly used by test assemblies or tightly coupled companion assemblies.

Its main risk is that it widens the effective compatibility surface. Friend code can become dependent on implementation details, bypass intended public boundaries, and make refactoring harder. If the friend assembly is not strongly identified where required, assembly identity or spoofing concerns also matter.

#### Example

```csharp
using System.Runtime.CompilerServices;

[assembly: InternalsVisibleTo("Orders.Tests")]

internal sealed class OrderNumberGenerator
{
    internal string Next() => Guid.NewGuid().ToString("N");
}
```

##### How this code relates to the answer

`Orders.Tests` can directly use `OrderNumberGenerator` even though normal external consumers cannot. The access grant applies at the assembly level, not to one chosen type or method.

#### Risks

- Tests become tightly coupled to internal implementation rather than observable behavior.
- Internal refactoring causes friend-assembly build breaks.
- Production companion assemblies can bypass intended architecture boundaries.
- Every internal member becomes accessible to that friend assembly.
- Strong-named assemblies require the friend's full public key in the declaration.
- It can encourage “internal as public for tests” rather than better seams.

#### 🟣 Follow-up: How would you scope it narrowly?

`InternalsVisibleTo` cannot be limited to selected members. Scope it operationally:

1. Grant access only to specifically named assemblies.
2. Use a dedicated test assembly rather than a broad shared test utility assembly.
3. Strong-name and specify the full public key when the production assembly is strong-named.
4. Keep most members `private`; only members that truly need assembly collaboration should be `internal`.
5. Expose a narrow internal facade rather than many internal implementation types.
6. Prefer testing public behavior, or extract a small public/internal interface when it represents a real seam.
7. Add architecture tests that prevent friend access from spreading.

```csharp
internal interface IClockSource
{
    DateTimeOffset UtcNow { get; }
}
```

##### How this code relates to the answer

A narrow internal abstraction gives tests one deliberate seam. Even though the friend can technically see every internal member, conventions and architecture checks can keep usage focused on `IClockSource`.

---

### 🔵 8.5 How does `internal` behave across assemblies?

#### Interview-ready answer

`internal` is visible within the same compiled assembly, not the same namespace, project folder, or solution. Another project that references the DLL cannot access its internals unless friendship is granted with `InternalsVisibleTo`.

Namespaces do not create security or accessibility boundaries. Multiple projects usually produce multiple assemblies even if they use the same namespace.

#### Example

```csharp
// Assembly: Company.Orders.Core.dll
namespace Company.Orders;

internal sealed class OrderPolicy
{
}
```

```csharp
// Assembly: Company.Orders.Api.dll
namespace Company.Orders;

// var policy = new OrderPolicy(); // Inaccessible despite same namespace.
```

##### How this code relates to the answer

The namespace text matches, but the code is compiled into different assemblies. Accessibility follows the assembly identity, so `OrderPolicy` remains hidden.

---

### 🔵 8.6 Rule for choosing between `public`, `internal`, and `private`

#### Interview-ready answer

My rule is **start with the narrowest accessibility and widen only for a demonstrated caller**:

1. `private` by default for implementation.
2. `internal` for collaboration inside the component/assembly.
3. `public` only for a deliberate, documented, supported external contract.

Every public member is a long-term compatibility, security, documentation, testing, and maintenance commitment. I design the public surface around stable capabilities and keep implementation types internal.

#### Practical questions

Before making something public, ask:

- Is there a real external use case?
- Can I support its behavior across versions?
- Does it expose implementation details or mutable state?
- Is the name and abstraction understandable without internal context?
- Can misuse violate invariants or security assumptions?
- Would a smaller interface or facade be safer?

---

### 🔵 8.7 A library exposes too much surface and cannot evolve. How do you reduce it without breaking consumers?

#### Interview-ready answer

I would not remove public members immediately. I would introduce a smaller replacement API, route old members through it, deprecate the old surface, collect usage evidence, migrate consumers, and remove old members only in a planned major version.

Binary compatibility, source compatibility, behavior, serialization, reflection, and inheritance must be reviewed separately.

#### Migration plan

1. Inventory public APIs and actual consumers.
2. Classify members as stable contract, accidental exposure, obsolete, or unsafe.
3. Add a cohesive facade or replacement abstraction.
4. Keep old members as adapters delegating to one implementation.
5. Mark old APIs `[Obsolete]` with actionable guidance.
6. Stop adding features to the legacy path.
7. Publish analyzers/code fixes and migration documentation.
8. Track usage with package telemetry where appropriate, repository search, or consumer feedback.
9. Protect compatibility with API-baseline tooling and contract tests.
10. Remove only under semantic-versioning policy, normally a major release.

#### Adapter example

```csharp
public sealed class LegacyClient
{
    private readonly ModernClient _modern;

    public LegacyClient(ModernClient modern)
    {
        _modern = modern;
    }

    [Obsolete("Use ModernClient.SendAsync(Request, CancellationToken).")]
    public Task<string> SendAsync(string url, string body)
    {
        var request = new Request(new Uri(url), body);
        return _modern.SendAsync(request, CancellationToken.None);
    }
}
```

##### How this code relates to the answer

Existing callers keep compiling and running. New behavior is centralized in `ModernClient`, while the obsolete method translates the old shape into the new contract. This shrinks the **recommended** surface before physically shrinking the binary surface.

#### Additional techniques

- Hide new implementations behind public interfaces and internal concrete types.
- Seal types or members only in a breaking release if consumers may inherit/override.
- Replace public constructors with factories gradually, keeping constructors as adapters.
- Avoid changing public fields into properties without considering binary compatibility.
- Preserve old serialization names/contracts or add versioned DTOs.
- Use type forwarding when moving public types between assemblies.
- If removal is impossible, freeze the legacy API and build an independent v2 namespace/package.

### Quick Revision

#### 30-second answer

Start private, widen to internal for assembly collaboration, and publish only deliberate supported contracts. Protected internal is an OR rule; private protected is an AND rule. Friend assemblies widen the effective internal surface. Reduce public APIs through adapters and staged deprecation, not immediate removal.

---

## 9. Properties and Fields

### 🔵 9.1 What is a property? What is an auto-property?

#### Interview-ready answer

A property is an accessor-based member exposed with field-like syntax. Its `get`, `set`, or `init` accessors are methods in metadata and can contain logic.

An auto-property has accessors without bodies; the compiler synthesizes a hidden backing field and trivial accessor implementations.

#### Example

```csharp
public sealed class Product
{
    private decimal _price;

    public decimal Price
    {
        get => _price;
        set => _price = value >= 0
            ? value
            : throw new ArgumentOutOfRangeException(nameof(value));
    }

    public string Name { get; set; } = string.Empty;
}
```

##### How this code relates to the answer

`Price` is a full property with an explicit backing field and validation. `Name` is an auto-property; the compiler creates hidden storage and simple getter/setter methods.

Properties provide an abstraction over access. Public fields expose storage directly and cannot later gain validation without changing the metadata contract.

---

### 🔵 9.2 What is an init-only property?

#### Interview-ready answer

An init-only property uses `init` instead of `set`. It can be assigned during object initialization, in the type's constructor, and in supported initialization contexts, but not through ordinary mutation after initialization.

It supports immutable-style models while keeping object-initializer syntax.

#### Example

```csharp
public sealed class Customer
{
    public string Id { get; init; } = string.Empty;
    public string Name { get; init; } = string.Empty;
}

var customer = new Customer
{
    Id = "C-100",
    Name = "Shubham"
};

// customer.Name = "Changed"; // Compile-time error.
```

##### How this code relates to the answer

The values are writable while construction is in progress. Once the initializer finishes, callers cannot assign them normally. This is shallow immutability: an init-only property holding a mutable object does not make that object immutable.

---

### 🔵 9.3 What is a `required` member?

#### Interview-ready answer

A `required` field or property tells the compiler that object creation must initialize that member through an object initializer or a constructor recognized as setting required members.

It is compile-time construction enforcement, not automatic runtime validation. A caller can still assign `null` with warnings suppressed, reflection and serializers may behave differently, and `required` does not validate business rules.

#### Example

```csharp
public sealed class UserRegistration
{
    public required string Email { get; init; }
    public required string DisplayName { get; init; }
}

var registration = new UserRegistration
{
    Email = "user@example.com",
    DisplayName = "User"
};
```

##### How this code relates to the answer

Omitting either member causes a compiler error at a normal construction site. `init` prevents later reassignment, while `required` forces the caller to provide the initial assignment.

Validation still belongs in construction logic or a factory:

```csharp
public static UserRegistration Create(string email, string displayName)
{
    if (string.IsNullOrWhiteSpace(email))
        throw new ArgumentException("Email is required.", nameof(email));

    return new UserRegistration
    {
        Email = email,
        DisplayName = displayName
    };
}
```

---

### 🔵 9.4 What is a `field`-backed property in C# 14? What problem does it solve?

#### Interview-ready answer

C# 14 introduces the contextual keyword `field` inside a property accessor. It refers to the compiler-synthesized backing field, allowing accessor logic without declaring a manually named field.

It solves the boilerplate and accidental-bypass problem where adding validation to an auto-property previously required a separate field visible throughout the containing type.

#### Example

```csharp
public sealed class TimePeriod
{
    public double Hours
    {
        get;
        set => field = value >= 0
            ? value
            : throw new ArgumentOutOfRangeException(nameof(value));
    }
}
```

##### How this code relates to the answer

The compiler still owns the backing field. The setter uses `field` to validate and store the value, while the getter remains automatic. No `_hours` member is declared or accidentally modified elsewhere.

#### Important caveat

Because `field` is contextual, an existing member named `field` can create ambiguity inside accessors. Use `this.field` to refer to a real member when necessary, or rename it during migration.

---

### 🔵 9.5 What is a computed property? When would you avoid one?

#### Interview-ready answer

A computed property calculates its result instead of returning stored backing data.

I use one when the operation is deterministic, side-effect free, conceptually an attribute of the object, and inexpensive enough that callers will not be surprised. I avoid it for I/O, asynchronous work, expensive repeated computation, hidden allocation, mutation, or operations that can fail for routine environmental reasons. Those should usually be methods.

#### Example

```csharp
public sealed class Rectangle
{
    public double Width { get; init; }
    public double Height { get; init; }

    public double Area => Width * Height;
}
```

##### How this code relates to the answer

`Area` is cheap, deterministic, side-effect free, and naturally describes current object state. A property communicates that callers may read it like data.

Avoid this style:

```csharp
public CustomerProfile Profile =>
    _httpClient.GetFromJsonAsync<CustomerProfile>(_url).Result!;
```

The property hides network I/O, blocking, exceptions, and latency. `GetProfileAsync` would communicate the operation correctly.

---

### 🔵 9.6 What is a collection initializer? An object initializer?

#### Interview-ready answer

An object initializer assigns accessible fields/properties immediately after construction. A collection initializer calls an accessible `Add` method for each entry after constructing the collection.

They are syntax conveniences, not atomic construction transactions. If an assignment or `Add` throws, construction fails and prior initializer operations may already have occurred on the temporary instance.

#### Example

```csharp
var customer = new Customer
{
    Name = "Shubham",
    City = "Pune"
};

var numbers = new List<int>
{
    10,
    20,
    30
};
```

##### How this code relates to the answer

The first form constructs `Customer`, then invokes the relevant setters. The second constructs `List<int>`, then conceptually calls `Add(10)`, `Add(20)`, and `Add(30)`.

A custom type can participate if it is enumerable and has suitable `Add` methods.

---

### 🔵 9.7 How does a property with a backing field differ from an auto-property at the IL level?

#### Interview-ready answer

Both are represented by property metadata plus accessor methods. An auto-property also gets a compiler-generated private backing field, usually decorated with compiler-generated metadata. Its accessors are trivial loads/stores.

A manually backed property uses the explicitly declared field and emits the logic written in the accessors. At runtime, callers invoke accessors in either case; a property is not itself a storage slot.

#### Source comparison

```csharp
public string Name { get; set; } = string.Empty;
```

Conceptually resembles:

```csharp
private string _name = string.Empty;

public string Name
{
    get => _name;
    set => _name = value;
}
```

##### How this code relates to the answer

Both forms produce a field and `get_Name`/`set_Name` methods. The exact synthesized field name is compiler-defined and should not be treated as a stable public contract. The JIT can inline trivial accessors, so auto-properties do not inherently impose meaningful call overhead in optimized code.

Reflection and serializers can distinguish fields from properties, and changing a published field into a property is still a binary-contract change.

---

### 🔵 9.8 What is null-conditional assignment? When does the right-hand side evaluate?

#### Interview-ready answer

C# 14 allows assignment through null-conditional access, such as `customer?.Name = CreateName()`. The assignment occurs only if the receiver is non-null. If it is null, the right-hand side is not evaluated.

This also supports indexers and compound assignments. It is short-circuiting convenience, not synchronization.

#### Example

```csharp
Customer? customer = FindCustomer();

customer?.DisplayName = BuildDisplayName();
```

##### How this code relates to the answer

`BuildDisplayName()` runs only when `customer` is non-null. The current value of `DisplayName` does not control evaluation; only the receiver's nullness does.

```csharp
Action? handler = null;
handler?.Invoke();

Widget? widget = FindWidget();
widget?.Updated += OnUpdated;
```

Compound assignment is also conditional. If `widget` is null, handler attachment and any right-side work are skipped.

#### Limitation

A conditional access is not a ref variable, so it cannot be passed by `ref` or used for conditional ref assignment.

### Quick Revision

#### 30-second answer

Properties are accessor abstractions; fields are storage. Auto-properties synthesize backing fields. Init controls when assignment is allowed, while required controls whether creation must assign a member. Neither validates business rules or gives deep immutability. C# 14 field-backed properties reduce boilerplate, and null-conditional assignment skips the right side when the receiver is null.

---

## 10. Constructors and Initialization

### 🔵 10.1 What is a constructor?

#### Interview-ready answer

A constructor is a special member invoked when an instance is created. It initializes the object's state and should establish its invariants before the instance becomes usable.

It has the type's name, no return type, and can be overloaded. Constructors can control accessibility and delegate to another constructor with `this` or to a base constructor with `base`.

#### Example

```csharp
public sealed class BankAccount
{
    public BankAccount(string accountNumber, decimal openingBalance)
    {
        if (string.IsNullOrWhiteSpace(accountNumber))
            throw new ArgumentException("Account number is required.", nameof(accountNumber));

        if (openingBalance < 0)
            throw new ArgumentOutOfRangeException(nameof(openingBalance));

        AccountNumber = accountNumber;
        Balance = openingBalance;
    }

    public string AccountNumber { get; }
    public decimal Balance { get; private set; }
}
```

##### How this code relates to the answer

The constructor validates required data before publishing a usable account. Both properties are initialized together, so successful construction establishes the invariant.

---

### 🔵 10.2 What is constructor chaining with `this` and `base`?

#### Interview-ready answer

`this(...)` delegates from one constructor to another constructor in the same type. `base(...)` invokes a constructor on the base class.

A constructor initializer runs before the current constructor body. Use `this` to centralize same-type initialization and `base` to satisfy base-class construction requirements.

#### Example

```csharp
public class Person
{
    protected Person(string name)
    {
        Name = name;
    }

    public string Name { get; }
}

public sealed class Employee : Person
{
    public Employee(string name)
        : this(name, "Unassigned")
    {
    }

    public Employee(string name, string department)
        : base(name)
    {
        Department = department;
    }

    public string Department { get; }
}
```

##### How this code relates to the answer

The one-argument `Employee` constructor delegates to the two-argument constructor. That constructor invokes `Person(string)`, then assigns `Department`. Initialization logic remains centralized.

A constructor uses either `this` or `base` directly, not both; a `this` chain eventually reaches one that invokes `base`.

---

### 🔵 10.3 What is a primary constructor on a class?

#### Interview-ready answer

A class primary constructor places parameters on the class declaration. Those parameters are in scope throughout the type body and can initialize members, be passed to the base constructor, or be referenced by instance members.

They remain parameters, not automatically generated properties or fields. The compiler stores them only when required by later instance-member use.

#### Example

```csharp
public sealed class OrderService(
    IOrderRepository repository,
    ILogger<OrderService> logger)
{
    public async Task<Order?> GetAsync(
        Guid id,
        CancellationToken cancellationToken)
    {
        logger.LogInformation("Loading order {Id}", id);
        return await repository.GetAsync(id, cancellationToken);
    }
}
```

##### How this code relates to the answer

`repository` and `logger` are constructor parameters in scope inside instance members. Because `GetAsync` uses them after construction, the compiler must preserve their values in instance storage, but they do not become public properties named `repository` or `logger`.

#### 🟣 Follow-up 1: What does it not guarantee compared with a record?

For an ordinary class, primary constructor parameters do not automatically create public positional properties, value equality, `Deconstruct`, synthesized printing, or `with` support.

```csharp
public class Person(string firstName, string lastName);
public record PersonRecord(string FirstName, string LastName);
```

The record's positional parameters become public properties and participate in synthesized value-oriented behavior. The ordinary class's parameters remain constructor parameters unless explicitly exposed.

#### 🟣 Follow-up 2: How does it interact with closure allocation?

If a primary-constructor parameter is used only during field/property initialization, it might not need separate retained storage beyond those initialized members. If an instance member captures/references it later, the compiler must preserve it as instance state.

A separate closure object is generally associated with lambdas/local functions that capture variables, not simply with ordinary instance-member access. A lambda stored by the object can involve both a delegate and capture representation depending on what it captures.

```csharp
public sealed class Filter(int threshold)
{
    private readonly Func<int, bool> _predicate = value => value >= threshold;
}
```

##### How this code relates to the answer

The lambda must retain access to `threshold` after construction. The compiler emits storage/delegate machinery needed for that capture. This can allocate more than a direct method implementation:

```csharp
public sealed class Filter(int threshold)
{
    public bool Matches(int value) => value >= threshold;
}
```

The second form uses normal instance behavior and avoids storing a per-instance delegate solely for the comparison.

---

### 🔵 10.4 Order of field initializers, base constructor, and constructor body

#### Interview-ready answer

For construction of a derived class, the practical sequence is:

1. Memory for the complete object is allocated and zero-initialized.
2. Constructor arguments/initializers are evaluated as required.
3. Instance field initializers for the derived type execute before its constructor body, but base construction must complete before the derived body runs.
4. The base constructor chain runs, with each base type performing its own initialization.
5. The derived constructor body runs.

The exact language specification sequence has subtleties, so the safe rule is: base constructors run before derived constructor bodies, and no overridable code should observe partially initialized derived state.

#### Observable example

```csharp
public class Base
{
    public Base()
    {
        Console.WriteLine("Base constructor");
    }
}

public sealed class Derived : Base
{
    private readonly string _value = Initialize();

    public Derived()
    {
        Console.WriteLine("Derived constructor body");
    }

    private static string Initialize()
    {
        Console.WriteLine("Derived field initializer");
        return "Ready";
    }
}
```

##### How this code relates to the answer

The output is `Derived field initializer`, then `Base constructor`, then `Derived constructor body`. Derived field initializers run before the base constructor body; constructor bodies then run base-to-derived. Object-initializer assignments run after construction. This ordering is language-defined. Do not call virtual members during construction: state assigned in the derived constructor body is not ready yet. See [constructor initialization order](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/classes-and-structs/constructors).

---

### 🔵 10.5 Why is calling a virtual method from a constructor dangerous?

#### Interview-ready answer

Virtual dispatch uses the runtime type even while the base constructor is running. Therefore, a base constructor can call an override on a derived object before the derived constructor body has initialized its fields.

The override may observe default values, violate invariants, throw, or leak the partially constructed object.

#### Example

```csharp
public abstract class Report
{
    protected Report()
    {
        Title = BuildTitle();
    }

    public string Title { get; }
    protected abstract string BuildTitle();
}

public sealed class RegionalReport : Report
{
    private readonly string _region;

    public RegionalReport(string region)
    {
        _region = region;
    }

    protected override string BuildTitle() => _region.ToUpperInvariant();
}
```

##### How this code relates to the answer

`Report` calls `BuildTitle` before `RegionalReport` assigns `_region`. The override sees `null` and can throw. Avoid overridable calls from constructors; pass validated data to the base constructor or use a factory after complete construction.

---

### 🔵 10.6 What happens if a constructor throws? What state is the object in?

#### Interview-ready answer

If a constructor throws, object creation fails and the caller receives no reference from that `new` expression. The allocated object is considered incompletely constructed and becomes eligible for garbage collection once no hidden references remain.

Any side effects completed before the throw remain: files opened, events subscribed, registrations made, external writes performed, or `this` references leaked. Managed memory is reclaimed automatically, but external resources and leaked references require deliberate cleanup.

#### Example

```csharp
public sealed class Subscription
{
    public Subscription(IEventSource source)
    {
        source.Changed += OnChanged;
        throw new InvalidOperationException("Initialization failed.");
    }

    private void OnChanged(object? sender, EventArgs args) { }
}
```

##### How this code relates to the answer

The caller never receives a valid `Subscription`, but the event source may still hold a delegate referencing the partially constructed object. That leak can keep it alive and invoke behavior on invalid state.

#### Safer pattern

Validate first, acquire resources second, and clean up on failure:

```csharp
public static Subscription Create(IEventSource source)
{
    ArgumentNullException.ThrowIfNull(source);

    var subscription = new Subscription(source, subscribe: false);
    subscription.Start();
    return subscription;
}
```

Factories can stage work and dispose temporary resources before publishing the instance.

#### Finalizer nuance

Do not rely on a finalizer to repair arbitrary failed construction. If a type directly owns unmanaged resources, follow the safe-handle/dispose pattern and make finalization robust against partial initialization.

---

### 🔵 10.7 How do you prevent a type from being constructed in an invalid state?

#### Interview-ready answer

Make invalid states unrepresentable where practical:

- Require essential values through constructors or factories.
- Validate before assigning/publishing state.
- Use value objects instead of unrelated primitives.
- Prefer immutable fields/init-only properties.
- Keep setters private.
- Use factories when construction can fail, is asynchronous, or needs multiple steps.
- Return a result type for expected validation failure rather than throwing indiscriminately.
- Avoid public parameterless constructors unless the domain has a valid empty state.
- Defensively copy mutable inputs.

#### Example

```csharp
public sealed class EmailAddress
{
    private EmailAddress(string value)
    {
        Value = value;
    }

    public string Value { get; }

    public static bool TryCreate(string? text, out EmailAddress? email)
    {
        if (string.IsNullOrWhiteSpace(text) || !text.Contains('@'))
        {
            email = null;
            return false;
        }

        email = new EmailAddress(text.Trim());
        return true;
    }
}
```

##### How this code relates to the answer

The constructor is private, so callers cannot bypass validation. A successful `EmailAddress` always contains a nonblank value satisfying the simplified rule. Expected invalid input is represented by `false`, not a half-valid object.

---

### 🔵 10.8 Rule for constructors in a domain model

#### Interview-ready answer

My rule is: a successfully constructed domain object must satisfy its invariants and be immediately usable.

Constructors should be small, deterministic, and free of I/O. They should validate intrinsic invariants, copy mutable inputs when ownership matters, and avoid publishing `this`. Use factories/domain services for complex, asynchronous, external, or policy-dependent creation.

#### Domain rules

- Constructor parameters represent mandatory invariant data.
- Optional state should have an explicit valid default.
- Avoid service locator calls and database/network access.
- Do not raise external events or register globally before success.
- Prefer named factories for multiple creation modes.
- Keep ORM/serializer accommodations separated from the domain contract where possible.
- Ensure `default` is considered when designing structs.

### Quick Revision

#### 30-second answer

Successful construction should establish invariants without I/O or leaking this. Constructor chaining centralizes initialization. Derived field initializers precede base constructor bodies, while constructor bodies run base-to-derived. Primary-constructor parameters are not automatic class properties. Never call overridable members during construction, and clean up resources if creation fails.

---

## 11. Equality, Hashing, and Comparison

### 🔵 11.1 Difference between reference equality and value equality

#### Interview-ready answer

Reference equality asks whether two variables refer to the exact same object. Value equality asks whether two values represent the same logical data.

For plain classes, default equality is usually identity-based. Structs and records are value-oriented, though type authors can customize equality. `ReferenceEquals` explicitly tests identity for reference types.

#### Example

```csharp
public sealed class Customer
{
    public string Email { get; init; } = string.Empty;
}

var first = new Customer { Email = "a@example.com" };
var second = new Customer { Email = "a@example.com" };
var third = first;

Console.WriteLine(ReferenceEquals(first, second)); // False
Console.WriteLine(ReferenceEquals(first, third));  // True
Console.WriteLine(first.Equals(second));           // False by default
```

##### How this code relates to the answer

`first` and `second` contain matching data but are separate objects, so plain-class equality remains false. `third` refers to the same object as `first`.

---

### 🔵 11.2 What is the `Equals`/`GetHashCode` contract?

#### Interview-ready answer

The essential contract is:

- Equality is reflexive, symmetric, and transitive.
- Repeated equality checks remain consistent while participating state is unchanged.
- If `x.Equals(y)` is true, `x.GetHashCode()` must equal `y.GetHashCode()`.
- Unequal objects may have the same hash code; collisions are allowed.
- Equality members and `==`/`!=`, when overloaded, should agree.

#### Example

```csharp
public sealed class ProductId : IEquatable
{
    public ProductId(Guid value) => Value = value;

    public Guid Value { get; }

    public bool Equals(ProductId? other) =>
        other is not null && Value == other.Value;

    public override bool Equals(object? obj) =>
        obj is ProductId other && Equals(other);

    public override int GetHashCode() => Value.GetHashCode();
}
```

##### How this code relates to the answer

Both equality and hashing are based on exactly the same immutable `Value`. Therefore, equal identifiers always produce the same hash code.

#### 🟣 What happens if you break it?

`Dictionary` and `HashSet` choose buckets from hash codes and then compare equality inside a bucket. If equal values produce different hashes, lookup, removal, deduplication, and containment can fail. If equality is asymmetric or changes unexpectedly, behavior becomes inconsistent and data can appear lost.

#### 🟣 How would you test it?

Use unit and property-based tests:

```csharp
Assert.True(x.Equals(x));
Assert.Equal(x.Equals(y), y.Equals(x));

if (x.Equals(y))
{
    Assert.Equal(x.GetHashCode(), y.GetHashCode());
}

var set = new HashSet { x };
Assert.Equal(x.Equals(y), set.Contains(y));
```

Also test null, default values, derived types, operator consistency, repeated calls, serialization round trips, and collection behavior.

---

### 🔵 11.3 Why are mutable dictionary keys dangerous?

#### Interview-ready answer

A dictionary stores a key in a bucket chosen from its hash code. If fields participating in equality/hash code change after insertion, the key may belong in a different bucket, but the dictionary does not relocate it automatically. Lookup or removal using the mutated key can fail even though enumeration still shows it.

#### Example

```csharp
public sealed class MutableKey
{
    public string Code { get; set; } = string.Empty;

    public override bool Equals(object? obj) =>
        obj is MutableKey other && Code == other.Code;

    public override int GetHashCode() => Code.GetHashCode();
}

var key = new MutableKey { Code = "A" };
var map = new Dictionary<MutableKey, string> { [key] = "value" };

key.Code = "B";

Console.WriteLine(map.ContainsKey(key)); // May be false.
```

##### How this code relates to the answer

The entry was bucketed using the hash of `"A"`. After mutation, lookup computes the hash of `"B"` and searches another bucket. The physical entry was never reindexed.

#### 🟣 How would you detect this in production?

- Log dictionary count, failed key, current hash, immutable identifier, and insertion-time diagnostics where safe.
- Compare enumeration/reference identity with `ContainsKey` during targeted diagnostics.
- Add health assertions in non-production or sampled diagnostic paths.
- Capture dumps and inspect key state plus bucket metadata with debugging tools.
- Search for mutable equality members through analyzers/code review.
- Reproduce with the same mutation timeline; do not “fix” by retrying scans in normal operation.

#### 🟣 How would you prevent it structurally?

- Use immutable key types, such as readonly structs, records with immutable components, strings, GUIDs, or dedicated IDs.
- Base equality only on immutable identity.
- Do not expose setters for equality components.
- Copy mutable input into immutable canonical form.
- Remove and re-add an entry before intentionally changing key identity, though redesign is safer.
- Use a comparer based on stable immutable data.

---

### 🔵 11.4 Why doesn't `List<T>` override `Equals` for structural comparison?

#### Interview-ready answer

`List<T>` is a mutable collection with object identity, so it inherits reference equality. Structural equality would be ambiguous and potentially expensive: should order matter, which element comparer should apply, how should mutation affect hash codes, and should two different collection types compare equal?

.NET makes sequence comparison explicit through `SequenceEqual` and lets callers choose comparers.

#### Example

```csharp
var first = new List<int> { 1, 2, 3 };
var second = new List<int> { 1, 2, 3 };

Console.WriteLine(first.Equals(second));          // False
Console.WriteLine(first.SequenceEqual(second));   // True
```

##### How this code relates to the answer

The lists are distinct mutable objects, so `Equals` tests identity. `SequenceEqual` explicitly requests ordered element-by-element comparison.

This prevents accidentally turning a mutable list into a dangerous structural dictionary key.

---

### 🔵 11.5 What is `IEquatable<T>` and why does it exist?

#### Interview-ready answer

`IEquatable<T>` defines strongly typed equality through `bool Equals(T? other)`. It avoids forcing generic code to compare through `object`, reduces casts, and can avoid boxing for value types in generic collections.

`EqualityComparer<T>.Default`, `Dictionary<TKey,TValue>`, and `HashSet<T>` can use it.

#### Example

```csharp
public readonly struct OrderId : IEquatable<OrderId>
{
    public OrderId(Guid value) => Value = value;

    public Guid Value { get; }

    public bool Equals(OrderId other) => Value == other.Value;
    public override bool Equals(object? obj) => obj is OrderId other && Equals(other);
    public override int GetHashCode() => Value.GetHashCode();
}
```

##### How this code relates to the answer

Generic equality can call `Equals(OrderId)` directly without boxing the struct as `object`. The object override remains consistent for non-generic APIs.

---

### 🔵 11.6 Difference between `IComparable<T>` and `IComparer<T>`

#### Interview-ready answer

`IComparable<T>` defines a type's natural/default ordering on the type itself. `IComparer<T>` is a separate strategy object that defines an external or alternative ordering.

Use `IComparable<T>` only when one ordering is obvious and stable. Use comparers for context-specific orderings such as name, date, priority, or culture.

#### Example

```csharp
public sealed class Order : IComparable<Order>
{
    public required DateTimeOffset CreatedAt { get; init; }
    public required decimal Total { get; init; }

    public int CompareTo(Order? other) =>
        other is null ? 1 : CreatedAt.CompareTo(other.CreatedAt);
}

public sealed class OrderTotalComparer : IComparer<Order>
{
    public int Compare(Order? x, Order? y)
    {
        if (ReferenceEquals(x, y)) return 0;
        if (x is null) return -1;
        if (y is null) return 1;
        return x.Total.CompareTo(y.Total);
    }
}
```

##### How this code relates to the answer

`Order` considers creation time its natural ordering. `OrderTotalComparer` supplies a different ordering without changing the entity.

Comparison should be consistent with equality when data structures require it, especially sorted sets/maps where a comparison result of zero can mean keys are equivalent.

#### Important nuance

Handle null explicitly rather than treating it as an order with total zero. If distinct orders with the same total must coexist in a `SortedSet<Order>`, add a stable unique tie-breaker such as `Id`; comparison returning zero defines duplicate equivalence there.

---

### 🔵 11.7 How do you define equality across an inheritance hierarchy?

#### Interview-ready answer

Equality across inheritance is difficult because symmetry and transitivity can break when derived types add equality-relevant state.

My default is to avoid value equality across an open class hierarchy. Use sealed value objects, records with their synthesized runtime-type-aware equality, or identity equality for entities. If custom hierarchy equality is unavoidable, define whether different runtime types can ever be equal and enforce that rule symmetrically.

#### Problem example

```csharp
public class Point
{
    public int X { get; init; }
    public int Y { get; init; }

    public override bool Equals(object? obj) =>
        obj is Point other && X == other.X && Y == other.Y;
}

public class ColoredPoint : Point
{
    public string Color { get; init; } = string.Empty;
}
```

##### How this code relates to the answer

A base `Point` may consider a `ColoredPoint` equal based on coordinates, while `ColoredPoint` may want color included. That can make `base.Equals(derived)` and `derived.Equals(base)` disagree.

#### Safer sealed value object

```csharp
public sealed record Point(int X, int Y);
```

If polymorphism is required, document identity semantics or use records' runtime equality contract carefully rather than hand-rolling cross-type equality.

---

### 🔵 11.8 Stable `GetHashCode` for a type with a collection member

#### Interview-ready answer

First define the equality semantics: ordered sequence or unordered set/multiset. Hashing must use the same semantics and must remain unchanged while the object is used as a key.

For an ordered immutable collection, combine element hashes in order. For an unordered set, use an order-independent combination. Never persist ordinary `GetHashCode` values as durable identifiers.

#### Ordered example

```csharp
public sealed class Route : IEquatable<Route>
{
    public Route(IEnumerable<string> stops)
    {
        Stops = stops.ToImmutableArray();
    }

    public ImmutableArray<string> Stops { get; }

    public bool Equals(Route? other) =>
        other is not null && Stops.SequenceEqual(other.Stops);

    public override bool Equals(object? obj) =>
        obj is Route other && Equals(other);

    public override int GetHashCode()
    {
        var hash = new HashCode();

        foreach (string stop in Stops)
        {
            hash.Add(stop, StringComparer.Ordinal);
        }

        return hash.ToHashCode();
    }
}
```

##### How this code relates to the answer

Equality compares stops in order, and hashing adds them in the same order with the same string comparer. Constructor copying prevents external mutation of the source array/list from changing the route.

#### 🟣 What if the collection is unordered?

For set equality, sort/canonicalize immutable elements before hashing, or use a carefully designed commutative combination plus count. Sorting is simple and reliable when an ordering exists, though it costs `O(n log n)` unless canonical form is stored.

```csharp
private static int GetSetHash(IEnumerable<string> values)
{
    var hash = new HashCode();

    foreach (string value in values.OrderBy(x => x, StringComparer.Ordinal))
    {
        hash.Add(value, StringComparer.Ordinal);
    }

    return hash.ToHashCode();
}
```

For multisets, duplicates and their counts must participate. For security/durable fingerprints, use a specified cryptographic hash over canonical serialization, not `GetHashCode`.

---

### 🔵 11.9 What's wrong with `==` on `double`? What would you use instead?

#### Interview-ready answer

Binary floating-point cannot exactly represent many decimal fractions, so mathematically equivalent calculations can produce slightly different bit patterns. Exact `==` can therefore fail unexpectedly. `NaN` is also unequal to every value, including itself, under `==`, while signed zero and infinities have special behavior.

Use exact equality only when exact representation is intended. For measured/calculated quantities, compare using an absolute and/or relative tolerance appropriate to the domain.

#### Example

```csharp
double value = 0.1 + 0.2;
Console.WriteLine(value == 0.3); // Often false

static bool NearlyEqual(double left, double right, double tolerance)
{
    return Math.Abs(left - right) <= tolerance;
}

Console.WriteLine(NearlyEqual(value, 0.3, 1e-12)); // True
```

##### How this code relates to the answer

The sum and literal can have neighboring binary representations. The tolerance comparison asks the domain-relevant question: are they sufficiently close?

For values across wide magnitudes, combine absolute and relative tolerance. For money, usually use `decimal` with explicit rounding rules rather than approximate `double` comparison.

---

### 🔵 11.10 How does `string.GetHashCode` randomization work? What does it mean for persisted hashes?

#### Interview-ready answer

Modern .NET string hashing uses per-process randomized state so attackers cannot reliably precompute large collision sets across processes. As a result, the same string's `GetHashCode()` is not guaranteed to remain the same across processes, runtime versions, architectures, or application runs.

Never persist it, transmit it as an identifier, use it for sharding that must survive restarts, or treat it as a stable checksum.

#### Example

```csharp
int hash = "customer-100".GetHashCode();

// Do not store `hash` as a durable database identifier or protocol value.
```

##### How this code relates to the answer

The value is suitable only for in-process hash-based collections during that execution. A later process can compute another value for the same string.

For stable needs, define a canonical encoding and use a documented stable algorithm, such as SHA-256 for fingerprints or a deliberately selected non-cryptographic algorithm for stable partitioning. Include versioning if the algorithm may evolve.

### Quick Revision

#### 30-second answer

Separate identity from value equality. Equal values must hash equally, and equality/hash state must remain stable while used as a key. IEquatable supplies typed equality; comparers supply external ordering. Collection equality must deliberately choose sequence, set, or multiset semantics. Ordinary hash codes are not durable identifiers. Floating-point tolerance must match the domain.

---

## 12. Records and Immutability

### 🔵 12.1 What is a record? How does it differ from a class?

#### Interview-ready answer

A record is a class or struct declaration optimized for data-centric models. A record class is still a reference type, but it synthesizes value-oriented equality, useful printing, cloning support for `with`, and positional members/deconstruction when positional syntax is used.

A normal class defaults to reference equality and does not synthesize those data-model members. Records can be mutable, so `record` does not automatically mean deeply immutable.

#### Example

```csharp
public sealed record CustomerSnapshot(
    Guid Id,
    string Name,
    decimal Balance);

var first = new CustomerSnapshot(Guid.Empty, "A", 100m);
var second = new CustomerSnapshot(Guid.Empty, "A", 100m);

Console.WriteLine(first == second); // True
```

##### How this code relates to the answer

The two variables refer to different objects, but synthesized record equality compares their value components and runtime equality contract, so they are equal.

A comparable ordinary class would use identity equality unless explicitly overridden.

---

### 🔵 12.2 What is a `with` expression?

#### Interview-ready answer

A `with` expression creates a shallow copy and applies specified member changes to the copy. It is commonly used with records and also supports suitable structs/anonymous types.

“Shallow” means reference-type members are copied as references; nested mutable objects are still shared unless explicitly copied.

#### Example

```csharp
public sealed record Address(string City, string Country);
public sealed record Customer(string Name, Address Address);

var original = new Customer("Shubham", new Address("Pune", "IN"));
var moved = original with
{
    Address = original.Address with { City = "Mumbai" }
};
```

##### How this code relates to the answer

The outer `with` copies `Customer`. The nested `with` deliberately copies `Address`; without it, both customers would reference the same address object.

---

### 🔵 12.3 What is a record struct? How does its equality differ from a record class?

#### Interview-ready answer

A record struct is a value type with synthesized record-style equality and data-model members. Assignment copies the complete value. A record class is a reference type with synthesized value equality but reference assignment semantics.

Record class equality also includes an equality contract that protects equality across inheritance. Record structs cannot participate in class inheritance and compare their components as values of the same struct type.

#### Example

```csharp
public readonly record struct Coordinate(double X, double Y);
public sealed record CustomerName(string First, string Last);

Coordinate a = new(10, 20);
Coordinate b = a;

CustomerName first = new("A", "B");
CustomerName second = first;
```

##### How this code relates to the answer

`b` contains a complete copy of two doubles. `second` contains another reference to the same record-class object. Despite that assignment difference, independently created record-class instances with equal components compare equal.

Use a readonly record struct for small immutable values; use a record class when reference representation or larger/shared data is preferable.

---

### 🔵 12.4 A record has an `IReadOnlyList<T>` member. What's wrong with its equality?

#### Interview-ready answer

Synthesized record equality uses the equality comparer for each member. For an `IReadOnlyList<T>` whose runtime object is usually `List<T>` or an array, equality is normally reference equality, not sequence equality.

Therefore, two records containing separate lists with identical elements can compare unequal. Also, `IReadOnlyList<T>` prevents mutation through that interface but does not guarantee the underlying collection is immutable.

#### Problem example

```csharp
public sealed record OrderBatch(IReadOnlyList<int> OrderIds);

var first = new OrderBatch(new List<int> { 1, 2, 3 });
var second = new OrderBatch(new List<int> { 1, 2, 3 });

Console.WriteLine(first == second); // False
```

##### How this code relates to the answer

The record compares the `OrderIds` property using the list object's equality. The two lists are different objects, so their matching elements do not make the records equal.

#### 🟣 How would you fix it?

Options:

1. Use an immutable/canonical collection wrapper with deliberate structural equality.
2. Implement custom `Equals` and `GetHashCode` using `SequenceEqual` and matching ordered hashing.
3. Create a dedicated value object such as `OrderIdSequence` that owns immutable storage and equality.

```csharp
public sealed class OrderIdSequence : IEquatable<OrderIdSequence>
{
    private readonly int[] _values;

    public OrderIdSequence(IEnumerable<int> values)
    {
        _values = values.ToArray();
    }

    public bool Equals(OrderIdSequence? other) =>
        other is not null && _values.SequenceEqual(other._values);

    public override bool Equals(object? obj) =>
        obj is OrderIdSequence other && Equals(other);

    public override int GetHashCode()
    {
        var hash = new HashCode();
        foreach (int value in _values) hash.Add(value);
        return hash.ToHashCode();
    }
}

public sealed record OrderBatch(OrderIdSequence OrderIds);
```

##### How this code relates to the answer

The wrapper snapshots input and defines ordered structural equality. The record can safely delegate member equality to that value object.

#### 🟣 What if the collection must be mutable?

Do not include mutable collection contents in stable value equality or hash codes while mutation is allowed. Options:

- Make the containing type identity-equal instead of value-equal.
- Exclude the collection from equality and document the identity basis.
- Freeze/snapshot the collection before using the object as a value or key.
- Separate a mutable builder/entity from an immutable snapshot/value record.

```csharp
public sealed class OrderBatchBuilder
{
    private readonly List<int> _ids = new();
    public void Add(int id) => _ids.Add(id);
    public OrderBatch Build() => new(new OrderIdSequence(_ids));
}
```

The mutable phase and value-equal immutable phase are explicit.

---

### 🔵 12.5 How does record equality behave with inheritance?

#### Interview-ready answer

Record-class equality is runtime-type aware through a synthesized equality contract. A base record and a derived record are not equal merely because their base components match. This protects symmetry when derived records add state.

Two derived records compare all relevant base and derived components according to the synthesized/custom equality chain.

#### Example

```csharp
public record Person(string Name);
public record Employee(string Name, int EmployeeNumber) : Person(Name);

Person person = new("A");
Person employee = new Employee("A", 100);

Console.WriteLine(person == employee); // False
```

##### How this code relates to the answer

The runtime record types differ. Treating them as equal based only on `Name` would ignore `EmployeeNumber` and risk asymmetric equality. The record equality contract prevents that.

Avoid unusual custom equality across open record hierarchies unless all symmetry, transitivity, hashing, and runtime-type rules are carefully preserved.

---

### 🔵 12.6 What are `init`-only and `required` members?

#### Interview-ready answer

`init` controls **when assignment is allowed**: during initialization, not normal later mutation. `required` controls **whether the creation expression must assign the member**.

They solve different problems and are often combined.

#### Example

```csharp
public sealed record EmployeeProfile
{
    public required string EmployeeId { get; init; }
    public required string Name { get; init; }
    public string Department { get; init; } = "Unassigned";
}
```

##### How this code relates to the answer

Callers must provide `EmployeeId` and `Name`. All three properties become non-assignable after object initialization. `required` does not replace validation or deep immutability.

---

### 🔵 12.7 How do you make a type deeply immutable when it holds a collection?

#### Interview-ready answer

Deep immutability requires that callers cannot mutate the collection or any mutable elements reachable through it.

- Copy mutable inputs.
- Store an immutable collection or private snapshot.
- Expose immutable/read-only views without leaking the mutable owner.
- Ensure element types are themselves immutable, or clone them.
- Do not return internal arrays or lists.
- Use replacement operations that return new instances.

#### Example

```csharp
public sealed class Route
{
    public Route(IEnumerable<Waypoint> waypoints)
    {
        Waypoints = waypoints
            .Select(point => new Waypoint(point.Latitude, point.Longitude))
            .ToImmutableArray();
    }

    public ImmutableArray<Waypoint> Waypoints { get; }
}

public readonly record struct Waypoint(double Latitude, double Longitude);
```

##### How this code relates to the answer

The constructor creates owned immutable storage, and each element is an immutable value. Later changes to the caller's source collection cannot affect `Route`.

An `IReadOnlyList<T>` view over a private mutable list is not deeply immutable if the owner continues mutating it.

---

### 🔵 12.8 What is `ImmutableArray<T>` and how does it differ from `T[]`?

#### Interview-ready answer

`ImmutableArray<T>` is a readonly struct wrapper around array-backed immutable storage. Its public API does not permit in-place element updates. Operations such as `Add` or `Remove` return another immutable value.

A `T[]` is a mutable reference type: elements can be replaced, and any holder of the array reference can mutate shared storage.

#### Example

```csharp
ImmutableArray<int> original = ImmutableArray.Create(1, 2, 3);
ImmutableArray<int> updated = original.Add(4);

Console.WriteLine(string.Join(",", original)); // 1,2,3
Console.WriteLine(string.Join(",", updated));  // 1,2,3,4
```

##### How this code relates to the answer

`Add` does not mutate `original`; it returns a new immutable array value. For building many elements, use `ImmutableArray<T>.Builder` to avoid repeatedly copying on every addition, then convert to immutable form.

#### Important nuances

- Immutability is shallow if `T` itself is mutable.
- `default(ImmutableArray<T>)` is distinct from an initialized empty value; use `IsDefault`/`IsDefaultOrEmpty` as appropriate.
- Updates to an array-like immutable structure can require copying, so it fits read-heavy, publish-once/snapshot workloads better than frequent random mutation.
- `T[]` can be faster and simpler inside a private ownership boundary if it is never leaked.

---

### 🔵 12.9 What does a `with` expression cost for a large record?

#### Interview-ready answer

For a record class, `with` performs a shallow clone of the object and then applies assignments. The new object allocation and copying cost is roughly proportional to the instance field payload, while referenced subobjects are not deeply copied.

For a record struct, the complete value is copied, and large structs can incur significant copy traffic without a heap allocation. Modified nested records require additional nested clones.

#### Example

```csharp
public sealed record LargeSnapshot(
    Guid Id,
    string Name,
    ImmutableArray<int> Values,
    decimal A,
    decimal B,
    decimal C);

LargeSnapshot changed = original with { Name = "Updated" };
```

##### How this code relates to the answer

A new `LargeSnapshot` object is allocated. Scalar fields and references are copied. The `ImmutableArray<int>` value/reference to immutable backing storage is reused rather than copying every element, which is safe because the collection is immutable.

If the record contained a mutable `List<int>`, both records would share that same list after the shallow copy.

#### Performance rule

`with` is excellent for configuration, messages, and snapshots. For very large records updated in tight loops, benchmark alternatives such as smaller aggregates, builders, direct immutable collections, or a mutable private construction phase followed by freezing.

---

### 🔵 12.10 When would you deliberately make a type not value-equal?

#### Interview-ready answer

I deliberately use identity equality when the type represents an entity, resource, live session, mutable aggregate, service, UI control, stream, connection, cache entry, or another object whose identity matters independently of its current data.

Two bank accounts with identical balances are not the same account. Two database contexts with matching settings are not interchangeable live units of work. Value equality would collapse distinct identities and can become unstable as state changes.

#### Example

```csharp
public sealed class BankAccount
{
    public BankAccount(Guid id)
    {
        Id = id;
    }

    public Guid Id { get; }
    public decimal Balance { get; private set; }
}
```

##### How this code relates to the answer

The object is a mutable entity. Default reference equality distinguishes two live account objects even if all visible values currently match.

If domain identity by `Id` should define equality, implement that explicitly and keep `Id` immutable. Do not include mutable `Balance` in hashing/equality.

#### Deliberate non-value-equality signals

- The object owns a resource or lifecycle.
- Mutation is central.
- Two instances can have equal snapshots but independent futures.
- Aliasing and shared observation are meaningful.
- Equality by all properties would change over time.
- The object is a service/behavior provider rather than a data value.

### Quick Revision

#### 30-second answer

Records synthesize value-oriented behavior, not deep immutability. With expressions make shallow copies. Collection members retain their own equality semantics, so separate equal-content lists can make records unequal. Use owned immutable storage and deliberate structural equality. Entities and resources often need identity equality rather than equality over mutable data.

---

## 13. Generics

### 🔵 13.1 Why are generics better than `object`?

#### Interview-ready answer

Generics preserve the actual type at compile time and runtime. They provide type safety, remove repetitive casts, avoid many `InvalidCastException` failures, improve API clarity, and normally avoid boxing value types.

An `object`-based API loses type information. Value types usually box when stored as `object`, and every read requires a cast.

#### Code example

```csharp
var generic = new List<int>();
generic.Add(10);
int value = generic[0];

var objects = new ArrayList();
objects.Add(10);             // Boxes the int.
int other = (int)objects[0]; // Runtime cast and unboxing.
```

##### How this code relates to the answer

`List<int>` stores integers directly and rejects other types at compile time. `ArrayList` stores `object`, so adding an integer boxes it and retrieving it requires an exact unboxing cast.

Generics also let the JIT specialize code for value-type arguments, while reference-type instantiations can often share native code.

#### Key takeaway

> Generics keep type information, move errors to compile time, and avoid object-based boxing/casting overhead.

---

### 🔵 13.2 What are generic constraints? List the common ones

#### Interview-ready answer

Constraints describe what type arguments are allowed and what capabilities generic code may use. Without constraints, the compiler can assume very little beyond operations available on `object`.

Common constraints are:

- `where T : class`: non-nullable reference type in nullable-aware code.
- `where T : class?`: nullable or non-nullable reference type.
- `where T : struct`: non-nullable value type.
- `where T : notnull`: non-nullable reference type or non-nullable value type.
- `where T : unmanaged`: non-nullable unmanaged value type.
- `where T : new()`: non-abstract type with public parameterless constructor.
- `where T : BaseType`: derives from a base class.
- `where T : IInterface`: implements an interface.
- `where T : U`: convertible to another type parameter.
- `where T : Enum`, `Delegate`, or `MulticastDelegate`: specialized base constraints.
- `where T : allows ref struct`: anti-constraint allowing ref-struct arguments while requiring ref-safety.

#### Code example

```csharp
static T CreateAndValidate<T>()
    where T : class, IValidatable, new()
{
    T value = new();
    value.Validate();
    return value;
}
```

##### How this code relates to the answer

`class` guarantees a non-nullable reference type, `IValidatable` makes `Validate` callable, and `new()` permits `new T()`. An incompatible argument fails at compile time.

#### Constraint ordering

A base/class/struct/unmanaged constraint comes first, interfaces follow, and `new()` is last. `struct` and `unmanaged` already imply public parameterless construction semantics and cannot be combined with `new()`.

---

### 🔵 13.3 What are covariance and contravariance?

#### Interview-ready answer

Variance allows compatible reference-type substitutions for generic interfaces and delegates.

- **Covariance**, declared with `out`, lets `IProducer<Derived>` be used as `IProducer<Base>`. The type parameter is produced, not consumed as input.
- **Contravariance**, declared with `in`, lets `IConsumer<Base>` be used as `IConsumer<Derived>`. The consumer capable of handling any base value can handle a derived value.
- Invariant generic types allow neither substitution.

Variance applies to reference types. It does not make `IEnumerable<int>` convertible to `IEnumerable<object>` because `int` is a value type.

#### Covariance example

```csharp
IEnumerable<string> names = new List<string> { "A", "B" };
IEnumerable<object> objects = names;
```

##### How this code relates to the answer

`IEnumerable<out T>` only produces `T`. Reading a `string` as `object` is safe, so the conversion is allowed.

#### Contravariance example

```csharp
Action<object> printObject = value => Console.WriteLine(value);
Action<string> printString = printObject;

printString("hello");
```

##### How this code relates to the answer

`Action<in T>` consumes values. A callback capable of accepting any `object` can safely be used where a callback accepting `string` is required.

#### 🟣 Why can't `IList<T>` be covariant?

`IList<T>` both reads and writes `T`. If covariance were allowed, type safety would break:

```csharp
var dogs = new List<Dog>();

// Hypothetical, but illegal:
// IList<Animal> animals = dogs;
// animals.Add(new Cat());
```

The underlying list accepts only dogs, but the covariant view would permit adding a cat. Therefore `IList<T>` is invariant.

#### BCL examples

- Covariant: `IEnumerable<out T>`, `IReadOnlyList<out T>`, `Func<out TResult>`.
- Contravariant: `IComparer<in T>`, `IEqualityComparer<in T>`, `Action<in T>`.

---

### 🔵 13.4 Difference between `where T : class` and `where T : class?`

#### Interview-ready answer

In a nullable-aware context, `where T : class` requires a non-nullable reference type argument. `where T : class?` permits either nullable or non-nullable reference type arguments.

Both exclude value types. The difference is the nullability contract the compiler applies to `T`.

#### Code example

```csharp
static void RequireNonNullReference<T>(T value)
    where T : class
{
    Console.WriteLine(value.ToString());
}

static void AllowNullableReference<T>(T value)
    where T : class?
{
    Console.WriteLine(value?.ToString() ?? "null");
}
```

##### How this code relates to the answer

The first constraint tells flow analysis that `T` should be non-nullable at valid call sites. The second explicitly supports `string?` and therefore treats the value as potentially null.

Nullable annotations are compile-time metadata/analysis; they do not create different CLR runtime types for `string` and `string?`.

---

### 🔵 13.5 What is generic math? What are static abstract interface members?

#### Interview-ready answer

Generic math uses interfaces such as `INumber<TSelf>` to express numeric capabilities, allowing one strongly typed algorithm to use operators and static functions across numeric types.

Static abstract interface members let an interface require implementers to provide type-level operations such as operators, identities, parsing, or factories. Generic code invokes them through a constrained type parameter.

#### Code example

```csharp
using System.Numerics;

static T Average<T>(T left, T right)
    where T : INumber<T>
{
    return (left + right) / T.CreateChecked(2);
}

Console.WriteLine(Average(10, 20));       // 15
Console.WriteLine(Average(10.0, 20.0));   // 15
```

##### How this code relates to the answer

`INumber<T>` guarantees that `T` supports addition, division, and checked creation from another numeric value. The compiler accepts the operators without `dynamic`, reflection, or per-type overloads.

#### Trade-offs

Generic math improves reuse and type safety but can increase generic specialization/code size for many struct numeric types. Choose the narrowest capability interface when a full `INumber<T>` contract is unnecessary.

---

### 🔵 13.6 Runtime cost of many struct generic instantiations

#### Interview-ready answer

The runtime generally creates specialized native code for each distinct value-type generic instantiation because structs have different sizes and layouts. This avoids boxing and enables strong optimization, but many instantiations can increase JIT work, native-code size, startup cost, and instruction-cache pressure.

Reference-type instantiations can generally share native code because references have a common representation.

#### Code example

```csharp
Process<int>();
Process<long>();
Process<decimal>();
Process<Guid>();
Process<MyLargeStruct>();

static void Process<T>()
{
    // Generic algorithm.
}
```

##### How this code relates to the answer

Each distinct struct argument can require a specialized native body. This is beneficial for unboxed exact-layout operations, but a library generating combinations across many struct arguments can produce code bloat.

Measure ReadyToRun/AOT size, JIT time, and hot-code footprint when designing highly generic numeric or serialization libraries.

---

### 🔵 13.7 What is `unmanaged`? When would you use it?

#### Interview-ready answer

The `unmanaged` constraint requires a non-nullable value type whose complete field graph contains no managed references. It implies `struct`.

Use it for low-level memory algorithms, native interop, binary serialization, stack allocation, pointer operations, and APIs that require reference-free layouts.

#### Code example

```csharp
static unsafe byte[] ToBytes<T>(T value)
    where T : unmanaged
{
    byte[] bytes = new byte[sizeof(T)];

    fixed (byte* destination = bytes)
    {
        *(T*)destination = value;
    }

    return bytes;
}
```

##### How this code relates to the answer

`sizeof(T)` and pointer reinterpretation are safe from GC-reference concerns only because `T` cannot contain object references. This does not automatically guarantee a portable wire format: padding, endianness, and platform-specific representation still matter.

Prefer `MemoryMarshal`, `BinaryPrimitives`, or explicit serializers when portability is required.

---

### 🔵 13.8 What is `new()` and when is it needed?

#### Interview-ready answer

The `new()` constraint requires a non-abstract type with a public parameterless constructor. It is needed when generic code directly executes `new T()`.

It must be the last constraint. It is not needed when creation is supplied through a factory delegate, static abstract factory, dependency injection, or another service.

#### Code example

```csharp
public sealed class Factory<T>
    where T : new()
{
    public T Create() => new T();
}
```

##### How this code relates to the answer

Without `new()`, the compiler cannot prove that every possible `T` can be constructed with no arguments.

#### Design trade-off

`new()` forces construction to a public parameterless constructor and cannot pass dependencies. A factory is often more flexible:

```csharp
static T Create<T>(Func<T> factory) => factory();
```

This supports validated constructors, DI, pooling, and asynchronous or contextual creation patterns.

### Quick Revision

#### 30-second answer

Generics preserve types and avoid many object-based casts and boxes. Constraints expose capabilities. Variance is safe reference-type substitution for producers or consumers, not mutable invariant collections. Value-type instantiations often specialize native code. Unmanaged excludes managed references but does not guarantee a portable wire layout. Static abstract interfaces enable generic type-level operations.

---

## 14. Delegates, Lambdas, Closures, and Events

### 🔵 14.1 What is a delegate? What is a lambda?

#### Interview-ready answer

A delegate is a type-safe object representing one or more compatible method invocations. It stores a method target and, for instance methods, a target object.

A lambda is anonymous function syntax. Depending on context, the compiler converts it to a delegate or an expression tree.

#### Code example

```csharp
delegate int Transform(int value);

Transform named = Square;
Transform lambda = value => value * 2;

static int Square(int value) => value * value;
```

##### How this code relates to the answer

Both `Square` and the lambda match `Transform`'s parameter and return types. The delegate variables can be invoked like methods. The lambda is syntax, while `Transform` is the runtime delegate type holding callable behavior.

---

### 🔵 14.2 Difference between `Action`, `Func`, and `Predicate`

#### Interview-ready answer

- `Action` represents a method that returns `void`.
- `Func` represents a method that returns a value; the final generic argument is the result type.
- `Predicate<T>` represents a method taking `T` and returning `bool`.

`Predicate<T>` is semantically equivalent in shape to `Func<T, bool>` but is a distinct delegate type used by APIs such as `List<T>.Find`.

#### Code example

```csharp
Action<string> log = message => Console.WriteLine(message);
Func<int, int, int> add = (left, right) => left + right;
Predicate<int> isPositive = value => value > 0;
```

##### How this code relates to the answer

`log` performs an action, `add` transforms two inputs into a result, and `isPositive` answers a Boolean condition.

---

### 🔵 14.3 What is a closure? What does the compiler generate?

#### Interview-ready answer

A closure is a function combined with captured variables from its enclosing scope. The compiler typically lifts captured locals into fields of a generated display/closure object and creates a delegate targeting a generated method that accesses those fields.

The closure extends the captured variable's lifetime beyond its original method scope.

#### Code example

```csharp
static Func<int> CreateCounter()
{
    int count = 0;
    return () => ++count;
}

Func<int> counter = CreateCounter();
Console.WriteLine(counter()); // 1
Console.WriteLine(counter()); // 2
```

##### How this code relates to the answer

`count` must survive after `CreateCounter` returns. It becomes closure state, and both calls mutate the same captured variable.

Conceptually:

```csharp
private sealed class DisplayClass
{
    public int Count;
    public int Invoke() => ++Count;
}
```

Exact generated names and optimization are compiler details.

#### 🟣 When does it not allocate?

- A static lambda cannot capture and can often use a cached delegate.
- A non-capturing lambda or method group may be cached by the compiler/runtime.
- A directly invoked local function may avoid delegate creation.
- The JIT may eliminate some allocations when the closure provably does not escape, but do not make API guarantees based on that optimization.

```csharp
Func<int, int> square = static value => value * value;
```

The `static` keyword makes accidental capture a compile-time error.

#### 🟣 What happens if it captures `this`?

The delegate holds a reference to the containing object. Any long-lived owner of the delegate also keeps `this` and everything reachable from it alive.

```csharp
publisher.Changed += (_, _) => Refresh();
```

The lambda captures `this`, so the publisher's event can retain the entire subscriber.

#### 🟣 How would you find a closure-related leak?

1. Capture managed heap dumps before and after creating/releasing subscribers.
2. Use a memory profiler to inspect GC roots and retention paths.
3. Look for generated display classes, delegates, event backing fields, timers, and singleton roots.
4. Inspect delegate invocation lists and target objects.
5. Search for lambdas capturing `this`, large locals, scopes, cancellation registrations, and long-lived tasks.
6. Add lifecycle tests using `WeakReference` and forced GC only as diagnostic tests, not production logic.

---

### 🔵 14.4 What does the `for` closure code print, and why is `foreach` different?

#### Interview-ready answer

the code prints:

```text
3
3
3
```

All lambdas capture the same `for` loop variable `i`. The loop completes with `i == 3`, then every action reads that same captured variable.

#### Original behavior

```csharp
var actions = new List<Action>();

for (int i = 0; i < 3; i++)
{
    actions.Add(() => Console.WriteLine(i));
}

foreach (Action action in actions)
{
    action();
}
```

##### How this code relates to the answer

The closure captures the variable, not a snapshot per iteration. One lifted `i` is incremented by the loop, and all delegates observe its final value.

#### Correct `for` version

```csharp
for (int i = 0; i < 3; i++)
{
    int copy = i;
    actions.Add(() => Console.WriteLine(copy));
}
```

This prints `0`, `1`, `2` because each iteration creates a distinct captured `copy`.

#### Why modern `foreach` differs

Modern C# defines the `foreach` iteration variable as a separate variable per iteration for closure purposes:

```csharp
foreach (int value in new[] { 0, 1, 2 })
{
    actions.Add(() => Console.WriteLine(value));
}
```

Each lambda captures that iteration's variable, so it prints `0`, `1`, `2`.

---

### 🔵 14.5 Difference between `event` and a public delegate field

#### Interview-ready answer

An `event` restricts outside code to subscription and unsubscription. Only the declaring type can normally invoke the event or replace its invocation list.

A public delegate field allows external code to invoke it, assign `null`, or replace all subscribers, breaking encapsulation.

#### Code example

```csharp
public sealed class OrderService
{
    public event EventHandler<OrderCreatedEventArgs>? OrderCreated;

    private void RaiseOrderCreated(Order order)
    {
        OrderCreated?.Invoke(this, new OrderCreatedEventArgs(order));
    }
}
```

##### How this code relates to the answer

Consumers can use `+=` and `-=`, but cannot call `OrderCreated(...)` or overwrite the event from outside `OrderService`. The publisher controls when notification occurs.

---

### 🔵 14.6 Singleton event publisher and transient subscribers

#### Interview-ready answer

A singleton publisher holds event delegates for its lifetime. Each delegate commonly references the transient subscriber, so the singleton becomes a GC root path that keeps transient services and their dependency graphs alive. This causes memory leaks and duplicate handling as new transient instances subscribe.

#### Problem example

```csharp
public sealed class TransientListener
{
    public TransientListener(SingletonPublisher publisher)
    {
        publisher.Changed += OnChanged;
    }

    private void OnChanged(object? sender, EventArgs args) { }
}
```

##### How this code relates to the answer

The publisher stores a delegate whose target is `TransientListener`. The listener cannot be collected while the singleton retains that delegate.

#### Fixes

- Unsubscribe deterministically, commonly using `IDisposable`.
- Return a subscription token that removes itself on disposal.
- Use a scoped event bus whose lifetime matches subscribers.
- Use weak-event patterns only when their semantics and complexity are justified.
- Prefer message channels/observables with explicit subscription disposal.
- Avoid resolving transient subscribers repeatedly when the design expects one long-lived handler.

```csharp
public sealed class TransientListener : IDisposable
{
    private readonly SingletonPublisher _publisher;

    public TransientListener(SingletonPublisher publisher)
    {
        _publisher = publisher;
        _publisher.Changed += OnChanged;
    }

    public void Dispose()
    {
        _publisher.Changed -= OnChanged;
    }

    private void OnChanged(object? sender, EventArgs args) { }
}
```

#### 🟣 Why can't you unsubscribe a lambda?

You can unsubscribe only with an equal delegate, normally the same stored delegate instance/target-method combination. Repeating lambda syntax generally creates another delegate and possibly another closure:

```csharp
publisher.Changed += (_, _) => Refresh();
publisher.Changed -= (_, _) => Refresh(); // Does not remove the first subscription.
```

Store it:

```csharp
private readonly EventHandler _handler;

_handler = (_, _) => Refresh();
publisher.Changed += _handler;
// Later:
publisher.Changed -= _handler;
```

#### 🟣 What if the subscriber is transient in DI?

DI disposes a transient only in certain ownership scopes, and disposal alone helps only if the transient implements disposal and unsubscribes. A singleton must not directly capture a scoped service. A transient dependency can be valid if it is safe to retain for singleton lifetime, thread-safe when shared, and correctly owned; capture effectively makes it long-lived. Align lifetimes, use a scoped dispatcher, or create scopes per operation without letting singleton events retain scoped objects.

---

### 🔵 14.7 A handler in a multicast delegate throws. What happens to the others?

#### Interview-ready answer

Synchronous multicast delegates invoke handlers in registration order. If one handler throws, normal invocation stops immediately and the exception propagates; later handlers are not called.

#### Isolation example

```csharp
foreach (EventHandler<OrderEventArgs> handler
         in OrderCreated?.GetInvocationList() ?? Array.Empty<Delegate>())
{
    try
    {
        handler(this, args);
    }
    catch (Exception exception)
    {
        _logger.LogError(exception, "OrderCreated handler failed");
    }
}
```

##### How this code relates to the answer

Each handler is invoked independently, so one failure does not prevent the remaining handlers. The publisher must define whether to continue, aggregate exceptions, retry, or fail the operation.

#### 🟣 What about async handlers?

Avoid `async void` except event signatures that require it. Exceptions after `await` cannot be observed by the publisher's returned task and are posted to the synchronization context or unhandled-exception path.

For application events, prefer a custom `Func<TEvent, CancellationToken, Task>` contract and await each handler or `Task.WhenAll`, with an explicit error policy.

```csharp
public delegate Task AsyncEventHandler<T>(
    T message,
    CancellationToken cancellationToken);
```

---

### 🔵 14.8 What is a method group? When is it converted to a delegate?

#### Interview-ready answer

A method group is one or more methods referenced by name without an invocation argument list, such as `Console.WriteLine` or `Handle`.

It is converted when a target delegate or expression-tree-compatible context supplies the required signature, such as assignment, argument passing, return, event subscription, or explicit delegate construction. Overload resolution then selects the compatible method.

#### Code example

```csharp
static int Square(int value) => value * value;

Func<int, int> transform = Square;
var results = numbers.Select(Square);
```

##### How this code relates to the answer

`Square` is not invoked at those sites. The target delegate types tell the compiler which signature is required, and the method group is converted into callable delegate form.

---

### 🔵 14.9 Delegate field vs interface vs generic struct callback in a hot path

#### Interview-ready answer

A delegate provides flexible behavior composition with concise call sites, but it is an object and invocation is indirect. Capturing lambdas can add closure allocations.

An interface provides semantic abstraction and multiple members, but interface dispatch is indirect; value-type implementations can box when converted to an interface reference.

A generic struct callback, constrained to an interface, can be specialized by the JIT, avoid boxing, and enable inlining, but increases generic code size and API complexity.

#### Generic struct callback example

```csharp
public interface ICallback<T>
{
    void Invoke(T value);
}

public readonly struct SumCallback : ICallback<int>
{
    private readonly StrongBox<int> _sum;

    public SumCallback(StrongBox<int> sum) => _sum = sum;

    public void Invoke(int value) => _sum.Value += value;
}

static void Process<TCallback>(ReadOnlySpan<int> values, TCallback callback)
    where TCallback : struct, ICallback<int>
{
    foreach (int value in values)
    {
        callback.Invoke(value);
    }
}
```

##### How this code relates to the answer

`TCallback` remains a concrete struct in generic code, so constrained dispatch can avoid an interface box and may inline `Invoke`. The cost is a more complex API and specialization for callback types.

#### Rule

Use delegates/interfaces by default for clarity. Consider generic struct callbacks only in measured hot loops where delegate allocation/dispatch is material and code-size trade-offs are acceptable.

### Quick Revision

#### 30-second answer

Delegates represent callable methods; lambdas are function syntax. Closures retain variables and can extend object lifetimes. A `for` closure captures the shared loop variable, while modern `foreach` captures per-iteration variables. Events protect publisher invocation. Long-lived publishers require owned subscriptions and deterministic unsubscription. Multicast exceptions stop ordinary synchronous invocation; async application events need awaitable contracts.

---

## 15. LINQ and Iterators

### 🔵 15.1 What is deferred execution?

#### Interview-ready answer

Deferred execution means a query describes work now but executes when enumerated. Many `Where`, `Select`, and iterator operations are deferred. Terminal operations such as `ToList`, `ToArray`, `Count`, and `First` trigger execution; operators such as `OrderBy` must buffer when enumeration starts.

#### Code example

```csharp
var numbers = new List<int> { 1, 2, 3 };
IEnumerable<int> query = numbers.Where(value => value > 1);

numbers.Add(4);

Console.WriteLine(string.Join(",", query)); // 2,3,4
```

##### How this code relates to the answer

The query was not materialized at declaration. Enumeration reads the current list, including `4`.

#### 🟣 What happens if you enumerate twice?

The pipeline normally runs twice and re-reads the source. For a database query this can issue two commands; for I/O or side-effecting iterators it can repeat work or produce different results.

```csharp
int count = query.Count();
foreach (int number in query) { }
```

This can enumerate twice. Materialize once when a stable snapshot is required:

```csharp
List<int> snapshot = query.ToList();
```

#### 🟣 How would you detect multiple enumeration?

- Enable analyzers such as CA1851 and provider-specific diagnostics.
- Inspect logs for repeated SQL/HTTP/file operations.
- Wrap test enumerables with counters or single-use guards.
- Profile call counts and database commands.
- Review methods accepting `IEnumerable<T>` and using multiple terminal operators.

#### 🟣 When is it fine?

Multiple enumeration is fine when the source is a small stable in-memory collection, replay is cheap and intentional, no side effects occur, and current rather than snapshot semantics are desired. Document the expectation when accepting arbitrary `IEnumerable<T>`.

---

### 🔵 15.2 Difference between `IEnumerable<T>` and `IQueryable<T>`

#### Interview-ready answer

`IEnumerable<T>` represents executable enumeration, usually in-process. LINQ receives delegates and runs .NET code over elements.

`IQueryable<T>` represents a provider-owned query. LINQ receives expression trees describing operations. On execution, the provider translates that tree, often to SQL, and runs it against an external data source.

#### Code example

```csharp
IEnumerable<Order> local = ordersInMemory;
IEnumerable<Order> filteredLocal = local.Where(order => order.Total > 100);

IQueryable<Order> remote = dbContext.Orders;
IQueryable<Order> filteredRemote = remote.Where(order => order.Total > 100);
```

##### How this code relates to the answer

The local predicate is compiled behavior executed by .NET. The remote predicate is represented as an expression tree the provider can translate into its query language.

#### 🟣 What if a client-side method is used in `IQueryable`?

If the provider cannot translate the method, behavior is provider/version-specific. Modern EF Core commonly throws a translation exception for unsupported expressions outside permitted top-level projection instead of silently loading all rows for client filtering.

```csharp
static bool IsPreferred(Order order) => order.Total > 100;

// May fail translation:
var query = dbContext.Orders.Where(order => IsPreferred(order));
```

Prefer translatable expressions or deliberately cross to client evaluation only after restricting data:

```csharp
var rows = await dbContext.Orders
    .Where(order => order.Total > 100)
    .ToListAsync();

var localResult = rows.Where(IsPreferred);
```

#### 🟣 How would you detect unsupported translations?

- Execute provider integration tests against the real provider.
- Inspect generated SQL with provider tooling, `ToQueryString`, logging, or interceptors.
- Treat query translation warnings/errors as test failures.
- Avoid relying only on in-memory providers because their capabilities differ.
- Test important queries during upgrades.

---

### 🔵 15.3 `First`, `FirstOrDefault`, `Single`, `SingleOrDefault`

#### Interview-ready answer

- `First`: returns the first match; throws if none.
- `FirstOrDefault`: returns the first match; returns `default` if none.
- `Single`: requires exactly one; throws if zero or more than one.
- `SingleOrDefault`: allows zero or one; returns `default` for zero and throws for more than one.

Choose based on the business cardinality contract, not convenience.

#### Example

```csharp
Order latest = orders.First();
Order? optional = orders.FirstOrDefault();
Order unique = orders.Single(order => order.Id == id);
Order? optionalUnique = orders.SingleOrDefault(order => order.Id == id);
```

##### How this code relates to the answer

`Single` detects duplicate data and communicates uniqueness. `First` accepts additional matches and can stop after the first. With value types, `OrDefault` can be ambiguous when `default(T)` is a valid value; use nullable projection or `Try`-style logic when necessary.

---

### 🔵 15.4 What does `yield return` compile to?

#### Interview-ready answer

An iterator method is transformed into a compiler-generated state-machine type implementing `IEnumerable<T>`/`IEnumerator<T>` or async equivalents. Locals that must survive between yields become fields, and `MoveNext` resumes execution from the saved state.

The method body does not run fully when called; enumeration drives it.

#### Code example

```csharp
static IEnumerable<int> CountTo(int maximum)
{
    for (int value = 1; value <= maximum; value++)
    {
        yield return value;
    }
}
```

##### How this code relates to the answer

Each `MoveNext` advances until the next `yield return`, exposes `Current`, and stores enough state to resume with the next value.

#### 🟣 Why not inside a `try` with a `catch`?

C# restricts `yield return` in a `try` block that has `catch` clauses because iterator suspension/resumption and generated exception-handler state complicate the required semantics. `yield return` is allowed in a `try` with `finally`, which is needed for resource cleanup, and inside a `catch`/`finally` it is restricted.

Restructure catching outside the iterator or catch around individual non-yielding operations.

#### 🟣 What happens to a disposable if enumeration stops early?

`foreach` disposes the enumerator. The iterator state machine's `Dispose` executes pending `finally` blocks, so a `using` inside the iterator disposes its resource even when the consumer breaks early.

```csharp
static IEnumerable<string> ReadLines(string path)
{
    using var reader = File.OpenText(path);

    while (reader.ReadLine() is { } line)
    {
        yield return line;
    }
}
```

If consumers manually use an enumerator and fail to dispose it, cleanup can be delayed or lost. Use `foreach`, `using`, or proper disposal.

---

### 🔵 15.5 When does LINQ hurt performance?

#### Interview-ready answer

LINQ can hurt when a hot path creates many iterators/delegates/closures, repeatedly enumerates sources, chains many small operations, boxes struct enumerators through interfaces, buffers with sorting/grouping, or executes accidental nested queries.

For database LINQ, poor translation, client evaluation, N+1 queries, wide projections, and missing indexes usually matter more than local delegate overhead.

#### Hot-path rewrite

```csharp
int total = values
    .Where(value => value > 0)
    .Select(value => value * 2)
    .Sum();
```

Can become:

```csharp
int total = 0;

foreach (int value in values)
{
    if (value > 0)
    {
        total += value * 2;
    }
}
```

##### How this code relates to the answer

The loop fuses filtering, mapping, and aggregation into one pass with no LINQ iterator chain. It may be faster in a measured CPU hot path.

#### 🟣 When is that premature?

It is premature when the code is not hot, the dataset is small, database/I/O dominates, readability would decline, or no benchmark shows material benefit. Prefer clear LINQ, profile, then optimize the measured bottleneck.

---

### 🔵 15.6 Expression trees versus delegates

#### Interview-ready answer

A delegate is executable behavior. An expression tree is a data structure describing code as nodes such as parameter, member access, call, and comparison.

An `IEnumerable<T>` operator normally receives `Func<T,...>` delegates. An `IQueryable<T>` provider receives `Expression<Func<T,...>>`, inspects it, and translates supported nodes into another language or execution plan.

#### Code example

```csharp
Func<Order, bool> compiled = order => order.Total > 100;
Expression<Func<Order, bool>> described = order => order.Total > 100;
```

##### How this code relates to the answer

`compiled` can execute directly. `described` can be inspected by a provider and later compiled if desired. Expression trees support only representable language constructs and do not automatically understand arbitrary method bodies.

---

### 🔵 15.7 LINQ query enumerated inside a loop over a large dataset

#### Interview-ready answer

If the inner query scans a large source for each outer item, complexity can become `O(n*m)` or `O(n²)`. With `IQueryable`, it can produce an N+1 database-query problem.

#### Problem example

```csharp
foreach (Customer customer in customers)
{
    List<Order> orders = allOrders
        .Where(order => order.CustomerId == customer.Id)
        .ToList();
}
```

##### How this code relates to the answer

For in-memory `allOrders`, every customer rescans all orders. For a database query, each iteration may issue another command.

#### Better in-memory approach

```csharp
ILookup<Guid, Order> byCustomer =
    allOrders.ToLookup(order => order.CustomerId);

foreach (Customer customer in customers)
{
    IEnumerable<Order> orders = byCustomer[customer.Id];
}
```

Build the index once, then perform near-constant-time group lookup.

For database work, use a join, projection, explicit batch query, or carefully shaped include rather than issuing one query per row.

---

### 🔵 15.8 Safe paging over `IQueryable<T>` with a stable sort key

#### Interview-ready answer

Always order by a fully unique, deterministic key. Ordering only by a non-unique date can skip or duplicate rows between pages because ties can be returned in different orders.

For large forward-only paging, prefer keyset/seek pagination over increasing `Skip`, using the last row's sort values.

#### Composite-key example

```csharp
static IQueryable<Order> NextPage(
    IQueryable<Order> query,
    DateTimeOffset? lastCreatedAt,
    long? lastId,
    int pageSize)
{
    query = query.OrderBy(order => order.CreatedAt)
                 .ThenBy(order => order.Id);

    if (lastCreatedAt is not null && lastId is not null)
    {
        DateTimeOffset created = lastCreatedAt.Value;
        long id = lastId.Value;

        query = query.Where(order =>
            order.CreatedAt > created ||
            (order.CreatedAt == created && order.Id > id));
    }

    return query.Take(pageSize);
}
```

##### How this code relates to the answer

`CreatedAt` defines business order; `Id` breaks ties and makes it unique. The `Where` clause seeks strictly after the last row instead of making the database process all skipped rows.

Create a matching composite index and include all cursor fields in a signed/validated continuation token. Define null ordering and ascending/descending comparisons explicitly.

### Quick Revision

#### 30-second answer

Deferred queries run on enumeration and may repeat work. IEnumerable executes delegates; IQueryable builds provider-translated expression trees. Choose First or Single from the cardinality contract. Iterators preserve state and cleanup through enumerator disposal. Optimize measured LINQ hotspots, avoid N+1 scans/queries, and page with a unique stable ordering and a deliberate cursor contract.

---

## 16. Nullability

### 🔵 16.1 What are nullable reference types? What does the compiler enforce?

#### Interview-ready answer

Nullable reference types are compile-time annotations and flow analysis that express whether a reference is intended to allow null.

`string` means intended non-null; `string?` means potentially null. The compiler emits warnings for suspicious assignments and dereferences. It does not create different CLR runtime types, insert universal runtime checks, or guarantee that null can never appear.

#### Code example

```csharp
string required = "value";
string? optional = FindName();

// Console.WriteLine(optional.Length); // Warning.

if (optional is not null)
{
    Console.WriteLine(optional.Length); // Safe according to flow analysis.
}
```

##### How this code relates to the answer

The null check changes the compiler's tracked state from maybe-null to not-null inside the branch. Runtime behavior is otherwise ordinary C#; dereferencing an actual null still throws.

---

### 🔵 16.2 What is null-state flow analysis?

#### Interview-ready answer

Null-state flow analysis tracks each expression as **not-null** or **maybe-null** through assignments, branches, patterns, returns, conditions, and annotated contracts.

The state can differ at different program points even though the declared type does not change.

#### Code example

```csharp
static int Length(string? text)
{
    if (string.IsNullOrEmpty(text))
    {
        return 0;
    }

    return text.Length;
}
```

##### How this code relates to the answer

After the guard returns for null/empty input, the compiler knows `text` is non-null on the remaining path. Annotations describe intent; flow state describes what is currently proven.

Analysis is conservative and can require attributes for custom helper methods.

---

### 🔵 16.3 What does the `!` operator do? When is it a smell?

#### Interview-ready answer

The null-forgiving operator suppresses nullable warnings for an expression. It has no runtime effect and performs no null check.

It is appropriate when the programmer has a guarantee the compiler cannot see, such as a framework-populated member or a test deliberately passing null. It is a smell when used to silence uncertain initialization, unclear contracts, or broad migration warnings.

#### Code example

```csharp
string? text = FindText();
int length = text!.Length;
```

##### How this code relates to the answer

The compiler warning is suppressed, but if `text` is null the line still throws `NullReferenceException`. `!` transfers responsibility entirely to the developer.

Prefer guards, better annotations, required members, constructors, or attributes before suppression.

---

### 🔵 16.4 What do `[NotNullWhen]`, `[MaybeNull]`, and `[MemberNotNull]` do?

#### Interview-ready answer

These attributes enrich nullable flow contracts:

- `[NotNullWhen(true)]` says a parameter is non-null when the method returns `true`.
- `[MaybeNull]` says a return/member may be null even when its declared type parameter or reference type appears non-nullable.
- `[MemberNotNull]` says specified members are non-null after the method returns normally.

They affect compiler analysis, not runtime validation.

#### `[NotNullWhen]` example

```csharp
static bool HasText(
    [System.Diagnostics.CodeAnalysis.NotNullWhen(true)] string? value)
{
    return !string.IsNullOrWhiteSpace(value);
}

if (HasText(input))
{
    Console.WriteLine(input.Length);
}
```

The attribute tells the compiler that `input` is non-null in the true branch.

#### `[MaybeNull]` example

```csharp
[return: System.Diagnostics.CodeAnalysis.MaybeNull]
static T FindOrDefault<T>(IEnumerable<T> values)
{
    return values.FirstOrDefault();
}
```

The result may be null/default even when unconstrained `T` cannot be simply annotated as `T?` with one universal meaning.

#### `[MemberNotNull]` example

```csharp
private string? _connectionString;

[System.Diagnostics.CodeAnalysis.MemberNotNull(nameof(_connectionString))]
private void InitializeConnectionString()
{
    _connectionString = LoadConnectionString()
        ?? throw new InvalidOperationException();
}
```

After the method returns, flow analysis treats the field as non-null.

---

### 🔵 16.5 Handling a third-party library that is not annotated

#### Interview-ready answer

Treat nullable-oblivious APIs as an uncertain boundary. Do not scatter suppressions throughout domain code.

- Wrap the library behind an annotated adapter.
- Validate returned values at the boundary.
- Add external annotations/stubs where supported.
- Use targeted attributes or local `!` only with documented evidence.
- Add integration tests for actual null behavior.
- Prefer a newer annotated package version when available.
- Report annotation defects upstream.

#### Adapter example

```csharp
public sealed class LegacyCustomerAdapter
{
    private readonly LegacyClient _client;

    public LegacyCustomerAdapter(LegacyClient client)
    {
        _client = client;
    }

    public Customer GetRequiredCustomer(string id)
    {
        return _client.FindCustomer(id)
            ?? throw new InvalidOperationException(
                $"Legacy service returned null for customer {id}.");
    }
}
```

##### How this code relates to the answer

The uncertain external contract is converted into an explicit local contract once. The rest of the application can trust `GetRequiredCustomer` or handle its documented exception.

---

### 🔵 16.6 What happens with nullable annotations in generic code?

#### Interview-ready answer

The meaning of `T?` depends on constraints and language rules:

- With `where T : class`, `T?` means a nullable reference of `T`.
- With `where T : struct`, `T?` means `Nullable<T>`.
- With `where T : class?`, nullable and non-nullable reference arguments are permitted.
- For unconstrained `T`, `T?` represents a maybe-null/default result under generic nullable annotations rather than always meaning `Nullable<T>`.

Use constraints and attributes such as `[MaybeNull]`/`[AllowNull]` to state precise contracts.

#### Code example

```csharp
static T? FirstOrNull<T>(IEnumerable<T> source)
    where T : class
{
    return source.FirstOrDefault();
}

static T? FirstNullableValue<T>(IEnumerable<T> source)
    where T : struct
{
    foreach (T value in source)
    {
        return value;
    }

    return null;
}
```

##### How this code relates to the answer

The first returns a nullable reference. The second returns `Nullable<T>`. Constraints remove ambiguity and give callers accurate null-state information.

#### `notnull` use

```csharp
public sealed class Cache<TKey, TValue>
    where TKey : notnull
{
    private readonly Dictionary<TKey, TValue> _values = new();
}
```

`Dictionary` keys should not be null, so the constraint communicates and enforces that contract at nullable-aware call sites.

---

### 🔵 16.7 Migrating a 150-project solution to nullable reference types

#### Interview-ready answer

I would treat this as an architecture and quality program, not a warning-suppression exercise. Establish a dependency-aware rollout, annotate contracts first, enable warnings incrementally, prevent regression in new code, and measure escaped null defects.

#### Migration plan

1. Establish a baseline: nullable warnings, null-related production defects, high-risk projects, package/framework annotation quality.
2. Upgrade supported SDK/compiler versions and centralize nullable/build settings.
3. Order projects from foundational libraries outward to applications.
4. Turn on annotations for shared/public contracts before warnings where that strategy fits, or use file/project islands to control volume.
5. Fix contracts at boundaries: DTOs, database models, serializers, configuration, reflection, interop, and third-party adapters.
6. Enable warnings project by project and treat new warnings as errors.
7. Replace suppression with guards, constructors, required members, attributes, and redesigned APIs.
8. Add automated checks preventing regression.
9. Remove temporary `#nullable` directives as projects converge on `<Nullable>enable</Nullable>`.
10. Track correctness and operational outcomes after rollout.

#### 🟣 Why enable annotations before warnings?

Enabling annotations first lets teams express intended public contracts without immediately generating every flow warning. Downstream projects can consume better metadata while each project fixes implementation warnings in a controlled phase.

This sequencing is not universally best. The official migration guidance also supports warnings-first and file-by-file strategies. Choose based on solution activity and risk, but maintain a clear end state: nullable enabled and temporary directives removed.

#### Project configuration example

```xml
<PropertyGroup>
  <Nullable>annotations</Nullable>
</PropertyGroup>
```

Later:

```xml
<PropertyGroup>
  <Nullable>enable</Nullable>
  <WarningsAsErrors>nullable</WarningsAsErrors>
</PropertyGroup>
```

#### 🟣 How do you stop new `!` usage?

- Add a Roslyn analyzer/style rule that rejects or reports new null-forgiving expressions outside approved files/patterns.
- Record a baseline and fail CI only for newly introduced suppressions.
- Require a comment or suppression justification for exceptional uses.
- Review `!` counts and ownership in dashboards.
- Provide approved alternatives and code fixes: guards, attributes, required/init, factories, adapters.
- Block broad `NoWarn` and project-wide nullable disables.

Do not ban legitimate test/framework boundary use without an escape process.

#### 🟣 How do you measure improved correctness?

Track outcome and leading indicators:

- Rate of null-related incidents and `NullReferenceException` telemetry before/after.
- Nullable warnings and suppressions per project, excluding generated code.
- Percentage of public APIs with non-oblivious annotations.
- New `!`, `#nullable disable`, and nullable `NoWarn` additions.
- Static-analysis findings at boundaries.
- Regression tests added for previous null defects.
- Crash-free requests/users and support tickets attributed to missing data.
- Review sampled fixes to ensure warnings were solved rather than hidden.

Normalize production metrics by traffic/release volume, and distinguish null exceptions caused by external data, races, reflection, or suppression from unrelated failures.

### Quick Revision

#### 30-second answer

Nullable reference types are compiler contracts and flow analysis, not runtime null protection. The null-forgiving operator changes warnings only. Attributes communicate custom flow guarantees. Wrap unannotated libraries at boundaries. Migrate dependency-first with warning/suppression baselines and CI ratchets, and measure production correctness rather than merely reaching zero warnings.

---

## 17. Tuples & Deconstruction

### 🔵 17.1 **(J)** What is a tuple? What is a value tuple?

#### Interview-ready answer

A tuple is a lightweight grouping of multiple values without defining a dedicated named type. Modern C# tuple syntax such as `(string Name, int Count)` is backed by `System.ValueTuple` structs, so it is commonly called a value tuple.

A value tuple is a mutable value type whose elements are fields. Assignment copies the tuple value, and its elements support structural equality through `ValueTuple`'s implementation.

#### Code example

```csharp
(string Name, int Count) result = ("Orders", 25);

Console.WriteLine(result.Name);  // Orders
Console.WriteLine(result.Count); // 25
```

##### How this code relates to the answer

The two values travel as one value without introducing a separate class. `Name` and `Count` improve source readability, while the runtime representation is a `ValueTuple<string, int>`-style struct.

#### Key takeaway

> A modern C# tuple is a compact value-type grouping, best for local and short-lived data flow.

---

### 🔵 17.2 **(M)** Difference between a value tuple and `System.Tuple`?

#### Interview-ready answer

`System.ValueTuple<...>` is a value type with concise language syntax, deconstruction, mutable fields, and structural equality. `System.Tuple<...>` is an older reference type created with constructors or `Tuple.Create`, exposes `Item1`, `Item2`, and so on as properties, and requires an object allocation.

#### Code example

```csharp
var valueTuple = (Name: "A", Count: 10);
var referenceTuple = Tuple.Create("A", 10);

Console.WriteLine(valueTuple.Name);
Console.WriteLine(referenceTuple.Item1);
```

##### How this code relates to the answer

`valueTuple` is stored as a struct and offers language-level names and deconstruction. `referenceTuple` is a heap object referenced by the variable and exposes ordinal properties.

#### Trade-offs

- Value tuples can become expensive if very large and copied frequently.
- `System.Tuple` adds allocation and indirection but has reference semantics.
- Both are weaker domain contracts than a named record/class/struct.

---

### 🔵 17.3 **(M)** What is deconstruction?

#### Interview-ready answer

Deconstruction extracts components from a tuple or another type into separate variables in one assignment. Tuples support it directly. A user-defined type supports it by exposing a suitable `Deconstruct` method with `out` parameters. Positional records receive one automatically.

#### Code example

```csharp
var result = (Minimum: 10, Maximum: 50);
var (minimum, maximum) = result;

Console.WriteLine(minimum); // 10
Console.WriteLine(maximum); // 50
```

##### How this code relates to the answer

The tuple's first and second elements are assigned to two local variables in one operation.

#### User-defined deconstruction

```csharp
public sealed class Money
{
    public Money(decimal amount, string currency)
    {
        Amount = amount;
        Currency = currency;
    }

    public decimal Amount { get; }
    public string Currency { get; }

    public void Deconstruct(out decimal amount, out string currency)
    {
        amount = Amount;
        currency = Currency;
    }
}

var (amount, currency) = new Money(100m, "INR");
```

##### How this code relates to the answer

The compiler calls `Deconstruct`, and its `out` values populate the local variables. Deconstruction is protocol-like syntax rather than inheritance.

---

### 🔵 17.4 **(S)** When would you use a tuple vs a dedicated type?
  - 🟣 What about in a public API?
  - 🟣 What about serialization?

#### Interview-ready answer

Use a tuple for local, temporary, obvious groupings where behavior, validation, versioning, and domain identity are unnecessary. Use a dedicated record/class/struct when the values represent a domain concept, cross an architectural boundary, need validation or methods, require documentation, or are likely to evolve.

#### Tuple example

```csharp
static (int Minimum, int Maximum) FindRange(ReadOnlySpan<int> values)
{
    if (values.IsEmpty)
        throw new ArgumentException("At least one value is required.", nameof(values));

    int minimum = values[0];
    int maximum = values[0];

    foreach (int value in values[1..])
    {
        minimum = Math.Min(minimum, value);
        maximum = Math.Max(maximum, value);
    }

    return (minimum, maximum);
}
```

##### How this code relates to the answer

The two results are tightly related, immediately understood, and unlikely to need independent behavior. A tuple keeps this helper concise.

#### Dedicated type example

```csharp
public sealed record PaymentResult(
    bool Succeeded,
    string TransactionId,
    string? FailureReason);
```

##### How this code relates to the answer

The result crosses a business boundary and may need invariants, documentation, serialization, and future members. A named type provides a stable contract.

#### 🟣 What about a public API?

Tuples are acceptable for small, stable, self-explanatory returns, but named types are usually safer for public libraries. Tuple element names are source metadata rather than CLR signature identity, renaming them can break source usage, and adding/reordering elements changes the return type shape.

#### 🟣 What about serialization?

Prefer a dedicated DTO. Serializers differ in how they handle value-tuple fields and element-name metadata, and wire contracts based on `Item1`/`Item2` are fragile. Named properties support stable schema names, attributes, validation, documentation, and versioning.

---

### 🔵 17.5 **(S)** What is a discard?

#### Interview-ready answer

A discard, written `_`, says a produced value is intentionally ignored. It can be used in deconstruction, pattern matching, `out` arguments, and some lambda parameter scenarios.

A discard does not create a normal readable variable, although an existing symbol named `_` can affect interpretation in some contexts.

#### Code example

```csharp
var (_, maximum) = FindRange([10, 20, 30]);

if (int.TryParse(input, out _))
{
    Console.WriteLine("Valid integer");
}
```

##### How this code relates to the answer

The first statement ignores the minimum while retaining the maximum. The second ignores the parsed integer because only success matters.

---

### 🔵 17.6 **(S)** Why are tuple element names not part of the runtime signature?

#### Interview-ready answer

At the CLR level, `(int X, int Y)` and `(int Left, int Right)` are the same underlying generic type, normally `ValueTuple<int, int>`. Element names are stored as compiler-consumed metadata attributes and improve source usability, but they do not create distinct runtime types or overload signatures.

#### Code example

```csharp
(int X, int Y) first = (1, 2);
(int Left, int Right) second = first;

Console.WriteLine(second.Left); // 1
```

##### How this code relates to the answer

The assignment succeeds because both variables have the same runtime tuple type. Only source-level names differ.

Consequences:

- Methods cannot be overloaded only by tuple element names.
- Reflection may need tuple-name attributes to reconstruct source names.
- Renaming tuple elements can break source callers that use names without changing the CLR type signature.

### Quick Revision

#### 30-second answer

Value tuples group values in a mutable struct; System.Tuple is a reference type. Deconstruction extracts components through tuple support or Deconstruct. Tuple element names are source metadata, not distinct runtime signatures. Use named types for invariant-rich or evolving public/serialized contracts. Discards explicitly ignore outputs, and helpers still need empty-input validation.

---

## 18. Strings & Culture

### 🔵 18.1 **(J)** Why are strings immutable?

#### Interview-ready answer

A `string` cannot change after creation. Immutability enables safe sharing, reliable hashing, string interning, simpler thread safety, and protection from one component changing text observed by another.

Operations such as `Replace`, `ToUpperInvariant`, and `Substring` return new strings rather than modifying the original.

#### Code example

```csharp
string original = "hello";
string upper = original.ToUpperInvariant();

Console.WriteLine(original); // hello
Console.WriteLine(upper);    // HELLO
```

##### How this code relates to the answer

The operation produces another string. The shared original remains unchanged, so code holding it observes stable contents and hash behavior.

---

### 🔵 18.2 **(M)** When would you use `StringBuilder`?

#### Interview-ready answer

Use `StringBuilder` when constructing or repeatedly editing text through many sequential operations, especially in loops when the final size is not known. It keeps a mutable character buffer and avoids creating a new intermediate string for every concatenation.

For a few fixed concatenations, interpolation or `string.Concat` is often clearer and can be optimized well. Measure before replacing simple code.

#### Code example

```csharp
var builder = new StringBuilder(capacity: 256);

foreach (Order order in orders)
{
    builder.Append(order.Id)
           .Append(':')
           .Append(order.Total)
           .AppendLine();
}

string report = builder.ToString();
```

##### How this code relates to the answer

The builder reuses expandable storage while appending many fragments. `ToString` allocates the final immutable string once.

#### Avoid misuse

Do not use a shared static `StringBuilder` without synchronization. For high-throughput code, consider pooling carefully, but always clear buffers and control retained capacity.

---

### 🔵 18.3 **(S)** What's the difference between culture-sensitive and ordinal comparison?
  - 🟣 When would you use each?
  - 🟣 What's wrong with `ToLower()` for case-insensitive comparison?
  - 🟣 How would you choose a comparer for a case-insensitive dictionary?

#### Interview-ready answer

Culture-sensitive comparison applies linguistic rules for a selected culture. Use it for human-facing words, search, and sorting where language conventions matter.

Ordinal comparison compares UTF-16 code units. Use `Ordinal` or `OrdinalIgnoreCase` for machine identifiers, protocol tokens, configuration keys, security decisions, and other non-linguistic values.

#### Code example

```csharp
bool sameKey = string.Equals(
    first,
    second,
    StringComparison.OrdinalIgnoreCase);

int displayOrder = string.Compare(
    first,
    second,
    CultureInfo.CurrentCulture,
    CompareOptions.None);
```

##### How this code relates to the answer

The first line defines a stable technical-key rule. The second intentionally uses the user's current linguistic culture for display ordering.

#### 🟣 What's wrong with `ToLower()` for case-insensitive comparison?

```csharp
bool equal = first.ToLower() == second.ToLower();
```

Problems:

- It allocates transformed strings.
- It uses a culture unless `ToLowerInvariant` is selected.
- Case conversion is not the same contract as comparison.
- Results can vary by culture.
- It complicates null handling.

Prefer:

```csharp
bool equal = string.Equals(
    first,
    second,
    StringComparison.OrdinalIgnoreCase);
```

#### Choosing a comparer for a case-insensitive dictionary

```csharp
var headers = new Dictionary<string, string>(
    StringComparer.OrdinalIgnoreCase);
```

Use `OrdinalIgnoreCase` for most machine keys. Use `StringComparer.CurrentCultureIgnoreCase` only when keys are genuinely culture-sensitive human text. The dictionary's equality and hashing must use the same comparer.

---

### 🔵 18.4 **(S)** What does `string.Intern` do? When would you use it?

#### Interview-ready answer

`string.Intern` returns the canonical interned instance for equal string contents, adding the string to the runtime intern pool if necessary. `string.IsInterned` checks for an existing interned equivalent without necessarily adding it.

Use it rarely, only after measurement when many duplicate, long-lived strings come from a small bounded vocabulary and identity canonicalization materially reduces memory.

#### Code example

```csharp
string first = new string(['O', 'K']);
string second = string.Intern(first);
string third = string.Intern("OK");

Console.WriteLine(ReferenceEquals(second, third)); // True
```

##### How this code relates to the answer

Both intern calls return the canonical instance for `"OK"`.

#### Risks

Interned strings are retained for a very long lifetime, commonly the lifetime of the runtime context. Interning unbounded user input can create a memory leak or denial-of-service risk. Prefer application-owned dictionaries/pools with bounded lifetime when possible.

---

### 🔵 18.5 **(S)** What does `string.GetHashCode` randomization mean for persisted hashes?

#### Interview-ready answer

Modern .NET string hashing is randomized per process/runtime context to reduce predictable collision attacks. The same string is not guaranteed to produce the same `GetHashCode` across processes, application runs, versions, or architectures.

Never persist it, use it as a durable identifier, use it for stable cross-process partitioning, or transmit it as a protocol checksum.

#### Code example

```csharp
int temporaryHash = customerId.GetHashCode();

// Valid for in-process hash tables, not database identity.
```

##### How this code relates to the answer

The hash is suitable for the current process's hash buckets only. For persisted fingerprints use a specified stable algorithm over a canonical encoding, such as SHA-256 when cryptographic properties are needed.

---

### 🔵 18.6 **(S)** How would you parse a large string without allocating substrings?

#### Interview-ready answer

Use `ReadOnlySpan<char>` and slice it. Parse span-based segments with APIs such as `int.TryParse(ReadOnlySpan<char>, ...)`. A span is a view over existing string memory, so slicing does not create a substring.

#### Code example

```csharp
static bool TryParsePair(
    string text,
    out int left,
    out int right)
{
    ReadOnlySpan<char> span = text.AsSpan();
    int comma = span.IndexOf(',');

    if (comma < 0)
    {
        left = right = 0;
        return false;
    }

    left = right = 0;
    if (!int.TryParse(span[..comma], out int parsedLeft)
        || !int.TryParse(span[(comma + 1)..], out int parsedRight))
        return false;

    left = parsedLeft;
    right = parsedRight;
    return true;
}
```

##### How this code relates to the answer

Both slices refer to ranges within the original string. No substring objects are allocated. The only results are parsed integers.

Use `SequenceReader<T>` or pipelines for segmented buffers and streaming protocols. Spans cannot remain live across `await`.

#### Important nuance

Both outputs must be assigned on every normal return. Short-circuiting must not leave `right` unassigned when the first parse fails. This version leaves both outputs zero on failure. For a protocol, specify culture/number styles and test empty segments, extra separators, signs, and overflow. See [out parameter rules](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/out).

---

### 🔵 18.7 **(S)** What is a raw string literal? When is it useful?

#### Interview-ready answer

A raw string literal uses at least three double quotes and allows text containing quotes, backslashes, and multiple lines with far less escaping. It is useful for embedded JSON, SQL, XML, regex patterns, templates, and test fixtures.

The closing delimiter controls indentation trimming. More quote characters can delimit content that itself contains triple quotes.

#### Code example

```csharp
string json = """
    {
      "name": "Shubham",
      "city": "Pune"
    }
    """;
```

##### How this code relates to the answer

Double quotes and line breaks appear naturally without `\"` or `\n`, making structured text easier to compare with its external representation.

Interpolated raw strings add `$`; the number of dollar signs controls how many braces are required for interpolation.

---

### 🔵 18.8 **(S)** What are interpolated string handlers? What problem do they solve?

#### Interview-ready answer

An interpolated string handler is a compiler-recognized type that receives literal and formatted parts incrementally. It can write directly to a destination, avoid temporary strings, enforce formatting rules, and conditionally skip formatting and even placeholder evaluation.

A primary use case is logging: when a log level is disabled, the handler can avoid building the message and avoid evaluating expensive interpolation expressions.

#### Conceptual example

```csharp
logger.LogTrace($"Processing order {order.Id}: {BuildDiagnostics(order)}");
```

##### How this code relates to the answer

With an appropriate handler-based overload, the logger can determine that trace logging is disabled before formatting. `BuildDiagnostics(order)` may be skipped entirely, preventing wasted work and allocation.

Handlers are an API-authoring optimization. Ordinary application code normally consumes framework handlers rather than implementing custom ones.

#### Important nuance

The shown `LogTrace($"...")` skips placeholder evaluation only if overload resolution selects a real handler-based API. Ordinary `Microsoft.Extensions.Logging.ILogger` string overloads do not automatically provide that behavior. Use structured/source-generated logging and guard expensive argument construction with `logger.IsEnabled(LogLevel.Trace)`. See [handlers](https://learn.microsoft.com/en-us/dotnet/csharp/advanced-topics/performance/interpolated-string-handler) and [logging guidance](https://learn.microsoft.com/en-us/dotnet/core/extensions/logging/library-guidance).

---

### 🔵 18.9 **(S)** What are UTF-8 string literals?

#### Interview-ready answer

A UTF-8 string literal appends the `u8` suffix to a string literal and produces compile-time UTF-8 bytes exposed as `ReadOnlySpan<byte>`. It avoids runtime UTF-16-to-UTF-8 encoding for fixed protocol/data literals.

It is not a `string` and cannot contain runtime interpolation.

#### Code example

```csharp
ReadOnlySpan<byte> header = "Content-Type: application/json\r\n"u8;

socket.Send(header);
```

##### How this code relates to the answer

The literal is emitted as UTF-8 byte data and consumed directly by a byte-oriented API. No runtime `Encoding.UTF8.GetBytes` call is needed for that constant text.

### Quick Revision

#### 30-second answer

Strings are immutable, but constructing and formatting them can allocate. Use ordinal comparison for technical identifiers and culture-aware rules for human text. Use a matching dictionary comparer rather than lowercasing both sides. Spans avoid substring copies. Intern only bounded vocabularies. Handler-based formatting can skip work only when the selected API actually supports that contract.

---

## 19. Collections

### 🔵 19.1 **(M)** Difference between `List<T>`, `T[]`, `HashSet<T>`, and `Dictionary<TKey, TValue>`?

#### Interview-ready answer

- `T[]`: fixed-length contiguous indexed storage with low overhead. Elements are mutable, length is not.
- `List<T>`: resizable contiguous sequence with fast indexed access and amortized append.
- `HashSet<T>`: unique values with average constant-time membership using equality/hashing; no meaningful sorted order.
- `Dictionary<TKey,TValue>`: key-to-value mapping with average constant-time lookup using equality/hashing.

#### Code example

```csharp
int[] fixedValues = new int[100];
var dynamicValues = new List<int>();
var uniqueIds = new HashSet<Guid>();
var customerById = new Dictionary<Guid, Customer>();
```

##### How this code relates to the answer

Each declaration communicates an access pattern: fixed indexed buffer, growable sequence, uniqueness/membership, and key-based lookup.

#### Selection rule

Choose by operations and invariants, not familiarity. Consider ordering, duplicates, lookup key, mutation frequency, memory, concurrency, and stable enumeration needs.

---

### 🔵 19.2 **(S)** Difference between `IReadOnlyList<T>`, `ReadOnlyCollection<T>`, and `ImmutableArray<T>`?

#### Interview-ready answer

`IReadOnlyList<T>` is an interface exposing indexed read access. It does not guarantee the underlying collection cannot change.

`ReadOnlyCollection<T>` is a read-only wrapper, commonly over an `IList<T>`. It blocks mutation through the wrapper, but changes through the underlying list remain visible.

`ImmutableArray<T>` represents immutable array-backed storage. Its API does not mutate existing contents; changes return another value.

#### Code example

```csharp
var source = new List<int> { 1, 2 };
IReadOnlyList<int> view = source;
ReadOnlyCollection<int> wrapper = source.AsReadOnly();
ImmutableArray<int> snapshot = source.ToImmutableArray();

source.Add(3);

Console.WriteLine(view.Count);     // 3
Console.WriteLine(wrapper.Count);  // 3
Console.WriteLine(snapshot.Length); // 2
```

##### How this code relates to the answer

The interface and wrapper expose views over the mutable list, so they observe the addition. `ImmutableArray` captured immutable storage at creation and remains unchanged.

Immutability is shallow when elements themselves are mutable.

---

### 🔵 19.3 **(S)** What happens when a collection is modified during enumeration?
  - 🟣 How would you fix it safely?

#### Interview-ready answer

Most mutable .NET collection enumerators are fail-fast. Structural modification increments a version, and the next enumerator operation throws `InvalidOperationException`.

This prevents silently skipping, duplicating, or corruptly traversing elements. Concurrent collections define different snapshot or concurrent semantics.

#### Problem example

```csharp
foreach (int value in numbers)
{
    if (value < 0)
    {
        numbers.Remove(value); // Usually throws.
    }
}
```

##### How this code relates to the answer

`foreach` uses an enumerator tied to the collection version. `Remove` changes that version, invalidating the enumerator.

#### Safe fixes

Remove by reverse index:

```csharp
for (int index = numbers.Count - 1; index >= 0; index--)
{
    if (numbers[index] < 0)
    {
        numbers.RemoveAt(index);
    }
}
```

Or use `RemoveAll`:

```csharp
numbers.RemoveAll(value => value < 0);
```

Or iterate a deliberate snapshot when changes must occur separately:

```csharp
foreach (int value in numbers.ToArray())
{
    // Mutate original collection deliberately.
}
```

Choose based on consistency and concurrency requirements; a snapshot can be stale.

---

### 🔵 19.4 **(S)** What collection would you return from a public API?
  - 🟣 Why not `List<T>`?
  - 🟣 What if callers need to mutate it?

#### Interview-ready answer

Return the narrowest contract that reflects ownership and mutation semantics:

- `IReadOnlyList<T>` for indexed read access.
- `IEnumerable<T>` for streaming/deferred enumeration.
- `ImmutableArray<T>` or another immutable collection for a stable immutable snapshot.
- `T[]` when array semantics, interop, or ownership transfer is intentional.

Avoid returning an internal mutable `List<T>` because callers can modify your state and because the concrete type overcommits the implementation.

#### Code example

```csharp
public ImmutableArray<Order> GetOrders()
{
    return _orders.ToImmutableArray();
}
```

##### How this code relates to the answer

The caller receives a stable immutable collection and cannot mutate the service's internal list through the returned value.

#### 🟣 What if callers need to mutate it?

Clarify ownership:

- Return a new mutable copy: `new List<T>(_items)`.
- Accept mutation through domain methods rather than exposing storage.
- Return a builder only during a deliberate construction workflow.
- If sharing mutable state is intended, expose an explicit mutable interface and document thread safety and ownership.

---

### 🔵 19.5 **(S)** Difference between `ConcurrentDictionary`, `Dictionary`, and `ImmutableDictionary`?

#### Interview-ready answer

`Dictionary<TKey,TValue>` is a mutable hash map with no built-in synchronization for concurrent writes. It is best for single-thread ownership or externally synchronized access.

`ConcurrentDictionary<TKey,TValue>` supports thread-safe concurrent operations and atomic APIs such as `GetOrAdd`, `TryUpdate`, and `AddOrUpdate`. Compound workflows still require understanding delegate retries and atomicity boundaries.

`ImmutableDictionary<TKey,TValue>` cannot mutate an existing instance. Updates return a new dictionary using structural sharing, making snapshots naturally safe to share across threads.

#### Code example

```csharp
var cache = new ConcurrentDictionary<string, Customer>();
Customer customer = cache.GetOrAdd(id, LoadCustomer);

ImmutableDictionary<string, Customer> snapshot =
    ImmutableDictionary<string, Customer>.Empty
        .Add(id, customer);
```

##### How this code relates to the answer

The concurrent dictionary coordinates shared mutation. The immutable dictionary publishes a stable version; adding returns another version while the old snapshot remains valid.

#### Important nuance

A `GetOrAdd` value factory can execute more than once under contention even though only one value is stored. Do not put non-idempotent side effects in it without protection.

---

### 🔵 19.6 **(S)** What is a collection expression? When would you use one?

#### Interview-ready answer

A collection expression uses bracket syntax, such as `[1, 2, 3]`, to create a collection compatible with a target type. The spread element `..` includes elements from another collection.

Use it for concise initialization and composition when the target type is clear. The compiler chooses construction based on the target type, so `var values = [1, 2, 3]` generally lacks enough target information.

#### Code example

```csharp
int[] array = [1, 2, 3];
List<int> list = [1, 2, 3];
ReadOnlySpan<int> span = [1, 2, 3];

int[] combined = [0, .. array, 4];
```

##### How this code relates to the answer

The same syntax targets different collection representations. The spread copies/includes the existing elements into the target construction.

Be mindful that spreads may enumerate sources and construction may allocate depending on target type.

---

### 🔵 19.7 **(S)** When would you use a `Queue<T>` vs a `Stack<T>` vs a `Channel<T>`?

#### Interview-ready answer

- `Queue<T>` is first-in, first-out for synchronous in-memory ordering.
- `Stack<T>` is last-in, first-out for undo, depth-first traversal, parsing, and nested processing.
- `Channel<T>` is an asynchronous producer-consumer primitive supporting awaiting, completion, concurrency, and optional bounded capacity/backpressure.

#### Code example

```csharp
var queue = new Queue<Job>();
queue.Enqueue(job);
Job next = queue.Dequeue();

var stack = new Stack<UndoAction>();
stack.Push(action);
UndoAction latest = stack.Pop();

Channel<Job> channel = Channel.CreateBounded<Job>(100);
await channel.Writer.WriteAsync(job, cancellationToken);
Job pending = await channel.Reader.ReadAsync(cancellationToken);
```

##### How this code relates to the answer

The queue and stack are ordinary synchronous collections and require synchronization for shared mutation. The bounded channel coordinates asynchronous producers and consumers and applies backpressure when full.

---

### 🔵 19.8 **(S)** How would you choose a collection by access pattern and concurrency model?

#### Interview-ready answer

I decide in this order:

1. Required operation: indexed access, membership, key lookup, sorted traversal, FIFO, LIFO, priority, range processing.
2. Data rules: duplicates, null keys, ordering, stable iteration, equality comparer.
3. Mutation: fixed, append-heavy, random updates, snapshot/versioned updates.
4. Scale and memory: expected count, element size, locality, allocation budget.
5. Concurrency: single owner, read-mostly shared, concurrent writers, async producer-consumer.
6. API ownership: view, copy, immutable snapshot, or shared mutable state.

#### Practical map

- Fixed indexed data: array.
- General growable sequence: `List<T>`.
- Membership/uniqueness: `HashSet<T>`.
- Sorted uniqueness/range traversal: `SortedSet<T>`.
- Key lookup: `Dictionary<TKey,TValue>`.
- Concurrent key lookup/update: `ConcurrentDictionary<TKey,TValue>`.
- Read-mostly published snapshots: immutable/frozen collections.
- Async work handoff: `Channel<T>`.
- Priority scheduling: `PriorityQueue<TElement,TPriority>`.

Benchmark realistic operations because Big-O does not capture cache locality, comparer expense, contention, or allocation patterns.

---

### 🔵 19.9 **(S)** What is the difference between `HashSet<T>` and `SortedSet<T>`?

#### Interview-ready answer

`HashSet<T>` uses hashing and equality. It provides average constant-time add, remove, and membership, but no sorted traversal contract.

`SortedSet<T>` uses ordering comparison, commonly a balanced tree. Operations are typically logarithmic, iteration is sorted, and range views are supported.

#### Code example

```csharp
var hash = new HashSet<string>(StringComparer.OrdinalIgnoreCase);
var sorted = new SortedSet<string>(StringComparer.OrdinalIgnoreCase);

hash.Add("beta");
hash.Add("alpha");

sorted.Add("beta");
sorted.Add("alpha");
```

##### How this code relates to the answer

Both enforce uniqueness according to their comparer. `sorted` enumerates in comparer order, while `hash` should not be relied on for sorted order.

In `SortedSet<T>`, comparison returning zero defines duplicate equivalence, so the comparer must be consistent with the intended equality semantics.

### Quick Revision

#### 30-second answer

Choose collections by access, ordering, uniqueness, ownership, and concurrency. Read-only interfaces/wrappers are not immutable snapshots. ConcurrentDictionary coordinates operations, not arbitrary compound invariants or exactly-once factories. Channels coordinate asynchronous handoff and backpressure. Public APIs should expose intentional ownership and mutation semantics rather than leak internal lists.

---

## 20. Exceptions

### 🔵 20.1 **(J)** What does `try/catch/finally` do?

#### Interview-ready answer

`try` encloses code that may throw. `catch` handles a compatible exception. `finally` runs when control leaves the `try`/`catch` flow, whether by success, exception, return, or most control transfers, and is used for deterministic cleanup.

`finally` is not guaranteed under abrupt process termination, fail-fast, or catastrophic runtime shutdown.

#### Code example

```csharp
Stream? stream = null;

try
{
    stream = File.OpenRead(path);
    Process(stream);
}
catch (FileNotFoundException exception)
{
    LogMissingFile(exception);
}
finally
{
    stream?.Dispose();
}
```

##### How this code relates to the answer

The catch handles the known missing-file case. The finally disposes an opened stream whether processing succeeds or fails. In production, a `using` statement is clearer for ordinary disposal.

---

### 🔵 20.2 **(M)** Difference between `throw;` and `throw ex;`?

#### Interview-ready answer

Inside a catch block, `throw;` rethrows the current exception while preserving its original stack trace. `throw ex;` throws the caught object from the current location and resets/truncates the visible stack origin, hiding useful diagnostic frames.

#### Code example

```csharp
try
{
    Process();
}
catch (Exception exception)
{
    Log(exception);
    throw;
}
```

##### How this code relates to the answer

The exception continues upward with the original failure location intact. Replace `throw;` with `throw exception;` and diagnostics point more strongly to the rethrow site, making root-cause analysis harder.

---

### 🔵 20.3 **(S)** What are exception filters? Why are they better than catch-and-rethrow?
  - 🟣 What's the risk of side effects in a filter?
  - 🟣 What if the filter logs?

#### Interview-ready answer

An exception filter is a `when` condition on a catch clause. The catch handles the exception only when the filter evaluates to true.

If false, stack unwinding continues as if that catch did not match. This preserves the original throw context better than entering a catch and rethrowing merely to decline handling, and supports precise conditional handling.

#### Code example

```csharp
try
{
    await CallServiceAsync();
}
catch (HttpRequestException exception)
    when (exception.StatusCode == HttpStatusCode.NotFound)
{
    return CustomerResult.NotFound();
}
```

##### How this code relates to the answer

Only a 404-like exception is converted to a not-found result. Other HTTP failures continue searching for another handler without this catch body running.

#### Risk of side effects in a filter

Filters execute during exception dispatch before stack unwinding. They can run while lower frames and locks are still active. Side effects can occur even when the filter returns false, and a filter exception is generally treated as filter failure, potentially hiding the filter bug.

Keep filters pure, fast, and non-throwing.

#### 🟣 What if the filter logs?

```csharp
catch (Exception exception) when (LogAndReturnFalse(exception))
{
}
```

This “log without handling” pattern preserves the original exception path, but logging is a side effect and can run in fragile state. The logger must not throw, block, recurse, acquire risky locks, or expose sensitive data. Prefer centralized first-chance/diagnostic instrumentation when appropriate rather than clever filters everywhere.

---

### 🔵 20.4 **(S)** When would you use a result type instead of an exception?

#### Interview-ready answer

Use a result type for expected, routine, caller-actionable outcomes such as validation failure, “not found,” business-rule rejection, optimistic-concurrency conflict, or parsing failure.

Use exceptions for unexpected failures, broken invariants, unavailable dependencies, programmer errors, and conditions the current layer cannot normally resolve.

#### Code example

```csharp
public sealed record RegistrationResult(
    bool Succeeded,
    ImmutableArray<string> Errors);

public RegistrationResult Register(Registration request)
{
    var errors = Validate(request);

    return errors.Length == 0
        ? new RegistrationResult(true, [])
        : new RegistrationResult(false, errors);
}
```

##### How this code relates to the answer

Invalid user input is part of normal control flow and is represented explicitly. No stack unwinding or exception logging is required.

Do not force every infrastructure failure into a result if the application cannot meaningfully handle it; that can obscure serious failures.

---

### 🔵 20.5 **(S)** Why are exceptions expensive?
  - 🟣 When does the cost matter?
  - 🟣 What's the alternative in a hot path?

#### Interview-ready answer

Creating and especially throwing an exception captures diagnostic state and triggers runtime stack walking, handler search, and stack unwinding. Catching can execute cleanup across frames. The exceptional path also disrupts optimization and branch predictability.

A `try` block that does not throw is usually comparatively cheap. Cost matters when exceptions are frequent, such as parsing invalid input in a high-throughput loop, retry polling, or using exceptions as branch logic.

#### Hot-path alternative

```csharp
if (int.TryParse(text, out int value))
{
    Process(value);
}
```

Instead of:

```csharp
try
{
    Process(int.Parse(text));
}
catch (FormatException)
{
    // Expected invalid input.
}
```

##### How this code relates to the answer

`TryParse` models routine failure without exception creation and unwinding. Exceptions remain appropriate when invalid input is genuinely exceptional for that API contract.

---

### 🔵 20.6 **(S)** What happens if an exception is thrown in a `finally` block?

#### Interview-ready answer

The `finally` exception becomes the exception that propagates. If another exception was already unwinding from the `try` or `catch`, it can be masked/lost from the normal propagation path, making the original root cause difficult to diagnose.

#### Code example

```csharp
try
{
    throw new InvalidOperationException("Original failure");
}
finally
{
    throw new IOException("Cleanup failure");
}
```

##### How this code relates to the answer

The caller observes the cleanup `IOException`, while the original `InvalidOperationException` is no longer the directly propagated exception.

Cleanup should be designed not to throw. If cleanup failure matters, capture/log it carefully without replacing an active exception, or use APIs whose disposal behavior and aggregation policy are explicit.

---

### 🔵 20.7 **(S)** What is a first-chance exception?

#### Interview-ready answer

A first-chance exception notification occurs when an exception is thrown, before the runtime searches for a matching handler. It occurs even if the exception will later be caught and handled.

Diagnostic tools and `AppDomain.FirstChanceException` can observe these notifications. High counts can reveal exception-heavy control flow, but they are not equivalent to unhandled failures.

#### Code example

```csharp
AppDomain.CurrentDomain.FirstChanceException += (_, args) =>
{
    Console.WriteLine(args.Exception.GetType().Name);
};
```

##### How this code relates to the answer

The callback can run for every thrown exception, including handled exceptions. Production use must be cautious because logging every first-chance exception can add major overhead, recursion, noise, and sensitive-data exposure.

---

### 🔵 20.8 **(S)** How do you preserve the stack trace when wrapping an exception?

#### Interview-ready answer

Create a new, more meaningful exception and pass the original exception as `InnerException`. This preserves the original exception object and stack trace while adding higher-level context.

#### Code example

```csharp
try
{
    await repository.SaveAsync(order, cancellationToken);
}
catch (DbException exception)
{
    throw new OrderPersistenceException(
        $"Failed to save order {order.Id}.",
        exception);
}
```

##### How this code relates to the answer

The wrapper communicates domain-level context. The original database exception remains available through `InnerException` with its original stack.

If rethrowing the same exception in the same catch, use `throw;`. To rethrow later while retaining stack information, use `ExceptionDispatchInfo.Capture(exception).Throw()`.

Avoid wrapping at every layer; wrap only when the new abstraction adds actionable context.

---

### 🔵 20.9 **(S)** What is the difference between `catch` and `catch when` in terms of observable behavior?

#### Interview-ready answer

A normal matching `catch` begins handling after the runtime unwinds to that handler. A `catch when` evaluates its filter during the search phase before unwinding. If the filter is false, that catch body is skipped and another handler may be selected.

This difference is observable through side effects, debugger behavior, locks, object lifetimes, and stack context. It is why filters are preferable for deciding whether to handle, but should remain side-effect free.

#### Code example

```csharp
catch (ServiceException exception)
    when (exception.ErrorCode == "TEMPORARY")
{
    Retry();
}
```

##### How this code relates to the answer

The body executes only for the selected error code. Other `ServiceException` instances are not caught-and-rethrown by this block; handler search continues directly.

---

### 🔵 20.10 **(L)** What's your team's exception policy?

#### Interview-ready answer

A practical team policy is:

1. Throw for exceptional inability to fulfill a contract, not routine branching.
2. Use specific built-in exceptions for argument and state errors.
3. Use result/Try patterns for expected business and parsing outcomes.
4. Catch only when the layer can recover, translate, add meaningful context, or perform boundary logging.
5. Preserve stack traces with `throw;`; wrap with `InnerException` only at abstraction boundaries.
6. Never swallow exceptions silently.
7. Keep `finally`/dispose paths idempotent and non-throwing where possible.
8. Pass and honor `CancellationToken`; do not treat expected cancellation as an error.
9. Do not catch fatal runtime exceptions indiscriminately.
10. Log once at the owning boundary with structured context, correlation IDs, and no secrets.
11. Define retry policy only for transient, idempotent operations, with limits and backoff.
12. Avoid `async void` except required event handlers; observe all tasks.
13. Map exceptions to stable external error contracts without leaking internals.
14. Monitor exception rates, first-chance hotspots, and swallowed/unobserved task failures.
15. Test failure paths, cleanup, cancellation, and partial side effects.

#### Boundary example

```csharp
try
{
    return await application.ExecuteAsync(request, cancellationToken);
}
catch (OperationCanceledException)
    when (cancellationToken.IsCancellationRequested)
{
    return Results.StatusCode(499);
}
catch (DomainValidationException exception)
{
    return Results.BadRequest(exception.Errors);
}
catch (Exception exception)
{
    logger.LogError(exception, "Unhandled request failure {RequestId}", requestId);
    return Results.Problem();
}
```

##### How this code relates to the answer

Expected cancellation and validation are translated deliberately. Unexpected failures are logged once at the application boundary and converted to a safe external response.

### Quick Revision

#### 30-second answer

Use exceptions for exceptional inability to fulfill a contract and results/Try patterns for expected outcomes. Rethrow with throw; and preserve InnerException when adding context. Filters decide handling before unwinding and should be pure. Cleanup exceptions can mask the original failure. Observe tasks and log unexpected failures once at the owning boundary.

---

## 21. Disposal & Resource Ownership

### 🔵 21.1 **(M)** What is `IDisposable`? What does `using` do?

#### Interview-ready answer

`IDisposable` defines deterministic cleanup through `Dispose()`. It is used for scarce or externally owned resources such as streams, database connections, OS handles, registrations, locks, and objects that own other disposables.

`using` compiles to `try/finally`-style cleanup and calls `Dispose` even when the body throws. It does not ask the GC to free managed memory immediately.

```csharp
using var stream = File.OpenRead(path);
Process(stream);
```

##### How this code relates to the answer

The stream is disposed when control leaves the scope, including exceptional exits. The variable itself remains a managed object; disposal releases the resource it owns.

---

### 🔵 21.2 **(S)** Difference between disposal and finalization?

#### Interview-ready answer

Disposal is explicit, deterministic, and runs on the caller's thread. It may clean up managed disposables and unmanaged resources.

Finalization is a nondeterministic GC safety net for objects that directly own unmanaged resources. It runs later on the finalizer thread, must not depend on other managed objects, delays reclamation, and should normally be avoided by using `SafeHandle`.

```csharp
resource.Dispose(); // Deterministic.
// Finalizer timing cannot be requested or predicted reliably.
```

#### Key distinction

The GC reclaims managed memory; it does not automatically call `Dispose`. A finalizer is not a substitute for deterministic ownership.

---

### 🔵 21.3 **(S)** What is `SafeHandle` and why is it preferred over a finalizer?

#### Interview-ready answer

`SafeHandle` is a framework base class that wraps an unmanaged handle and provides reliable finalization, idempotent release, and protection from handle-recycling races.

Prefer composition with a `SafeHandle` over writing a finalizer on every wrapper type. The finalization responsibility is isolated in a small, proven type, while the containing object usually needs only `Dispose`.

```csharp
sealed class NativeResource : IDisposable
{
    private readonly SafeFileHandle _handle;

    public NativeResource(SafeFileHandle handle) => _handle = handle;

    public void Dispose() => _handle.Dispose();
}
```

##### How this code relates to the answer

`SafeFileHandle` owns the native handle and supplies the finalization safety net. `NativeResource` delegates ownership instead of implementing its own finalizer.

---

### 🔵 21.4 **(S)** If a disposable is passed into a method, who owns it?
  - 🟣 How would you document the ownership?

#### Interview-ready answer

By default, the creator or caller retains ownership. A method borrowing a disposable should not dispose it unless the API explicitly transfers ownership.

Document ownership in XML docs and names, and make transfer unmistakable with a factory, constructor contract, or ownership option.

```csharp
/// <param name="stream">
/// A borrowed stream. This method does not dispose it.
/// </param>
static void ReadHeader(Stream stream) { }
```

For transferred ownership:

```csharp
/// <summary>Takes ownership of <paramref name="stream"/>.</summary>
public ArchiveReader(Stream stream) => _stream = stream;
```

#### Practical rule

Never make callers guess. State whether the callee borrows, shares, or takes ownership, and whether disposal is synchronous or asynchronous.

---

### 🔵 21.5 **(S)** What is `IAsyncDisposable` and when would you use it?

#### Interview-ready answer

`IAsyncDisposable` defines `ValueTask DisposeAsync()`. Use it when cleanup itself may require asynchronous I/O, such as flushing a network protocol, completing an async writer, or closing an asynchronous database resource without blocking a thread.

```csharp
await using var writer = await OpenWriterAsync(cancellationToken);
await writer.WriteAsync(data, cancellationToken);
```

##### How this code relates to the answer

`await using` awaits `DisposeAsync` when control leaves the scope. If a type can support meaningful synchronous and asynchronous cleanup, it may implement both `IDisposable` and `IAsyncDisposable`.

---

### 🔵 21.6 **(S)** What is the full `IDisposable` pattern?
  - 🟣 Why is `GC.SuppressFinalize` called in `Dispose`?

#### Interview-ready answer

For a non-sealed inheritable type that directly owns resources, the classic pattern has public non-virtual `Dispose()`, protected virtual `Dispose(bool)`, an idempotence guard, optional finalizer, and `GC.SuppressFinalize(this)`.

```csharp
public class ResourceOwner : IDisposable
{
    private bool _disposed;
    private SafeHandle? _handle;
    private Stream? _stream;

    public void Dispose()
    {
        Dispose(disposing: true);
        GC.SuppressFinalize(this);
    }

    protected virtual void Dispose(bool disposing)
    {
        if (_disposed) return;

        if (disposing)
        {
            _stream?.Dispose();
            _stream = null;
        }

        _handle?.Dispose();
        _handle = null;
        _disposed = true;
    }
}
```

##### How this code relates to the answer

The `disposing` branch may touch managed objects only during explicit disposal. `SuppressFinalize` tells the GC that cleanup already happened, avoiding unnecessary finalization and extra object lifetime. With `SafeHandle`, the containing type often needs no finalizer at all.

---

### 🔵 21.7 **(S)** What happens to a disposable inside an iterator when the consumer stops enumerating early?

#### Interview-ready answer

An iterator compiles to an enumerator state machine. `foreach` disposes that enumerator when iteration ends, including `break` and exceptions. Disposal runs the iterator's pending `finally` blocks, so a `using` inside the iterator disposes its resource.

```csharp
static IEnumerable<string> ReadLines(string path)
{
    using var reader = File.OpenText(path);
    while (reader.ReadLine() is { } line)
        yield return line;
}
```

##### How this code relates to the answer

Breaking out of a `foreach` disposes the iterator and therefore the reader. A consumer manually using `GetEnumerator()` must dispose it itself.

---

### 🔵 21.8 **(S)** What is object resurrection? When does it happen?

#### Interview-ready answer

Resurrection occurs when a finalizer makes an otherwise unreachable object reachable again, commonly by assigning `this` to a static field. The object survives that collection.

```csharp
~Resurrectable()
{
    LastInstance = this;
}
```

#### Why it is dangerous

The object is already in finalization, may contain disposed or invalid state, complicates GC reasoning, and normally finalizes only once unless re-registered with `GC.ReRegisterForFinalize`. Avoid it outside specialized runtime infrastructure.

---

### 🔵 21.9 **(L)** What's your rule for ownership of disposable resources?

#### Interview-ready answer

The code that creates or explicitly accepts ownership of a resource must dispose it exactly once. Borrowers never dispose it. Ownership transfer must be documented and visible in the API.

Team rules:

1. Prefer lexical ownership with `using` or `await using`.
2. A type disposes dependencies it owns, not dependencies merely injected or borrowed.
3. Factories document whether returned objects are caller-owned.
4. Containers dispose services according to their registered lifetime; callers do not manually dispose container-owned services.
5. Cleanup is idempotent and exceptions during cleanup are handled deliberately.
6. Long-lived registrations and subscriptions are resources and need unsubscription ownership.
7. Use `SafeHandle` for native handles.

### Quick Revision

#### 30-second answer

Creation or explicit transfer establishes disposal ownership; borrowers do not dispose. Using and await using provide deterministic cleanup. GC reclaims managed memory but does not call Dispose. Prefer SafeHandle for native handles and avoid custom finalizers where possible. Enumerator disposal runs iterator cleanup, including when enumeration ends early.

---

## 22. Async / Await

### 🔵 22.1 **(J)** What does `await` do?

#### Interview-ready answer

`await` observes an awaitable. If it is incomplete, the method records state, registers a continuation, and returns to its caller without blocking the current thread. When completion occurs, execution resumes and returns the result, throws cancellation, or rethrows the task's failure.

```csharp
string text = await httpClient.GetStringAsync(uri, cancellationToken);
```

##### How this code relates to the answer

While network I/O is pending, no thread must remain blocked for this method. The continuation resumes after completion.

---

### 🔵 22.2 **(M)** Does `async` create a thread?

#### Interview-ready answer

No. `async` enables compiler transformation into a state machine. An async method runs synchronously until it reaches an incomplete await. Async I/O normally relies on OS completion mechanisms, not a dedicated waiting thread.

`Task.Run` explicitly schedules work to the thread pool and is different from naturally asynchronous I/O.

---

### 🔵 22.3 **(S)** What is a synchronization context?
  - 🟣 What causes a sync-over-async deadlock?
  - 🟣 Does `ConfigureAwait(false)` fix it?
  - 🟣 What's the difference between a deadlock and thread-pool starvation?

#### Interview-ready answer

A `SynchronizationContext` controls where continuations are posted, commonly a UI thread or legacy request context.

A sync-over-async deadlock occurs when a context thread blocks on `.Result`/`.Wait()`, while the awaited continuation needs that same context thread.

```csharp
// Dangerous on a single-threaded context:
string value = GetValueAsync().Result;
```

`ConfigureAwait(false)` tells that await not to capture the current context. It can prevent this pattern inside general-purpose library code, but it is not a universal fix. The caller can still block, other awaits can capture, and application code may require its context. The primary fix is async all the way.

A deadlock is a dependency cycle with no participant able to proceed. Thread-pool starvation means work could proceed, but too many pool threads are blocked and available workers cannot service continuations promptly. Starvation may recover as the pool injects threads; a true deadlock does not.

---

### 🔵 22.4 **(S)** Why is `async void` dangerous?
  - 🟣 When is it acceptable?

#### Interview-ready answer

`async void` cannot be awaited, composed, canceled through its return value, or reliably observed for completion. Exceptions after an await are delivered to the synchronization context or unhandled-exception path rather than stored in a task.

It is acceptable primarily for event handlers whose delegate signature requires `void`.

```csharp
private async void Button_Click(object sender, EventArgs e)
{
    try { await SaveAsync(); }
    catch (Exception ex) { Report(ex); }
}
```

Use `Task` for all other asynchronous methods.

---

### 🔵 22.5 **(S)** What does `Task.WhenAll` throw if multiple tasks fail?
  - 🟣 How do you get all exceptions?

#### Interview-ready answer

The task returned by `WhenAll` faults after all supplied tasks finish. Awaiting it throws one of the underlying exceptions, while the combined task's `Exception` is an `AggregateException` containing all failures.

```csharp
Task all = Task.WhenAll(tasks);
try
{
    await all;
}
catch
{
    IReadOnlyCollection<Exception> failures =
        (IReadOnlyCollection<Exception>?)all.Exception?.Flatten().InnerExceptions
        ?? Array.Empty<Exception>();
}
```

##### How this code relates to the answer

Keep the combined task so its `Exception` can be inspected after catch. Individual task exceptions can also be inspected. Do not start tasks lazily inside the catch path.

---

### 🔵 22.6 **(S)** What is `ValueTask`? When should an API return it?
  - 🟣 What must callers do differently?
  - 🟣 What happens if it's awaited twice?

#### Interview-ready answer

`ValueTask` is a struct awaitable that can represent either a synchronously available result or an asynchronous operation. Return it only when synchronous completion is common and measurements show avoiding `Task` allocation matters.

Callers should normally await it once and immediately. They should not store it, await it multiple times, call `AsTask` repeatedly, or combine it with APIs expecting `Task` unless documented safe.

A `ValueTask` backed by a reusable `IValueTaskSource` may permit only one consumption; awaiting twice can throw or produce undefined/incorrect behavior. A `ValueTask` backed by a `Task` can be awaited repeatedly, but callers should not depend on the backing representation.

```csharp
ValueTask<int> operation = cache.GetCountAsync();
int count = await operation; // Consume once.
```

---

### 🔵 22.7 **(S)** How do you propagate cancellation correctly?
  - 🟣 What does "cooperative cancellation" mean?

#### Interview-ready answer

Accept a `CancellationToken`, pass it to every cancellable downstream operation, check it during CPU work, and preserve `OperationCanceledException` when cancellation was requested.

```csharp
static async Task ProcessAsync(
    CancellationToken cancellationToken)
{
    await repository.LoadAsync(cancellationToken);
    cancellationToken.ThrowIfCancellationRequested();
    await repository.SaveAsync(cancellationToken);
}
```

Cooperative cancellation means cancellation is a request, not forced thread termination. The operation observes the token, stops at a safe point, cleans up, and acknowledges cancellation.

Do not replace a caller token with `CancellationToken.None`, and distinguish timeout policy from caller cancellation when mapping errors.

---

### 🔵 22.8 **(S)** What is `IAsyncEnumerable<T>`?
  - 🟣 How does it differ from `Channel<T>`?
  - 🟣 How does it handle backpressure?

#### Interview-ready answer

`IAsyncEnumerable<T>` is a pull-based asynchronous stream consumed with `await foreach`. Each `MoveNextAsync` requests the next item.

`Channel<T>` is a producer-consumer coordination primitive with independent writers/readers, buffering, completion, multiple participants, and optional bounded capacity.

```csharp
await foreach (Order order in StreamOrdersAsync(token)
    .WithCancellation(token))
{
    await ProcessAsync(order, token);
}
```

Async enumeration naturally applies pull backpressure: the producer iterator advances only when the consumer asks for the next element. A bounded channel applies push backpressure by making writers wait or follow a configured full-mode policy when capacity is exhausted.

---

### 🔵 22.9 **(S)** A library method has `Task.Run` inside it. Is that a bug?

#### Interview-ready answer

Often yes for naturally asynchronous I/O. A library should call true async APIs directly rather than consuming a thread-pool thread to block on I/O.

`Task.Run` can be appropriate for explicitly offloading CPU-bound work when the API contract/policy owns that decision, but general libraries usually should expose synchronous CPU work and let application callers choose scheduling.

It can also be a temporary isolation technique around unavoidable blocking legacy code, with bounded concurrency and clear capacity planning.

---

### 🔵 22.10 **(S)** What does the async state machine look like at the IL level?

#### Interview-ready answer

The compiler generates a struct state machine implementing `IAsyncStateMachine`, with fields for state, an async method builder, captured parameters/locals, and awaiters. `MoveNext()` contains a state switch and resumes after each await. The original method initializes the builder/state machine and returns its task-like result.

If all awaits complete synchronously, the state machine may complete without suspension; otherwise it stores state and schedules a continuation.

#### Important nuance

A struct state machine is typical of optimized Release compilation; Debug and compiler implementations can differ. Synchronous completion does not guarantee the whole operation allocates nothing: tasks, delegates, and application code can still allocate. See [async implementation details](https://devblogs.microsoft.com/dotnet/how-async-await-really-works/).

---

### 🔵 22.11 **(S)** When is a task completed synchronously?

#### Interview-ready answer

A task is synchronously completed when the result is already available before the caller needs to suspend, such as a cache hit, `Task.FromResult`, an already completed I/O operation, or an async method with no incomplete await.

Awaiting an already completed task continues inline, subject to awaiter semantics, so code must avoid assuming an asynchronous yield. Use `Task.Yield` only when an intentional asynchronous boundary is required, not as a routine performance technique.

---

### 🔵 22.12 **(S)** What is an unobserved task exception?

#### Interview-ready answer

It is an exception from a faulted task whose result/exception was never awaited, waited, or inspected. When the task is later finalized, .NET can raise `TaskScheduler.UnobservedTaskException`.

Modern .NET generally does not terminate the process by default after this event, but the failure was still lost. Avoid fire-and-forget tasks; track and await them, or route them through an owned background-task service that observes and logs failures.

---

### 🔵 22.13 **(S)** How do you implement a timeout that composes with an external cancellation token?

#### Interview-ready answer

Create a timeout token and link it with the caller token, then pass the linked token to the operation. Dispose both token sources.

```csharp
using var timeoutCts = new CancellationTokenSource(timeout);
using var linkedCts = CancellationTokenSource.CreateLinkedTokenSource(
    callerToken,
    timeoutCts.Token);

await operation(linkedCts.Token);
```

##### How this code relates to the answer

Either caller cancellation or timeout requests cancellation. After catching cancellation, inspect which token triggered if the external contract distinguishes them. `Task.WaitAsync(timeout, callerToken)` times out the wait but may not cancel underlying work unless that work receives a token.

---

### 🔵 22.14 **(S)** What is the difference between `Task.Run` and an async I/O call?

#### Interview-ready answer

`Task.Run` schedules a delegate on a thread-pool thread, making it suitable for CPU-bound work or bounded isolation of blocking code.

A true async I/O call starts an OS/device operation and returns while no managed thread waits. Completion later schedules the continuation. Wrapping async I/O in `Task.Run` adds scheduling overhead without making it more asynchronous.

---

### 🔵 22.15 **(L)** What are your team's async conventions?

#### Interview-ready answer

1. Async all the way; no `.Result`, `.Wait()`, or `.GetAwaiter().GetResult()` in request/UI paths.
2. Async methods use the `Async` suffix except language-defined handlers.
3. Return `Task`/`Task<T>` by default; use `ValueTask` only after measurement.
4. Accept `CancellationToken` near the end and propagate it.
5. No `async void` except event handlers.
6. No unowned fire-and-forget work.
7. Library code avoids context assumptions and uses `ConfigureAwait(false)` where appropriate to its target framework/policy.
8. Use true async I/O; do not wrap it in `Task.Run`.
9. Bound concurrency and queues.
10. Observe all task failures and define timeout/cancellation semantics.
11. Avoid holding locks across awaits; use async coordination primitives.
12. Test synchronous completion, cancellation, timeout, and multiple failures.

---

### 🔵 22.16 **(A)** A legacy service can't be fully async. How do you prevent thread-pool starvation during a partial migration?

#### Interview-ready answer

Treat blocking operations as a scarce resource:

1. Keep new paths async end-to-end where possible.
2. Isolate unavoidable blocking calls behind a dedicated adapter.
3. Bound their concurrency with `SemaphoreSlim`, a bounded `Channel`, or dedicated workers.
4. Avoid one `Task.Run` per unbounded request.
5. Apply queue limits, timeouts, cancellation, and overload rejection.
6. Separate CPU pools/workers when necessary.
7. Instrument thread-pool queue length, available workers, request latency, blocked threads, and rejection rates.
8. Migrate highest-volume dependencies first.

```csharp
await _legacyGate.WaitAsync(cancellationToken);
try
{
    return await Task.Run(
        () => _legacyClient.Call(request),
        cancellationToken);
}
finally
{
    _legacyGate.Release();
}
```

##### How this code relates to the answer

The adapter still consumes a worker while the legacy call blocks, but concurrency is capped so thousands of requests cannot occupy the entire pool. A dedicated bounded worker queue is often safer for long-running blocking calls.

### Quick Revision

#### 30-second answer

Await suspends only for incomplete awaitables; async does not create a thread. Use true async I/O, propagate cancellation, and avoid sync-over-async. Observe all task failures and own background work. ValueTask normally has single-consumption semantics. Bound concurrency and distinguish canceling a wait from canceling underlying work.

---

## 23. Concurrency

### 🔵 23.1 **(J)** What is a race condition?

#### Interview-ready answer

A race condition occurs when correctness depends on the timing or interleaving of concurrent operations. Unsynchronized read-modify-write sequences can lose updates even when individual reads/writes are atomic.

```csharp
_counter++; // Read, add, write: not one atomic operation.
```

Use ownership, immutability, locks, atomic operations, or message passing to protect the complete invariant.

---

### 🔵 23.2 **(M)** What does `lock` guarantee?
  - 🟣 What does it not guarantee?
  - 🟣 What about visibility and ordering?

#### Interview-ready answer

`lock` provides mutual exclusion for code using the same lock object. Enter/exit also create memory-ordering effects so writes before release become visible to a later successful acquirer.

It does not protect code using another lock, make multi-object workflows automatically atomic, prevent deadlocks, guarantee fairness/FIFO ordering, permit `await` inside the critical section, or make returned mutable references safe after release.

```csharp
private readonly object _gate = new();

lock (_gate)
{
    _balance += amount;
    _version++;
}
```

##### How this code relates to the answer

Both related fields are updated under one shared lock, preserving the compound invariant for all callers that obey the same protocol.

---

### 🔵 23.3 **(S)** Difference between `lock`, `Monitor`, `SemaphoreSlim`, and `Interlocked`?
  - 🟣 When is `Interlocked` not enough?

#### Interview-ready answer

- `lock`: scoped, synchronous mutual exclusion; compiler syntax over monitor-style locking or modern `Lock` semantics.
- `Monitor`: lower-level enter/exit plus `Wait`, `Pulse`, timeouts, and conditional coordination.
- `SemaphoreSlim`: allows up to N entrants and supports `WaitAsync`; useful for throttling and async coordination.
- `Interlocked`: atomic operations on a single memory location, such as increment, exchange, and compare-exchange.

`Interlocked` is not enough when an invariant spans multiple fields/collections or requires a multi-step decision with side effects.

```csharp
// Atomic individually, not as one invariant:
if (_stock > 0)
{
    Interlocked.Decrement(ref _stock);
    ChargeCustomer();
}
```

Another thread can change stock between the check and decrement. Use a lock, CAS retry loop designed around one atomic state, or redesign ownership.

---

### 🔵 23.4 **(S)** What does `volatile` guarantee and not guarantee?

#### Interview-ready answer

`volatile` ensures reads/writes use volatile memory semantics, limiting certain compiler/CPU reorderings and improving visibility for that field.

It does not make compound operations atomic, protect related fields, provide mutual exclusion, guarantee freshness across an arbitrary protocol, or replace locks/Interlocked.

```csharp
private volatile bool _stopRequested;
```

This can support a simple polling flag, but `_counter++` remains non-atomic even if `_counter` is volatile.

---

### 🔵 23.5 **(S)** `ConcurrentDictionary` — is a check-then-act still safe?
  - 🟣 Why can `GetOrAdd`'s factory run twice?
  - 🟣 How do you make initialization exactly once?

#### Interview-ready answer

Separate `ContainsKey` then `TryAdd` is not one atomic operation. Use atomic dictionary APIs, but understand their boundaries.

`GetOrAdd` can invoke the factory outside internal locks to avoid executing arbitrary user code under a lock. Multiple callers may run the factory, while only one result is stored.

For exactly-once expensive initialization, store `Lazy<T>`:

```csharp
private readonly ConcurrentDictionary<string, Lazy<Resource>> _resources = new();

Resource resource = _resources.GetOrAdd(
    key,
    static k => new Lazy<Resource>(
        () => CreateResource(k),
        LazyThreadSafetyMode.ExecutionAndPublication)).Value;
```

##### How this code relates to the answer

Multiple `Lazy<Resource>` wrappers might be created, but only the winning wrapper is stored, and its value factory executes once. Decide whether failed initialization should remain cached or be removed for retry.

---

### 🔵 23.6 **(S)** What is a deadlock? How do you diagnose one from a thread dump?
  - 🟣 How do you prevent lock-ordering deadlocks?
  - 🟣 What about lock-free code?

#### Interview-ready answer

A deadlock is a cycle of waits where no participant can proceed. In a dump, inspect blocked thread stacks, owned monitors/locks, wait handles, task waits, and construct a wait-for graph to find cycles.

Prevent lock-order deadlocks by defining one global order, acquiring locks in that order, minimizing nested locks, avoiding calls to unknown code while locked, using timeouts diagnostically, and preferring single ownership/message passing.

Lock-free code avoids traditional lock cycles but is not automatically safe or faster. It risks livelock, starvation, ABA, difficult memory ordering, and reclamation problems. Use proven concurrent types/algorithms.

---

### 🔵 23.7 **(S)** How would you implement bounded concurrency across thousands of operations?
  - 🟣 How do you handle one failure without stopping the rest?
  - 🟣 How do you choose the limit?

#### Interview-ready answer

Use `Parallel.ForEachAsync`, a semaphore with careful task creation, or a bounded channel/worker pool. Do not create unbounded simultaneous operations.

```csharp
var failures = new ConcurrentBag<Exception>();

await Parallel.ForEachAsync(
    items,
    new ParallelOptions
    {
        MaxDegreeOfParallelism = limit,
        CancellationToken = token
    },
    async (item, ct) =>
    {
        try { await ProcessAsync(item, ct); }
        catch (OperationCanceledException) when (ct.IsCancellationRequested)
        {
            throw;
        }
        catch (Exception ex) { failures.Add(ex); }
    });
```

##### How this code relates to the answer

Concurrency is capped. Each operation records its failure, allowing others to continue. Define whether cancellation and fatal failures should stop the batch.

Choose the limit from downstream capacity, connection pool size, service quotas, CPU cores for CPU work, memory per operation, latency targets, and load tests. Make it configurable and instrument queue time and saturation.

---

### 🔵 23.8 **(S)** What's backpressure? How does a bounded `Channel<T>` provide it?

#### Interview-ready answer

Backpressure prevents producers from overwhelming slower consumers and exhausting memory. A bounded channel has finite capacity. When full, `WriteAsync` waits or applies the configured full policy such as drop-oldest/drop-write.

```csharp
Channel<Job> channel = Channel.CreateBounded<Job>(
    new BoundedChannelOptions(100)
    {
        FullMode = BoundedChannelFullMode.Wait
    });
```

##### How this code relates to the answer

When 100 queued jobs are pending, producers asynchronously wait, propagating pressure upstream instead of allocating an unbounded queue.

---

### 🔵 23.9 **(S)** What is the ABA problem?

#### Interview-ready answer

ABA occurs in compare-and-swap algorithms when a location changes from A to B and back to A. A thread sees A again and incorrectly assumes nothing changed, even though intervening state may have invalidated assumptions.

Mitigations include version/tag counters, immutable nodes with unique identity, hazard-pointer/epoch techniques, and proven framework algorithms rather than custom lock-free structures.

---

### 🔵 23.10 **(S)** What is `System.Threading.Lock` in modern C#?

#### Interview-ready answer

`System.Threading.Lock` is a modern mutual-exclusion primitive optimized for intra-process critical sections. Current C# recognizes it specially in a `lock` statement and uses its scope-based API.

```csharp
private readonly Lock _gate = new();

void Update()
{
    lock (_gate)
    {
        // Critical section.
    }
}
```

It is thread-owned and reentrant, and it must not be held across `await`. Prefer it for new synchronous locks on supported target frameworks; do not cast it to `object` for locking.

---

### 🔵 23.11 **(S)** How would you implement per-key serialization while allowing parallelism across keys?

#### Interview-ready answer

Use a keyed lock/semaphore so the same key is serialized while different keys proceed concurrently. Manage entry lifetime carefully to avoid an ever-growing dictionary and removal races.

```csharp
private readonly ConcurrentDictionary<string, SemaphoreSlim> _gates = new();

async Task RunAsync(string key, Func<Task> action)
{
    SemaphoreSlim gate = _gates.GetOrAdd(key, _ => new SemaphoreSlim(1, 1));
    await gate.WaitAsync();
    try { await action(); }
    finally { gate.Release(); }
}
```

##### How this code relates to the answer

This demonstrates serialization but intentionally omits safe gate eviction. Production code should use a tested keyed-lock library, reference-counted entries, striped locks for bounded memory, or partitioned channels.

---

### 🔵 23.12 **(S)** What is a `SemaphoreSlim` leak? How would you detect one?

#### Interview-ready answer

A semaphore leak occurs when a successful `Wait`/`WaitAsync` is not matched by `Release`, usually because an exception, cancellation, or early return bypasses release. Capacity shrinks until callers wait forever.

Always release in `finally` only after successful acquisition.

```csharp
await semaphore.WaitAsync(token);
try { await WorkAsync(token); }
finally { semaphore.Release(); }
```

Detect it through growing wait duration/count, falling throughput, tasks blocked in `WaitAsync`, dumps showing many waiters, and metrics comparing successful acquisitions to releases. Do not release when acquisition itself was canceled.

---

### 🔵 23.13 **(L)** How would you document a type as thread-safe vs thread-compatible?

#### Interview-ready answer

Document:

- Whether all public members are safe concurrently.
- Whether only concurrent reads are safe.
- Which operations are atomic.
- Whether compound operations require external synchronization.
- Callback/event invocation context.
- Enumeration consistency and snapshot behavior.
- Disposal concurrency rules.
- Memory-visibility/publication guarantees.
- Required lock object or ownership protocol.

“Thread-safe” means the documented concurrent operations preserve invariants internally. “Thread-compatible” means separate instances or externally synchronized access are safe, but concurrent access to one mutable instance is not.

---

### 🔵 23.14 **(A)** How would you architect to minimize shared mutable state?

#### Interview-ready answer

1. Prefer immutable values and snapshots.
2. Give mutable state one owner.
3. Communicate through messages/channels rather than shared objects.
4. Partition state by key/tenant to enable independent processing.
5. Keep request state scoped and avoid mutable statics/singletons.
6. Use pure functions for transformations.
7. Store durable coordination in transactional systems with concurrency control.
8. Publish copies/read-only views, not mutable internals.
9. Make caches explicitly concurrent and bounded.
10. Use idempotency and versioning at distributed boundaries.

This reduces the number of synchronization points and makes races easier to reason about and test.

### Quick Revision

#### 30-second answer

Protect complete invariants, not only individual reads/writes. Locks provide exclusion and ordering; volatile is not a compound-operation lock. Interlocked works on atomic locations. SemaphoreSlim supports async admission and every successful wait needs release. Bound queues, preserve cancellation, and use partitioned ownership when per-key ordering matters.

---

## 24. Memory & GC

### 🔵 24.1 **(M)** What are GC generations? What is the LOH?

#### Interview-ready answer

The GC groups objects by survival age: generation 0 for new short-lived objects, generation 1 as a buffer, and generation 2 for long-lived objects. Younger collections are usually more frequent and cheaper.

The large object heap stores large allocations, generally objects around 85,000 bytes or larger. LOH objects are collected with generation 2 and are costly to allocate/compact; repeated large temporary allocations can cause pauses and fragmentation.

---

### 🔵 24.2 **(S)** What are GC roots?

#### Interview-ready answer

GC roots are starting references the collector treats as live, such as thread stacks/registers, static fields, GC handles, finalization infrastructure, and runtime-managed references. Any object reachable from a root is retained.

A managed “leak” is usually an object still reachable from an unintended root, not memory the GC forgot to reclaim.

---

### 🔵 24.3 **(S)** How would you find a memory leak from a dump?
  - 🟣 How do you distinguish a leak from allocation pressure?
  - 🟣 How would you find the GC root path?

#### Interview-ready answer

Capture comparable dumps after warm-up and under repeatable load. Compare type counts/sizes and generations, identify types that grow and do not return after full GC, inspect dominators, then trace `gcroot` paths to retaining statics, events, timers, caches, tasks, handles, or native wrappers.

A leak shows retained live-set growth across cycles. Allocation pressure shows high allocation rate/GC frequency but the post-GC live set remains roughly stable.

Use tools such as `dotnet-dump`, `dotnet-gcdump`, PerfView, Visual Studio profiler, or a commercial memory profiler. In SOS, commands such as `dumpheap -stat` and `gcroot` help identify retention.

---

### 🔵 24.4 **(S)** Difference between workstation and server GC?
  - 🟣 What workload does each suit?

#### Interview-ready answer

Workstation GC is optimized for interactive/client responsiveness and typically uses fewer resources. Server GC uses multiple heaps and dedicated GC threads, targeting high throughput and scalability on multi-core server workloads, with higher memory usage.

Choose based on deployment and measurements. Server GC usually suits high-throughput services with sufficient cores/memory; workstation GC often suits desktop, smaller, or density-sensitive processes. Container CPU/memory limits can change the result.

---

### 🔵 24.5 **(S)** What is `stackalloc`? When is it unsafe?

#### Interview-ready answer

`stackalloc` allocates a fixed-size block in the current stack frame, commonly exposed as `Span<T>`. It avoids a managed heap allocation and is automatically reclaimed on return.

```csharp
Span<byte> buffer = stackalloc byte[256];
```

It is unsafe when sizes are unbounded or attacker-controlled because stack space is limited and failure can cause `StackOverflowException`. Stack data cannot escape the method or cross `await`/`yield`. Use a small threshold and rent larger buffers.

---

### 🔵 24.6 **(S)** What is `ArrayPool<T>`? What's the reset requirement?

#### Interview-ready answer

`ArrayPool<T>` rents reusable arrays to reduce frequent large allocations and GC pressure. The returned array may be larger than requested and may contain previous data.

```csharp
byte[] buffer = ArrayPool<byte>.Shared.Rent(size);
try
{
    Use(buffer.AsSpan(0, size));
}
finally
{
    System.Security.Cryptography.CryptographicOperations.ZeroMemory(buffer);
    ArrayPool<byte>.Shared.Return(buffer, clearArray: true);
}
```

Clear sensitive data before/when returning. For reference-containing arrays, clear used slots to avoid retaining object graphs. Never use the array after return, never return twice, and return it from `finally`.

See [ArrayPool return/clearing semantics](https://learn.microsoft.com/en-us/dotnet/api/system.buffers.arraypool-1.return?view=net-10.0).

---

### 🔵 24.7 **(S)** What are hidden allocations in C#? Where do they come from?
  - LINQ, closures, boxing, string interpolation, `params object[]`

#### Interview-ready answer

Hidden allocations include:

- LINQ iterator/delegate objects, buffering from `OrderBy`/`GroupBy`/materialization.
- Closure display objects and delegates for capturing lambdas.
- Boxing value types to `object` or interfaces.
- Temporary strings/formatting arrays from inappropriate interpolation APIs.
- Arrays created by expanded `params object[]`, plus boxed value arguments.
- Async/iterator state machines when they suspend or escape.
- Enumerator boxing through interface-typed enumeration.
- Regex, reflection, exceptions, and collection growth.

Detect them with allocation profiling, BenchmarkDotNet memory diagnostics, ETW/EventPipe, and generated-code inspection. Optimize only measured hot paths.

---

### 🔵 24.8 **(S)** What's a defensive copy and how does it hurt performance?

#### Interview-ready answer

A defensive copy is a compiler-created struct copy used to preserve readonly semantics. Calling a non-readonly member through an `in` parameter, readonly field, or readonly receiver can copy the struct before invocation.

In a hot loop, large repeated copies increase memory traffic without appearing as GC allocations. Use readonly structs/read-only members, pass small structs by value, and inspect IL/JIT assembly plus benchmarks.

---

### 🔵 24.9 **(S)** What is `ref return`? When is it valid?

#### Interview-ready answer

A ref return returns an alias to existing storage rather than a copy. The caller can hold it as `ref` and, unless readonly, mutate the original location.

```csharp
static ref int Find(int[] values, int index)
{
    return ref values[index];
}

ref int item = ref Find(values, 0);
item = 42;
```

##### How this code relates to the answer

`item` aliases `values[0]`, so assignment updates the array.

A ref may point only to storage whose lifetime safely outlives the returned reference, such as an array element, field, or incoming ref. It cannot return a normal local or temporary. Collection mutation that relocates storage can invalidate assumptions; follow ref-safety rules.

---

### 🔵 24.10 **(S)** What is the interaction between finalizers, the finalization queue, and shutdown?

#### Interview-ready answer

Finalizable objects are registered for finalization. When unreachable, they are moved to a ready-for-finalization queue and retained until the finalizer thread runs them; memory is reclaimed only in a later collection.

This adds lifetime and GC cost. Finalizer order is not reliable, other managed objects may already be finalized, and process shutdown/fail-fast does not guarantee every finalizer completes. Finalizers must be short, nonblocking, exception-safe, and limited to unmanaged cleanup, preferably delegated to `SafeHandle`.

---

### 🔵 24.11 **(S)** How would you reduce GC pauses in a latency-sensitive service?

#### Interview-ready answer

1. Measure allocation rate, pause duration, heap sizes, promotion, LOH growth, and pinned objects.
2. Remove high-volume temporary allocations in hot paths.
3. Pool large buffers with strict ownership/reset rules.
4. Bound queues, caches, batches, and concurrency.
5. Avoid retaining request graphs in statics/events/tasks.
6. Reduce LOH churn and reuse large buffers.
7. Avoid excessive pinning and long-lived fragmentation.
8. Use spans and streaming to avoid copies/materialization where justified.
9. Choose workstation/server GC and latency mode from workload tests.
10. Size containers with GC heap hard limits/resources in mind.
11. Avoid manual `GC.Collect` except narrowly justified scenarios.
12. Separate large batch/background workloads from latency-critical paths when necessary.

Optimize the live set and allocation rate before tuning GC knobs.

### Quick Revision

#### 30-second answer

GC follows reachability from roots. High allocation churn differs from retained live-set growth. LOH, pins, pools, queues, and container limits all affect latency and memory. Stackalloc must be small and bounded. Pooled buffers require valid-length tracking, explicit ownership, and sensitive-data wiping. Defensive copies add memory traffic without necessarily allocating.

---

## 25. Performance & Benchmarking

### 🔵 25.1 **(M)** Difference between benchmarking and profiling?

#### Interview-ready answer

**Benchmarking** measures and compares a defined operation under controlled, repeatable conditions. It answers questions such as, “Is implementation B faster or less allocation-heavy than implementation A?”

**Profiling** observes a running workload and attributes CPU time, allocations, lock contention, I/O, exceptions, or other costs to code paths. It answers, “Where is the application spending resources, and why?”

Use profiling to find the real bottleneck, then benchmarking to evaluate candidate fixes in isolation. Finally, validate the fix under representative end-to-end load.

```csharp
[MemoryDiagnoser]
public class ParsingBenchmarks
{
    private readonly string _text = "12345";

    [Benchmark(Baseline = true)]
    public int Parse() => int.Parse(_text);

    [Benchmark]
    public bool TryParse() => int.TryParse(_text, out _);
}
```

##### How this code relates to the answer

A benchmark framework performs warm-up, repeated measurements, and statistical reporting for a targeted operation. A production profiler would instead reveal whether parsing is significant in the real service at all.

---

### 🔵 25.2 **(S)** Why can a microbenchmark mislead?
  - 🟣 What about JIT warm-up?
  - 🟣 What about GC pressure?

#### Interview-ready answer

A microbenchmark can remove the conditions that dominate production: realistic data distribution, cache misses, contention, I/O, batching, branch predictability, tiered compilation, downstream limits, and object lifetime. The JIT may also eliminate unused work or optimize constants more aggressively than in the real application.

**JIT warm-up:** Early invocations include compilation and tiering costs. Measure steady state separately from cold start. Use a benchmark framework rather than a stopwatch loop.

**GC pressure:** Allocation rate, survival, promotion, LOH use, and concurrent workload determine GC impact. A tiny isolated benchmark may collect objects cheaply, while production retains them or has many simultaneous allocators.

```csharp
[Benchmark]
public int Misleading()
{
    int result = ExpensivePureCalculation(42);
    return result; // Consume results so work cannot be removed.
}
```

Run multiple parameter sizes and data shapes, inspect allocated bytes, and validate with load tests and production telemetry.

---

### 🔵 25.3 **(S)** When would you use `dotnet-counters` vs `dotnet-trace` vs a dump?

#### Interview-ready answer

- `dotnet-counters`: low-overhead, first-level live health monitoring. Use it for CPU, allocation rate, GC, exception rate, thread-pool queueing, and request counters.
- `dotnet-trace`: time-correlated EventPipe traces and sampled call stacks. Use it to attribute CPU, GC, contention, tasks, and runtime events to code paths.
- Dump: point-in-time process state. Use it for crashes, hangs/deadlocks, retained-memory investigation, thread stacks, object graphs, and GC-root analysis.

A practical sequence is counters to identify the symptom, trace to explain time-based behavior, and dump when exact retained state or blocked threads are required.

---

### 🔵 25.4 **(S)** What's an allocation profile? What does it tell you that a CPU profile doesn't?

#### Interview-ready answer

An allocation profile reports which types and call stacks allocate, the number and size of allocations, and sometimes survival/retention information.

A CPU profile shows where execution time is sampled or instrumented. Cheap allocations may consume little immediate CPU yet create later GC work, promotion, memory growth, and latency pauses. Conversely, a CPU hotspot may allocate nothing.

Use both views: allocation stacks explain heap pressure; CPU stacks explain compute cost.

---

### 🔵 25.5 **(S)** How would you find and fix hidden allocations in a hot loop?

#### Interview-ready answer

1. Reproduce the hot path in Release mode.
2. Capture an allocation profile or benchmark with memory diagnostics.
3. Group allocations by type and allocation stack.
4. Inspect common sources: closures, LINQ iterators/buffering, boxing, interface enumeration, interpolation, `params` arrays, exceptions, and collection growth.
5. Change one cause at a time.
6. Re-benchmark and validate under realistic load.

```csharp
// Before: capturing lambda and LINQ iterator.
int total = values.Where(x => x > threshold).Sum();

// After: fused loop.
int total = 0;
foreach (int value in values)
{
    if (value > threshold)
        total += value;
}
```

##### How this code relates to the answer

The loop can remove iterator/delegate overhead in a measured hot path. It should not replace clear LINQ everywhere without evidence.

---

### 🔵 25.6 **(S)** A benchmark shows a 5× speedup but production shows none. How do you explain it?

#### Interview-ready answer

The optimized operation may not dominate production according to Amdahl's law. Production may be limited by network/database latency, locks, queueing, cache misses, connection pools, GC, or downstream throttling. The benchmark data size, CPU, runtime configuration, JIT state, and concurrency can also differ.

Verify:

- Percentage of end-to-end time attributable to the optimized method.
- Whether the new code path is actually deployed and exercised.
- P50/P95/P99 rather than only mean latency.
- Throughput and saturation under concurrency.
- Allocation survival and GC impact.
- SQL, I/O, retries, and dependency time.
- Hardware, container limits, and runtime settings.

---

### 🔵 25.7 **(S)** When is object pooling a net loss?

#### Interview-ready answer

Pooling loses when objects are cheap and short-lived, allocation is already efficient, reset/validation is expensive, pooled objects retain large graphs or oversized buffers, contention occurs on the pool, or ownership errors cause leaks/use-after-return.

Pooling also lengthens object lifetimes and can increase memory footprint. Use it for expensive, frequently reused objects or large buffers only after measurement. Define maximum retained size, reset sensitive state, and instrument hit/miss/drop rates.

---

### 🔵 25.8 **(L)** How would you design a performance regression gate for CI that isn't flaky?

#### Interview-ready answer

1. Run dedicated Release benchmarks on controlled, stable agents.
2. Pin SDK/runtime, CPU governor, architecture, and benchmark configuration.
3. Include warm-up and multiple launches.
4. Compare against a versioned baseline using confidence intervals or conservative percentage thresholds, not one timing.
5. Gate only stable, business-critical benchmarks.
6. Separate hard gates for allocations/code size from noisier latency alerts.
7. Re-run suspicious results and retain raw artifacts.
8. Track trends over commits.
9. Add representative load/end-to-end tests for queueing and dependencies.
10. Require human review for borderline regressions rather than automatically tuning thresholds upward.

---

### 🔵 25.9 **(A)** A service is fast in benchmarks but slow under load. What would you investigate?

#### Interview-ready answer

Investigate saturation and queueing first:

- CPU utilization, run queue, throttling, and container limits.
- Thread-pool starvation and blocking sync-over-async.
- Lock/semaphore contention and hot keys.
- Connection pools, socket limits, database pools, and downstream quotas.
- GC allocation rate, pauses, LOH, and retained live set.
- Unbounded queues, missing backpressure, and excessive concurrency.
- Database plans, N+1 queries, retries, timeouts, and network latency.
- Tail latency, coordinated omission, and uneven request mix.
- Cache hit rate, eviction, and stampedes.
- Logging/telemetry volume and synchronous sinks.

Correlate counters, distributed traces, profiles, and dependency telemetry over the same time window. A fast isolated operation can still be slow when callers wait for capacity.

### Quick Revision

#### 30-second answer

Profile to locate real costs, benchmark candidate fixes, and validate end-to-end under representative load. Control warm-up, inputs, contention, result consumption, and allocation survival. Microbenchmark speedups do not imply request speedups. Use stable CI agents and conservative statistical gates, with separate allocation thresholds and production tail-latency evidence.

---

## 26. Reflection, Source Generation & AOT

### 🔵 26.1 **(M)** What is reflection? What's the cost?

#### Interview-ready answer

Reflection inspects assemblies, types, members, and attributes at runtime and can dynamically construct or invoke them.

Costs include metadata discovery, lookup, binder/conversion work, invocation overhead, boxing/object arrays, and metadata caching. Repeated reflective invocation is much slower than direct or compiled calls. Cache discovered metadata/delegates, but do not optimize one-time startup reflection without evidence.

```csharp
MethodInfo method = typeof(Handler).GetMethod(nameof(Handler.Run))!;
method.Invoke(handler, [request]);
```

##### How this code relates to the answer

Member lookup and `Invoke` occur dynamically. A cached strongly typed delegate avoids repeated binder/invocation overhead when the operation is hot.

---

### 🔵 26.2 **(S)** Difference between reflection and source generation?

#### Interview-ready answer

Reflection discovers and invokes metadata at runtime, offering flexibility for types not known at build time.

Source generation analyzes compile-time inputs and emits ordinary C# into the compilation. It moves work to build time, improves startup/throughput, exposes generated code to static checking, and is more trimming/AOT friendly. Its trade-offs are build complexity, generated-code size, diagnostics, and reduced runtime dynamism.

Use source generation when the relevant type set is known at compile time and production cost or AOT compatibility matters.

---

### 🔵 26.3 **(S)** What is trimming? Why does it break reflection?
  - 🟣 How do you fix it?

#### Interview-ready answer

Trimming removes code the linker cannot prove is reachable. Reflection can compute type/member names dynamically, so the trimmer may remove members that appear unused statically but are requested at runtime.

Fixes, in preferred order:

1. Replace dynamic discovery with statically visible code or source generation.
2. Use analyzable reflection patterns.
3. Annotate data flow with `[DynamicallyAccessedMembers]`.
4. Mark unavoidable dynamic regions with `[RequiresUnreferencedCode]` and contain them.
5. Use linker descriptors only when annotations cannot express the requirement.
6. Run trim analysis and publish/integration tests.

Do not suppress warnings without proving the preserved-member contract.

---

### 🔵 26.4 **(S)** What is Native AOT? What constraints does it impose?

#### Interview-ready answer

Native AOT compiles a .NET application to native code ahead of time, improving startup and often deployment footprint/predictability by removing runtime JIT dependence.

Constraints include limited or unavailable runtime code generation, stricter reflection/trimming requirements, closed-world assumptions, larger sensitivity to generic/code-size expansion, platform-specific binaries, and dependencies that may rely on dynamic assembly loading, Reflection.Emit, proxies, or unsupported marshalling patterns.

Validate the full publish output, not only a normal JIT build.

---

### 🔵 26.5 **(S)** What is `[DynamicallyAccessedMembers]` and when would you use it?

#### Interview-ready answer

`[DynamicallyAccessedMembers]` tells the trimmer which member categories must be preserved on a `Type` value or annotated generic flow.

```csharp
static void Create(
    [DynamicallyAccessedMembers(
        DynamicallyAccessedMemberTypes.PublicParameterlessConstructor)]
    Type type)
{
    Activator.CreateInstance(type);
}
```

##### How this code relates to the answer

The annotation states that every `Type` reaching this parameter must retain a public parameterless constructor. Callers receive warnings when they cannot satisfy that contract.

Use it to propagate precise reflection requirements, not as a blanket “preserve everything” workaround.

---

### 🔵 26.6 **(S)** What is the difference between trimming, single-file publishing, and Native AOT?

#### Interview-ready answer

- **Trimming:** removes statically unused IL and metadata to reduce deployment size.
- **Single-file publishing:** bundles application files for deployment convenience; it does not inherently remove the runtime or compile everything natively.
- **Native AOT:** ahead-of-time compiles the closed application to a platform-native executable without relying on JIT for normal execution.

They are independent but composable publishing dimensions. Each has different compatibility concerns, so measure size/startup and test deployment/runtime behavior separately.

---

### 🔵 26.7 **(S)** When would you use `dynamic` vs reflection vs expression trees vs source generation?

#### Interview-ready answer

- `dynamic`: concise runtime binding for naturally dynamic objects, COM, or dynamic-language interop.
- Reflection: runtime metadata discovery and invocation when types/members are not known at compile time.
- Expression trees: inspectable/transformable representation of a restricted code expression, often for LINQ providers and rule composition.
- Source generation: compile-time known shapes requiring fast, analyzable, trimming/AOT-friendly code.

Prefer static types first. Choose the least dynamic mechanism that satisfies the requirement.

---

### 🔵 26.8 **(A)** A migration to Native AOT would cut cold-start but break dependencies. How would you evaluate and sequence it?

#### Interview-ready answer

1. Quantify cold-start business value and deployment constraints.
2. Inventory dynamic features and dependencies using AOT/trim analyzers.
3. Publish a small representative application with `PublishAot` early.
4. Classify blockers: replace, upgrade, configure, isolate, or accept.
5. Introduce source-generated serialization/configuration/DI paths.
6. Put reflection behind annotated adapters and test all discovered types.
7. Split plugin/dynamic components into a separate process if necessary.
8. Add AOT builds and smoke tests to CI.
9. Compare startup, RSS, throughput, binary size, build duration, diagnostics, and operational support.
10. Roll out to one compatible workload before broad migration.
11. Keep a JIT deployment option until dependency and observability risks are resolved.

Do not trade a measured cold-start gain for unsupported runtime behavior or unmaintainable preservation rules.

---

### 🔵 26.9 **(S)** How do Roslyn analyzers change a codebase?

#### Interview-ready answer

Roslyn analyzers inspect syntax and semantic models during IDE/build and emit diagnostics; code fixes can automate safe transformations. They turn conventions and architectural rules into continuous feedback.

They can improve nullability, API design, security, performance, and migration consistency, but poor analyzers create noise, slow builds, and encourage blanket suppression.

Adopt them with versioned configuration, severity baselines, generated-code policy, measurable false-positive rate, and CI enforcement for new violations.

### Quick Revision

#### 30-second answer

Reflection trades runtime flexibility for lookup/invocation and preservation complexity. Source generation moves known-shape work to build time. Trimming removes unproven code; Native AOT also restricts runtime generation. Use precise annotations and test actual published artifacts. Single-file packaging is a separate deployment dimension, not automatic trimming or AOT.

---

## 27. Expression Trees & Dynamic

### 🔵 27.1 **(M)** What is an expression tree? When would you use one?

#### Interview-ready answer

An expression tree is an immutable object graph representing code as data, such as parameters, constants, member access, calls, and operators.

Use it when another component must inspect, translate, rewrite, cache, or compile a caller-supplied expression, such as LINQ providers, dynamic query builders, mapping, and rule engines.

```csharp
Expression<Func<Order, bool>> predicate =
    order => order.Total > 100;
```

##### How this code relates to the answer

The compiler builds nodes describing the comparison rather than only emitting an executable callback. A provider can inspect `Total`, `>`, and `100`.

---

### 🔵 27.2 **(S)** How does an expression tree differ from a delegate?

#### Interview-ready answer

A delegate is executable behavior referencing a method and optional target. An expression tree is inspectable data representing supported code structure.

A tree can be translated or compiled into a delegate, but compilation has cost and not every C# construct can be represented. A delegate does not expose its body for translation.

```csharp
Func<Order, bool> executable = order => order.Total > 100;
Expression<Func<Order, bool>> inspectable = order => order.Total > 100;
```

---

### 🔵 27.3 **(S)** When does `dynamic` bind — compile time or runtime? What's the cost?

#### Interview-ready answer

The compiler records a dynamic call site, but member/operator overload binding occurs at runtime based on actual operand types. Successful rules are cached at the call site.

Costs include initial binder work, call-site objects/caches, indirect dispatch, possible boxing/conversions, and errors moving from compile time to runtime. Repeated stable calls can benefit from caching but remain less analyzable than static calls.

```csharp
dynamic value = GetValue();
var result = value.Calculate(); // Bound at runtime.
```

---

### 🔵 27.4 **(S)** How does a LINQ provider consume an expression tree?

#### Interview-ready answer

`IQueryable<T>` holds an expression and a provider. Query operators build a new immutable expression tree. On enumeration or a terminal operation, the provider visits the tree, validates supported nodes, parameterizes values, translates it to its target language/execution plan, executes it, and materializes results.

Arbitrary helper method bodies are not automatically visible to the provider, so unsupported nodes can fail translation.

---

### 🔵 27.5 **(S)** When is `dynamic` a design smell?

#### Interview-ready answer

It is a smell when used to avoid defining a stable contract, hide heterogeneous data, bypass generic/interface design, silence type errors, or spread runtime binding throughout core domain code.

It is reasonable at a narrow dynamic boundary such as COM, scripting, JSON-like dynamic objects, or a framework adapter. Validate and convert into static domain types immediately.

---

### 🔵 27.6 **(L)** What's your rule for `dynamic` in a codebase?

#### Interview-ready answer

`dynamic` is allowed only at an explicit boundary where runtime shape is inherent and the benefit outweighs lost static safety. Keep it in a small adapter, validate all required members/types, convert to static models, test failure cases, and do not expose `dynamic` across service or domain APIs.

New uses require code-review justification and performance/AOT review when applicable.

### Quick Revision

#### 30-second answer

Delegates execute behavior; expression trees describe supported code as data. Providers inspect and translate trees rather than arbitrary method bodies. Dynamic binds at runtime with cached rules and moves errors out of compile time. Keep runtime shape handling in a narrow adapter and convert to static contracts.

---

## 28. Interop & Unsafe

### 🔵 28.1 **(M)** What is P/Invoke? What is marshalling?

#### Interview-ready answer

P/Invoke lets managed .NET code call exported functions in unmanaged native libraries. The managed declaration describes the library, entry point, calling convention, character encoding, error behavior, and parameter types.

Marshalling converts data between managed and native representations, including strings, arrays, structs, booleans, callbacks, and ownership conventions.

```csharp
using System.Runtime.InteropServices;

internal static partial class NativeMethods
{
    // Native ABI: int process_data(const unsigned char* data, size_t length);
    [LibraryImport("native", EntryPoint = "process_data")]
    internal static unsafe partial int ProcessData(byte* data, nuint length);
}

internal static class NativeProcessor
{
    internal static unsafe int Process(ReadOnlySpan<byte> data)
    {
        fixed (byte* pointer = data)
            return NativeMethods.ProcessData(pointer, (nuint)data.Length);
    }
}
```

##### How this code relates to the answer

The generated interop stub locates the native function and adapts the managed argument to the declared native ABI. The signature must exactly match the native contract.

#### Important nuance

Enable unsafe compilation for this example. The native function must accept null with length zero, must not retain the pointer, and must match calling convention and integer widths. A byte span is not a string; string-marshalling settings do not supply its length or automatically marshal an arbitrary span parameter.

See [source-generated P/Invoke](https://learn.microsoft.com/en-us/dotnet/standard/native-interop/pinvoke-source-generation).

---

### 🔵 28.2 **(S)** What is pinning? When is it needed?

#### Interview-ready answer

Pinning prevents the GC from relocating a managed object while native code holds its address. It is needed when passing a pointer to managed memory for the duration of a native call or asynchronous native operation.

```csharp
fixed (byte* pointer = buffer)
{
    NativeProcess(pointer, buffer.Length);
}
```

##### How this code relates to the answer

The array cannot move while `pointer` is used. Pins should be short-lived because long-lived pins fragment the managed heap and constrain compaction. For long native operations, consider unmanaged memory or pinned-object-heap strategies.

---

### 🔵 28.3 **(S)** What is `unsafe` code? When is it justified?

#### Interview-ready answer

`unsafe` code permits pointers, pointer arithmetic, fixed buffers, and operations outside normal CLR memory-safety verification.

It is justified for carefully measured low-level interop, codecs, parsers, memory-mapped/native structures, SIMD/runtime infrastructure, or algorithms impossible or materially slower with safe spans and marshalling.

Prefer `Span<T>`, `MemoryMarshal`, `SafeHandle`, and source-generated interop first. Unsafe code does not mean unmanaged execution; it means the compiler allows unsafe constructs.

---

### 🔵 28.4 **(S)** What is the cost of marshalling across the managed/unmanaged boundary?

#### Interview-ready answer

Costs can include transition/stub overhead, validation, encoding conversion, copying, allocation, pinning, layout transformation, callback thunking, and error-code conversion. Complex non-blittable structures and many tiny calls are especially expensive.

Reduce cost by batching calls, using blittable layouts when correct, reusing buffers, selecting explicit encodings, using source-generated `[LibraryImport]`, and defining clear ownership. Measure because native work may dwarf transition cost for coarse operations.

---

### 🔵 28.5 **(S)** How would you isolate unsafe code in a codebase?

#### Interview-ready answer

Put unsafe/interop code in a small dedicated assembly or internal module with a safe typed facade. Keep pointer lifetimes local, validate lengths and ranges before entry, use `SafeHandle` for ownership, centralize native signatures, and test boundary conditions under sanitizers/native diagnostics where available.

Do not leak raw pointers or `IntPtr` through domain APIs. Add platform-specific integration tests and document ABI, encoding, threading, callback, and ownership requirements.

---

### 🔵 28.6 **(L)** What rules would you set for unsafe code?

#### Interview-ready answer

1. Unsafe code requires a measured or unavoidable interop justification.
2. Constrain it to reviewed files/projects and expose a safe facade.
3. Prefer `LibraryImport`, `SafeHandle`, spans, and explicit layouts.
4. No unbounded pointer arithmetic or unchecked lengths from callers.
5. Pin for the shortest possible duration.
6. Document native ownership, allocator pairing, lifetime, encoding, calling convention, and thread affinity.
7. Add fuzz, boundary, architecture, and platform tests.
8. Treat warnings and analyzer findings as errors.
9. Benchmark the boundary and batch chatty calls.
10. Require security review for external/untrusted native libraries.
11. Ensure native failures cannot corrupt managed ownership or expose secrets.
12. Maintain a fallback or deployment check for missing/incompatible libraries.

### Quick Revision

#### 30-second answer

Interop must match the native ABI, encoding, lengths, and ownership exactly. Pin managed memory only while native code uses its address. Prefer generated interop and safe typed facades. Unsafe permits pointers but does not remove the managed runtime. Isolate and test boundary conditions, and never let native code retain a borrowed pointer accidentally.

---

## 29. Time

### 🔵 29.1 **(M)** Difference between `DateTime`, `DateTimeOffset`, `DateOnly`, and `TimeOnly`?

#### Interview-ready answer

- `DateTime`: a date and time with `Kind` set to `Utc`, `Local`, or `Unspecified`. It can represent an instant, local wall time, or an unspecified calendar value, so its meaning must be controlled.
- `DateTimeOffset`: a date/time plus a UTC offset. It identifies one unambiguous instant, but does not preserve the time-zone identity or future DST rules.
- `DateOnly`: a calendar date without time or offset, ideal for birthdays, settlement dates, and business dates.
- `TimeOnly`: a time of day without date, offset, or time zone, ideal for opening times and recurring local schedules.

```csharp
DateTime utc = DateTime.UtcNow;
DateTimeOffset instant = DateTimeOffset.UtcNow;
DateOnly birthday = new(1995, 5, 20);
TimeOnly opensAt = new(9, 0);
```

##### How this code relates to the answer

Each type communicates a different domain meaning. Do not use `DateTimeOffset` for a birthday or `TimeOnly` as an elapsed duration.

---

### 🔵 29.2 **(M)** Why should timestamps be stored in UTC?

#### Interview-ready answer

UTC gives a common, unambiguous timeline for events across machines and regions. It avoids local-time ambiguity during DST and allows consistent comparison and ordering.

Store the instant as UTC, but preserve the user's time-zone identifier separately when future local presentation or recurring scheduling matters.

```csharp
public sealed record AuditEvent(
    DateTimeOffset OccurredAtUtc,
    string? SourceTimeZoneId);
```

#### Important nuance

UTC storage does not solve wall-clock scheduling. “Every day at 9am Europe/London” requires the local date/time plus the named time zone and an ambiguity/invalid-time policy.

---

### 🔵 29.3 **(S)** What is `DateTimeKind`? What goes wrong with `Unspecified`?

#### Interview-ready answer

`DateTimeKind` describes whether a `DateTime` is `Utc`, `Local`, or `Unspecified`. Conversion methods use it to decide how to interpret the value.

`Unspecified` carries no zone meaning. Different APIs may assume local time, UTC, or an explicitly supplied time zone, causing accidental shifts, double conversions, or environment-dependent behavior.

```csharp
DateTime wallTime = DateTime.SpecifyKind(
    new DateTime(2026, 10, 9, 9, 0, 0),
    DateTimeKind.Unspecified);

DateTime utc = TimeZoneInfo.ConvertTimeToUtc(wallTime, zone);
```

##### How this code relates to the answer

`Unspecified` is appropriate for a local wall time only when the time zone is supplied separately. It is dangerous when passed around as though it were already an instant.

---

### 🔵 29.4 **(S)** What happens during a DST transition?
  - 🟣 What's the spring-forward gap?
  - 🟣 What's the fall-back overlap?
  - 🟣 How would you schedule a job at "9am local" correctly?

#### Interview-ready answer

During spring-forward, a range of local times does not exist. During fall-back, a range occurs twice and maps to two UTC instants.

Use `TimeZoneInfo.IsInvalidTime` for a gap and `IsAmbiguousTime` plus `GetAmbiguousTimeOffsets` for an overlap. Define policy rather than silently guessing.

For “9am local,” persist the local recurrence rule and an IANA/Windows time-zone identifier. For each date, construct an unspecified local `DateTime`, evaluate that zone's rules, resolve invalid/ambiguous times according to business policy, convert the resulting occurrence to UTC, and schedule that instant.

```csharp
DateTime local = new(year, month, day, 9, 0, 0, DateTimeKind.Unspecified);

if (zone.IsInvalidTime(local))
    local = ResolveGap(local, zone);

TimeSpan offset = zone.IsAmbiguousTime(local)
    ? ChooseOffset(zone.GetAmbiguousTimeOffsets(local))
    : zone.GetUtcOffset(local);

DateTimeOffset occurrence = new(local, offset);
```

##### How this code relates to the answer

The named zone supplies historical and future offset rules. The stored offset alone would not be enough for future recurrences.

---

### 🔵 29.5 **(S)** What is `TimeProvider` and why is it useful?
  - 🟣 How would you make a service testable that calls `DateTime.UtcNow` directly?

#### Interview-ready answer

`TimeProvider` abstracts the current UTC time, local time zone, timestamps, and timers. It makes time-dependent code deterministic in tests.

Inject `TimeProvider`, use `GetUtcNow()`, and replace direct calls to `DateTime.UtcNow`. Production registers `TimeProvider.System`; tests provide a fake time provider.

```csharp
public sealed class TokenService(TimeProvider timeProvider)
{
    public bool IsExpired(DateTimeOffset expiresAt) =>
        expiresAt <= timeProvider.GetUtcNow();
}
```

##### How this code relates to the answer

Tests can advance the fake clock without sleeping. For legacy code, introduce a wrapper at the boundary, migrate call sites incrementally, and prevent new direct clock access with analyzers/code review.

---

### 🔵 29.6 **(S)** How would you handle a job scheduled at "2am local" that runs twice on the fall-back day?

#### Interview-ready answer

Define an explicit overlap policy: run once at the earlier occurrence, once at the later occurrence, run both, or ask the business owner. Store an occurrence ID based on schedule ID plus local date and intended offset, and make execution idempotent.

Before dispatch, call `IsAmbiguousTime`, inspect the two offsets, select according to policy, and persist the chosen UTC instant. Do not rely on “last run UTC plus 24 hours,” because that changes the local execution time across DST.

---

### 🔵 29.7 **(S)** When is `DateTimeOffset` the wrong choice?

#### Interview-ready answer

It is wrong for:

- Date-only concepts such as birthdays or invoice dates.
- Time-of-day concepts such as “store opens at 09:00.”
- Durations, which require `TimeSpan` or a monotonic timestamp delta.
- Recurring future wall-clock schedules, because an offset is not a time zone and does not contain future DST changes.
- Domain calendars requiring specific calendar semantics.

Use it for an instant whose offset is known, not as a universal time type.

---

### 🔵 29.8 **(S)** What's the difference between a duration and an instant?

#### Interview-ready answer

An instant is a point on the timeline, such as `2026-10-09T10:00:00Z`. A duration is an amount of elapsed time, such as 30 seconds.

Use `DateTimeOffset`/UTC `DateTime` for instants and `TimeSpan` for durations. For measuring elapsed time, prefer a monotonic clock such as `Stopwatch` or `TimeProvider.GetTimestamp`, because wall clocks can move due to synchronization or manual changes.

---

### 🔵 29.9 **(A)** A system relies on wall-clock time for ordering. What are the risks?

#### Interview-ready answer

Wall clocks can move backward/forward because of NTP, VM migration, administrator changes, leap handling, and unsynchronized nodes. Equal-resolution timestamps can collide, and distributed events have no single reliable wall-clock order.

Use database sequences, monotonically increasing versions, stream offsets, or logical/hybrid clocks for ordering. Keep wall-clock timestamps for audit and user display. Define tie-breakers and idempotency keys, and never use elapsed wall-clock subtraction for timeout correctness.

### Quick Revision

#### 30-second answer

Distinguish instants, dates, wall times, durations, and named zones. UTC supports a shared event timeline, but recurring local schedules need zone rules and explicit gap/overlap policies. DateTimeOffset preserves an offset, not a zone. Use TimeProvider for tests and monotonic timestamps for elapsed time; wall clocks are not reliable distributed ordering.

---

## 30. Serialization

### 🔵 30.1 **(M)** What is serialization? What is a data contract?

#### Interview-ready answer

Serialization converts data into a storable/transmittable representation such as JSON or binary. Deserialization reconstructs a data representation in memory.

A data contract is the stable external agreement: field names, types, required/optional rules, defaults, enum encoding, version behavior, and semantic meaning. The contract is not simply the current CLR class shape.

---

### 🔵 30.2 **(S)** What is version tolerance? How do you design for it?

#### Interview-ready answer

Version tolerance means old and new producers/consumers can interoperate safely during independent deployment.

Design additively: use stable names, optional new fields with safe defaults, tolerant readers, explicit enum/unknown handling, no field repurposing, and contract tests across versions. Version messages only for genuinely incompatible semantic changes.

```csharp
public sealed record OrderCreatedV1(
    string OrderId,
    decimal Total,
    string Currency,
    string? CustomerReference = null);
```

##### How this code relates to the answer

The added optional field allows older payloads to remain readable. Its absence must have well-defined semantics.

---

### 🔵 30.3 **(S)** How does serialization interact with constructors?

#### Interview-ready answer

Serializer behavior varies. `System.Text.Json` can use a suitable public constructor or one marked `[JsonConstructor]`, then populate supported members. Some frameworks can bypass normal construction paths or use uninitialized objects.

Never assume every serializer enforces domain invariants automatically. Deserialize into a DTO, validate, then construct the domain object through its factory/constructor.

```csharp
public sealed record CreateOrderDto(string CustomerId, decimal Total);

Order order = Order.Create(dto.CustomerId, dto.Total);
```

---

### 🔵 30.4 **(S)** How does serialization interact with nullable annotations?

#### Interview-ready answer

Nullable reference annotations are primarily compiler metadata and static analysis; they do not automatically validate incoming payloads. A serializer may assign null or leave a member unset depending on options and contract metadata.

Use required JSON members/options where appropriate, validate after deserialization, and distinguish missing from explicit null when the contract needs that distinction.

---

### 🔵 30.5 **(S)** What are the risks of deserializing untrusted input?

#### Interview-ready answer

Risks include resource exhaustion from huge/deep payloads, malicious polymorphic type activation, unsafe converters, duplicate/unknown-field confusion, numeric overflow, injection into downstream systems, and invalid domain state.

Apply size/depth/time limits, allow-list polymorphic types, avoid insecure legacy binary serializers, validate schemas and values, use safe parser defaults, isolate custom converters, and never execute type names supplied by the payload.

---

### 🔵 30.6 **(S)** Difference between a DTO and a domain type?
  - 🟣 Why not share domain types between services?

#### Interview-ready answer

A DTO is a boundary shape optimized for transport, compatibility, and serialization. A domain type models behavior, invariants, identity, and business language.

Sharing domain assemblies couples services to one release cadence, implementation model, equality semantics, and framework dependencies. It creates distributed-monolith pressure. Share schemas/contracts and generate or map local DTOs; each service maps them into its own domain model.

---

### 🔵 30.7 **(S)** How would you design a message contract that survives evolution?

#### Interview-ready answer

Use immutable event facts, globally stable message type names, unique message/event IDs, timestamps, correlation/causation IDs, stable field semantics, optional additive fields, explicit enum unknown handling, and idempotent consumers.

Never change the meaning of an existing field. Preserve old consumers through upcasters/adapters or publish a new event version for incompatible semantic changes. Add producer-consumer contract tests and retain representative payload fixtures.

---

### 🔵 30.8 **(S)** What happens when a serialized field is removed?

#### Interview-ready answer

New readers may safely ignore an old extra field if configured tolerantly, but old readers receiving new payloads may still expect it. Removing it from output can break consumers, signatures, validation, or business semantics even when parsing succeeds.

Deprecate first, make consumers tolerate absence, observe adoption, then stop writing it. Reserve the field/name and never reuse it with a different meaning.

---

### 🔵 30.9 **(L)** What's your rule for DTOs vs domain types?

#### Interview-ready answer

Every external boundary gets an explicit DTO/contract. Domain types remain internal and invariant-rich. Mapping is deliberate, validated, and tested. Reuse is acceptable only for truly boundary-neutral primitives/value types with stable semantics, not aggregates or persistence entities.

### Quick Revision

#### 30-second answer

A data contract is an external semantic agreement, not the current domain class. Evolve additively, preserve field meanings, and test old/new payloads. Serializer construction/nullability behavior varies. Parse untrusted input into bounded validated DTOs, then construct domain objects. Share contracts rather than service domain assemblies.

---

## 31. Public API Design & Versioning

### 🔵 31.1 **(M)** Difference between source compatibility and binary compatibility?

#### Interview-ready answer

Source compatibility means existing consumer source still compiles when rebuilt. Binary compatibility means already compiled consumer assemblies continue to load and run without recompilation.

A change can be source compatible but binary breaking, such as replacing a method with a different signature that source can resolve after rebuild.

---

### 🔵 31.2 **(S)** Why is adding an optional parameter a binary breaking change?
  - 🟣 What's the safe way to add a parameter?

#### Interview-ready answer

The default argument is embedded at the caller's compile time, and the compiled call targets the original method signature. Changing `M()` to `M(int x = 0)` removes the old metadata signature, so existing binaries can fail with `MissingMethodException`.

Keep the original overload and add another:

```csharp
public void Send(string message) => Send(message, CancellationToken.None);

public void Send(string message, CancellationToken cancellationToken)
{
}
```

##### How this code relates to the answer

Old binaries still target the original method. New consumers can use the new overload.

---

### 🔵 31.3 **(S)** Why is returning `List<T>` from a public API usually wrong?
  - 🟣 What would you return instead?

#### Interview-ready answer

`List<T>` exposes mutation and a concrete implementation, may leak internal state, and prevents future representation changes.

Return the narrowest contract matching semantics: `IEnumerable<T>` for streaming, `IReadOnlyList<T>` for indexed reading, `ImmutableArray<T>` for an immutable snapshot, or an owned copy when callers need mutation.

---

### 🔵 31.4 **(S)** How would you redesign a method with too many optional parameters?
  - 🟣 What if 500 consumers can't all migrate at once?

#### Interview-ready answer

Introduce an options/request type with named properties, validation, and future additive evolution.

```csharp
public sealed record ExportOptions
{
    public required string Format { get; init; }
    public bool IncludeHeaders { get; init; } = true;
    public CancellationToken CancellationToken { get; init; }
}
```

Keep the old method as an adapter, mark it obsolete with migration guidance, add analyzers/code fixes, track usage, and remove only in a planned major version after adoption thresholds are met.

---

### 🔵 31.5 **(S)** How do you deprecate a widely used public method?
  - 🟣 How do you track adoption?
  - 🟣 When is it safe to remove?

#### Interview-ready answer

Add a replacement, route the old API through it, apply `[Obsolete]` initially as a warning, publish migration docs/code fixes, and stop adding features to the old path.

Track repository/package usage, build warnings where accessible, customer surveys, package/version telemetry where privacy permits, and support tickets. Remove only under the published support/versioning policy, normally a major release, after supported consumers have a viable migration path.

---

### 🔵 31.6 **(S)** What is type forwarding and when is it needed?

#### Interview-ready answer

Type forwarding tells the runtime that a public type formerly defined in one assembly now lives in another assembly. It preserves binary identity for consumers compiled against the original location.

Use `[assembly: TypeForwardedTo(typeof(MyType))]` in the old assembly when reorganizing packages/assemblies without forcing every consumer to recompile.

---

### 🔵 31.7 **(S)** How do nullable annotations affect API compatibility?

#### Interview-ready answer

Nullable annotations normally do not change CLR signatures, so they are generally binary compatible. They can change source warnings and generic override/interface compatibility for consumers, making them source-affecting contract changes.

Treat tightening or loosening nullability as an API contract change, update documentation/tests, and use compatibility analyzers. Do not confuse “no runtime signature change” with “no consumer impact.”

---

### 🔵 31.8 **(S)** What is the risk of a public mutable struct?

#### Interview-ready answer

Structs are copied on assignment, parameter passing, property return, boxing, and collection indexing. Mutation may affect a copy rather than the expected storage, causing lost updates and confusing behavior. Large mutable structs also increase copying costs.

Public structs should normally be small and immutable. If the concept has identity or shared mutation, use a class.

---

### 🔵 31.9 **(L)** What's your API review checklist?

#### Interview-ready answer

- Clear use case and minimal surface.
- Correct naming, nullability, exceptions, cancellation, and async pattern.
- Ownership/disposal and thread-safety documented.
- Immutable/read-only contracts where possible.
- No exposed implementation collections/types.
- Validation and security boundaries.
- Source, binary, behavioral, serialization, and trimming/AOT compatibility.
- Overload and generic constraint clarity.
- Performance does not force unsafe lifetime rules.
- XML docs, examples, tests, analyzers, and versioning plan.
- API compatibility baseline reviewed before release.

---

### 🔵 31.10 **(A)** How do you govern a public contract over a multi-year lifecycle?

#### Interview-ready answer

Define owners, semantic-versioning rules, compatibility categories, supported TFMs, deprecation windows, and an API review board. Maintain machine-readable API baselines and package-validation gates. Prefer additive design, adapters, and versioned contracts.

Collect consumer feedback, publish roadmaps/migration guides, test old binaries and serialized fixtures, and retain observability for adoption. Remove only through planned major versions, while security fixes may require explicitly documented exceptions.

### Quick Revision

#### 30-second answer

Source and binary compatibility differ. Optional defaults are embedded in callers, and replacing a method signature can break old binaries. Keep old overloads as adapters and migrate deliberately. Review nullability, ownership, thread safety, serialization, and AOT as contract dimensions. Type forwarding can preserve relocated public type identity.

---

## 32. Language Versioning & Target Frameworks

### 🔵 32.1 **(M)** Difference between a language version and a runtime version?

#### Interview-ready answer

The C# language version controls accepted syntax and compiler semantics. The target/runtime version controls available framework APIs and runtime capabilities.

A newer compiler can sometimes emit a language feature that runs on older targets when it only lowers to existing IL/APIs. Other features require runtime types or metadata support.

---

### 🔵 32.2 **(S)** What is `LangVersion`? When would you set it?

#### Interview-ready answer

`LangVersion` selects the C# language version used by the compiler. Normally let the SDK choose the supported default for the target framework.

Set it explicitly when a repository needs deterministic policy across projects, when multi-targeting uses a feature supported by all outputs, or when temporarily controlling an upgrade. Avoid `latest` in reproducible libraries because installed SDK changes can silently change accepted language features.

---

### 🔵 32.3 **(S)** What is the difference between LTS and STS releases?

#### Interview-ready answer

LTS releases receive longer support, while STS releases have a shorter support window and are intended for teams that upgrade more frequently. Quality is not lower for STS; the difference is support duration.

Choose based on upgrade capability, dependency certification, hosting support, and business lifecycle. Confirm current support dates from the official .NET support policy during planning.

#### Support-policy detail

As of 9 October 2026, .NET LTS support is three years and STS support is two years; STS was extended from 18 to 24 months starting with .NET 9. .NET 8 and .NET 9 reach end of support on 10 November 2026. Recheck dates when planning a migration. See [the official support policy](https://dotnet.microsoft.com/en-us/platform/support/policy/dotnet-core).

---

### 🔵 32.4 **(S)** Which C# features require runtime support vs compiler support?

#### Interview-ready answer

Compiler-only/lowering features can run on older runtimes when required types/APIs exist, such as many pattern/syntax enhancements. Some features need attributes or library types that can be supplied through packages/polyfills. Others need CLR/runtime support for metadata or execution semantics, such as newer runtime-recognized features and platform APIs.

Validate by compiling every target, running tests on each runtime, and avoiding assumptions based only on syntax acceptance.

---

### 🔵 32.5 **(S)** How would you multi-target a library across .NET Framework, .NET 8, and .NET 10?

#### Interview-ready answer

Use SDK-style multi-targeting with explicit TFMs, commonly `net48`/`net481`, `net8.0`, and `net10.0`, provided dependencies support them.

```xml
<PropertyGroup>
  <TargetFrameworks>net481;net8.0;net10.0</TargetFrameworks>
</PropertyGroup>
```

Keep a shared API surface, use conditional package references/source only where required, enable package/API compatibility validation, and run tests for every TFM on supported OS/runtime environments. Consider `netstandard2.0` as a compatibility target only when its API surface matches requirements.

---

### 🔵 32.6 **(L)** What is your language and framework version policy?

#### Interview-ready answer

Pin SDK versions centrally, use supported runtime releases only, prefer LTS for long-lived services unless a business case justifies STS, and let target frameworks drive default C# language versions. Upgrades have named owners, compatibility tests, rollback plans, and deadlines before end of support.

Libraries publish supported TFMs explicitly and drop them only in a major release with notice.

---

### 🔵 32.7 **(A)** How do you sequence a framework upgrade across a large solution?

#### Interview-ready answer

1. Inventory projects, TFMs, dependencies, analyzers, deployment environments, and unsupported APIs.
2. Centralize SDK/package management and establish a green baseline.
3. Upgrade foundational libraries first while multi-targeting if needed.
4. Resolve warnings and breaking changes by category.
5. Upgrade vertical slices/services in waves.
6. Run compatibility, integration, load, serialization, and deployment tests.
7. Canary production workloads and compare telemetry.
8. Keep rollback and dual-target support temporarily.
9. Remove old TFMs and compatibility shims after adoption.
10. Record decisions and prevent new references to retiring frameworks.

### Quick Revision

#### 30-second answer

Language version controls syntax/semantics; the target/runtime controls APIs and execution support. Pin SDK policy and test every target. Prefer supported releases and verify lifecycle dates. Multi-target only where dependencies and runtime behavior are supported. Upgrade foundations and vertical slices with compatibility tests, canaries, and rollback.

---

## 33. Domain Modeling

### 🔵 33.1 **(M)** What is a value object? What is an entity?

#### Interview-ready answer

A value object is defined by its attributes, has no independent identity, and should normally be immutable. An entity has stable identity across state changes and a lifecycle.

Two `Money(100, "INR")` values are equal; two customers with identical names are not necessarily the same customer.

---

### 🔵 33.2 **(S)** How would you model a value object in C#?
  - 🟣 What about equality and validation?

#### Interview-ready answer

Use a sealed record or readonly record struct when synthesized equality matches the domain and the value is suitably small. Validate at creation so every instance is valid.

```csharp
public sealed record EmailAddress
{
    private EmailAddress(string value) => Value = value;
    public string Value { get; }

    public static EmailAddress Create(string value)
    {
        if (string.IsNullOrWhiteSpace(value) || !value.Contains('@'))
            throw new ArgumentException("Invalid email.", nameof(value));

        return new(value.Trim());
    }
}
```

##### How this code relates to the answer

The private constructor prevents bypassing validation. Equality follows the canonical value. For collections, implement structural equality deliberately and ensure deep immutability.

#### Important nuance

The email check is simplified, not a complete validator. Do not lowercase the entire address without an explicit domain rule. Choose canonicalization and equality from the product contract. A struct also needs a policy for its unavoidable `default` value.

---

### 🔵 33.3 **(S)** How would you model an entity in C#?

#### Interview-ready answer

Use a class with immutable identity, encapsulated mutable state, and methods that enforce transitions. Equality, when implemented, is based on stable identity rather than all mutable properties.

```csharp
public sealed class Order
{
    public OrderId Id { get; }
    public OrderStatus Status { get; private set; }

    public void Confirm()
    {
        if (Status != OrderStatus.Pending)
            throw new InvalidOperationException();
        Status = OrderStatus.Confirmed;
    }
}
```

---

### 🔵 33.4 **(S)** How do you prevent an object from being constructed in an invalid state?

#### Interview-ready answer

Require invariant data through constructors/factories, validate before assignment, use value objects, keep setters private, defensively copy mutable inputs, and prevent serializer/ORM accommodations from becoming public domain construction paths.

For expected validation failure, return a result type. For impossible programmer misuse, throw specific exceptions.

---

### 🔵 33.5 **(S)** How would you model a discriminated union in C#?

#### Interview-ready answer

On the stable C# 14/.NET 10 baseline, model alternatives with an abstract record and sealed case records, or use a union library/source generator. An ordinary record hierarchy is not automatically recognized as a compiler-exhaustive closed union. C# 15 closed hierarchies are preview functionality, not part of this stable baseline.

```csharp
public abstract record PaymentResult
{
    private PaymentResult() { }
    public sealed record Success(string TransactionId) : PaymentResult;
    public sealed record Declined(string Reason) : PaymentResult;
    public sealed record Failed(string Code) : PaymentResult;
}
```

Use a defensive fallback for an ordinary hierarchy switch and add an exhaustive-matching analyzer or generated match API when adding a case must break the build. Compiler warnings alone do not make ordinary record-case additions detectable. A union library is another option.

---

### 🔵 33.6 **(S)** How would you model optionality without nulls?

#### Interview-ready answer

Use an explicit `Option<T>`/`Maybe<T>` union with `Some` and `None`, a result type when absence has a reason, or domain-specific cases such as `CustomerLookupResult.NotFound`.

This forces callers to handle absence, but adds ceremony and interop/serialization considerations. Use nullable references when null already has one clear boundary meaning and static analysis is sufficient.

---

### 🔵 33.7 **(S)** How would you model a state machine so adding a new state is caught at compile time?

#### Interview-ready answer

Centralize transitions and choose a representation with enforceable coverage. In stable C# 14, an enum switch without a catch-all can expose missing named members on recompilation when CS8509 is an error. For record-case states, use an analyzer or generated union/match API; sealed child records alone do not give compiler-enforced exhaustiveness.

```csharp
return state switch
{
    Pending _ => Confirm(),
    Confirmed _ => Ship(),
    Shipped _ => Complete(),
    null => throw new ArgumentNullException(nameof(state)),
    _ => throw new InvalidOperationException("Unsupported state or transition."),
};
```

Adding a record subtype does not automatically produce a new compiler diagnostic in C# 14. Require analyzer/generator coverage checks. For enum states, promote CS8509 to an error and separately defend against unnamed integral values. Test every allowed transition and reject invalid transitions explicitly.

#### Important nuance

[Closed hierarchies](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/tutorials/closed-hierarchies) are documented as C# 15 preview functionality. Do not present preview exhaustiveness as a guarantee of an ordinary C# 14 abstract-record hierarchy.

---

### 🔵 33.8 **(L)** When would you use a record vs a class vs a struct in a domain model?

#### Interview-ready answer

- Record class: immutable data/value concepts with value equality and reference-size copying.
- Class: entities, aggregates, services, identity, lifecycle, and controlled mutation.
- Readonly record struct/struct: small immutable values where copy semantics and inline storage are beneficial.

Do not choose a record merely to reduce syntax. Decide identity, equality, mutability, size, default validity, inheritance, and serialization first.

---

### 🔵 33.9 **(A)** How do you avoid coupling between services through shared domain types?

#### Interview-ready answer

Share contracts/schemas, not domain assemblies. Each service owns its domain and maps transport DTOs into local types. Use versioned events/APIs, consumer-driven contract tests, generated clients where useful, and anti-corruption layers between bounded contexts.

Duplicate small models intentionally when meanings differ. Shared libraries should contain only stable technical primitives, never cross-service aggregates or behavior.

### Quick Revision

#### 30-second answer

Entities have stable identity and controlled transitions; value objects have deliberate equality and validation. Use records or structs only when their semantics fit. Separate DTOs from domain models. Ordinary C# 14 record hierarchies do not provide compiler-enforced closed-union coverage; use analyzers/generated match APIs when evolution must fail the build.

---

## 34. Dependency Injection & Hosting

### 🔵 34.1 **(M)** What are the DI lifetimes? What are the risks of each?

#### Interview-ready answer

- Transient: new instance per resolution. Risks include allocation, duplicate subscriptions, and disposal surprises when resolved from the root.
- Scoped: one instance per scope/request. Risks include use outside the scope and capture by singletons.
- Singleton: one instance for the container lifetime. It must be thread-safe; risks include retained memory, stale state, and captive scoped/transient dependencies.

Choose lifetime from ownership and state, not performance guesswork.

#### Important nuance

Singleton-to-transient injection is not automatically invalid. The retained transient must tolerate singleton lifetime and concurrent use. Scope validation detects many scoped captures, not every semantically unsafe transient capture. See [service lifetimes](https://learn.microsoft.com/en-us/dotnet/core/extensions/dependency-injection/service-lifetimes).

---

### 🔵 34.2 **(S)** What is a captive dependency?
  - 🟣 What's the symptom?
  - 🟣 How would you detect it at startup?

#### Interview-ready answer

A captive dependency occurs when a longer-lived service retains a shorter-lived dependency, commonly a singleton capturing a scoped service.

Symptoms include stale request data, disposed-object errors, cross-request state, memory retention, and concurrency bugs.

Enable scope validation during development/startup:

```csharp
Host.CreateDefaultBuilder(args)
    .UseDefaultServiceProvider(options =>
    {
        options.ValidateScopes = true;
        options.ValidateOnBuild = true;
    });
```

Also add DI analyzers and integration tests that build the full service provider.

---

### 🔵 34.3 **(S)** How does the DI container manage disposal?
  - 🟣 What if a transient is resolved from the root scope?

#### Interview-ready answer

The container tracks disposable services it creates and disposes them when their owning scope/provider ends, generally in reverse creation order. It should not dispose externally supplied instances unless ownership is explicitly transferred by registration semantics.

A disposable transient resolved from the root can be retained by the root provider until application shutdown, effectively leaking per-operation resources. Resolve it inside a scope, use a factory with explicit ownership, or redesign the service.

---

### 🔵 34.4 **(S)** What is a hosted service? What lifecycle does it follow?

#### Interview-ready answer

A hosted service implements `IHostedService` or derives from `BackgroundService`. The host calls `StartAsync` during startup and `StopAsync` during graceful shutdown. `BackgroundService.ExecuteAsync` runs background work using the provided stopping token.

Startup should be quick; stop should signal cancellation, stop accepting work, and drain/finish within the shutdown timeout.

#### Important nuance

In .NET 10, all of `BackgroundService.ExecuteAsync` runs as background work, including code before its first await. Do not use that prefix as a startup readiness barrier. Use `StartAsync`, `IHostedLifecycleService`, or explicit initialization/readiness coordination. See [the .NET 10 change](https://learn.microsoft.com/en-us/dotnet/core/compatibility/extensions/10.0/backgroundservice-executeasync-task).

---

### 🔵 34.5 **(S)** A hosted service starts before the app is ready and stops without draining. How would you fix it?

#### Interview-ready answer

Separate initialization, readiness, acceptance, processing, and shutdown states. Complete dependencies/migrations before marking ready. Use application lifetime signals where appropriate, expose readiness health checks, and keep a bounded channel of owned work.

On shutdown, stop accepting new work, complete the writer, cancel only operations that must stop, await consumers to drain with a deadline, persist/requeue unfinished work, and make processing idempotent.

---

### 🔵 34.6 **(S)** How would you ensure in-flight requests finish during a rolling deployment?

#### Interview-ready answer

Mark the instance unready first so the load balancer stops new traffic, allow propagation, call graceful host shutdown, and configure sufficient termination grace period. Middleware/server shutdown should stop accepting new requests while awaiting active requests.

Propagate cancellation carefully, make operations idempotent, use durable queues for long work, align orchestrator and host timeouts, and monitor active-request drain. Do not terminate immediately after readiness changes.

---

### 🔵 34.7 **(S)** A singleton needs a scoped resource. How do you structure it?

#### Interview-ready answer

Do not constructor-inject the scoped service. Inject `IServiceScopeFactory`, create a scope per unit of work, resolve the scoped dependency, finish all work before disposing the scope, and never retain it afterward.

```csharp
await using AsyncServiceScope scope = scopeFactory.CreateAsyncScope();
var db = scope.ServiceProvider.GetRequiredService<AppDbContext>();
await ProcessAsync(db, cancellationToken);
```

For frequent background work, prefer a scoped worker/handler invoked by the singleton coordinator.

---

### 🔵 34.8 **(L)** What's your DI convention for lifetimes?

#### Interview-ready answer

- Stateless, cheap services are transient unless they own costly resources.
- Unit-of-work/request state is scoped.
- Singletons contain only thread-safe, process-wide state and depend only on singleton-safe services.
- No service locator in domain/application logic.
- Disposal ownership follows the container scope.
- Factories create explicit scopes only at hosting/background boundaries.
- Enable scope/build validation and test the composition root.
- Configuration is immutable/options-based; mutable per-request data never lives in singletons.

### Quick Revision

#### 30-second answer

Choose DI lifetimes from state and ownership. Never capture scoped services directly in singletons; create a scope per background unit of work. Retained transients must be singleton-safe. The container owns services it creates. Hosted work needs explicit readiness, admission, drain, cancellation, and deadline policies, with .NET 10 startup behavior considered.

---

## 35. Configuration

### 🔵 35.1 **(M)** Difference between `IOptions<T>`, `IOptionsSnapshot<T>`, and `IOptionsMonitor<T>`?

#### Interview-ready answer

- `IOptions<T>`: singleton-style access to one options instance. It does not provide per-request refresh semantics and is suitable for effectively static configuration.
- `IOptionsSnapshot<T>`: scoped and recomputed at most once per scope, commonly once per web request. It can reflect changes on later requests but should not be injected into a singleton.
- `IOptionsMonitor<T>`: singleton-friendly access to the current value, named options, and change notifications through `OnChange`.

```csharp
public sealed class Worker(IOptionsMonitor<WorkerOptions> options)
{
    public void Run()
    {
        WorkerOptions current = options.CurrentValue;
    }
}
```

##### How this code relates to the answer

A long-lived worker reads the current validated configuration when it starts an operation. If one operation needs consistency, capture `CurrentValue` once rather than rereading it midway.

---

### 🔵 35.2 **(S)** Why is reading `IConfiguration` directly in a service a problem?

#### Interview-ready answer

It couples business code to string keys, provider hierarchy, parsing, defaults, reload behavior, and configuration infrastructure. Misspelled keys fail late, validation is scattered, and tests must construct configuration rather than supply a typed contract.

Prefer a small validated options type:

```csharp
public sealed class PaymentOptions
{
    public required Uri Endpoint { get; init; }
    public TimeSpan Timeout { get; init; } = TimeSpan.FromSeconds(10);
}
```

Bind and validate it at the composition root. Inject either the typed value or a narrow runtime-settings abstraction.

---

### 🔵 35.3 **(S)** A config value changes at runtime and behavior becomes inconsistent across requests. How would you diagnose it?

#### Interview-ready answer

Check the configuration provider and refresh mechanism first. Then determine which consumers use `IOptions<T>`, `IOptionsSnapshot<T>`, `IOptionsMonitor<T>`, cached values, or direct `IConfiguration` reads.

Add a nonsensitive configuration version/hash to logs and traces. Inspect:

- When the provider detected the change.
- Whether validation succeeded.
- Which application instances refreshed.
- Whether consumers captured old values.
- Whether one request reread configuration midway.
- Whether reload callbacks race or throw.
- Whether distributed instances poll/cache at different intervals.

Use immutable validated snapshots and capture one snapshot/version at the beginning of an operation.

---

### 🔵 35.4 **(S)** How do you handle secrets in configuration?
  - 🟣 What about rotation?

#### Interview-ready answer

Do not commit secrets to source control or ordinary configuration files. Store them in a managed secret store, authenticate workloads with managed/workload identity, grant least privilege, audit access, and prevent values from entering logs, traces, exceptions, dumps, and metrics.

For rotation, support overlap between old and new credentials when the protocol permits it. Refresh through the provider, rebuild dependent clients safely, validate the new secret before cutover, monitor failures, and revoke the old credential after all instances have adopted the new version.

A secret should have an owner, rotation period, expiry alert, emergency-revocation procedure, and version identifier.

---

### 🔵 35.5 **(S)** How would you design a value that changes at runtime to take effect without restarting?

#### Interview-ready answer

Separate refreshable operational policy from startup invariants. Bind and validate an immutable settings object, publish it atomically, and let new operations capture the latest snapshot.

```csharp
public sealed class PricingPolicy(IOptionsMonitor<PricingOptions> monitor)
{
    public decimal Calculate(Order order)
    {
        PricingOptions snapshot = monitor.CurrentValue;
        return order.Total * snapshot.Multiplier;
    }
}
```

##### How this code relates to the answer

One calculation uses one coherent snapshot. For expensive resources such as clients or models, build the replacement first, atomically swap it, then drain/dispose the previous instance. Define rollback and invalid-update behavior.

---

### 🔵 35.6 **(L)** What's your convention for configuration?

#### Interview-ready answer

1. Strongly typed options by feature, not one global settings object.
2. Bind and validate at startup, including cross-field validation.
3. No direct `IConfiguration` access outside the composition/configuration layer.
4. Secrets come from a dedicated secret store and are never logged.
5. Reloadable values have explicit consistency, validation, rollback, and disposal semantics.
6. Startup invariants require restart rather than unsafe hot reload.
7. Defaults are intentional and documented.
8. Configuration versions and refresh failures are observable without exposing values.
9. Tests supply typed settings or a fake runtime-settings provider.

### Quick Revision

#### 30-second answer

Use typed validated options. Options is effectively static access, Snapshot is scoped, and Monitor supports current values/change notifications. Capture one immutable configuration version per operation. Refresh resources by building replacements before publication and draining old owners. Secrets need managed storage, least privilege, safe rotation, and no telemetry exposure.

---

## 36. Observability & Production Debugging

### 🔵 36.1 **(M)** Difference between logging, metrics, and traces?

#### Interview-ready answer

- Logs: discrete event records with contextual fields, useful for detailed investigation.
- Metrics: numeric time-series aggregates such as rates, gauges, and histograms, useful for dashboards and alerting.
- Traces: request/activity paths across components, useful for locating latency and failures in distributed workflows.

Use metrics to detect, traces to localize, and logs to explain details. Correlate all three with trace/span IDs and stable resource attributes.

---

### 🔵 36.2 **(S)** What is structured logging? Why does it matter?

#### Interview-ready answer

Structured logging records named fields separately from the human-readable message. This enables indexing, filtering, aggregation, correlation, and redaction without parsing arbitrary text.

```csharp
logger.LogInformation(
    "Processed order {OrderId} in {ElapsedMs} ms",
    order.Id,
    elapsed.TotalMilliseconds);
```

##### How this code relates to the answer

`OrderId` and `ElapsedMs` remain queryable fields. Do not interpolate the message first, and do not log secrets, tokens, or unrestricted payloads.

---

### 🔵 36.3 **(S)** A service is slow under load. How would you diagnose it?

#### Interview-ready answer

Start with saturation and queueing. Correlate request rate, P50/P95/P99 latency, errors, CPU throttling, thread-pool queue length, active requests, GC pauses, allocation rate, lock contention, connection pools, database latency, retries, and downstream limits.

Use distributed traces to identify the slow span, counters for runtime health, CPU/allocation profiles for hot paths, and dumps for hangs. Reproduce with representative concurrency and avoid coordinated omission in load tests.

---

### 🔵 36.4 **(S)** A service is consuming memory at a constant rate. How would you distinguish a leak from churn?

#### Interview-ready answer

Compare allocation rate with the post-GC live set over time. Churn shows high allocations and frequent collections but a roughly stable live heap after full collections. A leak shows retained object counts and live-set size continuing to grow.

Capture comparable gcdumps/dumps, inspect dominant growing types, generations, finalizer queue, pinned objects, and GC-root paths. Also inspect native memory, thread stacks, mappings, and unmanaged libraries because process RSS growth is not always a managed leak.

---

### 🔵 36.5 **(S)** A service intermittently hangs with low CPU. What would you check?

#### Interview-ready answer

Check blocked rather than busy work:

- Sync-over-async and thread-pool starvation.
- Lock/deadlock wait chains.
- `SemaphoreSlim` permits not released.
- Socket/database calls without timeouts.
- Connection-pool exhaustion.
- Channel/queue consumers that stopped.
- DNS/TLS/native calls.
- GC suspension or finalizer blockage.

Capture a dump during the hang, inspect all thread stacks, task states, locks, wait handles, and pool counters. Compare multiple dumps seconds apart to see whether stacks progress.

---

### 🔵 36.6 **(S)** What would you alert on for an API service?
  - 🟣 Why is "oldest message age" better than "queue depth"?

#### Interview-ready answer

Alert primarily on user-impacting symptoms and saturation:

- Availability and error-budget burn.
- P95/P99 latency against SLO.
- Error rate by endpoint/dependency.
- Traffic anomalies.
- CPU/memory/GC/thread-pool/connection-pool saturation.
- Dependency latency/failure.
- Queue processing delay and oldest message age.
- Deployment/readiness failures.

Queue depth lacks arrival-rate and processing-rate context. Ten thousand rapidly clearing items may be healthy, while one message stuck for an hour is serious. Oldest age directly expresses delay experienced by work and maps better to a processing-latency SLO.

---

### 🔵 36.7 **(S)** How would you find which requests are causing high GC pressure?

#### Interview-ready answer

Capture allocation profiles with request/activity correlation. Add low-cardinality endpoint/operation tags to traces and useful sampling metadata, then compare allocated bytes and allocation stacks across request types.

Use EventPipe/APM allocation data, representative load tests, and targeted benchmarks after locating the path. Do not add request IDs or customer IDs as metric labels; use traces/logs for high-cardinality correlation.

---

### 🔵 36.8 **(S)** A trace breaks at a service boundary. What's happening?

#### Interview-ready answer

The downstream service is not extracting propagated trace context, the caller is not injecting it, an intermediary strips headers, unsupported propagation formats are configured, or instrumentation/sampling is inconsistent.

Standardize on W3C Trace Context, propagate `traceparent` and `tracestate` through HTTP and message metadata, configure compatible propagators, preserve baggage selectively, and ensure asynchronous consumers create child/linked activities rather than unrelated roots.

---

### 🔵 36.9 **(S)** Logs from different services can't be correlated. How would you fix it?

#### Interview-ready answer

Adopt distributed tracing and enrich every log within an operation with trace ID and span ID. Add stable service name/version/environment, request or message ID, and relevant business correlation/causation IDs.

Propagate context across HTTP and messaging, centralize structured logs, synchronize clocks for readability, and avoid generating unrelated correlation IDs at every hop.

---

### 🔵 36.10 **(S)** A metric exploded cardinality and took down the backend. What happened?

#### Interview-ready answer

A label used an unbounded value such as user ID, request ID, URL path with IDs, exception message, or raw tenant/customer data. Every unique label combination created another time series, exhausting memory, storage, and ingestion capacity.

Use bounded dimensions such as route template, status class, operation, region, and known error code. Enforce label allow-lists/budgets, aggregate or drop high-cardinality values, and move per-request detail into traces/logs.

---

### 🔵 36.11 **(S)** An incident happened and no alert fired. How would you design alerts so this doesn't happen?

#### Interview-ready answer

Perform a detection-gap review: identify the user-visible symptom, missing telemetry, threshold/window problem, routing failure, and ownership gap.

Design SLO-based multi-window burn-rate alerts, saturation alerts for known bottlenecks, synthetic checks for critical journeys, and “dead-man” alerts for missing telemetry. Test alerts with controlled failure drills, version them as code, assign owners/runbooks/escalation, measure detection coverage and false-positive rate, and verify notification delivery regularly.

### Quick Revision

#### 30-second answer

Metrics detect symptoms, traces localize paths, and structured logs explain events. Correlate over the same incident window. Distinguish saturation, starvation, retention, and dependency latency. Keep metric dimensions bounded and propagate trace context across queues. Alerts need user-impact SLOs, ownership, tested routing, and missing-telemetry detection.

---

## 37. Distributed Patterns

### 🔵 37.1 **(S)** How would you make an operation idempotent?
  - 🟣 Where does the idempotency key live?
  - 🟣 How long do you keep it?

#### Interview-ready answer

Require a caller-generated operation key, scope it to the tenant/principal and operation, and atomically store the key with request fingerprint, status, and result. A duplicate with the same fingerprint returns the stored result; the same key with different input is rejected.

Store it in the service that owns the side effect, in the same transactional boundary where possible. Retention must cover the maximum retry/redelivery window plus clock/network delays and business requirements. Use expiry/partition cleanup and never delete before duplicates can reasonably arrive.

---

### 🔵 37.2 **(S)** What's the outbox pattern and why would you use it?

#### Interview-ready answer

The outbox pattern writes the domain state change and an outbound-message record in the same local database transaction. A separate publisher reads the outbox, sends messages, and marks them dispatched.

This prevents the dual-write failure where the database commits but message publishing fails, or vice versa. Delivery is normally at least once, so consumers must be idempotent. Monitor unpublished age, retries, poison records, and cleanup.

---

### 🔵 37.3 **(S)** How would you handle retries without causing a retry storm?
  - 🟣 What's jitter and why does it matter?

#### Interview-ready answer

Retry only transient, safe/idempotent operations. Use bounded attempts, exponential backoff, overall deadlines, server `Retry-After`, circuit breakers, concurrency limits, and retry budgets. Avoid retries at many layers multiplying each other.

Jitter randomizes retry delay so many clients do not retry simultaneously after the same outage. It spreads load and avoids synchronized thundering herds. Instrument attempt count and final outcome.

---

### 🔵 37.4 **(S)** What is a circuit breaker? Where would you scope it?
  - 🟣 Per downstream? Per tenant? Global?

#### Interview-ready answer

A circuit breaker opens after failures exceed a threshold, failing calls quickly for a period before allowing probes in a half-open state. It protects resources and gives a failing dependency time to recover.

Scope by isolation boundary. Usually use separate breakers per downstream endpoint/operation and sometimes per partition/tenant when failures and traffic are independent. A global breaker can let one tenant or endpoint block healthy traffic. Too-fine scope produces insufficient samples and too many breakers.

---

### 🔵 37.5 **(S)** How would you propagate cancellation from a client through to a downstream API?

#### Interview-ready answer

Accept the request cancellation token, pass it through application/repository code and into `HttpClient.SendAsync`, database, channel, and delay APIs. Link it with internal timeout and shutdown tokens when needed.

Cancellation stops waiting and requests cooperative cancellation; it does not guarantee the downstream rolls back. Use idempotency and status reconciliation for operations that may already have committed. Do not return cancellation as an internal-server error.

---

### 🔵 37.6 **(S)** How do you handle a saga that partially fails halfway through?

#### Interview-ready answer

Persist saga state and command IDs, classify completed steps as compensable, pivot, or retryable, and execute idempotent compensating actions in reverse logical order when policy requires rollback.

Compensation may fail, so retry it, expose manual intervention, and maintain an audit trail. Use timeouts, deduplication, correlation, and explicit terminal states. A compensation restores business consistency, not necessarily the exact previous physical state.

---

### 🔵 37.7 **(S)** How do you handle optimistic concurrency with row versions?

#### Interview-ready answer

Read the entity with its version token, include that token in the update predicate, and increment/change the token atomically. If zero rows update, another writer won; reload and either merge, retry a bounded number of times, or return a conflict.

```sql
UPDATE Orders
SET Status = @status, Version = Version + 1
WHERE Id = @id AND Version = @expectedVersion;
```

##### How this code relates to the answer

Only the writer holding the observed version can update. Do not blindly retry business decisions that are no longer valid after reload.

#### Important nuance

`Version = Version + 1` assumes an application-managed integer column. SQL Server `rowversion` is an automatically generated 8-byte binary token, not a timestamp or manually incremented integer. Omit it from SET, compare the original token in WHERE, and retrieve `inserted.RowVersion` through OUTPUT. Zero affected rows can also mean deletion. See [rowversion](https://learn.microsoft.com/en-us/sql/t-sql/data-types/rowversion-transact-sql).

### Quick Revision

#### 30-second answer

Distributed correctness needs durable idempotency, local transactional outboxes, bounded retries, and failure-domain isolation. Cancellation does not prove a remote write rolled back. Sagas restore business consistency through owned compensations. Optimistic updates compare the observed version and revalidate on conflict; SQL Server rowversion is database-generated, not a manual counter.

---

## 38. Security

### 🔵 38.1 **(M)** What is integer overflow and when is it dangerous?

#### Interview-ready answer

Integer overflow occurs when a result exceeds the numeric type's range. In unchecked integral arithmetic it can wrap, producing incorrect sizes, offsets, balances, loop bounds, or authorization decisions.

Use `checked` for security-sensitive arithmetic, validate before allocation/copy/indexing, use appropriate wider types, and test boundary values.

```csharp
int totalLength = checked(headerLength + payloadLength);
```

##### How this code relates to the answer

Overflow throws instead of wrapping to a small or negative value that could bypass validation.

---

### 🔵 38.2 **(S)** What is a timing attack? How do you compare secrets safely?

#### Interview-ready answer

A timing attack infers secret information from input-dependent execution time, such as a comparison returning on the first mismatched byte.

Compare MACs/tokens as bytes with `CryptographicOperations.FixedTimeEquals` after normalizing expected lengths and formats. Use established authentication/crypto protocols rather than inventing them.

```csharp
bool valid = CryptographicOperations.FixedTimeEquals(
    suppliedMac,
    expectedMac);
```

---

### 🔵 38.3 **(S)** What's unsafe deserialization? How would you prevent it?

#### Interview-ready answer

Unsafe deserialization lets untrusted payloads select runtime types or trigger constructors/callbacks/converters with dangerous behavior, or consume excessive resources.

Use safe serializers, avoid insecure polymorphic/type-name handling and legacy binary object graphs, allow-list concrete types, limit size/depth/time, validate resulting DTOs, isolate converters, and keep dependencies patched. Never deserialize directly into privileged behavior-rich domain objects from untrusted data.

---

### 🔵 38.4 **(S)** What are the risks of reflection invoked on user-controlled type names?

#### Interview-ready answer

An attacker may instantiate unintended types, invoke privileged members, load assemblies, trigger static constructors, escape intended authorization, or cause denial of service.

Never pass raw user type/member names to `Type.GetType`, `Activator`, or reflective invocation. Map external identifiers to a fixed allow-list of safe handlers and validate authorization independently.

---

### 🔵 38.5 **(S)** How do you avoid leaking sensitive data in logs or exceptions?

#### Interview-ready answer

Classify sensitive fields, log allow-listed structured metadata instead of payloads, redact centrally, and prohibit tokens, passwords, connection strings, private keys, personal data, and raw headers.

Return safe external errors while preserving restricted internal diagnostics. Review exception messages from dependencies, control body/header logging, apply retention/access controls, scan telemetry for secrets, and test redaction.

---

### 🔵 38.6 **(S)** How do you handle cryptographic secrets in memory?

#### Interview-ready answer

Minimize lifetime and copies, use managed secret stores/HSM-backed operations where possible, avoid immutable strings, keep secrets in byte/char buffers, clear buffers with `CryptographicOperations.ZeroMemory`, and never pool or log them without guaranteed clearing.

Managed memory may still be copied by runtimes/libraries, and process memory can be inspected by a sufficiently privileged attacker. Memory hygiene reduces exposure but cannot provide absolute secrecy in a compromised process.

---

### 🔵 38.7 **(L)** What security rules would you enforce in code review?

#### Interview-ready answer

1. Validate and bound all external input.
2. Authenticate and authorize every sensitive operation server-side.
3. Parameterize database/command queries and encode output for its context.
4. No secrets in source, logs, URLs, exceptions, metrics, or traces.
5. Use established cryptography and constant-time secret comparison.
6. Avoid unsafe deserialization and user-selected reflection/type activation.
7. Use checked arithmetic for lengths, offsets, money, and quotas.
8. Enforce least privilege and explicit resource ownership.
9. Add timeouts, cancellation, rate limits, payload limits, and bounded queues.
10. Patch dependencies and review supply-chain provenance.
11. Fail closed without revealing internals.
12. Add threat modeling, security tests, analyzers, and audit events for critical changes.

### Quick Revision

#### 30-second answer

Bound and validate external input, authorize server-side, and use established cryptography and serializers. Do not activate user-selected runtime types. Prevent sensitive data in telemetry and minimize secret lifetime/copies. Checked arithmetic protects lengths and offsets. Memory hygiene reduces exposure but cannot secure a fully compromised process.

---

## 39. Modernization & Migration

### 🔵 39.1 **(S)** How would you migrate a legacy .NET Framework service to .NET 10?
  - 🟣 What breaks first?
  - 🟣 How do you sequence it?

#### Interview-ready answer

I would treat it as a dependency and application-model migration, not merely a target-framework edit.

**What usually breaks first:**

- Unsupported third-party packages and old NuGet dependency chains.
- `System.Web`, ASP.NET pipeline, authentication, session, caching, and `HttpContext` dependencies.
- Old project format, configuration, build tasks, code generation, and deployment scripts.
- Remoting, AppDomains, binary serialization, WCF server hosting, registry/GDI+/Windows-only APIs, or COM/native assumptions.
- Different DI, logging, hosting, serialization, and runtime behavior.
- Tests that depend on global machine state.

**Sequence:**

1. Establish business tests, integration tests, telemetry, and a rollback baseline.
2. Inventory projects, dependency graph, APIs, packages, native dependencies, and deployment constraints.
3. Upgrade the existing application to a supported .NET Framework version and SDK-style projects where feasible.
4. Extract business logic from framework-specific code behind narrow adapters.
5. Upgrade leaf libraries first. Multi-target shared libraries temporarily where it reduces migration risk.
6. Replace unsupported dependencies and introduce modern hosting, configuration, DI, logging, HTTP, and serialization abstractions.
7. For ASP.NET Framework, use an incremental strangler/proxy path when an in-place migration is too risky.
8. Move one vertical slice at a time, preserving contract and data compatibility.
9. Run compatibility, security, performance, load, and deployment tests.
10. Canary the modern service, compare telemetry, then retire the legacy path.

Use current modernization tooling for assessment and automated fixes, but keep every change reviewable and reversible.  states that the older .NET Upgrade Assistant is deprecated in favor of the modernization agent available in supported Visual Studio versions.

 also documents incremental migration as a practical choice because ASP.NET Framework to ASP.NET Core commonly changes application model, session, authentication, configuration, DI, and cross-cutting behavior.

See [modernization tooling](https://learn.microsoft.com/en-us/dotnet/core/porting/upgrade-assistant-overview).

---

### 🔵 39.2 **(L)** How would you enable nullable reference types across a large solution?

#### Interview-ready answer

1. Establish a baseline of nullable warnings, null-related incidents, and public API contracts.
2. Centralize settings in `Directory.Build.props`.
3. Order projects from foundational contracts and leaf libraries toward applications.
4. Annotate public boundaries before internal implementation where that best supports downstream consumers.
5. Enable warnings project-by-project or file-by-file so the backlog cannot grow.
6. Fix contracts using guards, constructors, required members, attributes, DTO validation, and third-party adapters.
7. Baseline existing `!` usage and fail CI for new unjustified suppressions.
8. Exclude generated code deliberately, not broadly.
9. Treat nullable warnings as errors only after each migration wave is clean.
10. Measure `NullReferenceException` incidents and suppression trends, not only warning count.

```xml
<PropertyGroup>
  <Nullable>enable</Nullable>
  <WarningsAsErrors>nullable</WarningsAsErrors>
</PropertyGroup>
```

##### How this code relates to the answer

The end state enables annotations and warnings and prevents regressions. During migration, temporary `annotations`, `warnings`, or file-level contexts can control scope.  documents these phased migration strategies and recommends converging on solution-wide nullable enablement without leftover directives.

---

### 🔵 39.3 **(L)** How would you move a service from sync to async without a rewrite?

#### Interview-ready answer

Migrate from the boundaries inward:

1. Measure blocked threads and identify I/O-heavy paths with real async APIs.
2. Add async methods alongside sync APIs rather than changing every consumer at once.
3. Make controllers/handlers async, then move down through application, repository, HTTP, and database layers.
4. Propagate `CancellationToken` and timeouts.
5. Avoid sync-over-async bridges in request paths.
6. Isolate unavoidable blocking calls behind bounded adapters or dedicated workers.
7. Keep sync entry points only at true legacy boundaries and remove them gradually.
8. Add load tests for thread-pool queueing, throughput, and tail latency.
9. Enforce async conventions with analyzers.

```csharp
public Task<Customer> GetCustomerAsync(
    CustomerId id,
    CancellationToken cancellationToken) =>
    _repository.GetAsync(id, cancellationToken);
```

Do not use `Task.Run` to disguise blocking I/O. For partial migration, cap blocking concurrency with a semaphore or bounded channel. `SemaphoreSlim.WaitAsync` enables asynchronous throttling and every successful wait must be paired with `Release` in `finally`.

---

### 🔵 39.4 **(L)** How would you introduce a new analyzer to a codebase with thousands of existing violations?

#### Interview-ready answer

1. Measure violations by rule, project, and ownership.
2. Validate false-positive rate and performance on representative projects.
3. Start as `suggestion` or warning and publish examples and code fixes.
4. Create a baseline/suppression file for existing violations, with expiration and owner metadata where possible.
5. Fail CI only for new or modified-code violations.
6. Auto-fix mechanical cases in small reviewable batches.
7. Prioritize security/correctness rules before style rules.
8. Ratchet the baseline downward and promote severity project-by-project.
9. Ban blanket `NoWarn` and unreviewed suppressions.
10. Track remaining debt, new violations, suppression count, and developer feedback.

The goal is to make the future safer immediately without creating a single unreviewable “fix everything” change.

---

### 🔵 39.5 **(L)** How would you modernize a deep inheritance hierarchy incrementally?

#### Interview-ready answer

First characterize behavior with tests, including virtual dispatch and subclass-specific edge cases. Identify which variation is true substitutability and which is accidental reuse.

Then:

1. Extract cohesive capabilities into interfaces and composed services.
2. Move shared algorithms into collaborators or template-independent functions.
3. Encapsulate base-class state behind narrow methods.
4. Introduce adapters so old subclasses and new composition-based implementations coexist.
5. Replace one leaf subclass/use case at a time.
6. Prefer delegation over adding more hooks.
7. Seal classes/methods that are no longer extension points.
8. Deprecate the base hierarchy only after consumers migrate.

Avoid a big-bang rewrite and avoid replacing one god base class with a god service.

---

### 🔵 39.6 **(A)** A large legacy codebase needs modernization but can't stop shipping. How do you sequence it?

#### Interview-ready answer

Use a dual-track, risk-driven modernization program:

- Protect shipping with characterization tests, telemetry, feature flags, and rollback.
- Define measurable outcomes such as supportability, lead time, incident rate, latency, or cloud cost.
- Map dependency seams and choose vertical slices with business value.
- Establish a paved road: SDK, build, test, observability, deployment, and security defaults.
- Prevent new legacy usage with analyzers and architecture tests.
- Modernize shared foundations only when multiple slices need them.
- Use branch-by-abstraction and strangler patterns so old and new paths coexist.
- Deliver small reversible changes continuously.
- Fund debt removal as product work with owners and deadlines.
- Retire old paths aggressively after proven cutover.

 recommends assessment, a low-risk pilot, and a planned broader migration rather than treating upgrades as a single mechanical step.

### Quick Revision

#### 30-second answer

Modernize through small reversible slices while continuing delivery. Characterize behavior first, isolate framework dependencies, migrate foundations, and test published/deployed artifacts. Introduce async/analyzers with staged adapters and ratchets rather than blanket suppression. Retain compatibility and rollback until consumers and operations are ready.

---

## 40. Engineering & Architecture Governance

### 🔵 40.1 **(S)** What does "dependency direction" mean and how do you enforce it?

#### Interview-ready answer

Dependency direction means compile-time dependencies point toward stable policy rather than outward toward volatile infrastructure. Domain/application logic defines abstractions; infrastructure and delivery mechanisms implement them.

Enforce it with:

- Project references and solution layering.
- Internal types and limited public surfaces.
- Dependency-inversion interfaces owned by the consumer.
- Architecture tests and analyzers.
- Package allow/deny rules.
- Composition only at the application boundary.
- Code review and dependency-graph visualization.

The aim is not “interfaces everywhere.” It is keeping business policy testable and independent of databases, web frameworks, and vendors.

---

### 🔵 40.2 **(S)** How would you write an architecture test?

#### Interview-ready answer

Write an automated test over compiled assemblies or symbols that expresses a meaningful architectural invariant.

```csharp
[Fact]
public void Domain_must_not_reference_infrastructure()
{
    Assembly domain = typeof(Order).Assembly;

    string[] references = domain.GetReferencedAssemblies()
        .Select(x => x.Name!)
        .ToArray();

    Assert.DoesNotContain("Company.Infrastructure", references);
}
```

##### How this code relates to the answer

The test prevents dependency inversion from silently eroding. More advanced tests can check namespaces, forbidden base classes, endpoint conventions, handler visibility, or aggregate access. Keep rules few, stable, and tied to a documented decision.

---

### 🔵 40.3 **(L)** When would you use a shared library vs a shared service?

#### Interview-ready answer

Use a shared library for stable, deterministic, in-process behavior that should version with consumers and does not need independent data, scaling, security, or deployment. Examples are protocol models, validated primitives, or observability helpers.

Use a shared service when the capability owns data/policy, needs centralized governance, independent scaling, auditing, consistent decisions, or runtime evolution without rebuilding every consumer.

Account for trade-offs: a library creates version/deployment coupling; a service adds network latency, availability, security, and operational cost. Avoid turning common-looking domain logic into a shared library when contexts have different meanings.

---

### 🔵 40.4 **(L)** How do you balance readability against performance?

#### Interview-ready answer

Start with the clearest design that meets known constraints. Profile representative workloads, optimize only measured bottlenecks, and keep the optimized region small.

Document why the optimization exists, preserve tests, compare allocations/latency, and add a regression benchmark. Prefer high-level algorithm/data-structure improvements before low-level tricks. Accept complexity only when the production gain is material and maintainable by the team.

---

### 🔵 40.5 **(A)** How do you decide between OO, functional, and data-oriented design?

#### Interview-ready answer

Choose by the dominant problem:

- OO for identity, lifecycle, encapsulated invariants, and substitutable behavior.
- Functional style for transformations, workflows, concurrency, explicit effects, and easy composition/testing.
- Data-oriented design for hot paths where layout, locality, batching, and vectorization dominate.

Most systems should combine them: entities at domain boundaries, functional pipelines for decisions, and data-oriented kernels in measured performance-critical areas. Avoid ideology; optimize for correctness, change patterns, team skill, and operational constraints.

---

### 🔵 40.6 **(A)** How do you balance consistency and team autonomy in a large org?

#### Interview-ready answer

Standardize high-cost cross-cutting concerns and externally visible contracts: security, identity, telemetry, deployment, incident response, data governance, support policy, and service interoperability.

Allow autonomy in local implementation choices when blast radius is contained. Provide paved-road templates and reusable platform capabilities rather than approval gates. Define an exception process with owner, rationale, risk, and expiry. Measure outcomes, not tool conformity.

---

### 🔵 40.7 **(L)** How do you decide what becomes shared platform guidance vs team discretion?

#### Interview-ready answer

Platform guidance is justified when inconsistency creates organization-wide security, operability, compliance, interoperability, or maintenance cost, and when the platform can provide a supported golden path.

Leave choices to teams when they are reversible, local, low-risk, and best informed by domain context. Guidance should state intent, supported defaults, escape hatches, ownership, and lifecycle. Review adoption and remove standards that no longer produce value.

---

### 🔵 40.8 **(A)** How do you measure maintainability without vanity metrics?

#### Interview-ready answer

Combine outcome and flow measures:

- Lead time and deployment frequency for a representative change.
- Change-failure and rollback rate.
- Mean time to understand, diagnose, and restore.
- Review cycle time and change size.
- Defect escape/reopen rate.
- Dependency age and unsupported-component exposure.
- Ownership gaps and concentration risk.
- Time required to onboard and safely modify a component.
- Architecture-rule exceptions and trend.
- Developer survey evidence linked to observed friction.

Do not optimize raw lines of code, commit count, test count, or coverage alone. Use metrics to form questions, then validate with qualitative review and real change experiments.

### Quick Revision

#### 30-second answer

Make dependency direction and contract ownership explicit. Automate a small set of meaningful architecture rules. Share libraries or services according to lifecycle and operational ownership, not superficial reuse. Optimize measured bottlenecks while preserving readability. Standardize cross-cutting risk and leave reversible local choices to teams; measure change outcomes, not vanity activity.

---

## 41. Code Reading & Debugging

Read each snippet. What does it do, what's wrong, and how would you fix it?

### 🔵 41.1 **(S)**

```csharp
foreach (var x in list)
    if (x < 0) list.Remove(x);
```

#### What it does

It enumerates `list` and removes negative elements.

#### What's wrong

`x < 0` is valid C#, but structurally modifying most mutable collections during enumeration invalidates the enumerator and normally throws `InvalidOperationException`. It may also skip/duplicate items in custom collections.

#### Fix

```csharp
list.RemoveAll(x => x < 0);

// Or, for indexed removal:
for (int i = list.Count - 1; i >= 0; i--)
{
    if (list[i] < 0)
        list.RemoveAt(i);
}
```

`List<T>`, arrays, dictionaries, and concurrent collections have different access/mutation profiles, so choose the fix according to the concrete collection and concurrency model.

---

### 🔵 41.2 **(S)**

```csharp
if (!dict.ContainsKey(k)) dict[k] = Compute(k);
```

#### What it does

If the key is absent, it computes and stores a value.

#### What's wrong

For an ordinary dictionary, it performs two lookups. Under concurrency, the check-then-act sequence is not atomic and `Dictionary` is not safe for concurrent writers.

#### Fix

For single-threaded code:

```csharp
if (!dict.TryGetValue(k, out var value))
{
    value = Compute(k);
    dict.Add(k, value);
}
```

For concurrent code:

```csharp
var value = concurrent.GetOrAdd(k, Compute);
```

`ConcurrentDictionary` provides atomic convenience methods such as `GetOrAdd`, but its factory may execute more than once under contention, so side effects require `Lazy<T>` or another exactly-once design.

---

### 🔵 41.3 **(S)**

```csharp
try { F(); } catch (Exception ex) { throw ex; }
```

#### What it does

It catches any exception and throws the same object again.

#### What's wrong

`throw ex;` resets/truncates the visible stack origin and the catch adds no recovery or context.

#### Fix

Remove the catch, or log/contextualize and use:

```csharp
try
{
    F();
}
catch (Exception ex)
{
    Log(ex);
    throw;
}
```

Wrap only at an abstraction boundary and preserve the original as `InnerException`.

---

### 🔵 41.4 **(S)**

```csharp
button.Click += async (s, e) => { await DoWorkAsync(); throw new Exception(); };
```

#### What it does

it registers an `async void` event handler, awaits work, then always throws.

#### What's wrong

The exception is not stored in a returned task; it is posted to the UI synchronization context and can crash the application. The handler also provides no user-facing recovery or reentrancy control.

#### Fix

```csharp
button.Click += async (s, e) =>
{
    try
    {
        button.Enabled = false;
        await DoWorkAsync();
    }
    catch (Exception ex)
    {
        Report(ex);
    }
    finally
    {
        button.Enabled = true;
    }
};
```

`async void` is acceptable for required event signatures, but the handler must own exception handling.

---

### 🔵 41.5 **(S)**

```csharp
IEnumerable<string> ReadLines(string path) {
    using var reader = new StreamReader(path);
    while (!reader.EndOfStream) yield return reader.ReadLine();
}
var first = ReadLines("f.txt").First();
```

#### What it does

it lazily reads lines and retrieves the first line.

#### What's wrong

Resource lifetime is actually handled correctly: `First()` disposes the iterator enumerator after obtaining the first item, causing iterator `finally` cleanup to dispose the reader. Problems are nullable return (`ReadLine()` can be null), double checking via `EndOfStream`, and deferred exceptions occurring during enumeration.

#### Fix

```csharp
static IEnumerable<string> ReadLines(string path)
{
    using var reader = File.OpenText(path);

    while (reader.ReadLine() is { } line)
        yield return line;
}

string first = ReadLines("f.txt").First();
```

Document deferred I/O and ensure any manual consumer disposes the enumerator.

---

### 🔵 41.6 **(S)**

```csharp
if (!cache.ContainsKey(k)) cache[k] = ExpensiveCompute(k);
```

#### What it does

It computes and stores a cache entry if absent.

#### What's wrong

It repeats lookup and has a check-then-act race. Concurrent callers can all execute the expensive computation. Even `GetOrAdd(k, ExpensiveCompute)` can evaluate the factory more than once.

#### Fix

```csharp
private readonly ConcurrentDictionary<Key, Lazy<Value>> _cache = new();

Value value = _cache.GetOrAdd(
    k,
    key => new Lazy<Value>(
        () => ExpensiveCompute(key),
        LazyThreadSafetyMode.ExecutionAndPublication)).Value;
```

Define whether failures remain cached and add expiry/size limits. `ConcurrentDictionary` is thread-safe, but exactly-once side effects require an additional value-level protocol.

---

### 🔵 41.7 **(S)**

```csharp
public class Svc {
    public Svc(IConfiguration config) { _url = config["Url"]; }
}
```

#### What it does

It reads a string configuration key during construction and caches it.

#### What's wrong

It uses a magic key, has no validation or typed parsing, hides nullability, couples the service to configuration infrastructure, and ignores reload semantics.

#### Fix

```csharp
public sealed class ServiceOptions
{
    public required Uri Url { get; init; }
}

public sealed class Svc(IOptions<ServiceOptions> options)
{
    private readonly Uri _url = options.Value.Url;
}
```

Bind and validate at startup. Use `IOptionsMonitor` only when runtime reload is an explicit requirement.

---

### 🔵 41.8 **(S)**

```csharp
services.AddSingleton<Cache>();
services.AddScoped<RequestContext>();
services.AddSingleton<Service>(); // Service depends on both
```

#### What it does

it registers `Cache` and `Service` as singletons and `RequestContext` as scoped.

#### What's wrong

If `Service` directly depends on `RequestContext`, it creates a captive dependency. The singleton retains one scoped instance, causing stale/cross-request state or startup validation failure.

#### Fix

Usually make `Service` scoped:

```csharp
services.AddScoped<Service>();
```

If it truly must be a singleton/background coordinator, inject `IServiceScopeFactory`, create a scope per operation, and never retain the scoped service. Enable `ValidateScopes` and `ValidateOnBuild`.

---

### 🔵 41.9 **(S)**

```csharp
var t = Type.GetType(name);
var method = t.GetMethod("Run");
method.Invoke(instance, null);
```

#### What it does

It resolves a user-supplied type name, finds `Run`, and invokes it reflectively.

#### What's wrong

`t` or `method` can be null; the instance/signature can be incompatible; exceptions are wrapped; reflection is slower; trimming/AOT can remove members; and user-controlled names can invoke unintended code or trigger type initialization.

#### Fix

Map an external identifier to an allow-listed handler:

```csharp
if (!_handlers.TryGetValue(name, out IHandler? handler))
    throw new ArgumentException("Unknown handler.", nameof(name));

handler.Run();
```

Use reflection only inside a narrow validated adapter when runtime discovery is truly required.

---

### 🔵 41.10 **(S)**

```csharp
Span<byte> buffer = stackalloc byte[input.Length];
```

#### What it does

it allocates `input.Length` bytes on the current stack frame.

#### What's wrong

If input length is large or attacker-controlled, it can exhaust the limited stack and cause a nonrecoverable `StackOverflowException`.

#### Fix

```csharp
const int StackLimit = 512;
byte[]? rented = null;

Span<byte> buffer = input.Length <= StackLimit
    ? stackalloc byte[input.Length]
    : (rented = ArrayPool<byte>.Shared.Rent(input.Length));

try
{
    Use(buffer[..input.Length]);
}
finally
{
    if (rented is not null)
        {
            System.Security.Cryptography.CryptographicOperations.ZeroMemory(rented);
            ArrayPool<byte>.Shared.Return(rented, clearArray: true);
        }
}
```

Use a small fixed threshold, validate maximum input, and clear sensitive pooled data.

---

### 🔵 41.11 **(S)**

```csharp
public class Order {
    public Guid Id { get; set; }
    public List<Line> Lines { get; set; } = new();
}
```

#### What it does

It defines a freely mutable order with replaceable identity and line collection.

#### What's wrong

Any caller can change identity, replace the collection, add invalid lines, or bypass order invariants. Returning `List<T>` exposes storage and mutation.

#### Fix

```csharp
public sealed class Order
{
    private readonly List<Line> _lines = [];

    public OrderId Id { get; }
    public IReadOnlyList<Line> Lines => _lines.AsReadOnly();

    public Order(OrderId id) => Id = id;

    public void AddLine(ProductId productId, int quantity)
    {
        if (quantity <= 0) throw new ArgumentOutOfRangeException(nameof(quantity));
        _lines.Add(Line.Create(productId, quantity));
    }
}
```

The entity owns mutation and enforces invariants.

---

### 🔵 41.12 **(S)**

```csharp
class A { public virtual void M() => Console.WriteLine("A"); }
class B : A { public new void M() => Console.WriteLine("B"); }
A a = new B();
a.M();
```

#### What it does

it prints `A`.

#### What's wrong

`B.M` hides rather than overrides the virtual method. Calls are selected according to the compile-time receiver for hiding, so the `A` reference calls `A.M`.

#### Fix

```csharp
class B : A
{
    public override void M() => Console.WriteLine("B");
}
```

Now virtual dispatch prints `B`. Use `new` only when hiding is intentional and documented.

---

### 🔵 41.13 **(S)**

```csharp
var actions = new List<Action>();
for (int i = 0; i < 3; i++) actions.Add(() => Console.WriteLine(i));
```

#### What it does

all lambdas capture the same loop variable. Invoking them after the loop prints `3` three times.

#### What's wrong

The code assumes each closure captures an iteration value, but it captures one variable whose final value is 3.

#### Fix

```csharp
for (int i = 0; i < 3; i++)
{
    int copy = i;
    actions.Add(() => Console.WriteLine(copy));
}
```

Each iteration captures a different local and prints `0`, `1`, `2`.

---

### 🔵 41.14 **(S)**

```csharp
public string Name
{
    get => _name;
    set => _name = value ?? throw new ArgumentNullException();
}
```

*(Same class also defines `==` and `GetHashCode` using `Name`.)*

#### What it does

It exposes a mutable non-null name, while equality and hash code depend on that name.

#### What's wrong

Changing `Name` changes equality and hash code. If the object is a key in `Dictionary`/`HashSet`, it may become unreachable in the expected bucket and violate collection assumptions. The exception also omits the parameter name.

#### Fix

Make equality-participating state immutable:

```csharp
public sealed class Person : IEquatable
{
    public string Name { get; }

    public Person(string name) =>
        Name = name ?? throw new ArgumentNullException(nameof(name));

    public bool Equals(Person? other) => other is not null
        && StringComparer.Ordinal.Equals(Name, other.Name);
    public override bool Equals(object? obj) => obj is Person other && Equals(other);
    public override int GetHashCode() => StringComparer.Ordinal.GetHashCode(Name);
    public static bool operator ==(Person? left, Person? right) =>
        EqualityComparer.Default.Equals(left, right);
    public static bool operator !=(Person? left, Person? right) => !(left == right);
}
```

Alternatively, base entity equality on immutable identity. Generic hash collections rely on stable equality and hash behavior for keys.

---

### 🔵 41.15 **(S)**

```csharp
record Order(Guid Id, IReadOnlyList<Line> Lines);
var a = new Order(id, new List<Line> { l1 });
var b = new Order(id, new List<Line> { l1 });
Console.WriteLine(a == b);
```

#### What it does

It prints `False` in the normal case.

#### What's wrong

Record equality compares each component using its equality semantics. `IReadOnlyList<Line>` values are two different `List<Line>` instances, and `List<T>` uses reference equality rather than sequence equality. The record is also only shallowly immutable because callers can retain and mutate each list.

#### Fix

Use a collection/value type with deliberate structural equality, implement equality explicitly, or model `Order` as an entity whose equality is based only on `Id`. Copy mutable inputs into immutable storage.

---

### 🔵 41.16 **(S)**

```csharp
public Task<Result> ProcessAsync(Order o)
{
    return Task.Run(() => HeavySyncWork(o));
}
```

#### What it does

it schedules synchronous work on a thread-pool thread and returns its task.

#### What's wrong

If `HeavySyncWork` is blocking I/O, this consumes a worker and can cause starvation under load. If it is CPU-bound, library code is making the scheduling policy for callers and has no cancellation.

#### Fix

For I/O, implement true async APIs. For CPU work, expose synchronous work and let the application decide whether to offload, or explicitly document a CPU-bound asynchronous operation and accept cancellation where meaningful.

```csharp
public Result Process(Order order) => HeavySyncWork(order);
```

---

### 🔵 41.17 **(S)**

```csharp
var sem = new SemaphoreSlim(10);
foreach (var item in items)
{
    await sem.WaitAsync();
    _ = ProcessAsync(item);
}
```

#### What it does

It acquires up to ten permits, starts untracked work, and then hangs after ten items because no code releases permits.

#### What's wrong

It leaks semaphore permits, discards tasks/exceptions, has no cancellation, and never awaits completion. The semaphore is also undisposed.

#### Fix

```csharp
using var sem = new SemaphoreSlim(10);

Task[] tasks = items.Select(async item =>
{
    await sem.WaitAsync(cancellationToken);
    try
    {
        await ProcessAsync(item, cancellationToken);
    }
    finally
    {
        sem.Release();
    }
}).ToArray();

await Task.WhenAll(tasks);
```

For huge/infinite input, avoid creating one task per item; use `Parallel.ForEachAsync` or a bounded channel/worker pool. Successful waits must be matched by releases.

---

### 🔵 41.18 **(S)**

```csharp
public async Task<string> GetAsync()
{
    using var client = new HttpClient();
    return await client.GetStringAsync(_url);
}
```

#### What it does

It creates and disposes an `HttpClient` per call and downloads a string.

#### What's wrong

Per-call clients can create connection churn/socket exhaustion and lose centralized configuration, resilience, logging, and handler lifetime management. It also lacks cancellation and timeout policy.

#### Fix

Inject a typed or named client:

```csharp
public sealed class ApiClient(HttpClient client)
{
    public Task<string> GetAsync(CancellationToken cancellationToken) =>
        client.GetStringAsync("resource", cancellationToken);
}
```

Configure it with `AddHttpClient`.  documents that `IHttpClientFactory` centralizes configuration and manages underlying handler lifetimes, avoiding common lifetime and DNS problems.

### Quick Revision

#### 30-second answer

For each snippet, identify observable behavior before diagnosing the defect. Distinguish legal but misleading copy semantics from compilation errors. Correct the root cause, preserve ownership and cancellation, and test the failure path. Debugging examples are independent excerpts, not one combined application.

---

## 42. Real-World Scenario Scripts

Each scenario is a 20–40 minute interview conversation with natural follow-ups.

> All scenario titles, descriptions, and questions are preserved exactly as provided. The scripts below show a strong answer flow, likely follow-ups, trade-offs, and practical fixes.

### Scenario Index

- [**S1. The Hashset That Silently Duplicated**](#-s1-the-hashset-that-silently-duplicated)
- [**S2. The Service That Hangs Under Load**](#-s2-the-service-that-hangs-under-load)
- [**S3. The Consumer That Overwhelmed the Downstream**](#-s3-the-consumer-that-overwhelmed-the-downstream)
- [**S4. The Hot Loop That Allocates**](#-s4-the-hot-loop-that-allocates)
- [**S5. The Parser That Can't Await**](#-s5-the-parser-that-cant-await)
- [**S6. The Struct That Won't Stay Changed**](#-s6-the-struct-that-wont-stay-changed)
- [**S7. The Event That Never Dies**](#-s7-the-event-that-never-dies)
- [**S8. The DST That Billed Twice**](#-s8-the-dst-that-billed-twice)
- [**S9. The Public API That Can't Evolve**](#-s9-the-public-api-that-cant-evolve)
- [**S10. The Nullable Migration That Stalled**](#-s10-the-nullable-migration-that-stalled)
- [**S11. The Cache That Lost Updates**](#-s11-the-cache-that-lost-updates)
- [**S12. The Reflection Library Under AOT**](#-s12-the-reflection-library-under-aot)
- [**S13. The Exception Policy That Drowned the Signal**](#-s13-the-exception-policy-that-drowned-the-signal)
- [**S14. The Captive Dependency**](#-s14-the-captive-dependency)
- [**S15. The Retry Storm**](#-s15-the-retry-storm)
- [**S16. The Trace That Broke at a Boundary**](#-s16-the-trace-that-broke-at-a-boundary)
- [**S17. The PII in the Logs**](#-s17-the-pii-in-the-logs)
- [**S18. The Multi-Tenant Cache Leak**](#-s18-the-multi-tenant-cache-leak)
- [**S19. The Optimistic Concurrency That Lost an Update**](#-s19-the-optimistic-concurrency-that-lost-an-update)
- [**S20. The Circuit Breaker That Took Everyone Down**](#-s20-the-circuit-breaker-that-took-everyone-down)
- [**S21. The Deserialization That Ran Code**](#-s21-the-deserialization-that-ran-code)
- [**S22. The Trimming That Broke Serialization**](#-s22-the-trimming-that-broke-serialization)
- [**S23. The Hosted Service That Outlived the App**](#-s23-the-hosted-service-that-outlived-the-app)
- [**S24. The `ValueTask` Awaited Twice**](#-s24-the-valuetask-awaited-twice)
- [**S25. The `Task.Run` That Starved the Pool**](#-s25-the-taskrun-that-starved-the-pool)
- [**S26. The Semaphore That Never Released**](#-s26-the-semaphore-that-never-released)
- [**S27. The `AsyncLocal` That Didn't Propagate**](#-s27-the-asynclocal-that-didnt-propagate)
- [**S28. The Static Init Deadlock**](#-s28-the-static-init-deadlock)
- [**S29. The ArrayPool That Returned Dirty Data**](#-s29-the-arraypool-that-returned-dirty-data)
- [**S30. The LOH Fragmentation OOM**](#-s30-the-loh-fragmentation-oom)
- [**S31. The Feature Flag Per-Request**](#-s31-the-feature-flag-per-request)
- [**S32. The Health Check That Caused an Outage**](#-s32-the-health-check-that-caused-an-outage)
- [**S33. The Framework Upgrade That Broke Everything**](#-s33-the-framework-upgrade-that-broke-everything)
- [**S34. The Benchmark vs Production Gap**](#-s34-the-benchmark-vs-production-gap)
- [**S35. The Record with a Mutable Collection Key**](#-s35-the-record-with-a-mutable-collection-key)

### 🔵 **S1. The Hashset That Silently Duplicated**

> A `HashSet<Order>` is supposed to deduplicate orders. Records with identical data are being treated as distinct. `Order` has an `IReadOnlyList<OrderLine>` member.
>

#### Follow-up questions and answers

##### 🟣 What do you check first?

Inspect the actual equality implementation, concrete collection type, comparer, and whether key state changes after insertion.

##### 🟣 How does record equality interact with the list member?

Record equality delegates to each member's comparer. Separate lists normally compare by identity, not matching contents.

##### 🟣 What about `GetHashCode`?

Equal keys must hash the same immutable semantic data. A matching hash alone never proves equality.

##### 🟣 What if lines are in a different order?

Choose sequence, set, or multiset semantics. Canonicalize both comparison and hashing consistently; preserve duplicate counts for a multiset.

##### 🟣 What if `Order` is used as a key in a `ConcurrentDictionary` and mutated?

Thread-safe dictionary operations do not protect mutable key semantics. Changed equality/hash state can make lookup fail.

##### 🟣 How would you design the type so this can't happen?

Use immutable identity for entities, or an owned immutable snapshot with explicit structural equality and matching hashing, as in the corrected key below.

#### Interview-ready answer

**Candidate:** I would first verify the equality contract rather than the `HashSet` itself. I would check `Order.Equals`, `Order.GetHashCode`, the concrete runtime type of `Lines`, whether order matters, and whether any equality-participating state changes after insertion.

A record performs value-style equality across its components, but each component uses its own equality implementation. Two separate `List<OrderLine>` instances normally compare by reference, not by sequence, even if they contain equivalent lines. The declared `IReadOnlyList<T>` interface does not add structural equality.

`GetHashCode` must use exactly the same semantic fields as equality. If two orders are equal, their hashes must be equal. If line order matters, hash lines in order. If line order does not matter, canonicalize them using a stable business key or compare/hash as a multiset. Sorting only for hashing while equality remains order-sensitive would violate the contract.

Mutation is more dangerous. If a dictionary or hash-set key changes after insertion, its hash bucket may no longer match its current hash. Lookups and removals can fail. `ConcurrentDictionary` makes operations thread-safe, but it cannot make a mutable key logically safe.

#### Robust design

```csharp
using System.Collections.Immutable;

public readonly record struct OrderLineKey(Guid ProductId, decimal UnitPrice, int Quantity);

public sealed class OrderKey : IEquatable<OrderKey>
{
    private readonly ImmutableArray<OrderLineKey> _lines;
    public Guid CustomerId { get; }

    public OrderKey(Guid customerId, IEnumerable<OrderLineKey> lines)
    {
        ArgumentNullException.ThrowIfNull(lines);
        CustomerId = customerId;
        _lines = lines.OrderBy(x => x.ProductId).ThenBy(x => x.UnitPrice)
            .ThenBy(x => x.Quantity).ToImmutableArray();
    }

    public bool Equals(OrderKey? other) => other is not null
        && CustomerId == other.CustomerId
        && _lines.SequenceEqual(other._lines);
    public override bool Equals(object? obj) => obj is OrderKey other && Equals(other);
    public override int GetHashCode()
    {
        var hash = new HashCode();
        hash.Add(CustomerId);
        foreach (OrderLineKey line in _lines) hash.Add(line);
        return hash.ToHashCode();
    }
    public static OrderKey Create(Guid customerId, IEnumerable<OrderLineKey> lines) =>
        new(customerId, lines);
}
```

If `Order` is an entity, I would usually deduplicate by immutable `OrderId` rather than all mutable data. If a structural value key is required, I would create a separate immutable key type with explicit sequence or multiset equality.

#### Likely follow-up

**Interviewer:** Is `ImmutableArray<T>` automatically structurally equal?

**Candidate:** No. Immutability solves mutation, but equality semantics still need verification. For a public key type, I would implement and test the exact equality/hash behavior explicitly rather than assume the collection provides it.

---

### 🔵 **S2. The Service That Hangs Under Load**

> An ASP.NET Core service hangs under load. CPU is low. No exceptions. Team suspects a deadlock. You find `.Result` in a few places.
>

#### Follow-up questions and answers

##### 🟣 Is that the cause in ASP.NET Core?

It can cause starvation, but ASP.NET Core normally lacks the request synchronization context responsible for the classic UI deadlock. Also inspect application locks and custom contexts.

##### 🟣 How would you confirm with a dump?

Compare two dumps and runtime counters: blocked task waits, monitor ownership, queued continuations, worker growth, and stable wait cycles.

##### 🟣 What's the difference between deadlock and thread-pool starvation?

Deadlock is a dependency cycle; starvation is unavailable execution capacity even though progress remains possible.

##### 🟣 How do you fix it?

Make I/O async end-to-end, propagate cancellation, and bound unavoidable blocking work.

##### 🟣 How do you prevent reintroduction?

Use analyzers, review rules, load tests, and alerts for worker queueing and tail latency.

#### Interview-ready answer

**Candidate:** `.Result` is suspicious, but in modern ASP.NET Core there is normally no request `SynchronizationContext`, so the classic UI/legacy ASP.NET context deadlock is less likely. However, blocking still consumes worker threads and can cause thread-pool starvation under load. It can also deadlock if application locks or a custom context are involved.

I would capture runtime counters during the incident and at least two dumps several seconds apart. I would inspect thread-pool worker counts, queue length, tasks waiting on `Task.GetResultCore`, `Monitor`/semaphore waits, and whether continuations are queued but cannot obtain workers.

A deadlock is a stable wait cycle where no participant can progress. Starvation means progress is possible, but available workers are blocked and thread injection cannot keep up. Starvation often shows many similar blocked stacks, a growing queue, low CPU, and eventual partial recovery.

#### Fix

Make the call chain async end-to-end:

```csharp
public async Task<IResult> HandleAsync(CancellationToken token)
{
    Customer customer = await _client.GetCustomerAsync(token);
    return Results.Ok(customer);
}
```

Remove `.Result`, `.Wait()`, and synchronous wrappers from request paths. Replace blocking I/O with true async APIs, bound unavoidable legacy blocking work, and add timeouts/cancellation.

#### Prevention

- Enable analyzers that flag sync-over-async.
- Add code-review rules and grep-based CI checks for known patterns.
- Load-test thread-pool queueing and tail latency.
- Track runtime counters and alert on starvation symptoms.
- Expose async APIs from the lowest I/O layer upward.

---

### 🔵 **S3. The Consumer That Overwhelmed the Downstream**

> A consumer fires a task per message and calls a downstream API. Under burst load the downstream returns 429s, then times out, then the consumer OOMs.
>

#### Follow-up questions and answers

##### 🟣 What's the root cause?

Unbounded admission, concurrency, retries, and retained messages exceed downstream and process capacity.

##### 🟣 How do you bound concurrency?

Use broker prefetch limits and a bounded channel with a fixed number of owned workers. Await completion and acknowledge only durable success.

##### 🟣 How do you choose the limit?

Measure downstream quotas, saturation, latency, connection capacity, and memory per operation. Concurrency and requests-per-second limits are different controls.

##### 🟣 What happens when the downstream is fully down?

Open the breaker, stop or slow intake, and leave messages durable in the broker. Apply bounded retry and a poison-message policy.

##### 🟣 How do you preserve ordering per entity?

Partition by entity key and process each partition serially. A keyed lock alone does not guarantee arrival-order fairness.

##### 🟣 How do you test this?

Test bursts, 429/Retry-After, outage, recovery, shutdown, bounded memory, and per-entity ordering.

#### Interview-ready answer

**Candidate:** The root cause is unbounded admission and concurrency. The consumer converts a burst into thousands of tasks, requests, buffers, retries, and retained message objects. The downstream throttles, latency rises, retries amplify traffic, and memory grows faster than work completes.

I would use a bounded channel or broker prefetch plus a fixed worker pool. Capacity provides backpressure. Concurrency should reflect downstream quotas, connection-pool capacity, latency targets, memory per operation, and measured saturation, not simply CPU count.

```csharp
var channel = Channel.CreateBounded<Message>(
    new BoundedChannelOptions(500)
    {
        FullMode = BoundedChannelFullMode.Wait
    });
```

Workers read from the channel and call the downstream with an overall deadline, bounded retry with exponential backoff and jitter, and a circuit breaker. When the downstream is fully down, the breaker fails quickly, consumption slows or pauses, and messages remain durable rather than accumulating in process memory.

For per-entity ordering, partition by a stable entity key and process each partition serially, while different partitions run in parallel. Use partitioned FIFO channels or broker partitions when arrival order matters. A keyed lock provides mutual exclusion, not a fairness/arrival-order guarantee.

#### Test strategy

- Burst traffic larger than channel capacity.
- 429 with `Retry-After`.
- Slow responses and complete outage.
- Memory and queue-age assertions.
- Ordering assertions per entity.
- Retry amplification and circuit recovery.
- Cancellation/shutdown while work is queued.

---

### 🔵 **S4. The Hot Loop That Allocates**

> A pricing method runs per request. GC time is 20% of request time. The method uses LINQ and a lambda over a few thousand items.
>

#### Follow-up questions and answers

##### 🟣 How do you find the allocation source?

Use allocation stacks correlated to the operation, then reproduce with memory diagnostics and realistic inputs.

##### 🟣 You find iterator allocations. What are your options?

Fuse a measured hot pipeline into a loop, avoid repeated enumeration, pre-size output, or use span-based processing where ownership permits.

##### 🟣 You find closure allocations. What do you do?

Remove capture, pass state explicitly, use a static lambda, or use a direct loop. Do not retain large request graphs in closures.

##### 🟣 You find boxing. Where could it come from?

Look at object/interface conversions, non-generic APIs, logging/formatting, params object arrays, and interface-typed enumerators.

##### 🟣 You reduce allocations but GC time barely drops. Why?

Other allocations, retention, LOH, pinning, concurrency, or misleading attribution may dominate. Re-profile the whole request.

##### 🟣 How do you prevent regression?

Keep allocation benchmarks, representative load tests, and production GC/allocation dashboards.

#### Interview-ready answer

**Candidate:** I would start with an allocation profile correlated to the pricing request, then build a representative BenchmarkDotNet benchmark with memory diagnostics. I would inspect allocation types and call stacks rather than assume LINQ is the issue.

Iterator options include fusing operations into one loop, avoiding repeated enumeration/materialization, pre-sizing output, and using spans where the data source supports them. I would make that change only inside the measured hot path.

For closures, avoid capturing lambdas by passing state explicitly, use static lambdas, or use a direct loop. Boxing may come from value types passed as `object`, interface dispatch, non-generic collections, `params object[]`, logging/formatting APIs, or enumerating a struct enumerator through an interface.

If GC time barely falls, the removed allocations may have been short-lived and cheap, while the real issue is retained objects, LOH buffers, another request stage, pinning, excessive concurrency, or inaccurate attribution. I would re-profile end to end and inspect pause time, live-set size, promotion, and allocation rate.

#### Regression controls

Add a benchmark with allocation thresholds, a representative load test, and a production allocation-rate dashboard. Keep the clear implementation outside the hot path and explain the optimized code.

---

### 🔵 **S5. The Parser That Can't Await**

> A zero-copy parser uses `ReadOnlySpan<byte>`. It needs to call an async API mid-parse. The compiler rejects holding the span across the await.
>

#### Follow-up questions and answers

##### 🟣 Why?

A ref-struct view cannot be hoisted into heap state across suspension; its referenced storage can have a restricted lifetime.

##### 🟣 What are your options?

Finish synchronous parsing first, retain offsets/owned values, carry Memory, copy a required slice, or split parsing into stages.

##### 🟣 How would you choose between `Memory<T>`, buffering, and pipelines?

Use Memory for a safely owned contiguous buffer, copying for a small independent payload, and pipelines for streaming/segmented protocols.

##### 🟣 What is `ReadOnlySequence<T>` and when do you get multiple segments?

ReadOnlySequence represents one logical sequence over one or more segments, common in pooled network and pipeline buffers.

##### 🟣 How would you test a parser that operates on spans?

Test every segment split, truncated/empty input, limits, malformed encoding, and fuzzed data.

##### 🟣 What's the failure mode if the reader is advanced incorrectly?

Wrong consumed/examined positions can discard needed bytes, retain buffers, repeat data, or stall the pipeline. Advance in a finally block according to the reader contract.

#### Interview-ready answer

**Candidate:** `ReadOnlySpan<T>` is a ref struct that can refer to stack or movable managed memory. An async method may suspend and move its state to the heap, so a span cannot remain live across `await`.

Options:

1. Finish span parsing before awaiting and retain only offsets/owned values.
2. Use `ReadOnlyMemory<T>` when the data has safe heap-backed lifetime.
3. Copy only the required portion into owned memory.
4. Split parsing into synchronous stages around the async call.
5. Use System.IO.Pipelines for streaming protocols and segmented buffers.

`ReadOnlySequence<T>` represents one logical sequence across one or more memory segments. Multiple segments occur with pipelines, network buffers, pooled blocks, and chunked input. A parser must handle delimiters and tokens crossing segment boundaries.

I would test the parser against every split position, empty/truncated input, oversized fields, malformed encodings, and both single- and multi-segment sequences. Property-based and fuzz testing are valuable.

If a pipeline reader advances incorrectly, it can reprocess data forever, discard bytes still needed, retain too much memory, corrupt framing, or deadlock the producer/consumer flow. Track consumed and examined positions precisely.

---

### 🔵 **S6. The Struct That Won't Stay Changed**

> A mutable struct is stored in a `List<T>`. A method mutates a field. The list still has the old value.
>

#### Follow-up questions and answers

##### 🟣 Why?

The List indexer returns a copy. A mutating method call can compile but changes the temporary; direct field assignment is rejected with CS1612.

##### 🟣 How do you fix it?

Copy, mutate, and assign back. Use immutable replacement, a class for shared identity, or carefully scoped CollectionsMarshal.AsSpan for a measured hot path.

##### 🟣 What is a defensive copy?

A compiler-generated struct copy that preserves readonly access guarantees.

##### 🟣 When does the compiler emit one silently?

When a non-readonly member is called through an in parameter, readonly field, ref readonly alias, or readonly receiver.

##### 🟣 What's the performance impact?

Large repeated copies create CPU and memory traffic, often without any GC allocation.

##### 🟣 How would you design a high-performance mutable type?

Make ownership and mutation explicit, use compact storage/ref access only where measured, and prohibit resizing while borrowed refs/spans are used.

#### Interview-ready answer

**Candidate:** `List<T>[index]` returns the struct by value, so mutating that returned value changes a copy rather than the element stored in the list.

```csharp
Counter value = list[index];
value.Increment();
list[index] = value;
```

Alternatively, use a class when shared mutation and identity are intended. For specialized hot paths, use storage that exposes a safe ref, but document invalidation rules carefully.

A defensive copy is a compiler-generated copy that protects readonly storage. It can occur when calling a non-readonly struct member through an `in` parameter, readonly field, or readonly receiver.

Large repeated copies increase memory traffic and inhibit performance even though they do not allocate on the managed heap. A high-performance mutable type should have explicit ownership, compact layout, ref-based access where justified, no escape of invalid refs, and benchmarks. Often a `sealed class`, mutable array, or struct-of-arrays layout is safer than a large mutable struct.

---

### 🔵 **S7. The Event That Never Dies**

> A singleton publishes an event. Transient services subscribe on construction. Memory is 4 GB after a few days. The singleton's invocation list has tens of thousands of entries.
>

#### Follow-up questions and answers

##### 🟣 Why?

The singleton event retains delegates targeting transient subscribers and their object graphs.

##### 🟣 How would you find it in production?

Compare heap growth and inspect invocation lists and GC-root paths to the publisher.

##### 🟣 Why can't you unsubscribe a lambda?

You can unsubscribe a lambda if you retain its delegate. Repeating lambda syntax normally does not identify the original subscription.

##### 🟣 How do you fix it?

Use deterministic unsubscription, disposable subscription tokens, and aligned lifetimes.

##### 🟣 What if the subscriber is registered as transient in DI?

Container disposal helps only if it owns the subscriber and Dispose unsubscribes. Root-resolved disposables can remain retained until shutdown.

##### 🟣 How would you design an event system that doesn't leak by construction?

Make subscriptions scope-owned, return disposal tokens, monitor active subscriptions, and use weak references only when weak delivery semantics are acceptable.

#### Interview-ready answer

**Candidate:** The singleton event stores delegates whose targets are transient subscribers. Because the singleton is a GC root for the application lifetime, every subscriber and its dependency graph remains reachable. Repeated transient construction also creates duplicate handling.

In production I would capture dumps, compare growing types, inspect the singleton's event backing field/invocation list, and follow GC root paths from retained subscribers to the singleton.

Repeating lambda syntax normally creates another delegate and possibly another closure, so it is not equal to the originally subscribed delegate. Store the delegate instance if unsubscription is required.

#### Fix

- Unsubscribe deterministically through `IDisposable`.
- Return a subscription token whose disposal removes the handler.
- Align publisher/subscriber lifetimes.
- Use a scoped event bus or bounded channel with owned consumers.
- Avoid resolving transient subscribers repeatedly when one long-lived handler is intended.

DI disposing a transient helps only if it owns/disposes the instance and the instance unsubscribes. A singleton retaining it can defeat the intended lifetime.

A leak-resistant design gives every subscription an explicit lifetime token, avoids strong references when weak semantics are truly desired, and exposes diagnostics for active subscriber count.

---

### 🔵 **S8. The DST That Billed Twice**

> A billing job runs daily at "2am local" per customer. During fall-back DST it ran twice. During spring-forward it didn't run at all.
>

#### Follow-up questions and answers

##### 🟣 Why?

Local times can be nonexistent or map to two instants. The affected hour depends on the zone; 2am is not universally ambiguous.

##### 🟣 How do you fix the scheduling model?

Store the named zone, local recurrence, and explicit gap/overlap policy; compute and persist each UTC occurrence.

##### 🟣 How do you make it idempotent?

Use a durable unique business occurrence key and atomically record the effect/result. External effects need downstream idempotency or reconciliation too.

##### 🟣 How do you test it?

Use a fake clock and zone-transition fixtures; test gaps, both overlap offsets, retries, and duplicate triggers.

##### 🟣 What happens when a government changes DST rules?

Update zone data and recompute unexecuted future occurrences while retaining audit data for already executed ones.

#### Interview-ready answer

**Candidate:** A local scheduled time can be invalid during spring-forward or ambiguous during fall-back; the affected hour depends on the named zone, so 2am is not universally the transition hour. An offset alone is not a time-zone rule set.

Persist the customer's local schedule, time-zone identifier, and explicit invalid/ambiguous-time policies. Compute each occurrence from the local date using current zone rules, then persist the selected UTC instant.

Make billing idempotent with a unique key such as `(customerId, billingDate, scheduleVersion)`, stored atomically with the billing result. Duplicate triggers return the existing result.

Tests should use zones with transitions and verify every minute around gaps/overlaps, both possible offsets, policy selection, retries, and duplicate delivery. Use a fake clock and fixed time-zone data where possible.

Governments can change future rules. Keep the named zone, update tzdata, and recompute future unexecuted occurrences. Do not rewrite already executed instants. Track the time-zone data/schedule version used for audit.

---

### 🔵 **S9. The Public API That Can't Evolve**

> A public method has five optional parameters. Consumers report confusion. Some pass `correlationId` positionally and break when parameters are inserted. No cancellation support.
>

#### Follow-up questions and answers

##### 🟣 What's the core problem?

A positional signature mixes data, policy, metadata, and future evolution, with no cancellation contract.

##### 🟣 Why is adding an optional parameter a binary break?

Replacing the method changes its metadata signature. Existing binaries still reference the old signature; optional defaults are compiled into callers.

##### 🟣 How do you redesign without breaking consumers?

Add a request/options overload and retain the old method as an adapter to one implementation.

##### 🟣 What's your deprecation strategy?

Deprecate with warnings and actionable migration tooling, then remove only under the published breaking-release policy.

##### 🟣 What about consumers who can't migrate for a year?

Keep the adapter supported for the promised window; do not silently change its behavior or defaults.

##### 🟣 How do you validate the new API before shipping?

Test old binaries, recompiled source, overload resolution, contracts, cancellation, docs, and representative consumers.

#### Interview-ready answer

**Candidate:** The method mixes required input, policy, cross-cutting metadata, and future evolution in one positional signature. Optional defaults are embedded at the consumer's compile time, and compiled calls target an exact metadata signature. Replacing the signature with another optional parameter can break old binaries.

Introduce a request/options type and a cancellation-aware overload while retaining the old method as an adapter.

```csharp
public Task<Result> ProcessAsync(
    ProcessRequest request,
    CancellationToken cancellationToken = default);

[Obsolete("Use ProcessAsync(ProcessRequest, CancellationToken).")]
public Task<Result> ProcessAsync(string value, bool validate = true, string? correlationId = null) =>
    ProcessAsync(new ProcessRequest(value, validate, correlationId), CancellationToken.None);
```

Deprecate first as a warning, publish migration examples/analyzers, track adoption, and remove only under the published major-version policy. Consumers unable to migrate continue using the adapter during the support window.

Validate with API compatibility tooling, old binary tests, source compilation tests, nullability review, cancellation tests, XML docs, usability review, and contract/performance tests.

---

### 🔵 **S10. The Nullable Migration That Stalled**

> A 150-project solution needs nullable reference types. The last attempt added `!` everywhere. How do you run this so it lands?
>

#### Follow-up questions and answers

##### 🟣 Why enable annotations before warnings?

It can improve public contracts before the full flow-warning backlog is addressed. It is one rollout strategy, not a universal requirement.

##### 🟣 Why fix leaves first?

Start with foundational dependency leaves so better annotations propagate to consumers; verify the dependency graph rather than assuming application leaves are foundational.

##### 🟣 How do you handle unannotated third-party libraries?

Wrap oblivious APIs in validated annotated adapters and prefer annotated package upgrades.

##### 🟣 How do you stop new `!` usage?

Use a baseline/diff analyzer gate, review exceptional suppressions, and prohibit broad warning disables.

##### 🟣 How do you measure whether it actually improved correctness?

Track production null defects, annotated contract coverage, suppression trends, and regression tests, normalized by traffic.

#### Interview-ready answer

**Candidate:** I would make it a dependency-aware quality program with a baseline, owners, migration waves, and CI ratchets.

Annotations-first lets teams express public intent and improve downstream metadata without immediately producing the full internal warning volume. Leaves/foundational libraries go first so their corrected contracts flow outward and avoid repeated suppressions in consumers.

Wrap nullable-oblivious libraries behind annotated adapters, validate at the boundary, add targeted attributes/stubs where supported, and prefer updated packages. Do not scatter `!` through domain code.

Prevent new suppressions with an analyzer or diff-based CI gate, require justification for exceptional use, and block broad `NoWarn`/`#nullable disable` additions.

Measure nullable warnings and suppression trends, percentage of annotated public APIs, regression tests for past defects, and production `NullReferenceException`/null-related incident rate normalized by traffic. “Zero warnings” alone is not success.

---

### 🔵 **S11. The Cache That Lost Updates**

> A shared in-memory cache has a check-then-act bug. Two threads both see a missing key and both compute.
>

#### Follow-up questions and answers

##### 🟣 How would you fix it?

Use an atomic cache insertion protocol and define the computation, eviction, failure, and cancellation policy.

##### 🟣 Why can `ConcurrentDictionary.GetOrAdd`'s factory run twice?

Factories execute outside dictionary locks; several computations can race while one stored value wins.

##### 🟣 When does that matter?

It matters for expensive work, resource acquisition, and non-idempotent side effects.

##### 🟣 How do you make initialization exactly once?

Lazy with ExecutionAndPublication gives one evaluation per retained winning entry, not once forever across eviction/restarts. Distributed effects need durable idempotency.

##### 🟣 How do you decide between locks, immutable snapshots, and partitioning?

Use locks for compound invariants, immutable snapshots for read-mostly state, and partitioned ownership for independent hot keys.

#### Interview-ready answer

**Candidate:** Replace separate check and assignment with an atomic cache operation, but recognize that `GetOrAdd` protects insertion, not exactly-once factory execution. Factories run outside internal locks, so multiple callers may compute while one value wins.

That matters when computation is expensive, has side effects, consumes scarce resources, or must be unique. Use `Lazy<T>`/`Lazy<Task<T>>`, a keyed lock, or a dedicated owner.

```csharp
var value = _cache.GetOrAdd(
    key,
    k => new Lazy<Value>(
        () => Compute(k),
        LazyThreadSafetyMode.ExecutionAndPublication)).Value;
```

Use a lock for a compound invariant and moderate contention, immutable snapshots for read-mostly state with atomic replacement, and partitioning/single ownership when keys are independent and concurrency is high. Also define eviction, failed initialization, size bounds, and cancellation behavior.

---

### 🔵 **S12. The Reflection Library Under AOT**

> A reflection-based library must support Native AOT. Half the reflection paths break under trimming.
>

#### Follow-up questions and answers

##### 🟣 What breaks?

Trimming removes unproven members; AOT also restricts dynamic code generation and loading patterns.

##### 🟣 How do you diagnose trim warnings?

Enable analyzers, trace the type/member data flow, and test the actual published artifact instead of suppressing warnings.

##### 🟣 What is `[DynamicallyAccessedMembers]`?

It specifies member-preservation requirements on Type or generic flows and pushes those requirements to callers.

##### 🟣 When is source generation a better fit?

When the relevant type graph is known at build time and direct generated code improves analyzability/startup.

##### 🟣 How do you test AOT compatibility?

Publish and execute Native AOT integration tests on each supported platform with all registered contracts.

##### 🟣 How do you keep a reflection path for consumers who need it?

Keep a clearly separated annotated reflection path/package; do not silently fall back to unsupported runtime generation.

#### Interview-ready answer

**Candidate:** Trimming removes members that static analysis cannot prove reachable. Runtime-computed type names, broad `GetMethods`, plugin loading, `Reflection.Emit`, dynamic proxies, and unannotated serializers are common failures. Native AOT also restricts runtime code generation.

Enable trim/AOT analyzers, trace each warning's data flow, and fix the contract rather than suppressing it. `[DynamicallyAccessedMembers]` states which member categories must be preserved for a `Type` value and propagates that requirement to callers.

Source generation is better when the relevant types are known at build time, startup matters, or generated direct calls can replace reflection. It improves trimming/AOT analysis but increases generated code and build complexity.

Test by publishing the actual trimmed Native AOT artifact for each supported platform, then run integration tests over all registered/discovered types. Normal JIT tests are insufficient.

Keep a separate reflection-based package/path for dynamic consumers, with `[RequiresUnreferencedCode]`/`[RequiresDynamicCode]` contracts, and select/generated implementations through clear feature boundaries rather than silently falling back.

---

### 🔵 **S13. The Exception Policy That Drowned the Signal**

> A service logs every exception at error level. Expected validation failures are drowning real incidents. On-call ignores alerts.
>

#### Follow-up questions and answers

##### 🟣 How do you restructure error handling?

Classify expected outcomes separately, map errors at boundaries, and log unexpected failures once with structured context.

##### 🟣 When would you model a failure as a result type?

For routine caller-actionable outcomes such as validation, not-found, or conflict.

##### 🟣 What are exception filters and why are they useful?

Filters select handling before unwinding and avoid catch-and-rethrow just to decline an exception. Keep them pure and non-throwing.

##### 🟣 How do you preserve stack traces across layers?

Use throw; for the same exception and InnerException for a meaningful wrapper; use ExceptionDispatchInfo for later rethrow.

##### 🟣 What are the risks of catching `Exception`?

Broad catches can hide bugs, cancellation, and serious failures, duplicate logs, or falsely report success.

##### 🟣 How do you enforce the policy across a team?

Use shared middleware/error mapping, analyzers, examples, review checklists, and SLO-based alerts.

#### Interview-ready answer

**Candidate:** Classify outcomes by semantics. Validation, not-found, conflict, and business rejection are expected results and should not be error logs. Unexpected infrastructure failures and broken invariants are exceptions and should normally be logged once at the owning boundary.

Use result types when callers are expected to branch and recover. Exception filters handle only precise cases without catch-and-rethrow and preserve the original dispatch context. Keep filters pure and non-throwing.

Use `throw;` to rethrow the same exception and pass the original as `InnerException` when adding meaningful boundary context. Catching `Exception` too low can swallow cancellation/fatal signals, duplicate logs, hide bugs, and falsely report success.

Enforce with middleware, shared error mapping, structured event IDs, analyzers for `throw ex;` and broad catches, examples, review checklists, and alerts based on SLO/error codes rather than raw exception count.

---

### 🔵 **S14. The Captive Dependency**

> A singleton depends on a scoped service. In dev it works. In production the scoped service holds stale data across requests.
>

#### Follow-up questions and answers

##### 🟣 What's happening?

The singleton retains scoped state beyond its intended lifetime, risking cross-request leakage and disposal/concurrency faults.

##### 🟣 How would you detect it at startup?

Enable ValidateScopes and ValidateOnBuild and exercise the real composition root. Factories/open generics may need explicit tests.

##### 🟣 What's the correct pattern?

Usually make the consumer scoped or delegate scoped work to a scoped handler.

##### 🟣 What about `IServiceScopeFactory`?

Create and dispose one scope per operation, await all work inside it, and never retain resolved scoped services.

##### 🟣 How would you prevent it structurally?

Use lifetime conventions, architecture checks, and explicit hosting boundaries for scope creation.

#### Interview-ready answer

**Candidate:** The singleton captures one scoped instance and extends its lifetime, causing stale request state, cross-request leakage, thread-safety problems, or disposal failures.

Enable `ValidateScopes` and `ValidateOnBuild`, build the full container in tests, and use DI analyzers.

The normal fix is to make the consuming service scoped or move scoped work into a scoped handler. If a true singleton/background coordinator needs scoped work, inject `IServiceScopeFactory`, create one scope per operation, resolve and use the scoped service entirely inside it, and dispose the scope.

Prevent it with lifetime conventions, architecture tests for singleton constructors, explicit background-work abstractions, and avoiding service-locator access outside the composition/hosting boundary.

---

### 🔵 **S15. The Retry Storm**

> A downstream has a brief outage. All clients retry immediately. The downstream never recovers.
>

#### Follow-up questions and answers

##### 🟣 What's the fix?

Bound retries, apply backoff/jitter and deadlines, respect Retry-After, limit admission, and scope breakers correctly.

##### 🟣 What's exponential backoff?

Delay grows with the attempt number, usually exponentially up to a cap.

##### 🟣 Why does jitter matter?

Randomized delays prevent synchronized retries from recreating the traffic spike.

##### 🟣 How do you bound total retry time?

Use one overall deadline covering attempts and delays, plus per-attempt timeouts and a maximum count.

##### 🟣 How do you avoid retrying non-transient failures?

Classify retryable failures explicitly; do not retry validation/authentication failures or unsafe writes without idempotency.

#### Interview-ready answer

**Candidate:** Apply bounded retries only for safe transient failures, with exponential backoff, jitter, overall deadline, concurrency limits, and a circuit breaker.

Exponential backoff increases delay after each failure. Jitter randomizes it so clients do not synchronize into another traffic spike. Bound total time with a caller deadline/timeout and a maximum attempt count, accounting for each attempt's timeout.

Classify failures explicitly: retry selected timeouts, connection failures, 429 with `Retry-After`, and selected 5xx responses. Do not retry authentication, validation, most 4xx responses, non-idempotent operations without an idempotency key, or circuit-open responses. Ensure retries happen at one deliberate layer.

---

### 🔵 **S16. The Trace That Broke at a Boundary**

> Distributed tracing shows the trace stopping at service B. Service C is a separate trace.
>

#### Follow-up questions and answers

##### 🟣 How do you propagate trace context?

Inject/extract W3C traceparent/tracestate across HTTP and message metadata; verify instrumentation and proxies.

##### 🟣 What about async background work?

Put causal context in the queued message and create a consumer activity with an appropriate parent or link.

##### 🟣 What about fire-and-forget tasks?

Avoid unowned tasks. Enqueue to an owned worker and do not capture the request scope or HttpContext.

##### 🟣 How do you test propagation?

Use a test exporter/listener to assert trace IDs, parent/link relationships, and both HTTP and queue boundaries.

#### Interview-ready answer

**Candidate:** Standardize on W3C Trace Context. Service B must inject `traceparent`/`tracestate` into the outgoing HTTP request or message; service C must extract them and create a child activity. Ensure instrumentation and propagators are consistently configured and intermediaries do not strip headers.

For queued background work, propagate trace context in message metadata. A consumer can create a linked or child span depending on whether processing is causally part of the same operation and whether it occurs later.

Avoid unowned fire-and-forget tasks. If background work is intentional, enqueue it to an owned hosted service and capture only the required context. Otherwise the request activity may end before the work is observed.

Test with an in-memory exporter or test listener: issue a request, capture produced spans, assert shared trace ID, parent/links, service attributes, and propagation across both HTTP and message boundaries.

---

### 🔵 **S17. The PII in the Logs**

> A compliance audit finds user email addresses in logs. Some are in messages, some in exception data.
>

#### Follow-up questions and answers

##### 🟣 How do you identify PII fields?

Use a field classification inventory and an allow-list of exportable metadata, including exceptions and headers.

##### 🟣 How do you redact at the logging layer?

Apply structured redaction before export and test the final event, not only the source log call.

##### 🟣 What about existing logs?

Restrict access, involve privacy/security owners, and follow approved retention/deletion and incident procedures.

##### 🟣 What about exception messages from libraries?

Treat dependency messages as untrusted diagnostic content; map to safe summaries and retain restricted details only where justified.

#### Interview-ready answer

**Candidate:** Create a data classification inventory with privacy/security owners and map DTO fields, headers, claims, logs, traces, and exception paths. Default to an allow-list of safe fields rather than trying to enumerate every dangerous value.

Use structured logging with central redaction processors and strongly typed sensitive-value wrappers. Prevent body/header logging by default, hash/tokenize only when approved, and test the final exported event.

For existing logs, restrict access immediately, define legal/compliance retention and deletion action, purge or reindex where possible, rotate exposed credentials, and document the incident.

Library exception messages can include URLs, payload fragments, SQL, or tokens. Map them to safe external/log messages, retain restricted diagnostics only where necessary, and configure dependency logging verbosity/redaction.

---

### 🔵 **S18. The Multi-Tenant Cache Leak**

> A shared cache returns another tenant's data under load. Keys are tenant-scoped but the cache key doesn't include tenant.
>

#### Follow-up questions and answers

##### 🟣 How would you fix it?

Disable/purge unsafe entries, treat exposure as an incident, and include authenticated tenant identity in every physical key.

##### 🟣 How would you prevent it structurally?

Require typed tenant-bound cache APIs so callers cannot omit the namespace.

##### 🟣 What about a per-tenant cache with a shared backing store?

A shared store is valid only with enforced physical namespaces, authorization, quotas, and isolated invalidation.

##### 🟣 How would you test for cross-tenant leakage?

Use identical resource IDs across tenants under concurrency and assert that hits, misses, eviction, and invalidation never cross tenants.

#### Interview-ready answer

**Candidate:** Stop serving the affected cache, purge unsafe entries, and treat it as a security incident. The fix is to make tenant identity part of the cache key and authorization context.

```csharp
public readonly record struct TenantCacheKey(
    TenantId TenantId,
    string ResourceType,
    string ResourceId);
```

Prevent omission by requiring a typed key or tenant-bound cache interface rather than accepting arbitrary strings. Derive tenant identity from authenticated context, not user-supplied parameters.

A per-tenant logical cache can use a shared backing store if every physical key is namespaced, access is authorized, encryption/quotas are appropriate, and eviction/invalidation cannot cross namespaces.

Test concurrently with many tenants using identical resource IDs, random schedules, cache hits/misses, eviction, invalidation, retries, and property-based assertions that no response contains another tenant's marker.

---

### 🔵 **S19. The Optimistic Concurrency That Lost an Update**

> Two requests read the same row, modify it, and write. One update overwrites the other silently.
>

#### Follow-up questions and answers

##### 🟣 How does optimistic concurrency fix this?

Compare the originally read version in the update predicate so a stale writer affects zero rows instead of overwriting.

##### 🟣 What does the row version look like?

An application integer is manually incremented; SQL Server rowversion is an automatically generated 8-byte binary token and must not be manually assigned.

##### 🟣 What does the caller do on conflict?

Reload and revalidate intent, merge if safe, or return a conflict. Do not blindly replay a stale business decision.

##### 🟣 When would you use pessimistic locking instead?

For short high-contention transactions where serialization is acceptable; never hold locks across user or network waits.

#### Interview-ready answer

**Candidate:** Store a version token and include the originally read version in the update predicate. Exactly one writer updates; the other affects zero rows and receives a concurrency conflict.

```sql
UPDATE Orders
SET Status = @status, Version = Version + 1
WHERE Id = @id AND Version = @expectedVersion;
```

The SQL shown assumes an application-managed integer counter. SQL Server `rowversion` is an automatically generated 8-byte binary token: omit it from SET, compare it in WHERE, and use OUTPUT inserted.RowVersion to obtain the replacement token. On conflict, the caller reloads current state and either merges/reapplies the intent, asks the user, or returns HTTP 409. Blind automatic retry is unsafe if the business decision depended on stale data.

Use pessimistic locking for short, high-contention transactions where conflicts are frequent and serialized access is acceptable. Avoid holding database locks across network/user interactions.

See [SQL Server rowversion](https://learn.microsoft.com/en-us/sql/t-sql/data-types/rowversion-transact-sql).

---

### 🔵 **S20. The Circuit Breaker That Took Everyone Down**

> A circuit breaker is scoped globally. One tenant's failures open the breaker for all tenants.
>

#### Follow-up questions and answers

##### 🟣 Where should the breaker be scoped?

Scope to the actual failure domain, commonly downstream operation plus tenant/partition when failures are independent.

##### 🟣 What's the cost of per-tenant breakers?

Memory, lifecycle cleanup, low sample counts, and cardinality. Bound retained breaker state and metrics.

##### 🟣 How do you handle a tenant that's always failing?

Quarantine/rate-limit the tenant and isolate its retry/concurrency budget from healthy traffic.

##### 🟣 How do you handle a slow recovery?

Use limited half-open probes and gradual ramp-up rather than releasing all waiting traffic together.

#### Interview-ready answer

**Candidate:** Scope the breaker to the actual failure domain, often downstream endpoint/operation plus partition or tenant when failures are tenant-specific. A global breaker is correct only when the dependency truly fails globally.

Per-tenant breakers consume memory, need enough samples, and can cause high-cardinality state/metrics. Use bounded caches, idle expiry, tenant tiers, or striped grouping where exact isolation is unnecessary.

A permanently failing tenant should be rate-limited/quarantined, fail fast with a clear error, and not consume shared retry/concurrency capacity. Alert on tenant-specific failure without using tenant IDs as unbounded metric labels.

For slow recovery, use half-open probes with limited concurrency, gradual ramp-up, backoff, and health-based recovery rather than releasing all traffic simultaneously.

---

### 🔵 **S21. The Deserialization That Ran Code**

> An attacker sends a crafted payload. The service deserializes it. Code runs on the server.
>

#### Follow-up questions and answers

##### 🟣 What serializers are unsafe by default?

BinaryFormatter and unsafe runtime-type object-graph configurations are unsuitable for untrusted input. Safe serializers can still be made unsafe by converters/type activation.

##### 🟣 How do you deserialize untrusted input safely?

Use explicit DTOs, allow-listed polymorphism, bounded payload/depth/time, and post-parse validation.

##### 🟣 What about type resolution?

Map a fixed discriminator to known DTO types; never activate a payload-supplied CLR type name.

##### 🟣 How would you audit existing deserialization code?

Inventory entry points, serializer settings, converters, callbacks, binders, and reflective activation; add security tests and static-analysis rules.

#### Interview-ready answer

**Candidate:** Legacy object-graph serializers that embed runtime type information, especially BinaryFormatter and unsafe type-name configurations in other serializers, are dangerous for untrusted input. Custom converters and callbacks can also run code.

Use a safe data serializer such as System.Text.Json with explicit DTOs, allow-listed polymorphic types, payload/depth limits, strict validation, and no user-controlled type activation. Treat deserialization as parsing, not object construction of privileged domain behavior.

Type discriminators should map to a fixed dictionary of safe DTO types. Never pass payload-provided names to `Type.GetType` or `Activator`.

Audit by searching serializer APIs, `TypeNameHandling`, binders/resolvers, custom converters, callbacks, `ISerializable`, reflection activation, and all external input entry points. Add SAST rules and malicious-payload tests.

---

### 🔵 **S22. The Trimming That Broke Serialization**

> Publishing with trimming enabled makes the app crash on startup. The serializer can't find a type.
>

#### Follow-up questions and answers

##### 🟣 What does trimming do?

It removes IL/metadata not proven reachable, which can hide reflective serializer members.

##### 🟣 How do you tell it what to keep?

Prefer generated metadata or precise DynamicallyAccessedMembers contracts; use preservation descriptors only when necessary.

##### 🟣 When would you use source generation instead?

When the serializable type graph is known at build time, especially for startup/AOT requirements.

##### 🟣 How do you test trimming compatibility?

Publish the actual trimmed artifact and run startup, round-trip, and polymorphism tests with trim warnings reviewed.

#### Interview-ready answer

**Candidate:** Trimming removes IL/metadata not statically proven reachable. Reflection-based serialization may request constructors or properties whose use the trimmer cannot see.

Prefer analyzable code and source-generated serialization metadata. When reflection is unavoidable, propagate precise `[DynamicallyAccessedMembers]` requirements, use supported preservation descriptors as a last resort, and contain `[RequiresUnreferencedCode]` regions.

Source generation is best when the serializable type graph is known at build time, and it also improves startup and Native AOT compatibility.

Test by publishing the actual trimmed artifact in CI, running startup and round-trip tests for every contract/type, testing polymorphism and optional members, and treating trim warnings as errors after baselining dependencies.

---

### 🔵 **S23. The Hosted Service That Outlived the App**

> A background service keeps running after shutdown. In-flight work is abandoned. The next deploy causes duplicate processing.
>

#### Follow-up questions and answers

##### 🟣 What lifecycle does a hosted service follow?

The host starts/stops owned services; ExecuteAsync observes the stopping token. In .NET 10 its entire body runs as background work.

##### 🟣 How do you drain on shutdown?

Stop admission, complete the writer, and await workers using a separate bounded drain policy rather than immediately canceling all work.

##### 🟣 How do you handle the timeout?

Respect the deadline, leave unfinished durable messages unacknowledged/recoverable, and report incomplete drain.

##### 🟣 How would you test graceful shutdown?

Start a real host, enqueue work, trigger shutdown, and assert admission closure, acknowledgment rules, worker exit, and deadline behavior.

#### Interview-ready answer

**Candidate:** The host calls `StartAsync`, runs `BackgroundService.ExecuteAsync` with a stopping token, then calls `StopAsync` during graceful shutdown. Work must observe cancellation and remain owned/awaited by the service.

On shutdown, stop accepting new items, complete the bounded channel/writer, let consumers drain, and persist or abandon work according to deadline policy. Message handling must be idempotent, and broker acknowledgment should occur only after durable completion.

If the shutdown timeout expires, stop safely, leave unacknowledged work for redelivery, and emit diagnostics. Do not claim completion for abandoned work.

Test with a real host: enqueue work, signal `StopAsync`, assert admission stops, completed work is acknowledged, unfinished work remains recoverable, consumers exit, and the configured deadline is respected.

See [the .NET 10 BackgroundService change](https://learn.microsoft.com/en-us/dotnet/core/compatibility/extensions/10.0/backgroundservice-executeasync-task).

---

### 🔵 **S24. The `ValueTask` Awaited Twice**

> A method returns `ValueTask<int>` from a cache. A caller awaits it twice. The second await returns wrong data or throws.
>

#### Follow-up questions and answers

##### 🟣 Why?

A ValueTask may wrap a reusable IValueTaskSource with a single-consumption contract.

##### 🟣 When is it safe to await twice?

Some Task-backed or synchronous-result representations support it, but callers must follow the API contract rather than assume the backing representation.

##### 🟣 When should an API return `ValueTask`?

Only when frequent synchronous completion and measurements justify the complexity/allocation trade-off.

##### 🟣 What should callers do differently?

Await once immediately; if reusable composition is needed, call AsTask once and reuse that Task.

#### Interview-ready answer

**Candidate:** `ValueTask<T>` may wrap a reusable `IValueTaskSource<T>` that permits only one consumption. It is a struct representing an operation, not necessarily a reusable promise. A second await can fail or observe reused source state.

Repeated await is safe when it wraps a `Task<T>` or synchronous result, but callers should not depend on the hidden representation.

Return `ValueTask<T>` only when synchronous completion is frequent and measurements show avoiding `Task<T>` allocation matters. Otherwise return `Task<T>` for simpler, safer consumption.

Callers should await it once immediately. If multiple awaits/composition are required, call `AsTask()` once and reuse that task, accepting the possible allocation.

---

### 🔵 **S25. The `Task.Run` That Starved the Pool**

> A library method uses `Task.Run` internally around a blocking call. Under load, thread-pool starvation appears in an unrelated part of the app.
>

#### Follow-up questions and answers

##### 🟣 How would you find it?

Correlate worker queueing and blocked stacks with the library call using counters, traces, and incident dumps.

##### 🟣 Why is `Task.Run` in a library usually wrong?

It hides scheduling policy and consumes a pool worker for blocking I/O, competing with unrelated application work.

##### 🟣 When is it acceptable?

Explicit CPU offload or a temporary bounded legacy adapter with a documented capacity policy.

##### 🟣 How would you fix it?

Prefer true async I/O; otherwise isolate blocking work behind bounded dedicated workers or an application-owned scheduler.

#### Interview-ready answer

**Candidate:** I would correlate thread-pool queue length, worker count, request latency, and blocked-thread stacks. A trace/dump would show many workers inside the same blocking call launched through `Task.Run` while unrelated continuations wait.

General libraries should not choose thread-pool scheduling for the caller, and wrapping blocking I/O consumes a worker for the entire wait. It is acceptable for explicit CPU-bound offload at an application boundary, or as a temporary bounded adapter around unavoidable legacy blocking code.

The preferred fix is a true async dependency/API. Otherwise expose the synchronous operation and let the application schedule it, or isolate it behind a bounded queue/dedicated workers with timeouts, cancellation, capacity planning, and instrumentation.

---

### 🔵 **S26. The Semaphore That Never Released**

> A service's throughput slowly degrades over hours. Restarting fixes it. A `SemaphoreSlim` was used to limit concurrency.
>

#### Follow-up questions and answers

##### 🟣 How would you detect it?

Track successful waits versus releases and wait duration; inspect stalled WaitAsync callers in dumps.

##### 🟣 How would you make the release guaranteed?

Place Release in finally after a successful acquisition, or return an owned releaser token.

##### 🟣 What's the difference from a memory leak?

It loses logical permits and throughput; a memory leak retains live objects. Both can occur together.

#### Interview-ready answer

**Candidate:** Track acquisition count, release count, current permits, wait duration, timed-out waiters, and active operations. During degradation, capture dumps showing many tasks in `WaitAsync` and inspect every control path after successful acquisition.

```csharp
await semaphore.WaitAsync(cancellationToken);
try
{
    await WorkAsync(cancellationToken);
}
finally
{
    semaphore.Release();
}
```

Release only after acquisition succeeds. Encapsulate the pattern in a helper/releaser to make misuse harder.

A semaphore leak loses logical capacity, so throughput declines while memory may remain stable. A memory leak retains objects and increases live memory. Both can coexist, and both often recover after restart.

---

### 🔵 **S27. The `AsyncLocal` That Didn't Propagate**

> A correlation ID is set in middleware. Some background work loses it. Logs can't be correlated.
>

#### Follow-up questions and answers

##### 🟣 How does `AsyncLocal` propagate?

AsyncLocal values flow with ExecutionContext across ordinary awaits, with scoped restoration rather than arbitrary shared-variable semantics.

##### 🟣 What about `Task.Run`?

Task.Run normally captures ExecutionContext unless flow is suppressed.

##### 🟣 What about `ConfigureAwait(false)`?

It changes continuation scheduling, not normal ExecutionContext/AsyncLocal flow.

##### 🟣 What's the fix?

Propagate metadata explicitly in durable queued work and establish a new activity/logging scope in the worker. Clearing the parent's value does not retroactively erase an already captured child context.

#### Interview-ready answer

**Candidate:** `AsyncLocal<T>` flows through `ExecutionContext` across normal awaits and normally into `Task.Run`. `ConfigureAwait(false)` changes continuation scheduling/context capture, not `ExecutionContext` flow, so it normally does not remove `AsyncLocal` values.

Values are lost when execution-context flow is suppressed, unsafe thread-pool APIs/native threads are used, a queue does not carry/restore the required context, or code reads request-owned mutable state after its scope ends. Clearing an AsyncLocal in the parent does not retroactively erase an already captured child ExecutionContext.

The fix is not to rely solely on ambient request state for durable background work. Propagate trace/correlation metadata explicitly in the queued message, start a new activity in the worker with parent/link context, and use logging scopes there. Avoid unowned fire-and-forget work.

See [ExecutionContext flow](https://learn.microsoft.com/en-us/dotnet/standard/asynchronous-programming-patterns/executioncontext-synchronizationcontext).

---

### 🔵 **S28. The Static Init Deadlock**

> Two types reference each other's static fields. Under some conditions the type initializer throws or hangs.
>

#### Follow-up questions and answers

##### 🟣 What's happening?

Circular initialization can expose partial/default state; blocking or recursive factories can hang or fail initialization.

##### 🟣 What is `beforefieldinit`?

A metadata flag permitting relaxed timing at or before the first static-field access, not an exact eager-init promise.

##### 🟣 When does the CLR run a static constructor?

Without relaxed semantics, runtime triggers include first relevant static access or instance construction; exact rules have nuances. Do not depend on incidental cross-type ordering.

##### 🟣 How would you break the cycle?

Remove the cross-dependency, centralize immutable creation, or move it to composition/DI.

##### 🟣 When would you prefer `Lazy<T>`?

For optional expensive deferred creation with explicit publication/failure semantics. Lazy does not fix a logical cycle.

#### Interview-ready answer

**Candidate:** Type initialization is serialized by the runtime. Circular initialization can expose default/partially initialized values, block across threads, or cause `TypeInitializationException`; a throwing type initializer generally poisons the type for that runtime context.

`beforefieldinit` allows the runtime to initialize a type any time before first static-field access. An explicit static constructor removes that relaxed semantic and causes initialization before first static member access/instance creation as specified by the runtime rules.

Break the cycle by removing static cross-dependencies, moving construction to the composition root, using dependency injection/factories, or consolidating immutable initialization order.

Use `Lazy<T>` when initialization is expensive, optional, needs thread-safe one-time creation, or should defer until first use. It does not make a logical dependency cycle correct; the value factories must still avoid recursive access.

---

### 🔵 **S29. The ArrayPool That Returned Dirty Data**

> A pooled buffer still contains the previous request's data. Occasionally a response contains another user's data.
>

#### Follow-up questions and answers

##### 🟣 What's the root cause?

Reused storage contains old data, and code exposes unwritten bytes or uses rented capacity rather than valid output length.

##### 🟣 When would you reset — on rent or on return?

Initialize on rent when required; explicitly wipe sensitive data before return. Return(clearArray:true) alone is not a universal secure-erasure guarantee if the pool discards the array.

##### 🟣 How would you test for this?

Use a sentinel-filled test pool and test partial writes, failure, cancellation, and concurrency; export only the written slice.

##### 🟣 What's the security implication?

Cross-user disclosure is a security incident requiring containment and an exposure review.

#### Interview-ready answer

**Candidate:** `ArrayPool<T>.Rent` returns reusable storage that may be larger than requested and contains old data. The code likely exposed unwritten bytes, used `buffer.Length` rather than the valid count, or failed to clear sensitive content before return.

Explicitly wipe sensitive bytes before returning the buffer. Return(clearArray: true) clears buffers retained for reuse, but its contract permits leaving discarded buffers unchanged; it is not a universal secure-erasure guarantee. Clear the exact working region on rent when the algorithm requires zero initialization. For maximum assurance, do both where justified, recognizing the performance cost.

Always track valid length and serialize only `buffer[..written]`. Test with a custom pool prefilled with distinctive tenant patterns, partial writes, exceptions, cancellation, and concurrency. Assert no sentinel appears outside the valid output.

This is a cross-tenant confidential-data exposure and should be handled as a security incident.

See [ArrayPool return/clearing semantics](https://learn.microsoft.com/en-us/dotnet/api/system.buffers.arraypool-1.return?view=net-10.0).

---

### 🔵 **S30. The LOH Fragmentation OOM**

> A service runs fine in dev but OOMs in a container with a 1 GB limit. GC runs constantly.
>

#### Follow-up questions and answers

##### 🟣 What's the LOH?

The LOH generally stores objects at least about 85,000 bytes and is collected with generation 2.

##### 🟣 How do large buffers fragment the heap?

Different large allocation sizes and pins can leave gaps; LOH is not routinely compacted like small-object regions.

##### 🟣 What are your options?

Stream/chunk, bound concurrency/retention, reuse size-classed buffers, reduce pins, and consider tactical compaction only after measurement.

##### 🟣 How would you measure it?

Measure allocation/live set, fragmentation, Gen2 pauses, pins, pool retention, native/RSS, and container limits together.

#### Interview-ready answer

**Candidate:** The large object heap generally receives allocations around 85 KB and above. Large objects are collected with generation 2 and historically compact less frequently, so variable-size allocation/free patterns and pinning can leave unusable gaps. Container memory limits also include native memory, stacks, code, and runtime overhead.

Options include streaming/chunking, bounded concurrency, reusing or pooling large buffers with retention limits, using fixed size classes, avoiding repeated materialization, reducing pinning, and setting cache/queue bounds. LOH compaction may be a tactical tool, not the primary design.

Measure allocation rate, LOH size, fragmentation, Gen2 frequency/pause time, live heap after GC, pinned objects, pool retention, process RSS, and container working-set/limit events using counters, traces, gcdumps, and dumps under representative load.

---

### 🔵 **S31. The Feature Flag Per-Request**

> A feature flag is checked on every request. Under load, latency spikes.
>

#### Follow-up questions and answers

##### 🟣 What's happening?

Remote evaluation, contention, parsing, or targeting work has become a request-path dependency.

##### 🟣 How would you cache the evaluation?

Cache definitions locally and evaluate locally; cache results only with correct scope, bounded size, and all relevant targeting inputs.

##### 🟣 How do you handle flag changes?

Refresh in the background, atomically publish validated versions, and define staleness/last-known-good behavior.

##### 🟣 What if the flag is per-user?

Do not cache user results indefinitely. Use bounded short-lived keys including targeting attributes and avoid user-ID metric dimensions.

#### Interview-ready answer

**Candidate:** Evaluation may perform remote I/O, lock a shared SDK state, parse configuration, or create high-cardinality targeting work on every request. The flag system has become a synchronous dependency in the critical path.

Cache flag definitions locally with background refresh and evaluate locally. For global flags, cache the evaluated value/version. Apply changes atomically and define maximum staleness, last-known-good behavior, and startup failure policy.

For per-user flags, do not cache every user indefinitely. Cache definitions/segments, use bounded short-lived result caching only when targeting inputs and privacy allow it, and include all targeting attributes in the key. Never use unbounded user IDs as metric dimensions.

---

### 🔵 **S32. The Health Check That Caused an Outage**

> A liveness probe checks the database. The database is slow. The orchestrator kills all pods. The service goes down entirely.
>

#### Follow-up questions and answers

##### 🟣 What's wrong?

Liveness depends on a shared external slowdown, so synchronized restarts worsen the outage.

##### 🟣 Difference between liveness and readiness?

Liveness decides whether restart can repair the process; readiness decides whether it should receive traffic.

##### 🟣 What should each check?

Keep liveness cheap and local. Readiness may reflect critical dependency/admission state with cautious limits; use startup probes for initialization.

##### 🟣 How do you avoid cascading failure?

Avoid expensive probes, tune thresholds, drain rather than restart for dependency failure, and use backpressure/breakers with dependency monitoring.

#### Interview-ready answer

**Candidate:** Liveness incorrectly depends on an external service. A shared database slowdown makes every pod report dead, causing synchronized restarts and more load.

Liveness answers whether the process is irrecoverably stuck and should be restarted. It should be cheap and mostly self-contained. Readiness answers whether the instance should receive traffic and may include critical dependency/admission state, but with cautious timeouts and failure thresholds.

Use startup probes for slow initialization, stagger thresholds, remove unhealthy pods from traffic without immediate restart, apply circuit breakers/backpressure, and preserve enough capacity for recovery. Monitor the dependency separately and avoid probes that perform expensive queries.

---

### 🔵 **S33. The Framework Upgrade That Broke Everything**

> An upgrade from .NET 6 to .NET 10 breaks a dozen dependencies. Some have no compatible version.
>

#### Follow-up questions and answers

##### 🟣 What's the risk?

Dependency/runtime incompatibilities, changed defaults, unsupported old platforms, and deployment/security risks.

##### 🟣 How do you isolate the blockers?

Inventory transitive dependencies and build minimal reproductions; classify each blocker and assign an owner.

##### 🟣 What if a dependency can't be upgraded?

Replace, upgrade, fork with ownership, or isolate behind a stable out-of-process boundary with an exit date.

##### 🟣 How do you sequence the upgrade?

Migrate foundations and vertical slices in waves, test published artifacts/contracts, canary, and preserve rollback.

#### Interview-ready answer

**Candidate:** Risks include unsupported runtime behavior, source/binary breaks, changed defaults, removed APIs, transitive dependency conflicts, deployment incompatibility, and security exposure if the old framework is already unsupported.

Inventory the dependency graph and classify each blocker as upgrade, replacement, fork, adapter, sidecar/out-of-process isolation, or accepted exception with an exit date. Build a minimal reproduction for each uncertain dependency.

Upgrade shared leaf libraries first, multi-target temporarily, then migrate vertical slices/services. Run API compatibility, serialization, integration, performance, and deployment tests. Canary production and preserve rollback.

If a dependency cannot move, isolate it behind a stable boundary or separate process while replacing it. Do not hold the entire solution hostage indefinitely without an owner and deadline.

---

### 🔵 **S34. The Benchmark vs Production Gap**

> A benchmark shows a 5× speedup but production shows no improvement.
>

#### Follow-up questions and answers

##### 🟣 How would you explain it?

The optimized method may be a small fraction of request cost; Amdahl's law limits the total benefit.

##### 🟣 What's missing from the benchmark?

Realistic input, contention, I/O, cache state, allocation survival, JIT state, and production concurrency.

##### 🟣 What would you measure instead?

Profile the deployed path and measure throughput, tail latency, queueing, GC, dependency spans, retries, and errors.

#### Interview-ready answer

**Candidate:** The optimized method may be a tiny fraction of end-to-end latency. Production may be dominated by I/O, locks, queuing, GC, cache misses, database work, retries, connection pools, or downstream throttling. The benchmark may also use unrealistic data, warm steady-state JIT, one thread, hot caches, and no allocation survival.

I would profile production to verify the call path and percentage of cost, then measure request throughput, P50/P95/P99, queue time, saturation, allocation/GC, dependency spans, and error/retry rate under representative concurrency. Keep the microbenchmark as a regression test for the method, not proof of user-visible benefit.

---

### 🔵 **S35. The Record with a Mutable Collection Key**

> A record with a `List<T>` member is used as a dictionary key. Two "equal" records aren't equal. Then someone mutates the list and the hash changes.
>

#### Follow-up questions and answers

##### 🟣 What's wrong?

List member equality is normally identity-based. Mutation changes a custom content hash, not necessarily the list's default identity hash; distinguish these cases.

##### 🟣 How would you fix equality?

Use an immutable structural snapshot with explicitly chosen sequence/set/multiset semantics.

##### 🟣 How would you fix hashing?

Hash the same immutable components with the same comparer/order as equality; never persist ordinary GetHashCode.

##### 🟣 What if the collection must be mutable?

Keep the mutable domain object separate and key by immutable identity or a snapshot. ConcurrentDictionary cannot repair mutable-key semantics.

#### Interview-ready answer

**Candidate:** Record equality delegates to each component's equality. Two separate `List<T>` instances normally use reference equality, so equal contents do not make the records equal. If custom hashing enumerates the list, mutating it after insertion changes the key's hash and corrupts dictionary lookup semantics.

Define a separate immutable key with explicit structural equality. Decide whether sequence order matters and make equality and hashing use the same canonical semantics.

```csharp
using System.Collections.Immutable;

public readonly record struct LineKey(Guid ProductId, int Quantity);

public sealed class OrderKey : IEquatable<OrderKey>
{
    private readonly ImmutableArray<LineKey> _lines;

    public OrderKey(IEnumerable<LineKey> lines)
    {
        ArgumentNullException.ThrowIfNull(lines);

        _lines = lines.ToImmutableArray();
    }

    public bool Equals(OrderKey? other) => other is not null
        && _lines.SequenceEqual(other._lines);
    public override bool Equals(object? obj) => obj is OrderKey other && Equals(other);
    public override int GetHashCode()
    {
        var hash = new HashCode();
        foreach (LineKey line in _lines) hash.Add(line);
        return hash.ToHashCode();
    }
}
```

If the domain collection must remain mutable, do not use that mutable object as a key. Use immutable identity/version, create a snapshot key at insertion, or reindex explicitly after controlled mutation. A concurrent dictionary does not solve mutable-key semantics.

### Quick Revision

#### 30-second answer

Lead with the symptom and invariant, verify evidence before choosing a fix, and explain trade-offs and failure boundaries. Keep work, subscriptions, buffers, and scopes owned. Bound admission and retries, make external effects idempotent, and validate fixes with targeted tests plus representative production telemetry.

---
