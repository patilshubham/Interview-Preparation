# Microfrontends: Design and Architecture Patterns

## 1. Prerequisites

- HTML, CSS, JavaScript, and TypeScript fundamentals
- Component-based frontend development
- Client-side routing and browser navigation
- HTTP, browser caching, and REST API basics
- JavaScript modules, packages, and bundling
- Authentication and browser-security basics
- CI/CD and independent deployment basics
- Domain-Driven Design and bounded-context basics
- Web performance, accessibility, and testing fundamentals

## 2. Beginner

- Microfrontend fundamentals
  - Independently owned frontend slices
  - Business-domain alignment
  - End-to-end team ownership
  - Independent delivery as a primary goal
  - Incremental integration into one user experience
  - Organizational architecture rather than component reuse alone
- When microfrontends help
  - Multiple autonomous product teams
  - Large frontend with distinct business capabilities
  - Independent release cadence
  - Incremental modernization
  - Different lifecycle needs across domains
- When microfrontends do not help
  - Small product or team
  - Tightly coupled user journeys
  - Shared release ownership
  - Insufficient engineering platform
  - Technology choice as the only motivation
- Boundary design
  - Vertical business capabilities
  - Bounded contexts
  - Route or page ownership
  - Data and API ownership
  - Avoiding splits by technical layer
  - Avoiding components that require coordinated changes
- Core architecture elements
  - Application Shell
  - Microfrontend
  - Composition layer
  - Shared design system
  - Backend API or Backend for Frontend
  - Runtime configuration or manifest
- Composition strategies
  - Build-time package composition
  - Client-side runtime composition
  - Route-level composition
  - Server-side composition
  - Iframe composition
  - Hybrid composition
- Application Shell pattern
  - Page frame and layout
  - Top-level navigation
  - Authentication bootstrap
  - Microfrontend discovery and loading
  - Global error handling
  - Minimal business logic
- Route-level composition
  - One microfrontend per major route
  - Natural isolation boundary
  - Independent loading
  - Coarse-grained integration
  - Full-page navigation trade-offs
- Component- or widget-level composition
  - Multiple microfrontends on one page
  - Fine-grained team ownership
  - Coordination and performance cost
  - Increased visual and state coupling
- Integration principles
  - Explicit contracts
  - Loose coupling
  - Framework-agnostic boundaries where useful
  - Independent deployability
  - Backward compatibility
  - Failure isolation
- UI consistency
  - Shared design tokens
  - Reusable design-system components
  - Accessibility standards
  - Product-wide navigation conventions
  - Central consistency without shared business logic
- Basic communication patterns
  - URL and route parameters
  - Browser events
  - Explicit callbacks or interfaces
  - Backend-mediated state
  - Avoiding a global shared store by default
- Common anti-patterns
  - Distributed frontend monolith
  - Shared mutable global state
  - One repository package for all domain logic
  - Framework version lockstep
  - Coordinated deployment for every change
  - Tiny microfrontends per UI component
  - Business logic in the shell
  - Technology diversity without a business need

## 3. Intermediate

- Decomposition patterns
  - By business capability
  - By subdomain or bounded context
  - By route or page
  - By user journey
  - By independently changeable area
  - Coarse-grained boundaries before fine-grained widgets
- Client-side composition
  - Host and remote applications
  - Runtime module loading
  - Module Federation
  - Import maps
  - Web Components
  - Microfrontend orchestration frameworks
  - Loading and error boundaries
- Build-time composition
  - Shared package dependency
  - Simple local integration
  - Single build and release coupling
  - Version alignment
  - Appropriate use for stable shared UI
- Server-side and edge composition
  - Server-rendered fragments
  - Edge-side assembly
  - Fragment caching
  - Initial-render performance
  - Failure and timeout handling
  - Hydration coordination
- Iframe pattern
  - Strong runtime and CSS isolation
  - Security sandboxing
  - Accessibility and responsive-layout challenges
  - Navigation and communication complexity
  - Use for untrusted or legacy applications
- Shell design
  - Stable shell contract
  - Route registration
  - Remote discovery
  - Shared context bootstrap
  - Loading and fallback UI
  - Shell version compatibility
  - Avoiding shell centralization of domains
- Routing patterns
  - Shell-owned top-level routing
  - Microfrontend-owned nested routing
  - URL as shared application state
  - Deep links and browser history
  - Navigation contract
  - Route ownership and conflict prevention
