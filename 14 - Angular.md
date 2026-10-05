# Angular (v22) — Complete Interview Questions

Practical questions only. No repetition. Levels: **J** Junior · **M** Mid · **S** Senior · **L** Lead · **A** Architect. Follow-ups indented where they naturally occur in a real interview.

---

## 1. Prerequisites & Platform Fundamentals

- **(J)** What is Angular?
  - How does it differ from a UI library like React?
- **(J)** What is a component?
  - What is a directive?
  - What is a pipe?
  - What is a service?
- **(J)** What is TypeScript?
  - Why does Angular use it?
- **(M)** What is RxJS?
  - What is an Observable?
  - How does it differ from a Promise?
- **(M)** What is the DOM?
  - How does Angular interact with it?
- **(M)** What is the same-origin policy?
  - What is CORS?
- **(S)** How would you explain Angular's opinionated architecture to a developer from a different framework?
  - What trade-offs does it make?
- **(L)** How would you decide between Angular and another framework for a new project?
  - What factors matter?

---

## 2. Angular Application Structure

- **(J)** What is `bootstrapApplication`?
  - How does it differ from `platformBrowserDynamic`?
- **(J)** What is an application configuration?
  - What does it provide?
- **(J)** What is the Angular CLI?
  - What commands would you use daily?
- **(M)** What is a workspace?
  - What is a project?
- **(M)** What is a standalone component?
  - Why is it the modern default?
- **(M)** What is the difference between development and production builds?
  - What changes?
- **(S)** How would you structure a new Angular application?
  - What folders would you create?
- **(S)** What is `provideRouter`?
  - What is `provideHttpClient`?
  - How do functional providers work?
- **(L)** How would you organize a large Angular application?
  - What boundaries would you define?
- **(A)** How would you design a workspace for multiple teams?
  - What governance would you apply?

---

## 3. Standalone Components

- **(J)** What is a standalone component?
  - How does it differ from an NgModule-based component?
- **(J)** What is the `imports` array?
  - What goes in it?
- **(M)** What is a selector?
  - How does component composition work?
- **(M)** What are template and styles?
  - How do they relate to the component?
- **(S)** How would you migrate an NgModule component to standalone?
  - What steps are involved?
- **(S)** What are the benefits of standalone components?
  - What are the trade-offs?
- **(S)** How do standalone components use directives and pipes?
  - What must be imported?
- **(L)** How would you standardize standalone component usage across a team?
- **(A)** How would you migrate a large NgModule application to standalone incrementally?

---

## 4. Template Syntax

- **(J)** What is interpolation?
  - Give an example.
- **(J)** What is property binding?
  - How does it differ from attribute binding?
- **(J)** What is event binding?
  - How does it work?
- **(J)** What is two-way binding?
  - How does `[(ngModel)]` work?
- **(M)** What is class binding?
  - What is style binding?
- **(M)** What is a template reference variable?
  - How would you use one?
- **(S)** What is safe navigation?
  - How does it handle null?
- **(S)** What is null handling in templates?
  - How would you avoid errors?
- **(S)** What is the difference between property and attribute binding?
  - When would you use each?
- **(S)** How would you bind to a custom component property?
  - What must the component define?
- **(L)** What template syntax standards would you establish?
  - What would you avoid?

---

## 5. Built-in Control Flow

- **(J)** What is `@if`?
  - How does it differ from `*ngIf`?
- **(J)** What is `@for`?
  - What is `track`?
- **(M)** What is `@switch`?
  - When would you use it?
- **(M)** What is `@let`?
  - How does it work?
- **(S)** Why is a stable `track` expression important in `@for`?
  - What happens without it?
- **(S)** How does `@for` handle empty collections?
  - What is the `@empty` block?
- **(S)** How does `@if` differ from `@switch`?
  - When would you use each?
- **(S)** A list displays the wrong row state after sorting or inserting items.
  - How would you evaluate the `@for track` expression and object identity?
- **(S)** How would you migrate from `*ngIf` and `*ngFor` to built-in control flow?
- **(L)** What control flow standards would you establish?
- **(A)** How would you govern template syntax across an application?

---

## 6. Directives

- **(J)** What is a directive?
  - How does it differ from a component?
- **(M)** What is an attribute directive?
  - What is a structural directive?
- **(M)** What are built-in directives?
  - Give examples.
- **(S)** How would you create a custom directive?
  - What would it do?
- **(S)** What is the difference between a directive and a component?
  - When would you use each?
- **(S)** What is directive composition?
  - When would you use it?
- **(S)** What are host bindings?
  - What are host listeners?
- **(L)** How would you design a reusable directive?
  - What API would you expose?

---

## 7. Pipes

- **(J)** What is a pipe?
  - Give examples of built-in pipes.
- **(M)** What is a custom pipe?
  - How would you create one?
- **(M)** What is a pure pipe?
  - What is an impure pipe?
- **(S)** Why are pure pipes preferred?
  - What performance implications exist?
- **(S)** When would you use an impure pipe?
  - What are the risks?
- **(S)** How would you test a pipe?
  - What would you verify?
- **(L)** What pipe standards would you establish?
  - What would you avoid?

---

## 8. Component Communication

- **(M)** What is a signal input?
  - How does it differ from `@Input`?
- **(M)** What is a required input?
  - How would you declare one?
- **(M)** What is an input transform?
  - When would you use it?
- **(S)** What is an output?
  - How does it work with signals?
- **(S)** What is a model input?
  - How does two-way component binding work?
- **(S)** What is parent-child communication?
  - What patterns exist?
- **(S)** How would you communicate from child to parent?
  - What would you use?
- **(L)** How would you design component communication for a complex feature?
- **(A)** What component communication standards would you establish?

---

## 9. Component Lifecycle

- **(J)** What is `ngOnInit`?
  - When does it run?
