# JavaScript & TypeScript — Complete Interview Questions

Practical questions only. No repetition. Levels: **J** Junior · **M** Mid · **S** Senior · **L** Lead · **A** Architect. Follow-ups indented where they naturally occur in a real interview.

---

## 1. Prerequisites & Language Fundamentals

- **(J)** What is JavaScript?
  - How does it differ from TypeScript?
- **(J)** What is ECMAScript?
  - How does it relate to JavaScript?
- **(J)** What is a runtime environment?
  - How do browser and Node.js differ?
- **(M)** What is the difference between the language and host APIs?
  - Give examples of each.
- **(M)** What is strict mode?
  - Why does it matter?
- **(S)** How would you explain JavaScript's execution model to a C# developer?
  - What assumptions would you correct?
- **(L)** How would you choose between JavaScript and TypeScript for a new project?
  - What factors matter?

---

## 2. Execution Environments

- **(J)** What is the browser runtime?
  - What APIs does it provide?
- **(J)** What is Node.js?
  - How does it differ from the browser?
- **(M)** What is the ECMAScript language?
  - What are host APIs?
- **(M)** What is strict mode?
  - What does it change?
- **(S)** What is a module?
  - How does module scope differ from global scope?
- **(S)** How do browser and Node environments differ in global objects?
  - What compatibility issues exist?
- **(S)** How would you write code that works in both browser and Node?
  - What would you abstract?
- **(L)** How would you standardize runtime support across a platform?
  - What policies would you set?
- **(A)** How would you design for multiple JavaScript runtimes?

---

## 3. Values, Types & Coercion

- **(J)** What are JavaScript's primitive types?
  - How do they differ from objects?
- **(J)** What is `null`?
  - What is `undefined`?
  - How do they differ?
- **(J)** What does `typeof` return?
  - What are its quirks?
- **(M)** What are truthy and falsy values?
  - List the falsy values.
- **(M)** What is type coercion?
  - When does it occur?
- **(M)** What is the difference between `===` and `==`?
  - When would you use each?
- **(S)** What is `Object.is`?
  - How does it differ from `===`?
- **(S)** What is `NaN`?
  - How would you test for it?
- **(S)** What is floating-point behavior in JavaScript?
  - How would you handle money?
- **(S)** What are safe integers?
  - What is `BigInt`?
  - When would you use it?
- **(S)** A check using `==` accepts values the developer did not expect.
  - How would you make coercion explicit?
- **(S)** A calculation occasionally produces `NaN` and contaminates later results.
  - Where would you validate numeric input?
- **(L)** How would you establish type-safety standards for a codebase?
  - What would you enforce?

---

## 4. Variables, Scope & Hoisting

- **(J)** What is the difference between `const`, `let`, and `var`?
  - When would you use each?
- **(J)** What is block scope?
  - What is function scope?
  - What is global scope?
- **(M)** What is lexical scope?
  - How does it work?
- **(M)** What is shadowing?
  - When is it dangerous?
- **(M)** What is hoisting?
  - How does it affect `var`, `let`, and `const`?
- **(S)** What is the Temporal Dead Zone?
  - What error occurs?
- **(S)** Why prefer immutable bindings by default?
  - What benefits does it provide?
- **(S)** A loop schedules callbacks that all print the same unexpected value.
  - Which scope and closure behavior caused it?
- **(S)** How would you debug a hoisting-related bug?
  - What would you check?
- **(L)** What variable declaration standards would you establish?
  - What would you ban?

---

## 5. Functions & Closures

- **(J)** What is a function declaration?
  - What is a function expression?
- **(J)** What is an arrow function?
  - How does it differ from a regular function?
- **(M)** What are default parameters?
  - What are rest parameters?
- **(M)** What is a first-class function?
  - What is a higher-order function?
- **(M)** What is a callback?
  - What problems can callbacks cause?
- **(S)** What is a closure?
  - How does it work?
  - Give a practical use case.
- **(S)** What are closure retention risks?
  - How would you detect them?
- **(S)** A method works when called through its object but fails when passed as a callback.
  - How was `this` lost?
- **(S)** How does `this` get its value?
  - What are the binding rules?
- **(S)** What is the difference between `call`, `apply`, and `bind`?
  - When would you use each?
- **(S)** How do arrow functions handle `this` differently?
  - When is that helpful?
- **(L)** How would you review function design in a codebase?
  - What would you look for?

---

## 6. Objects & Arrays

- **(J)** How do you create an object?
  - What are properties and methods?
- **(J)** What is computed property name?
  - What is object shorthand?
- **(M)** What is destructuring?
  - How does it work for objects and arrays?
- **(M)** What is spread syntax?
  - What is rest syntax?
- **(M)** What is optional chaining?
  - What is nullish coalescing?
- **(S)** What is shallow copying?
  - What are its limitations?
- **(S)** What is deep copying?
  - How would you implement it?
- **(S)** What is structured cloning?
  - What are its limitations?
- **(S)** What are JSON cloning limitations?
  - When would you avoid it?
- **(S)** An object spread appears to clone state, but a nested change mutates the original.
  - Which copy assumption failed?
