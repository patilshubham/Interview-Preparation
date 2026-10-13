# Microfrontends Design & Architecture Patterns — Interview Question Bank

**Purpose:** A curated interview bank covering microfrontend fundamentals, boundary design, composition, runtime integration, state and communication, security, performance, delivery, migration, and organizational architecture. It is intended for engineers, senior engineers, technical leads, and software architects.

**How to use:** Difficulty markers describe the expected depth: [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Scenario questions assess diagnosis, trade-offs, and engineering judgment. Code questions ask candidates to critique behavior and propose changes; they do not assume that every example has one universally correct solution. Choose questions relevant to the role rather than treating the bank as a checklist. General microservices, DDD, .NET, Angular, and application-security fundamentals may be covered in separate banks; this guide focuses on their implications for microfrontend architecture.

## Table of Contents

1. [Frontend Fundamentals & Microfrontend Concepts](#1-frontend-fundamentals--microfrontend-concepts)
2. [When to Use (and Not Use) Microfrontends](#2-when-to-use-and-not-use-microfrontends)
3. [Boundary Design & Decomposition](#3-boundary-design--decomposition)
4. [Core Architecture Elements & Composition Strategies](#4-core-architecture-elements--composition-strategies)
5. [Shell Design, Routing & Navigation](#5-shell-design-routing--navigation)
6. [Communication, State & UI Consistency](#6-communication-state--ui-consistency)
7. [Client-Side & Build-Time Composition](#7-client-side--build-time-composition)
8. [Server-Side, Edge & Iframe Composition](#8-server-side-edge--iframe-composition)
9. [Shared Dependencies & Module Federation](#9-shared-dependencies--module-federation)
10. [Integration Contracts & Runtime Lifecycle](#10-integration-contracts--runtime-lifecycle)
11. [Authentication, Security & Isolation](#11-authentication-security--isolation)
12. [CSS Isolation & Accessibility](#12-css-isolation--accessibility)
13. [Deployment, Observability & Resilience](#13-deployment-observability--resilience)
14. [Performance Architecture](#14-performance-architecture)
15. [Testing Strategy](#15-testing-strategy)
16. [Migration & Modernization](#16-migration--modernization)
17. [Framework Integration (Angular & .NET)](#17-framework-integration-angular--net)
18. [Architecture Fitness, Evolution & Simplification](#18-architecture-fitness-evolution--simplification)
19. [Organizational Design & Platform Engineering](#19-organizational-design--platform-engineering)
20. [Code Reading & Debugging](#20-code-reading--debugging)
21. [Scenario-Based Interviews](#21-scenario-based-interviews)

---

## 1. Frontend Fundamentals & Microfrontend Concepts

### Q1.1 [J] — Component-Based Development

**What problem does component-based frontend development solve, and how do components differ from independently deployable applications?**

- Explain composition, reuse, encapsulation, and the limits of component-level ownership.
- Identify when a normal component or package is sufficient and when a separately delivered application may be justified.

### Q1.2 [J] — Modules, Packages, and Bundles

**How do JavaScript modules, packages, and build bundles differ, and why does the distinction matter in a microfrontend system?**

- Explain source-level imports versus package boundaries and deployable artifacts.
- Discuss how build-time dependencies differ from code loaded from a remote at runtime.

### Q1.3 [M] — Client-Side Routing and Browser Navigation

**How does client-side routing interact with browser history, direct navigation, refreshes, and server/CDN routing?**

- Explain deep-link handling, the History API, and why a client route can work in-app but fail on refresh.
- Distinguish client-side route resolution from the server's responsibility to deliver the application entry point or the correct resource.

### Q1.4 [M] — Caching Layers

**How do browser caching, CDN caching, and application-level caching differ in a composed frontend?**

- Discuss cache keys, freshness, invalidation, immutable assets, and mutable entry points such as HTML or manifests.
- Explain how stale shell code and newly deployed remotes can produce version skew.

### Q1.5 [S] — Microfrontend Definition and Independence

**What makes a frontend independently owned and deployable, and how would you distinguish meaningful autonomy from merely splitting a codebase?**

- Discuss ownership of code, delivery pipeline, runtime integration contract, production support, and release decisions.
- Explain why separate repositories or bundles alone do not prove independent delivery.

### Q1.6 [S] — Business and Organizational Alignment

**How do business capabilities, bounded contexts, and team ownership influence microfrontend design?**

- Explain how domain language and change patterns can inform boundaries without requiring a one-to-one mapping to backend services.
- Discuss the risk of copying backend service topology directly into the UI.

### Q1.7 [L] (Scenario) — Establishing a Shared Definition

**Scenario:** Teams across an organization call independently built widgets, shared packages, and route-based applications “microfrontends,” although these arrangements have different ownership and release properties.

**Question:** How would you establish a useful architectural definition and adoption criteria without turning terminology into a bureaucratic exercise?

- Which minimum characteristics would you require, and which implementation choices would remain flexible?
- How would you make ownership, production accountability, and independent release claims verifiable?
- What would you do when a design is better described as a modular monolith or shared component library?

---

## 2. When to Use (and Not Use) Microfrontends

### Q2.1 [J] — Appropriate Use Cases

**What organizational or product problems can microfrontends solve, and what outcomes should improve if the architecture is successful?**

- Relate the design to team autonomy, independent delivery, incremental modernization, or genuinely different product lifecycles.
- Distinguish the expected benefit from the implementation mechanism.

### Q2.2 [M] — Costs and Constraints

**What new costs do microfrontends introduce compared with a well-structured single frontend?**

- Consider duplicated runtime and dependencies, integration contracts, cross-boundary testing, design consistency, observability, platform support, and operational ownership.
- Explain how these costs change with the number of teams, remotes, routes, and shared dependencies.

### Q2.3 [S] (Scenario) — One Team, One Product

**Scenario:** A company has one frontend team, one release cadence, a relatively small product, and no immediate organizational constraint, but proposes microfrontends to prepare for future growth.

**Question:** Would you adopt microfrontends now, choose a modular frontend, or prepare an extraction path for later? Defend your recommendation.

- What evidence would justify the added complexity today?
- Which signals—such as change coupling, release contention, ownership changes, or lead time—would prompt reassessment?
- How would you keep future extraction feasible without building speculative infrastructure?

### Q2.4 [M] — Tightly Coupled Journeys

**Why are some end-to-end user journeys difficult to split across independently delivered frontend teams?**

- Discuss shared validation, transactional workflows, cross-domain state, user-perceived consistency, and coordinated changes.
- Explain how a journey owner or composition layer can coordinate the experience without owning every domain's business rules.

### Q2.5 [S] — Framework Diversity as a Motivation

**When is framework diversity a legitimate constraint, and why is “each team may choose any framework” insufficient as an architecture strategy?**

- Weigh migration constraints, specialized capabilities, hiring and support costs, runtime weight, interoperability, accessibility, and debugging complexity.
- Explain why common web standards do not eliminate all framework-runtime or lifecycle differences.

### Q2.6 [S] — Platform Readiness

**What platform capabilities are needed before independent microfrontend delivery becomes operationally sustainable?**

- Consider CI/CD templates, artifact hosting, runtime discovery, compatibility policies, observability, security controls, local integration, rollback, and team support.
- Separate minimum viable platform capabilities from features that can be added as evidence justifies them.

### Q2.7 [L] (Scenario) — Architecture Decision Record

**Scenario:** Two senior teams disagree about adopting microfrontends. One emphasizes autonomy and modernization; the other expects higher operational and user-experience costs.

**Question:** How would you run the evaluation and record a defensible architecture decision?

- Compare a modular monolith, route-based extraction, build-time composition, and runtime composition against the same requirements.
- Identify measurable success criteria, constraints, reversibility, and a time-boxed validation or pilot.
- Describe what evidence would cause you to reject or reverse the decision.

---

## 3. Boundary Design & Decomposition

### Q3.1 [M] — Choosing Boundaries

**How would you identify a good microfrontend boundary using business capability, user journey, ownership, route, and change-coupling signals?**

- Discuss which responsibilities change together and which teams can make decisions independently.
- Explain why route count, visual layout, or backend service count alone is not enough to determine boundaries.

### Q3.2 [M] — Route, Page, and Data Ownership

**How should route ownership, page composition, data ownership, and API ownership relate to one another?**

- Distinguish the team that owns a route from the shell that owns global navigation and layout.
- Explain how a UI boundary can span multiple APIs, and why a microfrontend should not implicitly become the owner of shared backend data.

### Q3.3 [S] — Technical-Layer Splits

**Why do boundaries based only on technical layers—such as separate teams for forms, tables, navigation, or API calls—often create coupling instead of autonomy?**

- Discuss coordinated changes, distributed ownership, release dependencies, and unclear accountability.
- Identify cases where a shared platform or design-system component is more appropriate than an independently deployed application.

### Q3.4 [S] (Scenario) — Two Remotes That Always Change Together

**Scenario:** Two microfrontends share release deadlines, frequently modify the same workflow, and often require coordinated deployments.

**Question:** How would you determine whether to merge them, redesign their contracts, or keep them separate?

- Examine change history, dependency direction, team ownership, user journeys, and the reasons coordination is required.
- Compare the cost of a larger boundary with the cost of frequent cross-boundary changes.
- Describe a reversible experiment and the evidence that would support consolidation.

### Q3.5 [S] (Scenario) — One Remote per Widget

**Scenario:** A team proposes a separately deployed microfrontend for every dashboard widget to maximize reuse and autonomy.

**Question:** How would you evaluate the proposed granularity and recommend an alternative if necessary?

- Assess runtime loading, dependency duplication, deployment overhead, widget ownership, and whether widgets change independently.
- Distinguish a reusable component, a package, a framework-managed parcel, and an application-level microfrontend.

### Q3.6 [S] (Scenario) — Cross-Domain Checkout

**Scenario:** Checkout displays catalog information, cart contents, pricing, inventory, and payment steps in a tightly coordinated journey.

**Question:** Where would you place page composition, workflow ownership, and domain-specific behavior?

- Discuss a journey or workflow owner, explicit inputs and outputs, and authoritative server-side validation.
- Explain how to prevent the shell from accumulating domain logic or becoming responsible for the correctness of backend transactions.

### Q3.7 [S] — Boundary Validation

**How would you validate proposed boundaries before committing to a large-scale decomposition?**

- Use domain workshops, change-history analysis, dependency maps, ownership interviews, prototypes, and a small production-like pilot.
- Identify measurable evidence: independent releases, reduced coordination, lower change coupling, acceptable user experience, and supportable operational cost.

### Q3.8 [L] (Scenario) — Boundary Drift

**Scenario:** Over time, shared libraries acquire business rules, remotes import one another's internals, and several teams edit the shell to complete routine features.

**Question:** How would you detect and correct boundary drift without destabilizing delivery?

- What architecture checks, dependency graphs, ownership metadata, and change-coupling metrics would you use?
- How would you prioritize boundary changes and migrate consumers without a big-bang rewrite?

---

## 4. Core Architecture Elements & Composition Strategies

### Q4.1 [J] — Shell, Remote, and Composition Layer

**What are the responsibilities of an application shell, a microfrontend, a composition layer, and a design system?**

- Explain which concerns are normally cross-product concerns (for example, top-level navigation, session bootstrap, and global error handling) and which remain domain-owned.
- Distinguish visual composition from shared business logic and shared UI primitives.

### Q4.2 [M] — Build-Time and Runtime Composition

**How do build-time composition and runtime composition differ in deployment coupling, compatibility management, rollback, and operational complexity?**

- Explain the release artifact and when code is resolved in each approach.
- Discuss when a shared package or a single build is the more appropriate choice.

### Q4.3 [M] — Route-Level and Component-Level Composition

**How do route-level and component-level composition differ, and what are the implications for ownership and user experience?**

- Compare coarse-grained route ownership with fine-grained widgets embedded within a page.
- Consider layout coordination, state communication, load performance, fault containment, and accessibility.

### Q4.4 [S] — Choosing a Composition Strategy

**How would you choose among build-time packages, client-side runtime loading, server-side fragments, Web Components, and iframes for a given requirement?**

- Consider independent release needs, framework constraints, SEO, first render, security isolation, interaction complexity, hosting constraints, and team capabilities.
- Explain why these options are not exact substitutes: they operate at different boundaries and can be combined in a hybrid architecture.

### Q4.5 [S] (Scenario) — A Legacy UI in a New Shell

**Scenario:** A legacy application must coexist with a new shell. It is expensive to rewrite, has its own routing and styling, and is not yet safe to expose as a set of modules.

**Question:** Would you initially use route isolation, an iframe, a Web Component, or runtime module integration? Explain your choice and exit path.

- Identify the minimum integration needed for navigation, authentication, sizing, telemetry, and session continuity.
- Compare isolation benefits with accessibility, theming, performance, and cross-window communication costs.
- Define how the temporary integration would be retired or made maintainable.

### Q4.6 [S] — Backend for Frontend

**What is a Backend for Frontend (BFF), and which problems can it solve for a microfrontend architecture that composition alone cannot?**

- Discuss session and token containment, client-specific API aggregation, and reducing browser orchestration.
- Distinguish a BFF from an edge router, API gateway, domain service, and UI composition layer.

### Q4.7 [L] (Scenario) — Platform Composition Standard

**Scenario:** Multiple product areas need different composition mechanisms, but inconsistent choices are increasing support burden and cross-team integration failures.

**Question:** How would you define a small set of approved patterns without forcing every use case into one mechanism?

- Which platform-wide contracts must remain stable, regardless of composition technology?
- What evidence should teams provide to justify an exception?
- How would you review the policy periodically to avoid turning standards into permanent constraints?

---

## 5. Shell Design, Routing & Navigation

### Q5.1 [M] — Shell Responsibilities

**What should an application shell own, and what should remain outside it to prevent the shell becoming a frontend monolith?**

- Consider page frame, global navigation, authentication bootstrap, remote discovery, cross-cutting telemetry, and top-level error handling.
- Discuss how domain features in a shared header or shell can be delegated to domain-owned modules rather than implemented centrally.

### Q5.2 [S] — Routing Ownership and Contracts

**How should top-level routes, nested routes, route registration, and browser-history ownership be divided between the shell and remotes?**

- Define who owns route matching, route changes, not-found behavior, navigation events, and URL query parameters.
- Explain how a navigation contract avoids two routers competing over browser history.

### Q5.3 [S] — Deep Links and Refreshes

**A deep link works after in-app navigation but returns 404 when opened directly or refreshed. How would you diagnose and fix it?**

- Inspect server/CDN fallback rules, asset paths, base paths, route rewrites, and authorization redirects.
- Explain how to avoid rewriting asset requests or API paths to the SPA entry point.

### Q5.4 [S] — Remote Discovery and Configuration

**How should a shell discover remotes and apply environment- or tenant-specific runtime configuration?**

- Compare a static route map, a runtime manifest, and service-based discovery.
- Discuss schema validation, allowed origins, cache behavior, fallback values, configuration ownership, and how secrets must be kept out of public frontend configuration.

### Q5.5 [S] (Scenario) — Navigation and History Conflict

**Scenario:** The shell and a remote both push browser-history entries for the same user action. Back navigation skips pages or repeatedly returns to a route.

**Question:** How would you assign routing responsibilities and diagnose the existing conflict?

- Identify duplicate listeners, multiple routers, base-path mistakes, and navigation events that trigger each other.
- Explain how the system should support direct links, back/forward navigation, and unmounting a remote.

### Q5.6 [S] — Session and Global Error Bootstrap

**How should the shell coordinate authentication readiness, remote startup, and global error handling without making every remote dependent on shell internals?**

- Discuss explicit context contracts, loading states, cancellation, timeout handling, and recovery when session bootstrap fails.
- Distinguish authentication UI state from authorization enforcement by backend APIs.

### Q5.7 [L] (Scenario) — Route-Level Ownership Model

**Scenario:** A platform has multiple product teams, nested routes, a shared navigation system, and both optional and critical remotes.

**Question:** Design a routing and navigation model that allows teams to release independently while preserving a coherent product experience.

- Describe route ownership, metadata or registration, not-found behavior, redirects, and compatibility requirements.
- Explain how navigation and accessibility are tested across shell and remote boundaries.
- State what the shell should do when a remote cannot be discovered or loaded.

---

## 6. Communication, State & UI Consistency

### Q6.1 [J–M] — Choosing a Communication Mechanism

**How would you choose between URL state, explicit props/callbacks, browser events, a shared package, and backend-mediated communication between microfrontends?**

- Match the mechanism to the lifetime, scope, ownership, and consistency needs of the information.
- Discuss why the URL is useful for shareable navigation state but not a suitable store for secrets or arbitrary application data.

### Q6.2 [M] — State Ownership

**How would you separate local UI state, server state, session context, and genuinely cross-application state?**

- Explain why sharing a state library or store does not automatically create a sound ownership model.
- Discuss cache invalidation, stale data, optimistic updates, and which domain is authoritative for a piece of data.

### Q6.3 [S] — Event Contracts and Hidden Coupling

**How can browser events or an event bus introduce hidden coupling, and how would you keep event-based integration understandable and evolvable?**

- Discuss namespacing, typed or schema-validated payloads, ownership, compatibility, lifecycle cleanup, and event documentation.
- Explain when direct contracts, a shared API, or backend workflow orchestration are more suitable than chained events.

### Q6.4 [S] (Scenario) — Stale Cross-Domain Data

**Scenario:** A user changes a profile in one remote, but a second remote continues to show the old value. The applications use different server-state caches and refresh at different times.

**Question:** How would you establish the required consistency behavior and choose between invalidation events, refetching, shared cache mechanisms, and backend changes?

- Identify the source of truth and whether immediate consistency is actually required.
- Consider duplicated requests, race conditions, optimistic rollback, cache keys, and offline or failure behavior.

### Q6.5 [S] (Scenario) — The Global Store

**Scenario:** A proposed global store contains authentication details, theme, cart, search filters, and each domain's full server data model. Every schema change causes coordinated releases.

**Question:** How would you reduce coupling while preserving the interactions the product genuinely needs?

- Classify state by ownership, lifetime, sensitivity, and shareability.
- Explain what should move to URLs, domain-owned stores, server APIs, session context, or design tokens.
- Describe a staged migration that can coexist with the current store.

### Q6.6 [M] — Design System Scope

**What belongs in a shared design system, and how is it different from a shared business-feature library?**

- Discuss design tokens, accessible primitives, component APIs, visual guidance, and version compatibility.
- Explain why domain workflows and policy rules should not be added to the design system merely because multiple teams need them.

### Q6.7 [S] — Consistency Without Centralized Business Logic

**How can a platform maintain consistent navigation, localization, theming, errors, loading states, and accessibility while allowing domains to own their behavior?**

- Consider shared standards, versioned UI packages, conformance tests, documented extension points, and escape hatches.
- Discuss who owns global overlays, focus handling, locale context, and shared interaction patterns.

### Q6.8 [S] (Scenario) — Event Bus Becomes a Workflow Engine

**Scenario:** An event bus has dozens of undocumented event types. Business processes rely on event ordering and implicit side effects, so changes frequently break unrelated remotes.

**Question:** How would you map and simplify the communication model?

- Identify consumers and producers, payload schemas, ordering assumptions, duplicate handling, and failure recovery.
- Decide which notifications can remain events and which workflows need an explicit owner or authoritative backend process.
- Define how event contracts will be tested and deprecated.

### Q6.9 [L] (Scenario) — UI and State Governance

**Scenario:** An enterprise wants consistent UI behavior but teams use different frameworks, release at different rates, and own separate product domains.

**Question:** Propose a governance model for shared state, interaction contracts, and design-system evolution.

- State which contracts and accessibility requirements are mandatory and which implementation choices remain local.
- Explain how backward compatibility, consumer feedback, adoption metrics, and deprecation windows will work.

---

## 7. Client-Side & Build-Time Composition

### Q7.1 [S] — Runtime Module Loading

**How does client-side runtime composition load and initialize a remote module, and where can loading fail?**

- Discuss discovery, entry-point retrieval, chunk loading, module evaluation, lifecycle initialization, and rendering.
- Consider network failures, CORS, Content Security Policy (CSP), MIME types, base/public paths, stale caches, and incompatible exports.

### Q7.2 [S] — Module Federation and Alternatives

**What problem does Module Federation solve, and when would import maps, Web Components, an orchestration framework, or build-time packages be a better fit?**

- Explain that these approaches have different responsibilities: dependency/module sharing, URL-to-module resolution, standard DOM integration, lifecycle orchestration, and build-time reuse.
- Compare operational complexity, versioning, framework coupling, and runtime discovery rather than treating the mechanisms as interchangeable.

### Q7.3 [S] — Loading and Error Boundaries

**How should a client-composed application handle loading, initialization, rendering, and unmount failures for an individual remote?**

- Distinguish a loading fallback from an error boundary and from transport retry logic.
- Discuss timeout budgets, bounded retries, cancellation where supported, cleanup, critical versus optional remotes, and recovery without blanking the entire application.

### Q7.4 [S] (Scenario) — Works Locally, Fails Behind the CDN

**Scenario:** A remote works in local development but fails in production, where assets are served from a CDN and the remote uses a different origin.

**Question:** How would you isolate the cause and verify the fix?

- Inspect request/response status, CORS headers, CSP, MIME types, public paths, cache headers, remote entry URLs, and chunk URLs.
- Explain how you would distinguish a network or configuration failure from an API or runtime compatibility failure.

### Q7.5 [S] — Build-Time Composition and Release Coupling

**When is build-time composition appropriate, and how can a shared package remain reusable without creating unnecessary coordinated releases?**

- Discuss semver, API stability, consumer testing, package ownership, and whether the package contains primitives or domain behavior.
- Explain the trade-off between deployment independence and a simpler, reproducible build.

### Q7.6 [S] — Web Components and Orchestration

**What do Web Components and a microfrontend orchestration framework provide, and what problems do they not solve automatically?**

- Cover browser-level component contracts, lifecycle registration, routing activation, mount/unmount, framework cleanup, styling, and shared context.
- Explain that a standard element interface does not by itself guarantee CSS isolation, security isolation, accessibility, or independent deployment.

### Q7.7 [L] (Scenario) — Choosing the Client Integration Model

**Scenario:** A platform has several teams, a common shell, some stable shared UI, and a few domains that need independent runtime releases. The current proposal uses runtime composition for every component.

**Question:** Design the smallest composition model that satisfies the actual autonomy requirements.

- Identify which parts should be packages, route-level remotes, component-level integrations, or ordinary local components.
- Explain how local development, version compatibility, ownership, and failure containment would work.

---

## 8. Server-Side, Edge & Iframe Composition

### Q8.1 [S] — Server and Edge Composition

**How do server-side fragment composition and edge-side assembly work, and which latency, availability, caching, and deployment trade-offs do they introduce?**

- Explain the difference between assembling HTML/fragments and loading remote JavaScript in the browser.
- Consider the number of origin calls, parallelism, fragment deadlines, cacheability, personalized responses, and fallback behavior.

### Q8.2 [S] — Streaming and Hydration

**In a server-rendered microfrontend architecture, what problems can arise from streaming, hydration, fragment ordering, and server/client version skew?**

- Discuss the requirements of the specific rendering framework; do not assume that all frameworks support the same hydration or selective-hydration model.
- Explain how mismatches are diagnosed and how a fragment can fail without corrupting unrelated page content.

### Q8.3 [S] (Scenario) — One Slow Optional Fragment

**Scenario:** A server-composed page waits for an optional recommendation fragment. When that service slows down, time to first response and the entire page's usability regress.

**Question:** How would you redesign the fragment deadline and rendering strategy?

- Consider parallel fragment retrieval, independent timeouts, streaming or deferred client loading, caching, and a product-appropriate fallback.
- Explain the effects on first render, layout stability, SEO, and observability.

### Q8.4 [S] — Iframe Isolation and Costs

**When is iframe composition useful, and which isolation, accessibility, navigation, responsive-layout, and communication trade-offs must be addressed?**

- Explain origin separation and the role and limits of the iframe `sandbox` attribute.
- Discuss `postMessage` origin/source validation, focus management, resizing, navigation control, and restrictions on storage or popups.

### Q8.5 [S] (Scenario) — Embedding an Untrusted Partner UI

**Scenario:** A product needs to embed a third-party UI that should not receive unrestricted access to the host DOM, session, or origin capabilities.

**Question:** Design a suitable isolation and communication model, and explain the limits of the protection.

- Evaluate a sandboxed iframe, a dedicated origin, the minimum required permissions, and a narrow message protocol.
- Explain why loading untrusted JavaScript directly into the host page does not provide a comparable security boundary.

### Q8.6 [S] — SEO and Metadata Ownership

**In a server-rendered microfrontend system, who owns page title, canonical URL, social metadata, structured data, and indexability?**

- Discuss the shell's responsibility for page-level metadata and the remote's responsibility for domain-specific content or metadata inputs.
- Explain how duplicate or conflicting metadata and client-only content can affect crawlers and link previews.

### Q8.7 [L] (Scenario) — Hybrid Rendering Strategy

**Scenario:** A global product needs fast initial content, some SEO-sensitive routes, interactive authenticated pages, and optional widgets that can degrade independently.

**Question:** Design a hybrid composition strategy and explain which routes or fragments should use each rendering mode.

- Compare server-side, edge, and client-side composition using measured user and operational requirements.
- Define timeouts, caching boundaries, version compatibility, hydration behavior, and fallback policies.

---

## 9. Shared Dependencies & Module Federation

### Q9.1 [S] — Sharing Versus Duplicating Dependencies

**How would you decide which dependencies to share at runtime and which to bundle independently?**

- Consider package size, initialization cost, shared global state, framework constraints, compatibility, deployment cadence, and cache reuse.
- Explain why sharing every dependency can increase coupling and why duplicating every dependency can increase download and execution cost.

### Q9.2 [S] — Singleton and Version Negotiation

**How do singleton dependencies, required-version ranges, and runtime version negotiation work in a Module Federation setup, and what can still go wrong?**

- Discuss the role of the shared scope, fallback providers, incompatible versions, initialization order, and the cost of loading multiple versions.
- Distinguish configuration behavior from a guarantee that two libraries or frameworks are semantically compatible.

### Q9.3 [S] (Scenario) — Incompatible Framework Versions

**Scenario:** A host and remote require incompatible versions of a framework. Making the framework a singleton causes initialization failures, while allowing multiple versions increases bundle size and may duplicate global behavior.

**Question:** How would you diagnose the exact conflict and choose among alignment, separate runtimes, a different integration boundary, or a staged upgrade?

- Inspect the dependency graph, shared-scope configuration, required ranges, actual runtime versions, and framework assumptions.
- Explain how the selected solution affects independent upgrades, bundle cost, supportability, and rollback.

### Q9.4 [S] — Stable Shared Libraries

**What makes a library a suitable shared platform dependency rather than a hidden channel for cross-domain coupling?**

- Consider API stability, ownership, semantic versioning, dependency direction, domain concepts, release frequency, and test coverage.
- Discuss when an independent package is better than a runtime-shared module.

### Q9.5 [S] — Dependency Budgets and Upgrade Policy

**How would you manage dependency budgets, framework upgrades, and compatibility across independently deployed remotes?**

- Explain how bundle analysis and dependency inventory differ from setting an arbitrary limit on dependency count.
- Describe compatibility matrices, staged upgrades, deprecation windows, and test coverage for supported host/remote combinations.

### Q9.6 [S] — Dynamic Remote Resolution

**How should remote entry points be resolved and secured at runtime, and how do eager and lazy loading affect startup behavior?**

- Discuss trusted manifests, allowed origins, immutable versioned artifacts, cache behavior, fallback versions, and startup dependency ordering.
- Explain the operational and security implications of a mutable `latest` URL.

### Q9.7 [L] (Scenario) — Enterprise Sharing Strategy

**Scenario:** Teams have independently configured shared dependencies. Some share framework internals unnecessarily; others load duplicate runtimes and inconsistent design-system versions.

**Question:** Propose a dependency-sharing policy that improves performance without forcing all teams into lockstep releases.

- Define what should be centrally recommended, measured, and tested.
- Explain how exceptions, upgrades, rollback, and support ownership would work.

---

## 10. Integration Contracts & Runtime Lifecycle

### Q10.1 [S] — Remote Lifecycle

**What lifecycle contract should a runtime-integrated microfrontend expose, and what must happen during mount, update, and unmount?**

- Discuss initialization, input handling, DOM ownership, asynchronous work, event listeners, timers, observers, and cleanup.
- Explain how lifecycle requirements vary between a framework-managed remote, a custom element, and an orchestration framework.

### Q10.2 [S] — Inputs, Outputs, and Capabilities

**How should a host and remote define stable inputs, outputs, route registration, capabilities, and error behavior?**

- Prefer explicit contracts over undocumented imports of another remote's internal modules.
- Discuss schemas, type generation, defaults, validation, ownership, and what should happen when an optional capability is absent.

### Q10.3 [S] — Compatibility and Version Skew

**How would you preserve compatibility when cached shells, independently deployed remotes, and runtime manifests can be at different versions?**

- Explain supported version ranges, additive changes, deprecation windows, compatibility checks, and graceful rejection of incompatible remotes.
- Discuss why a version string alone is insufficient without defined compatibility semantics.

### Q10.4 [S] (Scenario) — Partial Mount and Leaked Resources

**Scenario:** A remote fails halfway through initialization. A user navigates away and returns, producing duplicate event handlers and repeated network calls.

**Question:** How would you locate the lifecycle defect and redesign cleanup and recovery?

- Inspect partially completed initialization, rejected promises, event subscriptions, timers, observers, and component-framework teardown.
- Explain how mount/unmount idempotency and failure-path tests would verify the fix.

### Q10.5 [S] — Contract Testing

**What is consumer-driven contract testing, and how would you use it for shell/remote and remote/service integrations?**

- Discuss what the consumer needs, how providers verify compatibility, and where contract tests do not replace end-to-end or browser integration tests.
- Explain how schema and behavioral compatibility differ.

### Q10.6 [S] (Scenario) — Individually Green, Integrated Red

**Scenario:** Every remote passes its own pipeline, but the composed application breaks when a remote changes a required input or output.

**Question:** Which integration and compatibility checks are missing, and where should they run in the delivery process?

- Consider contract tests, a small integrated test suite, supported version-skew combinations, and post-deployment smoke tests.
- Balance early feedback against the cost of testing every possible remote combination.

### Q10.7 [L] (Scenario) — Contract Governance

**Scenario:** A platform has several remote technologies and many teams. Unannounced contract changes frequently break consumers, while central approvals slow down routine releases.

**Question:** Design a contract governance approach that is enforceable but does not require manual approval for every change.

- Define machine-checkable compatibility rules, ownership metadata, telemetry, deprecation windows, and emergency-change procedures.
- Explain which changes need review and which can be validated automatically.

---

## 11. Authentication, Security & Isolation

### Q11.1 [S] — Authentication and Authorization Boundaries

**How should a microfrontend platform separate sign-in experience, session management, route visibility, and authorization enforcement?**

- Discuss the shell's responsibility for consistent session context and the API's responsibility to authorize each protected operation.
- Explain how session expiry, refresh, logout, and step-up authentication should behave across remotes.

### Q11.2 [S] — Token Storage and BFF

**What are the security trade-offs of storing access tokens in browser storage versus using a Backend for Frontend with a server-managed session?**

- Consider XSS exposure, cookie scope, `HttpOnly`, `SameSite`, CSRF defenses, token lifetime, cross-site deployment, and operational complexity.
- Avoid treating any one storage choice as a complete security solution; explain the threat model and controls around it.

### Q11.3 [S] (Scenario) — Compromised Remote

**Scenario:** A remote runs as JavaScript in the same page origin and is compromised. It may be able to read host DOM data and browser-accessible tokens, regardless of the business domain it represents.

**Question:** How would you contain the blast radius and revise the trust model?

- Distinguish code ownership or repository separation from runtime security isolation.
- Evaluate a separate origin and sandboxed iframe for lower-trust content, narrow message contracts, token containment, artifact provenance, emergency disablement, and incident response.
- Explain which controls reduce likelihood and which reduce impact; do not claim CSP or CSS scoping can fully isolate same-page JavaScript.

### Q11.4 [S] — CSP, SRI, and Dynamic Code

**How do Content Security Policy (CSP), Subresource Integrity (SRI), trusted manifests, and origin allowlists contribute to runtime-loading security, and what are their limitations?**

- Discuss strict allowlists, nonces or hashes where suitable, artifact integrity, trusted deployment paths, and reporting.
- Explain why SRI for a single entry script does not automatically establish integrity for every dynamically fetched chunk or module in a remote graph.

### Q11.5 [S] — Supply-Chain Security

**How would you secure the build-to-browser supply chain for independently deployed remotes?**

- Consider dependency scanning, SBOMs, provenance, artifact signing or verification, immutable storage, access control, secret handling, vulnerability ownership, and emergency revocation.
- Explain how a remote can be disabled quickly without depending on a full shell release.

### Q11.6 [S] — Browser and Iframe Boundaries

**What do same-origin policy, iframe sandboxing, cross-origin messaging, and browser permission controls provide, and what do they not provide?**

- Discuss the minimum required sandbox permissions and strict validation of `postMessage` origin, source, and payload.
- Explain why an iframe's origin and configuration matter, and why allowing scripts and same-origin behavior together can undermine intended isolation in some designs.

### Q11.7 [S] (Scenario) — Session Refresh Storm

**Scenario:** Several remotes independently refresh the same session and create a burst of concurrent requests. Logout clears shell state but leaves the server-side BFF session active.

**Question:** How would you establish a single, reliable session lifecycle?

- Decide which layer owns refresh coordination, concurrent-request handling, expiry state, and logout propagation.
- Consider cross-tab behavior, race conditions, server-side session invalidation, redirects, and recovery from refresh failure.

### Q11.8 [S] (Scenario) — CSP Blocks a New Remote

**Scenario:** A newly deployed remote is blocked by CSP. A proposed quick fix is to allow scripts from any origin.

**Question:** How would you add the remote while preserving a defensible trust boundary?

- Inspect the actual violation and identify the exact resource types and origins that must be permitted.
- Consider a controlled manifest, reviewed origin allowlist, nonce/hash strategy where practical, environment-specific policy, reporting, and rollout verification.

### Q11.9 [L] (Scenario) — Security Governance

**Scenario:** First-party, legacy, and third-party microfrontends have different trust levels but share product navigation and some user workflows.

**Question:** Design a tiered security model and explain which integration patterns are allowed for each trust level.

- Define identity/session boundaries, artifact requirements, isolation expectations, API authorization, vulnerability response, and exception handling.
- Explain how to measure control effectiveness through evidence rather than policy documents alone.

---

## 12. CSS Isolation & Accessibility

### Q12.1 [S] — CSS Isolation Options

**How do naming conventions, CSS Modules, scoped styling, cascade layers, and Shadow DOM differ in their isolation properties?**

- Explain which techniques reduce selector collisions and which also change DOM/style encapsulation.
- Discuss global resets, inherited styles, design tokens, third-party styles, and the limits of each technique.

### Q12.2 [S] (Scenario) — Global CSS Leakage

**Scenario:** A remote introduces a broad `button` selector and changes button styling in other domains.

**Question:** How would you diagnose the source and prevent recurrence without making shared styling impossible?

- Consider generated selectors, CSS ownership, cascade layers, scoped roots, visual regression tests, and approved global styles.
- Explain the respective roles of isolated styles and centrally maintained design-system primitives.

### Q12.3 [S] — Shared Overlays and Focus

**Who should own dialogs, menus, overlays, z-index conventions, focus trapping, and focus restoration when multiple microfrontends share a page?**

- Discuss a common accessible primitive versus domain ownership of dialog content and behavior.
- Explain stacking contexts, portals, keyboard behavior, route changes, and cleanup after unmount.

### Q12.4 [S] — Accessibility Across Boundaries

**How would you preserve keyboard navigation, screen-reader announcements, landmarks, headings, focus behavior, and error reporting across dynamically mounted remotes?**

- Distinguish shell-wide responsibilities from remote responsibilities and define a practical conformance process.
- Discuss route announcements, focus movement on navigation, loading states, and testing with both automated tools and assistive technology.

### Q12.5 [S] — Localization and Theme Contracts

**How should locale, time zone, text direction, design tokens, and theme context be shared across microfrontends?**

- Discuss explicit context contracts, formatting consistency, runtime language changes, right-to-left layouts, and how independent framework libraries may cause differences.
- Explain how components remain usable when a context value is absent or changes during the session.

### Q12.6 [S] (Scenario) — Shadow DOM and Product Integration

**Scenario:** A component uses Shadow DOM to limit style leakage but no longer responds to product theme changes, and an accessibility test cannot find expected behavior.

**Question:** How would you distinguish styling encapsulation from semantic or accessibility defects and correct the integration?

- Consider CSS custom properties, documented component APIs, focus delegation, accessible names, slot semantics, and test-tool limitations.
- Explain when Shadow DOM is beneficial and when scoped styles would be simpler.

### Q12.7 [L] (Scenario) — Accessibility Ownership Model

**Scenario:** A composed page meets accessibility checks when each remote is tested separately but fails in the integrated application because of focus order, overlays, headings, and route announcements.

**Question:** Design an accessibility ownership and verification model for the full product.

- Set minimum standards and define who owns shell behavior, remote content, shared primitives, and cross-boundary regression tests.
- Explain how compliance gaps are prioritized, tracked, and verified after changes.

---

## 13. Deployment, Observability & Resilience

### Q13.1 [S] — Independent Deployment

**What must be true for a microfrontend to be independently built, deployed, rolled back, and supported in production?**

- Discuss immutable artifacts, pipeline ownership, configuration, runtime discovery, contract compatibility, production access, and on-call responsibility.
- Explain why a separate pipeline is not meaningful independence if every release still requires coordinated shell or remote changes.

### Q13.2 [S] — Immutable Artifacts, Manifests, and Caches

**How should immutable remote artifacts, mutable manifests, HTML, and CDN caches be managed during rollout and rollback?**

- Explain cache lifetimes for immutable versioned assets versus mutable discovery/configuration resources.
- Discuss propagation delays, stale shell HTML, last-known-good configuration, cache invalidation, and the risk of deleting artifacts still referenced by clients.

### Q13.3 [S] — Canary and Rollback

**How would you roll out a remote safely and determine when to roll it back?**

- Consider canary cohorts, error and performance signals, deployment markers, feature flags, manifest switching, and rollback verification.
- Explain how to avoid a rollback that restores JavaScript but leaves stale HTML, manifests, or cached references pointing to the failed release.

### Q13.4 [S] — Failure Containment

**How should a shell distinguish critical remotes from optional remotes and respond to timeouts, unavailable artifacts, or initialization failures?**

- Discuss bounded retries, timeouts, fallbacks, circuit breaking where applicable, and whether a last-known-good version is safe to use.
- Explain how the required response differs for authentication or checkout versus recommendations or decorative widgets.

### Q13.5 [S] (Scenario) — Manifest Unavailable

**Scenario:** A runtime manifest service is unavailable while users are opening the application. Some remotes are critical, and tenant-specific features must not be mixed across configurations.

**Question:** Define the safe fallback strategy.

- Evaluate cached manifests, last-known-good configuration, manifest versioning, tenant and environment scoping, and fail-closed behavior for security-sensitive decisions.
- Explain how to ensure a fallback cannot silently load an untrusted or incompatible artifact.

### Q13.6 [S] — Observability and Error Attribution

**What telemetry is required to attribute production behavior to the correct shell, remote, artifact version, route, and deployment?**

- Discuss structured errors, correlation or trace context, remote-load status and latency, source-map access controls, deployment markers, real-user monitoring, and privacy-aware telemetry.
- Explain how to correlate browser failures with CDN, API, and release events without collecting unnecessary personal data.

### Q13.7 [S] (Scenario) — Regional Production Failure

**Scenario:** Synthetic monitoring passes, but real users in one region report remote-load failures. Client errors lack the remote version and are difficult to reproduce.

**Question:** How would you investigate and improve detection?

- Compare CDN response codes, DNS/TLS, cache hit and age, asset versions, browser/device cohorts, RUM, and deployment timelines.
- Identify the telemetry and source-map metadata needed to reproduce the failure safely.

### Q13.8 [L] (Scenario) — Platform Resilience Standards

**Scenario:** Different teams have implemented retries, timeouts, fallbacks, and alerting inconsistently. One remote outage often causes a blank page.

**Question:** Define common resilience standards while allowing product-specific behavior.

- Classify criticality, define minimum timeout and telemetry contracts, and test remote failure in integrated environments.
- Explain how to measure blast-radius reduction, successful recovery, and user impact instead of simply counting retries.

---

## 14. Performance Architecture

### Q14.1 [S] — Performance Budgets

**How would you set performance budgets for individual remotes and the composed application?**

- Consider JavaScript transfer and execution cost, request count, main-thread blocking, layout stability, route-specific code, and low-end devices.
- Explain why local bundle budgets can all pass while the overall product still regresses.

### Q14.2 [S] — Runtime Duplication and Sharing

**How would you measure duplicated frameworks and libraries, and decide whether sharing them is worth the compatibility and deployment coupling?**

- Measure network transfer, parse/compile/execute cost, cache reuse, and runtime behavior rather than using bundle size alone.
- Consider whether removing a duplicate introduces singleton or version-skew risks.

### Q14.3 [S] — Waterfalls and Loading Priority

**How would you diagnose and reduce a network request waterfall caused by runtime discovery, remote entry loading, chunks, and API calls?**

- Discuss route-level code splitting, parallel loading, preload versus prefetch, caching, asset placement, and avoiding speculative downloads that compete with critical resources.
- Explain how the proposed change should affect real-user performance metrics.

### Q14.4 [S] — User-Centric Metrics

**Which user-centric performance metrics would you use for a microfrontend platform, and how would you attribute them to responsible teams?**

- Discuss Core Web Vitals, navigation timing, remote-load latency, JavaScript errors, device/network segmentation, and route-level measurements.
- Explain why attribution is difficult when several remotes affect one interaction, and how to avoid optimizing a team's metric at the expense of the full journey.

### Q14.5 [S] (Scenario) — Slow on Low-End Devices

**Scenario:** Real-user monitoring shows that a remote is acceptable on modern desktops but causes long main-thread tasks on lower-end mobile devices.

**Question:** How would you identify the bottleneck and verify the optimization?

- Inspect scripting, rendering, hydration where applicable, long tasks, memory pressure, data volume, and third-party work.
- Consider reducing work, deferring non-critical features, simplifying rendering, and changing composition only when measurements support it.

### Q14.6 [S] — SSR and Edge Trade-offs

**When would server-side rendering or edge composition improve user-perceived performance, and what new costs or bottlenecks could it introduce?**

- Weigh initial content, personalization, origin calls, caching, hydration, operational complexity, and route-specific SEO needs.
- Explain how you would compare options with representative real-user measurements instead of assuming SSR is always faster.

### Q14.7 [L] (Scenario) — Aggregate Performance Governance

**Scenario:** Every team meets its local budget, but the composed product breaches its performance SLO on important journeys.

**Question:** Design a shared performance model that assigns accountability for both local and aggregate outcomes.

- Define measurement environments, representative journeys, device/network cohorts, ownership of shared overhead, and budget exceptions.
- Explain how regressions become visible in pull requests and rollouts and what happens when teams repeatedly miss targets.

---

## 15. Testing Strategy

### Q15.1 [S] — Test-Level Responsibilities

**How would you divide responsibility among unit, component, contract, shell integration, end-to-end, visual regression, accessibility, and production smoke tests?**

- Explain what each layer detects efficiently and what it cannot prove.
- Avoid using full end-to-end tests for every behavior or assuming unit tests prove integration compatibility.

### Q15.2 [S] — Consumer and Provider Contracts

**How would you design contract tests for shell/remote inputs and outputs, runtime manifests, events, and backend APIs?**

- Discuss provider verification, schema and semantic compatibility, fixtures, version policies, and compatibility with older consumers.
- Explain how contracts complement rather than replace browser integration tests.

### Q15.3 [S] (Scenario) — Flaky Whole-Estate E2E Suite

**Scenario:** Every end-to-end test deploys the full remote estate, making the suite slow and flaky. Teams cannot tell whether failures stem from their change or another team's deployment.

**Question:** How would you redesign the testing pyramid and test environments?

- Consider isolated component tests, contract verification, stable integration environments, ephemeral environments where useful, and a small set of critical user journeys.
- Explain test data management, deterministic dependencies, parallel execution, and how failures are assigned to owners.

### Q15.4 [S] — Version-Skew and Failure Testing

**How would you test old shells with new remotes, new shells with old remotes, unavailable manifests, CDN errors, latency, and partial mount failures?**

- Define the supported compatibility matrix rather than testing arbitrary combinations without a policy.
- Discuss fault injection, canary validation, fallback assertions, and verifying that recovery does not leak resources or corrupt navigation.

### Q15.5 [S] — Browser, Device, and Accessibility Coverage

**How would you choose browser/device coverage and validate visual and accessibility behavior across composed boundaries?**

- Consider risk-based coverage, critical journeys, viewport and input variations, localization, assistive technology, and baseline ownership.
- Explain how to control noisy visual diffs and avoid treating automated accessibility checks as complete proof of accessibility.

### Q15.6 [L] (Scenario) — Canary Fails Only with Cached Shell

**Scenario:** A canary remote passes isolated tests but fails only when paired with an older shell that some users still have cached.

**Question:** How would you reproduce the issue, expand compatibility testing, and prevent recurrence?

- Identify the contract or dependency assumptions that differ between versions.
- Describe how to test supported version skew and attach release/version metadata to integration failures.

### Q15.7 [A] (Scenario) — Enterprise Testing Governance

**Scenario:** Teams have different release risks and test maturity. Leadership wants minimum assurance without requiring every team to run an identical, expensive suite.

**Question:** Define mandatory release gates, recommended tests, risk-based exceptions, and quality outcome measures.

- Explain how criticality, data sensitivity, change impact, and incident history affect required evidence.
- Measure escaped defects, rollback frequency, detection time, journey reliability, and feedback speed rather than test count alone.

---

## 16. Migration & Modernization

### Q16.1 [S] — Strangler Migration

**How would you use route-level strangler migration to extract a large single-page application incrementally while keeping it releasable?**

- Discuss route selection, routing cutover, parallel operation, rollback, ownership, and the cost of maintaining two integration paths.
- Explain why the most isolated, valuable, and well-understood capability may be a better first extraction than the largest or most visible one.

### Q16.2 [S] — Legacy Integration Options

**How would you choose among route isolation, a shell around legacy routes, a Web Component, Module Federation, and an iframe when old and new frameworks must coexist?**

- Consider how much the legacy application can be changed, routing and session constraints, runtime compatibility, styles, and required isolation.
- Define the intended steady state and avoid letting a temporary bridge become an unsupported permanent architecture.

### Q16.3 [S] — Data and API Disentanglement

**What frontend and backend coupling must be addressed when a legacy UI is extracted into a microfrontend?**

- Discuss shared sessions, API contracts, direct database or endpoint assumptions, global state, domain ownership, and duplicated business rules.
- Explain why a frontend split alone does not create independent data ownership or remove backend coordination.

### Q16.4 [S] — Anti-Corruption and Compatibility Layers

**When is an anti-corruption or compatibility layer useful during migration, and how would you prevent it from becoming permanent accidental architecture?**

- Discuss translation of legacy models and behavior, explicit ownership, observability, and documented limitations.
- Define removal criteria, deadlines or review triggers, and migration evidence.

### Q16.5 [S] (Scenario) — Continuous Feature Delivery

**Scenario:** A large SPA must be modernized while product features continue shipping. Teams cannot freeze development for a complete rewrite.

**Question:** Propose an extraction sequence that reduces risk and keeps the product releasable throughout the migration.

- Identify boundaries using ownership, change coupling, and product value.
- Explain routing cutover, test coverage, session/navigation continuity, staged rollout, rollback, and how to prevent new features from increasing legacy coupling.

### Q16.6 [L] (Scenario) — Uneven Migration Readiness

**Scenario:** Some teams can extract their domains, but others depend on legacy state, shared APIs, and old release infrastructure. A fixed enterprise deadline is creating pressure to migrate everything at once.

**Question:** How would you sequence migration while preserving measurable progress and a safe fallback path?

- Define prerequisites, migration waves, temporary coexistence patterns, ownership, and exit criteria.
- Explain how to handle teams that cannot meet the same timeline without either blocking the whole program or accepting unmanaged exceptions.

### Q16.7 [A] (Scenario) — Modernization Governance

**Scenario:** An enterprise has legacy applications with different risk levels, regulatory requirements, and technical constraints.

**Question:** Establish a modernization governance model that enables local sequencing while keeping enterprise risk and architecture debt visible.

- Define required evidence, approved temporary integration patterns, risk acceptance, exception review, and retirement criteria.
- Explain how to measure business outcomes and reduced coupling—not simply the number of routes extracted.

---

## 17. Framework Integration (Angular & .NET)

### Q17.1 [S] — Angular Integration Choices

**How can Angular applications participate in a microfrontend architecture, and how do route-level applications, Module Federation, and Angular Elements differ?**

- Compare deployment boundaries, framework runtime sharing, lifecycle integration, public component contracts, and operational complexity.
- Explain that Angular Elements exposes an Angular component through the browser's custom-element APIs; it does not by itself guarantee independent framework runtime isolation or security isolation.

### Q17.2 [S] — Angular Runtime and Dependency Injection

**What compatibility concerns arise when Angular remotes share framework dependencies, injectors, zone/change-detection assumptions, or framework-level providers?**

- Discuss framework/version alignment, duplicate runtime consequences, global registrations, styles, and DI boundaries.
- Explain how you would reproduce and diagnose initialization failures instead of assuming every failure is caused by the Angular version alone.

### Q17.3 [S] — Angular Elements Versus Module Federation

**When would Angular Elements be preferable to Module Federation, and when would it add unnecessary complexity?**

- Consider whether the integration needs a stable DOM-level contract or direct access to framework modules, as well as data/event contracts and lifecycle behavior.
- Discuss custom-element naming, input/output mapping, styling, accessibility, and bundle/runtime cost.

### Q17.4 [S] — ASP.NET Core BFF

**How would you design an ASP.NET Core Backend for Frontend for a microfrontend product?**

- Cover server-managed sessions or token handling, API aggregation where useful, authorization, timeouts, resilience, CSRF protection for cookie-authenticated requests, and telemetry.
- Explain what remains in domain APIs and how the BFF avoids becoming a universal business-logic or data-access monolith.

### Q17.5 [S] — YARP, Gateway, and Aggregation

**When would you use YARP as a reverse proxy, an API gateway, or part of a BFF, and where should API aggregation occur?**

- Compare browser, BFF, gateway, and domain-service aggregation against latency, orchestration, security, ownership, and reuse requirements.
- Explain why a reverse proxy does not automatically supply application-level authorization, session design, or domain orchestration.

### Q17.6 [S] — Cookie Authentication and Antiforgery

**How should cookie-based authentication and CSRF protection be designed for a browser application using an ASP.NET Core BFF?**

- Discuss `HttpOnly`, `Secure`, `SameSite`, cookie domain/path scope, antiforgery token delivery and validation, CORS, and deployment topology.
- Explain why `SameSite` is useful but should not be treated as the only CSRF defense in every architecture.

### Q17.7 [S] — Static Asset and CDN Hosting

**How would you host Angular remotes and static assets behind a CDN while keeping routing, public paths, caching, and environment configuration correct?**

- Discuss immutable versioned assets, HTML/manifest freshness, base paths, security headers, source-map controls, and rollout/rollback.
- Explain how to diagnose failures that occur only after CDN deployment.

### Q17.8 [L] (Scenario) — Angular and .NET Platform Design

**Scenario:** Several teams use Angular remotes and .NET APIs. They need independent UI releases, a shared sign-in experience, API aggregation for some views, and domain ownership for backend behavior.

**Question:** Design the integration boundaries across the shell, Angular remotes, BFF/gateway, and domain APIs.

- State where authentication/session handling, authorization, aggregation, route ownership, telemetry, and shared UI contracts belong.
- Explain how framework upgrades, API versioning, local development, and compatibility testing would be managed.

---

## 18. Architecture Fitness, Evolution & Simplification

### Q18.1 [S] — Measuring Architectural Value

**How would you prove that microfrontends improved team autonomy, lead time, deployment independence, and failure isolation enough to justify their cost?**

- Establish a baseline and compare change lead time, deployment frequency, coordination effort, change-failure rate, recovery time, runtime performance, and platform cost.
- Explain how you would avoid attributing improvements to architecture when team structure, staffing, or delivery processes also changed.

### Q18.2 [S] — Detecting Over- or Under-Decomposition

**Which signals suggest microfrontends are too fine-grained, too coarse-grained, or bounded around the wrong responsibilities?**

- Consider change coupling, shared release trains, cross-remote imports, duplicated code, unclear ownership, incident blast radius, and user-journey coordination.
- Explain why no single metric or route count is enough to make the decision.

### Q18.3 [S] (Scenario) — Fifty Remotes, Little Autonomy

**Scenario:** An organization has fifty microfrontends, high platform overhead, duplicated runtimes, and little actual release autonomy because teams still coordinate most changes.

**Question:** How would you assess the architecture and decide what to consolidate, retain, or redesign?

- Combine change-history evidence, ownership, dependency maps, release data, production incidents, and user-experience impact.
- Define a staged simplification plan and success metrics that include both reduced cost and preserved delivery capability.

### Q18.4 [S] — When to Recombine

**When should a team merge microfrontends, move code into a package, standardize a framework, retire an integration mechanism, or return to a modular single frontend?**

- Discuss the difference between healthy reuse and a shared package that carries unstable domain behavior.
- Consider the migration cost, supported consumers, and whether the proposed change genuinely reduces coordination.

### Q18.5 [L] (Scenario) — Architecture Fitness Review

**Scenario:** Leadership wants an annual architecture review, but teams are concerned that governance will become a subjective compliance exercise.

**Question:** Design a lightweight architecture-fitness review focused on evidence and improvement.

- Identify a small set of outcome, runtime, operational, security, and dependency indicators.
- Explain how teams can propose boundary changes or exceptions and how decisions are revisited.

### Q18.6 [A] (Scenario) — Enterprise Simplification

**Scenario:** Several microfrontend patterns have emerged organically. Some are successful, some are redundant, and some are expensive to support, but teams have local investments in each.

**Question:** How would you govern simplification while protecting productive autonomy and minimizing migration risk?

- Define evidence thresholds, a migration portfolio, sunset policy, exception criteria, and communication with impacted teams.
- Explain how to measure reduced complexity and coordination alongside business delivery outcomes.

---

## 19. Organizational Design & Platform Engineering

### Q19.1 [S] — Team Ownership Model

**How should stream-aligned product teams, a frontend platform team, enabling teams, and a community of practice divide responsibilities?**

- Discuss end-to-end ownership, production support, golden paths, specialist assistance, and platform-product thinking.
- Explain how the team model should reflect actual decision and change boundaries rather than merely mirror technology layers.

### Q19.2 [S] — Platform Golden Path

**What should a self-service microfrontend platform provide, and which guardrails should be mandatory?**

- Consider templates, local orchestration, build/deploy workflows, artifact and manifest management, observability defaults, security controls, accessibility checks, and performance budgets.
- Distinguish supported defaults from escape hatches and explain how the platform team supports alternatives.

### Q19.3 [S] — Avoiding Central Bottlenecks

**How can an organization govern remote registration, manifests, contracts, dependencies, and security without requiring a central team to approve every release?**

- Discuss policy-as-code, automated compatibility checks, ownership metadata, delegated permissions, and risk-based manual review.
- Explain which changes legitimately require central review and how emergency changes are handled.

### Q19.4 [S] (Scenario) — Framework Freedom

**Scenario:** Leadership proposes that every team may choose any frontend framework to maximize autonomy, but hiring, support, runtime performance, accessibility, and integration costs are not yet understood.

**Question:** Recommend a framework-diversity policy and the evidence needed to grant exceptions.

- Compare a standard framework, a limited supported set, and unrestricted choice.
- Define lifecycle, compatibility, security, hiring, and support obligations for teams choosing a non-standard stack.

### Q19.5 [S] — Platform Value and Developer Experience

**How would you evaluate whether a frontend platform makes teams faster rather than merely adding tools and standards?**

- Measure time to create and deploy a remote, time to integrate locally, release lead time, time to diagnose failures, adoption, support burden, and escape-hatch frequency.
- Explain how to distinguish platform friction from product-code or organizational constraints.

### Q19.6 [L] (Scenario) — Self-Service Release Model

**Scenario:** A central platform team owns every remote registration and deployment. Releases are safe but slow, and teams cannot troubleshoot their own integration issues.

**Question:** Redesign the operating model to preserve essential governance while increasing self-service.

- Identify automation, delegated ownership, standard pipelines, approval thresholds, and production accountability.
- Explain how to prove the change improved release lead time without increasing incidents or policy violations.

### Q19.7 [A] (Scenario) — Enterprise Operating Model

**Scenario:** An enterprise has many product teams, legacy systems, regulated applications, and a shared frontend platform. It needs standards without forcing every product to share the same architecture.

**Question:** Define the enterprise operating model: what is mandatory, what is recommended, who owns exceptions, and how are standards evolved?

- Cover decision rights, risk-based controls, support boundaries, architectural review, developer feedback, and measures of platform effectiveness.
- Explain how the model avoids both unmanaged divergence and a centralized approval bottleneck.

---

## 20. Code Reading & Debugging

For each snippet, ask the candidate to explain what it does, identify the actual defect or risk (if any), and propose a proportionate correction. Avoid assuming that every simplified snippet is always wrong; ask which missing context would change the recommendation.

### Q20.1 [S] (Code) — Remote Loading and Failure Handling

**What behavior does this code have when the remote cannot be loaded, and how should the caller handle the failure?**

```javascript
const remote = await import("remote/Module");
renderRemote(remote);
```

- Discuss rejected promises, loading state, timeout/retry boundaries, error reporting, and fallback behavior.
- Explain why dynamic import does not necessarily provide the application-level recovery behavior the user needs.

### Q20.2 [S] (Code) — Global CSS Leakage

**What integration risk does this stylesheet create, and which correction would be appropriate for the architecture?**

```css
/* Styles shipped by one microfrontend */
button {
  background: red;
  padding: 20px;
}
```

- Compare scoped selectors, CSS Modules, cascade layers, and shared design-system components.
- Discuss whether any global styles are intentionally owned by the shell.

### Q20.3 [S] (Code) — Unclear Shared-State Ownership

**What coupling risks are present in this shared object, and how would you decide which values should cross a microfrontend boundary?**

```javascript
export const appState = {
  user: null,
  cart: [],
  theme: "light"
};
```

- Distinguish session context, presentation preferences, domain-owned state, and server-authoritative data.
- Discuss mutation, validation, compatibility, and lifecycle concerns before recommending a shared store or alternative.

### Q20.4 [S] (Code) — Unversioned Event Contract

**What assumptions does this event-based communication make, and how could its contract be made safer?**

```javascript
// Microfrontend A
window.dispatchEvent(
  new CustomEvent("data-updated", { detail: data })
);

// Microfrontend B
window.addEventListener("data-updated", (event) => {
  updateUI(event.detail);
});
```

- Discuss event naming, payload schema validation, ownership, duplicate delivery, ordering assumptions, and listener cleanup.
- Explain how the code would change if the data were sensitive or the consumer needed a guaranteed response.

### Q20.5 [S] (Code) — Importing Another Remote's Internals

**What boundary assumption does this import make, and under what circumstances would it be acceptable or problematic?**

```javascript
import { formatDate } from "../microfrontend-b/utils";
```

- Distinguish a deliberate monorepo package dependency from importing private files across independently deployed application boundaries.
- Propose a stable shared package or explicit public contract when independent deployment is required.

### Q20.6 [S] (Code) — React Lazy Loading

**What additional behavior is required around this lazy component to give users a reliable loading and failure experience?**

```javascript
const RemoteComponent = React.lazy(() => import("remote/Component"));
```

- Discuss the required `Suspense` loading fallback and an appropriate error boundary for rendering/import failures.
- Explain why a fallback is not the same as retry policy, and how a remote-specific boundary can prevent unrelated UI from disappearing.

### Q20.7 [S] (Code) — Shell-Owned Routes

**Does this route list necessarily violate microfrontend independence? What architectural details would determine the answer?**

```javascript
const routes = [
  { path: "/catalog", component: Catalog },
  { path: "/cart", component: Cart },
  { path: "/checkout", component: Checkout }
];
```

- Consider whether the shell intentionally owns stable top-level routes or must change for every remote deployment.
- Discuss runtime registration/discovery, route contracts, nested routing, and the trade-offs of static versus dynamic configuration.

### Q20.8 [S] (Code) — Root-Path Conflict

**What routing conflict might arise from this remote configuration, and how would you establish route ownership?**

```javascript
const routes = [{ path: "/", component: RemoteRoot }];
```

- Consider whether the remote is mounted at the application root or under a shell-owned base path.
- Discuss direct links, history ownership, base href/public path, and router integration.

### Q20.9 [S] (Code) — Repeated Session Refresh

**What failure modes can this refresh loop create, and how should session renewal be coordinated?**

```javascript
setInterval(() => refreshToken(), 60_000);
```

- Discuss multiple remote instances, overlapping requests, expired sessions, tab coordination, cleanup, and refresh-token rotation where relevant.
- Explain why refresh timing should be based on session semantics and server responses rather than an unconditional interval alone.

### Q20.10 [S] (Code) — Browser Token Storage

**What threat model should be considered before using this storage approach, and what alternatives could be appropriate?**

```javascript
localStorage.setItem("access_token", token);
```

- Discuss JavaScript accessibility, XSS, token lifetime, BFF-managed sessions, cookies, CSRF, and the application's origin/deployment model.
- Avoid presenting a storage change as sufficient without considering surrounding controls.

### Q20.11 [S] (Code) — Dynamic Remote Manifest

**What operational and security risks arise from this manifest entry, and how would you manage version selection?**

```json
{
  "remotes": {
    "catalog": "https://cdn.example.com/catalog/latest/remoteEntry.js"
  }
}
```

- Discuss mutable URLs, immutable release identifiers, manifest validation, origin policy, rollback, cache behavior, and artifact trust.
- Explain how the platform would prevent a stale shell or a compromised configuration source from silently selecting an unsafe remote.

### Q20.12 [S] (Code) — Lifecycle Cleanup

**What resources could leak through this lifecycle, and how should the public integration contract handle partial initialization and unmounting?**

```javascript
export function mount(element) {
  element.innerHTML = template;
  element.addEventListener("click", handleClick);
}
```

- Discuss event listener cleanup, DOM ownership, duplicate mounts, pending requests, timers, subscriptions, and failure after partial setup.
- Propose an idempotent lifecycle API or framework-specific cleanup strategy.

### Q20.13 [S] (Code) — Module Federation Shared Version

**What does this configuration request, and what additional information is needed before concluding that it will or will not work?**

```javascript
shared: {
  react: {
    singleton: true,
    requiredVersion: "18.0.0"
  }
}
```

- Discuss semver range intent, fallback providers, shared-scope initialization, the versions actually available, and compatibility with the consuming framework packages.
- Explain why a singleton can prevent multiple instances but cannot guarantee semantic compatibility.

### Q20.14 [S] (Code) — Mutable Remote Entry URL

**What cache and rollout risks does this URL create, and how could the system support controlled upgrades and rollback?**

```javascript
const remoteUrl = "https://cdn.example.com/catalog/remoteEntry.js";
```

- Compare immutable versioned artifact URLs with a mutable manifest or pointer.
- Discuss CDN cache policy, retention of older assets, and compatibility with clients running cached shell code.

### Q20.15 [S] (Code) — Correlation Missing from Error Logs

**What context would you add to make this error actionable in production?**

```javascript
console.error("Remote failed");
```

- Consider remote name, artifact/version, route, lifecycle stage, correlation or trace identifier, error cause, browser/device context, and deployment marker.
- Discuss safe redaction and how client errors can be correlated with CDN or API telemetry.

### Q20.16 [S] (Code) — Shared Design-System Upgrade

**What release-coupling risk is suggested by this dependency declaration, and what additional facts would you inspect before changing the version policy?**

```json
{
  "dependencies": {
    "@company/design-system": "5.0.0"
  }
}
```

- Distinguish an exact direct dependency from a policy that forces every consumer to release simultaneously.
- Discuss semantic versioning, compatibility tests, consumer support, deprecation, and when a coordinated breaking release is justified.

---

## 21. Scenario-Based Interviews

These longer scenarios are designed for a 20–40 minute discussion. Ask the candidate to structure the investigation, state assumptions, compare options, and identify measurable evidence. Do not expect one prescribed technology choice where the answer depends on constraints.

### Q21.1 [S] (Scenario) — Remote Failure Blanks the Product

**Scenario:** A new remote release causes the entire application to render blank for some users. Others remain unaffected because they are using cached shell assets or a different CDN region.

**Question:** Lead the incident investigation and propose a resilient deployment and recovery design.

- Which browser, CDN, manifest, artifact-version, and runtime signals would you inspect first?
- How would you restore service and determine whether a manifest switch, artifact rollback, or shell rollback is safest?
- What changes would prevent a single remote failure from blanking unrelated product areas?
- How would you verify the fix across cached clients and regional delivery paths?

### Q21.2 [S] (Scenario) — Autonomy Versus Runtime Cost

**Scenario:** Several remotes are independently deployed, but every page downloads multiple framework runtimes and duplicate libraries. Sharing them reduces transfer size but introduces singleton conflicts and synchronized upgrades.

**Question:** Recommend a dependency and composition strategy that balances performance with genuine release independence.

- What measurements would you collect beyond compressed bundle size?
- Which dependencies, if any, should be shared, duplicated, or moved behind a stable component/package boundary?
- How would you test framework compatibility and avoid making upgrades dependent on a single coordinated release?

### Q21.3 [S] (Scenario) — Contracts and Hidden Coupling

**Scenario:** An event bus, global store, and cross-remote imports have evolved without ownership. Small domain changes routinely require releases from several teams.

**Question:** Map the coupling and design a staged path to explicit contracts and clearer state ownership.

- How would you identify producers, consumers, implicit ordering assumptions, and the real source of truth for each piece of state?
- Which dependencies should become APIs, events, packages, or a single consolidated boundary?
- How would you migrate without a big-bang rewrite and verify that coordination has decreased?

### Q21.4 [S] (Scenario) — Secure Third-Party Integration

**Scenario:** A partner UI must be embedded into a product that handles sensitive account information. Product stakeholders want visual integration, while security requires the partner to have minimal access to host data and credentials.

**Question:** Design the integration boundary, communication protocol, and incident response model.

- Compare direct script integration with a separate-origin sandboxed iframe.
- Define permitted navigation, messages, identity handoff, permissions, artifact trust, and revocation behavior.
- Explain how you would test isolation and what risks remain even after applying the controls.

### Q21.5 [S] (Scenario) — Aggregate Performance Regression

**Scenario:** Each team meets its individual performance budget, but the composed application misses its user-centric performance target, especially on lower-end mobile devices.

**Question:** Establish the likely causes, optimization sequence, and governance model.

- Which route-level and real-user metrics would help distinguish network, JavaScript execution, rendering, hydration, and API bottlenecks?
- How would you decide between dependency changes, boundary changes, lazy loading, SSR/edge composition, and reducing functionality on critical paths?
- How would you assign accountability for shared overhead and prevent regressions from returning?

### Q21.6 [L] (Scenario) — Modernization with Legacy Coexistence

**Scenario:** A large SPA must keep shipping while selected routes move to a new framework. The legacy application has shared session state, complex routing, and global CSS; a complete rewrite is not feasible.

**Question:** Design an incremental modernization plan with explicit boundaries, coexistence, cutover, and exit criteria.

- Which route or capability would you extract first, and what evidence supports that choice?
- Compare route isolation, Web Components, Module Federation, and iframes for the actual legacy constraints.
- How would you preserve session continuity, deep links, accessibility, rollback, and API ownership during coexistence?
- What temporary compatibility layers would be created, who owns them, and how would they be retired?

### Q21.7 [L] (Scenario) — Regional and Tenant-Specific Delivery

**Scenario:** A global product serves multiple regions and tenants. Some features vary by tenant, remote assets are delivered through regional CDNs, and releases do not propagate everywhere at the same time.

**Question:** Design runtime configuration, manifest selection, caching, rollout, and verification for regional and tenant variation.

- How would you partition configuration by environment, region, and tenant without exposing secrets or mixing tenant-specific capabilities?
- What are the cache, compatibility, and rollback implications of configuration propagation delays?
- How would you test the supported combinations and detect a misconfiguration before it affects a large user cohort?

### Q21.8 [L] (Scenario) — Proving Architecture Value

**Scenario:** Leadership funded a microfrontend program to improve delivery autonomy, but releases still require coordination and the platform has become expensive to maintain.

**Question:** Build an evidence-based recommendation to continue, reshape, or simplify the architecture.

- What baseline and outcome measures would you compare, including lead time, deployment frequency, change-failure rate, recovery, coordination effort, runtime performance, and platform cost?
- How would you separate architectural effects from changes in staffing, team ownership, and delivery practices?
- Which boundaries or patterns would you consolidate first, and how would you manage migration risk?
- How would you communicate the decision and define a review point?

### Q21.9 [A] (Scenario) — Enterprise Governance and Exceptions

**Scenario:** An enterprise has many teams, legacy applications, third-party integrations, and regulated product areas. Teams need autonomy, but some runtime, identity, security, accessibility, and reliability requirements must be consistent.

**Question:** Propose an enterprise governance model that specifies mandatory controls, recommended practices, ownership, exceptions, and continuous evolution.

- Which standards should be policy-as-code or release gates, and which should remain design guidance?
- How would risk classification influence composition, artifact trust, session boundaries, testing evidence, and operational support?
- How would you handle exceptions, teams moving at different speeds, and patterns that no longer deliver value?
- Which measures would demonstrate that governance improves delivery and risk outcomes rather than merely increasing compliance activity?