- **(J)** What is `ngOnDestroy`?
  - When does it run?
- **(M)** What is `ngOnChanges`?
  - When would you use it?
- **(M)** What is `ngAfterViewInit`?
  - What is `ngAfterContentInit`?
- **(S)** What is the difference between view and content lifecycle hooks?
  - When would you use each?
- **(S)** When should logic run in a lifecycle hook?
  - What would you avoid?
- **(S)** How would you migrate from `ngOnChanges` to signal inputs?
  - What changes?
- **(L)** What lifecycle standards would you establish?
  - What would you avoid?

---

## 10. Dependency Injection

- **(J)** What is dependency injection?
  - Why does Angular use it?
- **(J)** What is a service?
  - How is it provided?
- **(M)** What is constructor injection?
  - What is `inject`?
- **(M)** What is a provider?
  - What are the different types?
- **(M)** What is `providedIn: 'root'`?
  - What does it mean?
- **(S)** What is the difference between environment and element injectors?
  - How do they work?
- **(S)** What is an injection token?
  - When would you use one?
- **(S)** What is a factory provider?
  - What is a value provider?
  - What is an existing provider?
- **(S)** What is a multi-provider?
  - When would you use one?
- **(S)** What is the provider scope?
  - How does it affect service lifetime?
- **(S)** Production reports `NullInjectorError`, but local development works.
  - How would you trace the injector hierarchy and provider configuration?
- **(S)** Two services depend on each other and Angular reports a circular dependency.
  - How would you redesign their responsibilities?
- **(L)** How would you design a DI architecture for a large application?
- **(A)** How would you govern provider configuration across a platform?

---

## 11. Signals

- **(J)** What is a signal?
  - How does it work?
- **(J)** What is a computed signal?
  - How does it differ from a signal?
- **(J)** What is an effect?
  - When would you use one?
- **(M)** What is a writable signal?
  - What is a read-only signal?
- **(M)** How do you read a signal?
  - How do you update a signal?
- **(S)** What is signal dependency tracking?
  - How does it work?
- **(S)** What is computed memoization?
  - How does invalidation work?
- **(S)** What is effect scheduling?
  - What is effect cleanup?
- **(S)** What is `untracked`?
  - When would you use it?
- **(S)** What is `linkedSignal`?
  - When would you use it?
- **(S)** A signal-based component repeatedly triggers an effect and eventually freezes the browser.
  - What would you inspect first?
- **(S)** A computed signal performs expensive work after frequent state changes.
  - How would you inspect its dependencies and reduce recomputation?
- **(S)** When is an effect the wrong choice?
  - What would you use instead?
- **(L)** How would you design a signal-based architecture?
- **(A)** What signal standards would you establish?

---

## 12. Signals & RxJS Interoperability

- **(S)** What is `toSignal`?
  - How does it work?
- **(S)** What is `toObservable`?
  - When would you use it?
- **(S)** When should you use signals for synchronous UI state?
- **(S)** When should you use Observables for asynchronous event streams?
- **(S)** How would you bridge signals and RxJS?
  - What would you avoid?
- **(L)** How would you decide between signals and RxJS?
  - What factors matter?
- **(A)** How would you standardize reactivity across an application?

---

## 13. RxJS in Angular

- **(M)** What is `map`?
  - What is `filter`?
  - What is `tap`?
- **(M)** What is `switchMap`?
  - What is `mergeMap`?
  - What is `concatMap`?
  - What is `exhaustMap`?
- **(S)** What is `combineLatest`?
  - What is `forkJoin`?
- **(S)** What is `catchError`?
  - What is `retry`?
  - What is `finalize`?
- **(S)** What is a `Subject`?
  - What is a `BehaviorSubject`?
- **(S)** What is `shareReplay`?
  - What are its trade-offs?
- **(S)** Why are nested subscriptions usually a problem?
  - How would you avoid them?
- **(S)** Search results occasionally show data for an older query after a newer query completes.
  - How would you prevent this race condition?
- **(S)** An observable cache using `shareReplay` serves stale data and retains memory.
  - How would you redesign cache lifetime and invalidation?
- **(S)** What is a higher-order observable?
  - How would you choose the right flattening operator?
- **(S)** What is a hot observable?
  - What is a cold observable?
- **(S)** What is multicasting?
  - When would you use it?
- **(L)** How would you design an RxJS architecture for a complex application?
- **(A)** How would you govern RxJS usage across a platform?

---

## 14. Subscription Lifecycle

- **(S)** What is `AsyncPipe`?
  - How does it handle unsubscription?
- **(S)** What is `takeUntilDestroyed`?
  - How does it work?
- **(S)** What is `DestroyRef`?
  - When would you use it?
- **(S)** How would you avoid memory leaks from subscriptions?
  - What patterns would you use?
- **(S)** An Angular application becomes slower after navigating between the same routes repeatedly.
  - How would you investigate subscriptions, event listeners, and retained component instances?
- **(L)** How would you standardize subscription management?
- **(A)** How would you audit an application for subscription leaks?

---

## 15. Forms

- **(M)** What is a template-driven form?
  - How does it work?
- **(M)** What is a reactive form?
  - How does it differ?
- **(S)** What is a strictly typed reactive form?
  - Why is it important?
- **(S)** What is Signal Forms in Angular 22?
  - How does it differ from reactive forms?
- **(S)** What is synchronous validation?
  - What is asynchronous validation?
- **(S)** What is cross-field validation?
  - How would you implement it?
- **(S)** What is a dynamic form?
  - What is a form array?
- **(S)** What is a `ControlValueAccessor`?
  - When would you implement one?
- **(S)** A form has dynamic sections, cross-field validation, and server validation.
  - Would you choose Reactive Forms or Signal Forms, and why?
- **(S)** How would you handle server-side validation errors?
  - What would you display?
