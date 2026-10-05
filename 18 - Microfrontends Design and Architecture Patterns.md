# Microfrontends Design & Architecture Patterns — Complete Interview Questions

Practical questions only. No repetition. Levels: **J** Junior · **M** Mid · **S** Senior · **L** Lead · **A** Architect. Follow-ups indented where they naturally occur in a real interview.

---

## 1. Prerequisites & Frontend Fundamentals

- **(J)** What is a component?
  - How does component-based development work?
- **(J)** What is client-side routing?
  - How does browser navigation work?
- **(M)** What is HTTP caching?
  - How does it differ from CDN caching?
- **(M)** What is a JavaScript module?
  - What is a package?
  - What is bundling?
- **(S)** What is Domain-Driven Design?
  - What is a bounded context?
- **(S)** What is an independently deployable unit?
  - Why does it matter?
- **(L)** How would you explain microfrontends to a backend developer?
  - What misconceptions would you correct?

---

## 2. Microfrontend Fundamentals

- **(J)** What is a microfrontend?
  - What problem does it solve?
- **(J)** What is independently owned frontend slice?
  - Why does ownership matter?
- **(M)** What is business-domain alignment?
  - How does it guide boundaries?
- **(M)** What is end-to-end team ownership?
  - What does it include?
- **(S)** What is independent delivery?
  - Why is it the primary goal?
- **(S)** What is incremental integration?
  - How does it work?
- **(S)** Is microfrontends an organizational architecture or a technical one?
  - Why does it matter?
- **(L)** How would you define microfrontends for an organization?
  - What criteria would you set?
- **(A)** How would you govern microfrontend adoption across an enterprise?

---

## 3. When Microfrontends Help

- **(J)** When do microfrontends help?
  - Give examples.
- **(M)** How do multiple autonomous product teams benefit?
- **(M)** What is independent release cadence?
  - Why does it matter?
- **(S)** How does incremental modernization benefit?
- **(S)** What are different lifecycle needs across domains?
  - How do they affect architecture?
- **(S)** A company has one frontend team but wants microfrontends for future scaling.
  - What simpler architecture would you recommend now?
- **(L)** How would you assess whether microfrontends are justified?
  - What factors would you consider?
- **(A)** How would you govern the decision across an enterprise?

---

## 4. When Microfrontends Do Not Help

- **(J)** When should microfrontends not be used?
- **(M)** Why is a small product or team a poor fit?
- **(M)** What are tightly coupled user journeys?
  - Why do they resist splitting?
- **(S)** What is shared release ownership?
  - Why is it incompatible?
- **(S)** What is insufficient engineering platform?
  - How does it affect success?
- **(S)** Why is technology choice as the only motivation dangerous?
- **(S)** A team proposes microfrontends primarily to use different frameworks.
  - How would you evaluate the proposal?
- **(L)** How would you redirect a team away from microfrontends?
  - What alternatives would you propose?
- **(A)** How would you establish criteria for when microfrontends are appropriate?

---

## 5. Boundary Design

- **(J)** What is a vertical business capability?
  - How does it guide boundaries?
- **(J)** What is a bounded context?
  - How does it apply to frontend?
- **(M)** What is route ownership?
  - What is page ownership?
- **(M)** What is data ownership?
  - What is API ownership?
- **(S)** Why avoid splits by technical layer?
  - What problems do they cause?
- **(S)** Why avoid components that require coordinated changes?
  - What would you do instead?
- **(S)** Two proposed microfrontends always change together and share one release deadline.
  - Should they remain separate?
  - What would you recommend?
- **(S)** A team wants one microfrontend for every dashboard widget.
  - How would you evaluate granularity, ownership, and runtime cost?
- **(S)** Checkout crosses catalog, cart, pricing, and payment domains on one page.
  - Where would you place composition and workflow ownership?
- **(S)** A settings area has many routes but one team and one deployment cadence.
  - Would route count alone justify multiple microfrontends?
- **(S)** Teams disagree whether a boundary should follow UI layout or backend services.
  - Which business and change-coupling signals would you use?
- **(S)** A microfrontend only wraps shared components and owns no business capability.
  - What evidence would justify keeping it independent?
- **(L)** How would you lead boundary discovery?
  - What techniques would you use?
- **(A)** How would you govern boundaries across an enterprise?

---

## 6. Core Architecture Elements

- **(J)** What is an Application Shell?
  - What is a microfrontend?
- **(J)** What is a composition layer?
  - What is a shared design system?
- **(M)** What is a Backend for Frontend?
  - How does it relate to microfrontends?
- **(M)** What is runtime configuration?
  - What is a manifest?
- **(S)** What is the role of a composition layer?
  - How does it work?
- **(S)** What is a shared design system?
  - What belongs in it?
- **(S)** A shared header contains increasingly complex business rules from every domain.
  - How would you keep the shell from becoming a frontend monolith?
- **(L)** How would you design the core architecture?
  - What would you standardize?
- **(A)** How would you govern core architecture across an enterprise?

---

## 7. Composition Strategies

- **(J)** What is build-time composition?
  - What is runtime composition?
- **(J)** What is route-level composition?
  - What is component-level composition?
- **(M)** What is server-side composition?
  - What is iframe composition?
- **(M)** What is hybrid composition?
  - When would you use it?
- **(S)** What are the trade-offs of build-time composition?
- **(S)** What are the trade-offs of runtime composition?
- **(S)** What are the trade-offs of route-level composition?
  - What about component-level?
- **(S)** What are the trade-offs of server-side composition?
  - What about iframes?
- **(S)** A team wants component-level composition for every widget.
  - What would you evaluate?
- **(S)** A legacy application must be integrated into a new shell.
  - Would you use iframe, Web Components, or Module Federation?
- **(L)** How would you choose a composition strategy?
- **(A)** How would you govern composition strategies across an enterprise?

---

## 8. Application Shell Pattern

- **(J)** What is an Application Shell?
  - What does it contain?
- **(M)** What is page frame and layout?
  - Who owns it?
- **(M)** What is top-level navigation?
  - Who owns it?
- **(S)** What is authentication bootstrap?
  - How should it work?
- **(S)** What is microfrontend discovery?
  - What is loading?
- **(S)** What is global error handling?
  - How should it work?
- **(S)** What business logic should not be in the shell?
  - Why?
- **(S)** A shared header contains increasingly complex business rules from every domain.
  - How would you keep the shell from becoming a frontend monolith?
- **(L)** How would you design an Application Shell?
- **(A)** How would you govern shell design across an enterprise?

---

## 9. Route-Level Composition

- **(J)** What is route-level composition?
  - How does it work?
- **(M)** What is one microfrontend per major route?
  - Why does it help?
- **(M)** What is natural isolation boundary?
- **(S)** What is independent loading?
  - How does it work?
- **(S)** What is coarse-grained integration?
  - What are the trade-offs?
- **(S)** What are full-page navigation trade-offs?
- **(S)** Deep links work from in-app navigation but return `404` on browser refresh.
  - Which CDN or server routing rule is missing?
- **(L)** How would you design route-level composition?
- **(A)** How would you govern route ownership across an enterprise?

---

## 10. Component/Widget-Level Composition

- **(J)** What is component-level composition?
  - When would you use it?
- **(M)** What is multiple microfrontends on one page?
  - Why does it add complexity?
- **(S)** What is fine-grained team ownership?
  - What are the trade-offs?
- **(S)** What is coordination cost?
  - What is performance cost?
- **(S)** What is increased visual coupling?
  - What is state coupling?
- **(S)** Several microfrontends mutate one global Redux store and every schema change requires coordinated releases.
  - How would you restore domain ownership?
- **(L)** How would you design component-level composition?
- **(A)** How would you govern component-level composition?

---

## 11. Integration Principles

- **(J)** What is an explicit contract?
  - Why does it matter?
- **(M)** What is loose coupling?
  - How would you achieve it?
- **(M)** What is a framework-agnostic boundary?
  - When would you use one?
- **(S)** What is independent deployability?
  - What does it require?
- **(S)** What is backward compatibility?
  - How would you manage it?
