# Angular (v22)

## 1. Prerequisites

- HTML semantics, forms, and accessibility basics
- CSS layout, responsive design, and component styling
- Modern JavaScript
  - ES modules
  - Closures and lexical scope
  - Promises and `async`/`await`
  - Event loop and asynchronous execution
  - Array and object operations
- TypeScript
  - Types, interfaces, and type aliases
  - Classes and access modifiers
  - Generics
  - Union types and type narrowing
  - Decorators
  - Strict null checking
- Browser fundamentals
  - DOM and events
  - HTTP, JSON, and browser storage
  - Same-origin policy and CORS
- RxJS fundamentals
  - Observables, observers, and subscriptions
  - Creation and transformation operators
  - Unsubscription
- Node.js package management and npm scripts

## 2. Beginner

- Angular platform and application structure
  - Angular 22 support baseline
  - Standalone-first application model
  - `bootstrapApplication` and application configuration
  - Components, directives, pipes, and services
- Angular CLI
  - Creating, serving, building, testing, and generating code
  - Workspace and project configuration
  - Development and production builds
- Standalone components
  - Component metadata
  - Templates, styles, and imports
  - Selectors and component composition
- Template syntax
  - Interpolation
  - Property, attribute, class, and style binding
  - Event binding
  - Two-way binding
  - Template reference variables
  - Safe navigation and null handling
- Built-in template control flow
  - `@if`
  - `@for` and `track`
  - `@switch`
  - `@let`
- Directives
  - Attribute and structural behavior
  - Built-in directives
  - Custom directives
- Pipes
  - Built-in pipes
  - Custom pipes
  - Pure pipe behavior
- Component communication
  - Signal-based `input`, `output`, and `model`
  - Required inputs and input transforms
  - Parent-child communication
  - Two-way component binding
- Component lifecycle
  - Initialization, input changes, and destruction
  - View and content lifecycle hooks
- Dependency injection
  - Services and providers
  - Constructor injection and `inject`
  - Root and component-level providers
- Signals fundamentals
  - `signal`
  - `computed`
  - `effect`
  - Reading and updating signal state
- Forms fundamentals
  - Template-driven forms
  - Reactive forms
  - Form state, validation, and error display
- HTTP fundamentals
  - Configuring `HttpClient`
  - Typed requests and responses
  - Query parameters and headers
  - Basic error handling
- Router fundamentals
  - Route configuration and router outlets
  - Navigation and router links
  - Route and query parameters
  - Wildcard and redirect routes

## 3. Intermediate

- Component composition
  - Content projection with `ng-content`
  - View and content queries
  - Host bindings and host listeners
  - Directive composition
  - Dynamic components
- Modern Angular reactivity
  - Writable and read-only signals
  - Derived state with `computed`
  - Appropriate and inappropriate uses of `effect`
  - `linkedSignal`
  - Signal inputs, model inputs, and signal queries
- Signals and RxJS interoperability
  - `toSignal` and `toObservable`
  - Signals for synchronous UI state
  - Observables for asynchronous event streams
- RxJS in Angular
  - `map`, `filter`, and `tap`
  - `switchMap`, `mergeMap`, `concatMap`, and `exhaustMap`
  - `combineLatest` and `forkJoin`
  - `catchError`, `retry`, and `finalize`
  - `Subject` and `BehaviorSubject`
  - `shareReplay` trade-offs
  - Avoiding nested subscriptions
- Subscription lifecycle
  - `AsyncPipe`
  - `takeUntilDestroyed`
  - `DestroyRef`
- Dependency injection hierarchy
  - Environment and element injectors
  - Provider scope and service lifetime
  - Injection tokens
  - Factory, class, value, and existing providers
  - Multi-providers
- Forms
  - Strictly typed reactive forms
  - Signal Forms in Angular 22
  - Synchronous and asynchronous validation
  - Cross-field validation
  - Dynamic forms and form arrays
  - Custom controls with `ControlValueAccessor`
  - Reactive Forms versus Signal Forms
- Router
  - Nested and child routes
  - Lazy-loaded routes and components
  - Functional guards and resolvers
  - Route data and parameter inheritance
  - Preloading strategies
  - Guards as navigation controls, not security boundaries
- HTTP and data access
  - Functional interceptors
  - Authentication headers and centralized error handling
  - Request cancellation and race-condition prevention
  - `resource` and `httpResource`
  - Loading, error, and empty states