- **(S)** A map lookup fails after an apparently identical object is reconstructed.
  - How does reference identity affect the key?
- **(S)** What is `Object.create`?
  - When would you use it?
- **(L)** How would you handle immutable state updates?
  - What patterns would you use?

---

## 7. Arrays & Collections

- **(J)** How do you traverse an array?
  - What is `for...of`?
- **(M)** What does `map` do?
  - What does `filter` do?
  - What does `reduce` do?
- **(M)** What does `find` do?
  - What does `some` do?
  - What does `every` do?
- **(S)** Which array methods mutate?
  - Which are non-mutating?
- **(S)** What is a `Map`?
  - How does it differ from an object?
- **(S)** What is a `Set`?
  - When would you use one?
- **(S)** What is a `WeakMap`?
  - What is a `WeakSet`?
  - When would you use them?
- **(S)** What is an iterable protocol?
  - What is an iterator protocol?
- **(S)** What is a generator?
  - When would you use one?
- **(S)** What is an async iterable?
  - How does it support streaming?
- **(S)** What is lazy versus eager processing?
  - Why does it matter?
- **(S)** How would you process a large array without blocking?
  - What would you use?
- **(L)** How would you choose between array methods and loops?
  - What factors matter?

---

## 8. Strings & Numbers

- **(M)** What is a template literal?
  - What can it do?
- **(M)** What is string immutability?
  - What are the implications?
- **(S)** What Unicode risks exist when treating strings as arrays of characters?
- **(S)** A Unicode-aware length limit rejects or truncates visible characters incorrectly.
  - Which string representation issue matters?
- **(S)** What is floating-point behavior?
  - How would you handle precision?
- **(S)** What is `NaN`?
  - How do you test for it?
- **(S)** What are safe integers?
  - What is `BigInt`?
- **(S)** How would you format numbers for display?
  - What about localization?
- **(L)** What string and number handling standards would you establish?
  - What would you ban?

---

## 9. Prototypes & Object Model

- **(J)** What is the prototype chain?
  - How does it work?
- **(J)** What is a constructor function?
  - How does it relate to classes?
- **(M)** What is a class?
  - How does it differ from a constructor function?
- **(M)** What are instance members?
  - What are static members?
- **(S)** What are private fields?
  - How do they differ from TypeScript's `private`?
- **(S)** A class hierarchy relies on TypeScript `private`, but runtime code can still access a field.
  - Which privacy model was misunderstood?
- **(S)** What is composition over inheritance?
  - Why is it preferred?
- **(S)** What is prototype pollution?
  - How would you prevent it?
- **(S)** User input is merged into a configuration object and modifies inherited properties.
  - How would you prevent prototype pollution?
- **(S)** What are property descriptors?
  - When would you use them?
- **(S)** What are getters and setters?
  - What risks exist?
- **(L)** How would you design a class hierarchy?
  - What would you avoid?

---

## 10. Error Handling

- **(J)** What is an `Error`?
  - How do you throw one?
- **(J)** What is `try`/`catch`/`finally`?
  - How does it work?
- **(M)** How do you create a custom error class?
  - Why would you?
- **(M)** How do you preserve useful error context?
  - What would you include?
- **(S)** What is a swallowed failure?
  - Why is it dangerous?
- **(S)** How would you handle errors in async code?
  - What about unhandled rejections?
- **(S)** What is error propagation?
  - How would you design it?
- **(S)** How would you aggregate multiple failures?
  - What would you use?
- **(S)** A global exception handler silently swallows every error.
  - How would you preserve safe responses, rollback, logging, and alerting?
- **(L)** How would you standardize error handling across a codebase?
- **(A)** How would you design error handling for a distributed system?

---

## 11. Asynchronous JavaScript

- **(J)** What is a Promise?
  - What are its states?
- **(J)** What is `then`?
  - What is `catch`?
  - What is `finally`?
- **(J)** What is `async`?
  - What is `await`?
- **(M)** What is the difference between sequential and concurrent awaits?
  - When would you use each?
- **(M)** What is Promise rejection?
  - How do you handle it?
- **(M)** What is `AbortSignal`?
  - How do you use it for cancellation?
- **(S)** What is `Promise.all`?
  - What is `Promise.allSettled`?
  - What is `Promise.race`?
  - What is `Promise.any`?
- **(S)** What happens to other work when `Promise.all` rejects?
  - Which cancellation or cleanup behavior is required?
- **(S)** What is concurrency limiting?
  - How would you implement it?
- **(S)** What is backpressure?
  - Why does it matter?
- **(S)** What is a timeout?
  - How would you compose it with cancellation?
- **(S)** An `async` loop runs requests sequentially and misses its latency target.
  - When should work run concurrently, and how would you bound it?
- **(S)** Thousands of Promises are created at once and overload a dependency.
  - How would concurrency limiting and backpressure change the design?
- **(S)** A retry repeats a non-idempotent operation after an ambiguous timeout.
  - Where should retry safety be established?
- **(L)** How would you design async architecture for a complex application?
- **(A)** How would you handle async across a distributed system?

---

## 12. Event Loop & Concurrency

- **(M)** What is the call stack?
  - What is the task queue?