- **(S)** What is failure isolation?
  - How does it work?
- **(S)** A remote deployment is unavailable and leaves the whole application blank.
  - How would you isolate loading, timeout, and fallback behavior?
- **(L)** How would you design integration principles?
- **(A)** How would you govern integration across an enterprise?

---

## 12. UI Consistency

- **(J)** What is a design token?
  - Why is it important?
- **(M)** What is a reusable design-system component?
  - What belongs in it?
- **(M)** What is an accessibility standard?
  - How would you enforce it?
- **(S)** What are product-wide navigation conventions?
  - How would you maintain them?
- **(S)** How would you achieve central consistency without shared business logic?
- **(S)** A remote's global CSS changes buttons in every other domain.
  - Which isolation and design-system strategies would you apply?
- **(S)** Each team implements modals independently, producing z-index and focus-management failures.
  - What belongs in shared platform primitives?
- **(S)** Design-system updates require all teams to release simultaneously.
  - How would versioning and backward compatibility improve autonomy?
- **(L)** How would you govern UI consistency?
- **(A)** How would you build a design-system governance model?

---

## 13. Basic Communication Patterns

- **(J)** What is URL-driven communication?
  - How does it work?
- **(M)** What is a browser event?
  - When would you use one?
- **(M)** What is an explicit callback?
  - What is an interface?
- **(S)** What is backend-mediated state?
  - When would you use it?
- **(S)** Why avoid a global shared store by default?
- **(S)** Two microfrontends emit events with the same name but incompatible payloads.
  - How would you version and govern event contracts?
- **(S)** A user updates a profile in one microfrontend, but another displays stale data.
  - Would you use an event, cache invalidation, or server refetch?
- **(S)** An event bus contains dozens of undocumented events and hidden workflows.
  - When should communication move to explicit contracts or backend orchestration?
- **(L)** How would you design communication patterns?
- **(A)** How would you govern communication across an enterprise?

---

## 14. Common Anti-Patterns

- **(J)** What is a distributed frontend monolith?
  - Why is it a problem?
- **(M)** What is shared mutable global state?
  - Why is it dangerous?
- **(M)** What is a single repository package for all domain logic?
- **(S)** What is framework version lockstep?
  - Why is it a problem?
- **(S)** What is coordinated deployment for every change?
- **(S)** What are tiny microfrontends per UI component?
  - Why are they problematic?
- **(S)** What is business logic in the shell?
  - How would you fix it?
- **(S)** What is technology diversity without a business need?
  - What problems does it create?
- **(S)** Several microfrontends mutate one global Redux store and every schema change requires coordinated releases.
  - How would you restore domain ownership?
- **(L)** How would you identify and fix anti-patterns?
- **(A)** How would you prevent anti-patterns across an enterprise?

---

## 15. Decomposition Patterns

- **(S)** How would you decompose by business capability?
  - What would you look for?
- **(S)** How would you decompose by subdomain?
  - What is a bounded context?
- **(S)** How would you decompose by route or page?
  - When would you use each?
- **(S)** How would you decompose by user journey?
  - What are the trade-offs?
- **(S)** How would you decompose by independently changeable area?
- **(S)** Why prefer coarse-grained boundaries before fine-grained widgets?
- **(S)** A team wants one microfrontend for every dashboard widget.
  - How would you evaluate granularity, ownership, and runtime cost?
- **(L)** How would you lead decomposition?
- **(A)** How would you govern decomposition across an enterprise?

---

## 16. Client-Side Composition

- **(S)** What is a host application?
  - What is a remote application?
- **(S)** What is runtime module loading?
  - How does it work?
- **(S)** What is Module Federation?
  - What problem does it solve?
- **(S)** What are import maps?
  - When would you use them?
- **(S)** What are Web Components?
  - How do they support microfrontends?
- **(S)** What is a microfrontend orchestration framework?
- **(S)** What is a loading boundary?
  - What is an error boundary?
- **(S)** A remote works in local development but fails behind the production CDN.
  - Which origin, MIME type, CSP, caching, and public-path settings would you inspect?
- **(L)** How would you design client-side composition?
- **(A)** How would you govern client-side composition?

---

## 17. Build-Time Composition

- **(S)** What is shared package dependency?
  - When would you use it?
- **(S)** What is simple local integration?
- **(S)** What is single build and release coupling?
  - Why is it a problem?
- **(S)** What is version alignment?
  - How would you manage it?
- **(S)** When is build-time composition appropriate?
  - What would you use it for?
- **(S)** A stable shared UI library is needed across teams.
  - Would you use build-time or runtime composition?
- **(L)** How would you choose build-time composition?
- **(A)** How would you govern build-time composition?

---

## 18. Server-Side & Edge Composition

- **(S)** What is server-rendered fragment?
  - How does it work?
- **(S)** What is edge-side assembly?
  - When would you use it?
- **(S)** What is fragment caching?
  - How does it work?
- **(S)** What is initial-render performance?
  - How does it compare to client-side?
- **(S)** What is failure handling?
  - What is timeout handling?
- **(S)** What is hydration coordination?
  - Why is it important?
- **(S)** One optional widget is slow and delays the entire server-rendered page.
  - How would fragment deadlines and streaming change composition?
- **(S)** Server-side composition improves first render but increases origin latency and operational complexity.
  - When is the trade-off justified?
- **(L)** How would you design server-side composition?
- **(A)** How would you govern server-side composition?

---

## 19. Iframe Pattern

- **(S)** What is runtime isolation?
  - What is CSS isolation?
- **(S)** What is security sandboxing?
  - How does it work?
- **(S)** What are accessibility challenges?
  - What are responsive-layout challenges?
- **(S)** What is navigation complexity?
  - What is communication complexity?
- **(S)** When would you use an iframe?
  - For untrusted or legacy applications?
- **(S)** An untrusted partner UI must appear inside the product.
  - Would an iframe sandbox provide an appropriate isolation boundary?
- **(L)** How would you design an iframe integration?
- **(A)** How would you govern iframe usage?

---

## 20. Shell Design

- **(S)** What is a stable shell contract?
  - Why does it matter?
- **(S)** What is route registration?
  - How does it work?
- **(S)** What is remote discovery?
  - How would you implement it?
- **(S)** What is shared context bootstrap?
- **(S)** What is loading and fallback UI?
- **(S)** What is shell version compatibility?
- **(S)** How would you avoid shell centralization of domains?
- **(S)** A shared header contains increasingly complex business rules from every domain.
  - How would you keep the shell from becoming a frontend monolith?
- **(L)** How would you design a shell?
- **(A)** How would you govern shell design?

---

## 21. Routing Patterns

- **(S)** What is shell-owned top-level routing?
  - What is microfrontend-owned nested routing?
- **(S)** What is URL as shared application state?
  - Why does it matter?
- **(S)** What is deep linking?
  - What is browser history?
- **(S)** What is a navigation contract?
  - How would you define it?
- **(S)** What is route ownership?
  - How would you prevent conflicts?
- **(S)** The shell and a remote both control browser history, causing duplicate navigation and broken back buttons.
  - How should routing ownership change?
- **(S)** Deep links work from in-app navigation but return `404` on browser refresh.
  - Which CDN or server routing rule is missing?
- **(L)** How would you design routing?
- **(A)** How would you govern routing across an enterprise?

---

## 22. Communication Patterns

- **(S)** What is URL-driven coordination?
  - Why is it preferred?
- **(S)** What is a custom DOM event?
  - When would you use one?
- **(S)** What is a typed event contract?
  - How would you implement one?
- **(S)** What is a shared service interface?
- **(S)** What is backend-mediated communication?
- **(S)** What is refetching?
- **(S)** Why avoid direct imports across domain boundaries?
- **(S)** Why avoid an ungoverned global event bus?
- **(S)** An event bus contains dozens of undocumented events and hidden workflows.
  - When should communication move to explicit contracts or backend orchestration?
- **(S)** Two microfrontends emit events with the same name but incompatible payloads.
  - How would you version and govern event contracts?
- **(L)** How would you design communication?
- **(A)** How would you govern communication across an enterprise?

---

## 23. State Management