- Communication patterns
  - URL-driven coordination
  - Custom DOM events
  - Typed event contracts
  - Shared service interfaces
  - Backend events and refetching
  - Avoiding direct imports across domain boundaries
  - Avoiding an ungoverned global event bus
- State management
  - Local component state
  - Microfrontend-owned domain state
  - Server state and cache ownership
  - Minimal shared session state
  - State synchronization through contracts
  - Shared store as an explicit exception
- Shared dependencies
  - Framework and runtime sharing
  - Singleton dependencies
  - Version compatibility
  - Duplicate dependency cost
  - Shared-library coupling
  - Independent upgrades
- Design-system pattern
  - Design tokens
  - Accessible primitives
  - Versioned components
  - Backward compatibility
  - Theme ownership
  - Adoption without forced simultaneous upgrades
- CSS isolation
  - Naming conventions
  - CSS Modules
  - Scoped styles
  - Shadow DOM
  - Cascade layers
  - Global reset ownership
  - Z-index and overlay conventions
- API integration
  - Direct service APIs
  - Shared API Gateway
  - Backend for Frontend per experience or domain
  - API contract ownership
  - Aggregation and latency trade-offs
  - Avoiding frontend knowledge of backend topology
- Authentication and authorization
  - Shared sign-in experience
  - Shell session bootstrap
  - Backend for Frontend session pattern
  - Route visibility versus server-side authorization
  - Avoiding token broadcast between microfrontends
  - Consistent session-expiration behavior
- Deployment patterns
  - Independent pipelines
  - Versioned immutable artifacts
  - CDN hosting
  - Runtime manifest
  - Canary and staged rollout
  - Rollback by manifest or version
  - Cache invalidation
- Testing strategy
  - Microfrontend unit and component tests
  - Contract tests
  - Shell integration tests
  - Critical-journey end-to-end tests
  - Visual regression tests
  - Accessibility tests
  - Production smoke tests
- Angular-specific integration
  - Route-level Angular applications
  - Module Federation host and remotes
  - Web Components with Angular Elements
  - Shared Angular runtime trade-offs
  - Dependency-injection boundaries
  - Zone and change-detection compatibility
- .NET integration
  - ASP.NET Core Backend for Frontend
  - YARP-based route or API proxying
  - Cookie and antiforgery protection
  - Per-domain API aggregation
  - Static asset and CDN hosting

## 4. Advanced

- Module Federation internals
  - Host and remote containers
  - Exposed modules
  - Remote entry or manifest
  - Shared dependency scopes
  - Version negotiation
  - Singleton initialization
  - Dynamic remote resolution
  - Eager versus lazy loading
- Runtime integration contracts
  - Bootstrap, mount, update, and unmount lifecycle
  - Input and output contracts
  - Route-registration contract
  - Capability discovery
  - Contract versioning
  - Runtime compatibility checks
  - Graceful rejection of incompatible remotes
- Dependency strategy
  - Share nothing
  - Share stable platform libraries
  - Share framework runtime selectively
  - Required version ranges
  - Multiple framework versions
  - Singleton conflicts
  - Dependency budget
  - Upgrade sequencing
- Resilience patterns
  - Per-microfrontend error boundary
  - Loading timeout
  - Retry with bounded backoff
  - Cached last-known-good version
  - Feature-level fallback
  - Optional versus critical remote
  - Circuit breaking in server composition
  - Partial-page degradation
- Performance architecture
  - Duplicate framework and polyfill cost
  - JavaScript execution budget
  - Network request waterfalls
  - Preload and prefetch strategy
  - CDN and immutable caching
  - Route-level code splitting
  - Shared-chunk cache behavior
  - Core Web Vitals ownership
  - Performance budgets per microfrontend
- Server rendering and hydration
  - Server-side fragment composition
  - Streaming rendering
  - Selective or progressive hydration
  - Hydration-order dependencies
  - Server and client version alignment
  - Hydration mismatch recovery
  - SEO and social metadata ownership
- Security architecture
  - Runtime-loaded code as a trust boundary
  - Content Security Policy
  - Subresource Integrity limitations with dynamic modules
  - Trusted artifact registry and manifest
  - Remote origin allowlist
  - Supply-chain security
  - Cross-origin isolation
  - Iframe sandbox and permission policy
  - DOM-based XSS across integration boundaries
- Authentication architecture
  - OAuth 2.0 and OpenID Connect at the application boundary
  - Backend for Frontend token containment
  - Cookie scope and SameSite behavior
  - CSRF protection
  - Session renewal coordination
  - Logout propagation
  - Authorization enforced by APIs
  - Step-up authentication for sensitive domains