- **(L)** How would you design a form architecture for a complex application?
- **(A)** How would you standardize forms across a platform?

---

## 16. Router

- **(J)** What is the Angular Router?
  - How does it work?
- **(J)** What is a router outlet?
  - What is a router link?
- **(M)** What is a route parameter?
  - What is a query parameter?
- **(M)** What is a wildcard route?
  - What is a redirect route?
- **(S)** What is a nested route?
  - What is a child route?
- **(S)** What is lazy loading?
  - How does it work?
- **(S)** What is a functional guard?
  - What is a resolver?
- **(S)** What is route data?
  - What is parameter inheritance?
- **(S)** What is a preloading strategy?
  - When would you use one?
- **(S)** A route guard hides unauthorized routes, but the API accepts unauthorized requests.
  - What must change?
- **(S)** Why is a route guard not an authorization boundary?
  - Where should authorization be enforced?
- **(S)** How would you handle route-level code splitting?
  - What would you measure?
- **(L)** How would you design a routing architecture for a large application?
- **(A)** How would you govern route configuration across teams?

---

## 17. HTTP & Data Access

- **(J)** How do you make an HTTP request?
  - What is `HttpClient`?
- **(M)** How do you type a request?
  - How do you type a response?
- **(M)** How do you pass query parameters?
  - How do you pass headers?
- **(M)** How do you handle errors?
  - What would you do?
- **(S)** What is a functional interceptor?
  - How does it work?
- **(S)** How would you add authentication headers?
  - Where would you do it?
- **(S)** How would you centralize error handling?
  - What would you avoid?
- **(S)** How do you cancel stale HTTP requests?
  - What would you use?
- **(S)** What is `resource`?
  - What is `httpResource`?
- **(S)** How would you handle loading, error, and empty states?
  - What patterns would you use?
- **(S)** Multiple components duplicate retry, loading, and error logic for HTTP requests.
  - Which concerns belong in interceptors, data services, or components?
- **(L)** How would you design a data-access architecture?
- **(A)** How would you integrate Angular with an ASP.NET Core backend securely?

---

## 18. Change Detection

- **(M)** How does change detection work?
  - What triggers it?
- **(M)** What is OnPush?
  - How does it work?
- **(S)** What is the Angular 22 default for OnPush?
  - What changed?
- **(S)** What is signal-driven updates?
  - How do they work?
- **(S)** What is zoneless change detection?
  - How does it differ from Zone.js?
- **(S)** What is legacy Zone.js behavior?
  - What problems does it solve?
- **(S)** What is signal dependency tracking?
  - How does it affect rendering?
- **(S)** What is effect scheduling?
  - How does it affect rendering?
- **(S)** An OnPush component receives an object input whose property is mutated, but the view does not update.
  - How would you diagnose and fix it?
- **(S)** A dashboard with hundreds of widgets has slow interactions.
  - How would you identify whether change detection, rendering, JavaScript, or network work is responsible?
- **(S)** How would you diagnose stale or excessive rendering?
  - What tools would you use?
- **(L)** How would you migrate a Zone.js application to zoneless?
- **(A)** How would you design a change-detection strategy for a large application?

---

## 19. Styling & UI Composition

- **(M)** What is view encapsulation?
  - How does it work?
- **(M)** What is a global style?
  - What is a component style?
- **(S)** What is a CSS custom property?
  - How would you use it for theming?
- **(S)** How would you organize styles in a large application?
  - What would you avoid?
- **(S)** What is a design system?
  - How would you integrate one with Angular?
- **(L)** How would you govern styling across teams?
- **(A)** How would you design a theming architecture?

---

## 20. Testing

- **(M)** What is `TestBed`?
  - How does it work?
- **(M)** What is a component fixture?
  - How would you use it?
- **(S)** How would you test inputs?
  - How would you test outputs?
  - How would you test signals?
- **(S)** How would you test a service?
  - What would you mock?
- **(S)** What is `HttpClientTestingModule`?
  - How would you use it?
- **(S)** How would you test the router?
  - What would you verify?
- **(S)** What is Vitest?
  - Why is it the default runner for new Angular CLI projects?
- **(S)** How would you test behavior rather than implementation details?
- **(S)** What is a component harness?
  - When would you use one?
- **(S)** How would you use fake timers?
  - Why would you use them?
- **(S)** How would you write deterministic async tests?
- **(S)** How would you test SSR and hydration-critical paths?
- **(L)** How would you design a testing strategy for an Angular application?
- **(A)** How would you govern testing across a platform?

---

## 21. Application Organization

- **(S)** What is a feature-based structure?
  - Why would you use it?
- **(S)** What is a route-level boundary?
  - How does it help?
- **(S)** What is a shared UI component?
  - What is a domain-specific component?
- **(S)** What is a smart component?
  - What is a presentational component?
- **(S)** A component has 2,000 lines and handles rendering, validation, API calls, state, and analytics.
  - How would you split it without creating unnecessary abstractions?
- **(S)** Several unrelated components need the same state.
  - When would you use a signal service, RxJS service, NgRx, or URL state?
- **(L)** How would you organize a large Angular application?
- **(A)** How would you govern application organization across teams?

---

## 22. Rendering & Compilation

- **(S)** What is AOT compilation?
  - Why is it used in production?
- **(S)** What is template type checking?
  - What does it catch?
- **(S)** What are compiler-generated view instructions?
  - How do they work?
- **(S)** What is tree shaking?
  - What is dead-code elimination?
- **(S)** What is the difference between development and production runtime behavior?
  - What changes?
- **(L)** How would you diagnose a compilation issue?
  - What tools would you use?
- **(A)** How would you govern build configuration across a platform?

---

## 23. Advanced Change Detection

- **(S)** What is signal dependency tracking?
  - How does it work?