- **(S)** What is local component state?
- **(S)** What is microfrontend-owned domain state?
- **(S)** What is server state?
  - What is cache ownership?
- **(S)** What is minimal shared session state?
- **(S)** What is state synchronization through contracts?
- **(S)** When is a shared store an explicit exception?
- **(S)** A shared store is proposed for authentication, cart, theme, and all domain data.
  - Which state is truly global?
- **(S)** Several microfrontends mutate one global Redux store and every schema change requires coordinated releases.
  - How would you restore domain ownership?
- **(L)** How would you design state management?
- **(A)** How would you govern state across an enterprise?

---

## 24. Shared Dependencies

- **(S)** What is framework sharing?
  - What is runtime sharing?
- **(S)** What is a singleton dependency?
  - Why can it cause problems?
- **(S)** What is version compatibility?
  - How would you manage it?
- **(S)** What is duplicate dependency cost?
  - How would you measure it?
- **(S)** What is shared-library coupling?
  - How would you avoid it?
- **(S)** What is independent upgrade?
  - Why is it important?
- **(S)** The host and remote require incompatible singleton framework versions.
  - How would you diagnose and resolve version negotiation?
- **(S)** Sharing every dependency improves bundle size but remote deployments begin breaking each other.
  - Where should the sharing boundary move?
- **(L)** How would you design a shared dependency strategy?
- **(A)** How would you govern dependencies across an enterprise?

---

## 25. Design System Pattern

- **(S)** What are design tokens?
  - How would you manage them?
- **(S)** What are accessible primitives?
- **(S)** What are versioned components?
  - How would you version them?
- **(S)** What is backward compatibility?
- **(S)** What is theme ownership?
- **(S)** What is adoption without forced simultaneous upgrades?
- **(S)** Design-system updates require all teams to release simultaneously.
  - How would versioning and backward compatibility improve autonomy?
- **(L)** How would you design a design system?
- **(A)** How would you govern a design system?

---

## 26. CSS Isolation

- **(S)** What are naming conventions?
  - How do they help?
- **(S)** What are CSS Modules?
  - How do they work?
- **(S)** What is scoped styling?
  - How does it work?
- **(S)** What is Shadow DOM?
  - When would you use it?
- **(S)** What are cascade layers?
- **(S)** Who owns the global reset?
  - Why does it matter?
- **(S)** What are z-index conventions?
  - What are overlay conventions?
- **(S)** A remote's global CSS changes buttons in every other domain.
  - Which isolation and design-system strategies would you apply?
- **(S)** A Shadow DOM component ignores the product theme and accessibility tooling.
  - How would you balance isolation with shared tokens and semantics?
- **(L)** How would you design CSS isolation?
- **(A)** How would you govern styling across an enterprise?

---

## 27. API Integration

- **(S)** What is a direct service API?
  - When would you use it?
- **(S)** What is a shared API Gateway?
- **(S)** What is a Backend for Frontend?
  - When would you use one per domain?
- **(S)** What is API contract ownership?
- **(S)** What are aggregation and latency trade-offs?
- **(S)** Why avoid frontend knowledge of backend topology?
- **(S)** Each microfrontend stores a copy of the access token in browser storage.
  - How would a Backend for Frontend reduce exposure?
- **(S)** A popular route overloads its Backend for Frontend while other domains remain healthy.
  - How would independent scaling and caching help?
- **(L)** How would you design API integration?
- **(A)** How would you govern API integration across an enterprise?

---

## 28. Authentication & Authorization

- **(S)** What is shared sign-in experience?
  - How would you implement it?
- **(S)** What is shell session bootstrap?
  - How does it work?
- **(S)** What is a Backend for Frontend session pattern?
- **(S)** What is route visibility versus server-side authorization?
- **(S)** Why avoid token broadcast between microfrontends?
- **(S)** What is consistent session-expiration behavior?
- **(S)** Each microfrontend stores a copy of the access token in browser storage.
  - How would a Backend for Frontend reduce exposure?
- **(S)** Several microfrontends independently refresh the same session and create a request storm.
  - Which layer should own session renewal?
- **(S)** The shell hides an admin route, but the API accepts requests from ordinary users.
  - Where must authorization be enforced?
- **(S)** Logout clears the shell state but leaves a Backend for Frontend session active.
  - Which browser and server sessions must be terminated?
- **(L)** How would you design authentication architecture?
- **(A)** How would you govern authentication across an enterprise?

---

## 29. Deployment Patterns

- **(S)** What is an independent pipeline?
  - How does it work?
- **(S)** What is a versioned immutable artifact?
  - Why is it important?
- **(S)** What is CDN hosting?
  - How does it work?
- **(S)** What is a runtime manifest?
  - How does it enable independent deployment?
- **(S)** What is canary rollout?
  - What is staged rollout?
- **(S)** What is rollback by manifest?
  - What is rollback by version?
- **(S)** What is cache invalidation?
  - How would you handle it?
- **(S)** A bad remote release breaks only one route.
  - How would immutable artifacts, manifests, canaries, and rollback limit impact?
- **(S)** A rollback restores JavaScript but stale HTML still references the failed artifact.
  - How would cache strategy and immutable versioning prevent this?
- **(L)** How would you design deployment?
- **(A)** How would you govern deployment across an enterprise?

---

## 30. Testing Strategy

- **(S)** What is a unit test?
  - What is a component test?
- **(S)** What is a contract test?
  - How does it work?
- **(S)** What is a shell integration test?
- **(S)** What is a critical-journey E2E test?
- **(S)** What is a visual regression test?
- **(S)** What is an accessibility test?
- **(S)** What is a production smoke test?
- **(S)** All microfrontends pass their own tests, but the integrated application fails after one contract change.
  - Which compatibility test was missing?
- **(S)** End-to-end tests are slow and flaky because every test deploys the entire estate.
  - How would you rebalance component, contract, integration, and journey tests?
- **(L)** How would you design a testing strategy?
- **(A)** How would you govern testing across an enterprise?

---

## 31. Angular-Specific Integration

- **(S)** What is route-level Angular application?
  - How does it work?
- **(S)** What is Module Federation host and remote?
- **(S)** What is Angular Elements?
  - When would you use it?
- **(S)** What are shared Angular runtime trade-offs?
- **(S)** What is a dependency-injection boundary?
  - How does it affect microfrontends?
- **(S)** What is Zone and change-detection compatibility?
  - How would you handle it?
- **(S)** A remote Angular microfrontend fails to initialize when the host already loaded a different Angular version.
  - How would you diagnose and resolve it?
- **(S)** How can Angular applications participate in a microfrontend architecture?
- **(S)** What are the trade-offs of sharing Angular as a singleton dependency?
- **(S)** When would Angular Elements be preferable to Module Federation?
- **(L)** How would you integrate Angular microfrontends?
- **(A)** How would you govern Angular microfrontends across an enterprise?

---

## 32. .NET Integration

- **(S)** What is an ASP.NET Core Backend for Frontend?
  - How would you implement one?
- **(S)** What is YARP?
  - When would you use it?
- **(S)** What is cookie authentication?
  - What is antiforgery protection?
- **(S)** What is per-domain API aggregation?
- **(S)** What is static asset hosting?
  - What is CDN hosting?
- **(S)** How can an ASP.NET Core Backend for Frontend support a microfrontend?
- **(S)** When would YARP be useful in a microfrontend platform?
- **(S)** How should cookie authentication and antiforgery work with a Backend for Frontend?
- **(S)** Should API aggregation occur in the browser, shell, gateway, or Backend for Frontend?
- **(L)** How would you integrate .NET with microfrontends?
- **(A)** How would you govern .NET integration across an enterprise?

---

## 33. Module Federation Internals

- **(S)** What is a host container?
  - What is a remote container?
- **(S)** What is an exposed module?
  - How does it work?
- **(S)** What is a remote entry?
  - What is a manifest?
- **(S)** What are shared dependency scopes?
  - How do they work?
- **(S)** What is version negotiation?
  - How would you diagnose issues?
- **(S)** What is singleton initialization?
- **(S)** What is dynamic remote resolution?
  - How does it work?