- Contract governance
  - Consumer-driven contracts
  - Schema and type compatibility
  - Additive evolution
  - Deprecation windows
  - Compatibility matrix
  - Contract telemetry
  - Ownership and support policy
- Observability
  - Microfrontend and version identification
  - Correlation across shell, remotes, and APIs
  - Client-side error attribution
  - Real User Monitoring
  - Core Web Vitals by domain
  - Remote load success and latency
  - Deployment markers
  - Source-map security and availability
- Advanced state and communication
  - Event schema evolution
  - Event ordering and duplicate handling
  - Shared server-state cache boundaries
  - Optimistic updates across domains
  - Cross-tab and cross-window communication
  - URL consistency
  - Avoiding event-driven hidden coupling
- Accessibility and UX integration
  - Focus management after composition
  - Route announcements
  - Keyboard navigation across boundaries
  - Consistent landmarks and headings
  - Modal and overlay ownership
  - Localization and right-to-left layout
  - Error and loading-state consistency
- Advanced testing
  - Contract fixtures
  - Compatibility suites
  - Ephemeral integration environments
  - Version-skew testing
  - Remote outage and latency injection
  - Browser and device matrix
  - Synthetic critical-journey monitoring
  - Production canary verification
- Migration patterns
  - Strangler Fig at route boundaries
  - Monolith shell with extracted domains
  - New shell around legacy routes
  - Iframe as temporary isolation
  - Anti-Corruption Layer
  - Shared session during coexistence
  - Data and API disentanglement
  - Removing temporary compatibility layers

## 5. Expert / Senior

- Architecture fitness assessment
  - Team autonomy gained
  - Independent deployment achieved
  - Change coupling reduced
  - User-experience consistency
  - Runtime reliability
  - Performance cost
  - Platform and cognitive overhead
- Boundary evolution
  - Change-frequency analysis
  - Team ownership
  - Domain language
  - Shared user journeys
  - Merge or split decisions
  - Avoiding permanent accidental boundaries
- Composition-strategy selection
  - Route-level versus component-level
  - Runtime versus build-time
  - Client-side versus server-side
  - Web Components versus framework modules
  - Iframe for isolation
  - Hybrid architecture
- Platform engineering
  - Microfrontend templates
  - Local development environment
  - Runtime manifest service
  - Standard shell contracts
  - Observability defaults
  - Security and performance guardrails
  - Self-service deployment
- Release governance
  - Independent ownership
  - Contract compatibility checks
  - Artifact provenance
  - Progressive rollout
  - Automated rollback
  - Emergency remote disablement
  - Version and support lifecycle
- Design-system governance
  - Product and engineering ownership
  - Stable primitives versus domain components
  - Accessibility compliance
  - Token evolution
  - Adoption telemetry
  - Exception process
- Operational ownership
  - Domain-specific service-level objectives
  - Frontend on-call responsibility
  - Error-budget policy
  - Cross-team incident coordination
  - Version-level diagnostics
  - Post-incident contract improvements
- Performance governance
  - Global and per-domain budgets
  - Shared dependency policy
  - Real-user performance attribution
  - Slow-remote containment
  - Mobile and constrained-network testing
  - Preventing tragedy of the commons
- Security governance
  - Trusted remote publishers
  - Shell and manifest trust
  - Browser token policy
  - Content Security Policy ownership
  - Third-party dependency controls
  - Cross-team threat modeling
  - Incident revocation of remote artifacts
- Organizational design
  - Stream-aligned team ownership
  - Frontend platform team
  - Enabling teams for migrations
  - Communities of practice
  - Team APIs and contracts
  - Avoiding central approval bottlenecks
- Simplification decisions
  - Recombining tightly coupled microfrontends
  - Moving stable code to shared packages
  - Retiring unused integration mechanisms
  - Standardizing frameworks where diversity has no value
  - Choosing a modular frontend instead

## 6. Senior / Architect

- Architecture decision framework
  - Organizational scale and autonomy needs
  - Domain boundaries
  - Release independence
  - Runtime and performance constraints
  - Security and compliance requirements
  - Platform maturity
  - Total cost of ownership
- Reference architecture
  - Lightweight Application Shell
  - Route-oriented domain microfrontends
  - Runtime artifact manifest
  - Versioned integration contracts
  - Shared design-system primitives
  - Domain-aligned Backends for Frontends
  - Central observability and policy guardrails