- **(M)** What is the microtask queue?
  - How does it differ from the task queue?
- **(S)** Why does a Promise callback run before a timer callback?
  - How do tasks and microtasks explain the order?
- **(S)** What is a long task?
  - How does it affect rendering?
- **(S)** What is microtask starvation?
  - How would you prevent it?
- **(S)** A recursive microtask chain freezes rendering despite no synchronous infinite loop.
  - How would you yield safely?
- **(S)** What is rendering opportunity?
  - How does it relate to the event loop?
- **(S)** What is timer clamping?
  - When does it occur?
- **(S)** A Node service has low CPU but rising event-loop lag.
  - Which synchronous work, callbacks, or garbage collection would you profile?
- **(S)** What is the difference between browser and Node scheduling?
  - What compatibility issues exist?
- **(L)** How would you profile event-loop behavior in production?
- **(A)** How would you design for event-loop health at scale?

---

## 13. Browser Concurrency

- **(M)** What is the main thread?
  - Why does blocking it matter?
- **(M)** What is a Web Worker?
  - When would you use one?
- **(S)** What is structured cloning?
  - What are transferable objects?
- **(S)** How would you avoid main-thread blocking?
  - What techniques would you use?
- **(S)** What are race conditions in single-threaded JavaScript?
  - How do they occur?
- **(S)** A dashboard performs heavy calculation on the main thread and drops user input.
  - Would chunking or a Web Worker fit better?
- **(L)** How would you design for browser concurrency?
- **(A)** How would you choose between workers, chunking, and server-side processing?

---

## 14. Modules

- **(J)** What is a module?
  - How does it differ from a script?
- **(M)** What is a named export?
  - What is a default export?
- **(M)** What is a static import?
  - What is a dynamic import?
- **(M)** What is module scope?
  - How does it work?
- **(S)** What are live bindings?
  - How do they differ from copies?
- **(S)** What is a circular dependency?
  - How can it fail?
- **(S)** A circular import produces an undefined binding only during application startup.
  - How would live bindings and initialization order explain it?
- **(S)** What is ECMAScript modules?
  - What is CommonJS?
  - How do they differ?
- **(S)** A package works in CommonJS but fails for ECMAScript-module consumers.
  - Which exports and module-resolution settings need review?
- **(S)** What is module resolution?
  - How does it work in Node?
- **(L)** How would you choose a module format for a project?
  - What factors matter?
- **(A)** How would you manage module compatibility across a platform?

---

## 15. TypeScript Fundamentals

- **(J)** What is TypeScript?
  - What does it add to JavaScript?
- **(J)** What are primitive types?
  - What are arrays and tuples?
- **(J)** What is a type alias?
  - What is an interface?
- **(M)** What is type inference?
  - When would you annotate explicitly?
- **(M)** What is a union type?
  - What is an intersection type?
- **(M)** What is a literal type?
  - When would you use one?
- **(S)** What is structural typing?
  - How does it differ from nominal typing?
- **(S)** What is type erasure?
  - What does it mean at runtime?
- **(S)** What is the difference between `any` and `unknown`?
  - When would you use each?
- **(S)** What is `never`?
  - When does it appear?
- **(S)** What is `void`?
  - How does it differ from `undefined`?
- **(S)** What is a type assertion?
  - Why can it be unsafe?
- **(S)** What is a non-null assertion?
  - When would you avoid it?
- **(S)** An API response is cast to a TypeScript interface and later causes a runtime failure.
  - Why was the assertion insufficient?
- **(S)** Why is runtime validation still required?
  - What would you use?
- **(L)** What TypeScript configuration would you standardize?
  - Why?

---

## 16. TypeScript Narrowing & Control Flow

- **(M)** What is type narrowing?
  - How does it work?
- **(M)** What is `typeof` narrowing?
  - What is `instanceof` narrowing?
- **(M)** What is property check narrowing?
  - What is equality narrowing?
- **(S)** What is control-flow analysis?
  - How does it work?
- **(S)** What is a discriminated union?
  - How would you use one?
- **(S)** What is a user-defined type guard?
  - How would you write one?
- **(S)** What is an assertion function?
  - When would you use one?
- **(S)** What is exhaustive checking?
  - How would you implement it?
- **(S)** A union of workflow states permits impossible property combinations.
  - How would a discriminated union improve it?
- **(S)** How would you make invalid states unrepresentable?
  - What patterns would you use?
- **(L)** How would you review type narrowing in a codebase?
  - What would you look for?

---

## 17. TypeScript Generics

- **(M)** What is a generic function?
  - What is a generic type?
- **(M)** What is a generic constraint?
  - When would you use one?
- **(S)** What is `keyof`?
  - How would you use it?
- **(S)** What is an indexed access type?
  - When would you use it?
- **(S)** What is a generic default?
  - When would you use one?
- **(S)** When would you infer type arguments?
  - When would you specify them?
- **(S)** A generic utility accepts almost every type but provides weak inference and unreadable errors.
  - When should its abstraction be narrowed?
- **(S)** How would you design useful generic boundaries?
  - What would you avoid?
- **(S)** What is a generic repository pitfall?
  - Why is it often problematic?
- **(L)** How would you evaluate a complex generic abstraction?
  - What factors matter?