- **(S)** What is computed memoization?
  - How does invalidation work?
- **(S)** What is effect scheduling?
  - What is effect cleanup?
- **(S)** What is `untracked`?
  - When would you use it?
- **(S)** What are zoneless update triggers?
  - How do they work?
- **(S)** How would you diagnose stale or excessive rendering?
  - What would you check?
- **(L)** How would you optimize change detection?
  - What would you measure?
- **(A)** How would you design a rendering strategy for a complex application?

---

## 24. Advanced RxJS Behavior

- **(S)** What is a higher-order observable?
  - How would you choose the right operator?
- **(S)** What is cancellation with `switchMap`?
  - When would you use it?
- **(S)** What is a hot observable?
  - What is a cold observable?
- **(S)** What is multicasting?
  - How does it work?
- **(S)** What is cache invalidation?
  - How would you implement it?
- **(S)** What is an error boundary?
  - How would you implement one with RxJS?
- **(S)** What is stream recovery?
  - How would you implement it?
- **(L)** How would you design a reactive architecture?
- **(A)** How would you govern RxJS usage across a platform?

---

## 25. Performance Optimization

- **(S)** What is Angular DevTools?
  - How would you use it?
- **(S)** What is a stable identity with `@for track`?
  - Why does it matter?
- **(S)** What is lazy loading?
  - How does it improve performance?
- **(S)** What is `@defer`?
  - What are loading triggers?
- **(S)** What is a pure computation?
  - How would you optimize it?
- **(S)** What is bundle analysis?
  - What is a performance budget?
- **(S)** What is Core Web Vitals?
  - How would you optimize for them?
- **(S)** What is virtual scrolling?
  - When would you use it?
- **(S)** A table renders 50,000 rows and locks the browser.
  - Which rendering and data-loading changes would you consider?
- **(S)** The initial JavaScript bundle is too large.
  - How would you find and reduce the biggest contributors?
- **(S)** A public page has poor LCP and must remain SEO-friendly.
  - How would you choose among SSR, SSG, lazy loading, `@defer`, and image optimization?
- **(L)** How would you lead a performance optimization effort?
- **(A)** How would you establish performance budgets across a platform?

---

## 26. Server & Hybrid Rendering

- **(S)** What is CSR?
  - What is SSR?
  - What is SSG?
  - What is hybrid rendering?
- **(S)** What is a route-level render mode?
  - How would you configure one?
- **(S)** What is hydration?
  - How does it work?
- **(S)** What is event replay?
  - Why is it important?
- **(S)** What is incremental hydration?
  - How does it work with `@defer`?
- **(S)** How would you handle browser-only APIs?
  - What would you check?
- **(S)** What is the transfer cache?
  - How does it prevent duplicate requests?
- **(S)** An SSR page fails only when code accesses `window` or `localStorage`.
  - How would you make the code rendering-safe?
- **(S)** Hydration fails because server and browser output differ.
  - What sources of nondeterministic rendering would you investigate?
- **(S)** SSR improves first render but doubles some API calls.
  - How would you diagnose and prevent duplicate fetching?
- **(S)** Different routes need CSR, SSR, and prerendering.
  - How would you choose render modes and caching rules per route?
- **(L)** How would you design a rendering architecture?
- **(A)** How would you balance SEO, performance, infrastructure cost, and complexity?

---

## 27. Security

- **(S)** What is Angular sanitization?
  - How does it work?
- **(S)** What are sanitization contexts?
  - Give examples.
- **(S)** What is XSS?
  - How does Angular prevent it?
- **(S)** What is `DomSanitizer`?
  - Why are bypass methods dangerous?
- **(S)** What is Trusted Types?
  - How would you use it?
- **(S)** What is Content Security Policy?
  - How would you deploy one?
- **(S)** What is XSRF protection?
  - How does Angular handle it?
- **(S)** How would you handle authentication tokens safely?
  - What would you avoid?
- **(S)** What is the difference between route guards and server-side authorization?
  - Where should authorization be enforced?
- **(S)** How would you avoid sensitive data in client bundles and storage?
- **(S)** Users remain on a protected screen after their server session expires.
  - What client and server behavior should handle this failure?
- **(S)** Security policy prohibits tokens in browser storage.
  - How would you design authentication using a BFF or secure cookies?
- **(L)** How would you design a secure Angular application?
- **(A)** How would you govern security across an Angular platform?

---

## 28. Build & Configuration

- **(S)** What is esbuild?
  - How does it relate to Angular's build?
- **(S)** What is Vite?
  - How does it relate to Angular's dev server?
- **(S)** What is environment-specific configuration?
  - How would you manage it?
- **(S)** What is a source map?
  - Why is it important?
- **(S)** What is a bundle budget?
  - How would you enforce it?
- **(S)** What is browser compatibility?
  - How would you manage it?
- **(S)** A production stack trace is minified and difficult to diagnose.
  - How would you configure source maps and error reporting securely?
- **(L)** How would you optimize a build?
  - What would you measure?
- **(A)** How would you govern build configuration across a platform?

---

## 29. Error Handling & Troubleshooting

- **(S)** What is a global `ErrorHandler`?
  - How would you implement one?
- **(S)** What is HTTP error normalization?
  - Why is it important?
- **(S)** What are Angular error codes?
  - What are extended diagnostics?
- **(S)** What is an injector failure?
  - What is a circular dependency failure?
- **(S)** What is a change-detection timing error?
  - What is a lifecycle timing error?
- **(S)** How would you diagnose a memory leak?
  - What tools would you use?
- **(S)** Production reports `NullInjectorError`, but local development works.
  - How would you trace the injector hierarchy and provider configuration?
- **(L)** How would you establish error-handling standards?
- **(A)** How would you build observability into an Angular application?

---

## 30. State Management

- **(S)** What is local component state?
  - When would you use signals?