- Enterprise composition model
  - Approved composition strategies
  - Route and namespace ownership
  - Remote registration
  - Contract and manifest governance
  - Legacy and third-party isolation
  - Failure-containment standards
- Frontend platform architecture
  - Build and deployment templates
  - CDN and artifact lifecycle
  - Local orchestration
  - Environment configuration
  - Identity and session integration
  - Telemetry and source maps
  - Golden paths with escape hatches
- API and data architecture
  - Domain API ownership
  - Backend for Frontend boundaries
  - Cross-domain query composition
  - Avoiding browser-side backend orchestration
  - Cache and consistency model
  - Data privacy and tenant boundaries
- Reliability architecture
  - Critical and optional microfrontend classification
  - Last-known-good artifacts
  - Manifest and CDN availability
  - Partial-page fallback
  - Regional delivery
  - Dependency failure testing
  - Disaster-recovery exercises
- Security architecture
  - Trust levels for first- and third-party remotes
  - Signed artifacts and manifests
  - Content Security Policy
  - Session and token containment
  - Remote-origin isolation
  - Supply-chain controls
  - Security event correlation
- Performance architecture
  - Initial-load budget
  - Runtime and framework sharing
  - Edge and CDN strategy
  - SSR and hydration strategy
  - Request and execution budgets
  - User-centric performance SLOs
  - Governance against aggregate regression
- Migration architecture
  - Capability-based extraction order
  - Strangler routing
  - Shared platform introduced incrementally
  - Session and navigation continuity
  - Parallel operation and rollback
  - Exit criteria for legacy integration
- Architecture outcomes
  - Team autonomy
  - Deployment frequency
  - Change failure isolation
  - Lead time
  - User experience
  - Performance
  - Security
  - Operating cost

## 7. Scenario-Based Interview Questions

### Boundaries and Design Decisions

- Two proposed microfrontends always change together and share one release deadline. Should they remain separate?
- A team wants one microfrontend for every dashboard widget. How would you evaluate granularity, ownership, and runtime cost?
- Checkout crosses catalog, cart, pricing, and payment domains on one page. Where would you place composition and workflow ownership?
- A settings area has many routes but one team and one deployment cadence. Would route count alone justify multiple microfrontends?
- A shared header contains increasingly complex business rules from every domain. How would you keep the shell from becoming a frontend monolith?
- Teams disagree whether a boundary should follow UI layout or backend services. Which business and change-coupling signals would you use?
- A microfrontend only wraps shared components and owns no business capability. What evidence would justify keeping it independent?
- A company has one frontend team but wants microfrontends for future scaling. What simpler architecture would you recommend now?

### Runtime Composition and Failure Scenarios

- A remote deployment is unavailable and leaves the whole application blank. How would you isolate loading, timeout, and fallback behavior?
- A bad remote release breaks only one route. How would immutable artifacts, manifests, canaries, and rollback limit impact?
- The host and remote require incompatible singleton framework versions. How would you diagnose and resolve version negotiation?
- A cached shell loads a newly deployed remote with an incompatible contract. How would contract versioning handle version skew?
- A runtime manifest is unavailable during page load. Should the application use a cached manifest, last-known-good remote, or fail closed?
- A remote partially mounts and leaks listeners when navigation occurs. Which lifecycle contract and cleanup tests are missing?
- One optional widget is slow and delays the entire server-rendered page. How would fragment deadlines and streaming change composition?
- A remote works in local development but fails behind the production CDN. Which origin, MIME type, CSP, caching, and public-path settings would you inspect?

### State, Routing, and Communication

- Several microfrontends mutate one global Redux store and every schema change requires coordinated releases. How would you restore domain ownership?
- Two microfrontends emit events with the same name but incompatible payloads. How would you version and govern event contracts?
- A user updates a profile in one microfrontend, but another displays stale data. Would you use an event, cache invalidation, or server refetch?
- The shell and a remote both control browser history, causing duplicate navigation and broken back buttons. How should routing ownership change?
- Deep links work from in-app navigation but return `404` on browser refresh. Which CDN or server routing rule is missing?
- An event bus contains dozens of undocumented events and hidden workflows. When should communication move to explicit contracts or backend orchestration?
- A shared store is proposed for authentication, cart, theme, and all domain data. Which state is truly global?
- Two teams need an atomic user interaction across their microfrontends. Does that indicate a misplaced boundary?

### Styling, Accessibility, and User Experience