- **(A)** How would you govern type-level complexity across a codebase?

---

## 18. Utility & Derived Types

- **(S)** What is `Partial<T>`?
  - When would you use it?
- **(S)** What is `Required<T>`?
- **(S)** What is `Readonly<T>`?
- **(S)** What is `Pick<T, K>`?
- **(S)** What is `Omit<T, K>`?
- **(S)** What is `Record<K, V>`?
- **(S)** What is `Exclude<T, U>`?
- **(S)** What is `Extract<T, U>`?
- **(S)** What is `ReturnType<T>`?
- **(S)** What is `Parameters<T>`?
- **(S)** How would you choose between `Pick` and `Omit`?
  - What factors matter?
- **(S)** What is a mapped type?
  - How would you write one?
- **(S)** What is a conditional type?
  - When would you use one?
- **(S)** What is `infer`?
  - How would you use it?
- **(S)** What is a template-literal type?
  - When would you use one?
- **(L)** How would you design a type utility library?
  - What principles would you follow?

---

## 19. Advanced TypeScript

- **(S)** What is a conditional type?
  - What is a distributive conditional type?
- **(S)** What is a mapped type?
  - What is key remapping?
- **(S)** What is `infer`?
  - How does it work?
- **(S)** What is a recursive type?
  - When would you use one?
- **(S)** What is `satisfies`?
  - How does it differ from a type annotation?
- **(S)** What is a const assertion?
  - How does it affect inference?
- **(S)** What is assignability?
  - What is variance?
- **(S)** What is function-parameter variance?
  - Why does it matter?
- **(S)** What is an excess-property check?
  - When does it occur?
- **(S)** What is type widening?
  - How would you prevent it?
- **(S)** What is nominal branding?
  - When would you use it?
- **(S)** What are TypeScript's soundness limitations?
  - Give examples.
- **(S)** A shared identifier is represented by `string`, so user IDs and order IDs are accidentally swapped.
  - Would branded types help?
- **(S)** A callback type accepts an unsafe parameter relationship.
  - Which variance rule should be examined?
- **(S)** A mapped conditional type slows editor and compiler performance across the repository.
  - How would you simplify the public contract?
- **(S)** A type-level abstraction prevents many errors but is understood by few engineers.
  - How would you evaluate its net value?
- **(L)** How would you balance type safety against type complexity?
- **(A)** How would you govern advanced type usage across a platform?

---

## 20. TypeScript Classes

- **(M)** What are access modifiers?
  - What is `private`, `protected`, `public`?
- **(M)** What is an abstract class?
  - When would you use one?
- **(M)** What is a parameter property?
  - How does it work?
- **(S)** What is `implements`?
  - How does it differ from `extends`?
- **(S)** What is override checking?
  - How would you use it?
- **(S)** What is the difference between runtime-private fields and TypeScript `private`?
  - A class hierarchy relies on TypeScript `private`, but runtime code can still access a field.
  - Which privacy model was misunderstood?
- **(S)** How would you design a class hierarchy?
  - What would you avoid?
- **(L)** How would you choose between classes and functions?
  - What factors matter?

---

## 21. Runtime Boundaries & Validation

- **(S)** What is JSON as untrusted data?
  - Why is it dangerous?
- **(S)** What is schema validation?
  - When would you use it?
- **(S)** What is parsing and transformation?
  - How would you implement it?
- **(S)** What are API-generated types?
  - How would you keep them in sync?
- **(S)** What is the difference between validation and type assertion?
  - When would you use each?
- **(S)** What is a versioned contract?
  - How would you manage it?
- **(S)** What is error reporting?
  - What would you include?
- **(S)** An API response is cast to a TypeScript interface and later causes a runtime failure.
  - Why was the assertion insufficient?
- **(S)** Two generated API clients define structurally identical but independently evolving types.
  - Where should the contract source live?
- **(L)** How would you design runtime validation at boundaries?
- **(A)** How would you govern contracts across a platform?

---

## 22. Memory Management

- **(S)** What is reachability?
  - How does garbage collection work?
- **(S)** What are strong references?
  - What are weak references?
- **(S)** What are detached DOM trees?
  - How do they occur?
- **(S)** What are retained closures?
  - How would you detect them?
- **(S)** What are event-listener leaks?
  - How would you prevent them?
- **(S)** What are timer leaks?
  - What about subscription leaks?
- **(S)** What is a heap snapshot?
  - How would you use it?
- **(S)** What is a retaining path?
  - How would you find it?
- **(S)** Memory grows after repeatedly opening and closing a page.
  - How would detached DOM nodes, listeners, timers, and subscriptions be investigated?
- **(S)** A closure retains a large response object long after the request completes.
  - How would you find the retaining path?
- **(L)** How would you investigate a memory leak?
- **(A)** How would you design for memory health at scale?

---

## 23. Performance

- **(S)** What is parsing cost?
  - What is compilation cost?
  - What is execution cost?
- **(S)** What is object-shape stability?
  - Why does it matter conceptually?
- **(S)** What is allocation pressure?
  - How would you reduce it?
- **(S)** What is DOM batching?
  - Why does it matter?