- **(S)** What is shared state in services?
  - How would you implement it?
- **(S)** What is RxJS-based state?
  - When would you use it?
- **(S)** What is NgRx?
  - When would you use a store?
- **(S)** What is server state?
  - What is client state?
  - How do they differ?
- **(S)** What is immutable update?
  - What is derived state?
- **(S)** A global store contains server responses, form state, modal state, and route state.
  - How would you redefine state ownership?
- **(S)** Several unrelated components need the same state.
  - When would you use a signal service, RxJS service, NgRx, or URL state?
- **(L)** How would you design a state-management architecture?
- **(A)** How would you govern state management across a platform?

---

## 31. Advanced Testing

- **(S)** What is an integration boundary?
  - How would you test it?
- **(S)** What is a test double?
  - When would you use one?
- **(S)** What is a component harness?
  - When would you use one?
- **(S)** What are fake timers?
  - How would you use them?
- **(S)** How would you write deterministic async tests?
- **(S)** What is an end-to-end testing strategy?
  - What would you cover?
- **(S)** How would you test SSR and hydration-critical paths?
- **(S)** What should be unit tested versus integration or end-to-end tested?
- **(L)** How would you design a testing strategy for an Angular application?
- **(A)** How would you govern testing across a platform?

---

## 32. Reactive Architecture

- **(S)** What is clear ownership of state?
  - Why does it matter?
- **(S)** What is derived state?
  - Why avoid duplicated state?
- **(S)** What is cancellation?
  - How would you handle it?
- **(S)** What is retry?
  - How would you implement it?
- **(S)** What is stale-response prevention?
  - How would you implement it?
- **(S)** What are signal, RxJS, and store boundaries?
  - How would you define them?
- **(L)** How would you design a reactive architecture?
- **(A)** How would you govern reactivity across a platform?

---

## 33. Scalable Component & Feature Design

- **(S)** What is a domain-focused feature boundary?
  - How would you define one?
- **(S)** What is a container component?
  - What is a presentational component?
- **(S)** What is a reusable UI component?
  - How would you avoid business coupling?
- **(S)** How would you avoid oversized components?
  - What would you do instead?
- **(S)** How would you avoid a shared-service dumping ground?
  - What would you do instead?
- **(S)** A component has 2,000 lines and handles rendering, validation, API calls, state, and analytics.
  - How would you split it without creating unnecessary abstractions?
- **(L)** How would you design scalable component architecture?
- **(A)** How would you govern component design across teams?

---

## 34. Data-Access Architecture

- **(S)** What is an API client boundary?
  - Why does it matter?
- **(S)** What is mapping transport models to UI or domain models?
  - Why is it important?
- **(S)** What is caching and invalidation strategy?
  - How would you implement it?
- **(S)** What are consistent loading and failure semantics?
  - How would you implement them?
- **(S)** A team places every API response directly into component state.
  - Where would you introduce mapping, caching, and error handling?
- **(L)** How would you design a data-access architecture?
- **(A)** How would you govern data access across a platform?

---

## 35. Performance Engineering

- **(S)** How would you measure with browser and Angular DevTools?
- **(S)** What is change-detection analysis?
  - How would you perform it?
- **(S)** What is signal-graph analysis?
  - How would you perform it?
- **(S)** What are bundle, network, rendering, and memory bottlenecks?
  - How would you identify them?
- **(S)** What is a performance regression budget?
  - How would you enforce it?
- **(S)** A dashboard with hundreds of widgets has slow interactions.
  - How would you identify whether change detection, rendering, JavaScript, or network work is responsible?
- **(L)** How would you lead a performance engineering effort?
- **(A)** How would you establish performance budgets across a platform?

---

## 36. Library & Design System Development

- **(S)** What is a stable public API?
  - How would you design one?
- **(S)** What is a standalone component library?
  - How would you package one?
- **(S)** What is a secondary entry point?
  - Why would you use one?
- **(S)** What is a tree-shakable export?
  - How would you design one?
- **(S)** What is a component test harness?
  - How would you provide one?
- **(S)** What is version compatibility?
  - How would you manage it?
- **(L)** How would you design a design system?
- **(A)** How would you govern a design system across teams?

---

## 37. Upgrade & Migration Strategy

- **(S)** What is `ng update`?
  - How does it work?
- **(S)** What is an automated migration?
  - When would you use one?
- **(S)** What is major-version-by-major-version upgrade?
  - Why is it recommended?
- **(S)** What is NgModule to standalone migration?
  - How would you sequence it?
- **(S)** What is Zone.js to zoneless migration?
  - How would you sequence it?
- **(S)** What is legacy structural directive migration?
  - How would you sequence it?
- **(S)** What is Reactive Forms to Signal Forms evaluation?
  - How would you decide?
- **(S)** A large NgModule-based application must move to Angular 22 with minimal disruption.
  - What migration sequence and safety checks would you choose?
- **(S)** A Zone.js application must become zoneless.
  - How would you find dependencies on implicit change detection and roll out the migration?
- **(L)** How would you plan an Angular upgrade?
- **(A)** How would you govern framework upgrades across a platform?

---

## 38. Production Reliability

- **(S)** What is centralized observability?
  - How would you implement it?
- **(S)** What is error reporting?
  - What would you capture?
- **(S)** What is a client correlation ID?
  - How does it integrate with backend traces?
- **(S)** What is resilient network behavior?
  - How would you implement it?
- **(S)** What is a rollback strategy?
  - What is a feature-flag strategy?
- **(S)** A production stack trace is minified and difficult to diagnose.
  - How would you configure source maps and error reporting securely?
- **(L)** How would you design for production reliability?
- **(A)** How would you build observability into an Angular platform?

---

## 39. Advanced Security Decisions

- **(S)** What is OIDC?
  - What is OAuth 2.0?
