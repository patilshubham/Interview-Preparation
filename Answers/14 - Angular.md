# Angular (v22) — Interview Question Bank

**Purpose:** A curated, interview-ready question bank covering Angular fundamentals, components, templates, reactivity, dependency injection, routing, forms, rendering, testing, and enterprise architecture for software engineers, senior engineers, technical leads, and software architects. Questions are organized by topic, progress from fundamentals to architect-level reasoning, and include realistic scenario-based questions with structured follow-ups. Main questions are independently understandable; follow-ups explore depth, trade-offs, failure modes, and production implications.

**How to use:** Levels indicate the depth of reasoning expected — [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Questions marked **(Scenario)** describe a realistic engineering situation. Questions marked **(Code)** include a snippet to read and critique. Short alternatives are optional, more conversational ways to open the same topic. This bank focuses on Angular itself; JavaScript/TypeScript, general web platform, and .NET/ASP.NET Core topics have separate banks.

---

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

**Q1.1 [J]** What is Angular, and how does it differ from a UI library like React?

**Q1.2 [J]** What is a component, a directive, a pipe, and a service?

**Q1.3 [J]** What is TypeScript, and why does Angular use it?

**Q1.4 [M]** What is RxJS, what is an Observable, and how does it differ from a Promise?

**Q1.5 [M]** What is the DOM, and how does Angular interact with it?

**Q1.6 [M]** What is the same-origin policy, and what is CORS?

**Q1.7 [S] (Scenario)** You need to explain Angular's opinionated architecture to a developer coming from a different framework.

- **Q1.7.1:** What trade-offs does the opinionated approach make?
- **Q1.7.2:** Which opinions are most likely to feel foreign to them?

**Q1.8 [L] (Scenario)** You are choosing a framework for a new project.

- **Q1.8.1:** What factors matter beyond the framework itself?
- **Q1.8.2:** When would Angular be the right choice versus another framework?

**Q1.9 [J]** What is `bootstrapApplication`, and how does it differ from `platformBrowserDynamic`?

**Q1.10 [J]** What is an application configuration, and what does it provide?

**Q1.11 [J]** What is the Angular CLI, and what commands would you use daily?

**Q1.12 [M]** What is a workspace, and what is a project?

**Q1.13 [M]** What is a standalone component, and why is it the modern default?

**Q1.14 [M]** What is the difference between development and production builds, and what changes?

**Q1.15 [S] (Scenario)** You are structuring a new Angular application.

- **Q1.15.1:** What folders would you create, and what boundaries would you establish?
- **Q1.15.2:** What would you deliberately avoid creating up front?

**Q1.16 [S]** What is `provideRouter`, and what is `provideHttpClient`?

- **Q1.16.1:** How do functional providers differ from older module-based configuration?

**Q1.17 [L] (Scenario)** You are organizing a large Angular application with multiple teams.

- **Q1.17.1:** What boundaries would you define?
- **Q1.17.2:** How would you enforce them?

**Q1.18 [A] (Scenario)** You are designing a workspace for multiple teams.

- **Q1.18.1:** What governance would you apply?
- **Q1.18.2:** How would you balance reuse against team autonomy?

---

## 2. Standalone Components & Templates

**Q2.1 [J]** What is a standalone component, and how does it differ from an NgModule-based component?

**Q2.2 [J]** What is the `imports` array, and what goes in it?

**Q2.3 [M]** What is a selector, and how does component composition work?

**Q2.4 [M]** What are templates and styles, and how do they relate to a component?

**Q2.5 [S] (Scenario)** You need to migrate an NgModule-based component to standalone.

- **Q2.5.1:** What steps are involved?
- **Q2.5.2:** How would you verify behavior is preserved?

**Q2.6 [S]** What are the benefits of standalone components, and what are the trade-offs?

**Q2.7 [S]** How do standalone components use directives and pipes, and what must be imported?

**Q2.8 [J]** What is interpolation? Give an example.

**Q2.9 [J]** What is property binding, and how does it differ from attribute binding?

**Q2.10 [J]** What is event binding, and how does it work?

**Q2.11 [J]** What is two-way binding, and how does `[(ngModel)]` work?

**Q2.12 [M]** What is class binding, and what is style binding?

**Q2.13 [M]** What is a template reference variable, and how would you use one?

**Q2.14 [S]** What is safe navigation, and how does it handle null?

**Q2.15 [S]** What is the difference between property and attribute binding, and when would you use each?

**Q2.16 [S]** How would you bind to a custom component property, and what must the component define?

**Q2.17 [L] (Scenario)** You are establishing template syntax standards for a team.

- **Q2.17.1:** What would you standardize?
- **Q2.17.2:** What would you avoid?

**Q2.18 [A] (Scenario)** You are migrating a large NgModule application to standalone incrementally.

- **Q2.18.1:** How would you sequence the migration?
- **Q2.18.2:** What safety checks would you require at each step?

---

## 3. Built-in Control Flow, Directives & Pipes

**Q3.1 [J]** What is `@if`, and how does it differ from `*ngIf`?

**Q3.2 [J]** What is `@for`, and what is `track`?

**Q3.3 [M]** What is `@switch`, and when would you use it?

**Q3.4 [M]** What is `@let`, and how does it work?

**Q3.5 [S]** Why is a stable `track` expression important in `@for`, and what happens without it?

**Q3.6 [S]** How does `@for` handle empty collections, and what is the `@empty` block?

**Q3.7 [S]** How does `@if` differ from `@switch`, and when would you use each?

**Q3.8 [S] (Scenario)** A list displays the wrong row state after sorting or inserting items.

- **Q3.8.1:** How would you evaluate the `@for track` expression and object identity?
- **Q3.8.2:** What would you change?

**Q3.9 [S]** How would you migrate from `*ngIf` and `*ngFor` to built-in control flow?

**Q3.10 [J]** What is a directive, and how does it differ from a component?

**Q3.11 [M]** What is an attribute directive, and what is a structural directive?

**Q3.12 [M]** What are built-in directives? Give examples.

**Q3.13 [S]** How would you create a custom directive, and what would it do?

**Q3.14 [S]** What is the difference between a directive and a component, and when would you use each?

**Q3.15 [S]** What is directive composition, and when would you use it?

**Q3.16 [S]** What are host bindings and host listeners?

**Q3.17 [J]** What is a pipe? Give examples of built-in pipes.

**Q3.18 [M]** What is a custom pipe, and how would you create one?

**Q3.19 [M]** What is a pure pipe, and what is an impure pipe?

**Q3.20 [S]** Why are pure pipes preferred, and what performance implications exist?

**Q3.21 [S]** When would you use an impure pipe, and what are the risks?

**Q3.22 [S]** How would you test a pipe, and what would you verify?

**Q3.23 [L] (Scenario)** You are establishing standards for control flow, directives, and pipes.

- **Q3.23.1:** What would you standardize, and what would you avoid?
- **Q3.23.2:** How would you enforce the standards?

**Q3.24 [A] (Scenario)** You are governing template syntax across a large application.

- **Q3.24.1:** What rules would you enforce?
- **Q3.24.2:** How would you handle legacy templates that do not meet the standards?

---

## 4. Component Communication & Lifecycle

**Q4.1 [M]** What is a signal input, and how does it differ from `@Input`?

**Q4.2 [M]** What is a required input, and how would you declare one?

**Q4.3 [M]** What is an input transform, and when would you use it?

**Q4.4 [S]** What is an output, and how does it work with signals?

**Q4.5 [S]** What is a model input, and how does two-way component binding work?

**Q4.6 [S]** What is parent-child communication, and what patterns exist?

**Q4.7 [S]** How would you communicate from child to parent, and what would you use?

**Q4.8 [L] (Scenario)** You are designing component communication for a complex feature.

- **Q4.8.1:** When would you use signals, outputs, services, or a store?
- **Q4.8.2:** What would you standardize across the feature?

**Q4.9 [A] (Scenario)** You are establishing component communication standards for a platform.

- **Q4.9.1:** What patterns would you recommend and discourage?
- **Q4.9.2:** How would you keep teams consistent over time?

**Q4.10 [J]** What is `ngOnInit`, and when does it run?

**Q4.11 [J]** What is `ngOnDestroy`, and when does it run?

**Q4.12 [M]** What is `ngOnChanges`, and when would you use it?

**Q4.13 [M]** What is `ngAfterViewInit`, and what is `ngAfterContentInit`?

**Q4.14 [S]** What is the difference between view and content lifecycle hooks, and when would you use each?

**Q4.15 [S]** When should logic run in a lifecycle hook, and what would you avoid?

**Q4.16 [S]** How would you migrate from `ngOnChanges` to signal inputs, and what changes?

**Q4.17 [L] (Scenario)** You are establishing lifecycle standards for a team.

- **Q4.17.1:** What would you standardize?
- **Q4.17.2:** What patterns would you discourage?

---

## 5. Dependency Injection

**Q5.1 [J]** What is dependency injection, and why does Angular use it?

**Q5.2 [J]** What is a service, and how is it provided?

**Q5.3 [M]** What is constructor injection, and what is `inject`?

**Q5.4 [M]** What is a provider, and what are the different types?

**Q5.5 [M]** What is `providedIn: 'root'`, and what does it mean?

**Q5.6 [S]** What is the difference between environment and element injectors, and how do they work?

**Q5.7 [S]** What is an injection token, and when would you use one?

**Q5.8 [S]** What is a factory provider, a value provider, and an existing provider?

**Q5.9 [S]** What is a multi-provider, and when would you use one?

**Q5.10 [S]** What is provider scope, and how does it affect service lifetime?

**Q5.11 [S] (Scenario)** Production reports `NullInjectorError`, but local development works.

- **Q5.11.1:** How would you trace the injector hierarchy and provider configuration?
- **Q5.11.2:** What would you change to prevent this class of error?

**Q5.12 [S] (Scenario)** Two services depend on each other, and Angular reports a circular dependency.

- **Q5.12.1:** How would you redesign their responsibilities?
- **Q5.12.2:** What would you do if the cycle is legitimate?

**Q5.13 [L] (Scenario)** You are designing a DI architecture for a large application.

- **Q5.13.1:** What conventions would you standardize?
- **Q5.13.2:** How would you prevent provider sprawl?

**Q5.14 [A] (Scenario)** You are governing provider configuration across a platform.

- **Q5.14.1:** What would you enforce, and what would you leave local?
- **Q5.14.2:** How would you handle teams that need unusual provider setups?

---

## 6. Signals

**Q6.1 [J]** What is a signal, and how does it work?

**Q6.2 [J]** What is a computed signal, and how does it differ from a signal?

**Q6.3 [J]** What is an effect, and when would you use one?

**Q6.4 [M]** What is a writable signal, and what is a read-only signal?

**Q6.5 [M]** How do you read and update a signal?

**Q6.6 [S]** What is signal dependency tracking, and how does it work?

**Q6.7 [S]** What is computed memoization, and how does invalidation work?

**Q6.8 [S]** What is effect scheduling, and what is effect cleanup?

**Q6.9 [S]** What is `untracked`, and when would you use it?

**Q6.10 [S]** What is `linkedSignal`, and when would you use it?

**Q6.11 [S] (Scenario)** A signal-based component repeatedly triggers an effect and eventually freezes the browser.

- **Q6.11.1:** What would you inspect first?
- **Q6.11.2:** How would you fix it?

**Q6.12 [S] (Scenario)** A computed signal performs expensive work after frequent state changes.

- **Q6.12.1:** How would you inspect its dependencies?
- **Q6.12.2:** How would you reduce recomputation without changing semantics?

**Q6.13 [S]** When is an effect the wrong choice, and what would you use instead?

**Q6.14 [L] (Scenario)** You are designing a signal-based architecture for a complex feature.

- **Q6.14.1:** How would you organize signals, computed values, and effects?
- **Q6.14.2:** What boundaries would you draw around component, feature, and app state?

**Q6.15 [A] (Scenario)** You are establishing signal standards across a platform.

- **Q6.15.1:** What patterns would you standardize, and what would you discourage?
- **Q6.15.2:** How would you handle consistency across teams?

---

## 7. Signals & RxJS Interoperability

**Q7.1 [S]** What is `toSignal`, and how does it work?

**Q7.2 [S]** What is `toObservable`, and when would you use it?

**Q7.3 [S]** When should you use signals for synchronous UI state?

**Q7.4 [S]** When should you use Observables for asynchronous event streams?

**Q7.5 [S]** How would you bridge signals and RxJS, and what would you avoid?

**Q7.6 [L] (Scenario)** You are deciding between signals and RxJS for a new feature.

- **Q7.6.1:** What factors matter?
- **Q7.6.2:** How would you document the decision for the team?

**Q7.7 [A] (Scenario)** You are standardizing reactivity across a large application.

- **Q7.7.1:** Where would you use signals, and where would you use RxJS?
- **Q7.7.2:** How would you migrate legacy reactivity incrementally?

---

## 8. RxJS in Angular

**Q8.1 [M]** What do `map`, `filter`, and `tap` do?

**Q8.2 [M]** What do `switchMap`, `mergeMap`, `concatMap`, and `exhaustMap` do?

**Q8.3 [S]** What is `combineLatest`, and what is `forkJoin`?

**Q8.4 [S]** What is `catchError`, what is `retry`, and what is `finalize`?

**Q8.5 [S]** What is a `Subject`, and what is a `BehaviorSubject`?

**Q8.6 [S]** What is `shareReplay`, and what are its trade-offs?

**Q8.7 [S]** Why are nested subscriptions usually a problem, and how would you avoid them?

**Q8.8 [S] (Scenario)** Search results occasionally show data for an older query after a newer query completes.

- **Q8.8.1:** How would you prevent this race condition?
- **Q8.8.2:** Which operator would you use, and why?

**Q8.9 [S] (Scenario)** An observable cache using `shareReplay` serves stale data and retains memory.

- **Q8.9.1:** How would you redesign cache lifetime and invalidation?
- **Q8.9.2:** What would you measure to confirm the fix?

**Q8.10 [S]** What is a higher-order observable, and how would you choose the right flattening operator?

**Q8.11 [S]** What is a hot observable, and what is a cold observable?

**Q8.12 [S]** What is multicasting, and when would you use it?

**Q8.13 [L] (Scenario)** You are designing an RxJS architecture for a complex application.

- **Q8.13.1:** What conventions would you standardize for streams and operators?
- **Q8.13.2:** How would you keep streams understandable as the app grows?

**Q8.14 [A] (Scenario)** You are governing RxJS usage across a platform.

- **Q8.14.1:** What patterns would you require, recommend, and prohibit?
- **Q8.14.2:** How would you measure adherence?

---

## 9. Subscription Lifecycle

**Q9.1 [S]** What is `AsyncPipe`, and how does it handle unsubscription?

**Q9.2 [S]** What is `takeUntilDestroyed`, and how does it work?

**Q9.3 [S]** What is `DestroyRef`, and when would you use it?

**Q9.4 [S]** How would you avoid memory leaks from subscriptions, and what patterns would you use?

**Q9.5 [S] (Scenario)** An Angular application becomes slower after navigating between the same routes repeatedly.

- **Q9.5.1:** How would you investigate subscriptions, event listeners, and retained component instances?
- **Q9.5.2:** What would you change?

**Q9.6 [L] (Scenario)** You are standardizing subscription management across a codebase.

- **Q9.6.1:** What patterns would you require and what would you discourage?
- **Q9.6.2:** How would you enforce the standard?

**Q9.7 [A] (Scenario)** You need to audit an application for subscription leaks.

- **Q9.7.1:** What tools and techniques would you use?
- **Q9.7.2:** How would you prioritize remediation?

---

## 10. Forms

**Q10.1 [M]** What is a template-driven form, and how does it work?

**Q10.2 [M]** What is a reactive form, and how does it differ?

**Q10.3 [S]** What is a strictly typed reactive form, and why is it important?

**Q10.4 [S]** What is Signal Forms in Angular 22, and how does it differ from reactive forms?

**Q10.5 [S]** What is synchronous validation, and what is asynchronous validation?

**Q10.6 [S]** What is cross-field validation, and how would you implement it?

**Q10.7 [S]** What is a dynamic form, and what is a form array?

**Q10.8 [S]** What is a `ControlValueAccessor`, and when would you implement one?

**Q10.9 [S] (Scenario)** A form has dynamic sections, cross-field validation, and server validation.

- **Q10.9.1:** Would you choose Reactive Forms or Signal Forms, and why?
- **Q10.9.2:** How would you structure the validation and error display?

**Q10.10 [S]** How would you handle server-side validation errors, and what would you display?

**Q10.11 [L] (Scenario)** You are designing a form architecture for a complex application.

- **Q10.11.1:** How would you structure form state and validation?
- **Q10.11.2:** How would you keep forms testable and maintainable?

**Q10.12 [A] (Scenario)** You are standardizing forms across a platform.

- **Q10.12.1:** What would you standardize, and what would you leave local?
- **Q10.12.2:** How would you support teams with unusual form requirements?

---

## 11. Router

**Q11.1 [J]** What is the Angular Router, and how does it work?

**Q11.2 [J]** What is a router outlet, and what is a router link?

**Q11.3 [M]** What is a route parameter, and what is a query parameter?

**Q11.4 [M]** What is a wildcard route, and what is a redirect route?

**Q11.5 [S]** What is a nested route, and what is a child route?

**Q11.6 [S]** What is lazy loading, and how does it work?

**Q11.7 [S]** What is a functional guard, and what is a resolver?

**Q11.8 [S]** What is route data, and what is parameter inheritance?

**Q11.9 [S]** What is a preloading strategy, and when would you use one?

**Q11.10 [S] (Scenario)** A route guard hides unauthorized routes, but the API accepts unauthorized requests.

- **Q11.10.1:** What must change?
- **Q11.10.2:** How would you explain the difference between guards and authorization boundaries to the team?

**Q11.11 [S]** Why is a route guard not an authorization boundary, and where should authorization be enforced?

**Q11.12 [S]** How would you handle route-level code splitting, and what would you measure?

**Q11.13 [L] (Scenario)** You are designing a routing architecture for a large application.

- **Q11.13.1:** How would you organize routes and lazy-loading boundaries?
- **Q11.13.2:** How would you handle cross-cutting concerns like auth and data loading?

**Q11.14 [A] (Scenario)** You are governing route configuration across teams.

- **Q11.14.1:** What standards would you enforce?
- **Q11.14.2:** How would you detect drift?

---

## 12. HTTP & Data Access

**Q12.1 [J]** How do you make an HTTP request in Angular, and what is `HttpClient`?

**Q12.2 [M]** How do you type a request and a response?

**Q12.3 [M]** How do you pass query parameters and headers?

**Q12.4 [M]** How do you handle errors, and what would you do?

**Q12.5 [S]** What is a functional interceptor, and how does it work?

**Q12.6 [S]** How would you add authentication headers, and where would you do it?

**Q12.7 [S]** How would you centralize error handling, and what would you avoid?

**Q12.8 [S]** How do you cancel stale HTTP requests, and what would you use?

**Q12.9 [S]** What is `resource`, and what is `httpResource`?

**Q12.10 [S]** How would you handle loading, error, and empty states, and what patterns would you use?

**Q12.11 [S] (Scenario)** Multiple components duplicate retry, loading, and error logic for HTTP requests.

- **Q12.11.1:** Which concerns belong in interceptors, data services, or components?
- **Q12.11.2:** What would you change first?

**Q12.12 [L] (Scenario)** You are designing a data-access architecture for an Angular application.

- **Q12.12.1:** How would you separate transport, mapping, caching, and UI state?
- **Q12.12.2:** How would you keep the design consistent across features?

**Q12.13 [A] (Scenario)** You are integrating Angular with an ASP.NET Core backend securely.

- **Q12.13.1:** How would you handle authentication, contract generation, and error semantics?
- **Q12.13.2:** What standards would you set across teams?

---

## 13. Change Detection

**Q13.1 [M]** How does change detection work, and what triggers it?

**Q13.2 [M]** What is OnPush, and how does it work?

**Q13.3 [S]** What is the Angular 22 default for OnPush, and what changed?

**Q13.4 [S]** What is signal-driven updates, and how do they work?

**Q13.5 [S]** What is zoneless change detection, and how does it differ from Zone.js?

**Q13.6 [S]** What is legacy Zone.js behavior, and what problems does it solve?

**Q13.7 [S]** What is signal dependency tracking, and how does it affect rendering?

**Q13.8 [S]** What is effect scheduling, and how does it affect rendering?

**Q13.9 [S] (Scenario)** An OnPush component receives an object input whose property is mutated, but the view does not update.

- **Q13.9.1:** How would you diagnose and fix it?
- **Q13.9.2:** What would you do to prevent the pattern recurring?

**Q13.10 [S] (Scenario)** A dashboard with hundreds of widgets has slow interactions.

- **Q13.10.1:** How would you identify whether change detection, rendering, JavaScript, or network work is responsible?
- **Q13.10.2:** What would you change?

**Q13.11 [S]** How would you diagnose stale or excessive rendering, and what tools would you use?

**Q13.12 [L] (Scenario)** You are migrating a Zone.js application to zoneless.

- **Q13.12.1:** How would you find dependencies on implicit change detection?
- **Q13.12.2:** How would you roll out the migration safely?

**Q13.13 [A] (Scenario)** You are designing a change-detection strategy for a large application.

- **Q13.13.1:** What conventions would you standardize?
- **Q13.13.2:** How would you detect and prevent regressions?

---

## 14. Styling & UI Composition

**Q14.1 [M]** What is view encapsulation, and how does it work?

**Q14.2 [M]** What is a global style, and what is a component style?

**Q14.3 [S]** What is a CSS custom property, and how would you use it for theming?

**Q14.4 [S]** How would you organize styles in a large application, and what would you avoid?

**Q14.5 [S]** What is a design system, and how would you integrate one with Angular?

**Q14.6 [L] (Scenario)** You are governing styling across teams.

- **Q14.6.1:** What standards would you enforce, and what would you leave local?
- **Q14.6.2:** How would you keep theming consistent across applications?

**Q14.7 [A] (Scenario)** You are designing a theming architecture for a multi-product platform.

- **Q14.7.1:** How would you handle theming, dark mode, and brand variation?
- **Q14.7.2:** How would you scale the architecture across teams?

---

## 15. Testing

**Q15.1 [M]** What is `TestBed`, and how does it work?

**Q15.2 [M]** What is a component fixture, and how would you use it?

**Q15.3 [S]** How would you test inputs, outputs, and signals?

**Q15.4 [S]** How would you test a service, and what would you mock?

**Q15.5 [S]** What is `HttpClientTestingModule`, and how would you use it?

**Q15.6 [S]** How would you test the router, and what would you verify?

**Q15.7 [S]** What is Vitest, and why is it the default runner for new Angular CLI projects?

**Q15.8 [S]** How would you test behavior rather than implementation details?

**Q15.9 [S]** What is a component harness, and when would you use one?

**Q15.10 [S]** How would you use fake timers, and why would you use them?

**Q15.11 [S]** How would you write deterministic async tests?

**Q15.12 [S]** How would you test SSR and hydration-critical paths?

**Q15.13 [L] (Scenario)** You are designing a testing strategy for an Angular application.

- **Q15.13.1:** What would you test at each level, and what would you leave to end-to-end tests?
- **Q15.13.2:** How would you keep the suite fast and stable?

**Q15.14 [A] (Scenario)** You are governing testing across an Angular platform.

- **Q15.14.1:** What would you require, and what would you recommend?
- **Q15.14.2:** How would you measure quality outcomes?

---

## 16. Application Organization & State

**Q16.1 [S]** What is a feature-based structure, and why would you use it?

**Q16.2 [S]** What is a route-level boundary, and how does it help?

**Q16.3 [S]** What is a shared UI component, and what is a domain-specific component?

**Q16.4 [S]** What is a smart component, and what is a presentational component?

**Q16.5 [S] (Scenario)** A component has 2,000 lines and handles rendering, validation, API calls, state, and analytics.

- **Q16.5.1:** How would you split it without creating unnecessary abstractions?
- **Q16.5.2:** What would you change first?

**Q16.6 [S] (Scenario)** Several unrelated components need the same state.

- **Q16.6.1:** When would you use a signal service, RxJS service, NgRx, or URL state?
- **Q16.6.2:** How would you decide?

**Q16.7 [S]** What is local component state, and when would you use signals?

**Q16.8 [S]** What is shared state in services, and how would you implement it?

**Q16.9 [S]** What is RxJS-based state, and when would you use it?

**Q16.10 [S]** What is NgRx, and when would you use a store?

**Q16.11 [S]** What is server state, and what is client state?

- **Q16.11.1:** How do they differ, and how does the difference drive design?

**Q16.12 [S]** What is immutable update, and what is derived state?

**Q16.13 [S] (Scenario)** A global store contains server responses, form state, modal state, and route state.

- **Q16.13.1:** How would you redefine state ownership?
- **Q16.13.2:** What would you change first?

**Q16.14 [L] (Scenario)** You are organizing a large Angular application across many teams.

- **Q16.14.1:** What boundaries would you define?
- **Q16.14.2:** How would you enforce them?

**Q16.15 [L] (Scenario)** You are designing a state-management architecture for a complex application.

- **Q16.15.1:** Where would you put local, shared, server, and URL state?
- **Q16.15.2:** How would you keep the design understandable as the app grows?

**Q16.16 [A] (Scenario)** You are governing state management and application organization across a platform.

- **Q16.16.1:** What standards would you enforce?
- **Q16.16.2:** How would you handle teams with different preferences?

---

## 17. Rendering & Compilation

**Q17.1 [S]** What is AOT compilation, and why is it used in production?

**Q17.2 [S]** What is template type checking, and what does it catch?

**Q17.3 [S]** What are compiler-generated view instructions, and how do they work?

**Q17.4 [S]** What is tree shaking, and what is dead-code elimination?

**Q17.5 [S]** What is the difference between development and production runtime behavior, and what changes?

**Q17.6 [L] (Scenario)** You are diagnosing a compilation issue.

- **Q17.6.1:** What tools would you use?
- **Q17.6.2:** How would you separate configuration problems from code problems?

**Q17.7 [A] (Scenario)** You are governing build configuration across a platform.

- **Q17.7.1:** What would you standardize?
- **Q17.7.2:** How would you handle teams that need different build configurations?

---

## 18. Performance Optimization

**Q18.1 [S]** What is Angular DevTools, and how would you use it?

**Q18.2 [S]** What is a stable identity with `@for track`, and why does it matter?

**Q18.3 [S]** What is lazy loading, and how does it improve performance?

**Q18.4 [S]** What is `@defer`, and what are loading triggers?

**Q18.5 [S]** What is a pure computation, and how would you optimize it?

**Q18.6 [S]** What is bundle analysis, and what is a performance budget?

**Q18.7 [S]** What is Core Web Vitals, and how would you optimize for them?

**Q18.8 [S]** What is virtual scrolling, and when would you use it?

**Q18.9 [S] (Scenario)** A table renders 50,000 rows and locks the browser.

- **Q18.9.1:** Which rendering and data-loading changes would you consider?
- **Q18.9.2:** How would you verify the improvement?

**Q18.10 [S] (Scenario)** The initial JavaScript bundle is too large.

- **Q18.10.1:** How would you find and reduce the biggest contributors?
- **Q18.10.2:** How would you prevent future regressions?

**Q18.11 [S] (Scenario)** A public page has poor LCP and must remain SEO-friendly.

- **Q18.11.1:** How would you choose among SSR, SSG, lazy loading, `@defer`, and image optimization?
- **Q18.11.2:** What trade-offs would you explain to the team?

**Q18.12 [L] (Scenario)** You are leading a performance optimization effort.

- **Q18.12.1:** How would you measure before and after?
- **Q18.12.2:** How would you prioritize work?

**Q18.13 [A] (Scenario)** You are establishing performance budgets across a platform.

- **Q18.13.1:** What budgets would you set, and how would you enforce them?
- **Q18.13.2:** How would you handle teams that consistently miss them?

---

## 19. Server & Hybrid Rendering

**Q19.1 [S]** What is CSR, what is SSR, what is SSG, and what is hybrid rendering?

**Q19.2 [S]** What is a route-level render mode, and how would you configure one?

**Q19.3 [S]** What is hydration, and how does it work?

**Q19.4 [S]** What is event replay, and why is it important?

**Q19.5 [S]** What is incremental hydration, and how does it work with `@defer`?

**Q19.6 [S]** How would you handle browser-only APIs, and what would you check?

**Q19.7 [S]** What is the transfer cache, and how does it prevent duplicate requests?

**Q19.8 [S] (Scenario)** An SSR page fails only when code accesses `window` or `localStorage`.

- **Q19.8.1:** How would you make the code rendering-safe?
- **Q19.8.2:** How would you test SSR paths?

**Q19.9 [S] (Scenario)** Hydration fails because server and browser output differ.

- **Q19.9.1:** What sources of nondeterministic rendering would you investigate?
- **Q19.9.2:** What would you change?

**Q19.10 [S] (Scenario)** SSR improves first render but doubles some API calls.

- **Q19.10.1:** How would you diagnose and prevent duplicate fetching?
- **Q19.10.2:** What would you change?

**Q19.11 [S] (Scenario)** Different routes need CSR, SSR, and prerendering.

- **Q19.11.1:** How would you choose render modes and caching rules per route?
- **Q19.11.2:** How would you keep the configuration understandable?

**Q19.12 [L] (Scenario)** You are designing a rendering architecture for a public application.

- **Q19.12.1:** How would you choose render modes per route?
- **Q19.12.2:** How would you balance SEO, performance, cost, and complexity?

**Q19.13 [A] (Scenario)** You are governing rendering across a platform.

- **Q19.13.1:** What standards would you set?
- **Q19.13.2:** How would you measure effectiveness?

---

## 20. Security

**Q20.1 [S]** What is Angular sanitization, and how does it work?

**Q20.2 [S]** What are sanitization contexts? Give examples.

**Q20.3 [S]** What is XSS, and how does Angular prevent it?

**Q20.4 [S]** What is `DomSanitizer`, and why are bypass methods dangerous?

**Q20.5 [S]** What is Trusted Types, and how would you use it?

**Q20.6 [S]** What is Content Security Policy, and how would you deploy one?

**Q20.7 [S]** What is XSRF protection, and how does Angular handle it?

**Q20.8 [S]** How would you handle authentication tokens safely, and what would you avoid?

**Q20.9 [S]** What is the difference between route guards and server-side authorization, and where should authorization be enforced?

**Q20.10 [S]** How would you avoid sensitive data in client bundles and storage?

**Q20.11 [S] (Scenario)** Users remain on a protected screen after their server session expires.

- **Q20.11.1:** What client and server behavior should handle this failure?
- **Q20.11.2:** What would you change?

**Q20.12 [S] (Scenario)** Security policy prohibits tokens in browser storage.

- **Q20.12.1:** How would you design authentication using a BFF or secure cookies?
- **Q20.12.2:** How would you migrate existing clients?

**Q20.13 [L] (Scenario)** You are designing a secure Angular application.

- **Q20.13.1:** What controls would you require across templates, HTTP, and storage?
- **Q20.13.2:** How would you verify the design?

**Q20.14 [A] (Scenario)** You are governing security across an Angular platform.

- **Q20.14.1:** What would you enforce, and what would you recommend?
- **Q20.14.2:** How would you handle regulated applications?

---

## 21. Build & Configuration

**Q21.1 [S]** What is esbuild, and how does it relate to Angular's build?

**Q21.2 [S]** What is Vite, and how does it relate to Angular's dev server?

**Q21.3 [S]** What is environment-specific configuration, and how would you manage it?

**Q21.4 [S]** What is a source map, and why is it important?

**Q21.5 [S]** What is a bundle budget, and how would you enforce it?

**Q21.6 [S]** What is browser compatibility, and how would you manage it?

**Q21.7 [S] (Scenario)** A production stack trace is minified and difficult to diagnose.

- **Q21.7.1:** How would you configure source maps and error reporting securely?
- **Q21.7.2:** What would you change in the build pipeline?

**Q21.8 [L] (Scenario)** You are optimizing a build that has grown slow and produced large bundles.

- **Q21.8.1:** What would you measure?
- **Q21.8.2:** What would you change first?

**Q21.9 [A] (Scenario)** You are governing build configuration across a platform.

- **Q21.9.1:** What would you standardize?
- **Q21.9.2:** How would you handle teams that need different configurations?

---

## 22. Error Handling & Troubleshooting

**Q22.1 [S]** What is a global `ErrorHandler`, and how would you implement one?

**Q22.2 [S]** What is HTTP error normalization, and why is it important?

**Q22.3 [S]** What are Angular error codes, and what are extended diagnostics?

**Q22.4 [S]** What is an injector failure, and what is a circular dependency failure?

**Q22.5 [S]** What is a change-detection timing error, and what is a lifecycle timing error?

**Q22.6 [S] (Scenario)** You need to diagnose a memory leak in an Angular application.

- **Q22.6.1:** What tools would you use?
- **Q22.6.2:** What common causes would you check?

**Q22.7 [S] (Scenario)** Production reports `NullInjectorError`, but local development works.

- **Q22.7.1:** How would you trace the injector hierarchy and provider configuration?
- **Q22.7.2:** How would you prevent recurrence?

**Q22.8 [L] (Scenario)** You are establishing error-handling standards for an Angular application.

- **Q22.8.1:** What would you standardize?
- **Q22.8.2:** How would you enforce them?

**Q22.9 [A] (Scenario)** You are building observability into an Angular application.

- **Q22.9.1:** What would you capture client-side, and how would you correlate with backend traces?
- **Q22.9.2:** How would you balance observability against privacy and cost?

---

## 23. Library & Design System Development

**Q23.1 [S]** What is a stable public API, and how would you design one for an Angular library?

**Q23.2 [S]** What is a standalone component library, and how would you package one?

**Q23.3 [S]** What is a secondary entry point, and why would you use one?

**Q23.4 [S]** What is a tree-shakable export, and how would you design one?

**Q23.5 [S]** What is a component test harness, and how would you provide one?

**Q23.6 [S]** What is version compatibility, and how would you manage it?

**Q23.7 [L] (Scenario)** You are designing a design system for multiple applications.

- **Q23.7.1:** How would you balance flexibility against consistency?
- **Q23.7.2:** How would you handle theming, accessibility, and versioning?

**Q23.8 [A] (Scenario)** You are governing a design system across teams.

- **Q23.8.1:** What governance would you put around changes?
- **Q23.8.2:** How would you handle teams that need to diverge?

---

## 24. Upgrade & Migration Strategy

**Q24.1 [S]** What is `ng update`, and how does it work?

**Q24.2 [S]** What is an automated migration, and when would you use one?

**Q24.3 [S]** What is major-version-by-major-version upgrade, and why is it recommended?

**Q24.4 [S]** What is NgModule to standalone migration, and how would you sequence it?

**Q24.5 [S]** What is Zone.js to zoneless migration, and how would you sequence it?

**Q24.6 [S]** What is legacy structural directive migration, and how would you sequence it?

**Q24.7 [S]** What is Reactive Forms to Signal Forms evaluation, and how would you decide?

**Q24.8 [S] (Scenario)** A large NgModule-based application must move to Angular 22 with minimal disruption.

- **Q24.8.1:** What migration sequence and safety checks would you choose?
- **Q24.8.2:** How would you keep shipping features throughout?

**Q24.9 [S] (Scenario)** A Zone.js application must become zoneless.

- **Q24.9.1:** How would you find dependencies on implicit change detection?
- **Q24.9.2:** How would you roll out the migration?

**Q24.10 [L] (Scenario)** You are planning an Angular upgrade for a large application.

- **Q24.10.1:** How would you sequence the phases?
- **Q24.10.2:** How would you measure progress and risk?

**Q24.11 [A] (Scenario)** You are governing framework upgrades across a platform.

- **Q24.11.1:** What would you standardize, and what would you leave to teams?
- **Q24.11.2:** How would you handle long-lived legacy applications?

---

## 25. Production Reliability & Observability

**Q25.1 [S]** What is centralized observability, and how would you implement it?

**Q25.2 [S]** What is error reporting, and what would you capture?

**Q25.3 [S]** What is a client correlation ID, and how does it integrate with backend traces?

**Q25.4 [S]** What is resilient network behavior, and how would you implement it?

**Q25.5 [S]** What is a rollback strategy, and what is a feature-flag strategy?

**Q25.6 [S] (Scenario)** A production stack trace is minified and difficult to diagnose.

- **Q25.6.1:** How would you configure source maps and error reporting securely?
- **Q25.6.2:** How would you verify the setup works before an incident?

**Q25.7 [L] (Scenario)** You are designing for production reliability of an Angular application.

- **Q25.7.1:** What patterns would you standardize?
- **Q25.7.2:** How would you test the design?

**Q25.8 [A] (Scenario)** You are building observability into an Angular platform.

- **Q25.8.1:** What would you capture, and how would you correlate across the stack?
- **Q25.8.2:** How would you balance observability against user privacy?

---

## 26. Reactive & Frontend Architecture

**Q26.1 [S]** What is clear ownership of state, and why does it matter?

**Q26.2 [S]** What is derived state, and why avoid duplicated state?

**Q26.3 [S]** What is cancellation, and how would you handle it?

**Q26.4 [S]** What is retry, and how would you implement it?

**Q26.5 [S]** What is stale-response prevention, and how would you implement it?

**Q26.6 [S]** What are signal, RxJS, and store boundaries, and how would you define them?

**Q26.7 [S] (Scenario)** A reactive feature mixes signals, RxJS, and a store inconsistently.

- **Q26.7.1:** How would you define boundaries between them?
- **Q26.7.2:** What would you change first?

**Q26.8 [L] (Scenario)** You are designing a reactive architecture for a complex feature.

- **Q26.8.1:** How would you decide what goes in signals versus streams?
- **Q26.8.2:** How would you keep the design consistent?

**Q26.9 [A] (Scenario)** You are governing reactivity across an Angular platform.

- **Q26.9.1:** What would you standardize?
- **Q26.9.2:** How would you measure adoption and quality?

---

## 27. Enterprise Angular Architecture

**Q27.1 [S]** What is a workspace, and what is a monorepo?

**Q27.2 [S]** What is an internal library, and what is a design system?

**Q27.3 [S]** What is a dependency constraint, and what is an architecture test?

**Q27.4 [S]** What is a shared platform capability, and how would you avoid global coupling?

**Q27.5 [S]** What is a feature boundary, and what is a bounded context in the frontend?

**Q27.6 [S]** What is route-level composition, and how does it work?

**Q27.7 [S]** What is dependency direction, and how would you enforce it?

**Q27.8 [S]** What is a modular monolith, and what is a micro-frontend?

- **Q27.8.1:** What are the trade-offs of each?

**Q27.9 [S] (Scenario)** A proposed micro-frontend architecture would let teams deploy independently but duplicates Angular and design-system code.

- **Q27.9.1:** How would you evaluate the trade-off?
- **Q27.9.2:** What would you recommend?

**Q27.10 [S] (Scenario)** Several teams share one Angular workspace and frequently break each other.

- **Q27.10.1:** How would you define feature, library, and dependency boundaries?
- **Q27.10.2:** What would you change?

**Q27.11 [L] (Scenario)** You are designing a frontend architecture across multiple products.

- **Q27.11.1:** How would you structure workspaces, libraries, and shared code?
- **Q27.11.2:** How would you balance reuse against team autonomy?

**Q27.12 [L] (Scenario)** You are designing an enterprise Angular architecture.

- **Q27.12.1:** What boundaries, libraries, and capabilities would you standardize?
- **Q27.12.2:** How would you sequence adoption?

**Q27.13 [A] (Scenario)** You are governing enterprise Angular architecture.

- **Q27.13.1:** What governance would you put in place?
- **Q27.13.2:** How would you measure whether the architecture is succeeding?

---

## 28. ASP.NET Core Integration

**Q28.1 [S]** What is an OpenAPI-generated TypeScript client, and how would you generate one?

**Q28.2 [S]** What is contract versioning, and what is compatibility?

**Q28.3 [S]** What is Problem Details, and how would you handle it in Angular?

**Q28.4 [S]** What are OIDC, BFF, cookie authentication, and token authentication in this context?

**Q28.5 [S]** What are CORS, XSRF, and deployment topology in full-stack integration?

**Q28.6 [S] (Scenario)** An Angular frontend and ASP.NET Core API evolve at different speeds.

- **Q28.6.1:** How would you manage generated clients, contract compatibility, and deployments?
- **Q28.6.2:** How would you detect drift early?

**Q28.7 [L] (Scenario)** You are integrating Angular with an ASP.NET Core backend.

- **Q28.7.1:** How would you handle authentication, contracts, and deployment topology?
- **Q28.7.2:** What would you standardize across teams?

**Q28.8 [A] (Scenario)** You are governing full-stack integration across many teams.

- **Q28.8.1:** What contracts, tooling, and processes would you standardize?
- **Q28.8.2:** How would you handle teams with different stacks?

---

## 29. Deployment, Governance & Feature Evaluation

**Q29.1 [S]** What is a CDN, and what is a cache-control strategy?

**Q29.2 [S]** What is runtime configuration, and what is build-time configuration?

**Q29.3 [S]** What is source-map security, and how would you handle production debugging?

**Q29.4 [S]** What is observability, release health, and performance monitoring?

**Q29.5 [S]** What is a performance budget, and what is a bundle budget?

**Q29.6 [S]** What is a security standard, and what is an accessibility standard?

**Q29.7 [S]** What is a testing pyramid, and what is a CI quality gate?

**Q29.8 [S]** What is an architecture decision record, and what is a documented trade-off?

**Q29.9 [S]** What is an incremental upgrade, and how would you plan one?

**Q29.10 [S]** What is a strangler migration, and when would you use it?

**Q29.11 [S]** What is standalone migration, signals migration, zoneless migration, and modern build migration?

**Q29.12 [S]** What is risk-based adoption, and how would you evaluate risk?

**Q29.13 [S]** What is a stable API, a developer-preview API, and an experimental API?

**Q29.14 [S]** What is adoption risk, and what is migration cost?

**Q29.15 [S]** What is framework abstraction, and what are browser-native APIs?

**Q29.16 [S] (Scenario)** A team wants to adopt a developer-preview Angular API in a critical application.

- **Q29.16.1:** How would you evaluate the decision?
- **Q29.16.2:** What would you recommend?

**Q29.17 [S] (Scenario)** A new Angular feature could simplify the codebase but requires changing a stable production architecture.

- **Q29.17.1:** What evidence would justify adoption?
- **Q29.17.2:** How would you sequence the adoption?

**Q29.18 [L] (Scenario)** You are planning a modernization strategy for a large Angular application.

- **Q29.18.1:** How would you sequence the phases?
- **Q29.18.2:** How would you measure progress and risk?

**Q29.19 [L] (Scenario)** Different teams make inconsistent architecture decisions.

- **Q29.19.1:** How would you establish governance without blocking delivery?
- **Q29.19.2:** What would you standardize, and what would you leave local?

**Q29.20 [A] (Scenario)** You are governing architecture across an enterprise Angular platform.

- **Q29.20.1:** What governance would you put in place?
- **Q29.20.2:** How would you measure its effectiveness?

---

## 30. Code Reading & Debugging

For each snippet: state what the code does, identify what is wrong or risky, and propose the fix.

**Q30.1 [S] (Code)** What is wrong with this component?

```typescript
@Component({ changeDetection: ChangeDetectionStrategy.OnPush })
export class UserComponent {
    @Input() user!: User;
    updateName() {
        this.user.name = "New";
    }
}
```

- **Q30.1.1:** Why does the view not update?

**Q30.2 [S] (Code)** What is wrong with this effect?

```typescript
effect(() => {
    this.count.set(this.count() + 1);
});
```

- **Q30.2.1:** What pattern should replace it?

**Q30.3 [S] (Code)** What race condition does this code allow?

```typescript
search(query: string) {
    this.http.get(`/api/search?q=${query}`).subscribe(results => {
        this.results.set(results);
    });
}
```

- **Q30.3.1:** Which operator would you use instead?

**Q30.4 [S] (Code)** What is wrong with this subscription pattern?

```typescript
this.route.params.subscribe(params => {
    this.http.get(`/api/users/${params.id}`).subscribe(user => {
        this.user.set(user);
    });
});
```

- **Q30.4.1:** How would you flatten the streams?

**Q30.5 [S] (Code)** What is wrong with this `@for` loop?

```html
@for (item of items; track $index) {
    <app-item [item]="item" />
}
```

- **Q30.5.1:** What should the `track` expression be?

**Q30.6 [S] (Code)** What is wrong with this `@for` loop?

```html
@for (item of items; track item) {
    <app-item [item]="item" />
}
```

- **Q30.6.1:** When is this acceptable, and when is it not?

**Q30.7 [S] (Code)** What is wrong with this subscription?

```typescript
ngOnInit() {
    this.data$.subscribe(data => this.data = data);
}
```

- **Q30.7.1:** What would you change?

**Q30.8 [S] (Code)** What is wrong with this cache?

```typescript
this.users$ = this.http.get<User[]>("/api/users").pipe(
    shareReplay(1)
);
```

- **Q30.8.1:** What are the memory and staleness implications?

**Q30.9 [S] (Code)** What is wrong with this lifecycle code?

```typescript
constructor() {
    this.route.params.subscribe(params => {
        this.load(params.id);
    });
}
```

- **Q30.9.1:** How would you fix the subscription lifetime?

**Q30.10 [S] (Code)** What is wrong with this effect?

```typescript
effect(() => {
    const handler = () => console.log(this.data());
    window.addEventListener("resize", handler);
});
```

- **Q30.10.1:** How would you add cleanup?

**Q30.11 [S] (Code)** What is wrong with this HTML bypass?

```typescript
this.sanitizer.bypassSecurityTrustHtml(userContent);
```

- **Q30.11.1:** What risk does this introduce?

**Q30.12 [S] (Code)** What is wrong with this token storage?

```typescript
localStorage.setItem("token", accessToken);
```

- **Q30.12.1:** What alternatives would you consider?

**Q30.13 [S] (Code)** What is wrong with this SSR code?

```typescript
ngOnInit() {
    const theme = localStorage.getItem("theme");
}
```

- **Q30.13.1:** How would you make it rendering-safe?

**Q30.14 [S] (Code)** Why does this cause a hydration mismatch?

```html
<div>{{ new Date().toISOString() }}</div>
```

- **Q30.14.1:** How would you make it deterministic?

**Q30.15 [S] (Code)** What is wrong with this signal mutation?

```typescript
users = signal<User[]>([]);
addUser(user: User) {
    this.users().push(user);
}
```

- **Q30.15.1:** How would you update the signal correctly?

**Q30.16 [S] (Code)** What is wrong with this computed?

```typescript
total = computed(() => {
    this.logger.log("calculating");
    return this.items().reduce((a, b) => a + b.price, 0);
});
```

- **Q30.16.1:** Why is side-effecting a computed problematic?

**Q30.17 [S] (Code)** What is wrong with this effect?

```typescript
count = signal(0);
double = signal(0);
effect(() => {
    this.double.set(this.count() * 2);
});
```

- **Q30.17.1:** What should replace the effect?

**Q30.18 [S] (Code)** What is wrong with this input?

```typescript
@Input() user!: User;
```

- **Q30.18.1:** What would you change to catch missing inputs at compile time?

**Q30.19 [S] (Code)** What is wrong with this DI setup?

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

- **Q30.19.1:** How would you break the cycle?

**Q30.20 [S] (Code)** What is wrong with this component?

```typescript
@Component({ /* ... */ })
export class MyComponent {
    constructor(private service: MyService) {}
}
// MyService not provided anywhere
```

- **Q30.20.1:** What error would occur at runtime?

**Q30.21 [S] (Code)** What is wrong with this guard usage?

```typescript
canActivate(): boolean {
    return this.auth.isLoggedIn();
}
// API does not check authorization
```

- **Q30.21.1:** What security assumption is wrong?

---

## 31. Scenario-Based Interviews

Long-form scenarios for a 20–40 minute interview conversation. Each opens with a realistic situation; follow-ups explore diagnosis, trade-offs, and prevention.

**Q31.1 [S] (Scenario)** An Angular application becomes progressively slower as the user navigates and interacts.

*Short alternative (optional):* "Tell me how you've chased down a slow Angular application."

- **Q31.1.1:** How would you diagnose?
- **Q31.1.2:** What would you measure?
- **Q31.1.3:** What would you fix first?

**Q31.2 [S] (Scenario)** Memory grows steadily in an Angular SPA until the tab crashes.

- **Q31.2.1:** How would you diagnose?
- **Q31.2.2:** What tools would you use?
- **Q31.2.3:** What would you fix, and how would you prevent recurrence?

**Q31.3 [S] (Scenario)** The production bundle grows to several megabytes, and first-load performance degrades.

- **Q31.3.1:** How would you analyze the bundle?
- **Q31.3.2:** What would you change?
- **Q31.3.3:** How would you prevent regression?

**Q31.4 [S] (Scenario)** A search feature occasionally shows results from outdated requests.

- **Q31.4.1:** How would you investigate?
- **Q31.4.2:** What would you fix?
- **Q31.4.3:** How would you test the fix?

**Q31.5 [S] (Scenario)** A legacy Angular application must upgrade to v22 while features continue shipping.

- **Q31.5.1:** How would you plan the upgrade?
- **Q31.5.2:** What would you migrate first?
- **Q31.5.3:** How would you measure progress?

**Q31.6 [S] (Scenario)** A security audit finds issues in an Angular application.

- **Q31.6.1:** How would you prioritize?
- **Q31.6.2:** What would you fix first?
- **Q31.6.3:** How would you verify the fixes?

**Q31.7 [S] (Scenario)** SSR hydration fails intermittently in production.

- **Q31.7.1:** How would you diagnose?
- **Q31.7.2:** What would you change?
- **Q31.7.3:** How would you test?

**Q31.8 [S] (Scenario)** State is scattered across services, components, and a global store, and behavior is unpredictable.

- **Q31.8.1:** How would you reorganize?
- **Q31.8.2:** What would you change?
- **Q31.8.3:** How would you prevent recurrence?

**Q31.9 [S] (Scenario)** Multiple teams duplicate UI components instead of sharing a design system.

- **Q31.9.1:** How would you consolidate?
- **Q31.9.2:** What would you provide?
- **Q31.9.3:** How would you govern the design system?

**Q31.10 [S] (Scenario)** A performance budget is exceeded, and the team is unsure where to start.

- **Q31.10.1:** How would you identify the cause?
- **Q31.10.2:** What would you optimize?
- **Q31.10.3:** How would you prevent regression?

**Q31.11 [S] (Scenario)** A dependency blocks an Angular upgrade.

- **Q31.11.1:** How would you assess?
- **Q31.11.2:** What alternatives would you evaluate?
- **Q31.11.3:** How would you plan the upgrade?

**Q31.12 [S] (Scenario)** A Zone.js application must become zoneless.

- **Q31.12.1:** How would you find dependencies on implicit change detection?
- **Q31.12.2:** What would you change?
- **Q31.12.3:** How would you test the migration?

**Q31.13 [S] (Scenario)** Frontend and backend types drift out of sync.

- **Q31.13.1:** How would you detect the drift?
- **Q31.13.2:** What would you change?
- **Q31.13.3:** How would you prevent recurrence?

**Q31.14 [S] (Scenario)** Tokens are stored insecurely in the browser.

- **Q31.14.1:** How would you migrate?
- **Q31.14.2:** What would you change?
- **Q31.14.3:** How would you verify the improvement?

**Q31.15 [S] (Scenario)** Tests pass, but production defects escape.

- **Q31.15.1:** How would you investigate?
- **Q31.15.2:** What would you change?
- **Q31.15.3:** How would you measure improvement?

**Q31.16 [L] (Scenario)** A large NgModule-based application must move to Angular 22 with minimal disruption.

- **Q31.16.1:** What migration sequence and safety checks would you choose?
- **Q31.16.2:** How would you sequence delivery of features and migrations?
- **Q31.16.3:** How would you handle setbacks?

**Q31.17 [L] (Scenario)** Several teams share one Angular workspace and frequently break each other.

- **Q31.17.1:** How would you define feature, library, and dependency boundaries?
- **Q31.17.2:** What would you change?
- **Q31.17.3:** How would you measure whether the boundaries are working?

**Q31.18 [L] (Scenario)** A proposed micro-frontend architecture would let teams deploy independently but duplicates Angular and design-system code.

- **Q31.18.1:** How would you evaluate the trade-off?
- **Q31.18.2:** What would you recommend?
- **Q31.18.3:** How would you sequence the change if the recommendation differs from the proposal?

**Q31.19 [L] (Scenario)** An Angular frontend and ASP.NET Core API evolve at different speeds.

- **Q31.19.1:** How would you manage generated clients, contract compatibility, and deployments?
- **Q31.19.2:** What would you change?
- **Q31.19.3:** How would you prevent coupling between the two release cycles?

**Q31.20 [L] (Scenario)** Security policy prohibits tokens in browser storage.

- **Q31.20.1:** How would you design authentication using a BFF or secure cookies?
- **Q31.20.2:** What would you change?
- **Q31.20.3:** How would you migrate clients without disrupting users?

**Q31.21 [L] (Scenario)** A global store contains server responses, form state, modal state, and route state.

- **Q31.21.1:** How would you redefine state ownership?
- **Q31.21.2:** What would you change?
- **Q31.21.3:** How would you prevent future state sprawl?

**Q31.22 [L] (Scenario)** Different routes need CSR, SSR, and prerendering.

- **Q31.22.1:** How would you choose render modes and caching rules per route?
- **Q31.22.2:** What would you change?
- **Q31.22.3:** How would you measure the impact?

**Q31.23 [L] (Scenario)** A new Angular feature could simplify the codebase but requires changing a stable production architecture.

- **Q31.23.1:** What evidence would justify adoption?
- **Q31.23.2:** What would you recommend?
- **Q31.23.3:** How would you sequence adoption if approved?

**Q31.24 [A] (Scenario)** You are designing an enterprise Angular architecture across multiple teams, products, and regulatory requirements.

- **Q31.24.1:** What would you standardize, and what would you leave to teams?
- **Q31.24.2:** How would you handle regulated applications?
- **Q31.24.3:** How would you measure whether the architecture is succeeding?
- **Q31.24.4:** How would you evolve the architecture over time without breaking teams?

---

*End of question bank.*