- **(S)** What triggers layout?
  - What triggers paint?
- **(S)** What is a long task?
  - How would you detect it?
- **(S)** How would you profile CPU?
  - How would you profile memory?
  - How would you profile rendering?
- **(S)** A performance optimization reduces operations but causes more allocation and garbage collection.
  - Which measurement determines the better implementation?
- **(S)** A package import adds hundreds of kilobytes despite using one function.
  - Which exports, side effects, and tree-shaking behavior would you inspect?
- **(S)** A Node endpoint processes large files by buffering them entirely.
  - How would streams and backpressure change memory use?
- **(S)** Production errors are unreadable because source maps are missing or publicly exposed.
  - How would you support diagnostics securely?
- **(L)** How would you set performance budgets?
  - What would you measure?
- **(A)** How would you build a performance culture?

---

## 24. Metaprogramming

- **(S)** What is a Symbol?
  - When would you use one?
- **(S)** What is a well-known symbol?
  - Give examples.
- **(S)** What is a Proxy?
  - When would you use one?
- **(S)** What is Reflect?
  - How does it relate to Proxy?
- **(S)** What is a decorator?
  - When would you use one?
- **(S)** What is metadata?
  - What is the runtime cost?
- **(S)** What are transparent-wrapper limitations?
- **(L)** When would you use metaprogramming?
  - What would you avoid?

---

## 25. Security

- **(S)** What is cross-site scripting?
  - How would you prevent it?
- **(S)** What is prototype pollution?
  - How would you prevent it?
- **(S)** What is unsafe dynamic evaluation?
  - Why is it dangerous?
- **(S)** What is regular-expression denial of service?
  - How would you prevent it?
- **(S)** What is dependency compromise?
  - How would you mitigate it?
- **(S)** What is secret exposure in browser bundles?
  - Why can browser-delivered configuration never be secret?
- **(S)** What is safe object merging?
  - How would you implement it?
- **(S)** What is output encoding and sanitization?
  - How do they differ?
- **(S)** A regular expression becomes exponentially slow on attacker-controlled input.
  - Which safer validation approach would you use?
- **(S)** A transitive package executes malicious installation code.
  - Which registry, lock-file, provenance, and CI controls would limit exposure?
- **(L)** How would you secure a JavaScript application?
- **(A)** How would you govern security across a JavaScript platform?

---

## 26. Build & Bundle

- **(S)** What is transpilation?
  - What is a polyfill?
  - How do they differ?
- **(S)** What is tree shaking?
  - How does it work?
- **(S)** What is side-effect metadata?
  - Why does it matter?
- **(S)** What is code splitting?
  - When would you use it?
- **(S)** What is a dynamic chunk?
  - How does it work?
- **(S)** What is a source map?
  - Why is it important?
- **(S)** What is the difference between development and production builds?
  - What changes?
- **(S)** What is a bundle budget?
  - How would you enforce it?
- **(S)** A package import adds hundreds of kilobytes despite using one function.
  - Which exports, side effects, and tree-shaking behavior would you inspect?
- **(L)** How would you optimize a build?
  - What would you measure?
- **(A)** How would you govern build tooling across a platform?

---

## 27. Package & Dependency Design

- **(S)** What is a public export?
  - Why does it matter?
- **(S)** What is semantic versioning?
  - How would you apply it?
- **(S)** What is a peer dependency?
  - When would you use one?
- **(S)** What are duplicate runtime dependencies?
  - Why are they dangerous?
- **(S)** What is a lock file?
  - Why is it important?
- **(S)** What is package provenance?
  - How would you verify it?
- **(S)** What is supply-chain security?
  - How would you implement it?
- **(S)** What is a deprecation strategy?
  - How would you manage it?
- **(S)** Two packages load incompatible singleton runtime versions.
  - Would peer dependencies or isolation be safer?
- **(S)** A transitive package executes malicious installation code.
  - Which registry, lock-file, provenance, and CI controls would limit exposure?
- **(L)** How would you design a package?
  - What principles would you follow?
- **(A)** How would you govern dependencies across a platform?

---

## 28. Node.js Backend Considerations

- **(S)** What is event-driven I/O?
  - How does it work?
- **(S)** What is event-loop blocking?
  - How would you avoid it?
- **(S)** What is a Worker thread?
  - When would you use one?
- **(S)** What is a stream?
  - What is backpressure?
- **(S)** What is a process signal?
  - How would you handle one?
- **(S)** What is an unhandled rejection?
  - How would you handle it?
- **(S)** What is connection cleanup?
  - What about resource cleanup?
- **(S)** How would you place CPU-bound work?
  - What would you use?
- **(S)** A Node service has low CPU but rising event-loop lag.
  - Which synchronous work, callbacks, or garbage collection would you profile?
- **(S)** A Node endpoint processes large files by buffering them entirely.
  - How would streams and backpressure change memory use?
- **(L)** How would you design a Node.js backend?
- **(A)** How would you scale a Node.js service?

---

## 29. Testing

- **(S)** How would you test a pure function?
- **(S)** How would you test async code?
- **(S)** How would you control time?
  - Why is it important?
- **(S)** How would you test the DOM?
- **(S)** What is boundary mocking?
  - When would you use it?