- **(S)** How would you choose an authentication flow?
- **(S)** What is a BFF?
  - When would you use one?
- **(S)** What is CSP?
  - How would you roll it out?
- **(S)** What is Trusted Types?
  - How would you roll it out?
- **(S)** What is dependency vulnerability management?
  - How would you implement it?
- **(S)** Security policy prohibits tokens in browser storage.
  - How would you design authentication using a BFF or secure cookies?
- **(L)** How would you design a secure Angular application?
- **(A)** How would you govern security across an Angular platform?

---

## 40. Evaluating Framework Features

- **(S)** What is a stable API?
  - What is a developer-preview API?
  - What is an experimental API?
- **(S)** What is adoption risk?
  - What is migration cost?
- **(S)** What is framework abstraction?
  - What are browser-native APIs?
- **(S)** A team wants to adopt a developer-preview Angular API in a critical application.
  - How would you evaluate the decision?
- **(S)** A new Angular feature could simplify the codebase but requires changing a stable production architecture.
  - What evidence would justify adoption?
- **(L)** How would you evaluate a framework feature?
- **(A)** How would you govern framework feature adoption?

---

## 41. Frontend Architecture

- **(S)** What is a feature boundary?
  - What is a bounded context?
- **(S)** What is route-level composition?
  - How does it work?
- **(S)** What is dependency direction?
  - How would you enforce it?
- **(S)** What is a modular monolith?
  - What is a micro-frontend?
  - What are the trade-offs?
- **(S)** A proposed micro-frontend architecture would let teams deploy independently but duplicates Angular and design-system code.
  - How would you evaluate the trade-off?
- **(L)** How would you design a frontend architecture?
- **(A)** How would you govern frontend architecture across teams?

---

## 42. Rendering Architecture

- **(S)** What is CSR?
  - What is SSR?
  - What is SSG?
  - What is hybrid rendering?
- **(S)** What is a hydration strategy?
  - How would you choose one?
- **(S)** What is a caching strategy?
  - How would you implement it?
- **(S)** What are SEO, Core Web Vitals, infrastructure cost, and complexity trade-offs?
  - How would you balance them?
- **(S)** Different routes need CSR, SSR, and prerendering.
  - How would you choose render modes and caching rules per route?
- **(L)** How would you design a rendering architecture?
- **(A)** How would you govern rendering across a platform?

---

## 43. State & Data Architecture

- **(S)** What is local state?
  - What is shared state?
  - What is server state?
  - What is URL state?
- **(S)** What is signal services?
  - What is RxJS?
  - What is NgRx?
- **(S)** What is cache consistency?
  - What is invalidation?
- **(S)** What is real-time synchronization?
  - What is offline synchronization?
- **(S)** A global store contains server responses, form state, modal state, and route state.
  - How would you redefine state ownership?
- **(L)** How would you design a state and data architecture?
- **(A)** How would you govern state across a platform?

---

## 44. Enterprise Angular Architecture

- **(S)** What is a workspace?
  - What is a monorepo?
- **(S)** What is an internal library?
  - What is a design system?
- **(S)** What is a dependency constraint?
  - What is an architecture test?
- **(S)** What is a shared platform capability?
  - How would you avoid global coupling?
- **(S)** Several teams share one Angular workspace and frequently break each other.
  - How would you define feature, library, and dependency boundaries?
- **(L)** How would you design an enterprise Angular architecture?
- **(A)** How would you govern enterprise Angular architecture?

---

## 45. ASP.NET Core Integration

- **(S)** What is an OpenAPI-generated TypeScript client?
  - How would you generate one?
- **(S)** What is contract versioning?
  - What is compatibility?
- **(S)** What is Problem Details?
  - How would you handle it in Angular?
- **(S)** What is OIDC?
  - What is a BFF?
  - What is cookie authentication?
  - What is token authentication?
- **(S)** What is CORS?
  - What is XSRF?
  - What is deployment topology?
- **(S)** An Angular frontend and ASP.NET Core API evolve at different speeds.
  - How would you manage generated clients, contract compatibility, and deployments?
- **(L)** How would you integrate Angular with an ASP.NET Core backend?
- **(A)** How would you govern full-stack integration across teams?

---

## 46. Deployment & Operations

- **(S)** What is a CDN?
  - What is a cache-control strategy?
- **(S)** What is runtime configuration?
  - What is build-time configuration?
- **(S)** What is source-map security?
  - How would you handle production debugging?
- **(S)** What is observability?
  - What is release health?
  - What is performance monitoring?
- **(S)** A production stack trace is minified and difficult to diagnose.
  - How would you configure source maps and error reporting securely?
- **(L)** How would you design deployment and operations?
- **(A)** How would you govern deployment across a platform?

---

## 47. Modernization Strategy

- **(S)** What is an incremental upgrade?
  - How would you plan one?
- **(S)** What is a strangler migration?
  - When would you use it?
- **(S)** What is standalone migration?
  - What is signals migration?
  - What is zoneless migration?
  - What is modern build migration?
- **(S)** What is risk-based adoption?
  - How would you evaluate risk?
- **(S)** A large NgModule-based application must move to Angular 22 with minimal disruption.
  - What migration sequence and safety checks would you choose?
- **(S)** A Zone.js application must become zoneless.
  - How would you find dependencies on implicit change detection and roll out the migration?
- **(L)** How would you plan a modernization strategy?
- **(A)** How would you govern modernization across a platform?

---

## 48. Architecture Governance

- **(S)** What is a performance budget?
  - What is a bundle budget?
- **(S)** What is a security standard?
  - What is an accessibility standard?
- **(S)** What is a testing pyramid?
  - What is a CI quality gate?
- **(S)** What is an architecture decision record?
  - What is a documented trade-off?