- Change detection
  - Component tree checking
  - OnPush as the Angular 22 default
  - Signal-driven updates
  - Zoneless change detection
  - Legacy Zone.js behavior
- Styling and UI composition
  - View encapsulation
  - Global versus component styles
  - CSS custom properties and theming
- Testing
  - Vitest as the default runner for new Angular CLI projects
  - `TestBed` and component fixtures
  - Testing inputs, outputs, signals, and services
  - HTTP testing
  - Router testing
  - Testing behavior rather than implementation details
- Application organization
  - Feature-based structure
  - Route-level boundaries
  - Shared UI versus domain-specific components
  - Smart and presentational component responsibilities

## 4. Advanced

- Angular rendering and compilation
  - AOT compilation
  - Template type checking
  - Compiler-generated view instructions
  - Tree shaking and dead-code elimination
  - Development versus production runtime behavior
- Advanced change detection
  - Signal dependency tracking
  - Computed memoization and invalidation
  - Effect scheduling and cleanup
  - `untracked` reads
  - Zoneless update triggers
  - Diagnosing stale or excessive rendering
- Advanced RxJS behavior
  - Higher-order observable concurrency
  - Cancellation with `switchMap`
  - Hot versus cold observables
  - Multicasting and cache invalidation
  - Error boundaries and stream recovery
- Performance optimization
  - Angular DevTools profiling
  - Stable identity with `@for track`
  - Lazy loading and route-level code splitting
  - `@defer` blocks and loading triggers
  - Pure computation with `computed` or pure pipes
  - Bundle analysis and performance budgets
  - Image and Core Web Vitals optimization
  - Virtual scrolling for large collections
- Server and hybrid rendering
  - CSR, SSR, SSG, and hybrid rendering trade-offs
  - Route-level render modes
  - Hydration
  - Event replay
  - Incremental hydration with `@defer`
  - Browser-only API handling
  - Transfer cache and duplicate request prevention
  - Hydration mismatch diagnosis
- Security
  - Angular sanitization contexts
  - XSS risks and `DomSanitizer` bypass methods
  - Trusted Types and Content Security Policy
  - XSRF protection
  - Safe authentication-token handling
  - Route guards versus server-side authorization
  - Avoiding sensitive data in client bundles and storage
- Build and configuration
  - esbuild and Vite-based tooling
  - Environment-specific configuration
  - Source maps and production diagnostics
  - Bundle budgets
  - Dependency and browser compatibility
- Error handling and troubleshooting
  - Global `ErrorHandler`
  - HTTP error normalization
  - Angular error codes and extended diagnostics
  - Injector and circular-dependency failures
  - Change-detection and lifecycle timing errors
  - Memory-leak diagnosis
- State management
  - Local component state with signals
  - Shared state in services
  - RxJS-based state
  - NgRx or another store for complex application state
  - Server state versus client state
  - Immutable updates and derived state
- Advanced testing
  - Integration boundaries and test doubles
  - Component harnesses
  - Fake timers and deterministic async tests
  - End-to-end testing strategy
  - Testing SSR and hydration-critical paths

## 5. Expert / Senior

- Reactive architecture
  - Clear ownership of state
  - Derived state instead of duplicated state
  - Cancellation, retries, and stale-response prevention
  - Signal, RxJS, and store boundaries
- Scalable component and feature design
  - Domain-focused feature boundaries
  - Container and presentational responsibilities
  - Reusable UI without business coupling
  - Avoiding oversized components and shared-service dumping grounds
- Data-access architecture
  - API client boundaries
  - Mapping transport models to UI or domain models
  - Caching and invalidation strategy
  - Consistent loading and failure semantics
- Performance engineering
  - Measuring with browser and Angular DevTools
  - Change-detection and signal-graph analysis
  - Bundle, network, rendering, and memory bottlenecks
  - Performance regression budgets
- Library and design-system development
  - Stable public APIs
  - Standalone components and providers
  - Secondary entry points and tree-shakable exports
  - Accessibility and component test harnesses
  - Version compatibility and migration support
- Upgrade and migration strategy
  - `ng update` and automated migrations
  - Major-version-by-major-version upgrades
  - NgModule to standalone migration
  - Zone.js to zoneless migration
  - Legacy structural directives to built-in control flow
  - Reactive Forms to Signal Forms evaluation
- Production reliability
  - Centralized observability and error reporting
  - Client correlation IDs and backend trace integration
  - Resilient network behavior
  - Rollback and feature-flag strategy