- **(S)** What is a type-level test?
  - When would you use one?
- **(S)** How would you avoid implementation-bound tests?
- **(S)** A test verifies that a repository method was called but never checks the resulting business outcome.
  - What confidence is missing?
- **(L)** How would you design a testing strategy?
- **(A)** How would you govern testing across a platform?

---

## 30. Code Quality

- **(S)** What is linting?
  - Why does it matter?
- **(S)** What is formatting?
  - How would you enforce it?
- **(S)** What are strict compiler options?
  - Which ones matter most?
- **(S)** What is unused-code detection?
  - How would you implement it?
- **(S)** Why use explicit boundary types?
- **(S)** Why prefer small functions and cohesive modules?
- **(S)** A team disables strict TypeScript because it is noisy.
  - How would you improve signal and adoption?
- **(L)** What code quality standards would you establish?
- **(A)** How would you govern code quality across teams?

---

## 31. Migration & Modernization

- **(S)** How would you migrate JavaScript to strict TypeScript?
- **(S)** How would you migrate CommonJS to ECMAScript modules?
- **(S)** How would you migrate legacy async callbacks to Promises?
- **(S)** How would you extract framework-independent domain code?
- **(S)** How would you handle dependency and runtime upgrades?
- **(S)** What is incremental compiler strictness?
  - How would you implement it?
- **(S)** How would you verify compatibility?
- **(S)** A large JavaScript codebase must adopt strict TypeScript without stopping feature delivery.
  - How would you sequence the migration?
- **(S)** Framework upgrades are blocked by dozens of internal packages.
  - Which compatibility and ownership model should change?
- **(L)** How would you plan a migration?
- **(A)** How would you govern modernization across a platform?

---

## 32. Senior & Architect Decisions

- **(S)** How do you design a stable TypeScript library API?
- **(S)** How do you model invalid states out of a workflow?
- **(S)** How do you design cancellation and error propagation across async layers?
- **(S)** How do you migrate a large JavaScript codebase to TypeScript?
- **(S)** How do you govern dependencies and package boundaries in a monorepo?
- **(S)** How do you balance runtime validation with static typing?
- **(S)** How do you set browser and Node performance budgets?
- **(S)** How do you evaluate a complex generic abstraction?
- **(S)** How do you manage module-format and runtime upgrades across teams?
- **(S)** How do you secure the JavaScript package supply chain?
- **(S)** Teams want to share every type and utility in one package.
  - Which ownership and coupling criteria should limit sharing?
- **(S)** A monorepo improves reuse but every change rebuilds the estate.
  - How would dependency boundaries and affected-project analysis help?
- **(S)** A platform team proposes one complex generic API client for every backend.
  - Would generated clients or smaller domain clients be clearer?
- **(S)** Browser and Node runtimes require different capabilities from one package.
  - How would conditional exports and package boundaries be designed?
- **(L)** How would you design a JavaScript platform?
- **(A)** How would you govern language and runtime standards across an enterprise?

---

## 33. Scenario-Based Questions — Runtime & Language Behavior

**S1. Loop Variable Capture**
A loop schedules callbacks that all print the same unexpected value.
- Which scope and closure behavior caused it?
- How would you fix it?

**S2. Lost `this`**
A method works when called through its object but fails when passed as a callback.
- How was `this` lost?
- How would you fix it?

**S3. Unexpected `==` Coercion**
A check using `==` accepts values the developer did not expect.
- How would you make coercion explicit?
- What would you change?

**S4. Shallow Copy Mutation**
An object spread appears to clone state, but a nested change mutates the original.
- Which copy assumption failed?
- How would you fix it?

**S5. Reference Identity Key**
A map lookup fails after an apparently identical object is reconstructed.
- How does reference identity affect the key?
- How would you fix it?

**S6. NaN Contamination**
A calculation occasionally produces `NaN` and contaminates later results.
- Where would you validate numeric input?
- How would you fix it?

**S7. Unicode Truncation**
A Unicode-aware length limit rejects or truncates visible characters incorrectly.
- Which string representation issue matters?
- How would you fix it?

**S8. TypeScript Private Not Runtime Private**
A class hierarchy relies on TypeScript `private`, but runtime code can still access a field.
- Which privacy model was misunderstood?
- How would you fix it?

---

## 34. Scenario-Based Questions — Async & Event Loop

**S9. Sequential Async Loop**
An `async` loop runs requests sequentially and misses its latency target.
- When should work run concurrently, and how would you bound it?
- What would you change?

**S10. Unbounded Promise Concurrency**
Thousands of Promises are created at once and overload a dependency.
- How would concurrency limiting and backpressure change the design?
- What would you implement?

**S11. Microtask Before Timer**
A resolved Promise callback runs before a zero-delay timer.
- How do tasks and microtasks explain the order?
- What would you change?

**S12. Microtask Starvation**
A recursive microtask chain freezes rendering despite no synchronous infinite loop.
- How would you yield safely?
- What would you change?

**S13. Cancelled Request Overwrites State**
A user cancels navigation, but old requests continue and overwrite current state.
- How should cancellation and result ownership work?
- What would you change?