- A remote's global CSS changes buttons in every other domain. Which isolation and design-system strategies would you apply?
- Each team implements modals independently, producing z-index and focus-management failures. What belongs in shared platform primitives?
- A Shadow DOM component ignores the product theme and accessibility tooling. How would you balance isolation with shared tokens and semantics?
- Design-system updates require all teams to release simultaneously. How would versioning and backward compatibility improve autonomy?
- Screen-reader focus is lost when a remote is dynamically mounted. Which shell and lifecycle responsibilities apply?
- One microfrontend uses a different localization library and formats dates inconsistently. Which contract should standardize locale context?
- A fallback UI is technically functional but makes the page look broken. How would product-wide loading and error patterns help?

### Performance and Scalability

- The page downloads three framework runtimes and duplicate utility libraries. How would you identify what to share without creating lockstep upgrades?
- Runtime composition creates a network waterfall that harms Largest Contentful Paint. Which loading, prefetch, CDN, and boundary changes would you evaluate?
- Every team meets its local bundle budget, but the composed page exceeds the global budget. Who owns aggregate performance?
- A rarely used remote is loaded on every page by the shell. How would route-level lazy loading change the design?
- Sharing every dependency improves bundle size but remote deployments begin breaking each other. Where should the sharing boundary move?
- Real User Monitoring shows one remote is slow only on low-end mobile devices. Which execution and rendering metrics would you inspect?
- Server-side composition improves first render but increases origin latency and operational complexity. When is the trade-off justified?
- A popular route overloads its Backend for Frontend while other domains remain healthy. How would independent scaling and caching help?

### Security and Authentication

- A compromised remote artifact can read tokens and DOM data from every other domain. How would trust boundaries and token containment change?
- Each microfrontend stores a copy of the access token in browser storage. How would a Backend for Frontend reduce exposure?
- An untrusted partner UI must appear inside the product. Would an iframe sandbox provide an appropriate isolation boundary?
- A remote hosted on a new CDN origin is blocked by Content Security Policy. How would you update trust without allowing arbitrary remote code?
- The shell hides an admin route, but the API accepts requests from ordinary users. Where must authorization be enforced?
- Several microfrontends independently refresh the same session and create a request storm. Which layer should own session renewal?
- A remote includes a vulnerable transitive package. How should SBOM, ownership, deployment blocking, and emergency disablement work?
- Logout clears the shell state but leaves a Backend for Frontend session active. Which browser and server sessions must be terminated?

### Testing and Production Troubleshooting

- All microfrontends pass their own tests, but the integrated application fails after one contract change. Which compatibility test was missing?
- End-to-end tests are slow and flaky because every test deploys the entire estate. How would you rebalance component, contract, integration, and journey tests?
- A production error has a minified stack trace but no remote version. Which telemetry and source-map metadata should be present?
- A canary remote causes errors only when paired with an older cached shell. How would you test and observe version combinations?
- Visual regressions occur only when three independently developed widgets share a page. Where should composed-page testing run?
- A remote fails only for one tenant's configuration. How would correlation, feature flags, and runtime metadata support diagnosis?
- Synthetic monitoring reports success while real users see remote-load failures in one region. Which real-user and CDN signals would you compare?
- A rollback restores JavaScript but stale HTML still references the failed artifact. How would cache strategy and immutable versioning prevent this?

### Migration and Senior Architecture

- A large SPA must be modernized while features continue shipping. Which route should be extracted first, and how would Strangler migration work?
- A legacy Angular application and a new framework must coexist. Would route isolation, Web Components, Module Federation, or iframes fit best?
- The extracted microfrontends still share one backend database, global state, and release train. Has meaningful independence been achieved?
- An organization has fifty microfrontends and high platform cost but little release autonomy. Which boundaries or services would you consolidate?
- Leadership wants teams to choose any frontend framework. Which interoperability, hiring, performance, and support costs would you make explicit?
- A central platform team controls every remote registration and release. How would you preserve governance without recreating a bottleneck?
- A global product requires regional CDN delivery and tenant-specific capabilities. How would manifests, caching, and feature policy work?
- How would you prove that microfrontends improved lead time and failure isolation enough to justify their runtime cost?

## 8. Common Interview Questions

### Fundamentals and Boundaries

