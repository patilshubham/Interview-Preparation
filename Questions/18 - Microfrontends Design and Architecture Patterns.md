# Microfrontends Design & Architecture Patterns — Interview Question Bank

**Purpose:** A curated, interview-ready question bank covering microfrontend fundamentals, boundary design, composition strategies, runtime integration, state and communication, security, performance, deployment, migration, and enterprise governance for software engineers, senior engineers, technical leads, and software architects. Questions are organized by topic, progress from fundamentals to architect-level reasoning, and include realistic scenario-based questions with structured follow-ups. Main questions are independently understandable; follow-ups explore depth, trade-offs, failure modes, and production implications.

**How to use:** Levels indicate the depth of reasoning expected — [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Questions marked **(Scenario)** describe a realistic engineering situation. Questions marked **(Code)** include a snippet to read and critique. Short alternatives are optional, more conversational ways to open the same topic. This bank focuses on microfrontend design and architecture; general microservices, DDD, .NET/ASP.NET Core, and Angular topics have separate banks, though cross-references are noted where useful.

---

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

**Q1.1 [J]** What is a component, and how does component-based development work?

**Q1.2 [J]** What is client-side routing, and how does browser navigation work?

**Q1.3 [M]** What is HTTP caching, and how does it differ from CDN caching?

**Q1.4 [M]** What is a JavaScript module, what is a package, and what is bundling?

**Q1.5 [S]** What is Domain-Driven Design, and what is a bounded context?

**Q1.6 [S]** What is an independently deployable unit, and why does it matter?

**Q1.7 [L] (Scenario)** You need to explain microfrontends to a backend developer.

- **Q1.7.1:** What misconceptions would you correct?
- **Q1.7.2:** What analogy would you use to make it concrete?

**Q1.8 [J]** What is a microfrontend, and what problem does it solve?

**Q1.9 [J]** What is an independently owned frontend slice, and why does ownership matter?

**Q1.10 [M]** What is business-domain alignment, and how does it guide boundaries?

**Q1.11 [M]** What is end-to-end team ownership, and what does it include?

**Q1.12 [S]** What is independent delivery, and why is it the primary goal?

**Q1.13 [S]** What is incremental integration, and how does it work?

**Q1.14 [S]** Is microfrontends an organizational architecture or a technical one, and why does it matter?

**Q1.15 [L] (Scenario)** You are defining what microfrontends mean for your organization.

- **Q1.15.1:** What criteria would you set?
- **Q1.15.2:** How would you handle teams that interpret the definition loosely?

**Q1.16 [A] (Scenario)** You are governing microfrontend adoption across an enterprise.

- **Q1.16.1:** What governance would you put in place?
- **Q1.16.2:** How would you handle teams that resist?

---

## 2. When to Use (and Not Use) Microfrontends

**Q2.1 [J]** When do microfrontends help? Give examples.

**Q2.2 [M]** How do multiple autonomous product teams benefit?

**Q2.3 [M]** What is independent release cadence, and why does it matter?

**Q2.4 [S]** How does incremental modernization benefit from microfrontends?

**Q2.5 [S]** What are different lifecycle needs across domains, and how do they affect architecture?

**Q2.6 [S] (Scenario)** A company has one frontend team but wants microfrontends for future scaling.

- **Q2.6.1:** What simpler architecture would you recommend now?
- **Q2.6.2:** What signals would justify revisiting the decision?

**Q2.7 [J]** When should microfrontends not be used?

**Q2.8 [M]** Why is a small product or team a poor fit?

**Q2.9 [M]** What are tightly coupled user journeys, and why do they resist splitting?

**Q2.10 [S]** What is shared release ownership, and why is it incompatible?

**Q2.11 [S]** What is insufficient engineering platform, and how does it affect success?

**Q2.12 [S]** Why is technology choice as the only motivation dangerous?

**Q2.13 [S] (Scenario)** A team proposes microfrontends primarily to use different frameworks.

- **Q2.13.1:** How would you evaluate the proposal?
- **Q2.13.2:** What would you recommend?

**Q2.14 [L] (Scenario)** You are assessing whether microfrontends are justified for a specific organization.

- **Q2.14.1:** What factors would you consider?
- **Q2.14.2:** How would you document the decision?

**Q2.15 [L] (Scenario)** You need to redirect a team away from microfrontends.

- **Q2.15.1:** What alternatives would you propose?
- **Q2.15.2:** How would you frame the conversation constructively?

**Q2.16 [A] (Scenario)** You are establishing criteria for when microfrontends are appropriate across an enterprise.

- **Q2.16.1:** What criteria would you set?
- **Q2.16.2:** How would you handle teams that disagree?

---

## 3. Boundary Design & Decomposition

**Q3.1 [J]** What is a vertical business capability, and how does it guide boundaries?

**Q3.2 [J]** What is a bounded context, and how does it apply to the frontend?

**Q3.3 [M]** What is route ownership, and what is page ownership?

**Q3.4 [M]** What is data ownership, and what is API ownership?

**Q3.5 [S]** Why avoid splits by technical layer, and what problems do they cause?

**Q3.6 [S]** Why avoid components that require coordinated changes, and what would you do instead?

**Q3.7 [S] (Scenario)** Two proposed microfrontends always change together and share one release deadline.

- **Q3.7.1:** Should they remain separate?
- **Q3.7.2:** What would you recommend, and what evidence would you collect first?

**Q3.8 [S] (Scenario)** A team wants one microfrontend for every dashboard widget.

- **Q3.8.1:** How would you evaluate granularity, ownership, and runtime cost?
- **Q3.8.2:** What would you recommend?

**Q3.9 [S] (Scenario)** Checkout crosses catalog, cart, pricing, and payment domains on one page.

- **Q3.9.1:** Where would you place composition and workflow ownership?
- **Q3.9.2:** What would you design?

**Q3.10 [S] (Scenario)** A settings area has many routes but one team and one deployment cadence.

- **Q3.10.1:** Would route count alone justify multiple microfrontends?
- **Q3.10.2:** What would you recommend?

**Q3.11 [S] (Scenario)** Teams disagree whether a boundary should follow UI layout or backend services.

- **Q3.11.1:** Which business and change-coupling signals would you use?
- **Q3.11.2:** How would you resolve the disagreement?

**Q3.12 [S] (Scenario)** A microfrontend only wraps shared components and owns no business capability.

- **Q3.12.1:** What evidence would justify keeping it independent?
- **Q3.12.2:** What would you do instead?

**Q3.13 [S]** How would you decompose by business capability, subdomain, route, user journey, or independently changeable area?

**Q3.14 [S]** Why prefer coarse-grained boundaries before fine-grained widgets?

**Q3.15 [L] (Scenario)** You are leading boundary discovery for a microfrontend architecture.

- **Q3.15.1:** What techniques would you use?
- **Q3.15.2:** How would you validate the boundaries before committing?

**Q3.16 [A] (Scenario)** You are governing boundaries across an enterprise.

- **Q3.16.1:** What governance would you put in place?
- **Q3.16.2:** How would you detect boundary drift over time?

---

## 4. Core Architecture Elements & Composition Strategies

**Q4.1 [J]** What is an Application Shell, and what is a microfrontend?

**Q4.2 [J]** What is a composition layer, and what is a shared design system?

**Q4.3 [M]** What is a Backend for Frontend, and how does it relate to microfrontends?

**Q4.4 [M]** What is runtime configuration, and what is a manifest?

**Q4.5 [S]** What is the role of a composition layer, and how does it work?

**Q4.6 [S]** What is a shared design system, and what belongs in it?

**Q4.7 [S] (Scenario)** A shared header contains increasingly complex business rules from every domain.

- **Q4.7.1:** How would you keep the shell from becoming a frontend monolith?
- **Q4.7.2:** What would you change?

**Q4.8 [J]** What is build-time composition, and what is runtime composition?

**Q4.9 [J]** What is route-level composition, and what is component-level composition?

**Q4.10 [M]** What is server-side composition, and what is iframe composition?

**Q4.11 [M]** What is hybrid composition, and when would you use it?

**Q4.12 [S]** What are the trade-offs of build-time composition, runtime composition, route-level composition, component-level composition, server-side composition, and iframes?

**Q4.13 [S] (Scenario)** A team wants component-level composition for every widget.

- **Q4.13.1:** What would you evaluate?
- **Q4.13.2:** What would you recommend?

**Q4.14 [S] (Scenario)** A legacy application must be integrated into a new shell.

- **Q4.14.1:** Would you use an iframe, Web Components, or Module Federation?
- **Q4.14.2:** What trade-offs would you weigh?

**Q4.15 [L] (Scenario)** You are designing the core architecture for a microfrontend platform.

- **Q4.15.1:** What composition strategy would you choose, and why?
- **Q4.15.2:** What would you standardize across teams?

**Q4.16 [L] (Scenario)** You are choosing a composition strategy for a specific system.

- **Q4.16.1:** What factors matter?
- **Q4.16.2:** How would you sequence adoption?

**Q4.17 [A] (Scenario)** You are governing core architecture and composition strategies across an enterprise.

- **Q4.17.1:** What would you standardize, and what would you leave to teams?
- **Q4.17.2:** How would you handle teams that want different strategies?

---

## 5. Shell Design, Routing & Navigation

**Q5.1 [J]** What is an Application Shell, and what does it contain?

**Q5.2 [M]** What is the page frame and layout, and who owns it?

**Q5.3 [M]** What is top-level navigation, and who owns it?

**Q5.4 [S]** What is authentication bootstrap, and how should it work?

**Q5.5 [S]** What is microfrontend discovery, and what is loading?

**Q5.6 [S]** What is global error handling, and how should it work?

**Q5.7 [S]** What business logic should not be in the shell, and why?

**Q5.8 [S] (Scenario)** A shared header contains increasingly complex business rules from every domain.

- **Q5.8.1:** How would you keep the shell from becoming a frontend monolith?
- **Q5.8.2:** What would you change?

**Q5.9 [S]** What is a stable shell contract, and why does it matter?

**Q5.10 [S]** What is route registration, remote discovery, shared context bootstrap, and shell version compatibility?

**Q5.11 [S]** What is shell-owned top-level routing, and what is microfrontend-owned nested routing?

**Q5.12 [S]** What is the URL as shared application state, and why does it matter?

**Q5.13 [S]** What is a navigation contract, and how would you define it?

**Q5.14 [S] (Scenario)** The shell and a remote both control browser history, causing duplicate navigation and broken back buttons.

- **Q5.14.1:** How should routing ownership change?
- **Q5.14.2:** What would you fix?

**Q5.15 [S] (Scenario)** Deep links work from in-app navigation but return `404` on browser refresh.

- **Q5.15.1:** Which CDN or server routing rule is missing?
- **Q5.15.2:** What would you fix?

**Q5.16 [J]** What is route-level composition, and how does it work?

**Q5.17 [M]** What is one microfrontend per major route, and why does it help?

**Q5.18 [S]** What is independent loading, and how does it work?

**Q5.19 [S]** What is coarse-grained integration, and what are the trade-offs?

**Q5.20 [L] (Scenario)** You are designing route-level composition and routing for a platform.

- **Q5.20.1:** How would you assign route ownership?
- **Q5.20.2:** How would you keep the navigation consistent?

**Q5.21 [A] (Scenario)** You are governing shell and routing design across an enterprise.

- **Q5.21.1:** What would you standardize?
- **Q5.21.2:** How would you handle teams that resist?

---

## 6. Communication, State & UI Consistency

**Q6.1 [J]** What is URL-driven communication, and how does it work?

**Q6.2 [M]** What is a browser event, and when would you use one?

**Q6.3 [M]** What is an explicit callback, and what is an interface?

**Q6.4 [S]** What is backend-mediated state, and when would you use it?

**Q6.5 [S]** Why avoid a global shared store by default?

**Q6.6 [S] (Scenario)** Two microfrontends emit events with the same name but incompatible payloads.

- **Q6.6.1:** How would you version and govern event contracts?
- **Q6.6.2:** What would you change?

**Q6.7 [S] (Scenario)** A user updates a profile in one microfrontend, but another displays stale data.

- **Q6.7.1:** Would you use an event, cache invalidation, or server refetch?
- **Q6.7.2:** What would you choose, and why?

**Q6.8 [S] (Scenario)** An event bus contains dozens of undocumented events and hidden workflows.

- **Q6.8.1:** When should communication move to explicit contracts or backend orchestration?
- **Q6.8.2:** What would you change?

**Q6.9 [S]** What is event schema evolution, event ordering, and duplicate handling?

**Q6.10 [S]** What is a shared server-state cache boundary, and what is an optimistic update across domains?

**Q6.11 [S]** What is cross-tab communication, and what is cross-window communication?

**Q6.12 [S]** What is URL consistency, and why does it matter?

**Q6.13 [S]** How would you avoid event-driven hidden coupling?

**Q6.14 [S] (Scenario)** A shared store is proposed for authentication, cart, theme, and all domain data.

- **Q6.14.1:** Which state is truly global?
- **Q6.14.2:** What would you recommend?

**Q6.15 [S] (Scenario)** Several microfrontends mutate one global Redux store, and every schema change requires coordinated releases.

- **Q6.15.1:** How would you restore domain ownership?
- **Q6.15.2:** What would you change?

**Q6.16 [J]** What is a design token, and why is it important?

**Q6.17 [M]** What is a reusable design-system component, and what belongs in it?

**Q6.18 [M]** What is an accessibility standard, and how would you enforce it?

**Q6.19 [S]** What are product-wide navigation conventions, and how would you maintain them?

**Q6.20 [S]** How would you achieve central consistency without shared business logic?

**Q6.21 [S] (Scenario)** A remote's global CSS changes buttons in every other domain.

- **Q6.21.1:** Which isolation and design-system strategies would you apply?
- **Q6.21.2:** What would you change?

**Q6.22 [S] (Scenario)** Each team implements modals independently, producing z-index and focus-management failures.

- **Q6.22.1:** What belongs in shared platform primitives?
- **Q6.22.2:** What would you change?

**Q6.23 [S] (Scenario)** Design-system updates require all teams to release simultaneously.

- **Q6.23.1:** How would versioning and backward compatibility improve autonomy?
- **Q6.23.2:** What would you change?

**Q6.24 [L] (Scenario)** You are designing communication and state management for a platform.

- **Q6.24.1:** How would you define state ownership and communication contracts?
- **Q6.24.2:** How would you keep the design understandable?

**Q6.25 [L] (Scenario)** You are governing UI consistency and design systems across an enterprise.

- **Q6.25.1:** What would you standardize?
- **Q6.25.2:** How would you balance consistency against team autonomy?

**Q6.26 [A] (Scenario)** You are governing communication and state across an enterprise.

- **Q6.26.1:** What governance would you put in place?
- **Q6.26.2:** How would you measure effectiveness?

**Q6.27 [A] (Scenario)** You are building a design-system governance model.

- **Q6.27.1:** Who owns the design system?
- **Q6.27.2:** How would you handle exceptions?

---

## 7. Client-Side & Build-Time Composition

**Q7.1 [S]** What is a host application, and what is a remote application?

**Q7.2 [S]** What is runtime module loading, and how does it work?

**Q7.3 [S]** What is Module Federation, and what problem does it solve?

**Q7.4 [S]** What are import maps, and when would you use them?

**Q7.5 [S]** What are Web Components, and how do they support microfrontends?

**Q7.6 [S]** What is a microfrontend orchestration framework?

**Q7.7 [S]** What is a loading boundary, and what is an error boundary?

**Q7.8 [S] (Scenario)** A remote works in local development but fails behind the production CDN.

- **Q7.8.1:** Which origin, MIME type, CSP, caching, and public-path settings would you inspect?
- **Q7.8.2:** What would you fix?

**Q7.9 [S]** What is a shared package dependency, and when would you use it?

**Q7.10 [S]** What is simple local integration?

**Q7.11 [S]** What is single build and release coupling, and why is it a problem?

**Q7.12 [S]** What is version alignment, and how would you manage it?

**Q7.13 [S]** When is build-time composition appropriate?

**Q7.14 [S] (Scenario)** A stable shared UI library is needed across teams.

- **Q7.14.1:** Would you use build-time or runtime composition?
- **Q7.14.2:** What would you choose, and why?

**Q7.15 [L] (Scenario)** You are designing client-side and build-time composition for a platform.

- **Q7.15.1:** What would you standardize?
- **Q7.15.2:** How would you handle teams that need different approaches?

**Q7.16 [L] (Scenario)** You are choosing build-time composition for a specific use case.

- **Q7.16.1:** What factors would drive the choice?
- **Q7.16.2:** What would you recommend?

**Q7.17 [A] (Scenario)** You are governing client-side and build-time composition across an enterprise.

- **Q7.17.1:** What governance would you put in place?
- **Q7.17.2:** How would you measure effectiveness?

---

## 8. Server-Side, Edge & Iframe Composition

**Q8.1 [S]** What is a server-rendered fragment, and how does it work?

**Q8.2 [S]** What is edge-side assembly, and when would you use it?

**Q8.3 [S]** What is fragment caching, and how does it work?

**Q8.4 [S]** What is initial-render performance, and how does it compare to client-side?

**Q8.5 [S]** What is failure handling, and what is timeout handling?

**Q8.6 [S]** What is hydration coordination, and why is it important?

**Q8.7 [S] (Scenario)** One optional widget is slow and delays the entire server-rendered page.

- **Q8.7.1:** How would fragment deadlines and streaming change composition?
- **Q8.7.2:** What would you change?

**Q8.8 [S] (Scenario)** Server-side composition improves first render but increases origin latency and operational complexity.

- **Q8.8.1:** When is the trade-off justified?
- **Q8.8.2:** What would you recommend?

**Q8.9 [S]** What is runtime isolation, and what is CSS isolation?

**Q8.10 [S]** What is security sandboxing, and how does it work?

**Q8.11 [S]** What are accessibility challenges, and what are responsive-layout challenges with iframes?

**Q8.12 [S]** What is navigation complexity, and what is communication complexity?

**Q8.13 [S]** When would you use an iframe for untrusted or legacy applications?

**Q8.14 [S] (Scenario)** An untrusted partner UI must appear inside the product.

- **Q8.14.1:** Would an iframe sandbox provide an appropriate isolation boundary?
- **Q8.14.2:** What would you recommend?

**Q8.15 [S]** What is server-side fragment composition, streaming rendering, selective hydration, progressive hydration, hydration-order dependency, server and client version alignment, and hydration mismatch recovery?

**Q8.16 [S]** Who owns SEO, and who owns social metadata in a server-rendered microfrontend architecture?

**Q8.17 [L] (Scenario)** You are designing server-side composition for a platform.

- **Q8.17.1:** How would you handle failure, timeouts, and hydration?
- **Q8.17.2:** How would you measure performance?

**Q8.18 [L] (Scenario)** You are designing an iframe integration for a legacy or untrusted application.

- **Q8.18.1:** How would you isolate, sandbox, and communicate?
- **Q8.18.2:** What trade-offs would you accept?

**Q8.19 [A] (Scenario)** You are governing server-side composition and iframe usage across an enterprise.

- **Q8.19.1:** What governance would you put in place?
- **Q8.19.2:** How would you handle teams that want to use them inconsistently?

**Q8.20 [A] (Scenario)** You are governing SSR across an enterprise.

- **Q8.20.1:** What standards would you set?
- **Q8.20.2:** How would you measure effectiveness?

---

## 9. Shared Dependencies & Module Federation

**Q9.1 [S]** What is framework sharing, and what is runtime sharing?

**Q9.2 [S]** What is a singleton dependency, and why can it cause problems?

**Q9.3 [S]** What is version compatibility, and how would you manage it?

**Q9.4 [S]** What is duplicate dependency cost, and how would you measure it?

**Q9.5 [S]** What is shared-library coupling, and how would you avoid it?

**Q9.6 [S]** What is independent upgrade, and why is it important?

**Q9.7 [S] (Scenario)** The host and remote require incompatible singleton framework versions.

- **Q9.7.1:** How would you diagnose and resolve version negotiation?
- **Q9.7.2:** What would you change?

**Q9.8 [S] (Scenario)** Sharing every dependency improves bundle size but remote deployments begin breaking each other.

- **Q9.8.1:** Where should the sharing boundary move?
- **Q9.8.2:** What would you change?

**Q9.9 [S]** What is share-nothing, share stable platform libraries, share framework runtime selectively, and multiple framework versions?

**Q9.10 [S]** What is a required version range, and what is a singleton conflict?

**Q9.11 [S]** What is a dependency budget, and how would you enforce it?

**Q9.12 [S]** What is upgrade sequencing, and how would you manage it?

**Q9.13 [S]** What is a host container, a remote container, an exposed module, a remote entry, a manifest, and a shared dependency scope?

**Q9.14 [S]** What is version negotiation, singleton initialization, dynamic remote resolution, eager loading, and lazy loading in Module Federation?

**Q9.15 [L] (Scenario)** You are designing a shared dependency strategy across a platform.

- **Q9.15.1:** What would you share, and what would you keep independent?
- **Q9.15.2:** How would you enforce the strategy?

**Q9.16 [L] (Scenario)** You are designing Module Federation for a platform.

- **Q9.16.1:** How would you configure version negotiation and singleton initialization?
- **Q9.16.2:** How would you handle independent upgrades?

**Q9.17 [A] (Scenario)** You are governing dependencies and Module Federation across an enterprise.

- **Q9.17.1:** What standards would you set?
- **Q9.17.2:** How would you handle teams that resist?

---

## 10. Integration Contracts & Runtime Lifecycle

**Q10.1 [S]** What is a bootstrap lifecycle, mount, update, and unmount?

**Q10.2 [S]** What is an input contract, and what is an output contract?

**Q10.3 [S]** What is a route-registration contract?

**Q10.4 [S]** What is capability discovery?

**Q10.5 [S]** What is contract versioning, runtime compatibility checking, and graceful rejection of incompatible remotes?

**Q10.6 [S] (Scenario)** A cached shell loads a newly deployed remote with an incompatible contract.

- **Q10.6.1:** How would contract versioning handle version skew?
- **Q10.6.2:** What would you implement?

**Q10.7 [S] (Scenario)** A remote partially mounts and leaks listeners when navigation occurs.

- **Q10.7.1:** Which lifecycle contract and cleanup tests are missing?
- **Q10.7.2:** What would you fix?

**Q10.8 [S]** What is a consumer-driven contract, and how does it work?

**Q10.9 [S]** What is schema compatibility, type compatibility, and additive evolution?

**Q10.10 [S]** What is a deprecation window, a compatibility matrix, contract telemetry, and an ownership and support policy?

**Q10.11 [S] (Scenario)** All microfrontends pass their own tests, but the integrated application fails after one contract change.

- **Q10.11.1:** Which compatibility test was missing?
- **Q10.11.2:** What would you change?

**Q10.12 [L] (Scenario)** You are designing runtime integration contracts for a platform.

- **Q10.12.1:** What would you standardize across remotes?
- **Q10.12.2:** How would you handle version skew?

**Q10.13 [L] (Scenario)** You are governing contracts across an enterprise.

- **Q10.13.1:** What governance would you put in place?
- **Q10.13.2:** How would you detect drift?

**Q10.14 [A] (Scenario)** You are building a contract governance model.

- **Q10.14.1:** What would you standardize, and what would you leave to teams?
- **Q10.14.2:** How would you handle teams that resist?

---

## 11. Authentication, Security & Isolation

**Q11.1 [S]** What is shared sign-in experience, and how would you implement it?

**Q11.2 [S]** What is shell session bootstrap, and how does it work?

**Q11.3 [S]** What is a Backend for Frontend session pattern?

**Q11.4 [S]** What is route visibility versus server-side authorization?

**Q11.5 [S]** Why avoid token broadcast between microfrontends?

**Q11.6 [S]** What is consistent session-expiration behavior?

**Q11.7 [S] (Scenario)** Each microfrontend stores a copy of the access token in browser storage.

- **Q11.7.1:** How would a Backend for Frontend reduce exposure?
- **Q11.7.2:** What would you change?

**Q11.8 [S] (Scenario)** Several microfrontends independently refresh the same session and create a request storm.

- **Q11.8.1:** Which layer should own session renewal?
- **Q11.8.2:** What would you change?

**Q11.9 [S] (Scenario)** The shell hides an admin route, but the API accepts requests from ordinary users.

- **Q11.9.1:** Where must authorization be enforced?
- **Q11.9.2:** What would you fix?

**Q11.10 [S] (Scenario)** Logout clears the shell state but leaves a Backend for Frontend session active.

- **Q11.10.1:** Which browser and server sessions must be terminated?
- **Q11.10.2:** What would you fix?

**Q11.11 [S]** What is runtime-loaded code as a trust boundary?

**Q11.12 [S]** What is Content Security Policy, and how does it apply to microfrontends?

**Q11.13 [S]** What is Subresource Integrity, and what are its limitations with dynamic modules?

**Q11.14 [S]** What is a trusted artifact registry, a manifest, and a remote origin allowlist?

**Q11.15 [S]** What is supply-chain security, cross-origin isolation, iframe sandbox, and Permission Policy?

**Q11.16 [S]** What is DOM-based XSS across integration boundaries?

**Q11.17 [S] (Scenario)** A compromised remote artifact can read tokens and DOM data from every other domain.

- **Q11.17.1:** How would trust boundaries and token containment change?
- **Q11.17.2:** What would you change?

**Q11.18 [S] (Scenario)** A remote hosted on a new CDN origin is blocked by Content Security Policy.

- **Q11.18.1:** How would you update trust without allowing arbitrary remote code?
- **Q11.18.2:** What would you change?

**Q11.19 [S] (Scenario)** A remote includes a vulnerable transitive package.

- **Q11.19.1:** How should SBOM, ownership, deployment blocking, and emergency disablement work?
- **Q11.19.2:** What would you change?

**Q11.20 [S]** What are OAuth 2.0, OpenID Connect, Backend for Frontend token containment, cookie scope, SameSite behavior, CSRF protection, session renewal coordination, logout propagation, and step-up authentication in a microfrontend context?

**Q11.21 [S]** Who enforces authorization, and why must APIs enforce it?

**Q11.22 [L] (Scenario)** You are designing authentication and security architecture for a microfrontend platform.

- **Q11.22.1:** How would you handle tokens, sessions, and authorization across the shell and remotes?
- **Q11.22.2:** How would you contain the blast radius of a compromised remote?

**Q11.23 [L] (Scenario)** You are designing security architecture across a platform.

- **Q11.23.1:** What trust levels would you define for first-party and third-party remotes?
- **Q11.23.2:** How would you handle signed artifacts and manifests?

**Q11.24 [A] (Scenario)** You are governing authentication and security across an enterprise.

- **Q11.24.1:** What governance would you put in place?
- **Q11.24.2:** How would you measure effectiveness?

**Q11.25 [A] (Scenario)** You are building a security governance model for microfrontends.

- **Q11.25.1:** What would you standardize, and what would you leave to teams?
- **Q11.25.2:** How would you handle exceptions?

---

## 12. CSS Isolation & Accessibility

**Q12.1 [S]** What are naming conventions, and how do they help?

**Q12.2 [S]** What are CSS Modules, and how do they work?

**Q12.3 [S]** What is scoped styling, and how does it work?

**Q12.4 [S]** What is Shadow DOM, and when would you use it?

**Q12.5 [S]** What are cascade layers?

**Q12.6 [S]** Who owns the global reset, and why does it matter?

**Q12.7 [S]** What are z-index conventions, and what are overlay conventions?

**Q12.8 [S] (Scenario)** A remote's global CSS changes buttons in every other domain.

- **Q12.8.1:** Which isolation and design-system strategies would you apply?
- **Q12.8.2:** What would you change?

**Q12.9 [S] (Scenario)** A Shadow DOM component ignores the product theme and accessibility tooling.

- **Q12.9.1:** How would you balance isolation with shared tokens and semantics?
- **Q12.9.2:** What would you change?

**Q12.10 [S]** What is focus management after composition, and why does it matter?

**Q12.11 [S]** What is route announcement, keyboard navigation across boundaries, and consistent landmarks and headings?

**Q12.12 [S]** Who owns modals and overlays?

**Q12.13 [S]** What is localization, and what is right-to-left layout?

**Q12.14 [S]** What are error and loading-state consistency?

**Q12.15 [S] (Scenario)** Screen-reader focus is lost when a remote is dynamically mounted.

- **Q12.15.1:** Which shell and lifecycle responsibilities apply?
- **Q12.15.2:** What would you fix?

**Q12.16 [S] (Scenario)** Each team implements modals independently, producing z-index and focus-management failures.

- **Q12.16.1:** What belongs in shared platform primitives?
- **Q12.16.2:** What would you change?

**Q12.17 [S] (Scenario)** One microfrontend uses a different localization library and formats dates inconsistently.

- **Q12.17.1:** Which contract should standardize locale context?
- **Q12.17.2:** What would you change?

**Q12.18 [S] (Scenario)** A fallback UI is technically functional but makes the page look broken.

- **Q12.18.1:** How would product-wide loading and error patterns help?
- **Q12.18.2:** What would you change?

**Q12.19 [L] (Scenario)** You are designing CSS isolation and accessibility across a platform.

- **Q12.19.1:** What would you standardize?
- **Q12.19.2:** How would you balance isolation against shared semantics?

**Q12.20 [L] (Scenario)** You are designing accessibility across a microfrontend platform.

- **Q12.20.1:** What responsibilities belong to the shell, and what to remotes?
- **Q12.20.2:** How would you test across boundaries?

**Q12.21 [A] (Scenario)** You are governing styling and accessibility across an enterprise.

- **Q12.21.1:** What governance would you put in place?
- **Q12.21.2:** How would you measure compliance?

---

## 13. Deployment, Observability & Resilience

**Q13.1 [S]** What is an independent pipeline, and how does it work?

**Q13.2 [S]** What is a versioned immutable artifact, and why is it important?

**Q13.3 [S]** What is CDN hosting, and how does it work?

**Q13.4 [S]** What is a runtime manifest, and how does it enable independent deployment?

**Q13.5 [S]** What is canary rollout, and what is staged rollout?

**Q13.6 [S]** What is rollback by manifest, and what is rollback by version?

**Q13.7 [S]** What is cache invalidation, and how would you handle it?

**Q13.8 [S] (Scenario)** A bad remote release breaks only one route.

- **Q13.8.1:** How would immutable artifacts, manifests, canaries, and rollback limit impact?
- **Q13.8.2:** What would you change?

**Q13.9 [S] (Scenario)** A rollback restores JavaScript but stale HTML still references the failed artifact.

- **Q13.9.1:** How would cache strategy and immutable versioning prevent this?
- **Q13.9.2:** What would you fix?

**Q13.10 [S]** What is per-microfrontend error boundary, loading timeout, retry with bounded backoff, cached last-known-good version, and feature-level fallback?

**Q13.11 [S]** What is an optional remote, a critical remote, circuit breaking in server composition, and partial-page degradation?

**Q13.12 [S] (Scenario)** A remote deployment is unavailable and leaves the whole application blank.

- **Q13.12.1:** How would you isolate loading, timeout, and fallback behavior?
- **Q13.12.2:** What would you implement?

**Q13.13 [S] (Scenario)** A runtime manifest is unavailable during page load.

- **Q13.13.1:** Should the application use a cached manifest, last-known-good remote, or fail closed?
- **Q13.13.2:** What would you recommend?

**Q13.14 [S]** What is microfrontend identification, version identification, correlation across shell and remotes, client-side error attribution, RUM, Core Web Vitals by domain, remote load success, remote load latency, a deployment marker, source-map security, and source-map availability?

**Q13.15 [S] (Scenario)** A production error has a minified stack trace but no remote version.

- **Q13.15.1:** Which telemetry and source-map metadata should be present?
- **Q13.15.2:** What would you change?

**Q13.16 [S] (Scenario)** Synthetic monitoring reports success while real users see remote-load failures in one region.

- **Q13.16.1:** Which real-user and CDN signals would you compare?
- **Q13.16.2:** What would you change?

**Q13.17 [L] (Scenario)** You are designing deployment across a microfrontend platform.

- **Q13.17.1:** What deployment patterns would you standardize?
- **Q13.17.2:** How would you ensure independent rollback?

**Q13.18 [L] (Scenario)** You are designing resilience across a platform.

- **Q13.18.1:** How would you classify critical versus optional remotes?
- **Q13.18.2:** How would you test failure paths?

**Q13.19 [L] (Scenario)** You are designing observability across a platform.

- **Q13.19.1:** What would you standardize?
- **Q13.19.2:** How would you correlate errors across the shell and remotes?

**Q13.20 [L] (Scenario)** You are governing releases across a platform.

- **Q13.20.1:** What governance would you put in place?
- **Q13.20.2:** How would you balance independent releases against compatibility?

**Q13.21 [A] (Scenario)** You are governing deployment, observability, and resilience across an enterprise.

- **Q13.21.1:** What standards would you set?
- **Q13.21.2:** How would you measure effectiveness?

**Q13.22 [A] (Scenario)** You are building a release governance model.

- **Q13.22.1:** What would you standardize, and what would you leave to teams?
- **Q13.22.2:** How would you handle teams that resist?

---

## 14. Performance Architecture

**Q14.1 [S]** What is duplicate framework cost, and how would you measure it?

**Q14.2 [S]** What is JavaScript execution budget?

**Q14.3 [S]** What is a network request waterfall, and how would you reduce it?

**Q14.4 [S]** What is preload, and what is prefetch?

**Q14.5 [S]** What is CDN caching, and what is immutable caching?

**Q14.6 [S]** What is route-level code splitting?

**Q14.7 [S]** What is shared-chunk cache behavior?

**Q14.8 [S]** What are Core Web Vitals, and who owns them?

**Q14.9 [S]** What is a performance budget per microfrontend?

**Q14.10 [S] (Scenario)** The page downloads three framework runtimes and duplicate utility libraries.

- **Q14.10.1:** How would you identify what to share without creating lockstep upgrades?
- **Q14.10.2:** What would you change?

**Q14.11 [S] (Scenario)** Runtime composition creates a network waterfall that harms Largest Contentful Paint.

- **Q14.11.1:** Which loading, prefetch, CDN, and boundary changes would you evaluate?
- **Q14.11.2:** What would you change?

**Q14.12 [S] (Scenario)** Every team meets its local bundle budget, but the composed page exceeds the global budget.

- **Q14.12.1:** Who owns aggregate performance?
- **Q14.12.2:** What would you change?

**Q14.13 [S] (Scenario)** A rarely used remote is loaded on every page by the shell.

- **Q14.13.1:** How would route-level lazy loading change the design?
- **Q14.13.2:** What would you change?

**Q14.14 [S] (Scenario)** Real User Monitoring shows one remote is slow only on low-end mobile devices.

- **Q14.14.1:** Which execution and rendering metrics would you inspect?
- **Q14.14.2:** What would you change?

**Q14.15 [S]** What is an initial-load budget, runtime sharing, edge strategy, SSR, hydration, request budget, execution budget, and user-centric performance SLO?

**Q14.16 [S]** How would you govern against aggregate regression?

**Q14.17 [L] (Scenario)** You are designing performance architecture for a microfrontend platform.

- **Q14.17.1:** How would you budget performance across teams and the composed page?
- **Q14.17.2:** How would you measure aggregate impact?

**Q14.18 [L] (Scenario)** You are governing performance across a platform.

- **Q14.18.1:** What would you standardize?
- **Q14.18.2:** How would you handle teams that miss their budget?

**Q14.19 [A] (Scenario)** You are governing performance across an enterprise.

- **Q14.19.1:** What governance would you put in place?
- **Q14.19.2:** How would you measure effectiveness?

**Q14.20 [A] (Scenario)** You are building a performance governance model.

- **Q14.20.1:** What would you standardize, and what would you leave to teams?
- **Q14.20.2:** How would you handle teams that resist?

---

## 15. Testing Strategy

**Q15.1 [S]** What is a unit test, and what is a component test?

**Q15.2 [S]** What is a contract test, and how does it work?

**Q15.3 [S]** What is a shell integration test?

**Q15.4 [S]** What is a critical-journey E2E test?

**Q15.5 [S]** What is a visual regression test?

**Q15.6 [S]** What is an accessibility test?

**Q15.7 [S]** What is a production smoke test?

**Q15.8 [S] (Scenario)** All microfrontends pass their own tests, but the integrated application fails after one contract change.

- **Q15.8.1:** Which compatibility test was missing?
- **Q15.8.2:** What would you change?

**Q15.9 [S] (Scenario)** End-to-end tests are slow and flaky because every test deploys the entire estate.

- **Q15.9.1:** How would you rebalance component, contract, integration, and journey tests?
- **Q15.9.2:** What would you change?

**Q15.10 [S]** What is a contract fixture, a compatibility suite, an ephemeral integration environment, version-skew testing, remote outage injection, latency injection, a browser matrix, a device matrix, synthetic critical-journey monitoring, and production canary verification?

**Q15.11 [S] (Scenario)** A canary remote causes errors only when paired with an older cached shell.

- **Q15.11.1:** How would you test and observe version combinations?
- **Q15.11.2:** What would you change?

**Q15.12 [L] (Scenario)** You are designing a testing strategy for a microfrontend platform.

- **Q15.12.1:** How would you balance component, contract, integration, and journey tests?
- **Q15.12.2:** How would you keep the suite fast and stable?

**Q15.13 [L] (Scenario)** You are designing advanced testing across a platform.

- **Q15.13.1:** How would you test version skew and cross-version compatibility?
- **Q15.13.2:** How would you test failure paths?

**Q15.14 [A] (Scenario)** You are governing testing across an enterprise.

- **Q15.14.1:** What would you require, and what would you recommend?
- **Q15.14.2:** How would you measure quality outcomes?

---

## 16. Migration & Modernization

**Q16.1 [S]** What is Strangler Fig at route boundaries, and how does it work?

**Q16.2 [S]** What is monolith shell with extracted domains?

**Q16.3 [S]** What is new shell around legacy routes?

**Q16.4 [S]** When would you use an iframe as temporary isolation?

**Q16.5 [S]** What is an Anti-Corruption Layer?

**Q16.6 [S]** What is shared session during coexistence?

**Q16.7 [S]** What is data and API disentanglement?

**Q16.8 [S]** What is removing temporary compatibility layers?

**Q16.9 [S] (Scenario)** A large SPA must be modernized while features continue shipping.

- **Q16.9.1:** Which route should be extracted first, and how would Strangler migration work?
- **Q16.9.2:** What would you do first?

**Q16.10 [S] (Scenario)** A legacy Angular application and a new framework must coexist.

- **Q16.10.1:** Would route isolation, Web Components, Module Federation, or iframes fit best?
- **Q16.10.2:** What would you recommend?

**Q16.11 [S]** What is capability-based extraction order, Strangler routing, shared platform introduced incrementally, session continuity, navigation continuity, parallel operation, rollback, and exit criteria for legacy integration?

**Q16.12 [L] (Scenario)** You are designing a migration for a large SPA.

- **Q16.12.1:** How would you sequence the extraction?
- **Q16.12.2:** How would you keep the system shippable throughout?

**Q16.13 [L] (Scenario)** You are designing migration architecture across a platform.

- **Q16.13.1:** How would you handle data and API disentanglement?
- **Q16.13.2:** How would you define exit criteria?

**Q16.14 [A] (Scenario)** You are governing modernization across an enterprise.

- **Q16.14.1:** What governance would you put in place?
- **Q16.14.2:** How would you handle teams that cannot move at the same pace?

---

## 17. Framework Integration (Angular & .NET)

**Q17.1 [S]** What is a route-level Angular application, and how does it work?

**Q17.2 [S]** What is Module Federation host and remote?

**Q17.3 [S]** What is Angular Elements, and when would you use it?

**Q17.4 [S]** What are shared Angular runtime trade-offs?

**Q17.5 [S]** What is a dependency-injection boundary, and how does it affect microfrontends?

**Q17.6 [S]** What is Zone and change-detection compatibility, and how would you handle it?

**Q17.7 [S] (Scenario)** A remote Angular microfrontend fails to initialize when the host already loaded a different Angular version.

- **Q17.7.1:** How would you diagnose and resolve it?
- **Q17.7.2:** What would you change?

**Q17.8 [S]** How can Angular applications participate in a microfrontend architecture?

**Q17.9 [S]** What are the trade-offs of sharing Angular as a singleton dependency?

**Q17.10 [S]** When would Angular Elements be preferable to Module Federation?

**Q17.11 [S]** What is an ASP.NET Core Backend for Frontend, and how would you implement one?

**Q17.12 [S]** What is YARP, and when would you use it?

**Q17.13 [S]** What is cookie authentication, and what is antiforgery protection?

**Q17.14 [S]** What is per-domain API aggregation?

**Q17.15 [S]** What is static asset hosting, and what is CDN hosting?

**Q17.16 [S]** How can an ASP.NET Core Backend for Frontend support a microfrontend?

**Q17.17 [S]** When would YARP be useful in a microfrontend platform?

**Q17.18 [S]** How should cookie authentication and antiforgery work with a Backend for Frontend?

**Q17.19 [S]** Should API aggregation occur in the browser, shell, gateway, or Backend for Frontend?

**Q17.20 [L] (Scenario)** You are integrating Angular microfrontends and .NET backends across a platform.

- **Q17.20.1:** What would you standardize across Angular and .NET?
- **Q17.20.2:** How would you handle teams with different technology choices?

**Q17.21 [L] (Scenario)** You are integrating .NET with microfrontends.

- **Q17.21.1:** How would you design the BFF, aggregation, and authentication?
- **Q17.21.2:** What would you standardize?

**Q17.22 [A] (Scenario)** You are governing Angular and .NET microfrontends across an enterprise.

- **Q17.22.1:** What governance would you put in place?
- **Q17.22.2:** How would you measure effectiveness?

---

## 18. Architecture Fitness, Evolution & Simplification

**Q18.1 [S]** What is team autonomy gained, and how would you measure it?

**Q18.2 [S]** What is independent deployment achieved, and how would you verify it?

**Q18.3 [S]** What is change coupling reduced?

**Q18.4 [S]** What is user-experience consistency?

**Q18.5 [S]** What is runtime reliability, and how would you measure it?

**Q18.6 [S]** What is performance cost, platform overhead, and cognitive overhead?

**Q18.7 [S]** How would you prove that microfrontends improved lead time and failure isolation enough to justify their runtime cost?

**Q18.8 [S]** What is change-frequency analysis, and how would you use it?

**Q18.9 [S]** What is team ownership, domain language, and shared user journeys?

**Q18.10 [S]** When would you merge or split boundaries, and what signals would you use?

**Q18.11 [S]** How would you avoid permanent accidental boundaries?

**Q18.12 [S] (Scenario)** An organization has fifty microfrontends and high platform cost but little release autonomy.

- **Q18.12.1:** Which boundaries or services would you consolidate?
- **Q18.12.2:** What would you do?

**Q18.13 [S]** When would you recombine tightly coupled microfrontends, move stable code to shared packages, retire unused integration mechanisms, standardize frameworks, or choose a modular frontend instead?

**Q18.14 [S] (Scenario)** A team proposes microfrontends primarily to use different frameworks.

- **Q18.14.1:** How would you evaluate the proposal?
- **Q18.14.2:** What would you recommend?

**Q18.15 [L] (Scenario)** You are assessing architecture fitness for a microfrontend architecture.

- **Q18.15.1:** How would you measure whether the architecture is delivering value?
- **Q18.15.2:** What would you do if it is not?

**Q18.16 [L] (Scenario)** You are evolving boundaries across a platform.

- **Q18.16.1:** What signals would you use to trigger a boundary change?
- **Q18.16.2:** How would you sequence the change?

**Q18.17 [L] (Scenario)** You are simplifying a microfrontend architecture.

- **Q18.17.1:** What would you consolidate?
- **Q18.17.2:** How would you measure success?

**Q18.18 [A] (Scenario)** You are governing architecture fitness and evolution across an enterprise.

- **Q18.18.1:** What governance would you put in place?
- **Q18.18.2:** How would you handle teams that resist simplification?

**Q18.19 [A] (Scenario)** You are governing simplification across an enterprise.

- **Q18.19.1:** What would you standardize?
- **Q18.19.2:** How would you measure effectiveness?

---

## 19. Organizational Design & Platform Engineering

**Q19.1 [S]** What is a stream-aligned team, and how does it own a microfrontend?

**Q19.2 [S]** What is a frontend platform team, an enabling team, and a community of practice?

**Q19.3 [S]** What are team APIs and contracts?

**Q19.4 [S]** How would you avoid central approval bottlenecks?

**Q19.5 [S] (Scenario)** Leadership wants teams to choose any frontend framework.

- **Q19.5.1:** Which interoperability, hiring, performance, and support costs would you make explicit?
- **Q19.5.2:** What would you recommend?

**Q19.6 [S]** What is a microfrontend template, and why is it useful?

**Q19.7 [S]** What is a local development environment, and how would you set it up?

**Q19.8 [S]** What is a runtime manifest service, and how does it work?

**Q19.9 [S]** What is a standard shell contract?

**Q19.10 [S]** What are observability defaults, security guardrails, and performance guardrails?

**Q19.11 [S]** What is self-service deployment?

**Q19.12 [S] (Scenario)** A central platform team controls every remote registration and release.

- **Q19.12.1:** How would you preserve governance without recreating a bottleneck?
- **Q19.12.2:** What would you change?

**Q19.13 [S]** What is a build template, deployment template, CDN and artifact lifecycle, local orchestration, environment configuration, identity and session integration, telemetry, source maps, a golden path, and escape hatches?

**Q19.14 [S]** What are approved composition strategies, route ownership, namespace ownership, remote registration, contract governance, and manifest governance?

**Q19.15 [S]** How would you isolate legacy and third-party components?

**Q19.16 [S]** What are failure-containment standards?

**Q19.17 [L] (Scenario)** You are designing organizational structure for a microfrontend platform.

- **Q19.17.1:** How would you align teams to boundaries?
- **Q19.17.2:** How would you handle centralization versus autonomy?

**Q19.18 [L] (Scenario)** You are building a frontend platform for microfrontend teams.

- **Q19.18.1:** What would the platform provide, and what would it require?
- **Q19.18.2:** How would you balance standardization against team autonomy?

**Q19.19 [L] (Scenario)** You are designing an enterprise composition model.

- **Q19.19.1:** What composition strategies would you approve?
- **Q19.19.2:** How would you govern exceptions?

**Q19.20 [L] (Scenario)** You are designing a frontend platform architecture.

- **Q19.20.1:** What would you provide across build, deployment, and observability?
- **Q19.20.2:** How would you measure the platform's value?

**Q19.21 [A] (Scenario)** You are governing organizational design across an enterprise.

- **Q19.21.1:** What governance would you put in place?
- **Q19.21.2:** How would you handle teams that resist?

**Q19.22 [A] (Scenario)** You are governing platform engineering across an enterprise.

- **Q19.22.1:** What would you standardize, and what would you leave to teams?
- **Q19.22.2:** How would you measure effectiveness?

**Q19.23 [A] (Scenario)** You are governing composition and platform across an enterprise.

- **Q19.23.1:** What would you standardize?
- **Q19.23.2:** How would you handle teams with different needs?

**Q19.24 [A] (Scenario)** You are governing frontend platform architecture across an enterprise.

- **Q19.24.1:** What would you standardize?
- **Q19.24.2:** How would you measure effectiveness?

---

## 20. Code Reading & Debugging

For each snippet: state what the code does, identify what is wrong or risky, and propose the fix.

**Q20.1 [S] (Code)** What is wrong with this remote loading?

```javascript
const remote = await import("remote/Module");
// Remote fails silently when CDN is down
```

- **Q20.1.1:** What resilience patterns are missing?

**Q20.2 [S] (Code)** What is wrong with this CSS?

```css
/* In a microfrontend */
button {
    background: red;
    padding: 20px;
}
```

- **Q20.2.1:** What isolation strategy should be used?

**Q20.3 [S] (Code)** What is wrong with this shared store?

```javascript
// Shared store across microfrontends
export const store = {
    user: null,
    cart: [],
    theme: "light"
};
```

- **Q20.3.1:** Which state is truly global?

**Q20.4 [S] (Code)** What is wrong with this event bus?

```javascript
// Microfrontend A
window.dispatchEvent(new CustomEvent("data-updated", { detail: data }));

// Microfrontend B
window.addEventListener("data-updated", (e) => {
    updateUI(e.detail); // No schema validation
});
```

- **Q20.4.1:** What contract is missing?

**Q20.5 [S] (Code)** What is wrong with this import?

```javascript
// Microfrontend A imports from Microfrontend B
import { formatDate } from "../microfrontend-b/utils";
```

- **Q20.5.1:** What boundary is being violated?

**Q20.6 [S] (Code)** What is wrong with this dependency setup?

```javascript
// Shell loads Angular 20
// Remote loads Angular 18
```

- **Q20.6.1:** What failure mode does this cause?

**Q20.7 [S] (Code)** What is wrong with this component loading?

```javascript
const RemoteComponent = React.lazy(() => import("remote/Component"));
// No Suspense or error boundary
```

- **Q20.7.1:** What happens when the remote fails?

**Q20.8 [S] (Code)** What is wrong with this routing configuration?

```javascript
// Shell hardcodes every route
const routes = [
    { path: "/catalog", component: Catalog },
    { path: "/cart", component: Cart },
    { path: "/checkout", component: Checkout }
];
```

- **Q20.8.1:** How does this affect independence?

**Q20.9 [S] (Code)** What is wrong with this remote routing?

```javascript
// Remote tries to control root path
const routes = [{ path: "/", component: RemoteRoot }];
```

- **Q20.9.1:** What conflict does this create?

**Q20.10 [S] (Code)** What is wrong with this session handling?

```javascript
// Each microfrontend refreshes token independently
setInterval(() => refreshToken(), 60000);
```

- **Q20.10.1:** What failure mode does this create?

**Q20.11 [S] (Code)** What is wrong with this token storage?

```javascript
localStorage.setItem("access_token", token);
```

- **Q20.11.1:** What alternatives would you consider?

**Q20.12 [S] (Code)** What is wrong with this CSP?

```html
<meta http-equiv="Content-Security-Policy"
      content="script-src 'self'">
<!-- Remote loaded from cdn.example.com blocked -->
```

- **Q20.12.1:** How would you fix it without allowing arbitrary code?

**Q20.13 [S] (Code)** What is wrong with this manifest?

```json
{
    "remotes": {
        "catalog": "https://cdn.example.com/catalog/latest/remoteEntry.js"
    }
}
```

- **Q20.13.1:** What version management is missing?

**Q20.14 [S] (Code)** What is wrong with this remote URL?

```javascript
// Immutable artifact not used
const remoteUrl = "https://cdn.example.com/catalog/remoteEntry.js";
```

- **Q20.14.1:** What cache problem does this cause?

**Q20.15 [S] (Code)** What is wrong with this lifecycle?

```javascript
export function mount(element) {
    element.innerHTML = template;
    element.addEventListener("click", handleClick);
}
// No unmount function
```

- **Q20.15.1:** What leaks and why?

**Q20.16 [S] (Code)** What is wrong with this dependency config?

```json
{
    "shared": {
        "react": { "singleton": true, "requiredVersion": "18.0.0" }
    }
}
```

- **Q20.16.1:** What version-skew problem does this create?

**Q20.17 [S] (Code)** What is wrong with this shell logic?

```javascript
// Shell contains business rules
if (user.role === "admin" && cart.total > 1000) {
    applyDiscount();
}
```

- **Q20.17.1:** Where should this logic live?

**Q20.18 [S] (Code)** What is wrong with this loading?

```javascript
const Remote = React.lazy(() => import("remote/App"));
// No Suspense fallback
```

- **Q20.18.1:** What user experience results?

**Q20.19 [S] (Code)** What is wrong with this logging?

```javascript
// Remote error logged without correlation
console.error("Remote failed");
```

- **Q20.19.1:** What observability context is missing?

**Q20.20 [S] (Code)** What is wrong with this design-system dependency?

```json
{
    "dependencies": {
        "@company/design-system": "5.0.0"
    }
}
// All teams must upgrade simultaneously
```

- **Q20.20.1:** What versioning strategy should replace this?

---

## 21. Scenario-Based Interviews

Long-form scenarios for a 20–40 minute interview conversation. Each opens with a realistic situation; follow-ups explore diagnosis, trade-offs, and prevention.

**Q21.1 [S] (Scenario)** A remote deployment failure leaves the entire application blank for every user.

*Short alternative (optional):* "Tell me how you've handled a remote deployment that broke the whole page."

- **Q21.1.1:** How would you investigate?
- **Q21.1.2:** What would you fix?
- **Q21.1.3:** How would you prevent recurrence?

**Q21.2 [S] (Scenario)** Three framework runtimes and duplicate utility libraries are downloaded on every page.

- **Q21.2.1:** How would you diagnose the duplication?
- **Q21.2.2:** What would you change?
- **Q21.2.3:** How would you prevent recurrence?

**Q21.3 [S] (Scenario)** A shared store causes coordinated releases and blocks team autonomy.

- **Q21.3.1:** How would you diagnose?
- **Q21.3.2:** What would you change?
- **Q21.3.3:** How would you migrate?

**Q21.4 [S] (Scenario)** One microfrontend's global CSS breaks the styling of every other domain.

- **Q21.4.1:** How would you investigate?
- **Q21.4.2:** What would you fix?
- **Q21.4.3:** How would you prevent recurrence?

**Q21.5 [S] (Scenario)** A remote contract change breaks the shell in production.

- **Q21.5.1:** How would you detect the break?
- **Q21.5.2:** What would you fix?
- **Q21.5.3:** How would you prevent recurrence?

**Q21.6 [S] (Scenario)** Access tokens are stored insecurely across several microfrontends.

- **Q21.6.1:** How would you migrate?
- **Q21.6.2:** What would you change?
- **Q21.6.3:** How would you verify?

**Q21.7 [S] (Scenario)** One remote slows down the entire composed page significantly.

- **Q21.7.1:** How would you diagnose?
- **Q21.7.2:** What would you change?
- **Q21.7.3:** How would you prevent recurrence?

**Q21.8 [S] (Scenario)** A cached shell loads an incompatible remote after the remote has been deployed.

- **Q21.8.1:** How would you detect the problem?
- **Q21.8.2:** What would you fix?
- **Q21.8.3:** How would you prevent recurrence?

**Q21.9 [S] (Scenario)** Browser history is corrupted because the shell and a remote both control navigation.

- **Q21.9.1:** How would you investigate?
- **Q21.9.2:** What would you fix?
- **Q21.9.3:** How would you prevent recurrence?

**Q21.10 [S] (Scenario)** Dozens of undocumented events create hidden coupling between microfrontends.

- **Q21.10.1:** How would you map the events?
- **Q21.10.2:** What would you change?
- **Q21.10.3:** How would you prevent recurrence?

**Q21.11 [S] (Scenario)** Every design-system change requires coordinated releases across all teams.

- **Q21.11.1:** How would you diagnose?
- **Q21.11.2:** What would you change?
- **Q21.11.3:** How would you prevent recurrence?

**Q21.12 [S] (Scenario)** A remote artifact is compromised and can read tokens from every other domain.

- **Q21.12.1:** How would you contain the incident?
- **Q21.12.2:** What would you investigate?
- **Q21.12.3:** How would you prevent recurrence?

**Q21.13 [S] (Scenario)** A monolith SPA must be modernized incrementally while features continue shipping.

- **Q21.13.1:** How would you identify boundaries?
- **Q21.13.2:** What would you migrate first?
- **Q21.13.3:** How would you validate?

**Q21.14 [S] (Scenario)** A central platform team controls every remote registration and release, becoming a bottleneck.

- **Q21.14.1:** How would you diagnose?
- **Q21.14.2:** What would you change?
- **Q21.14.3:** How would you measure progress?

**Q21.15 [S] (Scenario)** The composed page exceeds its performance budget even though every team meets its local budget.

- **Q21.15.1:** How would you identify the cause?
- **Q21.15.2:** What would you optimize?
- **Q21.15.3:** How would you prevent recurrence?

**Q21.16 [S] (Scenario)** Production errors cannot be attributed to a specific microfrontend or version.

- **Q21.16.1:** What telemetry would you add?
- **Q21.16.2:** How would you propagate context?
- **Q21.16.3:** How would you visualize it?

**Q21.17 [S] (Scenario)** Fifty microfrontends create high platform cost but little release autonomy.

- **Q21.17.1:** How would you assess the situation?
- **Q21.17.2:** What would you consolidate?
- **Q21.17.3:** How would you govern simplification?

**Q21.18 [L] (Scenario)** A large SPA must be modernized while features continue shipping, and a legacy Angular application must coexist with a new framework.

- **Q21.18.1:** Which route should be extracted first, and how would Strangler migration work?
- **Q21.18.2:** Would route isolation, Web Components, Module Federation, or iframes fit best?
- **Q21.18.3:** How would you sequence the work?

**Q21.19 [L] (Scenario)** Extracted microfrontends still share one backend database, global state, and release train.

- **Q21.19.1:** Has meaningful independence been achieved?
- **Q21.19.2:** What would you change?
- **Q21.19.3:** How would you measure progress?

**Q21.20 [L] (Scenario)** Leadership wants teams to choose any frontend framework.

- **Q21.20.1:** Which interoperability, hiring, performance, and support costs would you make explicit?
- **Q21.20.2:** What would you recommend?
- **Q21.20.3:** How would you govern exceptions if you allow diversity?

**Q21.21 [L] (Scenario)** A global product requires regional CDN delivery and tenant-specific capabilities.

- **Q21.21.1:** How would manifests, caching, and feature policy work?
- **Q21.21.2:** What would you design?
- **Q21.21.3:** How would you test it?

**Q21.22 [L] (Scenario)** How would you prove that microfrontends improved lead time and failure isolation enough to justify their runtime cost?

- **Q21.22.1:** What metrics would you use?
- **Q21.22.2:** What would you measure before and after?
- **Q21.22.3:** How would you communicate the trade-off to leadership?

**Q21.23 [A] (Scenario)** You are governing microfrontends across an enterprise with many teams, legacy systems, and regulatory obligations.

- **Q21.23.1:** What would you standardize, and what would you leave to teams?
- **Q21.23.2:** How would you handle regulated applications?
- **Q21.23.3:** How would you measure whether the architecture is succeeding?
- **Q21.23.4:** How would you evolve the standards over time without breaking teams?

**Q21.24 [A] (Scenario)** You are deciding whether microfrontends are the right architecture for a new platform.

- **Q21.24.1:** What evidence would you require?
- **Q21.24.2:** What alternatives would you evaluate?
- **Q21.24.3:** How would you sequence adoption if microfrontends are chosen?
- **Q21.24.4:** How would you measure whether the choice was right?

---

*End of question bank.*