**S14. `Promise.all` Rejects Early**
`Promise.all` rejects early while other operations keep running.
- Which cancellation or cleanup behavior is required?
- What would you change?

**S15. Retry Non-Idempotent Operation**
A retry repeats a non-idempotent operation after an ambiguous timeout.
- Where should retry safety be established?
- What would you change?

**S16. Event-Loop Lag with Low CPU**
A Node service has low CPU but rising event-loop lag.
- Which synchronous work, callbacks, or garbage collection would you profile?
- What would you change?

---

## 35. Scenario-Based Questions — TypeScript Design

**S17. Runtime Failure After Assertion**
An API response is cast to a TypeScript interface and later causes a runtime failure.
- Why was the assertion insufficient?
- What would you change?

**S18. Impossible State Combinations**
A union of workflow states permits impossible property combinations.
- How would a discriminated union improve it?
- What would you change?

**S19. Weak Generic Inference**
A generic utility accepts almost every type but provides weak inference and unreadable errors.
- When should its abstraction be narrowed?
- What would you change?

**S20. Branded Identifier Need**
A shared identifier is represented by `string`, so user IDs and order IDs are accidentally swapped.
- Would branded types help?
- What would you change?

**S21. Unsafe Callback Variance**
A callback type accepts an unsafe parameter relationship.
- Which variance rule should be examined?
- What would you change?

**S22. Compiler Performance Degradation**
A mapped conditional type slows editor and compiler performance across the repository.
- How would you simplify the public contract?
- What would you change?

**S23. Source-Compatible Runtime Break**
A library change is source-compatible but breaks emitted runtime behavior.
- Why are type compatibility and runtime compatibility separate?
- What would you change?

**S24. Duplicated Generated Types**
Two generated API clients define structurally identical but independently evolving types.
- Where should the contract source live?
- What would you change?

---

## 36. Scenario-Based Questions — Memory & Performance

**S25. Memory Growth After Page Close**
Memory grows after repeatedly opening and closing a page.
- How would detached DOM nodes, listeners, timers, and subscriptions be investigated?
- What would you change?

**S26. Retained Large Response**
A closure retains a large response object long after the request completes.
- How would you find the retaining path?
- What would you change?

**S27. Main-Thread Heavy Calculation**
A dashboard performs heavy calculation on the main thread and drops user input.
- Would chunking or a Web Worker fit better?
- What would you change?

**S28. Large Bundle from One Import**
A package import adds hundreds of kilobytes despite using one function.
- Which exports, side effects, and tree-shaking behavior would you inspect?
- What would you change?

**S29. Allocation Trade-Off**
A performance optimization reduces operations but causes more allocation and garbage collection.
- Which measurement determines the better implementation?
- What would you change?

**S30. Buffered Large File in Node**
A Node endpoint processes large files by buffering them entirely.
- How would streams and backpressure change memory use?
- What would you change?

**S31. Missing or Public Source Maps**
Production errors are unreadable because source maps are missing or publicly exposed.
- How would you support diagnostics securely?
- What would you change?

---

## 37. Scenario-Based Questions — Modules, Packages & Security

**S32. Circular Import Undefined Binding**
A circular import produces an undefined binding only during application startup.
- How would live bindings and initialization order explain it?
- What would you change?

**S33. CommonJS vs ESM Compatibility**
A package works in CommonJS but fails for ECMAScript-module consumers.
- Which exports and module-resolution settings need review?
- What would you change?

**S34. Incompatible Singleton Versions**
Two packages load incompatible singleton runtime versions.
- Would peer dependencies or isolation be safer?
- What would you change?

**S35. Malicious Install Script**
A transitive package executes malicious installation code.
- Which registry, lock-file, provenance, and CI controls would limit exposure?
- What would you change?

**S36. Prototype Pollution**
User input is merged into a configuration object and modifies inherited properties.
- How would you prevent prototype pollution?
- What would you change?

**S37. Secret in Browser Bundle**
A browser bundle contains an API secret from an environment variable.
- Why can browser-delivered configuration never be secret?
- What would you change?

**S38. ReDoS**
A regular expression becomes exponentially slow on attacker-controlled input.
- Which safer validation approach would you use?
- What would you change?

---

## 38. Scenario-Based Questions — Senior & Architect

**S39. JavaScript to Strict TypeScript Migration**
A large JavaScript codebase must adopt strict TypeScript without stopping feature delivery.
- How would you sequence the migration?
- What would you do first?

**S40. Sharing Every Type and Utility**
Teams want to share every type and utility in one package.
- Which ownership and coupling criteria should limit sharing?
- What would you do?

**S41. Monorepo Rebuild Problem**
A monorepo improves reuse but every change rebuilds the estate.
- How would dependency boundaries and affected-project analysis help?
- What would you change?

**S42. Complex Generic API Client**
A platform team proposes one complex generic API client for every backend.
- Would generated clients or smaller domain clients be clearer?
- What would you recommend?

**S43. Browser and Node Package Requirements**
Browser and Node runtimes require different capabilities from one package.
- How would conditional exports and package boundaries be designed?
- What would you change?