- **(S)** Different teams make inconsistent architecture decisions.
  - How would you establish governance without blocking delivery?
- **(L)** How would you establish architecture governance?
- **(A)** How would you govern architecture across an enterprise?

---

## 49. Scenario-Based Questions — Debugging & Production Issues

**S1. OnPush Mutation Not Updating**
An OnPush component receives an object input whose property is mutated, but the view does not update.
- How would you diagnose and fix it?
- What would you change?

**S2. Effect Freezes Browser**
A signal-based component repeatedly triggers an effect and eventually freezes the browser.
- What would you inspect first?
- How would you fix it?

**S3. Search Race Condition**
Search results occasionally show data for an older query after a newer query completes.
- How would you prevent this race condition?
- What would you change?

**S4. Memory Growth After Navigation**
An Angular application becomes slower after navigating between the same routes repeatedly.
- How would you investigate subscriptions, event listeners, and retained component instances?
- What would you fix?

**S5. NullInjectorError in Production**
Production reports `NullInjectorError`, but local development works.
- How would you trace the injector hierarchy and provider configuration?
- What would you fix?

**S6. Circular Dependency**
Two services depend on each other and Angular reports a circular dependency.
- How would you redesign their responsibilities?
- What would you change?

**S7. Wrong Row State After Sort**
A list displays the wrong row state after sorting or inserting items.
- How would you evaluate the `@for track` expression and object identity?
- What would you fix?

**S8. SSR window/localStorage Failure**
An SSR page fails only when code accesses `window` or `localStorage`.
- How would you make the code rendering-safe?
- What would you change?

**S9. Hydration Mismatch**
Hydration fails because server and browser output differ.
- What sources of nondeterministic rendering would you investigate?
- What would you fix?

**S10. Protected Screen After Session Expiry**
Users remain on a protected screen after their server session expires.
- What client and server behavior should handle this failure?
- What would you change?

**S11. Minified Stack Trace**
A production stack trace is minified and difficult to diagnose.
- How would you configure source maps and error reporting securely?
- What would you change?

---

## 50. Scenario-Based Questions — Design & Implementation

**S12. 2,000-Line Component**
A component has 2,000 lines and handles rendering, validation, API calls, state, and analytics.
- How would you split it without creating unnecessary abstractions?
- What would you change?

**S13. Shared State Choice**
Several unrelated components need the same state.
- When would you use a signal service, RxJS service, NgRx, or URL state?
- What would you choose?

**S14. Dynamic Form Choice**
A form has dynamic sections, cross-field validation, and server validation.
- Would you choose Reactive Forms or Signal Forms, and why?
- What would you change?

**S15. API Response in Component State**
A team places every API response directly into component state.
- Where would you introduce mapping, caching, and error handling?
- What would you change?

**S16. Duplicated HTTP Logic**
Multiple components duplicate retry, loading, and error logic for HTTP requests.
- Which concerns belong in interceptors, data services, or components?
- What would you change?

**S17. Reusable Component Customization**
A reusable component needs parent customization of both markup and behavior.
- Would you use inputs, outputs, content projection, directives, or templates?
- What would you choose?

**S18. Route Guard vs API Authorization**
A route guard hides unauthorized routes, but the API accepts unauthorized requests.
- What must change?
- What would you fix?

**S19. Developer-Preview API**
A team wants to adopt a developer-preview Angular API in a critical application.
- How would you evaluate the decision?
- What would you recommend?

---

## 51. Scenario-Based Questions — Performance & Scalability

**S20. Slow Dashboard**
A dashboard with hundreds of widgets has slow interactions.
- How would you identify whether change detection, rendering, JavaScript, or network work is responsible?
- What would you fix?

**S21. 50,000-Row Table**
A table renders 50,000 rows and locks the browser.
- Which rendering and data-loading changes would you consider?
- What would you change?

**S22. Large Initial Bundle**
The initial JavaScript bundle is too large.
- How would you find and reduce the biggest contributors?
- What would you change?

**S23. Expensive Computed Signal**
A computed signal performs expensive work after frequent state changes.
- How would you inspect its dependencies and reduce recomputation?
- What would you change?

**S24. Stale shareReplay Cache**
An observable cache using `shareReplay` serves stale data and retains memory.
- How would you redesign cache lifetime and invalidation?
- What would you change?

**S25. Poor LCP with SEO**
A public page has poor LCP and must remain SEO-friendly.
- How would you choose among SSR, SSG, lazy loading, `@defer`, and image optimization?
- What would you change?

**S26. Duplicate SSR Fetching**
SSR improves first render but doubles some API calls.
- How would you diagnose and prevent duplicate fetching?
- What would you change?

---

## 52. Scenario-Based Questions — Senior & Architect

**S27. NgModule to Angular 22 Migration**
A large NgModule-based application must move to Angular 22 with minimal disruption.
- What migration sequence and safety checks would you choose?
- What would you do first?

**S28. Zone.js to Zoneless**
A Zone.js application must become zoneless.
- How would you find dependencies on implicit change detection and roll out the migration?
- What would you change?

**S29. Shared Workspace Breakage**
Several teams share one Angular workspace and frequently break each other.
- How would you define feature, library, and dependency boundaries?
- What would you change?

**S30. Micro-Frontend Trade-Off**
A proposed micro-frontend architecture would let teams deploy independently but duplicates Angular and design-system code.
- How would you evaluate the trade-off?
- What would you recommend?

**S31. Frontend/Backend Contract Drift**
An Angular frontend and ASP.NET Core API evolve at different speeds.
- How would you manage generated clients, contract compatibility, and deployments?
- What would you change?

**S32. Tokens in Browser Storage Prohibited**
Security policy prohibits tokens in browser storage.
- How would you design authentication using a BFF or secure cookies?
- What would you change?

**S33. Global Store Bloat**
A global store contains server responses, form state, modal state, and route state.
- How would you redefine state ownership?
- What would you change?

