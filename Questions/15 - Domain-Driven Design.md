# Domain-Driven Design (DDD) — Interview Question Bank

**Purpose:** A practical interview bank covering strategic design, tactical modeling, implementation boundaries, consistency, modernization, and governance for software engineers, senior engineers, technical leads, and software architects. Questions progress from fundamentals to architect-level judgment and emphasize understanding, trade-offs, and production experience rather than pattern recitation.

**How to use:** Difficulty markers indicate expected depth: [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Scenario and code questions test applied reasoning. Discussion bullets are prompts for meaningful follow-up, not mandatory subquestions. DDD concepts are the focus; language, database, EF Core, and messaging implementation details can be explored in their dedicated interview banks.

---

## Table of Contents

1. [DDD Fundamentals & Scope](#1-ddd-fundamentals--scope)
2. [Ubiquitous Language & Domain Knowledge](#2-ubiquitous-language--domain-knowledge)
3. [Domain Model](#3-domain-model)
4. [Strategic Design & Bounded Contexts](#4-strategic-design--bounded-contexts)
5. [Entities](#5-entities)
6. [Value Objects](#6-value-objects)
7. [Aggregates & Aggregate Roots](#7-aggregates--aggregate-roots)
8. [Domain Services & Business Rules](#8-domain-services--business-rules)
9. [Application, Domain & Infrastructure Layers](#9-application-domain--infrastructure-layers)
10. [Repositories & Persistence Abstraction](#10-repositories--persistence-abstraction)
11. [Domain Events & Integration Events](#11-domain-events--integration-events)
12. [Reliable Event Publication & Cross-Aggregate Consistency](#12-reliable-event-publication--cross-aggregate-consistency)
13. [Long-Running Processes & Sagas](#13-long-running-processes--sagas)
14. [CQRS & Event Sourcing](#14-cqrs--event-sourcing)
15. [Bounded-Context Integration](#15-bounded-context-integration)
16. [Distributed Invariants & Consistency Architecture](#16-distributed-invariants--consistency-architecture)
17. [EF Core Persistence for DDD](#17-ef-core-persistence-for-ddd)
18. [Testing DDD Applications](#18-testing-ddd-applications)
19. [Performance & Persistence Optimization](#19-performance--persistence-optimization)
20. [Security & Tenancy Boundaries](#20-security--tenancy-boundaries)
21. [Collaborative Discovery & Event Storming](#21-collaborative-discovery--event-storming)
22. [Legacy Modernization & Boundary Evolution](#22-legacy-modernization--boundary-evolution)
23. [Core-Domain Strategy & Investment](#23-core-domain-strategy--investment)
24. [Enterprise Architecture, Data Ownership & Deployment Boundaries](#24-enterprise-architecture-data-ownership--deployment-boundaries)
25. [Evolution & Governance](#25-evolution--governance)
26. [Code Reading & Debugging](#26-code-reading--debugging)
27. [Scenario-Based Interviews](#27-scenario-based-interviews)

---

## 1. DDD Fundamentals & Scope

### Q1.1 [J] — Purpose of DDD

**What is Domain-Driven Design, and what problem is it intended to solve?**

- Explain how a model, domain knowledge, and a shared language help manage business complexity.
- Distinguish DDD from a specific architecture, framework, or set of code patterns.

### Q1.2 [M] — When DDD Is Worthwhile

**How would you decide whether a system needs DDD, a simpler CRUD-oriented design, or something in between?**

- Consider volatility and complexity of business rules, cost of change, team/domain access, operational constraints, and expected lifespan.
- What evidence would tell you that introducing aggregates, repositories, or domain events would add ceremony rather than value?

### Q1.3 [M] — Domains and Subdomains

**What is a domain, what is a subdomain, and how do they help frame a software problem?**

- Distinguish the business problem space from the software solution space.
- Explain core, supporting, and generic subdomains and how you would classify a capability without relying only on organizational labels.

### Q1.4 [S] — Strategic and Tactical DDD

**How do strategic DDD and tactical DDD differ, and why is it risky to start with tactical patterns before understanding the domain?**

- Relate subdomains and bounded contexts to entities, value objects, aggregates, and domain services.
- Explain how good tactical modeling can still fail if the model boundary or business understanding is wrong.

### Q1.5 [S] (Scenario) — Avoiding Over-Engineering

**Scenario:** A simple administration feature uses aggregates, repositories, factories, specifications, and domain events, although its rules are mostly field validation and straightforward CRUD.

**Question:** How would you simplify the design without losing any behavior or safeguards that genuinely matter?

- Which abstractions would you remove or retain, and what evidence would guide the decision?
- How would you avoid turning “DDD” into either a pattern checklist or an excuse for a data-only model everywhere?

### Q1.6 [J] — Encapsulation and Composition

**How do encapsulation and composition support domain modeling, and when might composition be a better choice than inheritance?**

- Connect encapsulation to protecting valid state transitions, not merely making setters private.
- Explain how these object-oriented techniques support—but do not by themselves constitute—DDD.

### Q1.7 [M] — Dependency Inversion in Domain Design

**How can dependency inversion keep domain logic independent of persistence and external services?**

- Identify which layer should own an abstraction and which layer should implement it.
- Explain why introducing an interface for every class is not the goal.

### Q1.8 [M] — C# Types and Domain Semantics

**How do value types, reference types, and C# records affect equality and modeling choices for entities and value objects?**

- Distinguish language-level equality behavior from the domain's intended equality semantics.
- Discuss mutability, shallow versus deep immutability, and why a record is not automatically a valid value object.

### Q1.9 [S] — SOLID Without Pattern Worship

**Which SOLID principles are most relevant to domain design, and how would you recognize when applying one mechanically is making the model harder to understand?**

- Use a concrete domain example to explain cohesion, dependency direction, substitutability, and interface design.
- Explain how you would evaluate a trade-off rather than counting abstractions.

### Q1.10 [S] — Consistency and Transactions

**How do atomicity, consistency, and isolation differ, and which consistency guarantees should a domain model rely on versus delegate to persistence or distributed workflows?**

- Distinguish an invariant in the domain from a database constraint or transaction-isolation guarantee.
- Explain why a valid in-memory model alone does not prevent concurrent updates from violating a persisted invariant.

### Q1.11 [L] (Scenario) — Explaining DDD to a Team

**Scenario:** A team equates DDD with object-oriented programming and assumes every service must have a rich domain model.

**Question:** How would you correct those misconceptions and help the team choose an appropriate level of modeling for each part of the system?

- What concepts would you teach first, and what would you deliberately defer?
- How would you tell whether the team is improving domain understanding rather than merely adopting terminology?

---

## 2. Ubiquitous Language & Domain Knowledge

### Q2.1 [J] — Domain Knowledge

**What is domain knowledge, and how does a development team acquire and validate it?**

- Describe the roles of domain experts, users, operational staff, existing behavior, and business documentation.
- Explain why assumptions inferred from database tables or existing code may be incomplete or misleading.

### Q2.2 [J] — Ubiquitous Language

**What is Ubiquitous Language in DDD, who participates in it, and where should it appear?**

- Connect business conversations, model names, command names, tests, and documentation.
- Explain why a shared vocabulary does not require every bounded context to use an identical model or meaning.

### Q2.3 [M] — Language in Code and Tests

**How would you make the domain language visible in code and tests without creating artificial or excessively verbose names?**

- Give an example of a business operation expressed as behavior rather than a generic setter.
- Explain how scenario-based tests can expose misunderstandings in terminology or rules.

### Q2.4 [M] — Rules and Invariants

**What is the difference between a business rule, an invariant, and a validation rule?**

- Identify which rules must always hold, which are specific to a use case, and which are about input shape or format.
- Explain why the location of a rule depends on its meaning and scope, not only on where it is easiest to implement.

### Q2.5 [S] (Scenario) — Ambiguous Language

**Scenario:** The same business term is used differently by Sales, Support, and Finance, and a shared class has accumulated fields required by all three groups.

**Question:** How would you determine whether the term needs clarification within one model or different meanings in separate bounded contexts?

- How would you validate the proposed meanings with domain experts?
- If the contexts need to exchange information, how would you translate between their models?

### Q2.6 [S] — Discovering the Language

**Which techniques would you use to discover and refine Ubiquitous Language, and how would you expose unresolved assumptions?**

- Discuss examples, workshops, event storming, workflow walkthroughs, and examples of exceptional cases.
- What would you record as a decision, an open question, or a term that is explicitly context-dependent?

### Q2.7 [L] (Scenario) — Language Across Teams

**Scenario:** Several teams own related bounded contexts, and terminology gradually drifts across code, API contracts, and documentation.

**Question:** How would you govern the language without forcing every team to use one universal model?

- What belongs in shared glossaries or contract documentation, and what remains context-specific?
- How would you detect drift and resolve disputes when the business meaning changes?

### Q2.8 [A] (Scenario) — Evolving Language

**Scenario:** A business capability changes substantially over several years, leaving old terms in persisted data, integration contracts, and operational dashboards.

**Question:** How would you evolve the model and terminology while keeping historical records and existing consumers understandable?

- Distinguish renaming an implementation detail from changing a persisted or externally published contract.
- How would you plan compatibility, migration, deprecation, and team communication?

---

## 3. Domain Model

### Q3.1 [J] — What a Domain Model Represents

**What is a domain model, and how is it different from a database schema or a collection of DTOs?**

- Explain how it expresses domain concepts, relationships, rules, and permitted behavior.
- Identify cases where a persistence model may intentionally be simpler than the domain model.

### Q3.2 [M] — Behavior and Valid State

**Why should a domain model make important business behavior explicit, and what risks arise when state can be changed arbitrarily?**

- Explain valid states, state transitions, and invariant protection with a concrete example.
- Avoid the assumption that every property needs behavior or that every data object must be a rich entity.

### Q3.3 [S] — Rich and Anemic Models

**What distinguishes a rich domain model from an anemic domain model, and when is a data-only model a reasonable choice?**

- Assess where decisions and state transitions actually live rather than judging a class by the number of methods it has.
- Discuss complexity, volatility of rules, testability, and the cost of forcing behavior into objects when it does not belong there.

### Q3.4 [S] (Scenario) — Logic Concentrated in Services

**Scenario:** Entities expose public getters and setters while a collection of services contains nearly all business decisions.

**Question:** How would you determine whether this is an appropriate transaction-script design or a problematic anemic model, and what would you refactor first?

- Trace one important business operation from input through state change and persistence.
- Identify which decisions belong to an entity, value object, domain service, application service, or external policy.
- How would you preserve behavior while refactoring?

### Q3.5 [S] — Domain Service Versus Entity Behavior

**How do you decide whether a behavior belongs on an entity, a value object, or a domain service?**

- Consider whether the behavior naturally belongs to one object, needs several domain objects, or represents a domain operation without a natural owner.
- Explain why a domain service should be cohesive and domain-focused rather than a general-purpose business-logic container.

### Q3.6 [S] — Policies and Specifications

**How do Policies and Specifications differ, and when would either make a domain rule clearer?**

- Use an example to distinguish a decision or strategy from a predicate that determines whether something satisfies a condition.
- Discuss composition and reuse without inventing a framework for a rule used only once.

### Q3.7 [S] — Reuse Without Over-Generalization

**How would you reuse a business rule across use cases while avoiding duplicated logic and an overly generic rule engine?**

- Distinguish a genuinely shared domain concept from superficially similar rules with different business meanings.
- How would you prevent reuse from coupling otherwise independent bounded contexts?

### Q3.8 [S] — Refactoring for Model Usefulness

**How would you recognize accidental complexity in a domain model, and how would you simplify it safely?**

- Look for duplicated decisions, unexplained indirection, leaking mutable state, and abstractions that obscure business language.
- Explain how characterization tests, focused domain tests, and incremental refactoring support safe change.

### Q3.9 [L] (Scenario) — Improving an Existing Model

**Scenario:** A mature domain model is difficult to change, but it contains critical behavior that is poorly documented and inadequately tested.

**Question:** How would you prioritize and sequence improvements without interrupting delivery or introducing broad regressions?

- What would you inspect first: important workflows, domain boundaries, invariants, dependency direction, or tests—and why?
- How would you identify measurable improvement in change risk and developer understanding?

### Q3.10 [A] (Scenario) — Choosing Different Modeling Depths

**Scenario:** A platform contains complex pricing and entitlement rules alongside simple reference-data maintenance features.

**Question:** How would you decide where to invest in a rich domain model and where a thin CRUD-oriented implementation is sufficient?

- How would you make the decision explicit and explain it to teams and stakeholders?
- What evidence would trigger a reassessment as requirements evolve?

---

## 4. Strategic Design & Bounded Contexts

### Q4.1 [J] — Bounded Context

**What is a Bounded Context, and what does the boundary define?**

- Explain that a context has a coherent model and language, not merely a folder, database, or deployment unit.
- Give an example of a term whose meaning differs across contexts.

### Q4.2 [M] — Problem Space and Solution Space

**How do the problem space and solution space differ, and how do subdomains and bounded contexts relate to them?**

- Explain why one subdomain may be represented by multiple contexts and why a context boundary is a design decision rather than a one-to-one mapping rule.

### Q4.3 [S] — Discovering Context Boundaries

**What evidence would you use to discover or validate bounded-context boundaries?**

- Consider language, business capabilities, rules, rate of change, ownership, workflows, data responsibility, and integration friction.
- Explain how you would test a proposed boundary before committing to a costly service split.

### Q4.4 [S] — Context Maps

**What is a Context Map, and how does it help teams reason about relationships between bounded contexts?**

- Explain upstream/downstream relationships and the consequences of one team depending on another team's model or release cadence.
- How would you keep the map useful as the system and organization change?

### Q4.5 [S] — Strategic Integration Patterns

**When would you use an Anti-Corruption Layer, Shared Kernel, Published Language, or Open Host Service?**

- Compare the coupling, ownership, translation, and coordination costs of these choices.
- Explain why sharing code or a data contract is not the same as sharing a domain model.

### Q4.6 [S] — Model and Data Ownership

**Who should own a bounded-context model and its authoritative data, and how should that ownership be enforced?**

- Discuss write ownership, contract ownership, independent change, and the risks of multiple services mutating the same data.
- Distinguish authoritative records from replicated or read-optimized projections.

### Q4.7 [S] (Scenario) — Aggregates Based on Tables

**Scenario:** A team creates one aggregate per database table and treats foreign-key relationships as evidence that objects belong in the same model boundary.

**Question:** How would you challenge this design and discover the domain's actual consistency boundaries?

- Which business operations and invariants would you trace?
- What evidence would justify combining concepts or keeping them in separate aggregates or contexts?

### Q4.8 [L] (Scenario) — Boundary Design for a New System

**Scenario:** You are designing contexts for a new platform, but stakeholders disagree about ownership and several workflows cross proposed boundaries.

**Question:** How would you resolve the disagreement, validate the boundaries, and choose an incremental implementation plan?

- Consider team ownership, operational capability, business risk, and integration needs—not just code structure.
- What would you prototype or measure before selecting deployment boundaries?

### Q4.9 [A] (Scenario) — Evolving Boundaries

**Scenario:** A bounded context has grown to serve unrelated capabilities, while another context has become a bottleneck for several teams.

**Question:** What signals would justify revisiting the context map, and how would you evolve boundaries without freezing delivery?

- How would you migrate data, language, contracts, ownership, and consumers incrementally?
- How would you distinguish a real domain-boundary problem from a temporary organizational or implementation problem?

---

## 5. Entities

### Q5.1 [J] — Entity Identity

**What makes a domain concept an Entity, and how does identity-based equality differ from value-based equality?**

- Explain why two entities can have the same attribute values but still represent different things.
- Discuss identity before and after persistence where relevant.

### Q5.2 [M] — Lifecycle and State Transitions

**What does an Entity lifecycle represent, and how would you model permitted and forbidden transitions?**

- Explain how lifecycle rules can make invalid operations explicit.
- When would an enum be sufficient, and when might a more explicit state-transition model be justified?

### Q5.3 [S] — Stable Identity

**How would you choose and generate an Entity's identity, and what makes that identity stable across persistence and integration boundaries?**

- Consider generated identifiers, business keys, external identifiers, and identifiers translated between contexts.
- How would you handle merging records or discovering that two systems refer to the same real-world concept?

### Q5.4 [S] — Construction and Encapsulated Change

**How would you design Entity construction and state-changing methods so that important invariants are protected?**

- Discuss factories or named creation methods, validation, legal transitions, and persistence materialization needs.
- Explain why private setters alone do not guarantee that all invariants are preserved.

### Q5.5 [S] (Scenario) — Entity or Service Behavior

**Scenario:** A service repeatedly changes a customer's status, contact details, and eligibility flags through direct property assignment.

**Question:** Which state changes should become Entity behavior, which checks belong elsewhere, and how would you migrate safely?

- Identify the rules that must hold regardless of the calling use case.
- Explain how to avoid turning the Entity into a catch-all for orchestration, I/O, or cross-aggregate decisions.

### Q5.6 [L] (Scenario) — Long-Lived Lifecycle

**Scenario:** A domain concept has a growing lifecycle with cancellation, suspension, reopening, expiry, and manual review.

**Question:** How would you model the lifecycle so that transitions remain explicit and understandable as rules evolve?

- How would you handle historical states, invalid transitions, and authorization to perform transitions?
- What tests or diagrams would help domain experts validate the model?

### Q5.7 [A] (Scenario) — Identity Across Systems

**Scenario:** Two systems are merged, and each has a different identifier for overlapping business entities.

**Question:** How would you decide which identities to preserve, translate, or create, and how would you resolve collisions?

- Consider historical references, external consumers, reconciliation, idempotency, and auditability.
- How would you prevent a technical ID from being mistaken for a universal business identity?

---

## 6. Value Objects

### Q6.1 [J] — Value Objects and Equality

**What is a Value Object, and how does value equality distinguish it from an Entity?**

- Give an example where the values matter but independent identity does not.
- Explain how the domain determines which components participate in equality.

### Q6.2 [M] — Immutability and Creation Validation

**Why are Value Objects commonly immutable, and how should invalid values be prevented from entering the domain model?**

- Distinguish validation of input shape from domain validation at construction or a named creation operation.
- Explain how immutability simplifies reasoning without implying that every field or object graph is automatically deeply immutable.

### Q6.3 [S] — Primitive Obsession

**What is primitive obsession, and when would replacing primitives with Value Objects improve correctness or clarity?**

- Consider `Money`, `EmailAddress`, `DateRange`, or a domain-specific identifier.
- When would introducing a wrapper type add little value?

### Q6.4 [S] — Records, Classes, and Structs

**When would you implement a Value Object as a C# record class, ordinary class, or record struct, and what trade-offs would you evaluate?**

- Consider equality, nullability, copying, mutability, default values, inheritance, and ORM constraints.
- Explain why record equality and `init` accessors do not guarantee deep immutability or domain validity.

### Q6.5 [S] — Defensive Copying

**When is defensive copying needed in a domain model, and how would mutable collections or nested objects undermine an otherwise immutable Value Object?**

- Explain the distinction between exposing a read-only interface and preventing mutation through another reference.
- What would you measure before adding copying to a hot path?

### Q6.6 [S] (Scenario) — Modeling Money

**Scenario:** Amounts are passed as `decimal` values throughout a pricing and invoicing system, and different call sites apply inconsistent rounding.

**Question:** Design a `Money` Value Object and describe how you would migrate existing code safely.

- How would currency, arithmetic, equality, rounding policy, overflow, and validation be represented?
- Which policies are universal to the domain and which depend on a currency, transaction, or business rule?
- How would you test and compare behavior before and after the migration?

### Q6.7 [L] (Scenario) — Shared Value Object Library

**Scenario:** Several teams want a shared Value Object package, but their contexts interpret concepts such as `Address`, `Money`, and `CustomerNumber` differently.

**Question:** What should be standardized, what should remain context-specific, and how would you prevent the library from becoming a shared domain model?

- How would you manage versioning, dependency adoption, and context-specific validation?
- What criteria would justify promoting a type into shared code?

### Q6.8 [A] (Scenario) — Value Object Governance

**Scenario:** The codebase repeatedly introduces primitives for concepts that already have domain-specific types, but a strict rule to wrap every primitive has created boilerplate.

**Question:** How would you establish practical standards that improve correctness without encouraging abstraction for its own sake?

- What indicators or code reviews would reveal valuable versus ceremonial Value Objects?
- How would teams agree on exceptions and revisit them as the domain changes?

---

## 7. Aggregates & Aggregate Roots

### Q7.1 [J] — Aggregate Fundamentals

**What is an Aggregate, what is its Aggregate Root, and what problem does the boundary solve?**

- Explain the root's responsibility for enforcing invariants within the aggregate.
- Clarify that an aggregate is a domain consistency boundary, not automatically a database table, object graph, or microservice.

### Q7.2 [M] — Transactional Invariants

**How do you identify which invariants must be enforced atomically within one Aggregate?**

- Start from business operations and failure cases rather than entity relationships or table structure.
- Explain what changes when a rule spans aggregates and cannot be guaranteed by one local transaction.

### Q7.3 [S] — Choosing Boundaries and Roots

**How would you choose an Aggregate Root and decide which entities and Value Objects belong inside its boundary?**

- Consider invariants, transaction frequency, lifecycle ownership, concurrent updates, loading cost, and the need for independent change.
- Why can making an aggregate larger to enforce every conceivable rule harm performance and concurrency?

### Q7.4 [S] — References Between Aggregates

**Why are Aggregate Roots commonly referenced by identity rather than by direct object navigation, and when might a direct reference still be acceptable?**

- Discuss consistency boundaries, accidental graph loading, persistence behavior, ownership, and the difference between an in-memory reference and shared transactional authority.
- Explain that references by ID are a design technique, not a substitute for defining clear ownership.

### Q7.5 [S] — Aggregate Size and Responsibility

**What are the warning signs of a God Aggregate, and how would you decide whether to split it or optimize its persistence first?**

- Separate a genuine invariant from convenience navigation or read-only reporting needs.
- Consider transaction size, contention, object graph size, change frequency, and the consistency model after a split.

### Q7.6 [S] (Scenario) — Oversized Order Aggregate

**Scenario:** An `Order` aggregate contains order lines, discounts, payment history, shipment state, customer details, and many unrelated operations. Most commands load the entire graph.

**Question:** How would you determine which concepts belong in the aggregate and design a safer boundary?

- Which rules must be enforced atomically, and which can be represented through references, snapshots, or separate aggregates?
- How would you validate the proposed boundary against real use cases and persistence measurements?

### Q7.7 [S] (Scenario) — Cross-Aggregate Rule

**Scenario:** Approving an order requires checking a customer's credit exposure, which is updated by other orders concurrently.

**Question:** How would you determine whether to change the aggregate boundary, use a reservation/credit-allocation model, or accept eventual consistency?

- What guarantee does the business actually require under concurrent requests?
- How would you handle races, retries, rejection, and recovery without relying on a stale read?

### Q7.8 [S] (Scenario) — Contended Inventory

**Scenario:** During a flash sale, many requests reserve the same inventory and the system experiences concurrency conflicts or overselling.

**Question:** How would you preserve the stock invariant while improving throughput?

- Compare optimistic concurrency, atomic conditional updates, partitioning, reservation/expiry, queues, and capacity allocation where appropriate.
- What evidence would distinguish a bad aggregate boundary from an inadequate persistence strategy?

### Q7.9 [S] — Aggregate Boundary Trade-Offs

**How do consistency, availability, transaction size, and contention influence Aggregate design?**

- Explain why aggregates should usually be as small as possible while still protecting the invariants they own.
- How would you verify a design under realistic concurrency rather than relying only on class diagrams?

### Q7.10 [L] (Scenario) — Governing Aggregate Design

**Scenario:** Multiple teams use inconsistent aggregate sizes and disagree about when eventual consistency is acceptable.

**Question:** What design principles and review practices would you establish while leaving room for domain-specific decisions?

- How would you make accepted consistency gaps visible to product and operations teams?
- Which production measures—conflicts, latency, correction rate, contention, or invariant violations—would trigger reassessment?

### Q7.11 [A] (Scenario) — Enterprise Consistency Decisions

**Scenario:** An enterprise platform contains high-value financial invariants, low-risk projections, and highly contended shared resources.

**Question:** How would you define a decision framework for choosing local consistency, reservations, asynchronous coordination, or compensation across contexts?

- How would you keep policy consistent without imposing one transaction strategy on every domain?
- How would you document and periodically review business acceptance of stale or intermediate states?

---

## 8. Domain Services & Business Rules

### Q8.1 [J] — Domain Service

**What is a Domain Service, and when is it a better fit than behavior on an Entity or Value Object?**

- Use an example involving a domain operation that does not naturally belong to one object.
- Explain why a Domain Service should express domain meaning rather than persistence or transport mechanics.

### Q8.2 [M] — Domain Service Versus Application Service

**How do a Domain Service and an Application Service differ, and where should business decisions and use-case orchestration live?**

- Distinguish a domain decision from loading objects, managing a transaction, calling infrastructure, and returning a response.
- Explain that class names alone do not determine a class's layer or responsibility.

### Q8.3 [S] (Scenario) — External Data Required for a Decision

**Scenario:** An order can be approved only after an external credit service returns an exposure assessment.

**Question:** How would you separate the domain decision from the external call and its failure modes?

- Where would the interface and adapter live, and what information should the domain model receive?
- How would timeout, unavailable data, stale responses, retries, and audit requirements affect the use case?

### Q8.4 [S] — Policies and Specifications

**How would you distinguish a Policy from a Specification and decide whether either is useful for a particular business rule?**

- Explain predicate composition, policy selection, and the danger of a generic rule engine with unclear ownership.
- How would you make a rule's business meaning discoverable to other developers?

### Q8.5 [S] — Rule Reuse and Cross-Aggregate Decisions

**How would you reuse domain rules when a decision spans multiple aggregates without violating their ownership or consistency boundaries?**

- Identify whether the rule is a pure calculation, an application-level coordination decision, or an invariant requiring atomic enforcement.
- When would you redesign the model instead of adding a service that reaches into multiple aggregates?

### Q8.6 [L] (Scenario) — Preventing Domain Service Sprawl

**Scenario:** A codebase has many domain services, several of which load repositories, call external systems, mutate unrelated aggregates, and send notifications.

**Question:** How would you classify these responsibilities and refactor the design without simply moving code between folders?

- What belongs in the domain, application, and infrastructure layers?
- How would you test the extracted business decisions and keep orchestration explicit?

### Q8.7 [A] (Scenario) — Service Design Standards

**Scenario:** Teams use Domain Services inconsistently: some rules are duplicated in entities and handlers, while other services have become large procedural coordinators.

**Question:** What principles would you establish for service responsibilities, dependencies, and review, and what would remain context-specific?

- How would you detect anemic-model workarounds without mandating that every rule be an object?
- What examples or architecture tests would make the guidance practical?

---

## 9. Application, Domain & Infrastructure Layers

### Q9.1 [J] — Layer Responsibilities

**What are the responsibilities of the Application, Domain, and Infrastructure layers in a DDD-oriented design?**

- Explain the expected dependency direction and why domain logic should not depend directly on transport or persistence frameworks.
- Acknowledge that the exact project and assembly layout varies by application and framework.

### Q9.2 [M] — Use-Case Orchestration

**What does an Application Service or command handler coordinate, and what should it delegate to the domain model?**

- Discuss authorization, loading required state, invoking domain behavior, transaction coordination, persistence, and response mapping.
- Explain why “thin application layer” means clear responsibilities, not necessarily a small line count.

### Q9.3 [S] — Transaction Boundaries

**Where should a use case's transaction boundary be, and what determines whether it can include one or several aggregate updates?**

- Distinguish a local database transaction from a workflow across remote services.
- Explain how domain-event handling strategy, concurrency control, and external side effects affect the boundary.

### Q9.4 [S] — External Dependencies

**How should an application interact with external systems while keeping domain decisions testable and independent of infrastructure?**

- Identify which abstraction belongs at a port and which implementation belongs in an adapter.
- Discuss when introducing an interface is useful and when it creates indirection without a real boundary.

### Q9.5 [S] (Scenario) — Business Rules in Controllers

**Scenario:** HTTP controllers perform pricing calculations, check order eligibility, mutate domain state, and save data directly.

**Question:** How would you move responsibilities to appropriate layers while preserving API behavior and avoiding a risky rewrite?

- Which checks are transport validation, application authorization, or domain invariants?
- How would you characterize existing behavior and migrate one use case at a time?

### Q9.6 [S] (Scenario) — Synchronous Cross-Context Chain

**Scenario:** One HTTP request synchronously calls six bounded contexts; latency and failure rates rise whenever any dependency is degraded.

**Question:** How would you decide which interactions should remain synchronous and which should become asynchronous or be served by a local read model?

- Consider user-visible latency, freshness requirements, workflow semantics, retries, deadlines, and partial failure.
- How would you avoid replacing a call chain with an asynchronous design that hides business failure or makes completion ambiguous?

### Q9.7 [L] (Scenario) — Application-Layer Design

**Scenario:** A new DDD application has inconsistent command handlers, transaction handling, authorization placement, and dependency direction.

**Question:** Which responsibilities and dependency rules would you standardize, and how would you keep the application layer understandable rather than ceremonial?

- What can be enforced through code structure or automated tests, and what requires judgment?
- How would you handle legacy use cases that cannot meet the target immediately?

### Q9.8 [A] (Scenario) — Enforcing Layer Boundaries

**Scenario:** A large codebase has direct infrastructure dependencies in domain projects and business rules spread across controllers, handlers, and persistence callbacks.

**Question:** How would you define and roll out architecture boundaries without freezing feature delivery?

- How would you prioritize migrations by business risk and change frequency?
- Which architecture tests, dependency checks, and exception processes would support sustainable governance?

---

## 10. Repositories & Persistence Abstraction

### Q10.1 [J] — Repository

**What is a Repository in DDD, and what responsibility should it provide to the domain or application layer?**

- Explain collection-like access to Aggregate Roots while separating domain behavior from persistence mechanics.
- Distinguish a Repository from a DTO mapper, query service, or generic CRUD wrapper.

### Q10.2 [M] — Repository per Aggregate Root

**When does a Repository per Aggregate Root make sense, and when might a dedicated repository abstraction be unnecessary?**

- Consider whether the repository protects a meaningful persistence boundary or only duplicates the ORM API.
- Explain why child entities within an aggregate are not normally given independent repositories unless they are actually modeled as aggregate roots.

### Q10.3 [S] — Generic Versus Specific Repositories

**What are the trade-offs between a generic repository and a domain-specific repository?**

- How can a generic CRUD contract expose operations that bypass aggregate behavior or fail to express domain-oriented retrieval?
- What limitations arise when a generic repository exposes `IQueryable<T>` and leaks persistence concerns to callers?

### Q10.4 [S] — EF Core and Unit of Work

**How do EF Core's `DbContext` and change tracker relate to the Repository and Unit of Work patterns, and what abstraction would you add—if any?**

- Explain that `DbContext` already provides identity tracking and a unit-of-work-like `SaveChanges` boundary.
- Discuss transaction semantics, testability, application coupling, and whether an additional abstraction improves the design.

### Q10.5 [S] — Queries Outside Aggregate Repositories

**How would you support reporting, search, and read screens that need joins or projections across aggregates without forcing those queries through write-side repositories?**

- Compare query services, direct projections, read models, and CQRS without assuming separate databases are required.
- Explain why read paths can have different shape and performance needs from invariant-preserving command paths.

### Q10.6 [S] (Scenario) — Partially Loaded Aggregate

**Scenario:** A repository returns an Aggregate Root with some child collections omitted for performance, but domain methods assume those collections are complete.

**Question:** How would you address the correctness risk without forcing every operation to load the full object graph?

- How would you distinguish a valid aggregate load from a projection intended only for reading?
- Would you change the aggregate boundary, add a purpose-specific query, or make the operation's required state explicit?

### Q10.7 [L] (Scenario) — Persistence Abstraction Strategy

**Scenario:** One team wraps every EF Core call in generic repositories, another uses `DbContext` directly in handlers, and a third implements highly specific repository interfaces.

**Question:** How would you establish a practical persistence strategy that preserves domain boundaries without requiring one pattern everywhere?

- Which persistence concerns need abstraction, and which are ordinary infrastructure details?
- How would you keep tests meaningful without mocking every ORM operation?

### Q10.8 [A] (Scenario) — Persistence Governance

**Scenario:** A platform has relational, document, and event-store persistence requirements across different bounded contexts.

**Question:** What persistence conventions would you standardize, what would you leave context-specific, and how would you review the trade-offs?

- Consider transaction boundaries, consistency, schema evolution, operational capability, and migration risk.
- How would you prevent a platform-wide generic abstraction from erasing meaningful storage differences?

---

## 11. Domain Events & Integration Events

### Q11.1 [J] — Domain Events

**What is a Domain Event, and what makes an event a meaningful fact in the domain?**

- Explain why event names usually describe something that has already happened.
- Distinguish a domain fact from a command asking another component to do something.

### Q11.2 [M] — Domain and Integration Events

**How do Domain Events and Integration Events differ in purpose, scope, and delivery expectations?**

- Domain events represent facts within a domain model or bounded context; integration events communicate facts across boundaries.
- Discuss data minimization, contract stability, ownership, and the fact that an integration event does not guarantee that every consumer has completed its work.

### Q11.3 [S] — Side Effects and Event Handlers

**How can Domain Events make side effects explicit, and what risks arise when event handlers become hidden control flow?**

- Explain where handlers generally belong and how they coordinate additional domain or application behavior.
- Discuss discoverability, ordering assumptions, re-entrancy, circular reactions, and the difference between synchronous and asynchronous handling.

### Q11.4 [S] (Scenario) — Publication Failure Window

**Scenario:** A database transaction commits an order, but the process fails before publishing the corresponding integration event.

**Question:** How would you design reliable publication so the persisted business change and the event cannot silently diverge?

- Explain the role and limits of a Transactional Outbox.
- How would you handle duplicate publication, retries, poison messages, ordering requirements, and operational monitoring?

### Q11.5 [S] (Scenario) — Cross-Aggregate Handler and Deadlocks

**Scenario:** A domain-event handler updates another aggregate inside the original transaction. Under load, this increases transaction duration and creates deadlocks.

**Question:** How would you decide whether the side effect should remain inside the local transaction or move to asynchronous coordination?

- Identify the invariant and whether it truly needs immediate consistency.
- Consider transaction ordering, retry safety, eventual consistency, and what happens if the second update cannot complete.

### Q11.6 [S] (Scenario) — Partial Side-Effect Failure

**Scenario:** An event handler updates local state and sends a notification, then fails before completing another side effect. A retry may repeat work that already succeeded.

**Question:** How would you make the workflow recoverable and safe under partial failure?

- Which operations need idempotency keys or durable state, and which may need compensation?
- How would you make progress observable without storing sensitive data in logs or events?

### Q11.7 [L] (Scenario) — Event Architecture Standards

**Scenario:** Teams publish events with inconsistent schemas, ordering assumptions, retry handling, and ownership of event contracts.

**Question:** What event-design conventions would you establish, and what should remain specific to each bounded context?

- How would you govern event naming, identifiers, timestamps, schema evolution, correlation, and sensitive data?
- What operational indicators would reveal an unhealthy event flow?

### Q11.8 [A] (Scenario) — Evolving Event Contracts

**Scenario:** An integration event has multiple deployed consumers, including a consumer that cannot be upgraded at the same time as the producer.

**Question:** How would you evolve the event contract safely and manage deprecation over time?

- Distinguish additive changes from semantic changes that appear structurally compatible but alter meaning.
- How would you use compatibility tests, consumer inventory, versioning policy, and retirement criteria?

---

## 12. Reliable Event Publication & Cross-Aggregate Consistency

### Q12.1 [S] — Transactional Outbox

**What failure does the Transactional Outbox pattern address, and what does it guarantee—and not guarantee?**

- Explain the atomic persistence of business state and an outbox record, followed by asynchronous publication.
- Discuss duplicate delivery, relay retries, ordering scope, cleanup, and the difference between durable intent to publish and successful consumer processing.

### Q12.2 [S] — Inbox and Idempotent Consumers

**How do an Inbox, deduplication, and idempotent consumer logic work together when message delivery may be repeated?**

- Explain how a consumer records message identity and coordinates that record with its own state change.
- What happens if deduplication state is retained too briefly, or if the side effect occurs outside the transaction protecting the deduplication record?

### Q12.3 [S] (Scenario) — Outbox Backlog

**Scenario:** An outbox table grows rapidly, publication lag is increasing, and retries are consuming broker capacity.

**Question:** How would you diagnose the backlog and improve throughput without losing durable events or breaking required ordering?

- Inspect producer volume, relay concurrency, index and query plans, lock contention, broker quotas, retry patterns, and poison records.
- How would you safely implement batching, partitioning, retention, alerting, and replay?

### Q12.4 [S] (Scenario) — Duplicate Payment Processing

**Scenario:** A broker redelivers a payment-related message, and a customer is charged twice even though the consumer believes it is idempotent.

**Question:** How would you trace the duplicate and design effective protection across the application and payment-provider boundary?

- Distinguish duplicate message delivery from duplicate business commands or provider requests.
- Consider provider idempotency keys, durable operation identifiers, local transaction boundaries, reconciliation, and auditing past duplicates.

### Q12.5 [S] — Eventual Consistency

**What is eventual consistency, and how would you decide whether its temporary inconsistencies are acceptable for a business workflow?**

- Define what may be stale, for how long, and what users or downstream processes may observe.
- Discuss explicit pending states, retries, reconciliation, and business actions available when convergence fails.

### Q12.6 [S] — Optimistic Concurrency

**How does optimistic concurrency protect an Aggregate from lost updates, and how should a conflict be handled?**

- Explain version tokens or equivalent conditional writes and distinguish detection from conflict resolution.
- When should the application retry, reload and re-evaluate, merge, reject, or ask the user to decide?

### Q12.7 [S] — Compensation

**What is a compensating business action, and how does it differ from rolling back a database transaction?**

- Explain why a compensation may be a new business fact rather than an exact reversal.
- Discuss idempotency, audit history, compensation failure, and manual recovery.

### Q12.8 [S] (Scenario) — Silent Lost Update

**Scenario:** Two users update the same Aggregate, and the later save silently overwrites the earlier change.

**Question:** How would you reproduce, detect, and prevent the lost update while keeping the user's intent clear?

- What role would concurrency tokens, database constraints, retries, and user-visible conflict handling play?
- How would you test this under concurrent requests rather than sequential unit tests only?

### Q12.9 [S] (Scenario) — Global Immediate Consistency

**Scenario:** A business workflow spans geographically distributed services and requires an immediate, atomic update everywhere.

**Question:** How would you examine the requirement and propose a defensible consistency design?

- Which invariants truly need a single atomic decision, and can ownership or reservation reduce the distributed transaction scope?
- Explain the latency, availability, coordination, and failure-recovery costs of the available alternatives.

### Q12.10 [L] (Scenario) — Consistency Policy

**Scenario:** Teams make inconsistent decisions about eventual consistency and lack a common way to communicate intermediate states to product owners.

**Question:** How would you establish a consistency-decision process that remains grounded in business consequences?

- How would you document tolerated staleness, failure recovery, user experience, and reconciliation ownership?
- Which production signals would indicate that an accepted consistency gap has become unacceptable?

### Q12.11 [A] (Scenario) — Enterprise Consistency Governance

**Scenario:** An enterprise has financial, inventory, reporting, and notification workflows with materially different correctness and latency requirements.

**Question:** How would you govern consistency decisions without imposing a single delivery or transaction pattern across all contexts?

- What would require explicit business approval, risk review, or stronger controls?
- How would you audit whether the implemented guarantees match the documented ones?

---

## 13. Long-Running Processes & Sagas

### Q13.1 [S] — Saga and Process Manager

**What problem does a Saga or Process Manager solve in a long-running workflow, and how do common definitions of these terms differ?**

- Explain how workflow state coordinates local transactions across boundaries without one global ACID transaction.
- Distinguish choreography through events from orchestration through an explicit coordinator, noting that terminology varies across platforms and literature.

### Q13.2 [S] — Durable Workflow State

**What state must a long-running process persist so it can resume safely after a crash or deployment?**

- Consider current step, completed actions, correlation and idempotency identifiers, deadlines, retry counts, and outcome history.
- How would you model valid transitions and ensure two workers do not advance the same process incorrectly?

### Q13.3 [S] — Timeouts and Failure Categories

**How would you distinguish a business failure from a technical failure in a distributed workflow, and how should each affect retries or compensation?**

- Explain why retrying a declined payment indefinitely is different from retrying a transient network failure.
- Discuss bounded retries, backoff, deadlines, escalation, and idempotent actions.

### Q13.4 [S] — Compensation Design

**How would you design a compensation for a workflow step that succeeded but must later be undone or counteracted?**

- Explain why compensation is domain-specific and may not restore the exact previous world state.
- What should happen when compensation itself fails or is no longer possible?

### Q13.5 [S] (Scenario) — Stuck Saga

**Scenario:** An order-fulfillment workflow has remained `InProgress` for hours after one service became unavailable.

**Question:** How would you diagnose the process, determine the correct recovery action, and prevent similar workflows from becoming stuck silently?

- What state history, timeout records, traces, and retry information should exist?
- How would you distinguish a genuinely pending external action from a lost callback or an action that succeeded but whose response was lost?

### Q13.6 [L] (Scenario) — Workflow Design Across Services

**Scenario:** A business process spans order acceptance, credit reservation, payment, inventory allocation, and shipment, each with its own local transaction.

**Question:** How would you model the workflow's success path, failure paths, compensation, and operational recovery?

- How would you choose between choreography and orchestration based on visibility, coupling, and workflow complexity?
- How would you test retries, duplicate messages, delayed responses, and partial completion?

### Q13.7 [A] (Scenario) — Saga Governance and Operations

**Scenario:** Different teams implement long-running processes with inconsistent timeout policies, support procedures, and metrics.

**Question:** What conventions would you establish, and how would you measure workflow health without hiding domain-specific behavior?

- Consider age of in-progress workflows, retry exhaustion, compensation failure, manual intervention, and time to recovery.
- What operational tools and ownership are needed to inspect and safely repair a process?

---

## 14. CQRS & Event Sourcing

### Q14.1 [S] — CQRS

**What is Command Query Responsibility Segregation (CQRS), what problem can it solve, and when is it unnecessary?**

- Distinguish logical separation of command and query responsibilities from deploying separate services or databases.
- Explain that DDD does not require CQRS and that separate models introduce synchronization and operational costs.

### Q14.2 [S] — Read Models and Projections

**How would you build a query model for a screen or report that does not align with the Aggregate structure?**

- Compare direct projections, materialized read models, and synchronous composition based on scale, freshness, and complexity.
- How would you rebuild or reconcile a projection after bugs, missed events, or schema changes?

### Q14.3 [S] (Scenario) — Cross-Context Reporting

**Scenario:** A report combines information from five bounded contexts and is too slow and fragile when it calls each service synchronously.

**Question:** How would you select between synchronous composition, a reporting store, a replicated read model, or another approach?

- Consider source ownership, data freshness, access controls, deletion requirements, reconciliation, and report criticality.
- How would you communicate and test stale or incomplete results?

### Q14.4 [S] — CQRS Costs and Consistency

**What operational and consistency costs does CQRS introduce, and how would you tell whether the added separation is paying for itself?**

- Discuss projection lag, duplicate handling, rebuildability, extra storage, monitoring, and deployment complexity.
- Identify measurable reasons to remove CQRS if the use case no longer justifies it.

### Q14.5 [S] — Event Sourcing

**What is Event Sourcing, how does it differ from storing current state plus audit records, and which requirements might justify it?**

- Explain reconstruction of state from an ordered history of events and the operational implications of replay.
- Discuss audit needs, historical queries, debugging, temporal reasoning, and the cost of designing durable event semantics.

### Q14.6 [S] — Rehydration, Snapshots, and Replay

**How is an event-sourced Aggregate rehydrated, what is a snapshot, and what correctness risks arise when replaying history?**

- Explain that a snapshot is typically an optimization, not the authoritative replacement for the event history.
- Consider deterministic decisions, event upcasting, replay duration, and compatibility with old events.

### Q14.7 [S] — Event Schema Evolution

**How would you evolve event-sourced data when historical events must remain interpretable after business rules and code change?**

- Compare immutable historical facts, upcasters, versioned event types, and controlled migrations.
- How would you test replay from old histories and avoid silently reinterpreting a past fact using today's rules?

### Q14.8 [S] — Domain Events Versus Event Sourcing

**How are Domain Events related to Event Sourcing, and why does using Domain Events not mean a system is event-sourced?**

- Distinguish events used to describe or trigger reactions from an event log used as the system of record.
- Explain why an integration event stream may not be complete or suitable for reconstructing authoritative domain state.

### Q14.9 [S] (Scenario) — Audit History Requirement

**Scenario:** A regulated workflow requires a complete history of who changed what, when, and why, but the current-state data model performs well and is understood by the team.

**Question:** How would you compare audit records, Domain Events, temporal history, and Event Sourcing before making an architectural choice?

- Clarify evidentiary, tamper-resistance, retention, query, and reconstruction requirements.
- What is the least complex design that meets the actual obligation, and how would you verify it?

### Q14.10 [L] (Scenario) — CQRS Architecture

**Scenario:** A complex domain has write invariants that need a coherent model and read workloads that require flexible, high-volume projections.

**Question:** How would you design command and query paths, define their consistency expectations, and keep operational complexity manageable?

- How would you handle projection lag, replay, schema changes, and an unavailable projection pipeline?
- Which business operations must read authoritative state instead of a potentially stale read model?

### Q14.11 [L] (Scenario) — Event-Sourcing Operations

**Scenario:** Event replay has become slow, projections disagree, and a new event schema must coexist with old stored events.

**Question:** How would you restore confidence in the event store and keep the system operable over the long term?

- Discuss snapshots, projection rebuilds, reconciliation, event compatibility, backups, and replay testing.
- How would you establish clear ownership for repairs and schema evolution?

### Q14.12 [A] (Scenario) — CQRS and Event Sourcing Governance

**Scenario:** Teams want to adopt CQRS and Event Sourcing as platform defaults, including for low-complexity CRUD features.

**Question:** What adoption criteria, exceptions, and measurable outcomes would you establish?

- How would you compare the added operational burden with benefits such as independent read scaling, history, or replay?
- What evidence would cause you to reject or retire a pattern?

---

## 15. Bounded-Context Integration

### Q15.1 [S] — Synchronous and Asynchronous Integration

**How do synchronous API calls and asynchronous event integration differ, and how would you choose between them for a context boundary?**

- Consider response-time needs, freshness, coupling, failure isolation, user experience, and workflow completion semantics.
- Explain why asynchronous communication is not automatically more resilient if retries, idempotency, and operations are poorly designed.

### Q15.2 [S] — Translation at Boundaries

**What should happen when a bounded context consumes another context's API, event, or vendor model?**

- Explain translation, context-specific naming, and the Anti-Corruption Layer pattern.
- How would you prevent an external schema from dictating the internal domain model while avoiding needless duplicate mapping layers?

### Q15.3 [S] — Contract Ownership and Versioning

**Who owns an integration contract, and how should breaking and non-breaking changes be managed?**

- Consider producer and consumer responsibilities, schema compatibility, semantic changes, deprecation, and consumer discovery.
- Why can a structurally additive field still be a breaking change for a consumer's business logic?

### Q15.4 [S] — Shared Domain Assemblies

**Why can sharing a domain assembly across bounded contexts create coupling, and when is shared code still reasonable?**

- Distinguish a stable technical library or Published Language from a shared mutable domain model.
- Consider release coordination, version conflicts, accidental common semantics, and the ability to evolve contexts independently.

### Q15.5 [S] (Scenario) — Frequently Changing Vendor Model

**Scenario:** A vendor API changes frequently, and vendor-specific terminology and types have spread throughout the core domain.

**Question:** How would you isolate the integration, translate vendor responses, and test resilience to future changes?

- Where would adapter, mapping, validation, and compatibility logic belong?
- How would you handle vendor outages, malformed responses, rate limits, and changed semantics?

### Q15.6 [S] (Scenario) — Contract Change with Deployed Consumers

**Scenario:** A producer must change an integration-event schema while several consumers are running older versions.

**Question:** How would you roll out the change safely and verify compatibility throughout deployment?

- Consider expand-and-contract migration, dual publication only when justified, consumer-driven contract tests, and deprecation dates.
- How would you handle an incompatible semantic change that cannot be represented as an additive field?

### Q15.7 [L] (Scenario) — Integration Strategy

**Scenario:** A platform contains synchronous APIs, broker-based events, shared libraries, and direct database reads between contexts, with no consistent rationale for the choices.

**Question:** How would you rationalize the integration strategy while avoiding a platform-wide migration for its own sake?

- Which boundaries need stronger isolation or ownership first?
- How would you document allowed interaction patterns, exceptions, and service-level expectations?

### Q15.8 [A] (Scenario) — Contract Governance at Scale

**Scenario:** Hundreds of producers and consumers make it difficult to identify contract owners, breaking-change impact, or stale integrations.

**Question:** How would you establish lightweight governance and discoverability for context contracts?

- Consider cataloguing, ownership metadata, compatibility checks, consumer inventory, deprecation workflows, and incident feedback.
- How would you prevent governance from becoming a centralized approval bottleneck?

---

## 16. Distributed Invariants & Consistency Architecture

### Q16.1 [S] — Local and Distributed Invariants

**How would you distinguish an invariant that must be enforced in one local transaction from a business rule that can be coordinated across services?**

- Start from the business consequence of temporary inconsistency and concurrent requests.
- Explain the limits of a local ACID transaction and why a distributed workflow is not equivalent to one global atomic commit.

### Q16.2 [S] — Reservations and Confirmations

**How can reservation, confirmation, expiry, and compensation patterns help enforce business constraints across service boundaries?**

- Use an example such as inventory or credit capacity and describe the lifecycle of a reservation.
- Consider timeout races, duplicate messages, capacity leakage, reconciliation, and the user experience of pending outcomes.

### Q16.3 [S] — Distributed Guarantees

**A stakeholder asks for zero duplicate processing, zero lost events, and immediate global consistency. How would you clarify the guarantees and design for the actual requirements?**

- Distinguish durable publication, at-least-once delivery, deduplication, idempotent effects, and end-to-end business correctness.
- Explain which guarantees are achievable within a defined boundary and which require coordination, reconciliation, or explicit residual risk.

### Q16.4 [S] — Business Acceptance of Eventual Consistency

**How would you explain eventual consistency to a business stakeholder in terms of user-visible behavior, risk, and recovery rather than infrastructure terminology?**

- Define tolerated delay, intermediate states, consequences of delayed convergence, and escalation paths.
- What options exist if the business cannot accept the residual inconsistency risk?

### Q16.5 [L] (Scenario) — Distributed Consistency Design

**Scenario:** A workflow spans order, payment, inventory, and fulfillment contexts, with some steps requiring immediate rejection and others able to complete asynchronously.

**Question:** How would you allocate invariants to local boundaries and design coordination for the remaining workflow?

- Compare redesigning ownership, reservations, synchronous checks, asynchronous events, and compensation.
- How would you validate failure paths and communicate the guarantees to product, support, and operations?

### Q16.6 [A] (Scenario) — Enterprise Consistency Policy

**Scenario:** Teams choose consistency mechanisms independently, leading to unclear business guarantees and inconsistent recovery procedures.

**Question:** What decision framework and governance would you introduce, and how would you measure whether it reduces risk rather than merely standardizing technology?

- Which invariants require explicit risk ownership and business sign-off?
- How would you measure duplicate effects, reconciliation backlog, invariant breaches, recovery time, and user-visible inconsistency?

---

## 17. EF Core Persistence for DDD

### Q17.1 [S] — Persistence Ignorance

**What does persistence ignorance mean in a DDD model, and what compromises are reasonable when using EF Core?**

- Explain the difference between avoiding direct infrastructure dependencies and pretending persistence constraints do not exist.
- Which compromises would you accept to preserve domain clarity, and which could undermine important invariants?

### Q17.2 [S] — Private State and Construction

**How would you map entities with private setters, backing fields, and non-public constructors in EF Core while preserving domain-controlled construction?**

- Consider materialization, field access, relationship fix-up, and configuration in `OnModelCreating`.
- How would you ensure that persistence rehydration does not expose ordinary application code to invalid state transitions?

### Q17.3 [S] — Value Object Mapping

**How would you choose between EF Core owned entity types and complex types for a Value Object, and what version-specific capabilities would you verify?**

- Compare identity and ownership semantics, sharing/reuse, relationships, table mapping, nullability, and tracking behavior.
- Explain why the choice should be checked against the EF Core version and database provider in use rather than treated as a universal rule.

### Q17.4 [S] — Aggregate Mapping and Loading

**How would you map an Aggregate's relationships and control which parts of the graph are loaded for a command?**

- Discuss backing fields, child collection encapsulation, foreign keys to other aggregates, eager/explicit loading, and query shape.
- How would you avoid allowing ORM navigation properties to become an accidental substitute for aggregate design?

### Q17.5 [S] — DbContext and Unit of Work

**What does `DbContext` provide through tracking and `SaveChanges`, and what transaction guarantees should a developer verify rather than assume?**

- Explain the role of the context's lifetime, concurrency tokens, explicit transactions, and provider behavior.
- Why should one `DbContext` instance not be used concurrently by multiple operations?

### Q17.6 [S] — Repository Abstraction with EF Core

**When does a Repository abstraction improve an EF Core application, and when does it merely duplicate or obstruct the ORM?**

- Discuss aggregate-oriented command access versus projection-heavy queries.
- How would you keep persistence mapping testable while avoiding a mock-based test suite that cannot detect SQL or mapping defects?

### Q17.7 [S] (Scenario) — Invalid State During Materialization

**Scenario:** EF Core materializes an object whose persisted values violate assumptions made by its public domain API.

**Question:** How would you protect invariants and repair the data without making persistence materialization impossible?

- Distinguish newly supplied input, legacy corrupt data, and states that were valid under an earlier rule set.
- How would you detect affected records, plan remediation, and test the mapping and recovery path?

### Q17.8 [L] (Scenario) — Persistence for a Rich Model

**Scenario:** A rich domain model needs efficient loading, controlled child-entity access, and stable domain tests, but the ORM's conventions encourage public setters and broad navigation graphs.

**Question:** How would you design mapping, tracking, and query boundaries to balance domain integrity with practical persistence?

- Which decisions belong in explicit EF configuration, and which should change the model itself?
- How would you verify behavior against the real relational provider?

### Q17.9 [A] (Scenario) — Platform Mapping Standards

**Scenario:** Multiple teams use different EF Core versions and providers, and their approaches to Value Objects, private state, transactions, and migrations vary.

**Question:** Which mapping standards would you establish, what exceptions would you allow, and how would you keep guidance current as EF Core evolves?

- How would you handle provider-specific limitations and version upgrades?
- What architecture tests or integration tests would catch dangerous differences without forcing every context into the same mapping style?

---

## 18. Testing DDD Applications

### Q18.1 [S] — Testing Aggregate Invariants

**How would you test Aggregate behavior and invariants without involving the database or web framework?**

- Cover valid transitions, rejected operations, boundary values, and the state after a failed operation.
- Explain why tests should assert observable domain behavior rather than private implementation details.

### Q18.2 [S] — Testing Value Objects

**How would you test a Value Object's equality, immutability, validation, and arithmetic or comparison semantics?**

- Include equal values created independently, unequal values, invalid construction, and mutation through nested references where relevant.
- How would property-based or data-driven tests add value for concepts such as `Money` or `DateRange`?

### Q18.3 [S] — Domain Tests Versus Integration Tests

**What do domain behavior tests, application tests, persistence integration tests, and end-to-end tests each prove—and what can each miss?**

- Explain when to use real infrastructure and when a test double is appropriate.
- Why can mocks make tests pass while ORM mappings, database constraints, transaction behavior, or message delivery are still broken?

### Q18.4 [S] — Testing Application Workflows

**How would you test an application use case that loads an Aggregate, invokes domain behavior, saves state, and records events?**

- Verify orchestration and error handling without duplicating every domain assertion already covered by unit tests.
- Which behaviors require a real database or provider to validate transaction and concurrency semantics?

### Q18.5 [S] — Testing Domain Events

**How would you test that a domain operation raises the correct event and that its handlers produce the intended outcomes?**

- Distinguish testing the fact raised by the domain from testing the handler's application-side effects.
- How would you test retries, duplicate delivery, handler ordering assumptions, and failure after partial completion?

### Q18.6 [L] (Scenario) — Testing Strategy for a DDD System

**Scenario:** The application has fast unit tests but recurring production defects involving persistence mapping, outbox processing, concurrent updates, and contract compatibility.

**Question:** How would you redesign the test portfolio to catch those defects while keeping feedback time reasonable?

- Which risks need unit, integration, contract, architecture, concurrency, or end-to-end tests?
- How would you avoid a slow, brittle test suite and ensure failures are diagnosable?

### Q18.7 [A] (Scenario) — Testing Governance

**Scenario:** An enterprise requires consistent quality evidence across multiple DDD teams, but domain risks and technology stacks vary.

**Question:** What would you require centrally, what would you recommend, and how would you measure whether the strategy reduces real defects?

- Consider risk-based coverage, production incidents, escaped defects, change-failure rate, and time to diagnose—not coverage percentage alone.
- How would exceptions be documented and revisited?

---

## 19. Performance & Persistence Optimization

### Q19.1 [S] — Diagnosing N+1 Queries and Graph Loading

**What are N+1 queries and accidental graph loading, and how would you prove that either is the cause of a performance problem?**

- Use query logs, traces, database metrics, query plans, and representative workload measurements.
- Compare eager, explicit, and projection-based loading without assuming one strategy is best for all operations.

### Q19.2 [S] — Command and Query Optimization

**How do the performance needs of command-side Aggregate loading differ from query-side reads, and how would you optimize each?**

- Explain why command paths must load enough state to enforce invariants, while read paths can often use projections.
- Discuss avoiding unnecessary tracking for read-only operations and preserving correctness for updates.

### Q19.3 [S] — Transaction Scope and Chatty Persistence

**How can long transactions and chatty persistence harm throughput, and how would you reduce their cost without weakening required guarantees?**

- Consider round trips, lock duration, write amplification, change tracking, batching, and transaction scope.
- How would you measure actual bottlenecks before changing aggregate boundaries or data-access strategy?

### Q19.4 [S] (Scenario) — Hundreds of Queries for One Aggregate

**Scenario:** Loading one Aggregate issues hundreds of SQL queries and response time degrades sharply under load.

**Question:** How would you determine whether the root cause is the aggregate boundary, EF Core mapping/loading, query shape, or database design?

- What evidence would you collect before splitting the Aggregate?
- How would you compare a mapping/query fix with a domain-boundary redesign?

### Q19.5 [L] (Scenario) — Optimizing a DDD Application

**Scenario:** A system misses its latency and throughput targets. The team proposes replacing rich Aggregates with direct database updates, but it has not identified the bottleneck.

**Question:** How would you establish a performance baseline and choose optimizations without bypassing critical invariants?

- Identify p95/p99 latency, throughput, query count, lock waits, concurrency conflicts, memory use, and load profile as relevant signals.
- How would you validate that the change improves end-to-end behavior and not merely one microbenchmark?

### Q19.6 [A] (Scenario) — Performance Governance

**Scenario:** Several bounded contexts have different workloads, and a platform team wants common performance rules that will not force inappropriate aggregate or storage designs.

**Question:** What guardrails, measurement practices, and regression checks would you standardize while leaving implementation choices to domain teams?

- How would you set service-specific budgets and distinguish a regression from expected workload growth?
- What evidence would trigger an architectural review instead of another local optimization?

---

## 20. Security & Tenancy Boundaries

### Q20.1 [S] — Authorization and Domain Invariants

**How do authentication, authorization policy, and domain invariants differ, and where should each be enforced?**

- Authentication establishes identity; authorization determines permission; invariants constrain valid business state transitions regardless of the entry point.
- Explain why UI or API-edge authorization alone does not protect a domain operation from internal callers or future entry points.

### Q20.2 [S] — Tenant Ownership

**How can tenant ownership be represented in the domain and enforced consistently across application, persistence, and integration boundaries?**

- Discuss tenant identity propagation, ownership validation, query isolation, background jobs, exports, and cross-tenant administration.
- Why should ORM query filters or repository conventions not be treated as the only line of defense?

### Q20.3 [S] — Authorization That Depends on Business State

**When an authorization decision depends on Aggregate state, how would you separate permission checks from business rules without introducing a time-of-check/time-of-use defect?**

- Distinguish roles or permissions from rules such as “the owner may cancel only before fulfillment.”
- Consider authoritative state, transaction timing, auditability, and whether the decision must be re-evaluated during the state change.

### Q20.4 [S] (Scenario) — Security Across Layers

**Scenario:** Authorization differs by bounded context and includes tenant ownership, user roles, and workflow state.

**Question:** Which checks belong at the API edge, application layer, and domain boundary, and how would you keep them consistent without duplicating every rule?

- Explain how the application can supply trusted identity and permission information while the domain enforces relevant business constraints.
- How would you test direct invocation, background processing, forged tenant IDs, and concurrent state changes?

### Q20.5 [S] — Auditable Domain Decisions

**What makes a domain decision auditable, and how would you record enough context to explain it without logging secrets or unnecessary personal data?**

- Distinguish operational logs, security audit trails, business history, and domain or integration events.
- Consider actor identity, correlation, reason codes, time source, retention, access control, and tamper resistance.

### Q20.6 [L] (Scenario) — Tenant Isolation Across Contexts

**Scenario:** A multi-tenant platform has APIs, background workers, asynchronous consumers, and reporting pipelines, and an incident reveals that one data path omitted a tenant filter.

**Question:** How would you assess exposure, contain the incident, and redesign tenant isolation across all data paths?

- Consider database constraints or row-level controls where appropriate, trusted tenant propagation, negative tests, and least privilege.
- How would you prove isolation rather than relying on code review alone?

### Q20.7 [A] (Scenario) — Enterprise Security Governance

**Scenario:** Teams own different bounded contexts and use different data stores, but the platform must meet shared regulatory and audit obligations.

**Question:** Which security and tenancy controls should be standardized, how would you allow justified context-specific designs, and how would you measure compliance?

- Consider threat modeling, ownership, evidence retention, incident response, automated checks, and exception expiry.
- How would you ensure the controls do not obscure business invariants or create an untestable domain model?

---

## 21. Collaborative Discovery & Event Storming

### Q21.1 [S] — Collaborating with Domain Experts

**How would you structure collaboration with domain experts so that the team discovers actual business behavior instead of simply collecting requirements as fields and screens?**

- Ask for examples, exceptions, past incidents, decisions, and the reasons behind existing workarounds.
- How would you expose conflicting mental models or undocumented rules constructively?

### Q21.2 [S] — Event Storming

**What is Event Storming, when is it useful, and how would you facilitate a session for a complex business workflow?**

- Explain the progression from domain events and commands toward policies, actors, external systems, and possible boundaries.
- How would you keep the session focused on discovery rather than letting it become a premature architecture-design meeting?

### Q21.3 [S] — Events, Commands, Policies, and Hotspots

**In an Event Storming session, what do commands, domain events, policies, and hotspots reveal, and how do you use them to guide further discovery?**

- Explain that the artifacts are prompts for conversation rather than proof that the proposed model is correct.
- How would you investigate ordering, rejection paths, missing information, and ambiguous business ownership?

### Q21.4 [S] — Modeling Uncertainty

**How would you represent assumptions, unresolved questions, competing interpretations, and high-risk areas during domain discovery?**

- Explain how explicit uncertainty prevents provisional interpretations from becoming accidental architecture commitments.
- How would you decide which uncertainties must be resolved before implementation and which can be explored incrementally?

### Q21.5 [L] (Scenario) — Discovery for a Complex Domain

**Scenario:** A new workflow crosses several departments, each with its own terminology, spreadsheets, exception handling, and informal approval rules.

**Question:** How would you organize discovery, validate the resulting model, and decide when there is enough understanding to begin implementation?

- How would you select participants and scope, and what concrete artifacts would the session produce?
- How would you validate edge cases against real cases and revise the model as learning continues?

### Q21.6 [A] (Scenario) — Discovery Across an Organization

**Scenario:** Multiple teams conduct domain discovery independently, but outputs use inconsistent formats and sometimes conflict on shared concepts.

**Question:** What discovery practices would you standardize while preserving the autonomy of each bounded context?

- How would you share terminology, context maps, assumptions, and unresolved questions without imposing a universal model?
- How would you tell whether discovery is improving decisions and reducing rework?

---

## 22. Legacy Modernization & Boundary Evolution

### Q22.1 [S] — Finding Boundaries in a Legacy System

**How would you identify implicit domain boundaries in a legacy monolith whose code and database are organized around technical layers rather than business capabilities?**

- Investigate change history, workflows, team knowledge, shared tables, duplicated rules, and transaction patterns.
- Explain why code namespaces and table ownership alone may not reveal the right boundaries.

### Q22.2 [S] — Characterization Tests

**What are characterization tests, and how would you use them when business behavior is poorly documented?**

- Distinguish recording current behavior from asserting that the behavior is correct.
- How would you handle known defects, nondeterministic behavior, and cases where the system's output conflicts with current business intent?

### Q22.3 [S] — Anti-Corruption Layer Around Legacy Code

**How would you protect a new domain model from a legacy system's terminology, data shape, and unreliable behavior?**

- Explain translation, validation, normalization, and compatibility responsibilities.
- How would you prevent the new layer from merely copying legacy complexity into a different project?

### Q22.4 [S] — Modularization and Strangler Migration

**How would you choose between modularizing a monolith internally and extracting a bounded context into a separate service?**

- Explain how a Strangler-style migration can route selected capabilities to a replacement while the legacy implementation remains active.
- Consider operational readiness, data ownership, deployment independence, reversibility, and the cost of dual-running behavior.

### Q22.5 [S] (Scenario) — Shared Database and Unclear Boundaries

**Scenario:** A legacy monolith has one shared database, multiple applications update overlapping tables, and the business cannot tolerate a prolonged outage.

**Question:** How would you sequence discovery, boundary enforcement, and migration while keeping the system shippable?

- What would you isolate first, and how would you avoid creating two writers for the same authoritative data?
- How would you use compatibility layers, expand-and-contract schema changes, reconciliation, and rollback plans?

### Q22.6 [L] (Scenario) — Measuring Modernization Progress

**Scenario:** An organization has run a multi-year modernization program, but progress is measured mainly by the number of services extracted.

**Question:** How would you assess whether the work is improving domain boundaries, change safety, and delivery capability?

- Consider change lead time, deployment independence, defect rate, coupling, incident patterns, and the cost of operating the new architecture.
- How would you decide whether to continue, pause, or reverse a migration step?

### Q22.7 [A] (Scenario) — Enterprise Modernization Governance

**Scenario:** Several teams modernize at different speeds, with legacy dependencies, different regulatory obligations, and limited platform capacity.

**Question:** How would you set modernization guardrails and sequence adoption without forcing every team through the same migration plan?

- How would you manage exceptions, shared risks, data migration, and interoperability during the transition?
- What evidence would justify prioritizing a boundary change over product feature work?

---

## 23. Core-Domain Strategy & Investment

### Q23.1 [S] — Identifying the Core Domain

**How would you distinguish a core subdomain from supporting and generic subdomains, and how can the classification change over time?**

- Consider strategic differentiation, business risk, competitive advantage, and the cost of getting the capability wrong.
- Explain why a technically complex system is not necessarily part of the core domain.

### Q23.2 [S] — Investing Modeling Effort

**How would you decide where to invest in deep domain modeling, and where to buy, reuse, or simplify a capability?**

- Consider strategic value, volatility, availability of mature products, integration cost, vendor dependency, and the ability to differentiate.
- How would you account for the long-term cost of customizing a generic capability?

### Q23.3 [L] (Scenario) — Core-Domain Strategy

**Scenario:** A company has limited engineering capacity and several candidate capabilities that each claim to be strategically important.

**Question:** How would you rank modeling investment and explain the choice to business stakeholders?

- What evidence would you request from product, operations, customers, and competitors?
- How would you avoid equating team size, code volume, or executive attention with strategic importance?

### Q23.4 [A] (Scenario) — Measuring Return on Modeling Investment

**Scenario:** An enterprise wants to justify the cost of DDD but is tempted to measure success by the number of aggregates, bounded contexts, or domain events created.

**Question:** How would you measure whether domain modeling is improving business outcomes and the economics of change?

- Consider the speed and safety of business-rule changes, escaped defects, operational losses, onboarding time, and the ability to differentiate.
- How would you prevent every team from labelling its capability “core” simply to secure resources?

---

## 24. Enterprise Architecture, Data Ownership & Deployment Boundaries

### Q24.1 [S] — Context Maps at Enterprise Scale

**How would you create and maintain an enterprise Context Map that helps teams understand model ownership, dependencies, and change impact?**

- Explain what information is useful on the map and what belongs in a more detailed service catalog or contract registry.
- How would you keep the map current without making updates a burdensome documentation exercise?

### Q24.2 [S] — Team Ownership and Conway's Law

**How do team boundaries and Conway's Law affect bounded-context design, and how would you use that insight without designing solely around the current org chart?**

- Consider cognitive load, decision ownership, communication paths, and the cost of coordinating shared changes.
- What organizational change might be warranted when a context boundary repeatedly creates cross-team bottlenecks?

### Q24.3 [S] — Bounded Context Versus Deployable Service

**How does a bounded context differ from a deployable service, and what evidence would justify mapping one context to one service—or not?**

- Explain that a context may be implemented as a module or multiple services, and a service boundary also brings operational and distributed-systems costs.
- Consider independent scaling, release cadence, reliability isolation, data ownership, and team operational capability.

### Q24.4 [S] — Modular Monolith, Microservice, and Distributed Monolith

**What are the trade-offs between a modular monolith and microservices, and what characteristics turn a microservice system into a distributed monolith?**

- Consider deployment coupling, synchronous call chains, shared data, network failure, observability, and operational overhead.
- How would you preserve modularity and clear boundaries without splitting processes unnecessarily?

### Q24.5 [S] (Scenario) — One Microservice per Context

**Scenario:** A company proposes that every bounded context must become an independently deployed microservice, despite uneven operational maturity and no clear scaling or ownership needs in some contexts.

**Question:** What evidence would you require before making each context deployable separately, and what architecture would you recommend in the meantime?

- How would you assess coupling, release independence, data ownership, failure isolation, scaling, and team readiness?
- What migration signals would justify extracting a module later?

### Q24.6 [S] — Database Ownership

**How should data ownership work across bounded contexts, and why is shared-table write access usually a sign of coupling?**

- Distinguish authoritative data from replicas and query-oriented projections.
- Explain how ownership can be enforced through permissions, APIs, contracts, deployment practices, and migration policy.

### Q24.7 [S] — Cross-Context Reporting and Data Duplication

**How would you design reporting across bounded contexts while preserving ownership and accommodating eventual consistency?**

- Compare synchronous composition, a reporting store, materialized projections, and controlled data replication.
- How would you manage freshness indicators, corrections, access controls, deletion, and rebuilding the read data?

### Q24.8 [S] (Scenario) — Shared Customer Library

**Scenario:** Several teams modify a shared `Customer` library, which combines sales, support, billing, and order concepts and routinely blocks independent releases.

**Question:** How would you use context mapping, language ownership, and migration steps to reduce coupling?

- Which contracts or genuinely shared technical components should remain shared, if any?
- How would you measure whether teams can change their models and release with less coordination?

### Q24.9 [L] (Scenario) — Enterprise Architecture Adoption

**Scenario:** An enterprise needs clearer bounded contexts, ownership, contracts, and data boundaries, but cannot replatform its legacy systems all at once.

**Question:** How would you map the current state, prioritize target boundaries, assign ownership, and sequence adoption?

- How would you account for regulatory constraints, team dependencies, shared data, and operational readiness?
- Which transition states would you accept, and how would you prevent temporary integration mechanisms from becoming permanent by default?

### Q24.10 [L] (Scenario) — Deployment Boundary Decision

**Scenario:** A domain module is a candidate for extraction, but it shares transactions, schema migrations, and release coordination with its host application.

**Question:** What evidence would make a microservice extraction worthwhile compared with keeping a modular monolith?

- Consider transaction redesign, operational cost, on-call ownership, independent delivery, resilience needs, and migration reversibility.
- How would you define success and decide whether the extraction should proceed in stages?

### Q24.11 [A] (Scenario) — Enterprise Data and Deployment Governance

**Scenario:** Teams differ widely in their platform capability, regulatory constraints, data maturity, and operational workload.

**Question:** Which guardrails should be standard across the enterprise, and which architecture decisions should remain local to a bounded context?

- How would you govern ownership, data lifecycle and deletion, contract compatibility, and operational readiness without creating a central approval bottleneck?
- What measures would show that governance improves independent change and reliability rather than merely increasing compliance activity?

---

## 25. Evolution & Governance

### Q25.1 [S] — Architecture Decision Records

**What should an Architecture Decision Record (ADR) capture, and how would you use it to make DDD trade-offs reviewable over time?**

- Include context, constraints, alternatives, decision, consequences, and conditions that could trigger reconsideration.
- Explain why an ADR records reasoning rather than serving as a guarantee that the decision will never change.

### Q25.2 [S] — Boundary and Dependency Tests

**How would you test architectural boundaries and dependency direction so that the intended domain structure survives routine code changes?**

- Consider forbidden project references, module APIs, shared-database access, and checks that are appropriate for the actual architecture.
- How would you handle exceptions without making the tests ineffective?

### Q25.3 [S] — Contract Testing in CI

**How would you use contract tests in continuous integration to reduce risk when bounded contexts evolve independently?**

- Distinguish schema validation, provider verification, consumer-driven contracts, and end-to-end tests.
- What failures can contract tests catch, and what semantic or operational failures still need other tests?

### Q25.4 [S] — Measuring Model Usefulness

**How would you determine whether a domain model is helping the team change business behavior safely, rather than simply complying with DDD patterns?**

- Consider clarity of business rules, change lead time, defects after rule changes, dependency impact, and onboarding effort.
- How would you combine metrics with qualitative feedback from domain experts and engineers?

### Q25.5 [S] — Transaction Scripts Versus Rich Models

**When would you choose transaction scripts or a CRUD-oriented design over a rich domain model, and what would cause you to reconsider?**

- Compare rule complexity, volatility, invariants, workflow state, testability, and lifecycle cost.
- Explain how the same system can reasonably use different modeling depths in different contexts.

### Q25.6 [S] (Scenario) — DDD in Name Only

**Scenario:** A team uses DDD terminology but organizes all behavior in controllers and generic services, shares data models across contexts, and has no explicit business invariants.

**Question:** How would you identify the highest-value changes and sequence them so they improve the design without triggering a broad rewrite?

- What would you inspect in one representative use case before restructuring code?
- How would you distinguish useful architectural improvement from rearranging folders or renaming classes?

### Q25.7 [L] (Scenario) — Domain Model Quality Across Teams

**Scenario:** Some teams have clear, behavior-rich models, while others have duplicated rules, weak tests, and abstractions that add complexity without reducing change risk.

**Question:** How would you assess quality and intervene while respecting differences between bounded contexts?

- What principles, examples, architecture checks, and review forums would help teams make better decisions?
- How would you address quality decline through coaching and measurable outcomes rather than pattern-compliance scorecards?

### Q25.8 [A] (Scenario) — Enterprise DDD Governance

**Scenario:** Leadership wants to know whether DDD is succeeding across an enterprise and proposes counting bounded contexts, aggregates, and event contracts.

**Question:** What outcome measures and governance model would you use to evaluate progress and avoid vanity metrics?

- Consider domain change cost, deployment independence where intended, escaped defects, business-rule lead time, incident recovery, and stakeholder confidence.
- How would you account for confounding factors and discontinue practices that do not demonstrate value?

---

## 26. Code Reading & Debugging

For each exercise, explain the code's behavior, identify the relevant domain or consistency risk, and propose a proportionate correction. Treat the snippets as focused examples; referenced domain types may be defined elsewhere. Do not assume every public setter or class named `Service` is automatically wrong—explain the business consequence and design context.

### Q26.1 [S] (Code) — Behavior and Derived State

```csharp
public class Order
{
    public Guid Id { get; set; }
    public List<OrderLine> Lines { get; set; } = new();
    public decimal Total { get; set; }
}

public class OrderService
{
    public void AddLine(Order order, OrderLine line)
    {
        order.Lines.Add(line);
        order.Total = order.Lines.Sum(l => l.Price * l.Quantity);
    }
}
```

**Question:** What can go wrong when callers can mutate `Lines` and `Total` independently, and where should the relevant behavior and invariants live?

- How would you prevent inconsistent totals without duplicating calculations across callers?
- Is `Total` always a persisted field, or could it be derived? What domain and performance evidence would decide?

### Q26.2 [S] (Code) — Unprotected Entity State

```csharp
public class Customer
{
    public string Name { get; set; } = "";
    public string Email { get; set; } = "";
    public CustomerStatus Status { get; set; }
}
```

**Question:** Which invariants might be unprotected here, and how would you decide which ones the domain actually requires?

- How would you model meaningful lifecycle transitions without assuming every property needs a private setter?
- Which checks belong to input validation, and which must hold for every domain operation?

### Q26.3 [S] (Code) — Primitive Obsession

```csharp
public class Order
{
    public string Currency { get; set; } = "";
    public decimal Amount { get; set; }
}
```

**Question:** What errors can arise from representing money as unrelated primitives, and when would a `Money` Value Object materially improve the design?

- How would currency compatibility, rounding policy, validation, equality, and arithmetic be represented?
- When could a Value Object be unnecessary ceremony for this use case?

### Q26.4 [S] (Code) — Mutable Value Object

```csharp
public class Money
{
    public decimal Amount { get; set; }
    public string Currency { get; set; } = "";
}
```

**Question:** What would be required to turn this into a valid `Money` Value Object for a particular domain?

- How would you define equality, immutability, construction validation, arithmetic, and rounding?
- Which assumptions are domain policy rather than universal properties of every currency or financial calculation?

### Q26.5 [S] (Code) — Oversized Aggregate

```csharp
public class Order
{
    public List<OrderLine> Lines { get; set; } = new();
    public List<Payment> Payments { get; set; } = new();
    public List<Shipment> Shipments { get; set; } = new();
    public Customer Customer { get; set; } = default!;
    public List<Discount> Discounts { get; set; } = new();
    // Many more properties and operations
}
```

**Question:** What evidence would tell you this is an oversized Aggregate rather than a legitimate domain consistency boundary?

- Which business rules truly require a single atomic update?
- What would you inspect before separating payment, shipment, customer, or discount concepts?

### Q26.6 [S] (Code) — Cross-Aggregate Reference

```csharp
public class Order
{
    public Customer Customer { get; set; } = default!;
}
```

**Question:** What risks can this direct reference introduce if `Customer` is a separate Aggregate Root, and when might the reference still be reasonable?

- Discuss graph loading, ownership, transaction boundaries, and whether the order needs a customer identity, a snapshot of details, or both.
- How would you preserve historical order meaning when customer details change?

### Q26.7 [S] (Code) — Repository at the Wrong Boundary

```csharp
public interface IOrderLineRepository
{
    Task<OrderLine?> GetByIdAsync(Guid id, CancellationToken cancellationToken);
    Task AddAsync(OrderLine line, CancellationToken cancellationToken);
}
```

**Question:** What should determine whether `OrderLine` needs its own Repository, and how would you revise the abstraction if it is a child entity inside `Order`?

- Explain how Aggregate Root ownership affects loading and state changes.
- What different model would justify an independent repository for a line-like concept?

### Q26.8 [S] (Code) — Event Dispatch Before Persistence

```csharp
public async Task Handle(CreateOrderCommand command, CancellationToken cancellationToken)
{
    var order = new Order(command.Items);
    _eventDispatcher.Dispatch(order.DomainEvents);
    await _repository.SaveAsync(order, cancellationToken);
}
```

**Question:** What failure and ordering risks arise from dispatching events before persistence succeeds, and how would you change the flow?

- Compare in-process Domain Event handling with durable Integration Event publication.
- How would your design change if handlers must update another Aggregate in the same local transaction?

### Q26.9 [S] (Code) — Business Rule in an HTTP Controller

```csharp
[HttpPost]
public IActionResult PlaceOrder(OrderRequest request)
{
    if (request.Total > 10_000m)
        return BadRequest("Order exceeds limit");

    // Execute the rest of the use case.
    return Ok();
}
```

**Question:** What needs to be established before deciding where the limit rule belongs, and how would you protect it from being bypassed by another caller?

- Distinguish request validation, authorization, and a domain invariant or policy.
- Why might the client-supplied total be untrustworthy, and what domain state should determine the decision?

### Q26.10 [S] (Code) — Leaky Generic Repository

```csharp
public interface IRepository<T>
{
    IQueryable<T> Query();
    Task<T?> GetByIdAsync(Guid id, CancellationToken cancellationToken);
    Task AddAsync(T entity, CancellationToken cancellationToken);
    Task UpdateAsync(T entity, CancellationToken cancellationToken);
    Task DeleteAsync(T entity, CancellationToken cancellationToken);
}
```

**Question:** What persistence and domain concerns leak through this interface, and what alternatives would better express command-side and query-side needs?

- Discuss `IQueryable<T>` provider leakage, unconstrained updates, aggregate ownership, and generic operations that may not make sense for every type.
- When could using `DbContext` directly be simpler and more honest than another abstraction?

### Q26.11 [S] (Code) — Missing Account Invariants

```csharp
public class Account
{
    public decimal Balance { get; private set; }

    public void Withdraw(decimal amount)
    {
        Balance -= amount;
    }
}
```

**Question:** What domain rules and edge cases are not addressed by `Withdraw`, and how would you define the valid behavior?

- Consider positive amounts, available funds, overdraft policy, currency, precision, and concurrent withdrawals.
- Which rules can be enforced in memory and which also need database-level or concurrency protection?

### Q26.12 [S] (Code) — Event Captures Mutable Aggregate

```csharp
public class Order
{
    private readonly List<object> _domainEvents = new();
    public OrderStatus Status { get; private set; }
    public IReadOnlyCollection<object> DomainEvents => _domainEvents;

    public void Submit()
    {
        Status = OrderStatus.Submitted;
        _domainEvents.Add(new OrderSubmittedEvent(this));
    }
}
```

**Question:** What risks arise when an event stores a reference to the mutable Aggregate instead of a deliberate record of the fact that occurred?

- Consider event meaning, later mutation, serialization, coupling, accidental data exposure, and testability.
- Which identifiers or immutable business facts should the event carry for its intended consumers?

### Q26.13 [S] (Code) — Uncontrolled Construction

```csharp
var order = new Order();
order.Id = Guid.NewGuid();
order.Status = OrderStatus.Draft;
order.Lines = new List<OrderLine>();
```

**Question:** What construction risks does this expose, and how would you distinguish domain-controlled creation from ORM materialization?

- How could a named factory or constructor guarantee required initial state?
- What mapping strategy would let persistence reconstruct the Aggregate without exposing unrestricted public mutation to application callers?

### Q26.14 [S] (Code) — Remote Call Inside a Local Transaction

```csharp
public async Task Handle(PlaceOrderCommand command, CancellationToken cancellationToken)
{
    await using var transaction =
        await _db.Database.BeginTransactionAsync(cancellationToken);

    var order = new Order(command.Items);
    await _orderRepository.SaveAsync(order, cancellationToken);
    await _inventoryService.ReserveAsync(command.Items, cancellationToken);
    await transaction.CommitAsync(cancellationToken);
}
```

**Question:** What does the local database transaction actually protect here, and what happens if the remote inventory call succeeds but the database commit fails—or vice versa?**

- Discuss long-held locks, remote latency, uncertain outcomes, retry safety, and the fact that the database transaction usually does not include the remote service.
- What alternatives would you evaluate, such as a local reservation, outbox-driven workflow, or Saga?

### Q26.15 [S] (Code) — Duplicate Event Handling

```csharp
public async Task Handle(PaymentReceivedEvent evt, CancellationToken cancellationToken)
{
    var order = await _repository.GetByIdAsync(evt.OrderId, cancellationToken);
    order.MarkAsPaid();
    await _repository.SaveAsync(order, cancellationToken);
}
```

**Question:** What happens if the event is delivered twice, arrives out of order, refers to a missing order, or conflicts with the order's current state?

- How would you add idempotency, concurrency handling, and explicit rejection or reconciliation for unexpected transitions?
- What must be atomic between deduplication state and the business-state update?

### Q26.16 [S] (Code) — Shared Model Across Contexts

```csharp
// Shared project referenced by several bounded contexts.
public class Customer
{
    public Guid Id { get; set; }
    public string Name { get; set; } = "";
    public string Email { get; set; } = "";
    public Address? BillingAddress { get; set; }
    public Address? ShippingAddress { get; set; }
    public CustomerType Type { get; set; }
    public List<Order> Orders { get; set; } = new();
}
```

**Question:** What kinds of semantic and release coupling can this shared model create, and how would you determine which concepts or contracts should remain shared?

- Explain why Sales, Support, and Billing may need context-specific customer models.
- How would you migrate consumers without creating a disruptive big-bang change?

### Q26.17 [S] (Code) — Inventory Under Concurrency

```csharp
public class Inventory
{
    public Guid ProductId { get; private set; }
    public int Available { get; private set; }

    public void Reserve(int quantity)
    {
        if (Available < quantity)
            throw new InvalidOperationException("Insufficient stock.");

        Available -= quantity;
    }
}
```

**Question:** Why is the in-memory check insufficient by itself to guarantee that stock cannot be oversold under concurrent requests?

- Compare optimistic concurrency, a conditional atomic database update, serialization/partitioning, and reservation-based workflows.
- How would you test that the invariant holds under load and across retries?

### Q26.18 [S] (Code) — Mutable Record as Value Object

```csharp
public record Address
{
    public string Street { get; set; } = "";
    public string City { get; set; } = "";
}
```

**Question:** What does record equality provide here, and what properties of a domain Value Object are still not guaranteed?

- Discuss mutability, validation, nested state, nullability, and whether the domain treats the address as identity-bearing.
- Would a record, class, or another representation best fit the domain, and why?

### Q26.19 [S] (Code) — Service with Too Many Responsibilities

```csharp
public class OrderService
{
    public async Task PlaceOrderAsync(OrderRequest request, CancellationToken cancellationToken)
    {
        // Validate input.
        // Calculate discount.
        // Load and save data.
        // Send email.
        // Call payment gateway.
        // Reserve inventory.
    }
}
```

**Question:** Which responsibilities need separation, and how would you distinguish a cohesive Domain Service from an Application Service coordinating the use case?

- Which decisions can be tested as pure domain behavior?
- How would you model external side effects, transaction boundaries, retries, and partial failure?

### Q26.20 [S] (Code) — Integration Event Leaks the Domain Model

```csharp
public sealed record OrderPlacedIntegrationEvent(Order Order);
```

**Question:** Why might publishing the entire Aggregate as an integration contract be dangerous, and what should the event contain instead?

- Consider contract coupling, accidental field exposure, cyclic object graphs, schema evolution, and producer refactoring.
- How would you select stable identifiers and the minimum immutable facts consumers need?

---

## 27. Scenario-Based Interviews

These longer prompts are intended for a 20–40 minute discussion. Ask candidates to state assumptions, explore competing designs, explain failure modes, and identify evidence that would change their recommendation. Do not expect one predetermined pattern to fit every scenario.

### Q27.1 [S] (Scenario) — Refactoring an Anemic Model

**Scenario:** Entities mostly expose getters and setters, while a large service layer duplicates pricing, eligibility, and lifecycle rules across multiple use cases.

**Question:** How would you decide whether this is an appropriate transaction-script design or a model that has failed to capture important domain behavior, and how would you improve it safely?

- How would you find the highest-risk duplicated rules and establish their intended behavior with domain experts?
- Which behavior would move into entities, Value Objects, or Domain Services, and which orchestration would remain in the Application layer?
- How would you sequence the refactor and measure whether future rule changes become safer?

### Q27.2 [S] (Scenario) — Splitting an Oversized Aggregate

**Scenario:** A large Aggregate takes seconds to load and causes frequent concurrency conflicts. The team proposes splitting it immediately, but it protects several important business invariants.

**Question:** How would you identify the real consistency boundary and decide between a domain redesign and persistence optimization?

- Which operations and invariants would you trace before changing the model?
- How would you preserve correctness across the new boundaries and test concurrent behavior?
- What production measurements would confirm that the change improved the system?

### Q27.3 [S] (Scenario) — Duplicate Payment Effect

**Scenario:** A payment-related event is processed twice during a broker retry, and two charges are visible at the payment provider even though the consumer has a processed-message table.

**Question:** How would you investigate the path from message publication to the external charge, identify why deduplication failed, and prevent recurrence?

- Distinguish duplicate delivery, duplicate command creation, a lost provider response, and a retry with a new idempotency key.
- How would you use durable operation identifiers, provider idempotency support, reconciliation, and audit records?
- How would you remediate already duplicated charges safely?

### Q27.4 [S] (Scenario) — Stuck Long-Running Workflow

**Scenario:** Some fulfillment workflows remain `InProgress` indefinitely, while dashboards show only their last update timestamp.

**Question:** How would you determine whether the process is waiting legitimately, has lost a message, or completed a step whose response was lost, and how would you recover it safely?

- What state transitions, deadlines, retry history, correlation IDs, and external outcomes should be persisted?
- How would you make recovery idempotent and avoid repeating a successful external action?
- Which alerts, support tools, and ownership practices are required?

### Q27.5 [S] (Scenario) — Shared Database Across Services

**Scenario:** Multiple applications update the same database tables. Teams deploy independently in theory, but schema changes routinely cause cross-team incidents.

**Question:** How would you establish data ownership and disentangle the coupling incrementally without requiring downtime?

- How would you identify authoritative writers, hidden dependencies, and safe migration seams?
- Consider compatibility views or APIs, expand-and-contract changes, dual-read or dual-write risks, reconciliation, and rollback.
- What evidence would show that ownership has genuinely improved?

### Q27.6 [S] (Scenario) — Discovering Boundaries in a Monolith

**Scenario:** A monolith contains customer, order, billing, and support modules, but terminology overlaps and many workflows span all four.

**Question:** How would you discover and validate bounded contexts before deciding what, if anything, to extract into separate services?

- How would you use domain workshops, change history, transaction patterns, and team ownership as evidence?
- Which modular boundaries would you enforce first inside the monolith?
- What conditions would justify service extraction later?

### Q27.7 [S] (Scenario) — Breaking Event Contract

**Scenario:** A producer renames an event field and changes its meaning. One deployed consumer fails structurally, while another continues running but makes incorrect business decisions.

**Question:** How would you detect, contain, and correct the incident, then prevent both structural and semantic incompatibilities from recurring?

- How would you identify all consumers and determine which historical messages need repair or replay?
- Discuss compatibility testing, consumer inventory, versioning, expand-and-contract rollout, and deprecation.
- How would you validate business semantics, not just schema shape?

### Q27.8 [S] (Scenario) — Aggregate Performance Under Load

**Scenario:** Aggregate loading produces a large volume of SQL and p99 latency degrades under peak traffic. The team suspects EF Core but has not profiled the path.

**Question:** How would you establish the bottleneck, compare query/loading fixes with an aggregate-boundary change, and verify the outcome?

- What traces, query plans, database metrics, and realistic workload would you gather?
- How would you protect invariants while optimizing read paths and command paths differently?
- What load, correctness, and regression tests would you run?

### Q27.9 [S] (Scenario) — Business Invariant Violated in Production

**Scenario:** An order was approved despite a rule that should have blocked it. Logs show the request and database update, but not the decision inputs or why the check passed.

**Question:** How would you investigate the failure, determine whether the cause was a modeling defect, stale data, concurrency, authorization, or legacy data, and prevent recurrence?

- What evidence would you need to reconstruct the decision while respecting sensitive-data constraints?
- How would you repair existing invalid state and decide whether a database constraint is warranted?
- Which tests and audit signals would make the defect easier to detect next time?

### Q27.10 [S] (Scenario) — Cross-Context Reporting

**Scenario:** A business report combines data from several bounded contexts and must be fast, access-controlled, and accurate enough for its stated purpose. Source data changes continuously.

**Question:** How would you design the reporting data flow and define the guarantees it can provide?

- Compare query-time composition, materialized projections, replication, and a reporting store.
- How would you handle freshness, deletion, correction, rebuilding, and access-control propagation?
- How would you communicate incomplete or stale data to users?

### Q27.11 [S] (Scenario) — Vendor API Changes Frequently

**Scenario:** A vendor repeatedly changes its API and data definitions. Vendor types have spread through the core domain, and each change causes broad regression testing.

**Question:** How would you isolate the vendor boundary, preserve domain semantics, and make future changes less disruptive?

- What would the Anti-Corruption Layer own, and what should not be duplicated there?
- How would you test mapping, contract compatibility, malformed responses, outages, and vendor-specific edge cases?
- How would you decide when to replace or retire the vendor dependency?

### Q27.12 [S] (Scenario) — Complete History Requirement

**Scenario:** A regulated workflow needs an explainable history of changes and decisions over many years, but there is no explicit requirement to reconstruct every aggregate state from events.

**Question:** How would you compare audit records, temporal history, Domain Events, and Event Sourcing against the real regulatory and business requirements?

- Clarify actor attribution, tamper resistance, retention, historical query, reconstruction, and deletion constraints.
- How would you avoid choosing Event Sourcing solely because the word “history” appears in the requirement?
- How would you test evidence completeness and long-term readability?

### Q27.13 [S] (Scenario) — Introducing DDD Incrementally

**Scenario:** A team wants to adopt DDD in an existing application but has limited domain-expert access, high delivery pressure, and a history of over-engineering.

**Question:** What small initial change would you choose, what would you explicitly avoid, and how would you tell whether the adoption is useful?

- How would you choose a high-value use case and surface missing domain knowledge?
- Which modeling practices would be introduced first, and which advanced patterns would be deferred?
- What business and engineering outcomes would justify expanding the effort?

### Q27.14 [S] (Scenario) — Evolving the Domain Model

**Scenario:** A business process changes, but the old model remains embedded in APIs, persisted data, reports, and event contracts consumed by other teams.

**Question:** How would you evolve the model while separating a desired domain change from the compatibility and migration work it creates?

- How would you identify the new invariants and terms with domain experts?
- Consider schema migration, compatibility adapters, event history, versioned contracts, and old records.
- How would you roll out, monitor, and retire the old representation safely?

### Q27.15 [L] (Scenario) — Choosing Microservice Boundaries

**Scenario:** Leadership requests one independently deployed microservice per bounded context. Some contexts have clear ownership and scaling needs; others share transactions and cannot be operated independently by their teams.

**Question:** How would you assess the proposal and present a staged target architecture?

- What evidence would justify service extraction, and what would support a modular monolith instead?
- How would you assess data ownership, deployment independence, latency, fault isolation, and operational readiness?
- How would you sequence an extraction so that the system remains shippable and rollback remains possible?

### Q27.16 [L] (Scenario) — Shared Library Blocks Teams

**Scenario:** Several teams must coordinate every change to a shared `Customer` library, and the library contains fields and rules from multiple business capabilities.

**Question:** How would you reduce coupling and clarify model ownership while preserving necessary integration contracts?

- How would you use a Context Map to understand upstream/downstream relationships?
- Which types should become context-specific, and which stable technical or published contracts should remain shared?
- How would you measure changes in release coordination, change lead time, and defects?

### Q27.17 [L] (Scenario) — Unrealistic Distributed Guarantees

**Scenario:** A business stakeholder asks for zero duplicate effects, zero lost events, and immediate global consistency across independently operated services.

**Question:** How would you decompose the requirement into explicit, testable guarantees and propose a realistic design?

- Distinguish delivery semantics from idempotent business effects and globally coordinated state changes.
- Discuss Outbox/Inbox, idempotency keys, local transactions, reservations, retries, reconciliation, and compensation where appropriate.
- How would you document residual risks and gain informed business acceptance?

### Q27.18 [L] (Scenario) — DDD Terminology Without Model Improvement

**Scenario:** Teams use terms such as Aggregate, Repository, and Domain Event, but business rules remain duplicated, boundaries are unclear, and architecture changes have not reduced the cost of delivery.

**Question:** How would you assess what is failing and select changes that address the actual causes rather than increasing pattern compliance?

- What would you inspect in one important workflow, from domain discovery through persistence and integration?
- How would you distinguish poor modeling from missing tests, team-ownership problems, or inappropriate deployment boundaries?
- What outcome measures would show meaningful progress?

### Q27.19 [A] (Scenario) — Strategic Architecture Under Constraints

**Scenario:** An enterprise has many teams, legacy systems, overlapping models, and regulatory obligations. It wants a clearer context map and greater delivery independence but cannot replace existing systems all at once.

**Question:** How would you set the strategic direction, assign ownership, govern contracts, and stage adoption while respecting business and regulatory constraints?

- How would you prioritize boundaries based on business value, risk, dependency patterns, and change cost?
- What enterprise guardrails would you enforce, and where would you preserve local decision-making?
- How would you accommodate systems with stricter evidence, retention, audit, or approval requirements?
- Which leading and lagging indicators would demonstrate that the architecture is improving outcomes?