- Advanced security decisions
  - OIDC/OAuth flow selection
  - BFF versus browser-held tokens
  - CSP and Trusted Types rollout
  - Dependency vulnerability management
- Evaluating framework features
  - Stable versus developer-preview or experimental APIs
  - Adoption risk and migration cost
  - Framework abstraction versus browser-native APIs

## 6. Senior / Architect

- Frontend architecture
  - Feature and bounded-context boundaries
  - Route-level composition
  - Dependency direction between UI, application logic, and data access
  - Modular monolith versus micro-frontend trade-offs
- Rendering architecture
  - CSR, SSR, SSG, and hybrid route selection
  - Hydration and caching strategy
  - SEO, Core Web Vitals, infrastructure cost, and complexity trade-offs
- State and data architecture
  - Local, shared, server, and URL state ownership
  - Signal services versus RxJS versus NgRx
  - Cache consistency and invalidation
  - Real-time and offline synchronization
- Enterprise Angular architecture
  - Workspace and monorepo boundaries
  - Internal libraries and design systems
  - Dependency constraints and architecture tests
  - Shared platform capabilities without global coupling
- ASP.NET Core integration
  - OpenAPI-generated TypeScript clients
  - Contract versioning and compatibility
  - Problem Details error contracts
  - OIDC, BFF, and cookie or token authentication
  - CORS, XSRF, and deployment topology
- Deployment and operations
  - CDN and cache-control strategy
  - Runtime versus build-time configuration
  - Source-map security and production debugging
  - Observability, release health, and performance monitoring
- Modernization strategy
  - Incremental Angular upgrades
  - Strangler migration for legacy frontends
  - Standalone, signals, zoneless, and modern build migration order
  - Risk-based adoption of new Angular APIs
- Architecture governance
  - Performance and bundle budgets
  - Security and accessibility standards
  - Testing pyramid and CI quality gates
  - Architecture decision records and documented trade-offs

## 7. Scenario-Based Interview Questions

### Debugging and Production Issues

- An OnPush component receives an object input whose property is mutated, but the view does not update. How would you diagnose and fix it?
- A signal-based component repeatedly triggers an effect and eventually freezes the browser. What would you inspect first?
- Search results occasionally show data for an older query after a newer query completes. How would you prevent this race condition?
- An Angular application becomes slower after navigating between the same routes repeatedly. How would you investigate subscriptions, event listeners, and retained component instances?
- Production reports `NullInjectorError`, but local development works. How would you trace the injector hierarchy and provider configuration?
- Two services depend on each other and Angular reports a circular dependency. How would you redesign their responsibilities?
- A list displays the wrong row state after sorting or inserting items. How would you evaluate the `@for track` expression and object identity?
- An SSR page fails only when code accesses `window` or `localStorage`. How would you make the code rendering-safe?
- Hydration fails because server and browser output differ. What sources of nondeterministic rendering would you investigate?
- Users remain on a protected screen after their server session expires. What client and server behavior should handle this failure?
- A production stack trace is minified and difficult to diagnose. How would you configure source maps and error reporting securely?

### Design and Implementation Decisions

- A component has 2,000 lines and handles rendering, validation, API calls, state, and analytics. How would you split it without creating unnecessary abstractions?
- Several unrelated components need the same state. When would you use a signal service, RxJS service, NgRx, or URL state?
- A form has dynamic sections, cross-field validation, and server validation. Would you choose Reactive Forms or Signal Forms, and why?
- A team places every API response directly into component state. Where would you introduce mapping, caching, and error handling?
- Multiple components duplicate retry, loading, and error logic for HTTP requests. Which concerns belong in interceptors, data services, or components?
- A reusable component needs parent customization of both markup and behavior. Would you use inputs, outputs, content projection, directives, or templates?
- A route guard hides unauthorized routes, but the API accepts unauthorized requests. What must change?
- A team wants to adopt a developer-preview Angular API in a critical application. How would you evaluate the decision?

### Performance and Scalability

- A dashboard with hundreds of widgets has slow interactions. How would you identify whether change detection, rendering, JavaScript, or network work is responsible?
- A table renders 50,000 rows and locks the browser. Which rendering and data-loading changes would you consider?
- The initial JavaScript bundle is too large. How would you find and reduce the biggest contributors?
- A computed signal performs expensive work after frequent state changes. How would you inspect its dependencies and reduce recomputation?
- An observable cache using `shareReplay` serves stale data and retains memory. How would you redesign cache lifetime and invalidation?
- A public page has poor LCP and must remain SEO-friendly. How would you choose among SSR, SSG, lazy loading, `@defer`, and image optimization?
- SSR improves first render but doubles some API calls. How would you diagnose and prevent duplicate fetching?