- What is a microfrontend?
- What problems do microfrontends solve?
- When should microfrontends not be used?
- How do microfrontends differ from reusable components?
- How do microfrontends differ from a modular frontend monolith?
- Is a monorepo incompatible with microfrontends?
- Does each microfrontend need a different framework?
- What does independent deployability mean in practice?
- How do bounded contexts help define microfrontend boundaries?
- Why should boundaries follow business capabilities rather than technical layers?
- What is a distributed frontend monolith?
- What signs indicate that two microfrontends should be merged?

### Composition Patterns

- What are the main microfrontend composition strategies?
- How do build-time and runtime composition differ?
- How do client-side and server-side composition differ?
- When is route-level composition preferable?
- What are the costs of component-level composition?
- What is the Application Shell pattern?
- What responsibilities should remain out of the shell?
- When are iframes an appropriate composition strategy?
- How do Web Components support framework-neutral integration?
- What trade-offs does Shadow DOM introduce?
- What are import maps?
- What problem does Module Federation solve?

### Module Federation and Dependencies

- What are hosts, remotes, and exposed modules?
- How are remote modules discovered and loaded?
- How does shared dependency negotiation work?
- What problems can singleton dependencies cause?
- When should framework runtimes be shared?
- What are the trade-offs between duplicate dependencies and version coupling?
- How do eager and lazy shared dependencies differ?
- How do you handle incompatible host and remote versions?
- What is a runtime manifest?
- How can a failed remote be disabled without redeploying the shell?

### Routing, State, and Communication

- Who should own top-level and nested routing?
- How should deep links and browser history work?
- What state should be shared across microfrontends?
- Why is a global shared store often harmful?
- How should microfrontends communicate?
- When are custom browser events appropriate?
- How do you prevent an event bus from creating hidden coupling?
- When should coordination happen through backend state?
- How do you version communication contracts?
- How do you keep server-state caches consistent across domains?

### UI Consistency and APIs

- How do microfrontends maintain a consistent user experience?
- What belongs in a shared design system?
- Why should domain-specific components not become global shared libraries?
- How do you prevent CSS leakage?
- How do design tokens differ from shared components?
- How do you evolve a design system without coordinated releases?
- How do microfrontends share locale, theme, and accessibility context?
- What is a Backend for Frontend?
- Should every microfrontend have its own Backend for Frontend?
- How do you avoid exposing backend topology to the browser?

### Deployment, Testing, and Operations

- How are microfrontends deployed independently?
- Why are immutable, versioned artifacts important?
- How do CDN caching and rollback work with runtime remotes?
- What happens when a remote is unavailable?
- How do error boundaries support failure isolation?
- Which microfrontend contracts should be tested?
- How do component, contract, integration, and end-to-end tests differ?
- How do you test host and remote version skew?
- What telemetry identifies the failing microfrontend and version?
- How do you measure whether independent delivery is actually achieved?

### Performance and Security

- What performance costs do microfrontends introduce?
- How do you prevent duplicate framework and library downloads?
- Who owns page-level Core Web Vitals?
- How do preloading and prefetching affect remote loading?
- When is server-side rendering worth the integration complexity?
- What security risks come from runtime-loaded remote code?
- How should authentication be shared across microfrontends?
- Why must APIs enforce authorization independently of the UI?
- How does a Backend for Frontend contain tokens?
- How do Content Security Policy and trusted origins affect composition?
- When does an iframe provide a useful security boundary?
- How do you respond to a compromised remote artifact?

### Angular and .NET

- How can Angular applications participate in a microfrontend architecture?
- What are the trade-offs of sharing Angular as a singleton dependency?
- When would Angular Elements be preferable to Module Federation?
- How do Angular dependency-injection boundaries affect remote modules?
- How can an ASP.NET Core Backend for Frontend support a microfrontend?
- When would YARP be useful in a microfrontend platform?
- How should cookie authentication and antiforgery work with a Backend for Frontend?
- Should API aggregation occur in the browser, shell, gateway, or Backend for Frontend?

### Senior-Level Questions

- How do you choose the right microfrontend granularity?
- How do you choose between route, component, server, and iframe composition?
- How do you govern contracts without removing team autonomy?
- How do you build a microfrontend platform without creating a central bottleneck?
- How do you migrate a monolithic frontend incrementally?
- How do you maintain reliability when independently deployed code shares one page?
- How do you set global performance budgets across autonomous teams?
- How do you decide which dependencies and capabilities should be shared?
- How do you balance framework freedom against operational cost?
- How do team structure and Conway's Law affect microfrontend architecture?
- Which metrics demonstrate that microfrontends are providing value?
- When should a microfrontend architecture be simplified or reversed?