- **(S)** What is eager loading?
  - What is lazy loading?
- **(S)** The host and remote require incompatible singleton framework versions.
  - How would you diagnose and resolve version negotiation?
- **(L)** How would you design Module Federation?
- **(A)** How would you govern Module Federation across an enterprise?

---

## 34. Runtime Integration Contracts

- **(S)** What is a bootstrap lifecycle?
  - What is mount?
  - What is update?
  - What is unmount?
- **(S)** What is an input contract?
  - What is an output contract?
- **(S)** What is a route-registration contract?
- **(S)** What is capability discovery?
- **(S)** What is contract versioning?
- **(S)** What is runtime compatibility checking?
- **(S)** What is graceful rejection of incompatible remotes?
- **(S)** A cached shell loads a newly deployed remote with an incompatible contract.
  - How would contract versioning handle version skew?
- **(S)** A remote partially mounts and leaks listeners when navigation occurs.
  - Which lifecycle contract and cleanup tests are missing?
- **(L)** How would you design runtime integration contracts?
- **(A)** How would you govern contracts across an enterprise?

---

## 35. Dependency Strategy

- **(S)** What is share nothing?
  - When would you use it?
- **(S)** What is share stable platform libraries?
- **(S)** What is share framework runtime selectively?
- **(S)** What is a required version range?
- **(S)** What is multiple framework versions?
  - When would you allow them?
- **(S)** What is a singleton conflict?
  - How would you resolve it?
- **(S)** What is a dependency budget?
  - How would you enforce it?
- **(S)** What is upgrade sequencing?
  - How would you manage it?
- **(S)** Sharing every dependency improves bundle size but remote deployments begin breaking each other.
  - Where should the sharing boundary move?
- **(L)** How would you design a dependency strategy?
- **(A)** How would you govern dependencies across an enterprise?

---

## 36. Resilience Patterns

- **(S)** What is a per-microfrontend error boundary?
  - How does it work?
- **(S)** What is a loading timeout?
  - How would you set it?
- **(S)** What is retry with bounded backoff?
- **(S)** What is cached last-known-good version?
- **(S)** What is feature-level fallback?
- **(S)** What is an optional remote?
  - What is a critical remote?
- **(S)** What is circuit breaking in server composition?
- **(S)** What is partial-page degradation?
- **(S)** A remote deployment is unavailable and leaves the whole application blank.
  - How would you isolate loading, timeout, and fallback behavior?
- **(S)** A runtime manifest is unavailable during page load.
  - Should the application use a cached manifest, last-known-good remote, or fail closed?
- **(L)** How would you design resilience?
- **(A)** How would you govern resilience across an enterprise?

---

## 37. Performance Architecture

- **(S)** What is duplicate framework cost?
  - How would you measure it?
- **(S)** What is JavaScript execution budget?
- **(S)** What is a network request waterfall?
  - How would you reduce it?
- **(S)** What is preload?
  - What is prefetch?
- **(S)** What is CDN caching?
  - What is immutable caching?
- **(S)** What is route-level code splitting?
- **(S)** What is shared-chunk cache behavior?
- **(S)** What are Core Web Vitals?
  - Who owns them?
- **(S)** What is a performance budget per microfrontend?
- **(S)** The page downloads three framework runtimes and duplicate utility libraries.
  - How would you identify what to share without creating lockstep upgrades?
- **(S)** Runtime composition creates a network waterfall that harms Largest Contentful Paint.
  - Which loading, prefetch, CDN, and boundary changes would you evaluate?
- **(S)** Every team meets its local bundle budget, but the composed page exceeds the global budget.
  - Who owns aggregate performance?
- **(S)** A rarely used remote is loaded on every page by the shell.
  - How would route-level lazy loading change the design?
- **(S)** Real User Monitoring shows one remote is slow only on low-end mobile devices.
  - Which execution and rendering metrics would you inspect?
- **(L)** How would you design performance architecture?
- **(A)** How would you govern performance across an enterprise?

---

## 38. Server Rendering & Hydration

- **(S)** What is server-side fragment composition?
- **(S)** What is streaming rendering?
- **(S)** What is selective hydration?
  - What is progressive hydration?
- **(S)** What are hydration-order dependencies?
- **(S)** What is server and client version alignment?
- **(S)** What is hydration mismatch recovery?
- **(S)** Who owns SEO?
  - Who owns social metadata?
- **(S)** Server-side composition improves first render but increases origin latency and operational complexity.
  - When is the trade-off justified?
- **(L)** How would you design server rendering?
- **(A)** How would you govern SSR across an enterprise?

---

## 39. Security Architecture

- **(S)** What is runtime-loaded code as a trust boundary?
- **(S)** What is Content Security Policy?
  - How does it apply?
- **(S)** What is Subresource Integrity?
  - What are its limitations with dynamic modules?
- **(S)** What is a trusted artifact registry?
  - What is a manifest?
- **(S)** What is a remote origin allowlist?
- **(S)** What is supply-chain security?
- **(S)** What is cross-origin isolation?
- **(S)** What is iframe sandbox?
  - What is permission policy?
- **(S)** What is DOM-based XSS across integration boundaries?
- **(S)** A compromised remote artifact can read tokens and DOM data from every other domain.
  - How would trust boundaries and token containment change?
- **(S)** A remote hosted on a new CDN origin is blocked by Content Security Policy.
  - How would you update trust without allowing arbitrary remote code?
- **(S)** A remote includes a vulnerable transitive package.
  - How should SBOM, ownership, deployment blocking, and emergency disablement work?
- **(L)** How would you design security architecture?
- **(A)** How would you govern security across an enterprise?

---

## 40. Authentication Architecture

- **(S)** What is OAuth 2.0?
  - What is OpenID Connect?
- **(S)** What is Backend for Frontend token containment?
- **(S)** What is cookie scope?
  - What is SameSite behavior?
- **(S)** What is CSRF protection?
  - How would you implement it?
- **(S)** What is session renewal coordination?
- **(S)** What is logout propagation?
- **(S)** Who enforces authorization?
  - Why must APIs enforce it?
- **(S)** What is step-up authentication?
  - When would you use it?
- **(S)** Each microfrontend stores a copy of the access token in browser storage.
  - How would a Backend for Frontend reduce exposure?
- **(S)** Several microfrontends independently refresh the same session and create a request storm.
  - Which layer should own session renewal?
- **(S)** The shell hides an admin route, but the API accepts requests from ordinary users.
  - Where must authorization be enforced?
- **(S)** Logout clears the shell state but leaves a Backend for Frontend session active.
  - Which browser and server sessions must be terminated?
- **(L)** How would you design authentication architecture?
- **(A)** How would you govern authentication across an enterprise?

---

## 41. Contract Governance

- **(S)** What is a consumer-driven contract?
  - How does it work?
- **(S)** What is schema compatibility?
  - What is type compatibility?
- **(S)** What is additive evolution?
  - Why is it safer?
- **(S)** What is a deprecation window?
  - How would you manage it?
- **(S)** What is a compatibility matrix?
  - How would you maintain it?
- **(S)** What is contract telemetry?
- **(S)** What is ownership and support policy?
- **(S)** All microfrontends pass their own tests, but the integrated application fails after one contract change.
  - Which compatibility test was missing?
- **(S)** A cached shell loads a newly deployed remote with an incompatible contract.
  - How would contract versioning handle version skew?
- **(L)** How would you govern contracts?
- **(A)** How would you build a contract governance model?

---

## 42. Observability

- **(S)** What is microfrontend identification?
  - What is version identification?
- **(S)** What is correlation across shell, remotes, and APIs?
- **(S)** What is client-side error attribution?
- **(S)** What is Real User Monitoring?
- **(S)** What are Core Web Vitals by domain?
- **(S)** What is remote load success?
  - What is remote load latency?
- **(S)** What is a deployment marker?
- **(S)** What is source-map security?
  - What is source-map availability?
- **(S)** A production error has a minified stack trace but no remote version.
  - Which telemetry and source-map metadata should be present?
