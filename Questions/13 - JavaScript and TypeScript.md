# JavaScript & TypeScript — Interview Question Bank

**Purpose:** A curated, interview-ready question bank covering JavaScript and TypeScript language semantics, runtime behavior, async programming, type-system design, build and package concerns, and production engineering for software engineers, senior engineers, technical leads, and software architects. Questions are organized by topic, progress from fundamentals to architect-level reasoning, and include realistic scenario-based questions with structured follow-ups. Main questions are independently understandable; follow-ups explore depth, trade-offs, failure modes, and production implications.

**How to use:** Levels indicate the depth of reasoning expected — [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Questions marked **(Scenario)** describe a realistic engineering situation. Questions marked **(Code)** include a snippet to read and critique. Short alternatives are optional, more conversational ways to open the same topic. This bank focuses on JavaScript and TypeScript as languages and platforms; browser/HTTP and .NET topics have separate banks.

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

**Q1.1 [J]** What is JavaScript, and how does it differ from TypeScript?

**Q1.2 [J]** What is ECMAScript, and how does it relate to JavaScript?

**Q1.3 [J]** What is a runtime environment, and how do browser and Node.js differ?

**Q1.4 [M]** What is the difference between the language and host APIs? Give examples of each.

**Q1.5 [M]** What is strict mode, and why does it matter?

**Q1.6 [S]** How would you explain JavaScript's execution model to a C# developer?

- **Q1.6.1:** What assumptions would you correct about threading, object model, and typing?

**Q1.7 [L] (Scenario)** You are choosing between JavaScript and TypeScript for a new project.

- **Q1.7.1:** What factors matter beyond the language itself?
- **Q1.7.2:** How would you justify the choice to a team with mixed experience?

---

## 2. Values, Types & Coercion

**Q2.1 [J]** What are JavaScript's primitive types, and how do they differ from objects?

**Q2.2 [J]** What is `null`, what is `undefined`, and how do they differ?

**Q2.3 [J]** What does `typeof` return, and what are its quirks?

**Q2.4 [M]** What are truthy and falsy values, and what are the falsy values?

**Q2.5 [M]** What is type coercion, and when does it occur?

**Q2.6 [M]** What is the difference between `===` and `==`, and when would you use each?

**Q2.7 [S]** What is `Object.is`, and how does it differ from `===`?

**Q2.8 [S]** What is `NaN`, and how would you test for it?

**Q2.9 [S]** What is floating-point behavior in JavaScript, and how would you handle money?

**Q2.10 [S]** What are safe integers, what is `BigInt`, and when would you use it?

**Q2.11 [S] (Scenario)** A check using `==` accepts values the developer did not expect.

- **Q2.11.1:** How would you make coercion explicit?
- **Q2.11.2:** What code-quality rules would you introduce to prevent recurrence?

**Q2.12 [S] (Scenario)** A calculation occasionally produces `NaN` and contaminates later results.

- **Q2.12.1:** Where would you validate numeric input?
- **Q2.12.2:** How would you fail fast on invalid numbers?

**Q2.13 [L] (Scenario)** You are establishing type-safety standards for a codebase.

- **Q2.13.1:** What rules would you enforce, and what would you leave to team judgment?

---

## 3. Variables, Scope & Hoisting

**Q3.1 [J]** What is the difference between `const`, `let`, and `var`, and when would you use each?

**Q3.2 [J]** What is block scope, function scope, and global scope?

**Q3.3 [M]** What is lexical scope, and how does it work?

**Q3.4 [M]** What is shadowing, and when is it dangerous?

**Q3.5 [M]** What is hoisting, and how does it affect `var`, `let`, and `const`?

**Q3.6 [S]** What is the Temporal Dead Zone, and what error occurs within it?

**Q3.7 [S]** Why prefer immutable bindings by default, and what benefits does it provide?

**Q3.8 [S] (Scenario)** A loop schedules callbacks that all print the same unexpected value.

- **Q3.8.1:** Which scope and closure behavior caused it?
- **Q3.8.2:** What is the minimal fix, and what is the more idiomatic fix?

**Q3.9 [S] (Scenario)** You are debugging a bug that only appears in one environment and suspect hoisting.

- **Q3.9.1:** What would you check first?
- **Q3.9.2:** How would you make the code less dependent on hoisting semantics?

**Q3.10 [L] (Scenario)** You are establishing variable declaration standards for a codebase.

- **Q3.10.1:** What would you ban, and what would you require?

---

## 4. Functions, Closures & `this`

**Q4.1 [J]** What is a function declaration, and what is a function expression?

**Q4.2 [J]** What is an arrow function, and how does it differ from a regular function?

**Q4.3 [M]** What are default parameters and rest parameters?

**Q4.4 [M]** What is a first-class function, and what is a higher-order function?

**Q4.5 [M]** What is a callback, and what problems can callbacks cause?

**Q4.6 [S]** What is a closure, how does it work, and what is a practical use case?

**Q4.7 [S]** What are closure retention risks, and how would you detect them?

**Q4.8 [S] (Scenario)** A method works when called through its object but fails when passed as a callback.

- **Q4.8.1:** How was `this` lost?
- **Q4.8.2:** What are the possible fixes, and what are the trade-offs?

**Q4.9 [S]** How does `this` get its value, and what are the binding rules?

**Q4.10 [S]** What is the difference between `call`, `apply`, and `bind`, and when would you use each?

**Q4.11 [S]** How do arrow functions handle `this` differently, and when is that helpful?

**Q4.12 [L] (Scenario)** You are reviewing function design across a codebase.

- **Q4.12.1:** What would you look for?
- **Q4.12.2:** How would you give useful feedback without over-prescribing style?

---

## 5. Objects, Arrays & Collections

**Q5.1 [J]** How do you create an object, and what are properties and methods?

**Q5.2 [J]** What is a computed property name, and what is object shorthand?

**Q5.3 [M]** What is destructuring, and how does it work for objects and arrays?

**Q5.4 [M]** What is spread syntax, and what is rest syntax?

**Q5.5 [M]** What is optional chaining, and what is nullish coalescing?

**Q5.6 [S]** What is shallow copying, and what are its limitations?

**Q5.7 [S]** What is deep copying, and how would you implement it?

**Q5.8 [S]** What is structured cloning, and what are its limitations?

**Q5.9 [S]** What are JSON cloning limitations, and when would you avoid it?

**Q5.10 [S] (Scenario)** An object spread appears to clone state, but a nested change mutates the original.

- **Q5.10.1:** Which copy assumption failed?
- **Q5.10.2:** How would you fix it without deep-cloning everything?

**Q5.11 [S] (Scenario)** A map lookup fails after an apparently identical object is reconstructed.

- **Q5.11.1:** How does reference identity affect the key?
- **Q5.11.2:** What are the possible fixes?

**Q5.12 [S]** What is `Object.create`, and when would you use it?

**Q5.13 [J]** How do you traverse an array, and what is `for...of`?

**Q5.14 [M]** What do `map`, `filter`, and `reduce` do?

**Q5.15 [M]** What do `find`, `some`, and `every` do?

**Q5.16 [S]** Which array methods mutate, and which are non-mutating?

**Q5.17 [S]** What is a `Map`, and how does it differ from an object?

**Q5.18 [S]** What is a `Set`, and when would you use one?

**Q5.19 [S]** What is a `WeakMap` and a `WeakSet`, and when would you use them?

**Q5.20 [S]** What is the iterable protocol and the iterator protocol?

**Q5.21 [S]** What is a generator, and when would you use one?

**Q5.22 [S]** What is an async iterable, and how does it support streaming?

**Q5.23 [S]** What is lazy versus eager processing, and why does it matter?

**Q5.24 [S] (Scenario)** You need to process a very large array without blocking the main thread or exhausting memory.

- **Q5.24.1:** What techniques would you use?
- **Q5.24.2:** How would you decide between lazy processing and chunking?

**Q5.25 [L] (Scenario)** You are setting conventions for how arrays should be processed in a codebase.

- **Q5.25.1:** How would you choose between array methods and explicit loops?
- **Q5.25.2:** What would you standardize, and what would you leave to judgment?

---

## 6. Strings, Numbers & Unicode

**Q6.1 [M]** What is a template literal, and what can it do?

**Q6.2 [M]** What is string immutability, and what are the implications?

**Q6.3 [S]** What Unicode risks exist when treating strings as arrays of characters?

**Q6.4 [S] (Scenario)** A Unicode-aware length limit rejects or truncates visible characters incorrectly.

- **Q6.4.1:** Which string representation issue matters?
- **Q6.4.2:** How would you fix the length calculation?

**Q6.5 [S]** What is floating-point behavior in JavaScript, and how would you handle precision?

**Q6.6 [S]** What is `NaN`, and how do you test for it?

**Q6.7 [S]** What are safe integers, and what is `BigInt`?

**Q6.8 [S]** How would you format numbers for display, including localization?

**Q6.9 [L] (Scenario)** You are establishing string and number handling standards for a codebase.

- **Q6.9.1:** What would you ban, and what would you require?
- **Q6.9.2:** How would you handle money and identifiers consistently?

---

## 7. Prototypes, Classes & the Object Model

**Q7.1 [J]** What is the prototype chain, and how does it work?

**Q7.2 [J]** What is a constructor function, and how does it relate to classes?

**Q7.3 [M]** What is a class, and how does it differ from a constructor function?

**Q7.4 [M]** What are instance members versus static members?

**Q7.5 [S]** What are private fields, and how do they differ from TypeScript's `private`?

**Q7.6 [S] (Scenario)** A class hierarchy relies on TypeScript `private`, but runtime code can still access a field.

- **Q7.6.1:** Which privacy model was misunderstood?
- **Q7.6.2:** How would you enforce actual encapsulation?

**Q7.7 [S]** What is composition over inheritance, and why is it preferred?

**Q7.8 [S]** What is prototype pollution, and how would you prevent it?

**Q7.9 [S] (Scenario)** User input is merged into a configuration object and modifies inherited properties.

- **Q7.9.1:** How would you prevent prototype pollution here?
- **Q7.9.2:** What would you add to the codebase to prevent similar merges?

**Q7.10 [S]** What are property descriptors, and when would you use them?

**Q7.11 [S]** What are getters and setters, and what risks exist?

**Q7.12 [L] (Scenario)** You are designing a class hierarchy for a new domain model.

- **Q7.12.1:** What would you avoid?
- **Q7.12.2:** How would you encourage composition over deep inheritance?

---

## 8. Error Handling

**Q8.1 [J]** What is an `Error`, and how do you throw one?

**Q8.2 [J]** What is `try`/`catch`/`finally`, and how does it work?

**Q8.3 [M]** How do you create a custom error class, and why would you?

**Q8.4 [M]** How do you preserve useful error context, and what would you include?

**Q8.5 [S]** What is a swallowed failure, and why is it dangerous?

**Q8.6 [S]** How would you handle errors in async code, including unhandled rejections?

**Q8.7 [S]** What is error propagation, and how would you design it?

**Q8.8 [S]** How would you aggregate multiple failures, and what would you use?

**Q8.9 [S] (Scenario)** A global exception handler silently swallows every error.

- **Q8.9.1:** How would you preserve safe responses, rollback, logging, and alerting?
- **Q8.9.2:** How would you detect this pattern across the codebase?

**Q8.10 [L] (Scenario)** You are standardizing error handling across a codebase.

- **Q8.10.1:** What would you standardize, and how would you enforce it?
- **Q8.10.2:** How would you handle legacy code that does not follow the standard?

**Q8.11 [A] (Scenario)** You are designing error handling for a distributed JavaScript system.

- **Q8.11.1:** How would errors flow across services, queues, and clients?
- **Q8.11.2:** Where would you enforce boundaries between expected and unexpected failures?

---

## 9. Asynchronous JavaScript

**Q9.1 [J]** What is a Promise, and what are its states?

**Q9.2 [J]** What are `then`, `catch`, and `finally`?

**Q9.3 [J]** What are `async` and `await`?

**Q9.4 [M]** What is the difference between sequential and concurrent awaits, and when would you use each?

**Q9.5 [M]** What is Promise rejection, and how do you handle it?

**Q9.6 [M]** What is `AbortSignal`, and how do you use it for cancellation?

**Q9.7 [S]** What is `Promise.all`, `Promise.allSettled`, `Promise.race`, and `Promise.any`?

**Q9.8 [S] (Scenario)** `Promise.all` rejects early while other operations keep running.

- **Q9.8.1:** Which cancellation or cleanup behavior is required?
- **Q9.8.2:** How would you redesign so failures do not leak work?

**Q9.9 [S]** What is concurrency limiting, and how would you implement it?

**Q9.10 [S]** What is backpressure, and why does it matter?

**Q9.11 [S]** What is a timeout, and how would you compose it with cancellation?

**Q9.12 [S] (Scenario)** An `async` loop runs requests sequentially and misses its latency target.

- **Q9.12.1:** When should work run concurrently, and how would you bound it?
- **Q9.12.2:** What would you change in the code?

**Q9.13 [S] (Scenario)** Thousands of Promises are created at once and overload a dependency.

- **Q9.13.1:** How would concurrency limiting and backpressure change the design?
- **Q9.13.2:** What would you measure to confirm the fix?

**Q9.14 [S] (Scenario)** A retry repeats a non-idempotent operation after an ambiguous timeout.

- **Q9.14.1:** Where should retry safety be established?
- **Q9.14.2:** How would you design the API so retries are safe?

**Q9.15 [L] (Scenario)** You are designing async architecture for a complex JavaScript application.

- **Q9.15.1:** What conventions would you standardize for cancellation, timeouts, and error propagation?
- **Q9.15.2:** How would you keep the design consistent across teams?

**Q9.16 [A] (Scenario)** You are designing async behavior across a distributed JavaScript system.

- **Q9.16.1:** How would you reconcile client, edge, and backend async models?
- **Q9.16.2:** Where would you enforce idempotency and retry safety?

---

## 10. Event Loop, Browser & Node Concurrency

**Q10.1 [M]** What is the call stack, and what is the task queue?

**Q10.2 [M]** What is the microtask queue, and how does it differ from the task queue?

**Q10.3 [S] (Scenario)** A resolved Promise callback runs before a zero-delay timer.

- **Q10.3.1:** How do tasks and microtasks explain the order?
- **Q10.3.2:** What practical rules would you teach the team from this?

**Q10.4 [S]** What is a long task, and how does it affect rendering?

**Q10.5 [S]** What is microtask starvation, and how would you prevent it?

**Q10.6 [S] (Scenario)** A recursive microtask chain freezes rendering despite no synchronous infinite loop.

- **Q10.6.1:** How would you yield safely?
- **Q10.6.2:** What code change would you make?

**Q10.7 [S]** What is rendering opportunity, and how does it relate to the event loop?

**Q10.8 [S]** What is timer clamping, and when does it occur?

**Q10.9 [S] (Scenario)** A Node service has low CPU but rising event-loop lag.

- **Q10.9.1:** Which synchronous work, callbacks, or garbage collection would you profile?
- **Q10.9.2:** What would you change?

**Q10.10 [S]** What is the difference between browser and Node scheduling, and what compatibility issues exist?

**Q10.11 [M]** What is the main thread, and why does blocking it matter?

**Q10.12 [M]** What is a Web Worker, and when would you use one?

**Q10.13 [S]** What is structured cloning, and what are transferable objects?

**Q10.14 [S] (Scenario)** A dashboard performs heavy calculation on the main thread and drops user input.

- **Q10.14.1:** Would chunking or a Web Worker fit better?
- **Q10.14.2:** How would you choose between them?

**Q10.15 [L] (Scenario)** You are profiling event-loop behavior in production.

- **Q10.15.1:** What tools would you use?
- **Q10.15.2:** What would you alert on?

**Q10.16 [A] (Scenario)** You are designing for event-loop health at scale.

- **Q10.16.1:** What patterns would you standardize for both browser and Node runtimes?
- **Q10.16.2:** How would you handle workloads that do not fit the event-loop model?

---

## 11. Modules

**Q11.1 [J]** What is a module, and how does it differ from a script?

**Q11.2 [M]** What is a named export, and what is a default export?

**Q11.3 [M]** What is a static import, and what is a dynamic import?

**Q11.4 [M]** What is module scope, and how does it work?

**Q11.5 [S]** What are live bindings, and how do they differ from copies?

**Q11.6 [S]** What is a circular dependency, and how can it fail?

**Q11.7 [S] (Scenario)** A circular import produces an undefined binding only during application startup.

- **Q11.7.1:** How would live bindings and initialization order explain it?
- **Q11.7.2:** What would you change?

**Q11.8 [S]** What is ECMAScript Modules, what is CommonJS, and how do they differ?

**Q11.9 [S] (Scenario)** A package works in CommonJS but fails for ECMAScript-module consumers.

- **Q11.9.1:** Which exports and module-resolution settings need review?
- **Q11.9.2:** What would you change in the package manifest?

**Q11.10 [S]** What is module resolution, and how does it work in Node?

**Q11.11 [L] (Scenario)** You are choosing a module format for a project that will ship to multiple runtimes.

- **Q11.11.1:** What factors matter?
- **Q11.11.2:** What trade-offs would you accept?

**Q11.12 [A] (Scenario)** You are managing module compatibility across a platform with many packages.

- **Q11.12.1:** What conventions would you standardize?
- **Q11.12.2:** How would you detect drift?

---

## 12. TypeScript Fundamentals

**Q12.1 [J]** What is TypeScript, and what does it add to JavaScript?

**Q12.2 [J]** What are primitive types, arrays, and tuples in TypeScript?

**Q12.3 [J]** What is a type alias, and what is an interface?

**Q12.4 [M]** What is type inference, and when would you annotate explicitly?

**Q12.5 [M]** What is a union type, and what is an intersection type?

**Q12.6 [M]** What is a literal type, and when would you use one?

**Q12.7 [S]** What is structural typing, and how does it differ from nominal typing?

**Q12.8 [S]** What is type erasure, and what does it mean at runtime?

**Q12.9 [S]** What is the difference between `any` and `unknown`, and when would you use each?

**Q12.10 [S]** What is `never`, and when does it appear?

**Q12.11 [S]** What is `void`, and how does it differ from `undefined`?

**Q12.12 [S]** What is a type assertion, and why can it be unsafe?

**Q12.13 [S]** What is a non-null assertion, and when would you avoid it?

**Q12.14 [S] (Scenario)** An API response is cast to a TypeScript interface and later causes a runtime failure.

- **Q12.14.1:** Why was the assertion insufficient?
- **Q12.14.2:** What would you change at the boundary?

**Q12.15 [S]** Why is runtime validation still required even with strict TypeScript?

**Q12.16 [L] (Scenario)** You are standardizing TypeScript configuration for a codebase.

- **Q12.16.1:** Which compiler options would you enable, and why?
- **Q12.16.2:** How would you handle legacy code that cannot pass strict options yet?

---

## 13. Narrowing, Control Flow & Type Guards

**Q13.1 [M]** What is type narrowing, and how does it work?

**Q13.2 [M]** What is `typeof` narrowing, `instanceof` narrowing, and property-check narrowing?

**Q13.3 [M]** What is equality narrowing?

**Q13.4 [S]** What is control-flow analysis, and how does it work?

**Q13.5 [S]** What is a discriminated union, and how would you use one?

**Q13.6 [S]** What is a user-defined type guard, and how would you write one?

**Q13.7 [S]** What is an assertion function, and when would you use one?

**Q13.8 [S]** What is exhaustive checking, and how would you implement it?

**Q13.9 [S] (Scenario)** A union of workflow states permits impossible property combinations.

- **Q13.9.1:** How would a discriminated union improve it?
- **Q13.9.2:** How would you refactor incrementally?

**Q13.10 [S]** How would you make invalid states unrepresentable, and what patterns would you use?

**Q13.11 [L] (Scenario)** You are reviewing type narrowing across a codebase.

- **Q13.11.1:** What would you look for?
- **Q13.11.2:** How would you catch narrowing patterns that rely on assumptions?

---

## 14. Generics & Type-Level Design

**Q14.1 [M]** What is a generic function, and what is a generic type?

**Q14.2 [M]** What is a generic constraint, and when would you use one?

**Q14.3 [S]** What is `keyof`, and how would you use it?

**Q14.4 [S]** What is an indexed access type, and when would you use it?

**Q14.5 [S]** What is a generic default, and when would you use one?

**Q14.6 [S]** When would you infer type arguments, and when would you specify them?

**Q14.7 [S] (Scenario)** A generic utility accepts almost every type but provides weak inference and unreadable errors.

- **Q14.7.1:** When should its abstraction be narrowed?
- **Q14.7.2:** How would you measure whether the change improved usability?

**Q14.8 [S]** How would you design useful generic boundaries, and what would you avoid?

**Q14.9 [S]** What is a generic repository pitfall, and why is it often problematic?

**Q14.10 [L] (Scenario)** You are evaluating a complex generic abstraction.

- **Q14.10.1:** What factors would you weigh?
- **Q14.10.2:** How would you decide whether to keep or simplify it?

**Q14.11 [A] (Scenario)** You are governing type-level complexity across a codebase.

- **Q14.11.1:** What limits would you set?
- **Q14.11.2:** How would you measure type-checker performance and developer experience?

---

## 15. Utility, Derived & Advanced Types

**Q15.1 [S]** What is `Partial<T>`, `Required<T>`, and `Readonly<T>`?

**Q15.2 [S]** What is `Pick<T, K>`, `Omit<T, K>`, and `Record<K, V>`?

**Q15.3 [S]** What is `Exclude<T, U>`, `Extract<T, U>`, `ReturnType<T>`, and `Parameters<T>`?

**Q15.4 [S]** How would you choose between `Pick` and `Omit`, and what factors matter?

**Q15.5 [S]** What is a mapped type, and how would you write one?

**Q15.6 [S]** What is a conditional type, and when would you use one?

**Q15.7 [S]** What is `infer`, and how would you use it?

**Q15.8 [S]** What is a template-literal type, and when would you use one?

**Q15.9 [S]** What is a distributive conditional type?

**Q15.10 [S]** What is key remapping in a mapped type?

**Q15.11 [S]** What is `satisfies`, and how does it differ from a type annotation?

**Q15.12 [S]** What is a const assertion, and how does it affect inference?

**Q15.13 [S]** What is assignability, and what is variance?

**Q15.14 [S]** What is function-parameter variance, and why does it matter?

**Q15.15 [S]** What is an excess-property check, and when does it occur?

**Q15.16 [S]** What is type widening, and how would you prevent it?

**Q15.17 [S]** What is nominal branding, and when would you use it?

**Q15.18 [S]** What are TypeScript's soundness limitations? Give examples.

**Q15.19 [S] (Scenario)** A shared identifier is represented by `string`, so user IDs and order IDs are accidentally swapped.

- **Q15.19.1:** Would branded types help?
- **Q15.19.2:** How would you introduce branding without breaking call sites?

**Q15.20 [S] (Scenario)** A callback type accepts an unsafe parameter relationship.

- **Q15.20.1:** Which variance rule should be examined?
- **Q15.20.2:** How would you fix it?

**Q15.21 [S] (Scenario)** A mapped conditional type slows editor and compiler performance across the repository.

- **Q15.21.1:** How would you simplify the public contract?
- **Q15.21.2:** How would you measure the improvement?

**Q15.22 [L] (Scenario)** A type-level abstraction prevents many errors but is understood by few engineers.

- **Q15.22.1:** How would you evaluate its net value?
- **Q15.22.2:** What alternatives would you consider?

**Q15.23 [L] (Scenario)** You are designing a type utility library for a platform.

- **Q15.23.1:** What principles would you follow?
- **Q15.23.2:** How would you handle contributions and API stability?

**Q15.24 [A] (Scenario)** You are governing advanced type usage across a platform.

- **Q15.24.1:** What would you allow, recommend, and prohibit?
- **Q15.24.2:** How would you balance type safety against readability?

---

## 16. TypeScript Classes

**Q16.1 [M]** What are access modifiers — `private`, `protected`, `public`?

**Q16.2 [M]** What is an abstract class, and when would you use one?

**Q16.3 [M]** What is a parameter property, and how does it work?

**Q16.4 [S]** What is `implements`, and how does it differ from `extends`?

**Q16.5 [S]** What is override checking, and how would you use it?

**Q16.6 [S] (Scenario)** A class hierarchy relies on TypeScript `private`, but runtime code can still access a field.

- **Q16.6.1:** Which privacy model was misunderstood?
- **Q16.6.2:** How would you enforce actual encapsulation at runtime?

**Q16.7 [S]** How would you design a class hierarchy, and what would you avoid?

**Q16.8 [L] (Scenario)** You are deciding between classes and functions for a new module.

- **Q16.8.1:** What factors matter?
- **Q16.8.2:** How would you decide and document the choice?

---

## 17. Runtime Boundaries & Validation

**Q17.1 [S]** What is JSON as untrusted data, and why is it dangerous?

**Q17.2 [S]** What is schema validation, and when would you use it?

**Q17.3 [S]** What is parsing and transformation at a boundary?

**Q17.4 [S]** What are API-generated types, and how would you keep them in sync?

**Q17.5 [S]** What is the difference between validation and type assertion, and when would you use each?

**Q17.6 [S]** What is a versioned contract, and how would you manage it?

**Q17.7 [S]** What is error reporting at a boundary, and what would you include?

**Q17.8 [S] (Scenario)** An API response is cast to a TypeScript interface and later causes a runtime failure.

- **Q17.8.1:** Why was the assertion insufficient?
- **Q17.8.2:** What would you add at the boundary?

**Q17.9 [S] (Scenario)** Two generated API clients define structurally identical but independently evolving types.

- **Q17.9.1:** Where should the contract source live?
- **Q17.9.2:** How would you prevent divergent evolution?

**Q17.10 [L] (Scenario)** You are designing runtime validation at boundaries across a system.

- **Q17.10.1:** What patterns would you standardize?
- **Q17.10.2:** How would you keep validation consistent with TypeScript types?

**Q17.11 [A] (Scenario)** You are governing contracts across a platform.

- **Q17.11.1:** Where would contracts live, and who owns them?
- **Q17.11.2:** How would you manage version evolution?

---

## 18. Memory Management

**Q18.1 [S]** What is reachability, and how does garbage collection work?

**Q18.2 [S]** What are strong references, and what are weak references?

**Q18.3 [S]** What are detached DOM trees, and how do they occur?

**Q18.4 [S]** What are retained closures, and how would you detect them?

**Q18.5 [S]** What are event-listener leaks, and how would you prevent them?

**Q18.6 [S]** What are timer leaks, and what are subscription leaks?

**Q18.7 [S]** What is a heap snapshot, and how would you use it?

**Q18.8 [S]** What is a retaining path, and how would you find it?

**Q18.9 [S] (Scenario)** Memory grows after repeatedly opening and closing a page.

- **Q18.9.1:** How would detached DOM nodes, listeners, timers, and subscriptions be investigated?
- **Q18.9.2:** What would you change?

**Q18.10 [S] (Scenario)** A closure retains a large response object long after the request completes.

- **Q18.10.1:** How would you find the retaining path?
- **Q18.10.2:** What would you change?

**Q18.11 [L] (Scenario)** You are investigating a memory leak in a long-running application.

- **Q18.11.1:** How would you distinguish a real leak from a GC cycle?
- **Q18.11.2:** How would you confirm the fix?

**Q18.12 [A] (Scenario)** You are designing for memory health at scale across browsers and servers.

- **Q18.12.1:** What patterns would you standardize?
- **Q18.12.2:** How would you monitor memory behavior in production?

---

## 19. Performance & Profiling

**Q19.1 [S]** What is parsing cost, compilation cost, and execution cost?

**Q19.2 [S]** What is object-shape stability, and why does it matter conceptually?

**Q19.3 [S]** What is allocation pressure, and how would you reduce it?

**Q19.4 [S]** What is DOM batching, and why does it matter?

**Q19.5 [S]** What triggers layout, and what triggers paint?

**Q19.6 [S]** What is a long task, and how would you detect it?

**Q19.7 [S]** How would you profile CPU, memory, and rendering?

**Q19.8 [S] (Scenario)** A performance optimization reduces operations but causes more allocation and garbage collection.

- **Q19.8.1:** Which measurement determines the better implementation?
- **Q19.8.2:** How would you decide?

**Q19.9 [S] (Scenario)** A package import adds hundreds of kilobytes despite using one function.

- **Q19.9.1:** Which exports, side effects, and tree-shaking behavior would you inspect?
- **Q19.9.2:** What would you change?

**Q19.10 [S] (Scenario)** A Node endpoint processes large files by buffering them entirely.

- **Q19.10.1:** How would streams and backpressure change memory use?
- **Q19.10.2:** What would you change?

**Q19.11 [S] (Scenario)** Production errors are unreadable because source maps are missing or publicly exposed.

- **Q19.11.1:** How would you support diagnostics securely?
- **Q19.11.2:** What would you change in the build and hosting?

**Q19.12 [L] (Scenario)** You are setting performance budgets for a JavaScript application.

- **Q19.12.1:** What would you measure?
- **Q19.12.2:** How would you enforce budgets across teams?

**Q19.13 [A] (Scenario)** You are building a performance culture around a JavaScript platform.

- **Q19.13.1:** What capabilities and tooling would you provide?
- **Q19.13.2:** How would you measure improvement?

---

## 20. Metaprogramming

**Q20.1 [S]** What is a Symbol, and when would you use one?

**Q20.2 [S]** What is a well-known symbol, and what are examples?

**Q20.3 [S]** What is a Proxy, and when would you use one?

**Q20.4 [S]** What is Reflect, and how does it relate to Proxy?

**Q20.5 [S]** What is a decorator, and when would you use one?

**Q20.6 [S]** What is metadata, and what is the runtime cost?

**Q20.7 [S]** What are transparent-wrapper limitations?

**Q20.8 [L] (Scenario)** You are considering metaprogramming for a cross-cutting concern.

- **Q20.8.1:** When would you use it, and what would you avoid?
- **Q20.8.2:** What alternatives would you evaluate?

---

## 21. Security

**Q21.1 [S]** What is cross-site scripting, and how would you prevent it?

**Q21.2 [S]** What is prototype pollution, and how would you prevent it?

**Q21.3 [S]** What is unsafe dynamic evaluation, and why is it dangerous?

**Q21.4 [S]** What is regular-expression denial of service, and how would you prevent it?

**Q21.5 [S]** What is dependency compromise, and how would you mitigate it?

**Q21.6 [S] (Scenario)** A browser bundle contains an API secret from an environment variable.

- **Q21.6.1:** Why can browser-delivered configuration never be secret?
- **Q21.6.2:** What would you change?

**Q21.7 [S]** What is safe object merging, and how would you implement it?

**Q21.8 [S]** What is output encoding, and how does it differ from sanitization?

**Q21.9 [S] (Scenario)** A regular expression becomes exponentially slow on attacker-controlled input.

- **Q21.9.1:** Which safer validation approach would you use?
- **Q21.9.2:** How would you audit the codebase for similar patterns?

**Q21.10 [S] (Scenario)** A transitive package executes malicious installation code.

- **Q21.10.1:** Which registry, lock-file, provenance, and CI controls would limit exposure?
- **Q21.10.2:** How would you respond if the package is already deployed?

**Q21.11 [L] (Scenario)** You are securing a JavaScript application that runs in browsers, Node services, and edge runtimes.

- **Q21.11.1:** What controls would you standardize?
- **Q21.11.2:** How would you keep them consistent across runtimes?

**Q21.12 [A] (Scenario)** You are governing security across a JavaScript platform.

- **Q21.12.1:** What would you enforce, and what would you leave to teams?
- **Q21.12.2:** How would you measure effectiveness?

---

## 22. Build & Bundle

**Q22.1 [S]** What is transpilation, what is a polyfill, and how do they differ?

**Q22.2 [S]** What is tree shaking, and how does it work?

**Q22.3 [S]** What is side-effect metadata, and why does it matter?

**Q22.4 [S]** What is code splitting, and when would you use it?

**Q22.5 [S]** What is a dynamic chunk, and how does it work?

**Q22.6 [S]** What is a source map, and why is it important?

**Q22.7 [S]** What is the difference between development and production builds?

**Q22.8 [S]** What is a bundle budget, and how would you enforce it?

**Q22.9 [S] (Scenario)** A package import adds hundreds of kilobytes despite using one function.

- **Q22.9.1:** Which exports, side effects, and tree-shaking behavior would you inspect?
- **Q22.9.2:** What would you change in the build configuration?

**Q22.10 [L] (Scenario)** You are optimizing a build that has grown slow and produced large bundles.

- **Q22.10.1:** What would you measure?
- **Q22.10.2:** What would you change first?

**Q22.11 [A] (Scenario)** You are governing build tooling across a platform with many packages.

- **Q22.11.1:** What would you standardize, and what would you leave to each package?
- **Q22.11.2:** How would you handle teams that want a different toolchain?

---

## 23. Package & Dependency Design

**Q23.1 [S]** What is a public export, and why does it matter?

**Q23.2 [S]** What is semantic versioning, and how would you apply it?

**Q23.3 [S]** What is a peer dependency, and when would you use one?

**Q23.4 [S]** What are duplicate runtime dependencies, and why are they dangerous?

**Q23.5 [S]** What is a lock file, and why is it important?

**Q23.6 [S]** What is package provenance, and how would you verify it?

**Q23.7 [S]** What is supply-chain security, and how would you implement it?

**Q23.8 [S]** What is a deprecation strategy, and how would you manage it?

**Q23.9 [S] (Scenario)** Two packages load incompatible singleton runtime versions.

- **Q23.9.1:** Would peer dependencies or isolation be safer?
- **Q23.9.2:** How would you fix the immediate problem?

**Q23.10 [S] (Scenario)** A transitive package executes malicious installation code.

- **Q23.10.1:** Which registry, lock-file, provenance, and CI controls would limit exposure?
- **Q23.10.2:** How would you detect similar packages already in the dependency tree?

**Q23.11 [L] (Scenario)** You are designing a public package for a platform.

- **Q23.11.1:** What principles would you follow for its API surface?
- **Q23.11.2:** How would you handle versioning and deprecation?

**Q23.12 [A] (Scenario)** You are governing dependencies across a platform with many packages.

- **Q23.12.1:** What policies would you set?
- **Q23.12.2:** How would you balance standardization against team autonomy?

---

## 24. Node.js Backend Concerns

**Q24.1 [S]** What is event-driven I/O, and how does it work?

**Q24.2 [S]** What is event-loop blocking, and how would you avoid it?

**Q24.3 [S]** What is a Worker thread, and when would you use one?

**Q24.4 [S]** What is a stream, and what is backpressure?

**Q24.5 [S]** What is a process signal, and how would you handle one?

**Q24.6 [S]** What is an unhandled rejection, and how would you handle it?

**Q24.7 [S]** What is connection cleanup, and what is resource cleanup?

**Q24.8 [S]** How would you place CPU-bound work in a Node service, and what would you use?

**Q24.9 [S] (Scenario)** A Node service has low CPU but rising event-loop lag.

- **Q24.9.1:** Which synchronous work, callbacks, or garbage collection would you profile?
- **Q24.9.2:** What would you change?

**Q24.10 [S] (Scenario)** A Node endpoint processes large files by buffering them entirely.

- **Q24.10.1:** How would streams and backpressure change memory use?
- **Q24.10.2:** What would you change?

**Q24.11 [L] (Scenario)** You are designing a Node.js backend for a high-throughput service.

- **Q24.11.1:** What patterns would you use for CPU-bound work, I/O, and errors?
- **Q24.11.2:** How would you structure the project to keep the event loop healthy?

**Q24.12 [A] (Scenario)** You are scaling a Node.js service across regions.

- **Q24.12.1:** What operational concerns matter most?
- **Q24.12.2:** How would you detect and address degradation?

---

## 25. Testing

**Q25.1 [S]** How would you test a pure function?

**Q25.2 [S]** How would you test async code?

**Q25.3 [S]** How would you control time, and why is it important?

**Q25.4 [S]** How would you test the DOM?

**Q25.5 [S]** What is boundary mocking, and when would you use it?

**Q25.6 [S]** What is a type-level test, and when would you use one?

**Q25.7 [S]** How would you avoid implementation-bound tests?

**Q25.8 [S] (Scenario)** A test verifies that a repository method was called but never checks the resulting business outcome.

- **Q25.8.1:** What confidence is missing?
- **Q25.8.2:** What would you assert instead?

**Q25.9 [S]** How would you test that a Promise-based API is cancellable and cleans up correctly?

**Q25.10 [L] (Scenario)** You are designing a testing strategy for a JavaScript and TypeScript codebase.

- **Q25.10.1:** What test levels would you standardize?
- **Q25.10.2:** How would you keep tests fast and readable?

**Q25.11 [A] (Scenario)** You are governing testing across a platform with many packages.

- **Q25.11.1:** What would you require, and what would you recommend?
- **Q25.11.2:** How would you measure quality outcomes?

---

## 26. Code Quality & Static Analysis

**Q26.1 [S]** What is linting, and why does it matter?

**Q26.2 [S]** What is formatting, and how would you enforce it?

**Q26.3 [S]** What are strict compiler options, and which ones matter most?

**Q26.4 [S]** What is unused-code detection, and how would you implement it?

**Q26.5 [S]** Why use explicit boundary types?

**Q26.6 [S]** Why prefer small functions and cohesive modules?

**Q26.7 [S] (Scenario)** A team disables strict TypeScript because it is noisy.

- **Q26.7.1:** How would you improve signal and adoption?
- **Q26.7.2:** What would you enable first?

**Q26.8 [L] (Scenario)** You are setting code-quality standards for a codebase.

- **Q26.8.1:** What would you enforce, and what would you leave to judgment?
- **Q26.8.2:** How would you handle legacy code that does not meet the standards?

**Q26.9 [A] (Scenario)** You are governing code quality across many teams.

- **Q26.9.1:** What would you standardize, and what would you leave local?
- **Q26.9.2:** How would you measure improvement?

---

## 27. Migration & Modernization

**Q27.1 [S]** How would you migrate JavaScript to strict TypeScript?

**Q27.2 [S]** How would you migrate CommonJS to ECMAScript Modules?

**Q27.3 [S]** How would you migrate legacy async callbacks to Promises?

**Q27.4 [S]** How would you extract framework-independent domain code?

**Q27.5 [S]** How would you handle dependency and runtime upgrades?

**Q27.6 [S]** What is incremental compiler strictness, and how would you implement it?

**Q27.7 [S]** How would you verify compatibility during a migration?

**Q27.8 [S] (Scenario)** A large JavaScript codebase must adopt strict TypeScript without stopping feature delivery.

- **Q27.8.1:** How would you sequence the migration?
- **Q27.8.2:** What would you migrate first?

**Q27.9 [S] (Scenario)** Framework upgrades are blocked by dozens of internal packages.

- **Q27.9.1:** Which compatibility and ownership model should change?
- **Q27.9.2:** How would you unblock the upgrade without freezing feature work?

**Q27.10 [L] (Scenario)** You are planning a migration for a large JavaScript and TypeScript codebase.

- **Q27.10.1:** How would you sequence the phases?
- **Q27.10.2:** How would you measure progress and risk?

**Q27.11 [A] (Scenario)** You are governing modernization across a platform.

- **Q27.11.1:** What would you standardize, and what would you leave to teams?
- **Q27.11.2:** How would you handle long-lived legacy code?

---

## 28. Senior & Architect Decisions

**Q28.1 [S]** How do you design a stable TypeScript library API?

**Q28.2 [S]** How do you model invalid states out of a workflow?

**Q28.3 [S]** How do you design cancellation and error propagation across async layers?

**Q28.4 [S]** How do you migrate a large JavaScript codebase to TypeScript?

**Q28.5 [S]** How do you govern dependencies and package boundaries in a monorepo?

**Q28.6 [S]** How do you balance runtime validation with static typing?

**Q28.7 [S]** How do you set browser and Node performance budgets?

**Q28.8 [S]** How do you evaluate a complex generic abstraction?

**Q28.9 [S]** How do you manage module-format and runtime upgrades across teams?

**Q28.10 [S]** How do you secure the JavaScript package supply chain?

**Q28.11 [S] (Scenario)** Teams want to share every type and utility in one package.

- **Q28.11.1:** Which ownership and coupling criteria should limit sharing?
- **Q28.11.2:** What would you recommend?

**Q28.12 [S] (Scenario)** A monorepo improves reuse, but every change rebuilds the estate.

- **Q28.12.1:** How would dependency boundaries and affected-project analysis help?
- **Q28.12.2:** What would you change?

**Q28.13 [S] (Scenario)** A platform team proposes one complex generic API client for every backend.

- **Q28.13.1:** Would generated clients or smaller domain clients be clearer?
- **Q28.13.2:** What would you recommend?

**Q28.14 [S] (Scenario)** Browser and Node runtimes require different capabilities from one package.

- **Q28.14.1:** How would conditional exports and package boundaries be designed?
- **Q28.14.2:** What would you change?

**Q28.15 [L] (Scenario)** You are designing a JavaScript and TypeScript platform for multiple products.

- **Q28.15.1:** What would the platform provide, and what would it require?
- **Q28.15.2:** How would you balance reuse against team autonomy?

**Q28.16 [A] (Scenario)** You are governing language and runtime standards across an enterprise.

- **Q28.16.1:** What would you standardize across JavaScript, TypeScript, Node, and browsers?
- **Q28.16.2:** How would you handle teams that already have strong local choices?

---

## 29. Code Reading & Debugging

For each snippet: state what the code does, identify what is wrong or risky, and propose the fix.

**Q29.1 [S] (Code)** What is wrong with this loop, and how would you fix it?

```javascript
for (var i = 0; i < 3; i++) {
    setTimeout(() => console.log(i), 0);
}
```

- **Q29.1.1:** Which scope behavior causes the output?

**Q29.2 [S] (Code)** What is wrong with this call, and how would you fix it?

```javascript
const obj = {
    name: "test",
    greet() { return this.name; }
};
const fn = obj.greet;
console.log(fn());
```

- **Q29.2.1:** How does `this` differ from lexical scope?

**Q29.3 [S] (Code)** What is wrong with this check?

```javascript
if (value == null) { /* ... */ }
```

- **Q29.3.1:** Which values does this match, and what would you use instead?

**Q29.4 [S] (Code)** What bug does this code introduce?

```javascript
const original = { nested: { count: 0 } };
const copy = { ...original };
copy.nested.count = 1;
```

- **Q29.4.1:** How would you make a safe copy?

**Q29.5 [S] (Code)** What is wrong with this map lookup?

```javascript
const map = new Map();
map.set({ id: 1 }, "value");
console.log(map.get({ id: 1 }));
```

- **Q29.5.1:** What would you use as the key instead?

**Q29.6 [S] (Code)** What is wrong with this check?

```javascript
const total = price + quantity;
if (total === NaN) { /* ... */ }
```

- **Q29.6.1:** How should NaN be tested?

**Q29.7 [S] (Code)** What problem does this string length represent?

```javascript
const len = "👍".length; // 2
```

- **Q29.7.1:** How would you measure visible length correctly?

**Q29.8 [S] (Code)** What is the performance problem here?

```javascript
const a = await fetchA();
const b = await fetchB();
const c = await fetchC();
```

- **Q29.8.1:** When would running them concurrently be correct?
- **Q29.8.2:** When would running them sequentially still be right?

**Q29.9 [S] (Code)** What risk does this pattern introduce?

```javascript
const results = await Promise.all(
    urls.map(url => fetch(url))
);
```

- **Q29.9.1:** What would you do for a large `urls` array?

**Q29.10 [S] (Code)** What problem does this code cause?

```javascript
function loop() {
    Promise.resolve().then(loop);
}
loop();
```

- **Q29.10.1:** How would you yield to the event loop?

**Q29.11 [S] (Code)** What is wrong with this effect, and how would you fix it?

```javascript
useEffect(() => {
    fetchData().then(setData);
}, []);
```

- **Q29.11.1:** What could happen if the component unmounts?

**Q29.12 [S] (Code)** What is wrong with this type usage?

```typescript
const user = response.json() as User;
```

- **Q29.12.1:** What runtime risk does it introduce?

**Q29.13 [S] (Code)** What is wrong with this usage?

```typescript
const value = maybeUndefined!.property;
```

- **Q29.13.1:** When is the assertion actually safe?

**Q29.14 [S] (Code)** What is wrong with this generic signature?

```typescript
function process<T>(input: T): T {
    return input;
}
```

- **Q29.14.1:** What would a more useful generic look like?

**Q29.15 [S] (Code)** What is wrong with this signature?

```typescript
function parse(data: any): any {
    return JSON.parse(data);
}
```

- **Q29.15.1:** What would you use instead of `any`?

**Q29.16 [S] (Code)** What vulnerability does this introduce?

```javascript
function merge(target, source) {
    for (const key in source) {
        target[key] = source[key];
    }
    return target;
}
```

- **Q29.16.1:** How would you make merging safe?

**Q29.17 [S] (Code)** What is wrong with this regular expression?

```javascript
const regex = /^(a+)+$/;
regex.test(userInput);
```

- **Q29.17.1:** What input would cause the problem, and how would you rewrite the pattern?

**Q29.18 [S] (Code)** What is wrong with this client-side secret?

```javascript
const API_KEY = process.env.REACT_APP_API_KEY;
```

- **Q29.18.1:** What should replace this?

**Q29.19 [S] (Code)** What is wrong with these modules?

```javascript
// a.js
import { b } from "./b.js";
export const a = b + 1;

// b.js
import { a } from "./a.js";
export const b = a + 1;
```

- **Q29.19.1:** Which binding could be `undefined`, and why?

**Q29.20 [S] (Code)** What is wrong with this listener?

```javascript
window.addEventListener("resize", handleResize);
// component unmounts without removing listener
```

- **Q29.20.1:** What is the impact over time?

**Q29.21 [S] (Code)** What is retained here?

```javascript
function createHandler() {
    const largeData = new Array(1000000).fill(0);
    return () => largeData.length;
}
```

- **Q29.21.1:** How would you avoid retaining `largeData`?

---

## 30. Scenario-Based Interviews

Long-form scenarios for a 20–40 minute interview conversation. Each opens with a realistic situation; follow-ups explore diagnosis, trade-offs, and prevention.

**Q30.1 [S] (Scenario)** A web application's memory grows steadily until the tab crashes.

*Short alternative (optional):* "Tell me how you've chased down a browser memory leak."

- **Q30.1.1:** How would you diagnose?
- **Q30.1.2:** What tools would you use?
- **Q30.1.3:** What would you fix, and how would you prevent recurrence?

**Q30.2 [S] (Scenario)** A dashboard takes several seconds to become interactive.

- **Q30.2.1:** How would you profile?
- **Q30.2.2:** What would you optimize first?
- **Q30.2.3:** What would you change?

**Q30.3 [S] (Scenario)** A production bundle grows to several megabytes, and first-load performance degrades.

- **Q30.3.1:** How would you analyze the bundle?
- **Q30.3.2:** What would you change?
- **Q30.3.3:** How would you prevent regression?

**Q30.4 [S] (Scenario)** A search feature occasionally shows results from outdated requests.

- **Q30.4.1:** How would you investigate?
- **Q30.4.2:** What would you fix?
- **Q30.4.3:** How would you test it?

**Q30.5 [S] (Scenario)** A large JavaScript codebase must adopt TypeScript while features continue shipping.

- **Q30.5.1:** How would you plan?
- **Q30.5.2:** What would you migrate first?
- **Q30.5.3:** How would you measure progress?

**Q30.6 [S] (Scenario)** A critical vulnerability is found in a transitive dependency.

- **Q30.6.1:** How would you assess the exposure?
- **Q30.6.2:** What would you do?
- **Q30.6.3:** How would you prevent future occurrences?

**Q30.7 [S] (Scenario)** A Node service occasionally stops responding while CPU stays low.

- **Q30.7.1:** How would you diagnose?
- **Q30.7.2:** What would you change?
- **Q30.7.3:** How would you prevent recurrence?

**Q30.8 [S] (Scenario)** A package works in one environment but fails in another.

- **Q30.8.1:** How would you investigate?
- **Q30.8.2:** What would you change?
- **Q30.8.3:** How would you test both environments?

**Q30.9 [S] (Scenario)** User input modifies object prototypes when merged into configuration.

- **Q30.9.1:** How would you detect the vulnerability?
- **Q30.9.2:** What would you fix?
- **Q30.9.3:** How would you prevent recurrence?

**Q30.10 [S] (Scenario)** A circular import causes runtime failures only in production.

- **Q30.10.1:** How would you diagnose?
- **Q30.10.2:** What would you change?
- **Q30.10.3:** How would you prevent recurrence?

**Q30.11 [S] (Scenario)** An unhandled Promise rejection crashes the process.

- **Q30.11.1:** How would you detect?
- **Q30.11.2:** What would you fix?
- **Q30.11.3:** How would you prevent recurrence?

**Q30.12 [S] (Scenario)** Type checking becomes slow and errors are unreadable as the codebase grows.

- **Q30.12.1:** How would you simplify?
- **Q30.12.2:** What would you measure?
- **Q30.12.3:** How would you prevent recurrence?

**Q30.13 [S] (Scenario)** Every change in a monorepo triggers a full rebuild.

- **Q30.13.1:** How would you analyze dependencies?
- **Q30.13.2:** What would you change?
- **Q30.13.3:** How would you govern boundaries?

**Q30.14 [S] (Scenario)** A security audit finds multiple issues across a JavaScript and Node codebase.

- **Q30.14.1:** How would you prioritize?
- **Q30.14.2:** What would you fix first?
- **Q30.14.3:** How would you verify the fixes?

**Q30.15 [S] (Scenario)** A new JavaScript runtime is required for the platform.

- **Q30.15.1:** How would you assess compatibility?
- **Q30.15.2:** What would you change?
- **Q30.15.3:** How would you test?

**Q30.16 [S] (Scenario)** A monorepo improves reuse, but every change triggers a full estate rebuild.

- **Q30.16.1:** How would dependency boundaries and affected-project analysis help?
- **Q30.16.2:** What would you change?

**Q30.17 [L] (Scenario)** Teams want to share every type and utility in one package, and it is becoming a coupling point.

- **Q30.17.1:** Which ownership and coupling criteria should limit sharing?
- **Q30.17.2:** What would you recommend?
- **Q30.17.3:** How would you govern the package over time?

**Q30.18 [L] (Scenario)** A platform team proposes one complex generic API client for every backend.

- **Q30.18.1:** Would generated clients or smaller domain clients be clearer?
- **Q30.18.2:** What would you recommend?
- **Q30.18.3:** How would you sequence the change if the recommendation differs from the proposal?

**Q30.19 [L] (Scenario)** Browser and Node runtimes require different capabilities from one package.

- **Q30.19.1:** How would conditional exports and package boundaries be designed?
- **Q30.19.2:** What would you change?
- **Q30.19.3:** How would you test both runtimes?

**Q30.20 [L] (Scenario)** A type-level abstraction prevents many errors but is understood by few engineers.

- **Q30.20.1:** How would you evaluate its net value?
- **Q30.20.2:** What would you recommend?
- **Q30.20.3:** How would you handle the trade-off between type safety and readability?

**Q30.21 [L] (Scenario)** Framework upgrades are blocked by dozens of internal packages.

- **Q30.21.1:** Which compatibility and ownership model should change?
- **Q30.21.2:** How would you unblock the upgrade without freezing feature work?
- **Q30.21.3:** How would you prevent this situation in the future?

**Q30.22 [A] (Scenario)** You are designing a JavaScript and TypeScript platform for multiple products and teams.

- **Q30.22.1:** What would the platform provide, and what would it require?
- **Q30.22.2:** How would you balance reuse against team autonomy?
- **Q30.22.3:** How would you measure the platform's effectiveness?

**Q30.23 [A] (Scenario)** You are governing language and runtime standards across an enterprise with JavaScript, TypeScript, Node, and browser clients.

- **Q30.23.1:** What would you standardize across languages and runtimes?
- **Q30.23.2:** How would you handle teams with strong local choices?
- **Q30.23.3:** How would you evolve the standards over time?

---

*End of question bank.*