# JavaScript & TypeScript — Interview Question Bank

**Purpose:** A curated, interview-ready question bank covering JavaScript and TypeScript language semantics, runtime behavior, asynchronous programming, type-system design, build and package concerns, and production engineering. It progresses from foundational concepts to senior, lead, and architect-level judgment. Questions emphasize clear objectives, practical implications, trade-offs, failure modes, and production diagnostics.

**How to use:** Difficulty markers indicate the expected depth: [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Scenario questions ask candidates to diagnose or design under realistic constraints; code questions ask candidates to reason about behavior and propose a defensible fix. Follow-up bullets are discussion prompts, not mandatory subquestions. This bank focuses on JavaScript and TypeScript language/platform concerns; browser/HTTP and .NET topics belong in separate banks.

---

## Table of Contents

1. [Language & Runtime Fundamentals](#1-language--runtime-fundamentals)
2. [Values, Types & Coercion](#2-values-types--coercion)
3. [Variables, Scope & Hoisting](#3-variables-scope--hoisting)
4. [Functions, Closures & `this`](#4-functions-closures--this)
5. [Objects, Arrays & Collections](#5-objects-arrays--collections)
6. [Strings, Numbers & Unicode](#6-strings-numbers--unicode)
7. [Prototypes, Classes & the Object Model](#7-prototypes-classes--the-object-model)
8. [Error Handling](#8-error-handling)
9. [Asynchronous JavaScript](#9-asynchronous-javascript)
10. [Event Loop, Browser & Node Concurrency](#10-event-loop-browser--node-concurrency)
11. [Modules](#11-modules)
12. [TypeScript Fundamentals](#12-typescript-fundamentals)
13. [Narrowing, Control Flow & Type Guards](#13-narrowing-control-flow--type-guards)
14. [Generics & Type-Level Design](#14-generics--type-level-design)
15. [Utility, Derived & Advanced Types](#15-utility-derived--advanced-types)
16. [TypeScript Classes](#16-typescript-classes)
17. [Runtime Boundaries & Validation](#17-runtime-boundaries--validation)
18. [Memory Management](#18-memory-management)
19. [Performance & Profiling](#19-performance--profiling)
20. [Metaprogramming](#20-metaprogramming)
21. [Security](#21-security)
22. [Build & Bundle](#22-build--bundle)
23. [Package & Dependency Design](#23-package--dependency-design)
24. [Node.js Backend Concerns](#24-nodejs-backend-concerns)
25. [Testing](#25-testing)
26. [Code Quality & Static Analysis](#26-code-quality--static-analysis)
27. [Migration & Modernization](#27-migration--modernization)
28. [Senior & Architect Decisions](#28-senior--architect-decisions)
29. [Code Reading & Debugging](#29-code-reading--debugging)
30. [Scenario-Based Interviews](#30-scenario-based-interviews)

---

## 1. Language & Runtime Fundamentals

### Q1.1 [J] — JavaScript and TypeScript
**How do JavaScript and TypeScript differ, and what problems does TypeScript solve?**
- Distinguish static type checking and editor tooling from runtime behavior; TypeScript types are generally erased from emitted JavaScript.
- What risks remain even when a project compiles without type errors?

### Q1.2 [J] — ECMAScript
**What is ECMAScript, and how does it relate to JavaScript implementations?**
- Explain the relationship between the language specification, engines, and host environments.
- How would you verify whether a syntax feature is supported by the target browsers or Node.js versions?

### Q1.3 [J] — Runtime Environments
**What does a runtime environment provide, and how do browser and Node.js environments differ?**
- Separate language features from host APIs such as the DOM, timers, filesystem access, and networking.
- Why can code that type-checks or works in one runtime still fail in another?

### Q1.4 [M] — Language Features and Host APIs
**How would you distinguish a JavaScript language feature from a host-provided API? Give examples and explain the practical consequences.**
- Consider portability, feature detection, polyfills, and runtime/version support.

### Q1.5 [M] — Strict Mode
**What does strict mode change, when does it apply, and how does it affect debugging?**
- Explain how ECMAScript modules differ from classic scripts with respect to strict mode.
- Which classes of mistakes become errors rather than being silently tolerated?

### Q1.6 [S] — Execution Model for a C# Developer
**How would you explain JavaScript's execution and object model to a C# developer without implying that JavaScript is simply single-threaded in every environment?**
- Clarify dynamic typing, prototypal inheritance, call-stack execution, asynchronous host work, and the availability of workers or Node worker threads.
- Which assumptions transfer from C# and which need to be re-evaluated?

### Q1.7 [L] — Choosing JavaScript or TypeScript
**Scenario:** A team is starting a long-lived application with browser and Node.js components. Team experience is mixed, delivery speed matters, and several packages will be shared.

**Question:** How would you choose the language strategy and migration or adoption approach?
- Consider application lifetime, team size, public contracts, tooling, runtime validation, build complexity, and hiring/onboarding costs.
- What evidence would justify the decision, and how would you revisit it if the costs change?

---

## 2. Values, Types & Coercion

### Q2.1 [J] — Primitive Types
**What are JavaScript's primitive types, and how do primitives differ from objects?**
- Include `string`, `number`, `bigint`, `boolean`, `undefined`, `symbol`, and `null`.
- Explain value semantics and the fact that wrapper objects such as `new String("x")` are not the same as primitive values.

### Q2.2 [J] — `null` and `undefined`
**How do `null` and `undefined` differ, and how should APIs use them consistently?**
- Discuss absent properties, uninitialized values, explicit absence, optional parameters, and JSON serialization behavior.
- When could collapsing the two with a loose equality check be intentional?

### Q2.3 [J] — `typeof` and Type Quirks
**What does `typeof` return for common values, and where can its result mislead you?**
- Include `typeof null`, arrays, functions, `NaN`, and `bigint`.
- Which checks are better suited to `Array.isArray`, `Number.isNaN`, or explicit null checks?

### Q2.4 [M] — Truthiness
**What values are falsy in JavaScript, and how can truthiness checks accidentally reject valid data?**
- Distinguish `0`, `-0`, `0n`, `NaN`, `""`, `null`, `undefined`, and `false` from truthy empty arrays and objects.
- When is an explicit presence check clearer than `if (value)`?

### Q2.5 [M] — Type Coercion
**How does implicit coercion occur in comparisons, arithmetic, and string operations, and how do you make it predictable?**
- Explain selected examples involving `+`, numeric conversion, and comparison.
- What lint rules or code-review conventions reduce surprising coercion without banning useful language features indiscriminately?

### Q2.6 [M] — Equality
**How do `===`, `==`, and `Object.is` differ, and what equality policy would you use in ordinary application code?**
- Explain the deliberate `value == null` idiom, which matches `null` and `undefined`, and the distinct treatment of `NaN` and signed zero by `Object.is`.
- When is identity comparison insufficient for domain values?

### Q2.7 [S] — `NaN` and Numeric Validity
**What is `NaN`, why does `NaN === NaN` evaluate to `false`, and how should numeric inputs be validated?**
- Distinguish `Number.isNaN` from coercive global `isNaN`.
- Explain why a result can become `NaN` far from the original invalid input and how to fail close to the boundary.

### Q2.8 [S] — Floating-Point Arithmetic and Money
**Why can ordinary JavaScript arithmetic produce unexpected decimal results, and how would you represent monetary values reliably?**
- Discuss IEEE 754 binary floating-point, rounding policy, integer minor units, range limits, and decimal libraries.
- How do currency, scale, rounding rules, and serialization affect the design?

### Q2.9 [S] — Safe Integers and `BigInt`
**What does it mean for an integer to be safe, and when would `BigInt` be appropriate?**
- Compare supported ranges, arithmetic, serialization, and interoperability with `number`.
- Why should identifiers not automatically be converted to numbers just because they contain digits?

### Q2.10 [S] — Coercion Defect
**Scenario:** A request validator accepts values such as empty strings or booleans for a numeric field because it relies on loose comparisons or implicit conversion.

**Question:** How would you trace the coercion path and make the validation contract explicit?
- Which accepted values are intentional, and which should be rejected?
- Where should parsing, range checks, and error reporting occur?

### Q2.11 [S] — Numeric Contamination
**Scenario:** A total becomes `NaN` intermittently and later calculations silently propagate the invalid value.

**Question:** How would you locate the first invalid value, prevent contamination, and verify the repair?
- Consider validation at external boundaries, `Number.isFinite`, instrumentation, and tests for malformed inputs.

### Q2.12 [L] — Type and Equality Conventions
**Scenario:** You are defining JavaScript standards for several teams that own APIs, UI code, and data-processing utilities.

**Question:** Which rules would you standardize for coercion, equality, numeric parsing, identifiers, and monetary values, and where would you allow exceptions?
- Explain how rules will be enforced through linting, tests, and review rather than documented only in a style guide.

---

## 3. Variables, Scope & Hoisting

### Q3.1 [J] — `const`, `let`, and `var`
**How do `const`, `let`, and `var` differ in scope, initialization, and reassignment?**
- Clarify that `const` prevents rebinding, not mutation of an object it references.
- What role should each declaration form have in modern code?

### Q3.2 [J] — Scope
**What are global, function, block, and lexical scope, and how do they affect name resolution?**
- Explain nested scopes and the risk of accidental global state.

### Q3.3 [M] — Shadowing
**What is variable shadowing, and when does it improve readability versus hide a defect?**
- Discuss nested callbacks, loop variables, and linting for confusing redeclarations.

### Q3.4 [M] — Hoisting and the Temporal Dead Zone
**How do declaration instantiation and the Temporal Dead Zone affect `var`, `let`, `const`, and function declarations?**
- Distinguish declarations being processed before execution from bindings being safely readable.
- What errors should you expect when accessing a lexical binding before initialization?

### Q3.5 [S] — Immutability by Default
**What benefits and limitations come from preferring `const` and immutable update patterns?**
- Distinguish immutable bindings from deeply immutable data.
- When can defensive copying or immutability conventions create unnecessary cost?

### Q3.6 [S] — Loop Callback Capture
**Scenario:** Callbacks scheduled inside a loop all observe the same final counter value.

**Question:** Explain the scope and closure behavior, then propose the smallest safe fix and the clearest modern fix.
- Compare `var` with a per-iteration `let` binding.
- How would you test the behavior without relying on arbitrary timer delays?

### Q3.7 [S] — Environment-Specific Initialization Bug
**Scenario:** A defect appears only in a bundled or production build, and the team suspects hoisting or declaration order.

**Question:** How would you verify the cause instead of assuming it is hoisting?
- Inspect emitted code, module cycles, initialization order, and environment-specific transforms.
- What coding conventions make initialization dependencies more explicit?

### Q3.8 [L] — Declaration Standards
**Scenario:** You are introducing variable-declaration standards in an older codebase with many `var` declarations and broad mutable state.

**Question:** What would you enforce automatically, what would you migrate incrementally, and what exceptions would you permit?
- Consider lint autofixes, scope risk, and limiting the size of unrelated refactors.

---

## 4. Functions, Closures & `this`

### Q4.1 [J] — Function Forms
**How do function declarations and function expressions differ in syntax, initialization, and common use?**
- What changes when the expression is assigned to a `const` binding?

### Q4.2 [J] — Arrow Functions
**How do arrow functions differ from ordinary functions in `this`, `arguments`, constructability, and syntax?**
- When can an arrow function be the wrong choice for an object method or constructor-like API?

### Q4.3 [M] — Parameters and Higher-Order Functions
**How do default parameters, rest parameters, callbacks, first-class functions, and higher-order functions support reusable function design?**
- Discuss default values for `undefined` versus `null`, and avoid treating every callback as inherently problematic.

### Q4.4 [S] — Closures
**What is a closure, what does it retain, and how can it be useful or risky?**
- Use examples such as encapsulated state, factories, and event handlers.
- How can closure retention contribute to memory growth, and how would you verify that it is a real leak?

### Q4.5 [S] — `this` Binding
**How is `this` determined for a regular function call, and how do method calls, detached callbacks, `call`, `apply`, and `bind` affect it?**
- Address strict-mode behavior and why arrow functions use lexical `this` instead of dynamic binding.
- When would binding a method once be preferable to creating a new wrapper on every call?

### Q4.6 [S] — Detached Method
**Scenario:** A method returns the expected result when called as `object.method()`, but fails after being passed to a callback API.

**Question:** Diagnose how the call-site changed `this` and compare the available fixes.
- Consider binding, a wrapper function, or an arrow field where appropriate.
- What lifecycle or allocation trade-offs matter in a frequently created class instance?

### Q4.7 [L] — Function Design Review
**Scenario:** A codebase has deeply nested callbacks, functions with many responsibilities, inconsistent error contracts, and implicit dependence on `this`.

**Question:** What would you prioritize in a function-design review, and how would you distinguish correctness problems from stylistic preferences?
- Consider cohesion, explicit dependencies, testability, API contracts, and compatibility.

---

## 5. Objects, Arrays & Collections

### Q5.1 [J] — Object Literals and Properties
**How do object literals, shorthand properties, computed property names, and methods work?**
- What values are allowed as property keys, and how are non-symbol keys represented?

### Q5.2 [M] — Destructuring, Spread, and Rest
**How do destructuring, spread syntax, and rest syntax behave for objects and arrays?**
- Discuss defaults, missing properties, evaluation order, and shallow copying.
- What can make a spread operation misleading when nested mutable objects are present?

### Q5.3 [M] — Optional Chaining and Nullish Coalescing
**How do `?.` and `??` differ from ordinary property access and `||`?**
- Give examples where `0`, `false`, or `""` are valid values that should not trigger a fallback.

### Q5.4 [S] — Copying Data
**How would you choose between a shallow copy, a deep-copy strategy, `structuredClone`, and JSON serialization?**
- Consider supported value types, cycles, functions, prototypes, class instances, transferables, and environment support.
- Why is “deep clone every update” not a universal state-management solution?

### Q5.5 [S] — Copying Defect
**Scenario:** Spreading an object appears to create independent state, but changing a nested property also changes the original object.

**Question:** Explain the aliasing and reference-sharing behavior and propose a targeted immutable update.
- When would structural sharing be preferable to cloning the entire graph?

### Q5.6 [S] — `Map`, `Set`, and Object Keys
**When would you choose a `Map` or `Set` over a plain object or array?**
- Explain key identity, insertion order, lookup semantics, and typical use cases without making unsupported universal performance claims.
- Why does a newly created object with the same fields not retrieve an entry keyed by another object?

### Q5.7 [S] — Weak Collections
**How do `WeakMap` and `WeakSet` differ from their strong-reference counterparts, and what use cases suit them?**
- Explain why weak collections are not enumerable and how they can associate metadata with object lifetimes.

### Q5.8 [S] — Iterables, Iterators, and Generators
**How do the iterable and iterator protocols work, and what do generator functions add?**
- Discuss lazy production, early termination, resource cleanup, and when an array is simpler.

### Q5.9 [S] — Async Iteration and Streaming
**How do async iterables and `for await...of` support streaming, and how do they differ from collecting all results in memory first?**
- How can consumer speed, cancellation, and source cleanup affect the design?

### Q5.10 [S] — Array Processing Choices
**How would you choose among `map`, `filter`, `reduce`, `find`, `some`, `every`, and explicit loops?**
- Identify which common methods mutate the receiver and which return a new value; include methods such as `sort`, `reverse`, `splice`, and their copying alternatives where available.
- How do readability, early exits, intermediate allocations, and measured performance affect the choice?

### Q5.11 [S] — Large Collection Processing
**Scenario:** A browser or Node.js process must process millions of records, but processing the full collection at once causes high memory use or stalls responsiveness.

**Question:** Compare streaming or lazy iteration, bounded batches, chunking with event-loop yields, and worker-based processing.
- Which approach addresses memory, which addresses responsiveness, and which addresses CPU parallelism?
- What limits, cancellation behavior, and metrics would you add?

### Q5.12 [S] — Array and Map Lookup Defect
**Scenario:** A lookup by a reconstructed object fails even though its fields match the stored key.

**Question:** Explain identity semantics and select a better key or comparison model for the domain.
- Would a stable primitive ID, composite key, or explicit value-comparison layer fit best?

### Q5.13 [L] — Collection Conventions
**Scenario:** Multiple teams use inconsistent mutation patterns, array pipelines, and ad hoc collection utilities.

**Question:** Which conventions would improve correctness and maintainability, and which choices should remain context-dependent?
- Explain how you would use code review, linting, benchmarks, and examples without forcing a single style onto every algorithm.

---

## 6. Strings, Numbers & Unicode

### Q6.1 [M] — Template Literals and String Immutability
**What do template literals support, and what does string immutability imply for string-processing code?**
- Distinguish interpolation from safe output encoding; interpolation alone does not make untrusted content safe for HTML, SQL, or other contexts.
- When can repeated concatenation or intermediate strings become a measured performance concern?

### Q6.2 [S] — Unicode Representations
**Why is a JavaScript string not necessarily a sequence of user-perceived characters, and how do UTF-16 code units, code points, and grapheme clusters differ?**
- Discuss `.length`, code-point iteration, combining marks, emoji sequences, normalization, and locale-sensitive text handling.
- Which representation should be used for a particular requirement such as storage limits, cursor movement, or visible-character counts?

### Q6.3 [S] — Unicode Length Defect
**Scenario:** A form rejects or truncates a visible character because the length calculation does not match what users perceive as one character.

**Question:** Clarify the actual length requirement and choose an appropriate Unicode-aware implementation.
- Why might `[...text].length` still differ from grapheme-cluster count?
- How would you test combining marks, emoji modifiers, and joined emoji sequences?

### Q6.4 [S] — Numeric Display and Localization
**How would you format numbers for display without confusing presentation with numeric storage or computation?**
- Consider `Intl.NumberFormat`, locale, currency, rounding, and stable machine-readable serialization.
- Why should formatted strings generally not be used as internal numeric values or identifiers?

### Q6.5 [L] — String, Number, and Identifier Standards
**Scenario:** A platform handles international names, money, external IDs, and numeric measurements across browser and Node.js components.

**Question:** Propose consistent policies for Unicode length, normalization, numeric precision, display formatting, and identifier representation.
- Which requirements should be explicit in contracts rather than left to individual callers?

---

## 7. Prototypes, Classes & the Object Model

### Q7.1 [J] — Prototype Chain
**What is the prototype chain, and how does property lookup use it?**
- Explain the distinction between an object's prototype and a constructor's `prototype` property.
- How do own properties interact with inherited properties?

### Q7.2 [J] — Constructor Functions and Classes
**How do constructor functions and class syntax relate to JavaScript's prototype-based object model?**
- Discuss instance methods, prototype methods, static members, and the fact that class syntax does not turn JavaScript into a classical nominal object model.

### Q7.3 [M] — Instance and Static Members
**When should behavior or state be an instance member versus a static member?**
- How can static mutable state introduce coupling or test-order problems?

### Q7.4 [S] — Runtime Privacy
**How do JavaScript private fields such as `#value` differ from TypeScript's `private` modifier?**
- Distinguish runtime-enforced private fields from TypeScript access checks that are normally erased during compilation.
- What compatibility or testing considerations matter when choosing an encapsulation mechanism?

### Q7.5 [S] — Composition and Inheritance
**When is composition preferable to inheritance, and when is inheritance still a reasonable design?**
- Consider substitutability, shared behavior, extension points, lifecycle coupling, and the cost of deep class hierarchies.

### Q7.6 [S] — Property Descriptors and Accessors
**What can property descriptors, getters, and setters control, and what risks do they introduce?**
- Discuss enumerability, configurability, writability, lazy computation, unexpected side effects, and debugging complexity.

### Q7.7 [S] — Prototype Pollution
**What is prototype pollution, how can unsafe property assignment or merging enable it, and how should untrusted object data be handled?**
- Consider inherited enumerable properties, dangerous keys, safe dictionaries, allowlists, and tested merge utilities.
- Why is `Object.create(null)` useful in some cases but not a complete substitute for validating input?

### Q7.8 [S] — Unsafe Merge Scenario
**Scenario:** A configuration loader merges user-controlled JSON into a shared options object, and attacker-controlled keys can alter inherited behavior.

**Question:** How would you establish exploitability, fix the merge safely, and prevent similar defects from returning?
- Which security tests, dependency checks, and code-search rules would you add?

### Q7.9 [L] — Domain Model Design
**Scenario:** A proposed domain model uses a deep inheritance hierarchy with base classes that accumulate conditionals for many products.

**Question:** How would you evaluate the model and guide the team toward a maintainable design?
- Explain how domain invariants, composition, interfaces, and migration cost would shape your recommendation.

---

## 8. Error Handling

### Q8.1 [J] — Errors and `try`/`catch`/`finally`
**How are errors represented and thrown in JavaScript, and how do `try`, `catch`, and `finally` behave?**
- Why should code normally throw `Error` objects rather than arbitrary values?
- What happens when `finally` itself throws or returns in ways that affect control flow?

### Q8.2 [M] — Custom Errors and Context
**When should you create a custom error type, and what context should an error preserve as it propagates?**
- Consider `cause`, stable error codes, operational versus programmer errors, and avoiding secrets or sensitive payloads in messages.

### Q8.3 [S] — Error Propagation
**How should errors propagate through layers, and how do you distinguish an expected domain failure from an unexpected defect?**
- When should a layer translate an error, add context, retry, or allow it to propagate unchanged?
- How do you avoid logging the same error repeatedly at every layer?

### Q8.4 [S] — Async Failures
**How do exceptions and Promise rejections behave across `async` functions, callback APIs, and event handlers?**
- How would you detect and handle unhandled rejections without treating a process-wide handler as a substitute for local error handling?

### Q8.5 [S] — Aggregating Failures
**How would you represent and handle multiple failures from concurrent operations?**
- Compare fail-fast behavior with collecting outcomes, including `AggregateError`, `Promise.allSettled`, and domain-specific result types.

### Q8.6 [S] — Swallowed Error Scenario
**Scenario:** A global handler catches every exception, logs a vague message, returns a success-shaped response, and allows the application to continue.

**Question:** How would you redesign the error boundary to preserve correct status, rollback or cleanup behavior, safe diagnostics, and alerting?
- How would you find similar anti-patterns and prove that failures are no longer hidden?

### Q8.7 [L] — Error Handling Standards
**Scenario:** Several teams use different error shapes, logging conventions, retry behavior, and process-level handlers.

**Question:** Define a practical error-handling standard, including what must be consistent and what can remain domain-specific.
- How would you incrementally introduce the standard into legacy packages?

### Q8.8 [A] — Distributed Failure Boundaries
**Scenario:** A JavaScript platform spans browser clients, Node.js services, queues, and downstream APIs.

**Question:** Design error contracts and failure boundaries that preserve useful diagnostics without leaking internal information or confusing clients.
- Where should retries, dead-letter handling, correlation identifiers, and user-facing translation occur?
- How would you preserve causality across asynchronous and distributed operations?

---

## 9. Asynchronous JavaScript

### Q9.1 [J] — Promises
**What is a Promise, what states can it occupy, and how do `then`, `catch`, and `finally` participate in a Promise chain?**
- Explain how returned values, returned Promises, and thrown errors affect the next step.

### Q9.2 [J] — `async` and `await`
**What do `async` and `await` change about writing asynchronous code, and what do they not change about concurrency?**
- Why does awaiting each operation in a loop often make independent work sequential?

### Q9.3 [M] — Sequential and Concurrent Work
**How would you decide whether asynchronous operations should run sequentially or concurrently?**
- Consider data dependencies, ordering requirements, latency, resource limits, and downstream capacity.
- How does starting Promises before awaiting them change execution compared with awaiting each call immediately?

### Q9.4 [M] — Cancellation with `AbortSignal`
**How do `AbortController` and `AbortSignal` support cancellation, and what does cancellation guarantee—or fail to guarantee—about the underlying operation?**
- Discuss propagation through nested operations, cleanup, timeout composition, and APIs that ignore a signal.

### Q9.5 [S] — Promise Combinators
**How do `Promise.all`, `Promise.allSettled`, `Promise.race`, and `Promise.any` differ, and what failure behavior does each imply?**
- Explain that rejecting `Promise.all` does not automatically cancel work already started.
- When should a result set preserve per-operation failure details?

### Q9.6 [S] — Concurrency Limits and Backpressure
**What is the difference between concurrency limiting, rate limiting, and backpressure, and how would each be implemented for asynchronous work?**
- Consider bounded queues, producer/consumer coordination, fairness, cancellation, and overload policy.
- What happens if a limiter bounds active operations but still accepts an unbounded queue of pending tasks?

### Q9.7 [S] — Timeouts, Retries, and Idempotency
**How would you design timeouts and retries for an asynchronous operation when a timeout does not reveal whether the remote operation succeeded?**
- Discuss cancellation, exponential backoff with jitter, retry budgets, idempotency keys, deduplication, and retrying only appropriate failures.
- At which layer should retry ownership live to avoid retry amplification?

### Q9.8 [S] — Unbounded Promise Creation
**Scenario:** A service creates thousands of Promises at once; memory usage rises and a downstream dependency becomes overloaded.

**Question:** Redesign the work scheduling with bounded concurrency, admission control, and an explicit overload policy.
- What queue limits, cancellation semantics, metrics, and load tests would demonstrate improvement?

### Q9.9 [S] — Sequential Loop Performance
**Scenario:** Independent requests are awaited one by one, and the total latency is close to the sum of all request latencies.

**Question:** How would you introduce safe concurrency without exceeding dependency capacity or losing required ordering?
- Which failures should stop the batch, and which should be recorded while remaining tasks continue?

### Q9.10 [S] — Failure After `Promise.all`
**Scenario:** A group of operations is started with `Promise.all`. One rejects quickly, but the remaining work continues and may create side effects.

**Question:** How would you change the design to coordinate cancellation and cleanup where supported?
- Which operations cannot be cancelled once sent, and how would idempotency or compensation address them?

### Q9.11 [L] — Async Conventions
**Scenario:** A large codebase has inconsistent cancellation, timeout, retry, and error-propagation behavior.

**Question:** Which async conventions should be standardized across teams, and how would you introduce them without hiding domain-specific requirements?
- How would you make violations observable in review, tests, and production telemetry?

### Q9.12 [A] — End-to-End Async Architecture
**Scenario:** A request flows through a browser, edge layer, Node service, queue, and downstream API, each with its own timeout and retry policy.

**Question:** Design an end-to-end deadline, cancellation, retry, and idempotency strategy.
- How do you prevent each layer from independently retrying and multiplying load?
- Which guarantees can be provided, and which require application-level deduplication or compensation?

---

## 10. Event Loop, Browser & Node Concurrency

### Q10.1 [M] — Call Stack, Tasks, and Microtasks
**How do the call stack, task queues, and microtask queue relate to JavaScript execution?**
- Explain the ordering of synchronous code, Promise reactions, and timer callbacks in a typical example.
- Avoid assuming that every host runtime schedules all work identically.

### Q10.2 [S] — Event Loop Ordering
**Scenario:** A resolved Promise callback runs before a zero-delay timer.

**Question:** Explain the observed order in the target runtime and identify which parts are language semantics versus host scheduling behavior.
- What practical guidance would you give a team that is tempted to use timers as precise scheduling primitives?

### Q10.3 [S] — Long Tasks and Rendering
**What makes work a long task in a browser, how can it affect interaction and rendering, and how would you diagnose it?**
- Compare breaking up work, yielding to a future task, scheduling lower-priority work, and offloading CPU-heavy work to a Web Worker.

### Q10.4 [S] — Microtask Starvation
**What is microtask starvation, and how can recursively scheduled microtasks delay rendering or other tasks?**
- Why does merely awaiting an already-resolved Promise not necessarily yield to browser rendering?
- Which yielding mechanism would you select for the target runtime and workload?

### Q10.5 [S] — Timers and Rendering Opportunities
**What are timer clamping and rendering opportunities, and why should application code avoid assuming exact timer delays?**
- Consider background tabs, nested timers, host policies, and differences between browsers and Node.js.

### Q10.6 [S] — Node Event-Loop Lag
**Scenario:** A Node.js service has low average CPU utilization but increasing event-loop lag and request latency.

**Question:** Build a diagnostic plan that distinguishes blocking callbacks, synchronous APIs, garbage collection, thread-pool saturation, and external I/O delays.
- Which event-loop delay, event-loop utilization, CPU profile, heap, and tracing data would help distinguish these causes?
- How would you validate the fix under representative load?

### Q10.7 [M] — Main Thread and Workers
**What work belongs on a browser main thread, a Web Worker, or a Node.js worker thread?**
- Compare responsiveness, parallel CPU execution, data-transfer costs, memory, and operational complexity.
- Why do workers not automatically improve I/O-bound work?

### Q10.8 [S] — Structured Clone and Transferables
**How do structured cloning and transferable objects support communication between workers, and what are their limits?**
- Consider data types that can be cloned, transfer ownership, detached buffers, and the cost of copying large payloads.

### Q10.9 [S] — Choosing Chunking or a Worker
**Scenario:** A dashboard performs expensive calculations that delay input handling, but the data may also be needed by the UI.

**Question:** Compare chunking the work on the main thread with moving it to a Web Worker.
- What measurements and data-transfer costs would determine the choice?
- How would you avoid stale results and manage worker lifecycle?

### Q10.10 [L] — Event-Loop Observability
**Scenario:** You are setting production standards for event-loop health across browser and Node.js applications.

**Question:** Which measurements, traces, thresholds, and workload policies would you establish?
- How would you distinguish a useful symptom alert from noisy alerts that do not identify actionable degradation?

### Q10.11 [A] — Workloads Outside the Event Loop
**Scenario:** A platform mixes latency-sensitive requests with CPU-heavy parsing, compression, and data transformation.

**Question:** Design a workload-placement strategy across the event loop, worker pools, separate processes, and external job systems.
- How would you handle queue limits, isolation, deployment complexity, and resource contention?

---

## 11. Modules

### Q11.1 [J] — Modules and Scope
**How does a JavaScript module differ from a classic script in scope, strict mode, and loading behavior?**
- What problems do modules solve for dependency management and encapsulation?

### Q11.2 [M] — Exports and Imports
**How do named exports, default exports, static imports, and dynamic `import()` differ?**
- When is dynamic loading appropriate, and what are its implications for error handling and chunk boundaries?

### Q11.3 [S] — Live Bindings and Cycles
**What are live bindings in ECMAScript modules, and why can a circular dependency still fail during initialization?**
- Distinguish an exported binding being present from its value being initialized at the time it is read.
- How would you remove or redesign a harmful cycle?

### Q11.4 [S] — ESM and CommonJS
**How do ECMAScript modules and CommonJS differ in loading, exports, evaluation, and interoperability?**
- What runtime, package-manifest, and tooling assumptions can make a package work in one module mode but fail in another?

### Q11.5 [S] — Node Module Resolution
**How does Node.js resolve a package or module, and how do package type, file extensions, export maps, and resolution conditions influence the result?**
- Distinguish runtime module resolution from TypeScript's compile-time resolution settings.

### Q11.6 [S] — Package Import Failure
**Scenario:** A package works for CommonJS consumers but fails for an ECMAScript-module consumer, or resolves to different entry points in different environments.

**Question:** Diagnose the likely packaging and resolution issues and propose a compatibility strategy.
- How would you test the published artifact rather than only importing source files inside the repository?

### Q11.7 [L] — Module Strategy for Multiple Runtimes
**Scenario:** A library must support browsers, Node.js, and multiple build systems, while avoiding accidental Node-only dependencies in browser bundles.

**Question:** Design its module format, package exports, type declarations, and compatibility test matrix.
- Where would you accept separate entry points instead of trying to share every implementation detail?

### Q11.8 [A] — Platform Module Governance
**Scenario:** Dozens of packages have inconsistent module settings and rely on implicit resolution behavior.

**Question:** Which package conventions and compatibility checks would you standardize, and how would you govern exceptions?
- How would you detect breaking changes before downstream consumers encounter them?

---

## 12. TypeScript Fundamentals

### Q12.1 [J] — TypeScript's Role
**What does TypeScript add to JavaScript development, and what does it not guarantee at runtime?**
- Explain type checking, inference, declarations, emitted JavaScript, and the role of runtime validation.

### Q12.2 [J] — Basic Types and Object Shapes
**How do primitive types, arrays, tuples, object types, and optional properties work in TypeScript?**
- What can `strictNullChecks` reveal about values that may be absent?

### Q12.3 [J] — Type Aliases and Interfaces
**How do type aliases and interfaces differ, and how would you choose between them?**
- Consider unions, intersections, declaration merging, extension, and public API conventions rather than assuming one construct is universally better.

### Q12.4 [M] — Inference and Annotations
**How does TypeScript infer types, and when do explicit annotations improve correctness or API clarity?**
- Discuss annotations at public boundaries versus redundant annotations on straightforward local expressions.

### Q12.5 [M] — Unions, Intersections, and Literal Types
**How do union, intersection, and literal types model domain constraints?**
- Give a case where a union narrows allowed alternatives and an intersection combines compatible requirements.
- What happens when intersection members conflict?

### Q12.6 [S] — Structural Typing
**What is structural typing, how does it differ from nominal typing, and what practical surprises can arise?**
- Discuss assignability, excess-property checks, and why two values with the same shape may be interchangeable unless the design adds a distinction.

### Q12.7 [S] — Type Erasure
**What is type erasure, and which TypeScript constructs do or do not exist at runtime?**
- Explain why an interface cannot validate parsed JSON and why an assertion does not transform or inspect a value.

### Q12.8 [S] — `any`, `unknown`, `never`, and `void`
**How do `any`, `unknown`, `never`, and `void` differ, and what does each communicate in a type contract?**
- When should `unknown` be narrowed before use?
- How does a function that returns `never` differ from one whose result is ignored or typed as `void`?

### Q12.9 [S] — Assertions and Non-Null Assertions
**What are type assertions and the non-null assertion operator, and why can they hide runtime defects?**
- Under what evidence could an assertion be reasonable, and what should be preferred when external data or lifecycle state is uncertain?

### Q12.10 [S] — Runtime Boundary Defect
**Scenario:** An API response is cast to an interface, compiles successfully, and later fails because a required field is absent or has the wrong shape.

**Question:** Explain why the type assertion offered no runtime protection and redesign the boundary.
- What should happen when validation fails, and how should the failure be observed?

### Q12.11 [L] — TypeScript Compiler Standards
**Scenario:** You are standardizing TypeScript configuration across new and legacy packages.

**Question:** Which strictness and module-resolution options would you establish as defaults, and how would you migrate packages that cannot enable all options immediately?
- Consider `strict`, `noUncheckedIndexedAccess`, `exactOptionalPropertyTypes`, `noImplicitOverride`, and environment-specific library types where relevant.
- How would you measure progress without treating the raw error count as the only metric?

---

## 13. Narrowing, Control Flow & Type Guards

### Q13.1 [M] — Type Narrowing
**What is type narrowing, and how can checks such as `typeof`, `instanceof`, equality, and property presence refine a union type?**
- Which checks depend on runtime prototypes or object shape, and when might they be unreliable across realms or at untrusted boundaries?

### Q13.2 [S] — Control-Flow Analysis
**How does TypeScript use control flow to narrow types, and what kinds of mutation or aliasing can prevent the compiler from proving a fact?**
- Why should developers avoid assuming that a previously checked value remains valid after arbitrary callbacks or mutation?

### Q13.3 [S] — Discriminated Unions
**How would you model a workflow with states such as loading, success, and failure so invalid property combinations are difficult to represent?**
- How do discriminant fields, exhaustive switches, and `never` checks help when new states are added?

### Q13.4 [S] — User-Defined Guards and Assertion Functions
**How do user-defined type guards and assertion functions differ, and what must be true for their implementations to be trustworthy?**
- What is the danger of declaring a predicate that claims a type without performing the corresponding runtime check?

### Q13.5 [S] — Narrowing Audit
**Scenario:** A codebase uses many custom type guards, casts, and non-null assertions. Some rely on assumptions that are not checked at runtime.

**Question:** How would you identify unsound narrowing and replace it with evidence-based validation or clearer domain types?
- What tests and review rules would reduce the risk of future false type predicates?

### Q13.6 [S] — Making Invalid States Unrepresentable
**How do you decide whether to use a discriminated union, branded type, constructor/factory, or runtime schema to enforce a domain invariant?**
- Which constraints can the compiler enforce, and which require runtime checks or controlled construction?

### Q13.7 [L] — Type-Model Refactoring
**Scenario:** A workflow union permits impossible combinations, but the type is widely used across a large application.

**Question:** Plan an incremental refactor toward a discriminated union while preserving API compatibility and keeping changes reviewable.
- How would you measure whether the new model reduces defects rather than simply moving complexity?

---

## 14. Generics & Type-Level Design

### Q14.1 [M] — Generic Functions and Types
**What problem do generics solve, and how do generic functions and generic types preserve relationships between inputs and outputs?**
- Why is a generic useful only when it captures a real relationship rather than merely adding a type parameter?

### Q14.2 [M] — Generic Constraints
**How do generic constraints and default type parameters work, and when do they make an API clearer?**
- How can overly broad constraints or unnecessary type parameters weaken inference and increase complexity?

### Q14.3 [S] — `keyof` and Indexed Access
**How do `keyof` and indexed access types express relationships between an object type and its properties?**
- How would you constrain a helper so that a selected key and returned value remain correlated?

### Q14.4 [S] — Inference and Explicit Type Arguments
**When should a generic API rely on inference, and when should callers provide type arguments explicitly?**
- What clues indicate that a signature is too complex or that inference cannot preserve the intended relationship?

### Q14.5 [S] — Generic Abstraction Defect
**Scenario:** A shared utility accepts almost any type but produces weak inference, confusing errors, and difficult call sites.

**Question:** How would you determine whether to narrow, split, or remove the abstraction?
- Evaluate representative use cases, error quality, declaration output, type-checker cost, and ease of migration.

### Q14.6 [S] — Generic Repository Patterns
**What are the limitations of a highly generic repository abstraction, and when might domain-specific operations be clearer?**
- Consider leaking persistence concepts, weakening domain invariants, and creating abstractions that hide meaningful query behavior.

### Q14.7 [L] — Reviewing Type-Level Complexity
**Scenario:** A library uses nested generics and conditional types to support many edge cases, but few maintainers can explain the signatures.

**Question:** How would you compare its type-safety benefits against readability, diagnostics, compile time, and maintenance risk?
- What evidence would justify keeping the abstraction or replacing it with simpler overloads or domain-specific types?

### Q14.8 [A] — Type-System Governance
**Scenario:** A platform's type-level utilities materially affect editor responsiveness and compiler duration across many packages.

**Question:** Define how advanced type features should be reviewed, benchmarked, documented, and governed.
- Which complexity or performance budgets would be useful, and how would you avoid a simplistic ban on powerful types?

---

## 15. Utility, Derived & Advanced Types

### Q15.1 [S] — Standard Utility Types
**How do `Partial<T>`, `Required<T>`, `Readonly<T>`, `Pick<T, K>`, `Omit<T, K>`, and `Record<K, V>` transform object types?**
- Give examples where the transformed shape is appropriate for a patch, projection, or key-value map.
- Why do these types not validate or freeze an object at runtime?

### Q15.2 [S] — Extracting Types from Signatures
**How do `Exclude`, `Extract`, `ReturnType`, and `Parameters` work, and where can their behavior become less obvious with overloads or unions?**
- How would you keep derived types coupled to a real API instead of duplicating its shape manually?

### Q15.3 [S] — Mapped, Conditional, and Template-Literal Types
**How do mapped types, conditional types, `infer`, key remapping, and template-literal types support reusable type transformations?**
- Which patterns make a type utility harder to understand or expensive to evaluate?

### Q15.4 [S] — Distributive Conditional Types
**What makes a conditional type distributive over a union, and how can you control that behavior?**
- Explain how distribution changes a transformation's result and when a non-distributive test is more appropriate.

### Q15.5 [S] — `satisfies` and Const Assertions
**How do `satisfies`, type annotations, and `as const` differ in their effects on checking and inference?**
- When do you want to check compatibility while retaining a more specific inferred type?
- Why does `as const` not provide runtime immutability?

### Q15.6 [S] — Assignability and Variance
**What are assignability and variance, and how can function-parameter variance affect callback safety?**
- Discuss covariance, contravariance, and the circumstances in which TypeScript's practical compatibility rules are not fully sound.
- Why should a candidate distinguish the language's documented type rules from simplified variance slogans?

### Q15.7 [S] — Excess Properties and Type Widening
**When does TypeScript perform excess-property checks, how is that different from general assignability, and what is type widening?**
- How can `satisfies`, annotations, or literal preservation make configuration objects safer?

### Q15.8 [S] — Branded Types
**What is nominal branding in a structurally typed language, and when is it useful for IDs or validated values?**
- How would you create, validate, serialize, and migrate branded values without treating a compile-time brand as proof that untrusted input is valid?

### Q15.9 [S] — Identifier Mix-Up
**Scenario:** User IDs, order IDs, and tenant IDs are all plain strings, and a call site occasionally passes the wrong kind of identifier.

**Question:** Would branded types or wrapper objects help, and how would you introduce the distinction safely?
- Where must runtime validation still occur?

### Q15.10 [S] — Soundness Boundaries
**What are TypeScript's important soundness limitations, and how should engineers reason about casts, mutation, `any`, external data, and library declarations?**
- Which risky boundaries deserve runtime tests or validation instead of relying on the compiler?

### Q15.11 [S] — Expensive Type Utility
**Scenario:** A mapped conditional type slows compilation and editor feedback across a repository.

**Question:** How would you profile type-checking cost, reduce unnecessary type expansion, and verify that the public contract remains useful?
- Consider project references, declaration boundaries, simpler overloads, and representative type tests.

### Q15.12 [L] — Type Utility Library Design
**Scenario:** You are designing shared type utilities used by many teams and packages.

**Question:** Which principles would guide the library's scope, naming, documentation, testing, versioning, and acceptance of contributions?
- How would you discourage utilities that are clever but duplicate language features or obscure domain intent?

### Q15.13 [A] — Advanced Type Policy
**Scenario:** Teams disagree about whether advanced type-level programming improves safety or creates a maintenance burden.

**Question:** Establish a proportionate policy for allowed, recommended, and exceptional patterns.
- How would you balance type safety, editor performance, error quality, onboarding, and long-term ownership?

---

## 16. TypeScript Classes

### Q16.1 [M] — Access Modifiers
**How do `public`, `protected`, and `private` affect TypeScript's checking, and how does that compare with JavaScript's runtime `#private` fields?**
- What should a library author consider when the emitted JavaScript must preserve encapsulation across untyped consumers?

### Q16.2 [M] — Abstract Classes and Parameter Properties
**When are abstract classes and parameter properties useful, and what coupling can they introduce?**
- How do abstract classes differ from interfaces in implementation reuse and emitted runtime presence?

### Q16.3 [S] — `implements`, `extends`, and `override`
**How do `implements`, `extends`, and the `override` modifier differ?**
- What does implementing an interface check, and what does it not guarantee about runtime behavior or invariants?

### Q16.4 [S] — Class Versus Function-Based Design
**Scenario:** A new module could be implemented with a class, closures, or plain functions.

**Question:** Which requirements would drive your choice, and how would you avoid choosing a class solely because the domain has nouns?
- Consider state ownership, lifecycle, polymorphism, testability, and the need for runtime identity.

### Q16.5 [L] — Object Model Standards
**Scenario:** A codebase has inheritance-heavy services, public mutable fields, and inconsistent encapsulation.

**Question:** How would you improve the object model incrementally and define principles for new code?
- Which changes offer clear safety benefits, and which would be mostly stylistic refactoring?

---

## 17. Runtime Boundaries & Validation

### Q17.1 [S] — Untrusted JSON
**Why should parsed JSON be treated as untrusted data even in a TypeScript application?**
- Consider missing fields, wrong primitive types, unexpected values, oversized payloads, and malicious nested data.
- What does parsing guarantee, and what does it not guarantee about the resulting shape?

### Q17.2 [S] — Schema Validation and Transformation
**How do schema validation, parsing, and transformation differ at a runtime boundary?**
- When should external data be converted into a trusted domain representation rather than passed unchanged throughout the application?
- How would you report validation failures without logging sensitive raw payloads?

### Q17.3 [S] — Generated API Types
**How would you keep generated client types aligned with API contracts, and what problems arise when multiple packages independently define similar request and response shapes?**
- Compare a shared contract source, generated clients, consumer contract tests, and deliberate domain-specific mappings.

### Q17.4 [S] — Contract Versioning
**How would you evolve a versioned API contract without breaking older clients or allowing incompatible generated types to drift?**
- Discuss additive changes, semantic compatibility, deprecation windows, and testing deployed producer-consumer combinations.

### Q17.5 [S] — Runtime Validation Scenario
**Scenario:** Multiple callers cast service responses to interfaces, so malformed payloads fail later in unrelated business logic.

**Question:** Establish a validation strategy for inputs, outputs, configuration, and persisted data, including where schemas live and how failures are surfaced.
- How will you prevent validation logic and static types from drifting apart?

### Q17.6 [L] — Boundary Design
**Scenario:** A platform has many HTTP, queue, configuration, and storage boundaries with inconsistent validation and error reporting.

**Question:** Which boundary patterns should be standardized, and where should contract ownership sit?
- How would you govern schema evolution and keep runtime checks proportional to risk and cost?

### Q17.7 [A] — Contract Governance
**Scenario:** Several products share contracts but have different release cadences and ownership structures.

**Question:** Design governance for contract source-of-truth, generated artifacts, compatibility checks, ownership, deprecation, and emergency changes.
- Which decisions belong to the platform and which should remain with product teams?

---

## 18. Memory Management

### Q18.1 [S] — Reachability and Garbage Collection
**How does reachability relate to garbage collection in JavaScript, and why is “the code no longer uses it” not enough for an object to be collectible?**
- Distinguish unreachable memory from memory that is still reachable but no longer useful.
- Why should garbage-collection algorithms and timing not be treated as language guarantees?

### Q18.2 [S] — Strong and Weak References
**How do strong references, `WeakMap`, `WeakSet`, and `WeakRef` differ, and when are weak references appropriate?**
- Explain why weak references do not provide deterministic cleanup or a reliable cache-eviction policy.

### Q18.3 [S] — DOM, Listener, Timer, and Subscription Leaks
**What retention patterns can arise from detached DOM trees, event listeners, timers, and subscriptions, and how do you investigate each?**
- How should component or request lifecycles own cleanup?

### Q18.4 [S] — Heap Snapshots and Retaining Paths
**How would you use heap snapshots and retaining paths to distinguish a likely memory leak from normal allocation and garbage-collection activity?**
- What repeatable workload and comparison method would make the diagnosis more reliable?

### Q18.5 [S] — Memory Leak Scenario
**Scenario:** Memory rises after repeatedly opening and closing a page or processing requests, and the process does not return near its previous post-GC baseline.

**Question:** Create an investigation plan that identifies retained objects, their owners, and the lifecycle that should release them.
- How would you confirm the fix over repeated cycles and realistic workload duration?

### Q18.6 [S] — Closure Retention
**Scenario:** A long-lived callback closes over a large response object even though it only needs one small field.

**Question:** How would you prove the closure is retaining the object and reduce retention without introducing stale-state or correctness bugs?
- What would the heap snapshot and retaining path need to show?

### Q18.7 [L] — Long-Running Memory Health
**Scenario:** A service experiences gradual memory growth under load, but short tests show no obvious leak.

**Question:** How would you distinguish a true leak, cache growth, workload-dependent retention, fragmentation, and normal GC behavior?
- Which heap, external-memory, RSS, and workload metrics would you track?

### Q18.8 [A] — Memory Standards Across Runtimes
**Scenario:** A platform includes browser clients, Node services, workers, and long-lived background jobs.

**Question:** Define lifecycle, cache, subscription, and memory-observability practices appropriate to each runtime.
- How would you establish practical alerts and ownership without relying on one universal memory threshold?

---

## 19. Performance & Profiling

### Q19.1 [S] — Startup and Execution Costs
**How would you distinguish source parsing, compilation or optimization, module initialization, and runtime execution costs?**
- Which costs matter most for cold-start latency versus steady-state throughput?

### Q19.2 [S] — Allocation Pressure and Object Shapes
**What are allocation pressure and object-shape stability, and how would you determine whether either matters to a real performance problem?**
- Treat engine optimization details as implementation-dependent; what evidence would justify changing code for a suspected engine behavior?

### Q19.3 [S] — Layout, Paint, and DOM Work
**What kinds of DOM reads and writes can trigger layout or paint work, and how would you avoid unnecessary repeated work?**
- Explain batching and layout thrashing, and distinguish browser rendering costs from JavaScript CPU time.

### Q19.4 [S] — Profiling Method
**How would you profile CPU, memory, rendering, and network-related delays without guessing at the bottleneck?**
- How would you establish a baseline, reproduce representative work, compare profiles, and avoid optimizing noise?

### Q19.5 [S] — Optimization Trade-Off
**Scenario:** A change reduces the number of operations but increases allocation and garbage-collection activity; the overall latency impact is unclear.

**Question:** Define the measurements and representative workloads needed to decide which implementation is better.
- Consider p50/p95/p99 latency, throughput, memory, responsiveness, and variability—not just operation count.

### Q19.6 [S] — Bundle Import Cost
**Scenario:** Importing one function pulls hundreds of kilobytes into the production bundle.

**Question:** Trace the dependency and build output to identify export structure, side effects, module format, and tree-shaking limitations.
- How would you verify the change in the final artifact rather than infer success from source-level imports?

### Q19.7 [S] — Streaming Large Files
**Scenario:** A Node.js endpoint buffers an entire large file before forwarding it, causing memory spikes under concurrent requests.

**Question:** Redesign the endpoint using streams and backpressure, including error propagation and cleanup.
- What workload tests would confirm bounded memory and acceptable throughput?

### Q19.8 [S] — Secure Production Diagnostics
**Scenario:** Production stack traces are difficult to interpret because source maps are unavailable, but publishing them openly may expose source details.

**Question:** Design a secure source-map and error-symbolication strategy that supports debugging while controlling disclosure.
- How would artifacts, release IDs, access controls, and retention policies fit together?

### Q19.9 [L] — Performance Budgets
**Scenario:** Several teams contribute to a browser application whose first load and interaction performance are degrading release by release.

**Question:** Define actionable performance budgets and a process to enforce them without optimizing only for a single synthetic score.
- Which bundle, startup, interaction, memory, and real-user measures matter for this product?

### Q19.10 [A] — Performance Engineering Culture
**Scenario:** A platform supports many applications with different latency, memory, and throughput goals.

**Question:** What shared profiling capabilities, telemetry, budgets, and review practices would you provide, and how would you demonstrate measurable improvement?
- How would you prevent local optimizations from regressing system-level cost or reliability?

---

## 20. Metaprogramming

### Q20.1 [S] — Symbols and Well-Known Symbols
**What are symbols, and how do well-known symbols let objects customize built-in language behavior?**
- Give examples such as iteration or primitive conversion, and explain when a simpler explicit API is preferable.

### Q20.2 [S] — Proxy and Reflect
**How do `Proxy` and `Reflect` work together, and what invariants and transparency limits constrain proxy-based wrappers?**
- Consider identity, private fields, performance, debugging, and interaction with built-in objects.

### Q20.3 [S] — Decorators and Metadata
**What are decorators in the relevant JavaScript or TypeScript ecosystem, and why must a discussion specify which decorator model and compiler/runtime setup it assumes?**
- Distinguish language/tooling support from legacy experimental decorator patterns and third-party metadata conventions.
- What runtime, compatibility, and debugging costs can metadata-based designs introduce?

### Q20.4 [L] — Metaprogramming for Cross-Cutting Concerns
**Scenario:** A team proposes proxies, decorators, and runtime metadata to implement logging, validation, and authorization across many modules.

**Question:** Decide which concerns justify metaprogramming and compare it with explicit wrappers, composition, code generation, or framework-level middleware.
- How would you ensure behavior remains discoverable, testable, and observable?

---

## 21. Security

### Q21.1 [S] — XSS and Contextual Output Safety
**What is cross-site scripting, and how do safe DOM APIs, context-aware output encoding, sanitization, and Content Security Policy contribute to prevention?**
- Why is sanitization not a substitute for context-appropriate encoding, and why is string interpolation not automatically safe?
- How would you handle intentionally supported rich HTML?

### Q21.2 [S] — Dynamic Evaluation
**Why are `eval`, `Function`, and other dynamic-code-generation patterns risky, and what alternatives preserve the intended functionality?**
- Discuss code injection, CSP constraints, debugging, and attack-surface reduction.

### Q21.3 [S] — ReDoS
**What is regular-expression denial of service, how can catastrophic backtracking occur, and how would you protect an application from attacker-controlled input?**
- Consider bounded input, safer patterns, alternative parsers, engine/runtime behavior, and adversarial tests.

### Q21.4 [S] — Browser Secrets and Configuration
**Scenario:** A frontend bundle includes an API key loaded from a build-time environment variable.

**Question:** Explain why build-time substitution does not make a value secret once it is delivered to the browser, and redesign the credential flow.
- Which public configuration values are reasonable to expose, and what controls should protect privileged credentials?

### Q21.5 [S] — Safe Object Merging
**How would you safely merge untrusted configuration data without introducing prototype pollution or overwriting protected settings?**
- Discuss allowlisted keys, schema validation, own-property handling, safe target objects, and avoiding generic recursive merges where a domain-specific mapping is clearer.

### Q21.6 [S] — Supply-Chain Incident
**Scenario:** A transitive package is found to run malicious installation code and may already be present in deployed applications.

**Question:** How would you assess exposure, contain the incident, produce trustworthy builds, and recover safely?
- Consider lockfiles, registry controls, provenance and signatures where available, build isolation, SBOMs, secret rotation, redeployment, and forensic preservation.

### Q21.7 [L] — Multi-Runtime Security Baseline
**Scenario:** A product platform runs JavaScript in browsers, Node.js services, and edge environments with different trust boundaries and available controls.

**Question:** Establish a security baseline for input handling, secrets, dependencies, execution permissions, logging, and runtime configuration.
- Which controls should be mandatory everywhere, and which must be runtime-specific?

### Q21.8 [A] — Security Governance
**Scenario:** Security reviews find recurring flaws across many teams, but a central security group cannot manually review every change.

**Question:** Design a risk-based security governance model that combines paved roads, automated controls, threat modeling, exception handling, and incident learning.
- How would you measure reduced exposure and response effectiveness rather than count tool findings alone?

---

## 22. Build & Bundle

### Q22.1 [S] — Transpilation and Polyfills
**How do transpilation, syntax transformation, and polyfills differ, and how do target-runtime settings affect each?**
- Why can transforming syntax not by itself supply a missing runtime API?
- How would you choose targets from actual support requirements?

### Q22.2 [S] — Tree Shaking and Side Effects
**How does tree shaking work, and why can module format, export shape, and side effects prevent unused code from being removed?**
- What does side-effect metadata communicate, and what is the risk of marking a package side-effect-free when it is not?
- How would you inspect the production artifact to confirm the result?

### Q22.3 [S] — Code Splitting and Dynamic Chunks
**How do code splitting and dynamic imports affect download size, startup, caching, and failure behavior?**
- When can excessive splitting add request overhead or create fragile chunk-loading paths?

### Q22.4 [S] — Development and Production Builds
**How should development and production builds differ, and which differences must not change application correctness or security?**
- Consider minification, debug output, source maps, environment substitution, dead-code elimination, and reproducibility.

### Q22.5 [S] — Bundle and Build Budgets
**How would you establish budgets for bundle size and build duration, and how would you prevent regressions from being hidden by aggregate measurements?**
- Distinguish compressed transfer size from parsed or executed cost, and define which route or entry point each budget covers.

### Q22.6 [L] — Slow, Large Build Scenario
**Scenario:** CI build duration and shipped bundle size have both grown, and teams propose changing bundlers before identifying the causes.

**Question:** Create a measurement-led plan to distinguish dependency growth, type-checking, transforms, cache misses, repeated work, and poor code splitting.
- What would you fix first, and what evidence would show the intervention worked?

### Q22.7 [A] — Toolchain Governance
**Scenario:** Many packages share a platform, but teams want different build tools and target configurations.

**Question:** Define which build capabilities should be standardized, where toolchain choice may remain local, and how compatibility and output quality will be verified.
- How would you balance migration cost, developer autonomy, support burden, and interoperability?

---

## 23. Package & Dependency Design

### Q23.1 [S] — Public Package API
**What makes a package's public export surface a long-term compatibility contract, and how would you keep that surface intentionally small?**
- Consider deep imports, declaration files, runtime exports, encapsulation, and the cost of preserving accidental APIs.

### Q23.2 [S] — Semantic Versioning and Deprecation
**How would you apply semantic versioning to a library whose consumers may rely on behavior not explicitly documented?**
- How should you handle deprecations, migration guides, compatibility windows, and breaking changes that are necessary for security?

### Q23.3 [S] — Dependencies and Runtime Identity
**What are peer dependencies, duplicate runtime dependencies, and singleton-identity problems, and when can they break an application?**
- Consider frameworks, plugin systems, context objects, and packages that depend on one shared runtime instance.
- When would peer dependencies be appropriate, and when is isolation safer?

### Q23.4 [S] — Lockfiles and Reproducibility
**What does a lockfile guarantee, what does it not guarantee, and how should dependency installation be made reproducible in CI?**
- Include package-manager version, integrity checks, lifecycle scripts, registry configuration, and platform-specific optional dependencies.

### Q23.5 [S] — Provenance and Supply-Chain Controls
**Which controls help assess dependency provenance and reduce software supply-chain risk?**
- Compare lockfile review, vulnerability scanning, provenance attestations, trusted registries, restricted install scripts, SBOMs, and isolated build credentials.
- What gaps remain even when every dependency is vulnerability-free at scan time?

### Q23.6 [S] — Dependency Incident
**Scenario:** Two packages load incompatible versions of a runtime that is expected to be a singleton, causing duplicate state or failed identity checks.

**Question:** Diagnose the dependency graph and propose an immediate mitigation plus a sustainable package-contract fix.
- How would you test the published package with realistic consumer installation layouts?

### Q23.7 [L] — Public Platform Package
**Scenario:** You are creating a shared package used by multiple products with different release schedules and a broad range of consumers.

**Question:** Design its API surface, ownership, versioning, deprecation policy, support model, and compatibility tests.
- What would justify extracting a shared package instead of keeping code within one product?

### Q23.8 [A] — Dependency Governance at Scale
**Scenario:** A platform contains hundreds of packages, uneven dependency freshness, and repeated incidents caused by transitive dependencies.

**Question:** Define dependency policies that balance risk reduction, reproducibility, update velocity, and team autonomy.
- How would you prioritize upgrades, handle exceptions, and measure whether governance improves actual risk?

---

## 24. Node.js Backend Concerns

### Q24.1 [S] — Event-Driven I/O
**How does Node.js support asynchronous I/O, and why does that not mean every operation is non-blocking or parallel?**
- Distinguish JavaScript execution on the event loop from operating-system work and APIs that use the libuv thread pool.
- Which synchronous APIs or CPU-heavy callbacks can still block request handling?

### Q24.2 [S] — Worker Threads and CPU-Bound Work
**When should CPU-bound work move to worker threads, child processes, or a separate job service?**
- Compare CPU parallelism, isolation, startup cost, memory, deployment, cancellation, and failure boundaries.

### Q24.3 [S] — Streams and Backpressure
**How do Node.js streams implement backpressure, and what can go wrong when producers ignore it?**
- Discuss pipeline error propagation, cleanup, partial writes, and resource limits under concurrent traffic.

### Q24.4 [S] — Signals and Graceful Shutdown
**How should a Node.js service handle termination signals and shut down without abandoning in-flight work or hanging indefinitely?**
- Consider readiness removal, stopping new requests, draining connections, closing consumers and pools, deadlines, and forced termination.

### Q24.5 [S] — Resource Lifecycle
**How would you manage connection pools, timers, listeners, file handles, and subscriptions in a long-running Node service?**
- How do ownership, cleanup on failure, process shutdown, and observability fit together?

### Q24.6 [S] — Process-Level Promise Failures
**How should a service respond to unhandled Promise rejections, and why is a global handler not a substitute for handling expected failures at the operation boundary?**
- What recovery policy is appropriate when the process may be in an unknown state?

### Q24.7 [L] — High-Throughput Service Design
**Scenario:** You are designing a high-throughput Node.js service that handles I/O-heavy requests alongside occasional expensive transformations.

**Question:** Design the request path, work queues, CPU-bound execution, cancellation, error handling, and shutdown behavior.
- How would you prevent one workload class from exhausting resources needed by another?

### Q24.8 [A] — Multi-Region Operations
**Scenario:** A Node.js service runs across regions and experiences periodic latency, memory, and downstream-capacity degradation.

**Question:** Define operational signals and response strategies for event-loop health, queue depth, resource saturation, dependency failure, and regional imbalance.
- How would you distinguish application defects from infrastructure or downstream problems, and how would you test failover behavior?

---

## 25. Testing

### Q25.1 [S] — Testing Pure Functions
**How would you test a pure function, including boundaries, invalid inputs, and important invariants?**
- When do table-driven or property-based tests add value beyond a set of hand-picked examples?

### Q25.2 [S] — Asynchronous Tests
**How would you test Promise-based code and event-driven behavior without relying on arbitrary sleeps or nondeterministic timing?**
- Consider awaiting the right completion signal, controlling timers, capturing rejections, and cleaning up resources.

### Q25.3 [S] — Controlling Time
**When should tests use fake timers or an injected clock, and what risks arise when time is mocked?**
- How would you test timeout, retry, debounce, and cancellation behavior without accidentally skipping important integration behavior?

### Q25.4 [S] — DOM and Component Tests
**What should DOM or component tests verify, and how do you avoid coupling tests to implementation details?**
- Discuss user-observable outcomes, accessibility semantics, network boundaries, and the distinction between unit and browser-level integration tests.

### Q25.5 [S] — Boundary Mocking
**Where should external dependencies be mocked, and when is a real integration test more valuable?**
- How do over-mocking and brittle mock expectations create false confidence?

### Q25.6 [S] — Type-Level Tests
**What should type-level tests prove, and how should they complement runtime tests?**
- Which public generic contracts and inference behaviors deserve regression tests?

### Q25.7 [S] — Behavioral Assertion
**Scenario:** A test asserts that a repository method was called but never checks the resulting business behavior.

**Question:** Explain what confidence is missing and redesign the test around observable outcomes and important failure cases.
- When is verifying an interaction still appropriate?

### Q25.8 [S] — Cancellation and Cleanup Tests
**How would you test that a cancellable Promise-based API stops useful work where possible and always cleans up its resources?**
- Which outcomes can be asserted deterministically, and what should be tested with an integration-level fake or controlled server?

### Q25.9 [L] — Testing Strategy
**Scenario:** A JavaScript and TypeScript codebase has slow tests, flaky integration suites, and gaps between unit-test coverage and production failures.

**Question:** Define a layered test strategy and the quality gates that belong at each layer.
- How would you preserve fast feedback while still testing contracts, builds, security-sensitive paths, and real runtime behavior?

### Q25.10 [A] — Quality Measurement Across Packages
**Scenario:** You are governing testing across a platform with many packages and teams.

**Question:** Which test standards and metrics would you require, recommend, or avoid using as simplistic targets?
- How would you use defect escape rate, flaky-test rate, change lead time, and reliability evidence alongside coverage?

---

## 26. Code Quality & Static Analysis

### Q26.1 [S] — Linting and Formatting
**What problems do linting and formatting solve, and how would you keep their configuration consistent without confusing style rules with correctness rules?**
- Which checks belong in the editor, pre-commit workflow, and CI?

### Q26.2 [S] — Strict Compiler Options
**Which TypeScript compiler options materially improve safety in a typical application, and what migration costs can they introduce?**
- Explain how `strictNullChecks`, `noImplicitAny`, `noUncheckedIndexedAccess`, and `exactOptionalPropertyTypes` affect real code.

### Q26.3 [S] — Unused and Unreachable Code
**How would you detect unused exports, unreachable code, dead dependencies, and circular dependencies?**
- Which findings can be automated safely, and which require architectural context?

### Q26.4 [S] — Explicit Boundary Types
**Why are explicit types and validation at public or external boundaries often more valuable than annotating every local variable?**
- How can boundary types reduce the spread of `any` and make assumptions visible?

### Q26.5 [S] — Strictness Adoption Scenario
**Scenario:** A team disables strict TypeScript checks because existing errors create too much noise and slow feature delivery.

**Question:** Diagnose the causes and propose an incremental adoption plan that improves signal rather than merely suppressing errors.
- Which options and packages would you prioritize, and how would you prevent new debt while old debt is being addressed?

### Q26.6 [L] — Code Quality Standards
**Scenario:** Multiple teams need consistent quality gates, but the legacy codebase contains numerous exceptions and locally useful practices.

**Question:** What would you enforce automatically, what would you recommend, and how would you handle legacy exceptions with a path to retirement?
- How would you measure quality outcomes rather than rule compliance alone?

### Q26.7 [A] — Enterprise Quality Governance
**Scenario:** A central group is asked to improve code quality across teams with different products, runtime targets, and release cadences.

**Question:** Design a governance model for shared tooling, local autonomy, exception review, and continuous improvement.
- Which standards must be centrally consistent, and which should be chosen by the owning team?

---

## 27. Migration & Modernization

### Q27.1 [S] — JavaScript to TypeScript
**How would you migrate a large JavaScript codebase to TypeScript incrementally while continuing feature delivery?**
- Consider dependency order, boundary typing, project configuration, strictness phases, generated types, and the value of migrating high-risk modules first.
- What metrics indicate improved safety rather than simply more typed files?

### Q27.2 [S] — CommonJS to ESM
**How would you migrate a package from CommonJS to ECMAScript modules when consumers use different Node.js versions, bundlers, and module modes?**
- What compatibility tests and release strategy would reduce risk?

### Q27.3 [S] — Callback to Promise Migration
**How would you migrate callback-based asynchronous APIs to Promises without changing error behavior, ordering, cancellation, or resource cleanup unintentionally?**
- Which callback conventions cannot be translated mechanically?

### Q27.4 [S] — Separating Domain Code from Frameworks
**How would you extract framework-independent domain logic from a JavaScript application without creating a new abstraction layer that merely relocates coupling?**
- What should remain in adapters, and how would you prove the domain module is independently testable?

### Q27.5 [S] — Runtime and Dependency Upgrades
**How would you plan runtime, framework, and dependency upgrades when the estate contains packages with different owners and support constraints?**
- Consider compatibility matrices, incremental releases, deprecation, rollback, and security deadlines.

### Q27.6 [S] — Compatibility Verification
**How would you verify compatibility during a migration beyond confirming that the compiler and unit tests pass?**
- Consider integration tests, contract tests, bundle inspection, supported-runtime tests, canary releases, and production telemetry.

### Q27.7 [S] — Migration Blocked by Internal Packages
**Scenario:** A framework upgrade is blocked by dozens of internal packages, some of which have unclear owners and undocumented compatibility constraints.

**Question:** How would you map the dependency graph, establish ownership, unblock critical packages, and avoid freezing product work?
- How would you make future upgrade readiness part of package maintenance?

### Q27.8 [L] — Migration Roadmap
**Scenario:** You are accountable for a large JavaScript and TypeScript modernization with limited capacity and ongoing feature commitments.

**Question:** Define phases, sequencing criteria, risk controls, ownership, and measurable exit criteria.
- How would you choose between a high-risk big-bang rewrite and incremental strangler-style migration?

### Q27.9 [A] — Modernization Governance
**Scenario:** Multiple teams are modernizing language targets, module formats, dependencies, and runtime versions at different speeds.

**Question:** Design platform-level standards and migration support while accommodating justified local constraints and long-lived legacy systems.
- How would you allocate investment based on security risk, business value, delivery friction, and supportability?

---

## 28. Senior & Architect Decisions

### Q28.1 [S] — Stable Library API
**How would you design a stable TypeScript library API that remains understandable, testable, and compatible as requirements evolve?**
- How would you control the public surface, encode invariants, document runtime requirements, and deprecate safely?

### Q28.2 [S] — Shared Types and Utilities
**Scenario:** Teams want to place every shared type and utility in one central package, which is becoming a coupling point for unrelated products.

**Question:** Define criteria for sharing based on ownership, change cadence, semantic cohesion, dependency direction, and independent release needs.
- When would duplication be cheaper and safer than reuse?

### Q28.3 [S] — Monorepo Build Amplification
**Scenario:** A monorepo improves code reuse, but almost every change rebuilds and retests the entire repository.

**Question:** How would you investigate dependency boundaries, task inputs, caching, affected-project analysis, and hidden coupling?
- What would you measure before and after changing the build graph?

### Q28.4 [S] — Generic API Client Design
**Scenario:** A platform team proposes a single highly generic API client for every backend, even though services have different domain contracts and error behavior.

**Question:** Compare generated clients, a thin shared transport layer, and smaller domain-specific clients; recommend an approach with explicit trade-offs.
- How would you sequence adoption if teams already depend on the proposed abstraction?

### Q28.5 [S] — Cross-Runtime Package
**Scenario:** One package must support browsers and Node.js, but its consumers need different capabilities and some dependencies are runtime-specific.

**Question:** Design package boundaries, conditional exports, type declarations, and tests so that each consumer receives a compatible entry point.
- How would you prevent a Node-only dependency from leaking into browser output?

### Q28.6 [L] — Multi-Product Platform
**Scenario:** You are designing a JavaScript and TypeScript platform for several products with different delivery cadences and levels of engineering maturity.

**Question:** Decide what the platform should provide as paved roads, what teams must comply with, and where local choices are justified.
- How would you measure adoption, reliability, developer productivity, and the cost of platform constraints?

### Q28.7 [A] — Enterprise Language and Runtime Governance
**Scenario:** An enterprise needs consistent standards across JavaScript, TypeScript, Node.js, browsers, package managers, and build systems, but teams have established local choices.

**Question:** Design governance that defines supported baselines, security requirements, compatibility policy, upgrade paths, exception ownership, and review cadence.
- How would you distinguish a mandatory risk control from a preference that should remain with a product team?

---

## 29. Code Reading & Debugging

For each snippet, explain its behavior in the stated runtime, identify the actual defect or risk (if any), and propose a proportionate fix. Do not assume that every unfamiliar pattern is automatically a bug.

### Q29.1 [S] (Code) — Loop Binding
**What does this code log, and why? Show two ways to make the callbacks observe the intended per-iteration value.**

```javascript
for (var i = 0; i < 3; i++) {
  setTimeout(() => console.log(i), 0);
}
```
- Compare `var` with a per-iteration `let` binding. Why is a fixed timer delay not a precise scheduling guarantee?

### Q29.2 [S] (Code) — Detached Method
**What does this code log or throw in strict mode, and how would you make the behavior intentional?**

```javascript
const obj = {
  name: "test",
  greet() { return this.name; }
};
const fn = obj.greet;
console.log(fn());
```
- Compare binding once, invoking through the object, and using a wrapper callback.

### Q29.3 [S] (Code) — Nullish Check
**What values satisfy this condition, and is it necessarily a bug? Explain when you would retain or replace it.**

```javascript
if (value == null) {
  // ...
}
```
- Acknowledge that the condition intentionally matches both `null` and `undefined`; what alternative expresses the same intent more explicitly?

### Q29.4 [S] (Code) — Shallow Copy
**What state is shared after this code executes, and how would you update only the nested property without mutating the original?**

```javascript
const original = { nested: { count: 0 } };
const copy = { ...original };
copy.nested.count = 1;
```
- Explain structural sharing and why a deep clone is not always necessary.

### Q29.5 [S] (Code) — Object Identity in `Map`
**Why does this lookup return `undefined`, and what key design would fit if the intended identity is the record's ID?**

```javascript
const map = new Map();
map.set({ id: 1 }, "value");
console.log(map.get({ id: 1 }));
```

### Q29.6 [S] (Code) — `NaN` Check
**Why does this condition fail to detect `NaN`, and how should the code validate the result and its inputs?**

```javascript
const total = price + quantity;
if (total === NaN) {
  // ...
}
```
- Would `Number.isNaN` alone be sufficient if non-finite values such as `Infinity` are also invalid?

### Q29.7 [S] (Code) — Unicode Length
**What does the length below measure, and how would you count Unicode code points or user-perceived grapheme clusters depending on the requirement?**

```javascript
const len = "👍".length; // 2 UTF-16 code units
```
- Why can code-point count still differ from visible-character count?

### Q29.8 [S] (Code) — Sequential Awaits
**When is this sequence unnecessarily serial, and when would sequential execution be correct? Rewrite it for independent work while preserving the intended error behavior.**

```javascript
const a = await fetchA();
const b = await fetchB();
const c = await fetchC();
```
- Compare concurrent start with `Promise.all` against dependency-driven sequencing.

### Q29.9 [S] (Code) — Unbounded Fan-Out
**What resource risks does this code create for a large input, and how would you bound concurrency and pending work?**

```javascript
const results = await Promise.all(urls.map(url => fetch(url)));
```
- How would you handle partial failures, cancellation, and rate limits?

### Q29.10 [S] (Code) — Microtask Starvation
**Why can this pattern prevent the runtime from making progress on other queued work, and how would you stop or yield the loop?**

```javascript
function loop() {
  Promise.resolve().then(loop);
}
loop();
```
- Why does chaining another resolved Promise not reliably yield to a future task or browser rendering?

### Q29.11 [S] (Code) — React Effect Lifecycle
**What race or lifecycle risks can exist in this effect, and how would you handle cancellation or stale responses?**

```javascript
useEffect(() => {
  fetchData().then(setData);
}, []);
```
- Do not assume unmounting necessarily cancels the underlying request; consider an `AbortController` where supported and a stale-result guard where needed.
- How would the approach change if the effect's dependencies were not empty?

### Q29.12 [S] (Code) — Type Assertion at an External Boundary
**What does this assertion prove, and what runtime risk remains? Redesign the parsing and validation.**

```typescript
const user = response.json() as User;
```
- Note that `response.json()` is asynchronous; show where awaiting and validating the parsed value belong.

### Q29.13 [S] (Code) — Non-Null Assertion
**What static check is being bypassed, and what evidence would make the assertion safe—or suggest that explicit handling is required?**

```typescript
const value = maybeUndefined!.property;
```

### Q29.14 [S] (Code) — Meaningless Generic
**What relationship does this generic signature express, and why might it be no more useful than a non-generic signature for this implementation? Propose a useful alternative for a realistic requirement.**

```typescript
function process<T>(input: T): T {
  return input;
}
```
- Do not add a type parameter unless it preserves a meaningful input/output relationship or constraint.

### Q29.15 [S] (Code) — `any` at a Parsing Boundary
**What safety guarantees are lost here, and how would you type the input, parsed value, and validation result?**

```typescript
function parse(data: any): any {
  return JSON.parse(data);
}
```
- Consider accepting a string, returning `unknown` before validation, and surfacing parse errors separately from schema errors.

### Q29.16 [S] (Code) — Unsafe Object Merge
**Which properties are copied by this loop, and what security and correctness risks arise when `source` is untrusted? Redesign the merge for a defined configuration schema.**

```javascript
function merge(target, source) {
  for (const key in source) {
    target[key] = source[key];
  }
  return target;
}
```
- Consider inherited enumerable properties, dangerous keys, unexpected input shape, and explicit allowlists rather than relying on a generic merge.

### Q29.17 [S] (Code) — Potential ReDoS
**Why can this pattern exhibit catastrophic backtracking on certain input, and how would you validate the intended format more safely?**

```javascript
const regex = /^(a+)+$/;
regex.test(userInput);
```
- Consider adversarial near-matches, bounded input length, alternative patterns or parsers, and tests under time limits.

### Q29.18 [S] (Code) — Frontend Environment Variable
**What does this assignment imply about the confidentiality of the key, and what architecture should replace it if the key is privileged?**

```javascript
const API_KEY = process.env.REACT_APP_API_KEY;
```
- Explain that frontend build tools commonly substitute configured variables into delivered assets; the exact prefix convention is tool-specific, but browser-delivered values are observable.

### Q29.19 [S] (Code) — Circular Module Initialization
**Why can this ECMAScript-module cycle fail during initialization, and how would you remove the dependency cycle?**

```javascript
// a.js
import { b } from "./b.js";
export const a = b + 1;

// b.js
import { a } from "./a.js";
export const b = a + 1;
```
- Explain that the issue is not simply that a binding becomes `undefined`; reading a lexical binding before initialization can throw a `ReferenceError`.

### Q29.20 [S] (Code) — Event Listener Lifecycle
**What happens if the owning component or object is repeatedly created and this listener is never removed? Show a lifecycle-safe cleanup pattern.**

```javascript
window.addEventListener("resize", handleResize);
// The component is removed without removing the listener.
```
- How do listener identity and `AbortSignal`-based listener options affect cleanup?

### Q29.21 [S] (Code) — Closure Retention
**What does the returned function retain, and under what conditions can the captured array be collected? How would you reduce retention if only the length is needed?**

```javascript
function createHandler() {
  const largeData = new Array(1_000_000).fill(0);
  return () => largeData.length;
}
```
- Does creating a closure itself prove there is a leak? Explain the role of reachability and lifetime.

---

## 30. Scenario-Based Interviews

These longer scenarios are intended for a 20–40 minute discussion. Ask candidates to state assumptions, gather evidence, propose a staged solution, and define how they would verify the outcome. Avoid asking every follow-up mechanically; select those that expose the candidate's reasoning.

### Q30.1 [S] (Scenario) — Memory Growth in a Long-Lived UI
**Scenario:** A web application becomes progressively slower and eventually crashes after users repeatedly open and close a complex workflow. Memory drops somewhat after navigation but never returns near the initial baseline.

**Question:** Lead a diagnosis from reproduction through retaining-path analysis, remediation, and regression prevention.
- How would you distinguish a leak from caches, normal heap growth, detached DOM, and delayed garbage collection?
- What measurements and repeated workload would prove the fix?

### Q30.2 [S] (Scenario) — Dashboard Is Slow to Become Interactive
**Scenario:** A dashboard renders slowly despite acceptable network latency. Users report delayed input, and the page contains large datasets and several expensive visualizations.

**Question:** Build a measurement-led plan to identify startup, JavaScript execution, rendering, and data-processing bottlenecks, then prioritize fixes.
- How would you compare code splitting, list virtualization, batching, chunking, and Web Workers?
- Which real-user and lab measurements would show the user experience improved?

### Q30.3 [S] (Scenario) — Stale Search Results
**Scenario:** A search UI issues requests while users type. A slower response to an older query sometimes overwrites the results for the latest query.

**Question:** Diagnose the race and design a solution that handles cancellation, stale responses, errors, and component lifecycle correctly.
- Is cancellation alone sufficient if a response has already completed or the dependency ignores the signal?
- How would you test out-of-order completion deterministically?

### Q30.4 [S] (Scenario) — TypeScript Adoption Without a Feature Freeze
**Scenario:** A large JavaScript codebase must adopt TypeScript, improve type safety, and continue shipping product features. Several libraries expose weak types, and runtime payloads are not validated.

**Question:** Propose a phased migration that combines tooling, boundary contracts, incremental strictness, and team enablement.
- Which modules would you prioritize and why?
- How would you measure defect reduction and migration progress without optimizing for file counts alone?

### Q30.5 [S] (Scenario) — Vulnerable Transitive Dependency
**Scenario:** A critical vulnerability is found in a transitive dependency used by several applications; some services may already be deployed with the affected artifact.

**Question:** Assess exposure and severity, contain immediate risk, release a trusted remediation, and prevent recurrence.
- How would you identify affected runtime and build-time paths, and what would trigger secret rotation or incident escalation?
- Which preventive controls would have materially reduced the likelihood or impact?

### Q30.6 [S] (Scenario) — Node.js Stops Responding
**Scenario:** A Node.js service intermittently stops responding to requests while average CPU utilization remains low. Restarting temporarily restores service.

**Question:** Build a hypothesis-driven investigation covering event-loop lag, thread-pool saturation, stuck dependencies, queue growth, resource exhaustion, and garbage collection.
- Which telemetry or profiling evidence would distinguish the hypotheses?
- What mitigations are safe during an incident, and how would you reproduce the failure?

### Q30.7 [S] (Scenario) — Package Works Only in One Environment
**Scenario:** A shared package works in a developer's bundler but fails for a Node.js ESM consumer and produces different runtime errors in CI.

**Question:** Diagnose module resolution, export maps, type declarations, runtime targets, dependency duplication, and differences between source and published artifacts.
- What consumer matrix would you create, and which tests should run against the packed package?

### Q30.8 [S] (Scenario) — Production Circular Import
**Scenario:** An application fails during production startup, but local development appears to work. The stack points to modules that import one another and initialize exported values at module load time.

**Question:** Determine whether a circular dependency and initialization order explain the failure, then redesign the dependency graph.
- How would you reproduce the production resolution path and prevent future cycles?

### Q30.9 [S] (Scenario) — Type-Checker Performance Regression
**Scenario:** As the repository grows, editor responsiveness and CI type-checking deteriorate. Recent changes introduced several complex mapped and conditional types.

**Question:** Establish a baseline, identify the costly type relationships, and simplify the API without losing important guarantees.
- Which compiler diagnostics, project boundaries, and representative type tests would you use?
- How would you prevent repeated regressions without banning advanced types wholesale?

### Q30.10 [L] (Scenario) — Shared Package Is a Coupling Point
**Scenario:** Teams want all common types and utilities in a single package. Changes to that package trigger widespread rebuilds, release coordination, and unrelated compatibility concerns.

**Question:** Decide which concepts truly belong together, how ownership and release cadence should work, and whether some duplication is preferable.
- How would you split the package safely and migrate consumers incrementally?
- Which architectural metrics or change-history evidence would support your decision?

### Q30.11 [L] (Scenario) — One Generic Client for Every Backend
**Scenario:** A platform team proposes a complex generic client intended to abstract every backend API, including services with different error semantics, authentication needs, and domain models.

**Question:** Evaluate the proposal against generated clients, shared transport primitives, and smaller domain-specific clients, then recommend a migration path.
- How would you test whether the abstraction reduces duplication without hiding meaningful contracts?
- What would you do if several teams have already adopted it?

### Q30.12 [L] (Scenario) — Internal Packages Block Upgrades
**Scenario:** A framework/runtime upgrade is blocked by dozens of internal packages with unclear ownership, undocumented exports, and inconsistent support policies.

**Question:** Create a plan that unblocks the critical path while keeping feature delivery moving and establishing sustainable package maintenance.
- How would you map dependencies, assign owners, define compatibility guarantees, and sequence releases?
- What signals would show the platform is less likely to repeat the blockage?

### Q30.13 [L] (Scenario) — Performance Culture Across Teams
**Scenario:** Multiple products have different performance targets, and teams use inconsistent profiling methods. Bundle size improves in one product while memory and interaction latency regress in another.

**Question:** Design shared performance capabilities and governance that support local goals but make measurements comparable and actionable.
- Which common metrics are useful, which must remain product-specific, and how would you avoid gaming a single score?

### Q30.14 [A] (Scenario) — Enterprise JavaScript Platform
**Scenario:** You are accountable for a multi-product platform spanning browsers, Node.js services, shared packages, and different release cadences. The organization wants safer defaults without centralizing every technical decision.

**Question:** Propose the platform's reference toolchain, supported runtime policy, package and contract standards, security controls, testing expectations, observability, and exception process.
- Which capabilities should be provided as paved roads rather than mandatory central services?
- How would you measure reliability, time-to-upgrade, developer experience, and the long-term cost of platform constraints?

### Q30.15 [A] (Scenario) — Enterprise Security and Modernization Priorities
**Scenario:** An audit identifies unsafe input handling, outdated dependencies, missing runtime validation, weak package boundaries, and inconsistent build configurations across many teams. Capacity is limited and some systems are business-critical legacy applications.

**Question:** Prioritize the portfolio of fixes and modernization work using risk, exposure, exploitability, business criticality, change cost, and rollback options.
- Which controls must be immediate, which can be phased, and how would you document accepted residual risk?
- How would you verify remediation and ensure that emergency exceptions do not become permanent policy?