- **(S)** Synthetic monitoring reports success while real users see remote-load failures in one region.
  - Which real-user and CDN signals would you compare?
- **(L)** How would you design observability?
- **(A)** How would you govern observability across an enterprise?

---

## 43. Advanced State & Communication

- **(S)** What is event schema evolution?
  - How would you manage it?
- **(S)** What is event ordering?
  - What is duplicate handling?
- **(S)** What is a shared server-state cache boundary?
- **(S)** What is an optimistic update across domains?
- **(S)** What is cross-tab communication?
  - What is cross-window communication?
- **(S)** What is URL consistency?
  - Why does it matter?
- **(S)** How would you avoid event-driven hidden coupling?
- **(S)** A user updates a profile in one microfrontend, but another displays stale data.
  - Would you use an event, cache invalidation, or server refetch?
- **(L)** How would you design advanced state and communication?
- **(A)** How would you govern state and communication across an enterprise?

---

## 44. Accessibility & UX Integration

- **(S)** What is focus management after composition?
  - Why does it matter?
- **(S)** What is route announcement?
- **(S)** What is keyboard navigation across boundaries?
- **(S)** What are consistent landmarks and headings?
- **(S)** Who owns modals and overlays?
- **(S)** What is localization?
  - What is right-to-left layout?
- **(S)** What are error and loading-state consistency?
- **(S)** Screen-reader focus is lost when a remote is dynamically mounted.
  - Which shell and lifecycle responsibilities apply?
- **(S)** Each team implements modals independently, producing z-index and focus-management failures.
  - What belongs in shared platform primitives?
- **(S)** One microfrontend uses a different localization library and formats dates inconsistently.
  - Which contract should standardize locale context?
- **(L)** How would you design accessibility?
- **(A)** How would you govern accessibility across an enterprise?

---

## 45. Advanced Testing

- **(S)** What is a contract fixture?
  - How would you use it?
- **(S)** What is a compatibility suite?
  - When would you run it?
- **(S)** What is an ephemeral integration environment?
  - How would you use it?
- **(S)** What is version-skew testing?
  - How would you test it?
- **(S)** What is remote outage injection?
  - What is latency injection?
- **(S)** What is a browser matrix?
  - What is a device matrix?
- **(S)** What is synthetic critical-journey monitoring?
- **(S)** What is production canary verification?
- **(S)** A canary remote causes errors only when paired with an older cached shell.
  - How would you test and observe version combinations?
- **(L)** How would you design advanced testing?
- **(A)** How would you govern testing across an enterprise?

---

## 46. Migration Patterns

- **(S)** What is Strangler Fig at route boundaries?
  - How does it work?
- **(S)** What is monolith shell with extracted domains?
- **(S)** What is new shell around legacy routes?
- **(S)** When would you use an iframe as temporary isolation?
- **(S)** What is an Anti-Corruption Layer?
- **(S)** What is shared session during coexistence?
- **(S)** What is data and API disentanglement?
- **(S)** What is removing temporary compatibility layers?
- **(S)** A large SPA must be modernized while features continue shipping.
  - Which route should be extracted first, and how would Strangler migration work?
- **(S)** A legacy Angular application and a new framework must coexist.
  - Would route isolation, Web Components, Module Federation, or iframes fit best?
- **(L)** How would you design a migration?
- **(A)** How would you govern migration across an enterprise?

---

## 47. Architecture Fitness Assessment

- **(S)** What is team autonomy gained?
  - How would you measure it?
- **(S)** What is independent deployment achieved?
  - How would you verify it?
- **(S)** What is change coupling reduced?
- **(S)** What is user-experience consistency?
- **(S)** What is runtime reliability?
  - How would you measure it?
- **(S)** What is performance cost?
- **(S)** What is platform overhead?
  - What is cognitive overhead?
- **(S)** How would you prove that microfrontends improved lead time and failure isolation enough to justify their runtime cost?
- **(L)** How would you assess architecture fitness?
- **(A)** How would you govern architecture fitness across an enterprise?

---

## 48. Boundary Evolution

- **(S)** What is change-frequency analysis?
  - How would you use it?
- **(S)** What is team ownership?
  - What is domain language?
- **(S)** What are shared user journeys?
  - How do they affect boundaries?
- **(S)** When would you merge or split?
  - What signals would you use?
- **(S)** How would you avoid permanent accidental boundaries?
- **(S)** An organization has fifty microfrontends and high platform cost but little release autonomy.
  - Which boundaries or services would you consolidate?
- **(L)** How would you evolve boundaries?
- **(A)** How would you govern boundary evolution?

---

## 49. Composition-Strategy Selection

- **(S)** When would you choose route-level composition?
  - When component-level?
- **(S)** When would you choose runtime composition?
  - When build-time?
- **(S)** When would you choose client-side composition?
  - When server-side?
- **(S)** When would you choose Web Components?
  - When framework modules?
- **(S)** When would you use iframes?
- **(S)** When would you use a hybrid architecture?
- **(S)** How do you choose the right microfrontend granularity?
- **(S)** How do you choose between route, component, server, and iframe composition?
- **(L)** How would you select a composition strategy?
- **(A)** How would you govern composition strategy across an enterprise?

---

## 50. Platform Engineering

- **(S)** What is a microfrontend template?
  - Why is it useful?
- **(S)** What is a local development environment?
  - How would you set it up?
- **(S)** What is a runtime manifest service?
  - How does it work?
- **(S)** What is a standard shell contract?
- **(S)** What are observability defaults?
- **(S)** What are security guardrails?
  - What are performance guardrails?
- **(S)** What is self-service deployment?
- **(S)** A central platform team controls every remote registration and release.
  - How would you preserve governance without recreating a bottleneck?
- **(L)** How would you build a platform?
- **(A)** How would you govern platform engineering?

---

## 51. Release Governance

- **(S)** What is independent ownership?
- **(S)** What are contract compatibility checks?
- **(S)** What is artifact provenance?
- **(S)** What is progressive rollout?
- **(S)** What is automated rollback?
- **(S)** What is emergency remote disablement?
- **(S)** What is version and support lifecycle?
- **(S)** A rollback restores JavaScript but stale HTML still references the failed artifact.
  - How would cache strategy and immutable versioning prevent this?
- **(L)** How would you govern releases?
- **(A)** How would you build a release governance model?

---

## 52. Design-System Governance

- **(S)** Who owns the design system?
  - Product or engineering?
- **(S)** What are stable primitives?
  - What are domain components?
- **(S)** How do you ensure accessibility compliance?
- **(S)** What is token evolution?
  - How would you manage it?
- **(S)** What is adoption telemetry?
- **(S)** What is an exception process?
- **(S)** Design-system updates require all teams to release simultaneously.
  - How would versioning and backward compatibility improve autonomy?
- **(L)** How would you govern a design system?
- **(A)** How would you build design-system governance?

---

## 53. Operational Ownership

- **(S)** What is a domain-specific SLO?
  - How would you define one?
- **(S)** What is frontend on-call responsibility?
- **(S)** What is error-budget policy?
- **(S)** What is cross-team incident coordination?
- **(S)** What is version-level diagnostics?
- **(S)** What is post-incident contract improvement?
- **(S)** A production error has a minified stack trace but no remote version.
  - Which telemetry and source-map metadata should be present?
- **(L)** How would you establish operational ownership?
- **(A)** How would you govern operations across an enterprise?

---

## 54. Performance Governance

- **(S)** What is a global performance budget?
  - What is a per-domain budget?
- **(S)** What is a shared dependency policy?
- **(S)** What is real-user performance attribution?
- **(S)** What is slow-remote containment?
- **(S)** What is mobile and constrained-network testing?
- **(S)** How would you prevent a tragedy of the commons?
- **(S)** Every team meets its local bundle budget, but the composed page exceeds the global budget.
  - Who owns aggregate performance?
- **(L)** How would you govern performance?
- **(A)** How would you build a performance governance model?

---

## 55. Security Governance