**S44. Framework Upgrade Blocker**
Framework upgrades are blocked by dozens of internal packages.
- Which compatibility and ownership model should change?
- What would you do?

**S45. Complex Type Abstraction**
A type-level abstraction prevents many errors but is understood by few engineers.
- How would you evaluate its net value?
- What would you recommend?

---

## 39. Code Reading & Debugging

Read each snippet. What is wrong, and how would you fix it?

**(S)** Loop variable capture
```javascript
for (var i = 0; i < 3; i++) {
    setTimeout(() => console.log(i), 0);
}
```

**(S)** Lost `this`
```javascript
const obj = {
    name: "test",
    greet() { return this.name; }
};
const fn = obj.greet;
console.log(fn());
```

**(S)** Loose equality
```javascript
if (value == null) { /* ... */ }
```

**(S)** Shallow copy mutation
```javascript
const original = { nested: { count: 0 } };
const copy = { ...original };
copy.nested.count = 1;
```

**(S)** Object reference key
```javascript
const map = new Map();
map.set({ id: 1 }, "value");
console.log(map.get({ id: 1 }));
```

**(S)** NaN propagation
```javascript
const total = price + quantity;
if (total === NaN) { /* ... */ }
```

**(S)** Unicode length
```javascript
const len = "👍".length; // 2
```

**(S)** Sequential await
```javascript
const a = await fetchA();
const b = await fetchB();
const c = await fetchC();
```

**(S)** Unbounded Promise concurrency
```javascript
const results = await Promise.all(
    urls.map(url => fetch(url))
);
```

**(S)** Microtask starvation
```javascript
function loop() {
    Promise.resolve().then(loop);
}
loop();
```

**(S)** Missing cancellation
```javascript
useEffect(() => {
    fetchData().then(setData);
}, []);
```

**(S)** Unsafe type assertion
```typescript
const user = response.json() as User;
```

**(S)** Non-null assertion
```typescript
const value = maybeUndefined!.property;
```

**(S)** Generic too broad
```typescript
function process<T>(input: T): T {
    return input;
}
```

**(S)** Any escape hatch
```typescript
function parse(data: any): any {
    return JSON.parse(data);
}
```

**(S)** Prototype pollution
```javascript
function merge(target, source) {
    for (const key in source) {
        target[key] = source[key];
    }
    return target;
}
```

**(S)** ReDoS
```javascript
const regex = /^(a+)+$/;
regex.test(userInput);
```

**(S)** Secret in bundle
```javascript
const API_KEY = process.env.REACT_APP_API_KEY;
```

**(S)** Circular import
```javascript
// a.js
import { b } from "./b.js";
export const a = b + 1;

// b.js
import { a } from "./a.js";
export const b = a + 1;
```

**(S)** Memory leak from listener
```javascript
window.addEventListener("resize", handleResize);
// component unmounts without removing listener
```

**(S)** Closure retention
```javascript
function createHandler() {
    const largeData = new Array(1000000).fill(0);
    return () => largeData.length;
}
```

---

## 40. Real-World Scenario Scripts

**S46. The Memory Leak**
A web application's memory grows steadily until the tab crashes.
- How would you diagnose?
- What tools would you use?
- What would you fix?

**S47. The Slow Dashboard**
A dashboard takes seconds to become interactive.
- How would you profile?
- What would you optimize?
- What would you change?

**S48. The Bundle Size Bloat**
A production bundle grows to several megabytes.
- How would you analyze?
- What would you change?
- How would you prevent regression?

**S49. The Async Race Condition**
A search feature shows results from outdated requests.
- How would you investigate?
- What would you fix?
- How would you test?

**S50. The TypeScript Migration**
A large JavaScript codebase must adopt TypeScript.
- How would you plan?
- What would you migrate first?
- How would you measure progress?

**S51. The Dependency Vulnerability**
A critical vulnerability is found in a transitive dependency.
- How would you assess?
- What would you do?
- How would you prevent?

**S52. The Event-Loop Blocking**
A Node service occasionally stops responding.
- How would you diagnose?
- What would you change?
- How would you prevent?

**S53. The Module Format Conflict**
A package works in one environment but fails in another.
- How would you investigate?
- What would you change?
- How would you test?

**S54. The Prototype Pollution Attack**
User input modifies object prototypes.
- How would you detect?
- What would you fix?
- How would you prevent?

**S55. The Circular Dependency**
A circular import causes runtime failures only in production.
- How would you diagnose?
- What would you change?
- How would you prevent?

**S56. The Unhandled Rejection**
An unhandled Promise rejection crashes the process.
- How would you detect?
- What would you fix?
- How would you prevent?

**S57. The Type Complexity Problem**
Type checking becomes slow and errors are unreadable.
- How would you simplify?
- What would you measure?
- How would you prevent recurrence?

**S58. The Monorepo Coupling**
Every change triggers a full rebuild.
- How would you analyze dependencies?
- What would you change?
- How would you govern boundaries?

**S59. The Security Audit**
A security audit finds multiple issues.
- How would you prioritize?
- What would you fix first?
- How would you verify?

**S60. The Runtime Upgrade**
A new JavaScript runtime is required.
- How would you assess compatibility?
- What would you change?
- How would you test?

---