**S34. Mixed Rendering Modes**
Different routes need CSR, SSR, and prerendering.
- How would you choose render modes and caching rules per route?
- What would you change?

**S35. New Feature vs Stable Architecture**
A new Angular feature could simplify the codebase but requires changing a stable production architecture.
- What evidence would justify adoption?
- What would you recommend?

---

## 53. Code Reading & Debugging

Read each snippet. What is wrong, and how would you fix it?

**(S)** OnPush mutation not updating
```typescript
@Component({ changeDetection: ChangeDetectionStrategy.OnPush })
export class UserComponent {
    @Input() user!: User;
    updateName() {
        this.user.name = "New";
    }
}
```

**(S)** Effect infinite loop
```typescript
effect(() => {
    this.count.set(this.count() + 1);
});
```

**(S)** Search race condition
```typescript
search(query: string) {
    this.http.get(`/api/search?q=${query}`).subscribe(results => {
        this.results.set(results);
    });
}
```

**(S)** Nested subscription
```typescript
this.route.params.subscribe(params => {
    this.http.get(`/api/users/${params.id}`).subscribe(user => {
        this.user.set(user);
    });
});
```

**(S)** Missing track
```html
@for (item of items; track $index) {
    <app-item [item]="item" />
}
```

**(S)** Unstable track
```html
@for (item of items; track item) {
    <app-item [item]="item" />
}
```

**(S)** Subscription leak
```typescript
ngOnInit() {
    this.data$.subscribe(data => this.data = data);
}
```

**(S)** shareReplay stale cache
```typescript
this.users$ = this.http.get<User[]>("/api/users").pipe(
    shareReplay(1)
);
```

**(S)** Missing unsubscribe with takeUntilDestroyed
```typescript
constructor() {
    this.route.params.subscribe(params => {
        this.load(params.id);
    });
}
```

**(S)** Memory leak from effect
```typescript
effect(() => {
    const handler = () => console.log(this.data());
    window.addEventListener("resize", handler);
});
```

**(S)** Unsafe DomSanitizer bypass
```typescript
this.sanitizer.bypassSecurityTrustHtml(userContent);
```

**(S)** Token in localStorage
```typescript
localStorage.setItem("token", accessToken);
```

**(S)** No SSR guard
```typescript
ngOnInit() {
    const theme = localStorage.getItem("theme");
}
```

**(S)** Hydration mismatch
```html
<div>{{ new Date().toISOString() }}</div>
```

**(S)** Missing track in @for
```html
@for (user of users; track user.id) {
    <app-user [user]="user" />
}
```

**(S)** Signal mutation
```typescript
users = signal<User[]>([]);
addUser(user: User) {
    this.users().push(user);
}
```

**(S)** Computed with side effect
```typescript
total = computed(() => {
    this.logger.log("calculating");
    return this.items().reduce((a, b) => a + b.price, 0);
});
```

**(S)** Effect for derived state
```typescript
count = signal(0);
double = signal(0);
effect(() => {
    this.double.set(this.count() * 2);
});
```

**(S)** Missing required input
```typescript
@Input() user!: User;
```

**(S)** Circular dependency
```typescript
@Injectable()
export class ServiceA {
    constructor(private b: ServiceB) {}
}
@Injectable()
export class ServiceB {
    constructor(private a: ServiceA) {}
}
```

**(S)** Missing provider
```typescript
@Component({ /* ... */ })
export class MyComponent {
    constructor(private service: MyService) {}
}
// MyService not provided anywhere
```

**(S)** Router guard for authorization
```typescript
canActivate(): boolean {
    return this.auth.isLoggedIn();
}
// API does not check authorization
```

---

## 54. Real-World Scenario Scripts

**S36. The Slow Application**
An Angular application becomes progressively slower.
- How would you diagnose?
- What would you measure?
- What would you fix?

**S37. The Memory Leak**
An Angular application's memory grows until the tab crashes.
- How would you diagnose?
- What tools would you use?
- What would you fix?

**S38. The Bundle Bloat**
The production bundle grows to several megabytes.
- How would you analyze?
- What would you change?
- How would you prevent regression?

**S39. The Race Condition**
A search feature shows results from outdated requests.
- How would you investigate?
- What would you fix?
- How would you test?

**S40. The Migration**
A legacy Angular application must upgrade to v22.
- How would you plan?
- What would you migrate first?
- How would you measure progress?

**S41. The Security Audit**
A security audit finds issues in an Angular application.
- How would you prioritize?
- What would you fix first?
- How would you verify?

**S42. The Hydration Failure**
SSR hydration fails intermittently.
- How would you diagnose?
- What would you change?
- How would you test?

**S43. The State Chaos**
State is scattered across services, components, and a global store.
- How would you reorganize?
- What would you change?
- How would you prevent recurrence?

**S44. The Design System**
Multiple teams duplicate UI components.
- How would you consolidate?
- What would you provide?
- How would you govern?

**S45. The Performance Budget**
A performance budget is exceeded.
- How would you identify the cause?
- What would you optimize?
- How would you prevent regression?

**S46. The Upgrade Blocker**
A dependency blocks an Angular upgrade.
- How would you assess?
- What alternatives would you evaluate?
- How would you plan?

**S47. The Zoneless Migration**
A Zone.js application must become zoneless.
- How would you find dependencies?
- What would you change?
- How would you test?

**S48. The Contract Drift**
Frontend and backend types drift out of sync.
- How would you detect?
- What would you change?
- How would you prevent?

**S49. The Auth Problem**
Tokens are stored insecurely.
- How would you migrate?
- What would you change?
- How would you verify?

**S50. The Testing Gap**
Tests pass but production defects escape.
- How would you investigate?
- What would you change?
- How would you measure improvement?

---