- **(S)** What is a trusted remote publisher?
- **(S)** What is shell and manifest trust?
- **(S)** What is browser token policy?
- **(S)** Who owns Content Security Policy?
- **(S)** What are third-party dependency controls?
- **(S)** What is cross-team threat modeling?
- **(S)** What is incident revocation of remote artifacts?
- **(S)** A compromised remote artifact can read tokens and DOM data from every other domain.
  - How would trust boundaries and token containment change?
- **(L)** How would you govern security?
- **(A)** How would you build a security governance model?

---

## 56. Organizational Design

- **(S)** What is a stream-aligned team?
  - How does it own a microfrontend?
- **(S)** What is a frontend platform team?
- **(S)** What is an enabling team?
- **(S)** What is a community of practice?
- **(S)** What are team APIs and contracts?
- **(S)** How would you avoid central approval bottlenecks?
- **(S)** Leadership wants teams to choose any frontend framework.
  - Which interoperability, hiring, performance, and support costs would you make explicit?
- **(L)** How would you design the organization?
- **(A)** How would you govern organizational design?

---

## 57. Simplification Decisions

- **(S)** When would you recombine tightly coupled microfrontends?
- **(S)** When would you move stable code to shared packages?
- **(S)** When would you retire unused integration mechanisms?
- **(S)** When would you standardize frameworks?
- **(S)** When would you choose a modular frontend instead?
- **(S)** An organization has fifty microfrontends and high platform cost but little release autonomy.
  - Which boundaries or services would you consolidate?
- **(S)** A team proposes microfrontends primarily to use different frameworks.
  - How would you evaluate the proposal?
- **(L)** How would you simplify a microfrontend architecture?
- **(A)** How would you govern simplification across an enterprise?

---

## 58. Architecture Decision Framework

- **(S)** What is organizational scale?
  - How does it influence the decision?
- **(S)** What is domain boundary?
  - How does it influence the decision?
- **(S)** What is release independence?
  - How does it influence the decision?
- **(S)** What are runtime constraints?
  - What are performance constraints?
- **(S)** What are security requirements?
  - What are compliance requirements?
- **(S)** What is platform maturity?
  - How does it influence the decision?
- **(S)** What is total cost of ownership?
- **(S)** A company has one frontend team but wants microfrontends for future scaling.
  - What simpler architecture would you recommend now?
- **(L)** How would you make architecture decisions?
- **(A)** How would you govern architecture decisions across an enterprise?

---

## 59. Reference Architecture

- **(S)** What is a lightweight Application Shell?
- **(S)** What are route-oriented domain microfrontends?
- **(S)** What is a runtime artifact manifest?
- **(S)** What are versioned integration contracts?
- **(S)** What is a shared design-system primitive?
- **(S)** What is a domain-aligned Backend for Frontend?
- **(S)** What is central observability?
  - What are central policy guardrails?
- **(S)** A global product requires regional CDN delivery and tenant-specific capabilities.
  - How would manifests, caching, and feature policy work?
- **(L)** How would you design a reference architecture?
- **(A)** How would you govern reference architecture across an enterprise?

---

## 60. Enterprise Composition Model

- **(S)** What are approved composition strategies?
- **(S)** What is route ownership?
  - What is namespace ownership?
- **(S)** What is remote registration?
- **(S)** What is contract governance?
  - What is manifest governance?
- **(S)** How would you isolate legacy and third-party components?
- **(S)** What are failure-containment standards?
- **(S)** A central platform team controls every remote registration and release.
  - How would you preserve governance without recreating a bottleneck?
- **(L)** How would you design an enterprise composition model?
- **(A)** How would you govern composition across an enterprise?

---

## 61. Frontend Platform Architecture

- **(S)** What is a build template?
  - What is a deployment template?
- **(S)** What is CDN and artifact lifecycle?
- **(S)** What is local orchestration?
- **(S)** What is environment configuration?
- **(S)** What is identity and session integration?
- **(S)** What is telemetry?
  - What are source maps?
- **(S)** What is a golden path?
  - What are escape hatches?
- **(S)** A central platform team controls every remote registration and release.
  - How would you preserve governance without recreating a bottleneck?
- **(L)** How would you design a frontend platform?
- **(A)** How would you govern frontend platform architecture?

---

## 62. API & Data Architecture

- **(S)** What is domain API ownership?
- **(S)** What is a Backend for Frontend boundary?
- **(S)** What is cross-domain query composition?
- **(S)** How would you avoid browser-side backend orchestration?
- **(S)** What is a cache model?
  - What is a consistency model?
- **(S)** What is data privacy?
  - What are tenant boundaries?
- **(S)** Should API aggregation occur in the browser, shell, gateway, or Backend for Frontend?
- **(L)** How would you design API and data architecture?
- **(A)** How would you govern API and data architecture?

---

## 63. Reliability Architecture

- **(S)** What is a critical microfrontend?
  - What is an optional microfrontend?
- **(S)** What is a last-known-good artifact?
- **(S)** What is manifest availability?
  - What is CDN availability?
- **(S)** What is partial-page fallback?
- **(S)** What is regional delivery?
- **(S)** What is dependency failure testing?
- **(S)** What are disaster-recovery exercises?
- **(S)** A remote deployment is unavailable and leaves the whole application blank.
  - How would you isolate loading, timeout, and fallback behavior?
- **(L)** How would you design reliability architecture?
- **(A)** How would you govern reliability across an enterprise?

---

## 64. Security Architecture (Senior)

- **(S)** What is a trust level for first-party remotes?
  - What is a trust level for third-party remotes?
- **(S)** What are signed artifacts?
  - What are signed manifests?
- **(S)** What is Content Security Policy?
- **(S)** What is session containment?
  - What is token containment?
- **(S)** What is remote-origin isolation?
- **(S)** What is supply-chain control?
- **(S)** What is security event correlation?
- **(S)** A compromised remote artifact can read tokens and DOM data from every other domain.
  - How would trust boundaries and token containment change?
- **(S)** A remote hosted on a new CDN origin is blocked by Content Security Policy.
  - How would you update trust without allowing arbitrary remote code?
- **(L)** How would you design security architecture?
- **(A)** How would you govern security across an enterprise?

---

## 65. Performance Architecture (Senior)

- **(S)** What is an initial-load budget?
- **(S)** What is runtime sharing?
  - What is framework sharing?
- **(S)** What is an edge strategy?
  - What is a CDN strategy?
- **(S)** What is SSR?
  - What is hydration?
- **(S)** What is a request budget?
  - What is an execution budget?
- **(S)** What are user-centric performance SLOs?
- **(S)** How would you govern against aggregate regression?
- **(S)** Every team meets its local bundle budget, but the composed page exceeds the global budget.
  - Who owns aggregate performance?
- **(L)** How would you design performance architecture?
- **(A)** How would you govern performance across an enterprise?

---

## 66. Migration Architecture (Senior)

- **(S)** What is capability-based extraction order?
- **(S)** What is Strangler routing?
- **(S)** What is a shared platform introduced incrementally?
- **(S)** What is session continuity?
  - What is navigation continuity?
- **(S)** What is parallel operation?
  - What is rollback?
- **(S)** What are exit criteria for legacy integration?
- **(S)** A large SPA must be modernized while features continue shipping.
  - Which route should be extracted first, and how would Strangler migration work?
- **(S)** A legacy Angular application and a new framework must coexist.
  - Would route isolation, Web Components, Module Federation, or iframes fit best?
- **(L)** How would you design migration architecture?
- **(A)** How would you govern migration across an enterprise?

---

## 67. Architecture Outcomes

- **(S)** What is team autonomy?
  - How would you measure it?
- **(S)** What is deployment frequency?
- **(S)** What is change failure isolation?
- **(S)** What is lead time?
- **(S)** What is user experience?
- **(S)** What is performance?
- **(S)** What is security?
- **(S)** What is operating cost?
- **(S)** How would you prove that microfrontends improved lead time and failure isolation enough to justify their runtime cost?
- **(L)** How would you define architecture outcomes?
- **(A)** How would you measure architecture success?

---

## 68. Scenario-Based Questions — Boundaries & Design Decisions

**S1. Always Change Together**
Two proposed microfrontends always change together and share one release deadline.
- Should they remain separate?
- What would you recommend?