### Senior and Architect Decisions

- A large NgModule-based application must move to Angular 22 with minimal disruption. What migration sequence and safety checks would you choose?
- A Zone.js application must become zoneless. How would you find dependencies on implicit change detection and roll out the migration?
- Several teams share one Angular workspace and frequently break each other. How would you define feature, library, and dependency boundaries?
- A proposed micro-frontend architecture would let teams deploy independently but duplicates Angular and design-system code. How would you evaluate the trade-off?
- An Angular frontend and ASP.NET Core API evolve at different speeds. How would you manage generated clients, contract compatibility, and deployments?
- Security policy prohibits tokens in browser storage. How would you design authentication using a BFF or secure cookies?
- A global store contains server responses, form state, modal state, and route state. How would you redefine state ownership?
- Different routes need CSR, SSR, and prerendering. How would you choose render modes and caching rules per route?
- A new Angular feature could simplify the codebase but requires changing a stable production architecture. What evidence would justify adoption?

## 8. Common Interview Questions

### Fundamentals

- What is Angular, and how is it different from a UI library?
- What are components, directives, pipes, and services?
- What is a standalone component, and why is it the modern default?
- How does template binding work?
- What is the difference between interpolation, property binding, event binding, and two-way binding?
- What is the difference between attribute and structural behavior in directives?
- How do `@if`, `@for`, and `@switch` differ from legacy structural directives?
- What is dependency injection, and why does Angular use it?
- What is the difference between constructor injection and `inject`?
- What are Angular lifecycle hooks, and when should logic run in them?
- How do inputs, outputs, and model inputs differ?
- What is the difference between a pure and impure pipe?

### Reactivity, RxJS, and Change Detection

- What are signals, computed signals, and effects?
- When should you use a signal instead of an observable?
- When is an effect the wrong choice?
- How do `toSignal` and `toObservable` bridge Angular signals and RxJS?
- What is the difference between a cold and hot observable?
- What is the difference between `Subject` and `BehaviorSubject`?
- Compare `switchMap`, `mergeMap`, `concatMap`, and `exhaustMap`.
- Why are nested subscriptions usually a problem?
- How does Angular change detection work?
- What does OnPush mean in modern Angular?
- What triggers rendering in a zoneless Angular application?
- Why might a view fail to update after mutating an object?

### Forms, Routing, and HTTP

- Compare Template-driven Forms, Reactive Forms, and Signal Forms.
- How do synchronous, asynchronous, and cross-field validators differ?
- How do you build a custom form control?
- How does Angular lazy loading work?
- What are guards and resolvers, and when should each be used?
- Why is a route guard not an authorization boundary?
- What are HTTP interceptors suitable for, and what should they not contain?
- How do you cancel stale HTTP requests?
- What problems do `resource` and `httpResource` solve?
- How would you handle loading, empty, retry, and error states consistently?

### Performance, Security, and Testing

- Why is a stable `track` expression important in `@for`?
- How do lazy loading and `@defer` differ?
- How would you diagnose excessive component rendering?
- What commonly causes memory leaks in Angular applications?
- What is AOT compilation, and why is it used in production?
- How does Angular protect against XSS?
- Why are `DomSanitizer` bypass methods dangerous?
- What is the difference between XSS, XSRF, and CORS?
- How do you test a standalone component or service?
- What should be unit tested versus integration or end-to-end tested?
- Why is testing observable behavior preferable to testing implementation details?

### Senior-Level Questions

- How would you structure a large Angular application?
- When is a state-management library justified?
- How do you separate server state from client UI state?
- How would you choose between CSR, SSR, SSG, and hybrid rendering?
- What are hydration, event replay, and incremental hydration?
- How would you improve bundle size and Core Web Vitals?
- How would you migrate an older Angular application to standalone APIs, signals, and zoneless change detection?
- How do you design a reusable Angular library without exposing unstable internals?
- When are micro-frontends justified, and what costs do they introduce?
- How would you integrate Angular securely with an ASP.NET Core backend?
- Which Angular 22 features materially change application design compared with older Angular versions?
