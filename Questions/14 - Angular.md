# Angular (v22) — Interview Question Bank

**Purpose:** A technically reviewed, interview-ready question bank covering Angular fundamentals, templates, signals, RxJS, dependency injection, routing, forms, rendering, testing, security, performance, and enterprise architecture. Questions progress from foundational knowledge to senior, lead, and architect-level judgment. The focus is Angular-specific; JavaScript/TypeScript, browser-platform, and ASP.NET Core fundamentals belong in their respective banks.

**How to use:** Difficulty markers describe expected reasoning depth: [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Scenario questions assess diagnosis, trade-offs, and verification; code questions assess behavior and corrective reasoning. Treat Angular v22-specific behavior as versioned: verify the installed minor version and official documentation before relying on an API's stability or defaults.

## Table of Contents

1. [Platform Fundamentals & Structure](#1-platform-fundamentals--structure)
2. [Standalone Components & Templates](#2-standalone-components--templates)
3. [Built-in Control Flow, Directives & Pipes](#3-built-in-control-flow-directives--pipes)
4. [Component Communication & Lifecycle](#4-component-communication--lifecycle)
5. [Dependency Injection](#5-dependency-injection)
6. [Signals](#6-signals)
7. [Signals & RxJS Interoperability](#7-signals--rxjs-interoperability)
8. [RxJS in Angular](#8-rxjs-in-angular)
9. [Subscription Lifecycle](#9-subscription-lifecycle)
10. [Forms](#10-forms)
11. [Router](#11-router)
12. [HTTP & Data Access](#12-http--data-access)
13. [Change Detection](#13-change-detection)
14. [Styling & UI Composition](#14-styling--ui-composition)
15. [Testing](#15-testing)
16. [Application Organization & State](#16-application-organization--state)
17. [Rendering & Compilation](#17-rendering--compilation)
18. [Performance Optimization](#18-performance-optimization)
19. [Server & Hybrid Rendering](#19-server--hybrid-rendering)
20. [Security](#20-security)
21. [Build & Configuration](#21-build--configuration)
22. [Error Handling & Troubleshooting](#22-error-handling--troubleshooting)
23. [Library & Design System Development](#23-library--design-system-development)
24. [Upgrade & Migration Strategy](#24-upgrade--migration-strategy)
25. [Production Reliability & Observability](#25-production-reliability--observability)
26. [Reactive & Frontend Architecture](#26-reactive--frontend-architecture)
27. [Enterprise Angular Architecture](#27-enterprise-angular-architecture)
28. [ASP.NET Core Integration](#28-aspnet-core-integration)
29. [Deployment, Governance & Feature Evaluation](#29-deployment-governance--feature-evaluation)
30. [Code Reading & Debugging](#30-code-reading--debugging)
31. [Scenario-Based Interviews](#31-scenario-based-interviews)

---

## 1. Platform Fundamentals & Structure

### Q1.1 [J] — Angular's role

**How would you explain Angular's role in a web application, and how does its integrated framework approach differ from adopting a UI library such as React?**

- Identify the capabilities Angular supplies directly, such as templates, dependency injection, routing integration, forms, and build tooling.
- Distinguish framework conventions from ecosystem choices; avoid treating one approach as universally better.

### Q1.2 [J] — Core building blocks

**What roles do components, directives, pipes, and services play, and how do they work together in a typical feature?**

- Explain the distinction between UI composition, DOM behavior, display transformation, and reusable non-UI logic.

### Q1.3 [J–M] — TypeScript and Angular

**What does TypeScript provide to an Angular codebase, and what are its limits at runtime?**

- Discuss static checking, template type checking, interfaces/types, and the fact that TypeScript types do not validate untrusted runtime data by themselves.

### Q1.4 [M] — Observable and Promise

**How do an RxJS Observable and a Promise differ, and what makes Observables useful for Angular event streams and HTTP workflows?**

- Compare laziness, multiple emissions, cancellation through unsubscription, error/completion behavior, and operator composition.
- Avoid claiming that every Observable is asynchronous or that unsubscribing always cancels the underlying operation.

### Q1.5 [M] — Angular and the DOM

**How does Angular turn component and template declarations into an interactive DOM, and when should application code avoid direct DOM manipulation?**

- Discuss template bindings, rendering, `ElementRef`/render APIs, third-party widgets, accessibility, and SSR/hydration constraints.

### Q1.6 [M] — Same-origin policy and CORS

**How do the same-origin policy and CORS affect an Angular application calling an API on another origin?**

- Distinguish browser-enforced cross-origin access from server-side authentication/authorization.
- Explain preflight requests, credentials, allowed origins, and why CORS is not an authorization mechanism.

### Q1.7 [S] (Scenario) — Explaining Angular's conventions

**Scenario:** A developer experienced with a less opinionated UI library questions Angular's conventions and built-in patterns.

**Question:** How would you explain the benefits and costs of Angular's integrated approach without assuming that more framework features automatically produce better architecture?

- Which conventions improve consistency, and which may constrain local choice?
- How would you distinguish framework conventions from team-specific architecture rules?

### Q1.8 [L] (Scenario) — Selecting a frontend framework

**Scenario:** A team is choosing a framework for a multi-year product with several teams, accessibility requirements, and a long maintenance horizon.

**Question:** How would you evaluate Angular against credible alternatives and make a defensible recommendation?

- Consider team skills, product complexity, ecosystem maturity, hiring, accessibility, testing, performance, integration, support horizon, and total cost of ownership.
- Define the assumptions and evidence that would cause you to revisit the decision.

### Q1.9 [J–M] — Bootstrap and application configuration

**What do `bootstrapApplication`, application configuration, and providers do in a standalone Angular application, and how does this compare with NgModule-era bootstrapping?**

- Explain the role of `ApplicationConfig`, `provideRouter`, `provideHttpClient`, and the platform/runtime setup.
- Compare with `platformBrowserDynamic` without implying that NgModules have become unusable.

### Q1.10 [J–M] — CLI and workspace

**What are the Angular CLI, workspace, and project, and how do you use them to build, test, generate, and maintain applications or libraries?**

- Discuss `angular.json`, project targets, configuration, schematics, and the difference between a workspace and a monorepo.

### Q1.11 [M] — Build modes

**What differs between development and production builds, and how would you verify what actually changes in a given Angular workspace?**

- Consider optimization, minification, source maps, budgets, replacement configuration, diagnostics, and environment-specific settings.
- Separate CLI defaults from assumptions that may be overridden in the workspace.

### Q1.12 [S] (Scenario) — Structuring a new application

**Scenario:** A new Angular application is expected to grow from a small team to several feature teams.

**Question:** Propose a starting structure and dependency boundaries that are useful now but can evolve without premature abstraction.

- Which features, domain logic, data-access concerns, and reusable UI capabilities deserve separate boundaries?
- What would you defer until actual reuse or coordination pressure justifies it?

### Q1.13 [L–A] (Scenario) — Multi-team workspace governance

**Scenario:** Several teams share a workspace and are beginning to duplicate code, introduce circular dependencies, and break one another's builds.

**Question:** How would you govern workspace structure, library ownership, dependency direction, and release practices while preserving team autonomy?

- Consider lint rules, architecture tests, ownership, API visibility, CI affected-project checks, documentation, and exception processes.
- How would you measure whether the boundaries reduce change friction rather than merely add process?

---

## 2. Standalone Components & Templates

### Q2.1 [J–M] — Standalone components and imports

**What makes a component standalone, what belongs in its `imports` metadata, and how does this differ from declaring components in an NgModule?**

- Explain that standalone components can import the standalone components, directives, pipes, or NgModules their templates depend on.
- Discuss explicit dependencies and migration compatibility without portraying NgModules as inherently broken.

### Q2.2 [M] — Composition and selectors

**How do component selectors and template composition define relationships between components?**

- Explain parent-to-child binding, event outputs, projected content, and why components should expose a deliberate public API.

### Q2.3 [J] — Interpolation and bindings

**Explain interpolation, property binding, event binding, and two-way binding, using a small example of each.**

- Distinguish a DOM property from an HTML attribute; include `[attr.aria-label]` as an example of attribute binding.
- Explain that `[(ngModel)]` depends on the relevant forms directive being available and is not a universal two-way-binding primitive.

### Q2.4 [M] — Classes, styles, and references

**How do class and style bindings work, and when are template reference variables useful?**

- Discuss `[class.active]`, `[ngClass]`, `[style.width.px]`, local template references, and keeping business logic out of unnecessarily complex template expressions.

### Q2.5 [M–S] — Template null handling

**How do optional chaining and null-safe template expressions behave, and what risks remain if a value is unexpectedly absent?**

- Discuss `user?.name`, fallback rendering, strict template checking, and the difference between avoiding an exception and handling a missing-data state correctly.

### Q2.6 [S] (Scenario) — Migrating a component to standalone

**Scenario:** A feature is moving from NgModule-based composition to standalone components, and its template uses several directives, pipes, and child components.

**Question:** How would you migrate it incrementally and prove that behavior, provider scope, lazy loading, and tests remain correct?

- Which imports, declarations, providers, and route configuration need review?
- How would you detect missing template dependencies and accidental injector-scope changes?

### Q2.7 [S] — Custom component inputs and outputs

**How should a reusable component define typed inputs and outputs, including required inputs, input transforms, and the modern signal-based APIs?**

- Compare `input()`/`input.required()`, `@Input`, `output()`/`@Output`, and `model()` for their respective purposes.
- Explain that an output is an event channel, not itself a signal; `model()` supports a two-way component binding contract.

### Q2.8 [L–A] (Scenario) — Template standards and legacy migration

**Scenario:** A large codebase has inconsistent template conventions and a mix of standalone and NgModule-based features.

**Question:** Which template and composition rules would you standardize, and how would you roll them out without creating a risky all-at-once migration?

- Consider strict template checking, explicit imports, accessible bindings, control-flow syntax, component API conventions, linting, automated migrations, and staged enforcement.
- Identify which rules should be mandatory and which are context-dependent.

---

## 3. Built-in Control Flow, Directives & Pipes

### Q3.1 [J] — Built-in control flow

**How do `@if`, `@for`, `@switch`, and `@let` work, and when would each make a template clearer?**

- Explain branch selection, iteration, aliases/local variables, and `@empty` for empty collections.
- Compare built-in control flow with legacy `*ngIf` and `*ngFor` without assuming identical syntax or identical migration implications.

### Q3.2 [M–S] — Stable list identity

**Why does `@for` require a `track` expression, and how would you choose a tracking key for mutable, immutable, reordered, or refreshed data?**

- Explain DOM/component-instance reuse and the risk of tracking by index when items can be inserted, removed, or reordered.
- Explain when tracking object identity is reasonable and why a stable domain key is usually more robust across object replacement.

### Q3.3 [S] (Scenario) — Incorrect row state after sorting

**Scenario:** After sorting a table or inserting a row, focus, expanded state, or child-component state appears on the wrong row.

**Question:** How would you determine whether the `@for` tracking strategy is responsible and correct it safely?

- Reproduce with stable IDs, reordered items, and refreshed object instances.
- Verify DOM reuse, component state, keyboard focus, and performance after changing the tracking strategy.

### Q3.4 [J–M] — Directives

**What distinguishes a component, an attribute directive, and a structural directive, and when should behavior be implemented as a directive rather than a component?**

- Use representative built-in directives and explain how a custom directive attaches behavior to an existing host element.

### Q3.5 [S] — Directive composition and host interaction

**How do directive composition, host bindings, and host listeners help reuse behavior, and what design problems can they create?**

- Consider collisions, implicit behavior, accessibility, event cleanup, and whether composition is clearer than inheritance or a service.

### Q3.6 [J–M] — Pipes

**What is a pipe, how do you create a custom pipe, and how do pure and impure pipes differ in execution behavior?**

- Explain common built-in pipes and how argument or reference changes affect a pure pipe.
- Discuss why mutation of an existing object or array may not cause a pure pipe to recompute.

### Q3.7 [S] — Template computation and pipe testing

**How would you decide whether a display transformation belongs in a pipe, a computed signal, or component code, and how would you test it?**

- Consider determinism, reuse, expensive work, locale/configuration dependencies, side effects, and clear input/output contracts.
- Explain the risk of impure pipes in frequently checked templates.

### Q3.8 [L–A] (Scenario) — Template conventions at scale

**Scenario:** A large application has expensive template expressions, inconsistent control flow, and custom directives and pipes with unclear ownership.

**Question:** How would you define and enforce standards that improve consistency and performance without banning useful local patterns?

- Consider automated linting, review guidance, targeted profiling, migration tooling, and exceptions for justified cases.

---

## 4. Component Communication & Lifecycle

### Q4.1 [M] — Inputs, outputs, and models

**How do parent-to-child inputs, child-to-parent outputs, and model inputs differ, and how would you choose among them?**

- Compare `input()`/`@Input`, `output()`/`@Output`, and `model()`; discuss required inputs, transforms, immutable data flow, and two-way binding contracts.
- Explain why outputs should represent meaningful events rather than expose a child's internal implementation.

### Q4.2 [S] — Choosing a communication boundary

**When should related components communicate through inputs and outputs, a shared service, signals, RxJS, or a state store?**

- Use ownership, lifetime, coupling, number of consumers, event semantics, testability, and replay/debugging needs as decision factors.
- Avoid choosing a global store solely because multiple components share a value.

### Q4.3 [J–M] — Lifecycle hooks

**When do `ngOnInit`, `ngOnChanges`, and `ngOnDestroy` run, and what work belongs—or does not belong—in each?**

- Explain initial input handling, input-change handling, initialization, and teardown.
- Distinguish view lifecycle hooks from content lifecycle hooks and name the use case for `ngAfterViewInit` or `ngAfterContentInit`.

### Q4.4 [S] — Lifecycle timing and modern alternatives

**How do signal inputs and reactive derivation change the need for `ngOnChanges`, and when are render callbacks more appropriate than lifecycle hooks?**

- Discuss `computed`, effects, view queries, DOM measurement, and avoiding state mutation during an unstable render phase.
- Do not treat effects as a default replacement for every lifecycle hook.

### Q4.5 [S] (Scenario) — Inputs change but UI logic becomes stale

**Scenario:** A component derives internal state from an input and becomes inconsistent when the parent changes that input more than once.

**Question:** How would you identify the ownership problem and choose between a computed value, `linkedSignal`, an input-change handler, or explicit local state?

- Explain when derived state should not be copied and how intentional user edits should survive or reset when the input changes.

### Q4.6 [L–A] (Scenario) — Communication standards

**Scenario:** Teams use a mixture of event emitters, shared mutable services, signals, and stores, making data flow difficult to trace.

**Question:** Establish a practical communication model for the platform and define how teams can adopt it incrementally.

- Set defaults for component boundaries and state ownership, but allow justified exceptions.
- Explain how code reviews, examples, architecture tests, and production defects would inform revisions.

---

## 5. Dependency Injection

### Q5.1 [J–M] — DI fundamentals and `inject`

**What problem does dependency injection solve in Angular, and how do constructor injection and `inject()` obtain dependencies?**

- Explain providers, tokens, test substitution, and injection-context constraints for `inject()`.

### Q5.2 [M] — Providers and lifetimes

**How do `providedIn: 'root'`, component-level providers, environment providers, and element providers differ in resolution scope and instance lifetime?**

- Explain that singleton behavior depends on where and how a provider is registered; it is not an unconditional property of every service class.

### Q5.3 [S] — Provider recipes and injection tokens

**When would you use class, value, factory, existing, multi, or `InjectionToken` providers?**

- Discuss interfaces/configuration values, provider composition, typed tokens, and test overrides.
- Explain how environment and element injector hierarchies affect resolution.

### Q5.4 [S] (Scenario) — `NullInjectorError`

**Scenario:** A service resolves in one route or test but produces `NullInjectorError` in another environment.

**Question:** How would you trace the missing provider, injector hierarchy, lazy-loaded boundary, and configuration differences?

- Inspect the exact token, provider registration, component/environment scope, and test setup rather than adding providers indiscriminately.
- Explain how targeted tests and provider conventions could prevent recurrence.

### Q5.5 [S] (Scenario) — Circular dependency

**Scenario:** `ServiceA` depends on `ServiceB`, which depends on `ServiceA`; Angular fails while resolving the graph.

**Question:** How would you determine whether the cycle reflects a responsibility problem, and how would you refactor it?

- Consider extracting a shared abstraction, moving orchestration to a higher-level service, event-based collaboration, and why delayed resolution is not automatically a sound design fix.

### Q5.6 [L–A] (Scenario) — DI governance

**Scenario:** Multiple teams register global providers, feature overrides, and configuration tokens inconsistently.

**Question:** Which provider conventions should be platform-wide, which should remain feature-local, and how would you keep injector behavior understandable?

- Consider ownership, provider scope, documented tokens, startup configuration, architecture tests, and migration support for exceptions.

---

## 6. Signals

### Q6.1 [J–M] — Signal fundamentals

**What is a signal, how do you read and update a writable signal, and how does a computed signal differ?**

- Explain read tracking, `set`/`update`, read-only signal exposure, lazy computation, memoization, and dependency invalidation.

### Q6.2 [S] — Dynamic dependencies and equality

**How does Angular track signal dependencies, and what happens when a conditional computation reads different signals over time?**

- Discuss dynamic dependency graphs, equality checks, mutation of objects held by a signal, and why mutating a nested object without notifying the signal is risky.

### Q6.3 [S] — Effects and cleanup

**When is an `effect()` appropriate, how is it scheduled, and how should it clean up work from a previous run?**

- Prefer `computed()` for derived state and `linkedSignal()` where a value is derived but intentionally writable.
- Discuss effects for synchronizing with imperative APIs, injection context, destruction, and cleanup of timers/listeners/requests.

### Q6.4 [S] — `untracked` and `linkedSignal`

**What problems do `untracked()` and `linkedSignal()` solve, and what risks arise if they are used to hide an unclear dependency model?**

- Distinguish reading a value without tracking it from modeling a value that should reset or re-derive when its source changes.

### Q6.5 [S] (Scenario) — Effect loop or excessive recomputation

**Scenario:** A signal-based component repeatedly runs an effect or performs expensive calculations after ordinary state updates.

**Question:** How would you determine whether the issue is a feedback loop, an overly broad dependency, expensive derived state, or unnecessary effects?

- Inspect each signal read/write, dependency changes, profiler evidence, and whether the operation should be a computed value.
- Verify behavior under rapid updates and component destruction.

### Q6.6 [L–A] (Scenario) — Signal design at scale

**Scenario:** Teams are introducing signals for local state, feature state, and cross-feature workflows, but conventions differ.

**Question:** Define signal ownership and effect rules across component, feature, and application boundaries.

- Establish rules for writable-state exposure, derived state, imperative effects, naming, tests, and migration from RxJS.
- Explain how to avoid building a bespoke global state system from ad hoc signal services.

---

## 7. Signals & RxJS Interoperability

### Q7.1 [S] — `toSignal` and `toObservable`

**How do `toSignal()` and `toObservable()` bridge Observables and signals, and what lifecycle and timing details matter?**

- Discuss initial values, `requireSync`, error/completion semantics, injector context, automatic cleanup, and the possibility that multiple synchronous signal writes are observed as a stabilized value rather than every intermediate write.
- Avoid repeatedly converting the same source without a reason.

### Q7.2 [S] — Picking the reactive abstraction

**Which kinds of state and work are better represented by signals, and which benefit from RxJS streams?**

- Compare synchronous derived UI state with event streams, cancellation, temporal operators, concurrency control, and multi-emission sources.
- Explain that these abstractions can coexist at deliberate boundaries; neither needs to replace the other everywhere.

### Q7.3 [L–A] (Scenario) — Standardizing reactivity

**Scenario:** A large codebase has duplicate state representations in signals, `BehaviorSubject`s, and a global store, with conversions scattered through components.

**Question:** How would you define conversion boundaries and migrate incrementally without introducing duplicated sources of truth?

- Identify authoritative state owners, bridge APIs at boundaries, testable migration slices, and a way to measure complexity and defects.

---

## 8. RxJS in Angular

### Q8.1 [M] — Transformation and side-effect operators

**How do `map`, `filter`, and `tap` differ, and what should be kept out of `tap()`?**

- Discuss value transformation, filtering, diagnostics/imperative effects, and why hidden state changes inside a pipeline can make behavior harder to reason about.

### Q8.2 [M–S] — Flattening operators

**Compare `switchMap`, `mergeMap`, `concatMap`, and `exhaustMap`; how would you choose based on the semantics of the work?**

- Cover latest-wins search, concurrent independent tasks, ordered writes, and ignoring repeated triggers while a task is active.
- Discuss cancellation and why client unsubscription does not guarantee a server-side operation has been undone.

### Q8.3 [S] — Combining streams

**How do `combineLatest`, `forkJoin`, and `withLatestFrom` differ, and what emission/completion behavior can surprise a developer?**

- Consider sources that do not emit, sources that never complete, and whether the requirement is latest-state combination or completion aggregation.

### Q8.4 [S] — Errors, retry, and finalization

**How do `catchError`, `retry`, and `finalize` affect an Observable pipeline, and where should error handling live?**

- Distinguish recovering with a replacement stream from rethrowing, and explain where retries can duplicate non-idempotent operations.
- Discuss cancellation, retry limits, backoff, and loading-state cleanup.

### Q8.5 [S] — Subjects, sharing, and cache semantics

**When would you use `Subject` or `BehaviorSubject`, and what are the trade-offs of `shareReplay`?**

- Explain hot/cold source behavior, replay size, reference counting, reset/invalidation, completed HTTP observables, retained references, and stale data.
- Do not assume `shareReplay(1)` is always a leak or always a correct cache; the source lifetime and ownership determine the risk.

### Q8.6 [S] — Nested subscriptions and higher-order streams

**Why do nested subscriptions often create race conditions or unmanaged lifetimes, and how would you flatten dependent work?**

- Discuss `switchMap` for latest-wins dependencies and alternatives when writes must complete or run concurrently.

### Q8.7 [S] (Scenario) — Stale search results

**Scenario:** A user types quickly; an older request completes after a newer search and overwrites the current results.

**Question:** Redesign the query pipeline to prevent stale responses and handle cancellation, errors, loading state, and empty input.

- Explain why `switchMap` is often appropriate for latest-query semantics, and identify cases where another operator would be correct.
- Test delayed and out-of-order responses.

### Q8.8 [S] (Scenario) — Stale Observable cache

**Scenario:** A shared HTTP stream returns stale data after updates and seems to retain objects longer than expected.

**Question:** Trace the actual source/subscriber lifetime and design an explicit cache invalidation and refresh strategy.

- Distinguish subscription sharing from a full cache policy.
- Measure retained memory, request counts, and correctness after invalidation.

### Q8.9 [L–A] (Scenario) — RxJS conventions at scale

**Scenario:** Stream pipelines have become difficult to trace and use inconsistent operator patterns across teams.

**Question:** What conventions would you establish for stream ownership, naming, flattening, error recovery, sharing, and testing?

- Define principled guardrails and exceptions rather than banning operators without regard to semantics.

---

## 9. Subscription Lifecycle

### Q9.1 [S] — Subscription ownership

**How do `AsyncPipe`, `takeUntilDestroyed()`, and `DestroyRef` help manage observable and callback lifetimes?**

- Explain when a template-owned subscription is preferable to a manual subscription and when imperative code genuinely needs one.
- Note that `takeUntilDestroyed()` must be used with a valid injection context or an explicitly supplied `DestroyRef` where required.

### Q9.2 [S] — Preventing leaks

**Which recurring Angular patterns retain subscriptions, timers, listeners, effects, or component instances, and how do you choose the correct cleanup mechanism?**

- Distinguish finite HTTP streams from long-lived event streams; not every subscription requires the same cleanup strategy.

### Q9.3 [S] (Scenario) — Performance degrades after navigation

**Scenario:** An SPA becomes slower after repeatedly navigating to and from the same route.

**Question:** How would you isolate retained components, subscriptions, event listeners, timers, caches, and detached DOM nodes?

- Use heap snapshots, allocation timelines, Angular DevTools, and repeatable navigation scripts.
- Confirm that retained objects are unintended and verify that cleanup reduces memory growth without breaking behavior.

### Q9.4 [L–A] (Scenario) — Leak audit

**Scenario:** A large application has no consistent subscription-lifetime policy.

**Question:** How would you audit risk and introduce safer defaults without blindly rewriting every subscription?

- Prioritize long-lived streams and high-frequency routes; use static checks and tests where practical.
- Track confirmed leaks and regressions rather than treating lint compliance as proof of leak-free behavior.

---

## 10. Forms

### Q10.1 [M] — Choosing a form model

**Compare template-driven forms, typed Reactive Forms, and Signal Forms in Angular v22. How would you choose for a new feature or an existing enterprise form?**

- Discuss source of truth, validation model, type safety, dynamic controls, interoperability, migration cost, team familiarity, and current API stability.
- Treat Signal Forms as stable in v22, but still evaluate ecosystem compatibility and requirements rather than assuming every existing form should migrate.

### Q10.2 [S] — Validation design

**How would you implement synchronous, asynchronous, and cross-field validation while keeping validation rules separate from presentation concerns?**

- Discuss pending states, server-side validation, debounce/cancellation where applicable, accessible error messages, and avoiding duplicate rules that can drift.

### Q10.3 [S] — Dynamic forms and reusable controls

**How would you model dynamic sections and repeated controls, and when is `ControlValueAccessor` the right abstraction?**

- Compare `FormGroup`, `FormArray`, reusable control components, custom validators, and the control contract.
- For Signal Forms, distinguish its preferred signal-form control contracts from CVA compatibility use cases.

### Q10.4 [S] (Scenario) — Complex form with server validation

**Scenario:** A form has conditional sections, cross-field rules, asynchronous server checks, and a server response containing field-level validation errors.

**Question:** Choose a form approach and outline a maintainable validation, submission, error-display, and retry design.

- Explain how the UI represents invalid, pending, touched, disabled, and submission states.
- Keep server validation authoritative; client validation improves feedback but is not a security boundary.

### Q10.5 [L–A] (Scenario) — Form standards

**Scenario:** Several products need consistent field behavior, accessibility, validation messages, and submission handling, but their form complexity varies.

**Question:** What would you standardize in shared form infrastructure, and what would remain feature-specific?

- Include reusable controls, error semantics, design-system integration, test helpers, and an evidence-based adoption plan.

---

## 11. Router

### Q11.1 [J–M] — Router fundamentals

**How do routes, `RouterOutlet`, `RouterLink`, route parameters, query parameters, redirects, and wildcard routes work together?**

- Explain path matching order, nested routes, and when state belongs in the URL for bookmarking, sharing, refresh, or browser history.

### Q11.2 [S] — Lazy loading and preloading

**How would you choose route-level lazy-loading and preloading boundaries, and how would you measure whether they improve user experience?**

- Discuss initial bundle cost, likely navigation paths, network conditions, and preloading's effect on bandwidth and memory.

### Q11.3 [S] — Guards, resolvers, and route data

**What are functional guards, resolvers, route data, and parameter inheritance, and how do they affect navigation behavior?**

- Explain return types and redirect behavior, error handling, loading experience, and the cost of blocking navigation on data.

### Q11.4 [S] (Scenario) — Guard versus authorization

**Scenario:** A route guard hides a protected page, but a caller can still invoke the corresponding API directly.

**Question:** Explain the security boundary and describe how client navigation and server authorization should cooperate.

- Consider token/session validation, server-side policy enforcement, and user experience for expired or insufficiently privileged sessions.

### Q11.5 [S] — Route-level code and data strategy

**How would you coordinate lazy routes, resolvers, component loading states, and cancellation for navigation that changes rapidly?**

- Discuss stale data, route reuse, error routes, and when a resolver is preferable to component-owned fetching.

### Q11.6 [L–A] (Scenario) — Route governance

**Scenario:** Route definitions across teams duplicate auth checks, resolvers, metadata, and loading behavior.

**Question:** Define a route architecture that enables lazy loading and cross-cutting behavior without creating a central routing bottleneck.

- Explain ownership, conventions, policy enforcement, and how to detect architecture drift.

---

## 12. HTTP & Data Access

### Q12.1 [J–M] — HttpClient and typing

**How do you issue typed HTTP requests with `HttpClient`, supply headers and query parameters, and represent API errors?**

- Explain that the generic response type is a compile-time assertion, not runtime validation of arbitrary server JSON.
- Discuss DTO mapping, `HttpParams`, immutable request objects, and contract validation where risk warrants it.

### Q12.2 [S] — Interceptors and authentication

**How do functional interceptors work, and which concerns belong in an interceptor rather than a feature data service or component?**

- Consider authentication headers, correlation IDs, consistent telemetry, and safe error normalization.
- Avoid indiscriminately retrying writes or handling every domain-specific error globally.

### Q12.3 [S] — Cancellation and async resource APIs

**How would you cancel obsolete reads, and when would you choose RxJS pipelines, `resource`, or `httpResource`?**

- Compare request cancellation semantics, reactive parameter changes, loading/error/value state, SSR considerations, and the current stability/support status of each API.
- Consider whether the task is a one-off mutation or a reactive read resource.

### Q12.4 [S] — Loading, empty, and error states

**How would you design loading, success, empty, partial, retryable-error, and terminal-error states for a data-driven feature?**

- Explain the user-visible contract, cancellation, retry limits, stale-data behavior, and how errors are logged without exposing sensitive details.

### Q12.5 [S] (Scenario) — Duplicated HTTP behavior

**Scenario:** Multiple components duplicate request loading, retry, mapping, and error logic.

**Question:** Separate transport-wide concerns from domain data access and presentation state, and identify the first refactoring slice you would deliver.

- Discuss API services, interceptors, resource abstractions, cache ownership, and what should remain local to a feature.

### Q12.6 [L–A] (Scenario) — Data-access architecture

**Scenario:** Multiple product teams consume APIs with different caching needs and error conventions.

**Question:** Design a data-access architecture that separates transport, runtime validation/mapping, caching, and UI state without hiding important HTTP semantics.

- Address shared conventions, generated contracts, invalidation, observability, and how teams can extend the architecture safely.

---

## 13. Change Detection

### Q13.1 [M–S] — Change detection model

**How does Angular determine when to check a component and update its rendered view, and what role do inputs, events, signals, and explicit marking play?**

- Distinguish the framework's scheduling/notification mechanisms from the work performed during a check.
- Explain how `OnPush` affects checking and how observable template bindings can mark views for checking.

### Q13.2 [S] — Angular v22 defaults

**What is the default component change-detection strategy in Angular v22, and what assumptions in older applications may need review?**

- Discuss `OnPush` as the v22 default, explicit legacy/eager behavior where relevant, immutable input updates, signal notifications, and tests that relied on broad change detection.

### Q13.3 [S] — Zoneless versus Zone.js

**What does zoneless change detection change, what did Zone.js previously provide, and which application notifications become important in zoneless applications?**

- Discuss signals, template/host listeners, `AsyncPipe`, `markForCheck`, interoperability with libraries, and migration tests.
- Avoid treating Zone.js removal as a guarantee that every application becomes faster; measure the real impact.

### Q13.4 [S] (Scenario) — Mutated input under OnPush

**Scenario:** An `OnPush` child receives an object input, and the parent mutates a property without replacing the object. The view appears stale.

**Question:** Explain the identity/notification issue, propose the least misleading correction, and describe the tests that would catch regression.

- Distinguish immutable replacement, signal-held mutable values, explicit marking, and cases where the view was not scheduled for another check.

### Q13.5 [S] (Scenario) — Slow dashboard

**Scenario:** A dashboard with hundreds of widgets has slow interactions, but the cause is unknown.

**Question:** Design an evidence-driven investigation that separates change-detection cost from rendering, JavaScript computation, network latency, and layout work.

- Use Angular DevTools and browser Performance/Memory panels; profile a representative interaction before changing architecture.
- Rank fixes by measured impact and verify behavior after each change.

### Q13.6 [L–A] (Scenario) — Zoneless rollout and regression prevention

**Scenario:** A legacy application needs to align with Angular's zoneless default and v22 change-detection behavior.

**Question:** How would you identify hidden assumptions, roll out the change safely, and detect stale-rendering or test-only regressions?

- Include third-party library compatibility, async callbacks, integration tests, staged deployment, and measurable rollback criteria.

---

## 14. Styling & UI Composition

### Q14.1 [M] — View encapsulation

**What are Angular's view-encapsulation modes, how do component styles differ from global styles, and when might a mode change be justified?**

- Discuss style boundaries and leakage, global resets, shadow DOM trade-offs, and why `::ng-deep`-style workarounds should not become the default composition strategy.

### Q14.2 [S] — Design tokens and theming

**How would you design themeable components using CSS custom properties, design tokens, and component-level styles?**

- Consider light/dark mode, multiple brands, contrast, runtime switching, and avoiding duplicated hard-coded values.

### Q14.3 [S] — UI composition at scale

**How do you distinguish a reusable UI primitive, a domain-specific component, and a product-level page component?**

- Discuss stable public APIs, accessibility, styling boundaries, and when reuse creates more complexity than it removes.

### Q14.4 [L–A] (Scenario) — Multi-product design system

**Scenario:** Multiple applications must share accessible components while retaining controlled brand and layout variation.

**Question:** Design the styling and composition strategy, including tokens, customization limits, accessibility validation, and upgrade governance.

- Explain which variations should be configuration or tokens and which justify separate components.

---

## 15. Testing

### Q15.1 [M] — TestBed and component fixtures

**What do `TestBed` and `ComponentFixture` provide, and how would you test a component through its public inputs, outputs, and rendered behavior?**

- Explain provider setup, fixture creation, change-detection synchronization, and why production-like scheduling behavior matters.

### Q15.2 [S] — Testing services and HTTP

**How would you unit-test a service that depends on `HttpClient`, and what is the modern setup for asserting requests and supplying mock responses?**

- Discuss `provideHttpClient()` and `provideHttpClientTesting()` for modern setups, `HttpTestingController`, error/empty responses, and verification of outstanding requests.
- Know the legacy `HttpClientTestingModule` pattern, but avoid making it the only expected answer for a current Angular bank.

### Q15.3 [S] — Routing and reactive code

**How would you test router navigation, guards/resolvers, signals, RxJS cancellation, and asynchronous UI states without over-mocking Angular itself?**

- Test externally observable behavior, navigation outcomes, timing/race cases, and relevant failure paths.

### Q15.4 [S] — Test runner and determinism

**What is the default test setup for a new Angular CLI project in v22, and how do you write deterministic asynchronous tests with it?**

- Discuss Vitest, DOM emulation, fake timers, stable async synchronization, and constraints when tests depend on real browser behavior.
- Do not assume all existing workspaces have migrated from Karma/Jasmine or that browser-level testing is replaced by unit tests.

### Q15.5 [S] — Behavior versus implementation

**How do you test behavior rather than private implementation details, and when do component harnesses provide value?**

- Discuss semantic DOM queries, keyboard/accessibility behavior, contract-level tests, and harnesses for reusable complex controls.

### Q15.6 [S] — SSR and hydration tests

**Which behaviors require SSR/hydration integration tests rather than ordinary component unit tests?**

- Consider server-only failures, browser APIs, serialized state, event replay, output determinism, and duplicate network requests.

### Q15.7 [L–A] (Scenario) — Test strategy for a platform

**Scenario:** A large application has slow, flaky tests and still suffers production regressions.

**Question:** Propose a layered test strategy and CI gates that improve risk coverage without requiring every behavior to be tested end-to-end.

- Decide what belongs in unit, component/integration, contract, end-to-end, visual, accessibility, and performance tests.
- Use escaped-defect trends, duration, flakiness, and coverage of critical journeys as outcome measures.

---

## 16. Application Organization & State

### Q16.1 [S] — Feature and route boundaries

**How would you organize a medium-to-large Angular application around features, route boundaries, domain logic, shared UI, and data access?**

- Distinguish domain-specific components from genuinely reusable UI and keep imports flowing in a deliberate direction.

### Q16.2 [S] (Scenario) — Oversized component

**Scenario:** A 2,000-line component handles rendering, validation, API access, state, and analytics.

**Question:** How would you split responsibilities while avoiding abstractions that merely move complexity into more files?

- Identify cohesive units, observable behavior, ownership of state/effects, and a safe refactoring order.

### Q16.3 [S] — State categories and ownership

**How do local UI state, shared client state, URL state, form state, and server state differ, and where should each live?**

- Consider source of truth, lifetime, refresh/back-button behavior, cache invalidation, stale data, and whether state must be shareable or replayable.

### Q16.4 [S] — Choosing a state approach

**When would you choose component signals, a signal-based service, an RxJS service, NgRx, or URL state?**

- Compare workflow complexity, cross-feature coordination, predictable actions/reducers, debugging, persistence, team familiarity, and maintenance cost.
- Avoid treating NgRx as mandatory for every shared value or signals as a complete replacement for event-stream semantics.

### Q16.5 [S] — Immutable and derived state

**What is derived state, why is duplicating it risky, and what does an immutable update protect in signal- and OnPush-based code?**

- Discuss consistency, identity-based checks, memoization, and deliberate exceptions where a copied value represents an independent user-editable draft.

### Q16.6 [S] (Scenario) — State sprawl

**Scenario:** A global store contains server responses, form fields, modal state, and route filters; multiple services maintain overlapping copies.

**Question:** Re-establish state ownership and outline how you would migrate without breaking features.

- Define which state belongs in the URL, form, component, feature service/store, or server cache.
- Choose a first slice based on duplication, defect frequency, and user impact.

### Q16.7 [L–A] (Scenario) — Organization across teams

**Scenario:** Many teams contribute to one frontend, and feature boundaries are often bypassed through shared services and imports.

**Question:** Design enforceable feature/library boundaries and governance that support reuse without producing a monolithic shared layer.

- Discuss dependency constraints, public entry points, code ownership, architecture tests, and how exceptions are reviewed.

---

## 17. Rendering & Compilation

### Q17.1 [S] — AOT and template type checking

**What do ahead-of-time compilation and Angular template type checking accomplish, and which classes of errors can they detect before runtime?**

- Explain compile-time template diagnostics, optimization opportunities, and the limits of static analysis for runtime data and behavior.

### Q17.2 [S] — Generated rendering instructions

**At a high level, how do Angular's compiler and runtime turn a template into rendering work, and which details are implementation-specific rather than public guarantees?**

- Explain why generated instruction details are useful for debugging but should not become application-level dependencies.

### Q17.3 [S] — Tree shaking and production behavior

**How do tree shaking, dead-code elimination, minification, and build optimization affect production output, and how would you verify that code is actually removed?**

- Distinguish unused exports from code hidden behind dynamic imports and side-effectful package metadata.

### Q17.4 [L–A] (Scenario) — Compilation failure

**Scenario:** A compilation failure appears after a framework or TypeScript upgrade and occurs in CI but not on a developer machine.

**Question:** How would you isolate source errors, template type errors, dependency incompatibility, configuration drift, and stale build artifacts?

- Reproduce with locked dependencies and the same build target; avoid treating cache deletion as a root-cause fix.

---

## 18. Performance Optimization

### Q18.1 [S] — Profiling with Angular DevTools

**How would you use Angular DevTools and browser profiling tools to identify expensive change detection, component rendering, JavaScript, layout, or network work?**

- Describe the user interaction, device/network conditions, baseline, bottleneck evidence, and repeatable measurement.

### Q18.2 [S] — Lazy loading and `@defer`

**How do lazy routes and `@defer` differ, and how would you decide where to apply each?**

- Consider code-splitting boundaries, defer triggers, placeholder layout, dependencies, SEO/rendering requirements, and whether content is actually unlikely to be needed immediately.

### Q18.3 [S] — Computation and large lists

**How would you reduce repeated computation and rendering cost for a large list or table?**

- Discuss stable tracking, virtualization, pagination/server-side filtering, pure derivation, memoization, incremental rendering, and accessibility.

### Q18.4 [S] — Bundles and budgets

**How do you analyze initial and lazy-loaded bundles, set budgets, and prevent dependency or import patterns from regressing performance?**

- Evaluate dependency contribution, dynamic imports, unused exports, duplicate packages, and route-level loading.

### Q18.5 [S] — Core Web Vitals

**How would you diagnose and improve Core Web Vitals for an Angular application, and how would you separate lab measurements from real-user outcomes?**

- Discuss LCP, INP, CLS, device/network diversity, real-user monitoring, and changes to assets, JavaScript, rendering, and layout.

### Q18.6 [S] (Scenario) — Table with 50,000 rows

**Scenario:** A table attempts to render 50,000 records and locks the browser.

**Question:** Propose a data and rendering strategy that preserves usable sorting, filtering, keyboard access, and acceptable responsiveness.

- Decide whether the right fix is pagination, server-side query support, virtualization, or a combination.
- Define interaction-latency and memory measurements to validate the improvement.

### Q18.7 [S] (Scenario) — Large initial bundle

**Scenario:** The initial JavaScript payload grows substantially and first-load performance degrades.

**Question:** Trace the largest contributors and prioritize changes based on measured user impact.

- Include dependency analysis, eager imports, route splitting, `@defer`, font/image costs, and performance budgets.

### Q18.8 [S] (Scenario) — SEO page with poor LCP

**Scenario:** A public page must remain indexable but has poor Largest Contentful Paint.

**Question:** How would you compare SSR, prerendering/SSG, lazy loading, `@defer`, and asset optimization for this route?

- Account for cacheability, hydration cost, dynamic content, layout stability, personalization, hosting cost, and the actual LCP element.

### Q18.9 [L–A] (Scenario) — Performance governance

**Scenario:** A platform has repeated budget regressions and teams optimize different metrics inconsistently.

**Question:** Establish a performance program with meaningful budgets, release gates, ownership, and exception handling.

- Include real-user outcomes, representative test conditions, trend reporting, and a process for balancing performance with feature requirements.

---

## 19. Server & Hybrid Rendering

### Q19.1 [S] — CSR, SSR, SSG, and hybrid rendering

**Compare client-side rendering, server-side rendering, prerendering/static generation, and route-level hybrid rendering. How do you choose based on route behavior and operational constraints?**

- Discuss initial HTML, indexing, personalization, caching, server cost, freshness, and client interaction requirements.

### Q19.2 [S] — Hydration and event replay

**What does hydration do, how can server/client DOM differences break it, and what role can event replay and incremental hydration play?**

- Explain deterministic rendering, valid HTML structure, browser-dependent values, and the cost/benefit of deferring interactivity.
- Verify exact APIs and defaults against the target Angular minor version.

### Q19.3 [S] — Browser-only APIs and transfer cache

**How should code that uses `window`, `document`, or `localStorage` be structured for SSR, and how does HTTP transfer caching affect duplicate requests?**

- Consider platform guards, injected abstractions, post-render work, state serialization, authentication, and avoiding leakage of user-specific data through shared caches.

### Q19.4 [S] (Scenario) — SSR fails on browser API access

**Scenario:** A route crashes during server rendering when a service reads `window` or `localStorage`.

**Question:** Refactor the dependency so server execution is safe and specify how you would exercise both server and browser paths in tests.

### Q19.5 [S] (Scenario) — Hydration mismatch

**Scenario:** Hydration fails intermittently because server and client produce different output.

**Question:** Investigate nondeterministic values, locale/time-zone differences, random IDs, browser-only conditions, invalid HTML, and request-specific data; then propose a deterministic design.

- Identify which values need to be serialized or consistently generated and where rendering should wait for client-only behavior.

### Q19.6 [S] (Scenario) — Duplicate API calls during SSR

**Scenario:** An SSR page makes an API call on the server and then repeats it in the browser.

**Question:** Trace the request lifecycle and decide whether transfer cache, shared state, or a different data-loading boundary is appropriate.

- Verify credentials, cache eligibility, user-specific responses, and actual request counts; do not assume all requests are safe to transfer or cache.

### Q19.7 [S] (Scenario) — Mixed route render modes

**Scenario:** A product has public marketing pages, authenticated dashboards, and frequently updated transactional pages.

**Question:** Select render modes and caching rules per route, explain the trade-offs, and describe how the routing/rendering policy will stay maintainable.

### Q19.8 [L–A] (Scenario) — Rendering architecture governance

**Scenario:** Several applications require SEO, low latency, personalization, and controlled hosting cost, but teams use different rendering configurations.

**Question:** Define shared rendering defaults and route-level exceptions, with measurable success criteria and security review for caches.

---

## 20. Security

### Q20.1 [S] — Sanitization and XSS

**How does Angular mitigate XSS through template binding and context-aware sanitization, and what threats remain outside that protection?**

- Explain HTML, URL, style, and resource URL contexts, safe template use, and why direct DOM APIs or third-party libraries can create separate risks.

### Q20.2 [S] — `DomSanitizer`, Trusted Types, and CSP

**When might `DomSanitizer` be needed, why are bypass methods dangerous, and how do Trusted Types and Content Security Policy add defense in depth?**

- Require a clear trust boundary, provenance review, and narrow allowlists; never equate a bypass wrapper with sanitization.
- Explain staged CSP rollout, reporting, nonces/hashes where relevant, and compatibility testing.

### Q20.3 [S] — XSRF and authentication storage

**How does Angular's built-in XSRF support work with cookies and headers, and what should guide token/session storage choices?**

- Discuss same-origin behavior, backend cookie/header configuration, cross-origin credentials, XSS exposure, CSRF defenses, and why there is no context-free “best storage” answer.
- Distinguish authentication from authorization and browser safeguards from server enforcement.

### Q20.4 [S] — Sensitive data and authorization

**Which secrets and sensitive values must never be shipped in a browser bundle, and how should client-side route guards relate to server-side authorization?**

- Explain that frontend code and browser storage are user-accessible; API authorization must be independently enforced by the server.

### Q20.5 [S] (Scenario) — Session expires on a protected page

**Scenario:** A user's session expires while a protected screen remains visible, and subsequent API calls fail.

**Question:** Design a consistent client/server response for session expiry, reauthentication, pending requests, unsaved work, and user messaging.

- Avoid infinite refresh/retry loops and ensure failures do not expose protected data or treat hidden UI as authorization.

### Q20.6 [S] (Scenario) — Tokens prohibited in browser storage

**Scenario:** Security policy prohibits long-lived access or refresh tokens in browser-accessible storage.

**Question:** Compare a backend-for-frontend (BFF) with a direct SPA token flow, and design a migration that addresses cookie security and CSRF.

- Discuss HttpOnly, Secure, SameSite, origin/deployment topology, CSRF defenses, XSS impact, session rotation, and operational complexity.

### Q20.7 [L–A] (Scenario) — Security standards

**Scenario:** A platform must support multiple teams and some regulated products.

**Question:** Define security controls for templates, dependency management, authentication, authorization, HTTP, logging, and release verification.

- Include threat modeling, automated scanning, security tests, exception ownership, privacy-safe telemetry, and evidence appropriate to the risk of each application.

---

## 21. Build & Configuration

### Q21.1 [S] — Build pipeline and dev server

**How do Angular's application build system, esbuild, and Vite relate to production builds and the development server?**

- Distinguish production bundling/build responsibilities from the dev server's request handling and hot-reload workflow; do not describe Vite as automatically being the production bundler for every Angular target.

### Q21.2 [S] — Environment and runtime configuration

**How would you manage environment-specific and runtime configuration without embedding secrets or forcing a rebuild for every deployment-specific value?**

- Discuss configuration validation, immutable asset caching, deployment topology, public configuration exposure, and build/runtime trade-offs.

### Q21.3 [S] — Source maps and compatibility

**How do source maps support diagnostics, what security risks arise from publishing them, and how would you manage browser compatibility?**

- Discuss private symbol upload, access controls, retention, browser support policy, and polyfill/build decisions.

### Q21.4 [S] (Scenario) — Minified production stack trace

**Scenario:** Production errors produce minified stack traces, and source maps are unavailable or publicly exposed.

**Question:** Design a secure error-symbolication workflow and make it part of release validation.

- Verify build IDs and release association, restrict map access, and test that an intentional production error can be traced without exposing maps publicly.

### Q21.5 [L–A] (Scenario) — Slow builds and oversized bundles

**Scenario:** A shared workspace builds slowly and several applications repeatedly exceed their budgets.

**Question:** Separate build-time bottlenecks from runtime bundle problems and propose a measured optimization plan with enforceable shared defaults.

- Consider cache behavior, dependency graph, affected-project builds, CI parallelism, package boundaries, build configuration, and outlier-specific needs.

---

## 22. Error Handling & Troubleshooting

### Q22.1 [S] — Global error handling

**What should Angular's global `ErrorHandler` capture, and which errors still need local handling near the operation that can recover from them?**

- Distinguish unexpected programming/runtime errors from expected HTTP/domain failures and validation outcomes.
- Explain how to prevent duplicate logging and avoid leaking sensitive values.

### Q22.2 [S] — HTTP error normalization

**How would you normalize API errors for consistent display and telemetry while retaining status codes and domain-specific meaning?**

- Discuss Problem Details where available, correlation IDs, retryable versus non-retryable errors, and safe user-facing messages.

### Q22.3 [S] — Angular diagnostics

**How would you use Angular error codes, extended diagnostics, compiler messages, and runtime tooling to diagnose failures efficiently?**

- Explain the value of a minimal reproduction and why the precise version, build target, and stack trace matter.

### Q22.4 [S] (Scenario) — Intermittent injector or lifecycle failure

**Scenario:** A failure occurs only in a specific route, test, or production build and resembles a provider or lifecycle-timing error.

**Question:** How would you isolate the triggering path, injector context, lifecycle phase, and environmental difference before applying a fix?

- Capture reproducible conditions and validate the root cause rather than adding generic providers or arbitrary timeouts.

### Q22.5 [S] (Scenario) — Memory leak investigation

**Scenario:** Heap usage grows after repeated navigation and eventually degrades the tab.

**Question:** Establish a repeatable leak test, find retaining paths, and prioritize the fixes most likely to explain the observed growth.

- Investigate subscriptions, listeners, timers, observers, caches, detached nodes, and component references.

### Q22.6 [L–A] (Scenario) — Error handling and observability standards

**Scenario:** Different features surface the same failure differently and send inconsistent telemetry.

**Question:** Define a shared error contract and escalation policy that preserves local recovery while enabling cross-stack diagnosis.

- Address correlation, privacy, deduplication, alert thresholds, team ownership, and how error-handling rules will be tested.

---

## 23. Library & Design System Development

### Q23.1 [S] — Public API design

**How would you design a stable public API for an Angular library, including exports, entry points, dependency management, and deprecation policy?**

- Consider public versus internal symbols, semver, peer dependencies, tree shaking, and preventing consumers from depending on implementation details.

### Q23.2 [S] — Packaging and secondary entry points

**How do standalone components, secondary entry points, and package exports affect library consumption and bundle size?**

- Explain discoverability, dependency boundaries, package format compatibility, and how a consumer build verifies tree shaking.

### Q23.3 [S] — Library test harnesses and compatibility

**When should a component library provide test harnesses, and how would it manage compatibility across Angular versions and applications?**

- Include behavior-focused test APIs, accessibility contracts, peer dependency ranges, deprecation windows, and upgrade tests.

### Q23.4 [L–A] (Scenario) — Enterprise design system

**Scenario:** Several products depend on a shared design system but require controlled variation in branding and some advanced components.

**Question:** Design the extension, theming, accessibility, versioning, and contribution model so the system remains stable without blocking legitimate product needs.

- Explain how you evaluate requests for variants versus one-off forks and measure adoption and upgrade friction.

---

## 24. Upgrade & Migration Strategy

### Q24.1 [S] — Angular upgrades and migrations

**How do `ng update`, automated migrations, peer-dependency changes, and major-version upgrade guidance fit into a safe framework upgrade?**

- Review supported TypeScript, Node.js, and RxJS versions for the target Angular release and verify all third-party package compatibility.
- Distinguish a schematic's successful completion from a behaviorally correct migration.

### Q24.2 [S] — Modernization choices

**How would you evaluate NgModule-to-standalone, legacy control-flow, Zone.js-to-zoneless, and Reactive Forms-to-Signal Forms migrations independently?**

- Identify prerequisites, migration tooling, behavior differences, measurable benefits, and cases where leaving working code in place is rational.
- Treat API maturity as version-specific and review the current compatibility of libraries and tests.

### Q24.3 [S] (Scenario) — Legacy application moves to v22

**Scenario:** A large NgModule-based application must upgrade to Angular v22 while feature delivery continues.

**Question:** Propose a staged upgrade and modernization sequence, with compatibility checks, risk controls, and criteria for stopping or reverting a phase.

- Separate framework/dependency upgrade from optional architectural migrations where that reduces diagnostic complexity.
- Keep the application shippable through small pull requests, representative test coverage, and measured rollout.

### Q24.4 [S] (Scenario) — Zoneless migration

**Scenario:** A legacy app has implicit scheduling assumptions and third-party libraries that may depend on Zone.js.

**Question:** How would you inventory dependencies, test notifications, and roll out zoneless behavior without masking stale-view defects with manual change detection everywhere?

### Q24.5 [L–A] (Scenario) — Upgrade governance

**Scenario:** A platform has many applications with different release cadences and a few long-lived legacy products.

**Question:** Establish an upgrade policy that balances security/support deadlines, shared compatibility, application risk, and delivery capacity.

- Define supported-version windows, ownership, exception expiry, upgrade readiness metrics, and how long-term legacy risk is made visible.

---

## 25. Production Reliability & Observability

### Q25.1 [S] — Client-side telemetry

**What should client-side error reporting capture, and how would you correlate a browser failure with backend traces without collecting unnecessary personal data?**

- Consider route/release version, sanitized context, request/correlation identifiers, user-consent/privacy constraints, sampling, and retention.

### Q25.2 [S] — Resilient network behavior

**How would you design retries, timeouts, cancellation, offline behavior, and user feedback for unreliable network conditions?**

- Explain retry budgets, exponential backoff/jitter where appropriate, idempotency, duplicate submission risk, stale data, and the difference between client cancellation and server rollback.

### Q25.3 [S] — Release health and rollback

**How do feature flags, canary releases, rollback plans, and release-health monitoring work together for an Angular application?**

- Discuss server/client compatibility, cached assets, flag targeting, kill switches, and why reverting static assets may not revert backend data changes.

### Q25.4 [S] (Scenario) — Production diagnosis workflow

**Scenario:** A minified client error spikes after a release, but server error rates appear normal.

**Question:** How would you correlate the spike with the release, assess impact, decide whether to roll back, and preserve evidence for root-cause analysis?

- Include release markers, source-map symbolication, user-impact measures, privacy, and verification after mitigation.

### Q25.5 [L–A] (Scenario) — Observability strategy

**Scenario:** Several Angular applications have inconsistent telemetry, poor correlation with backend traces, and unclear alert ownership.

**Question:** Design a shared observability standard with privacy controls, actionable alerts, and measurable production outcomes.

- Define common metadata and error taxonomy while allowing domain-specific events where justified.

---

## 26. Reactive & Frontend Architecture

### Q26.1 [S] — State ownership and derivation

**How do explicit state ownership, derived state, and single sources of truth reduce inconsistent UI behavior?**

- Discuss intentionally independent drafts versus duplicated derived values, update ownership, and state lifetime.

### Q26.2 [S] — Cancellation, retries, and stale responses

**How should a frontend design distinguish cancellation, retry, timeout, deduplication, and stale-response prevention?**

- Choose approaches based on semantics: latest-wins reads, ordered writes, idempotent operations, and operations that must complete even after the initiating view disappears.

### Q26.3 [S] — Reactive boundaries

**How would you define responsibilities among signals, RxJS streams, and a state store in a feature?**

- Explain state versus events, synchronous derived values versus temporal workflows, persistence/debugging requirements, and the cost of conversions.

### Q26.4 [S] (Scenario) — Inconsistent reactive feature

**Scenario:** A feature duplicates values across signals, RxJS subjects, and store selectors; updates arrive out of order and loading state is unreliable.

**Question:** Identify the authoritative state, select the proper reactive abstraction for each responsibility, and plan a testable refactor.

### Q26.5 [L–A] (Scenario) — Reactive architecture governance

**Scenario:** Teams need a consistent reactive model but have varied feature complexity and legacy constraints.

**Question:** Define platform conventions for state ownership, streams, effects, cancellation, retries, and testing while permitting justified deviations.

- Measure reduced duplication and defects, not merely the number of files converted to signals or stores.

---

## 27. Enterprise Angular Architecture

### Q27.1 [S] — Workspace, monorepo, and libraries

**What problems do Angular workspaces, monorepos, and internal libraries solve, and what new coordination costs do they introduce?**

- Distinguish a single workspace from a monorepo strategy and discuss builds, ownership, package boundaries, and release cadence.

### Q27.2 [S] — Frontend domain boundaries

**How would you identify a feature boundary or frontend bounded context, and what should cross that boundary through a public API?**

- Discuss domain language, dependency direction, independent change, and avoiding a shared library that imports feature internals.

### Q27.3 [S] — Dependency constraints and architecture tests

**How can dependency rules, lint constraints, project tags, and architecture tests enforce dependency direction? What cannot be reliably enforced by tooling alone?**

- Explain review ownership, conceptual boundaries, exceptions, and periodic architecture fitness checks.

### Q27.4 [S] — Modular monolith versus micro-frontends

**Compare a modular Angular application with micro-frontends, focusing on independent deployment, runtime composition, versioning, shared dependencies, performance, and operational complexity.**

- Discuss when team topology and deployment independence justify the added runtime and governance cost.

### Q27.5 [S] (Scenario) — Micro-frontend proposal

**Scenario:** A micro-frontend proposal promises independent deployment but duplicates Angular/runtime or design-system code and increases initial payload.

**Question:** Evaluate the proposal against a modular monolith and other options; state the conditions that would change your recommendation.

- Consider deployment autonomy, failure isolation, shared authentication, cross-app navigation, dependency compatibility, and observability.

### Q27.6 [S] (Scenario) — Teams breaking one workspace

**Scenario:** Several teams share one workspace and frequently break each other's builds or bypass internal APIs.

**Question:** Define library boundaries, ownership, dependency constraints, and CI checks that address root causes without making every shared change require a central approval.

### Q27.7 [L–A] (Scenario) — Enterprise architecture

**Scenario:** Multiple products share a platform but differ in domain models, delivery cadence, regulation, and team maturity.

**Question:** Propose the architecture and governance model, including shared capabilities, product autonomy, exception handling, and ways to measure whether the architecture is enabling delivery.

---

## 28. ASP.NET Core Integration

### Q28.1 [S] — OpenAPI-generated clients

**What are the benefits and limitations of generating TypeScript clients from an ASP.NET Core OpenAPI contract?**

- Discuss schema completeness, serializer behavior, nullable/optional fields, custom formats, client-generation reproducibility, and generated-code ownership.

### Q28.2 [S] — Contract evolution

**How would you version and evolve an API contract when frontend and backend deployments do not occur together?**

- Consider additive versus breaking changes, tolerant readers, contract tests, deprecation windows, and how to detect generated-client drift.

### Q28.3 [S] — Problem Details and error semantics

**How should Angular interpret ASP.NET Core Problem Details responses while preserving validation errors, authorization failures, correlation identifiers, and retryability?**

- Separate the user-facing message from diagnostics and avoid embedding unstable server text directly into the UI.

### Q28.4 [S] — OIDC, BFF, cookies, and tokens

**How do OIDC, a backend-for-frontend, cookie authentication, and direct bearer-token authentication differ in an Angular/ASP.NET Core deployment?**

- Discuss trust boundaries, redirects, token exposure, CSRF, XSS, CORS, deployment topology, and refresh/session lifecycle.

### Q28.5 [S] — CORS and XSRF across origins

**How do origin boundaries, credentialed requests, cookie policy, CORS, and XSRF protection interact in a deployed Angular and ASP.NET Core system?**

- Explain that CORS configuration does not authorize a user and that cookie-based authentication requires appropriate CSRF defenses.

### Q28.6 [S] (Scenario) — Frontend/backend release drift

**Scenario:** The backend changes response fields while deployed Angular clients may remain cached in browsers or on CDNs.

**Question:** Design a compatibility and rollout strategy for API contracts, generated clients, asset caching, and deployment sequencing.

- Include contract checks in CI, telemetry for client versions, backward-compatible rollout, and a deprecation process.

### Q28.7 [L–A] (Scenario) — Full-stack integration standards

**Scenario:** Many teams build Angular frontends for ASP.NET Core APIs using inconsistent authentication, error handling, and contract-generation processes.

**Question:** Define reusable standards while preserving flexibility for applications with different hosting or security requirements.

---

## 29. Deployment, Governance & Feature Evaluation

### Q29.1 [S] — CDN and caching

**How should an Angular application's HTML, hashed static assets, runtime configuration, and API responses be cached differently?**

- Discuss cache-control directives, immutable asset names, stale deployment assets, user-specific data, and cache invalidation.

### Q29.2 [S] — Runtime config and source maps

**What belongs in public runtime configuration versus build-time configuration, and how can production diagnostics be enabled without exposing source maps or secrets?**

- Explain that anything shipped to the browser is observable by the user and is not a secret.

### Q29.3 [S] — Quality gates and standards

**How would you combine tests, accessibility checks, security scans, dependency review, performance budgets, and architecture decisions into a practical CI quality gate?**

- Explain how gates differ by risk and what happens when an urgent exception is approved.

### Q29.4 [S] — Adoption risk and API maturity

**How would you evaluate adopting a new Angular API whose stability, ecosystem support, or migration cost may be uncertain?**

- Verify release status in official documentation, run a representative proof of concept, assess rollback/migration paths, and compare measured benefit with operational risk.

### Q29.5 [S] — Abstractions versus browser-native APIs

**When is an Angular abstraction valuable, and when is a browser-native API simpler or more appropriate?**

- Consider SSR, testing, portability, framework lifecycle, accessibility, bundle cost, and whether the abstraction genuinely simplifies application code.

### Q29.6 [S] (Scenario) — Developer-preview API in a critical product

**Scenario:** A team wants to adopt a preview-status API in a critical production feature because it substantially reduces code complexity.

**Question:** Decide whether to adopt, defer, or isolate the API, and specify the evidence, safeguards, and exit strategy required.

### Q29.7 [S] (Scenario) — Stable architecture versus new feature

**Scenario:** A new Angular capability could simplify a stable production architecture but requires migration work and introduces compatibility questions.

**Question:** What measured benefit would justify the change, and how would you stage the rollout to keep the existing product supportable?

### Q29.8 [L–A] (Scenario) — Modernization and governance

**Scenario:** Teams make inconsistent architecture decisions, upgrades are irregular, and feature adoption is driven by individual preference.

**Question:** Establish decision records, supported defaults, exception handling, upgrade planning, and outcome measures without turning governance into a delivery bottleneck.

- Separate standards that protect security/compatibility from recommendations that depend on context.
- Measure release reliability, upgrade lead time, performance, defect rates, and developer friction.

---

## 30. Code Reading & Debugging

For each snippet, state its behavior, identify the actual defect or risk (if any), propose a fix, and explain the test that would prevent recurrence. Avoid assuming that every snippet is always wrong: discuss the conditions under which a pattern is acceptable.

### Q30.1 [S] (Code) — Mutating an input with OnPush

```typescript
@Component({ changeDetection: ChangeDetectionStrategy.OnPush })
export class UserComponent {
  @Input() user!: User;

  updateName() {
    this.user.name = 'New';
  }
}
```

**Question:** What assumptions does this mutation make about ownership and change notification, and how would you update the user safely?

- Discuss immutable replacement, parent ownership, signal-backed state, and the fact that the exact visible symptom depends on whether another event or notification causes the view to be checked.

### Q30.2 [S] (Code) — Effect feedback loop

```typescript
count = signal(0);

effect(() => {
  this.count.set(this.count() + 1);
});
```

**Question:** Explain the feedback loop and identify the correct modeling approach for the intended behavior.

- Use a computed signal for derived state; use an explicit event/update function if the intent is to increment in response to an action.

### Q30.3 [S] (Code) — Stale search requests

```typescript
search(query: string) {
  this.http.get<SearchResult[]>(`/api/search?q=${encodeURIComponent(query)}`)
    .subscribe(results => this.results.set(results));
}
```

**Question:** Under repeated calls, what race and lifetime problems can occur, and how would you model latest-query semantics with RxJS?

- Discuss `switchMap`, empty queries, error/loading state, cancellation, and why query parameters should be encoded or supplied through `HttpParams`.

### Q30.4 [S] (Code) — Nested subscriptions

```typescript
this.route.params.subscribe(params => {
  this.http.get<User>(`/api/users/${params['id']}`).subscribe(user => {
    this.user.set(user);
  });
});
```

**Question:** Flatten the route-to-request dependency and explain how navigation cancellation and subscription lifetime should work.

- Consider `switchMap` and `takeUntilDestroyed()` or a template-owned stream, depending on the chosen design.

### Q30.5 [S] (Code) — Tracking by index

```html
@for (item of items; track $index) {
  <app-item [item]="item" />
}
```

**Question:** When is tracking by index safe, and how can it associate component/DOM state with the wrong item after insertions or reordering?

- Prefer a stable, unique item key when the collection can change identity or order.

### Q30.6 [S] (Code) — Tracking by object identity

```html
@for (item of items; track item) {
  <app-item [item]="item" />
}
```

**Question:** When is identity tracking acceptable, and what changes if the server refreshes the list with new object instances representing the same entities?

- Compare identity with a stable domain key and discuss the cost of unnecessary DOM/component replacement.

### Q30.7 [S] (Code) — Unmanaged subscription

```typescript
ngOnInit() {
  this.data$.subscribe(data => this.data = data);
}
```

**Question:** What determines whether this subscription leaks, and what would you change if the stream is long-lived?

- Prefer `AsyncPipe` when suitable; otherwise consider `takeUntilDestroyed()`. Do not assume every Observable is infinite or that manual subscription is inherently wrong.

### Q30.8 [S] (Code) — Shared HTTP replay

```typescript
this.users$ = this.http.get<User[]>('/api/users').pipe(
  shareReplay(1)
);
```

**Question:** What does this share/replay, and what cache behavior is still unspecified?

- Discuss reference lifetime, refresh/invalidation, errors, ref-count behavior for the installed RxJS version, and the fact that a completed one-shot HTTP response is not the same as an ever-growing live stream.

### Q30.9 [S] (Code) — Subscription in a constructor

```typescript
constructor() {
  this.route.params.subscribe(params => {
    this.load(params['id']);
  });
}
```

**Question:** Is subscribing in a constructor automatically wrong? Explain the actual lifecycle risks and show a design that makes ownership and teardown explicit.

### Q30.10 [S] (Code) — Event-listener cleanup in an effect

```typescript
effect(() => {
  const handler = () => console.log(this.data());
  window.addEventListener('resize', handler);
});
```

**Question:** What happens when the effect reruns or its owner is destroyed, and how would you add cleanup?

- Consider registering the listener once where appropriate, using the effect cleanup callback, and keeping browser-only APIs out of server execution.

- Consider whether an effect is necessary at all, whether the listener is registered repeatedly, and whether browser-only work needs a platform-safe boundary.

### Q30.11 [S] (Code) — Trust bypass

```typescript
this.sanitizer.bypassSecurityTrustHtml(userContent);
```

**Question:** Why is the trust bypass not a sanitizer, and what should happen before any bypass is considered?

- Establish data provenance, use safe template binding and appropriate sanitization, and narrowly review any unavoidable trusted HTML requirement.

### Q30.12 [S] (Code) — Token in local storage

```typescript
localStorage.setItem('token', accessToken);
```

**Question:** What threat model does this choice create, and which alternatives fit different SPA/BFF architectures?

- Consider XSS, token lifetime/scope, HttpOnly cookies, CSRF, refresh handling, and operational constraints; avoid asserting a universal storage answer.

### Q30.13 [S] (Code) — Browser API during SSR

```typescript
ngOnInit() {
  const theme = localStorage.getItem('theme');
}
```

**Question:** Why can this fail on the server, and how would you move browser-specific behavior behind an appropriate boundary?

### Q30.14 [S] (Code) — Nondeterministic hydration output

```html
<div>{{ new Date().toISOString() }}</div>
```

**Question:** Why can server and client render different text, and how would you ensure deterministic initial output?

- Consider serialization, a consistent fixed value, locale/time-zone differences, and deferring client-only updates until after hydration where appropriate.

### Q30.15 [S] (Code) — Mutating an array held by a signal

```typescript
users = signal<User[]>([]);

addUser(user: User) {
  this.users().push(user);
}
```

**Question:** Why does this mutation fail to notify signal consumers, and how would you update the array while preserving the intended state semantics?

```typescript
addUser(user: User) {
  this.users.update(users => [...users, user]);
}
```

### Q30.16 [S] (Code) — Side effect in computed

```typescript
total = computed(() => {
  this.logger.log('calculating');
  return this.items().reduce((sum, item) => sum + item.price, 0);
});
```

**Question:** What makes logging inside a computed potentially misleading, and how would you observe recalculation without relying on side effects in derived state?

- Discuss laziness, memoization, repeated reads, and keeping computed derivations pure.

### Q30.17 [S] (Code) — Duplicated derived state

```typescript
count = signal(0);
double = signal(0);

effect(() => {
  this.double.set(this.count() * 2);
});
```

**Question:** Why is this derived value better represented as a computed signal, and what would justify maintaining an independent writable value instead?

### Q30.18 [S] (Code) — Missing required input

```typescript
@Component({
  selector: 'app-user',
  template: `{{ user().name }}`
})
export class UserComponent {
  user = input<User>();
}
```

**Question:** If the component cannot work without a user, how would you express that contract so Angular can check template usage at build time?

- Consider `input.required<User>()` and distinguish required input checking from runtime validation of the object.

### Q30.19 [S] (Code) — Circular DI

```typescript
@Injectable({ providedIn: 'root' })
export class ServiceA {
  constructor(private b: ServiceB) {}
}

@Injectable({ providedIn: 'root' })
export class ServiceB {
  constructor(private a: ServiceA) {}
}
```

**Question:** Explain why resolving this dependency graph can fail and propose a responsibility-level refactor.

### Q30.20 [S] (Code) — Missing provider

```typescript
@Component({ /* ... */ })
export class MyComponent {
  constructor(private service: MyService) {}
}
// MyService has no provider in the applicable injector hierarchy.
```

**Question:** What failure would you expect, how would you prove which provider scope is missing, and what determines whether the service belongs at root, environment, or component scope?

### Q30.21 [S] (Code) — Guard without server enforcement

```typescript
canActivate(): boolean {
  return this.auth.isLoggedIn();
}
// The API does not independently check authorization.
```

**Question:** What does this guard establish, what does it not establish, and where must permission checks be enforced?

- Discuss client navigation/UX versus server authorization on every protected operation.

---

## 31. Scenario-Based Interviews

These scenarios are intended for 20–40 minute discussions. Ask candidates to clarify assumptions, establish a baseline, explain their diagnosis, compare alternatives, and define verification and rollback criteria. Avoid repeating every topic-level scenario here; these are broader synthesis exercises.

### Q31.1 [S] (Scenario) — Progressive slowdown and memory growth

**Scenario:** A single-page application becomes slower after repeated navigation, and heap usage rises until the tab becomes unstable.

**Question:** Lead an evidence-driven investigation from reproduction through root-cause isolation, mitigation, and regression prevention.

- How would you separate CPU-bound rendering from retained memory, network activity, and layout work?
- Which heap/CPU profiles and navigation scripts would you use, and what evidence confirms a leak rather than normal cache growth?
- How would you verify that the fix improves both responsiveness and memory behavior?

### Q31.2 [S] (Scenario) — Bundle size and first-load performance

**Scenario:** The initial JavaScript bundle grows to several megabytes and public-page performance degrades.

**Question:** Identify the important contributors, prioritize optimizations against real user impact, and propose durable regression controls.

- How would you combine bundle analysis, Core Web Vitals, real-user metrics, route splitting, and dependency review?
- How would you choose the budget and make exceptions auditable?

### Q31.3 [S] (Scenario) — Stale asynchronous results

**Scenario:** A search or filter view sometimes displays stale data after rapid user input and route changes.

**Question:** Trace how requests are triggered, canceled, completed, and committed to state; propose a stream/state model that reflects the intended concurrency semantics.

- How would you test out-of-order responses, cancellation, errors, empty input, and navigation away from the view?
- When would latest-wins be wrong, such as for writes that must complete?

### Q31.4 [S] (Scenario) — Upgrade to Angular v22 during active delivery

**Scenario:** A legacy application must reach Angular v22 while feature work continues and several third-party dependencies are uncertain.

**Question:** Plan a sequence that separates compatibility work from optional modernization, maintains a releasable product, and controls migration risk.

- How would you manage dependency compatibility, automated migrations, tests, and staged rollout?
- Which decisions would be delayed until after the version upgrade is stable?

### Q31.5 [S] (Scenario) — Security audit findings

**Scenario:** A security review finds unsafe HTML trust bypasses, overly exposed tokens, inconsistent authorization assumptions, and missing production telemetry controls.

**Question:** Prioritize findings by exploitability and impact, propose mitigations, and define how the remediations will be verified.

- Separate immediate containment from architectural remediation.
- Explain how you would validate fixes without logging secrets or sensitive user data.

### Q31.6 [S] (Scenario) — Intermittent SSR hydration failure

**Scenario:** Only some production users experience hydration warnings or lost early interactions on SSR-rendered routes.

**Question:** Build a diagnosis strategy that accounts for nondeterministic output, caching, browser differences, incremental hydration boundaries, and deployment version skew.

- Identify the data needed to reproduce safely and the tests required before rollout.

### Q31.7 [S] (Scenario) — State and reactive complexity

**Scenario:** State is duplicated across components, services, RxJS subjects, and a global store; fixes to one view cause regressions elsewhere.

**Question:** Re-establish source-of-truth ownership, choose appropriate reactive abstractions, and migrate the feature in testable slices.

- Which state belongs in the URL, form, local component, feature layer, shared store, or server cache?
- How would you prove that duplication and coupling have decreased?

### Q31.8 [S–L] (Scenario) — Design-system adoption

**Scenario:** Multiple teams duplicate UI components, while an existing shared design system is considered too rigid.

**Question:** Determine whether the problem is missing capabilities, poor discoverability, contribution friction, or inappropriate governance, and propose a sustainable adoption plan.

- Define accessibility, theming, versioning, documentation, and contribution expectations.
- Explain when divergence is warranted and when a shared abstraction should not be created.

### Q31.9 [S–L] (Scenario) — Escaped production defects

**Scenario:** The test suite passes, but production defects continue to escape and the team responds by adding more unit tests indiscriminately.

**Question:** Diagnose gaps in test fidelity, contracts, observability, release strategy, and risk coverage, then propose targeted changes.

- Which critical journeys deserve integration or end-to-end coverage?
- How would you track escape rate, time to detect, test flakiness, release health, and remediation effectiveness?

### Q31.10 [L] (Scenario) — Multi-team workspace boundaries

**Scenario:** Teams share one workspace, changes have unpredictable blast radius, and shared libraries depend on feature internals.

**Question:** Design boundaries, ownership, compatibility rules, CI enforcement, and a migration path that improves independence without creating a central approval bottleneck.

- Compare modular monolith, internal libraries, and micro-frontends against the actual deployment and team constraints.
- Define indicators that demonstrate reduced coupling and faster safe change.

### Q31.11 [L] (Scenario) — Full-stack contract evolution

**Scenario:** An Angular frontend and ASP.NET Core API release independently; cached clients occasionally break after backend changes.

**Question:** Design contract generation, compatibility tests, API evolution, asset caching, deployment sequencing, and deprecation strategy.

- Explain how you will detect drift before production and identify clients still using deprecated contracts.

### Q31.12 [L] (Scenario) — Authentication redesign

**Scenario:** A security policy rules out storing long-lived tokens in browser-accessible storage, but an existing SPA uses a direct token flow.

**Question:** Compare a BFF/cookie architecture with feasible alternatives and plan a migration that preserves security, usability, and service availability.

- Address CSRF and XSS, cookie settings, session rotation, CORS/topology, logout, and observability.

### Q31.13 [L] (Scenario) — Mixed SSR, prerendering, and CSR

**Scenario:** A product contains public content, personalized dashboards, and frequently changing transactional pages.

**Question:** Choose render and cache policies by route and describe how you will validate SEO, privacy, consistency, latency, and hosting cost.

- Explain which responses may be cached publicly and which must remain user-specific.

### Q31.14 [L] (Scenario) — Modernization decision under uncertainty

**Scenario:** A newly stable or preview Angular API promises less code but requires a broad migration in a stable application.

**Question:** Build a decision record that compares measured benefit, API maturity, ecosystem compatibility, migration risk, rollback options, and opportunity cost.

- Define the pilot, success criteria, exit criteria, and evidence required before platform-wide adoption.

### Q31.15 [A] (Scenario) — Enterprise Angular platform

**Scenario:** Multiple products and teams share frontend capabilities but have different compliance obligations, delivery cadences, traffic profiles, and legacy constraints.

**Question:** Design an enterprise Angular architecture and governance model that balances standardization with autonomy, and explain how you would evolve it over several years.

- What should be standardized for security, compatibility, telemetry, accessibility, dependency direction, and upgrade policy?
- What decisions should remain with product teams, and how should exceptions be reviewed and expire?
- How would you measure architecture outcomes through delivery lead time, defect rates, release reliability, performance, upgrade health, and developer friction?