**S2. Widget Granularity**
A team wants one microfrontend for every dashboard widget.
- How would you evaluate granularity, ownership, and runtime cost?
- What would you change?

**S3. Checkout Crosses Domains**
Checkout crosses catalog, cart, pricing, and payment domains on one page.
- Where would you place composition and workflow ownership?
- What would you design?

**S4. Settings Routes**
A settings area has many routes but one team and one deployment cadence.
- Would route count alone justify multiple microfrontends?
- What would you recommend?

**S5. Shell Becomes Monolith**
A shared header contains increasingly complex business rules from every domain.
- How would you keep the shell from becoming a frontend monolith?
- What would you change?

**S6. Boundary Confusion**
Teams disagree whether a boundary should follow UI layout or backend services.
- Which business and change-coupling signals would you use?
- What would you recommend?

**S7. No Business Capability**
A microfrontend only wraps shared components and owns no business capability.
- What evidence would justify keeping it independent?
- What would you do?

**S8. Future Scaling**
A company has one frontend team but wants microfrontends for future scaling.
- What simpler architecture would you recommend now?
- What would you do?

---

## 69. Scenario-Based Questions — Runtime Composition & Failure Scenarios

**S9. Blank Application**
A remote deployment is unavailable and leaves the whole application blank.
- How would you isolate loading, timeout, and fallback behavior?
- What would you implement?

**S10. Bad Remote Release**
A bad remote release breaks only one route.
- How would immutable artifacts, manifests, canaries, and rollback limit impact?
- What would you change?

**S11. Incompatible Singleton Versions**
The host and remote require incompatible singleton framework versions.
- How would you diagnose and resolve version negotiation?
- What would you change?

**S12. Version Skew**
A cached shell loads a newly deployed remote with an incompatible contract.
- How would contract versioning handle version skew?
- What would you implement?

**S13. Manifest Unavailable**
A runtime manifest is unavailable during page load.
- Should the application use a cached manifest, last-known-good remote, or fail closed?
- What would you recommend?

**S14. Partial Mount and Leak**
A remote partially mounts and leaks listeners when navigation occurs.
- Which lifecycle contract and cleanup tests are missing?
- What would you fix?

**S15. Slow Optional Widget**
One optional widget is slow and delays the entire server-rendered page.
- How would fragment deadlines and streaming change composition?
- What would you change?

**S16. CDN Configuration Failure**
A remote works in local development but fails behind the production CDN.
- Which origin, MIME type, CSP, caching, and public-path settings would you inspect?
- What would you fix?

---

## 70. Scenario-Based Questions — State, Routing & Communication

**S17. Global Store Mutation**
Several microfrontends mutate one global Redux store and every schema change requires coordinated releases.
- How would you restore domain ownership?
- What would you change?

**S18. Event Name Collision**
Two microfrontends emit events with the same name but incompatible payloads.
- How would you version and govern event contracts?
- What would you change?

**S19. Stale Profile Data**
A user updates a profile in one microfrontend, but another displays stale data.
- Would you use an event, cache invalidation, or server refetch?
- What would you choose?

**S20. Duplicate Navigation**
The shell and a remote both control browser history, causing duplicate navigation and broken back buttons.
- How should routing ownership change?
- What would you fix?

**S21. Deep Link 404**
Deep links work from in-app navigation but return `404` on browser refresh.
- Which CDN or server routing rule is missing?
- What would you fix?

**S22. Event Bus Chaos**
An event bus contains dozens of undocumented events and hidden workflows.
- When should communication move to explicit contracts or backend orchestration?
- What would you change?

**S23. Global Store Proposal**
A shared store is proposed for authentication, cart, theme, and all domain data.
- Which state is truly global?
- What would you recommend?

**S24. Atomic Interaction Across Boundaries**
Two teams need an atomic user interaction across their microfrontends.
- Does that indicate a misplaced boundary?
- What would you do?

---

## 71. Scenario-Based Questions — Styling, Accessibility & UX

**S25. Global CSS Leakage**
A remote's global CSS changes buttons in every other domain.
- Which isolation and design-system strategies would you apply?
- What would you change?

**S26. Independent Modals**
Each team implements modals independently, producing z-index and focus-management failures.
- What belongs in shared platform primitives?
- What would you change?

**S27. Shadow DOM Theme Ignored**
A Shadow DOM component ignores the product theme and accessibility tooling.
- How would you balance isolation with shared tokens and semantics?
- What would you change?

**S28. Design System Lockstep**
Design-system updates require all teams to release simultaneously.
- How would versioning and backward compatibility improve autonomy?
- What would you change?

**S29. Focus Lost on Mount**
Screen-reader focus is lost when a remote is dynamically mounted.
- Which shell and lifecycle responsibilities apply?
- What would you fix?

**S30. Inconsistent Localization**
One microfrontend uses a different localization library and formats dates inconsistently.
- Which contract should standardize locale context?
- What would you change?

**S31. Broken-Looking Fallback**
A fallback UI is technically functional but makes the page look broken.
- How would product-wide loading and error patterns help?
- What would you change?

---

## 72. Scenario-Based Questions — Performance & Scalability

**S32. Duplicate Runtimes**
The page downloads three framework runtimes and duplicate utility libraries.
- How would you identify what to share without creating lockstep upgrades?
- What would you change?

**S33. Network Waterfall**
Runtime composition creates a network waterfall that harms Largest Contentful Paint.
- Which loading, prefetch, CDN, and boundary changes would you evaluate?
- What would you change?

**S34. Aggregate Budget Exceeded**
Every team meets its local bundle budget, but the composed page exceeds the global budget.
- Who owns aggregate performance?
- What would you change?

**S35. Rarely Used Remote Loaded Always**
A rarely used remote is loaded on every page by the shell.
- How would route-level lazy loading change the design?
- What would you change?

**S36. Sharing Breaks Independence**
Sharing every dependency improves bundle size but remote deployments begin breaking each other.
- Where should the sharing boundary move?
- What would you change?

**S37. Slow on Low-End Mobile**
Real User Monitoring shows one remote is slow only on low-end mobile devices.
- Which execution and rendering metrics would you inspect?
- What would you change?

**S38. SSR Trade-Off**
Server-side composition improves first render but increases origin latency and operational complexity.
- When is the trade-off justified?
- What would you recommend?

**S39. BFF Overload**
A popular route overloads its Backend for Frontend while other domains remain healthy.
- How would independent scaling and caching help?
- What would you change?

---

## 73. Scenario-Based Questions — Security & Authentication

**S40. Compromised Remote**
A compromised remote artifact can read tokens and DOM data from every other domain.
- How would trust boundaries and token containment change?
- What would you change?

**S41. Tokens in Browser Storage**
Each microfrontend stores a copy of the access token in browser storage.
- How would a Backend for Frontend reduce exposure?
- What would you change?

**S42. Untrusted Partner UI**
An untrusted partner UI must appear inside the product.
- Would an iframe sandbox provide an appropriate isolation boundary?
- What would you recommend?

**S43. CSP Blocks New CDN**
A remote hosted on a new CDN origin is blocked by Content Security Policy.
- How would you update trust without allowing arbitrary remote code?
- What would you change?

**S44. Admin Route Hidden but API Open**
The shell hides an admin route, but the API accepts requests from ordinary users.
- Where must authorization be enforced?
- What would you fix?

**S45. Session Refresh Storm**
Several microfrontends independently refresh the same session and create a request storm.
- Which layer should own session renewal?
- What would you change?

**S46. Vulnerable Transitive Package**
A remote includes a vulnerable transitive package.
- How should SBOM, ownership, deployment blocking, and emergency disablement work?
- What would you change?

**S47. Logout Incomplete**
Logout clears the shell state but leaves a Backend for Frontend session active.
- Which browser and server sessions must be terminated?
- What would you fix?

---

## 74. Scenario-Based Questions — Testing & Production Troubleshooting

**S48. Contract Change Breaks Integration**
All microfrontends pass their own tests, but the integrated application fails after one contract change.
- Which compatibility test was missing?
- What would you change?

**S49. Slow Flaky E2E**
End-to-end tests are slow and flaky because every test deploys the entire estate.
- How would you rebalance component, contract, integration, and journey tests?
- What would you change?

**S50. No Remote Version in Stack Trace**
A production error has a minified stack trace but no remote version.
- Which telemetry and source-map metadata should be present?
- What would you change?

**S51. Canary with Older Shell**
A canary remote causes errors only when paired with an older cached shell.
- How would you test and observe version combinations?
- What would you change?

**S52. Visual Regression from Three Widgets**
Visual regressions occur only when three independently developed widgets share a page.
- Where should composed-page testing run?
- What would you change?

**S53. Tenant-Specific Remote Failure**
A remote fails only for one tenant's configuration.
- How would correlation, feature flags, and runtime metadata support diagnosis?
- What would you change?

**S54. Synthetic vs Real User**
Synthetic monitoring reports success while real users see remote-load failures in one region.
- Which real-user and CDN signals would you compare?
- What would you change?

**S55. Rollback with Stale HTML**
A rollback restores JavaScript but stale HTML still references the failed artifact.
- How would cache strategy and immutable versioning prevent this?
- What would you fix?

---

## 75. Scenario-Based Questions — Migration & Senior Architecture

**S56. Large SPA Modernization**
A large SPA must be modernized while features continue shipping.
- Which route should be extracted first, and how would Strangler migration work?
- What would you do first?

**S57. Legacy and New Framework Coexistence**
A legacy Angular application and a new framework must coexist.
- Would route isolation, Web Components, Module Federation, or iframes fit best?
- What would you recommend?

**S58. Shared Backend and Release Train**
The extracted microfrontends still share one backend database, global state, and release train.
- Has meaningful independence been achieved?
- What would you change?

**S59. Fifty Microfrontends High Cost**
An organization has fifty microfrontends and high platform cost but little release autonomy.
- Which boundaries or services would you consolidate?
- What would you do?

**S60. Framework Freedom**
Leadership wants teams to choose any frontend framework.
- Which interoperability, hiring, performance, and support costs would you make explicit?
- What would you recommend?

**S61. Central Platform Bottleneck**
A central platform team controls every remote registration and release.
- How would you preserve governance without recreating a bottleneck?
- What would you change?

**S62. Global Product Regional Delivery**
A global product requires regional CDN delivery and tenant-specific capabilities.
- How would manifests, caching, and feature policy work?
- What would you design?

**S63. Proving Value**
How would you prove that microfrontends improved lead time and failure isolation enough to justify their runtime cost?
- What metrics would you use?
- What would you measure?

---

## 76. Code Reading & Debugging

Read each snippet. What is wrong, and how would you fix it?

**(S)** Remote not loading
```javascript
const remote = await import("remote/Module");
// Remote fails silently when CDN is down
```

**(S)** Global CSS leak
```css
/* In a microfrontend */
button {
    background: red;
    padding: 20px;
}
```

**(S)** Shared mutable store
```javascript
// Shared store across microfrontends
export const store = {
    user: null,
    cart: [],
    theme: "light"
};
```

**(S)** Event bus without contract
```javascript
// Microfrontend A
window.dispatchEvent(new CustomEvent("data-updated", { detail: data }));

// Microfrontend B
window.addEventListener("data-updated", (e) => {
    updateUI(e.detail); // No schema validation
});
```

**(S)** Direct import across boundaries
```javascript
// Microfrontend A imports from Microfrontend B
import { formatDate } from "../microfrontend-b/utils";
```

**(S)** Duplicate framework
```javascript
// Shell loads Angular 20
// Remote loads Angular 18
```

**(S)** No error boundary
```javascript
const RemoteComponent = React.lazy(() => import("remote/Component"));
// No Suspense or error boundary
```

**(S)** Shell owns all routes
```javascript
// Shell hardcodes every route
const routes = [
    { path: "/catalog", component: Catalog },
    { path: "/cart", component: Cart },
    { path: "/checkout", component: Checkout }
];
```

**(S)** Remote owns root route
```javascript
// Remote tries to control root path
const routes = [{ path: "/", component: RemoteRoot }];
```

**(S)** Session refresh per microfrontend
```javascript
// Each microfrontend refreshes token independently
setInterval(() => refreshToken(), 60000);
```

**(S)** Token in localStorage
```javascript
localStorage.setItem("access_token", token);
```

**(S)** Missing CSP for remote origin
```html
<meta http-equiv="Content-Security-Policy"
      content="script-src 'self'">
<!-- Remote loaded from cdn.example.com blocked -->
```

**(S)** No manifest versioning
```json
{
    "remotes": {
        "catalog": "https://cdn.example.com/catalog/latest/remoteEntry.js"
    }
}
```

**(S)** Stale cache after deploy
```javascript
// Immutable artifact not used
const remoteUrl = "https://cdn.example.com/catalog/remoteEntry.js";
```

**(S)** Remote without cleanup
```javascript
export function mount(element) {
    element.innerHTML = template;
    element.addEventListener("click", handleClick);
}
// No unmount function
```

**(S)** Shared dependency lockstep
```json
{
    "shared": {
        "react": { "singleton": true, "requiredVersion": "18.0.0" }
    }
}
```

**(S)** Shell business logic
```javascript
// Shell contains business rules
if (user.role === "admin" && cart.total > 1000) {
    applyDiscount();
}
```

**(S)** No loading fallback
```javascript
const Remote = React.lazy(() => import("remote/App"));
// No Suspense fallback
```

**(S)** Missing correlation ID
```javascript
// Remote error logged without correlation
console.error("Remote failed");
```

**(S)** Design system forced upgrade
```json
{
    "dependencies": {
        "@company/design-system": "5.0.0"
    }
}
// All teams must upgrade simultaneously
```

---

## 77. Real-World Scenario Scripts

**S64. The Blank Page**
A remote deployment failure leaves the entire application blank.
- How would you investigate?
- What would you fix?
- How would you prevent recurrence?

**S65. The Duplicate Runtime**
Three framework runtimes are downloaded on every page.
- How would you diagnose?
- What would you change?
- How would you prevent?

**S66. The Global Store Chaos**
A shared store causes coordinated releases.
- How would you diagnose?
- What would you change?
- How would you migrate?

**S67. The CSS Leak**
One microfrontend's CSS breaks others.
- How would you investigate?
- What would you fix?
- How would you prevent?

**S68. The Contract Break**
A remote contract change breaks the shell.
- How would you detect?
- What would you fix?
- How would you prevent?

**S69. The Token Exposure**
Tokens are stored insecurely across microfrontends.
- How would you migrate?
- What would you change?
- How would you verify?

**S70. The Slow Remote**
One remote slows the entire page.
- How would you diagnose?
- What would you change?
- How would you prevent?

**S71. The Version Skew**
A cached shell loads an incompatible remote.
- How would you detect?
- What would you fix?
- How would you prevent?

**S72. The Broken Back Button**
Navigation history is corrupted.
- How would you investigate?
- What would you fix?
- How would you prevent?

**S73. The Event Bus Sprawl**
Dozens of undocumented events create hidden coupling.
- How would you map?
- What would you change?
- How would you prevent?

**S74. The Design System Bottleneck**
Every design-system change requires coordinated releases.
- How would you diagnose?
- What would you change?
- How would you prevent?

**S75. The Security Incident**
A remote artifact is compromised.
- How would you contain?
- What would you investigate?
- How would you prevent?

**S76. The Migration Decision**
A monolith must be modernized incrementally.
- How would you identify boundaries?
- What would you migrate first?
- How would you validate?

**S77. The Governance Bottleneck**
A central team controls every release.
- How would you diagnose?
- What would you change?
- How would you measure progress?

**S78. The Performance Budget**
The composed page exceeds its performance budget.
- How would you identify the cause?
- What would you optimize?
- How would you prevent?

**S79. The Observability Gap**
You cannot identify the failing microfrontend.
- What would you add?
- How would you propagate it?
- How would you visualize it?

**S80. The Simplification Decision**
Fifty microfrontends create high cost and low autonomy.
- How would you assess?
- What would you consolidate?
- How would you govern simplification?

---