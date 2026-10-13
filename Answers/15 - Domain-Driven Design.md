# Domain-Driven Design (DDD) — Interview Question Bank

**Purpose:** A curated, interview-ready question bank covering strategic design, tactical patterns, domain modeling, and the practical engineering required to build and evolve a DDD-based system for software engineers, senior engineers, technical leads, and software architects. Questions are organized by topic, progress from fundamentals to architect-level reasoning, and include realistic scenario-based questions with structured follow-ups. Main questions are independently understandable; follow-ups explore depth, trade-offs, failure modes, and production implications.

**How to use:** Levels indicate the depth of reasoning expected — [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Questions marked **(Scenario)** describe a realistic engineering situation. Questions marked **(Code)** include a snippet to read and critique. Short alternatives are optional, more conversational ways to open the same topic. This bank focuses on DDD itself; OOP, SQL, EF Core, and messaging topics have separate banks, though cross-references are noted where useful.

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

**Q1.1 [J]** What is Domain-Driven Design, and what problem does it solve?

**Q1.2 [J]** Why is DDD useful for complex business domains, and what does it align?

**Q1.3 [M]** When does DDD add value, and when is CRUD sufficient?

**Q1.4 [M]** What is a domain, and what is a subdomain?

**Q1.5 [S]** What are core, supporting, and generic subdomains, and how would you identify each?

**Q1.6 [S] (Scenario)** A simple administration screen uses aggregates, repositories, factories, specifications, and domain events.

- **Q1.6.1:** What would you remove?
- **Q1.6.2:** What would you keep, if anything?

**Q1.7 [S] (Scenario)** A bounded context has only straightforward CRUD behavior.

- **Q1.7.1:** Would you use a rich domain model there, and what would change?

**Q1.8 [L] (Scenario)** You are deciding whether DDD is appropriate for a project.

- **Q1.8.1:** What factors matter?
- **Q1.8.2:** How would you justify the choice to stakeholders?

**Q1.9 [A] (Scenario)** You are introducing DDD into an organization that has a history of over-engineering.

- **Q1.9.1:** How would you introduce DDD incrementally without over-engineering?
- **Q1.9.2:** What would you do first, and what would you explicitly avoid?

**Q1.10 [J]** What is encapsulation, and why does it matter for domain modeling?

**Q1.11 [J]** What is composition, and how does it differ from inheritance?

**Q1.12 [M]** What is dependency inversion, and how does it relate to domain modeling?

**Q1.13 [M]** What is a C# record, and how does value equality work in one?

**Q1.14 [M]** What is the difference between a value type and a reference type, and how does equality differ?

**Q1.15 [S]** How does each SOLID principle apply to domain design?

**Q1.16 [S]** What is the difference between atomicity and consistency, and how does isolation affect concurrency?

**Q1.17 [L] (Scenario)** You are explaining the relationship between OOP and DDD to a junior developer.

- **Q1.17.1:** What misconceptions would you correct?
- **Q1.17.2:** What would you have them focus on first?

---

## 2. Ubiquitous Language & Domain Knowledge

**Q2.1 [J]** What is domain knowledge, and why does it matter?

**Q2.2 [J]** What is Ubiquitous Language, and who shares it?

**Q2.3 [M]** How is Ubiquitous Language reflected in code and tests?

**Q2.4 [M]** What are business rules, and what are invariants?

**Q2.5 [S] (Scenario)** A team has discovered that the same term is used ambiguously across the business.

- **Q2.5.1:** How would you resolve ambiguous or conflicting terms?
- **Q2.5.2:** How would you decide whether the term should have different meanings in different contexts?

**Q2.6 [S] (Scenario)** Sales and Support use the word `Customer` differently.

- **Q2.6.1:** Should they share one model, and how would you define the boundary?
- **Q2.6.2:** How would you translate between the two contexts when they must exchange data?

**Q2.7 [S]** How would you discover the Ubiquitous Language, and what techniques would you use?

**Q2.8 [L] (Scenario)** You need to maintain a Ubiquitous Language across several teams.

- **Q2.8.1:** What governance would you apply?
- **Q2.8.2:** How would you detect drift?

**Q2.9 [A] (Scenario)** The business changes and language evolves over years.

- **Q2.9.1:** How would you handle language evolution without breaking the domain model?
- **Q2.9.2:** How would you keep old and new terminology understandable to the team?

---

## 3. Domain Model

**Q3.1 [J]** What is a domain model, and what does it contain?

**Q3.2 [M]** Why is behavior more important than data in a domain model, and what happens when the model is data-only?

**Q3.3 [M]** What is a valid state, and what is a controlled state transition?

**Q3.4 [S]** How does a domain model evolve as understanding improves, and what would you refactor?

**Q3.5 [S] (Scenario)** A domain service contains most business logic while entities expose only getters and setters.

- **Q3.5.1:** How would you decide whether the model is anemic?
- **Q3.5.2:** What would you change first?

**Q3.6 [S]** What is an anemic domain model, and is it always wrong?

**Q3.7 [S]** What is a rich domain model, and what is an anemic domain model?

**Q3.8 [S]** What is the difference between a Domain Service and entity behavior?

**Q3.9 [S]** What is a Policy, and what is a Specification?

**Q3.10 [S]** How would you reuse business rules, and what patterns would you use?

**Q3.11 [S]** How would you recognize accidental complexity in a domain model, and what would you simplify?

**Q3.12 [L] (Scenario)** You need to improve an existing domain model.

- **Q3.12.1:** What would you look for first?
- **Q3.12.2:** How would you sequence the improvements without breaking behavior?

**Q3.13 [A] (Scenario)** You are balancing domain model richness against simplicity across a codebase.

- **Q3.13.1:** Where would you deliberately keep the model thin, and why?
- **Q3.13.2:** How would you communicate that trade-off to teams?

---

## 4. Strategic Design & Bounded Contexts

**Q4.1 [J]** What is a Bounded Context, and why is it important?

**Q4.2 [M]** What is an explicit model boundary, and why does it matter?

**Q4.3 [M]** How can one term have different meanings in different contexts? Give an example.

**Q4.4 [M]** What is the problem space, and what is the solution space?

**Q4.5 [M]** How do you discover boundaries through language, and how through business capability?

**Q4.6 [S]** Who owns a model and its data, and how would you enforce ownership?

**Q4.7 [S]** How would you discover a Bounded Context, and what would you look for?

**Q4.8 [S]** What is the difference between a subdomain and a Bounded Context, and how do they relate?

**Q4.9 [S]** What is a Context Map, and how would you create one?

**Q4.10 [S]** What is an upstream relationship, and what is a downstream relationship?

**Q4.11 [S]** What is an Anti-Corruption Layer, and when would you use one?

**Q4.12 [S]** What is a Shared Kernel, and what are the trade-offs?

**Q4.13 [S]** What is a Published Language, and what is an Open Host Service?

**Q4.14 [S] (Scenario)** A team creates one aggregate per database table.

- **Q4.14.1:** What questions would you ask to find the real consistency boundaries?

**Q4.15 [L] (Scenario)** You are designing Bounded Context boundaries for a new system.

- **Q4.15.1:** What factors matter beyond the code itself?
- **Q4.15.2:** How would you validate the boundaries before committing to them?

**Q4.16 [A] (Scenario)** You are evolving Bounded Contexts over time as the business and teams change.

- **Q4.16.1:** What would trigger a boundary to be reconsidered?
- **Q4.16.2:** How would you handle a boundary change without freezing delivery?

---

## 5. Entities

**Q5.1 [J]** What is an Entity, and what is identity?

**Q5.2 [M]** How does an Entity have a lifecycle, and what does that mean?

**Q5.3 [M]** What is equality by identity, and how does it differ from value equality?

**Q5.4 [S]** How does an Entity protect invariants, and what would you encapsulate?

**Q5.5 [S]** What is stable identity, and how would you generate it?

**Q5.6 [S]** How would you design a factory method for valid construction, and what would you validate?

**Q5.7 [S]** What is encapsulated state change, and how would you enforce it?

**Q5.8 [S]** What is a lifecycle transition, and how would you model it?

**Q5.9 [S]** How would you prevent invalid state in an Entity, and what would you check?

**Q5.10 [S] (Scenario)** A domain service contains most business logic while entities expose only getters and setters.

- **Q5.10.1:** How would you decide whether the model is anemic?
- **Q5.10.2:** What would you move into the Entity, and what would you leave in the service?

**Q5.11 [S]** How would you ensure an Entity's identity is stable across persistence, integration, and reporting boundaries?

**Q5.12 [L] (Scenario)** You are designing an Entity's lifecycle for a long-lived domain concept.

- **Q5.12.1:** What states would you model?
- **Q5.12.2:** How would you keep the lifecycle understandable as it grows?

**Q5.13 [A] (Scenario)** You must handle identity across multiple systems and bounded contexts.

- **Q5.13.1:** How would you decide between shared, translated, and context-specific identities?
- **Q5.13.2:** How would you handle identity conflicts when systems merge?

---

## 6. Value Objects

**Q6.1 [J]** What is a Value Object, and what is equality by value?

**Q6.2 [M]** Why should Value Objects be immutable, and how would you enforce immutability?

**Q6.3 [M]** What is validation at creation, and why does it matter?

**Q6.4 [S]** What is primitive obsession, and how would you replace it with Value Objects?

**Q6.5 [S]** What is defensive copying, and when is it needed?

**Q6.6 [S]** When would you use a C# record for a Value Object, and when would you use a class or struct?

**Q6.7 [S] (Scenario)** A `Money` type is represented by decimal values throughout the codebase.

- **Q6.7.1:** How would you model currency, rounding, equality, and validation?
- **Q6.7.2:** How would you migrate existing call sites without breaking behavior?

**Q6.8 [S]** What is Value Object validation, and where would you validate?

**Q6.9 [S]** How would you model a `Money` type in C#, including currency, rounding, equality, and validation?

**Q6.10 [L] (Scenario)** You are designing a Value Object library shared across a domain.

- **Q6.10.1:** What principles would you follow?
- **Q6.10.2:** How would you keep the library small and stable over time?

**Q6.11 [A] (Scenario)** You are governing Value Object usage across a codebase.

- **Q6.11.1:** What would you standardize, and what would you leave to teams?
- **Q6.11.2:** How would you detect drift or ad-hoc reintroduction of primitives?

---

## 7. Aggregates & Aggregate Roots

**Q7.1 [J]** What is an Aggregate, and what is an Aggregate Root?

**Q7.2 [M]** What is a consistency boundary, and why does it matter?

**Q7.3 [M]** Why is the Aggregate Root the entry point for state changes, and what happens if you bypass it?

**Q7.4 [S]** How are invariants enforced inside an Aggregate, and what would you check?

**Q7.5 [S]** Why should Aggregates reference other Aggregates by identity, and what problems does direct reference cause?

**Q7.6 [S]** How do you choose the Aggregate Root, and what factors matter?

**Q7.7 [S]** What are transactional invariants, and how would you enforce them?

**Q7.8 [S]** Why should Aggregates be small, and what happens if they are large?

**Q7.9 [S]** How do you avoid direct modification of child entities, and what would you do instead?

**Q7.10 [S] (Scenario)** An `Order` contains lines, discounts, payment status, shipment state, and customer details.

- **Q7.10.1:** Which concepts belong in the Aggregate, and which should be separate?
- **Q7.10.2:** How would you reorganize the model?

**Q7.11 [S] (Scenario)** A business rule spans two candidate Aggregate Roots.

- **Q7.11.1:** Would you merge them, use eventual consistency, or redesign the invariant?
- **Q7.11.2:** What would you choose, and why?

**Q7.12 [S] (Scenario)** A team creates one Aggregate per database table.

- **Q7.12.1:** What questions would you ask to find the real consistency boundaries?

**Q7.13 [S]** What is a God Aggregate, and how would you recognize and fix one?

**Q7.14 [S]** How would you split an oversized Aggregate, and what would you consider?

**Q7.15 [S] (Scenario)** A large Aggregate takes seconds to load for every command.

- **Q7.15.1:** How would you decide whether to split it or optimize persistence?
- **Q7.15.2:** What would you do first?

**Q7.16 [S] (Scenario)** Inventory becomes a highly contended Aggregate during a flash sale.

- **Q7.16.1:** How would you reduce contention without allowing overselling?
- **Q7.16.2:** What patterns would you consider?

**Q7.17 [S]** What is the aggregate boundary trade-off, and how would you decide?

**Q7.18 [L] (Scenario)** You are designing Aggregate boundaries for a complex domain.

- **Q7.18.1:** What trade-offs exist between invariants, transaction size, and contention?
- **Q7.18.2:** How would you validate the boundaries in production?

**Q7.19 [A] (Scenario)** You are balancing consistency, availability, and contention across a system.

- **Q7.19.1:** Where would you relax consistency, and how would you explain it to the business?
- **Q7.19.2:** How would you govern Aggregate design across teams?

---

## 8. Domain Services & Business Rules

**Q8.1 [J]** What is a Domain Service, and when would you use one?

**Q8.2 [M]** When does domain behavior not naturally belong to one entity or value object? Give an example.

**Q8.3 [S]** What is the difference between a Domain Service and entity behavior, and how would you decide?

**Q8.4 [S]** What is the difference between a Domain Service and an Application Service, and where should business decisions live?

**Q8.5 [S] (Scenario)** A business rule requires data from an external credit service before an order can be approved.

- **Q8.5.1:** Where should the rule and external call live?
- **Q8.5.2:** How would you separate the business decision from the integration concern?

**Q8.6 [S]** What is a Policy, and what is a Specification?

**Q8.7 [S]** How would you reuse business rules, and what patterns would you use?

**Q8.8 [S] (Scenario)** A rule spans two candidate Aggregate Roots.

- **Q8.8.1:** Would you merge them, use eventual consistency, or redesign the invariant?

**Q8.9 [S]** How would you recognize accidental complexity, and what would you simplify?

**Q8.10 [L] (Scenario)** You are designing a Domain Service for a complex rule.

- **Q8.10.1:** What responsibilities would it have, and what would you keep out of it?
- **Q8.10.2:** How would you keep it testable?

**Q8.11 [A] (Scenario)** You are governing Domain Service usage across a codebase.

- **Q8.11.1:** What would you standardize, and what would you leave to team judgment?
- **Q8.11.2:** How would you prevent Domain Services from becoming anemic-domain workarounds?

---

## 9. Application, Domain & Infrastructure Layers

**Q9.1 [J]** What is the Application layer, the Domain layer, and the Infrastructure layer?

**Q9.2 [M]** What is use-case orchestration, and where does it live?

**Q9.3 [M]** What are transaction boundaries, and where should they be?

**Q9.4 [S]** How would you call external systems through abstractions, and what would you abstract?

**Q9.5 [S]** How would you keep business decisions in the domain model, and what would you avoid in the Application layer?

**Q9.6 [S] (Scenario)** A team puts business rules in controllers.

- **Q9.6.1:** What would you change?
- **Q9.6.2:** How would you make the change incrementally?

**Q9.7 [S]** What is use-case orchestration, and what does it coordinate?

**Q9.8 [S]** How would you load and save Aggregates, and what would you avoid?

**Q9.9 [S]** Where should transaction boundaries be, and why?

**Q9.10 [S] (Scenario)** One request makes synchronous calls through six bounded contexts.

- **Q9.10.1:** How would you redesign the interaction and failure handling?
- **Q9.10.2:** What would you change?

**Q9.11 [L] (Scenario)** You are designing an Application layer for a DDD system.

- **Q9.11.1:** What responsibilities would it have, and what dependencies would it be allowed?
- **Q9.11.2:** How would you keep it thin?

**Q9.12 [A] (Scenario)** You are enforcing layer boundaries across a codebase.

- **Q9.12.1:** What would you enforce, and how?
- **Q9.12.2:** How would you handle legacy code that violates the boundaries?

---

## 10. Repositories & Persistence Abstraction

**Q10.1 [J]** What is a Repository, and what does it provide?

**Q10.2 [M]** Why should Repositories provide collection-like access to Aggregate Roots, and what does that mean?

**Q10.3 [S]** What is persistence abstraction, and why is it important?

**Q10.4 [S]** Should you have a Repository per Aggregate Root, and why or why not?

**Q10.5 [S]** What is a generic repository, and what are its limitations?

**Q10.6 [S]** Is a Repository abstraction always necessary when using EF Core, and what are the trade-offs?

**Q10.7 [S]** How does `DbContext` relate to the Repository and Unit of Work patterns, and what would you use?

**Q10.8 [S]** What is a query need outside Aggregate Repositories, and how would you address it?

**Q10.9 [S] (Scenario)** A Repository returns partially initialized Aggregates for performance.

- **Q10.9.1:** What correctness risks does this create?
- **Q10.9.2:** What alternatives would you consider?

**Q10.10 [S]** What is a specific Repository, and what is a generic Repository?

**Q10.11 [S]** What are query needs outside Aggregate Repositories, and how would you address them?

**Q10.12 [S]** What is the Unit of Work responsibility, and how does `DbContext` relate?

**Q10.13 [L] (Scenario)** You are designing a persistence architecture for a DDD system.

- **Q10.13.1:** What would you abstract, and what would you leave concrete?
- **Q10.13.2:** How would you keep the design testable?

**Q10.14 [A] (Scenario)** You are governing persistence across a platform.

- **Q10.14.1:** What would you standardize, and what would you leave local?
- **Q10.14.2:** How would you handle teams with different persistence needs?

---

## 11. Domain Events & Integration Events

**Q11.1 [J]** What is a Domain Event, and what does it represent?

**Q11.2 [M]** Why use past-tense domain language, and what does it communicate?

**Q11.3 [M]** What is a meaningful fact, and how would you identify one?

**Q11.4 [S]** What is an in-process Domain Event, and what is a cross-boundary Integration Event, and how do they differ?

**Q11.5 [S]** What are side effects outside Aggregates, and how would you handle them?

**Q11.6 [S] (Scenario)** The database transaction commits, but the integration event is never published.

- **Q11.6.1:** How would you close the failure window?
- **Q11.6.2:** What would you implement?

**Q11.7 [S] (Scenario)** A Domain Event handler changes another Aggregate inside the original transaction and creates deadlocks.

- **Q11.7.1:** What would you reconsider about the design?

**Q11.8 [S]** What are Domain Events used as hidden control flow, and what problems does this cause?

**Q11.9 [S]** What is the difference between a Domain Event and an Integration Event, and why does it matter?

**Q11.10 [S] (Scenario)** An event handler fails after completing one of several side effects.

- **Q11.10.1:** How would you design retries and compensation?
- **Q11.10.2:** What would you change?

**Q11.11 [L] (Scenario)** You are designing a Domain Event architecture.

- **Q11.11.1:** How would you handle publication, ordering, and failure?
- **Q11.11.2:** What would you standardize across the codebase?

**Q11.12 [A] (Scenario)** You are evolving event schemas across bounded contexts.

- **Q11.12.1:** How would you handle versioning, deprecation, and compatibility?
- **Q11.12.2:** How would you govern the contracts across teams?

---

## 12. Reliable Event Publication & Cross-Aggregate Consistency

**Q12.1 [S]** What is the failure window between database commit and message publication, and how would you close it?

**Q12.2 [S]** What is a Transactional Outbox, and how would you implement it?

**Q12.3 [S]** What is an Inbox, and what is deduplication?

**Q12.4 [S]** What is an idempotent consumer, and how would you implement one?

**Q12.5 [S] (Scenario)** An outbox table grows quickly and publishing falls behind.

- **Q12.5.1:** How would you investigate throughput, ordering, retention, and retries?
- **Q12.5.2:** What would you change?

**Q12.6 [S] (Scenario)** A message broker redelivers a payment event, and the customer is charged twice.

- **Q12.6.1:** How would you make processing safe?
- **Q12.6.2:** How would you audit for prior duplicate processing?

**Q12.7 [S]** What is eventual consistency, and when is it acceptable?

**Q12.8 [S]** What is optimistic concurrency, and how would you implement it?

**Q12.9 [S]** What is a version token, and how would you use it?

**Q12.10 [S]** What is conflict handling, and how would you resolve conflicts?

**Q12.11 [S]** What is a compensating business action, and when would you use one?

**Q12.12 [S] (Scenario)** Two users update the same Aggregate and one silently overwrites the other.

- **Q12.12.1:** How would you detect and handle the conflict?
- **Q12.12.2:** What would you change?

**Q12.13 [S] (Scenario)** A process requires immediate consistency across geographically distributed services.

- **Q12.13.1:** How would you challenge or reshape the requirement?
- **Q12.13.2:** What design would you propose?

**Q12.14 [L] (Scenario)** You are designing for cross-Aggregate consistency across a system.

- **Q12.14.1:** How would you decide between immediate and eventual consistency?
- **Q12.14.2:** How would you make the trade-off visible to stakeholders?

**Q12.15 [A] (Scenario)** You are governing consistency across bounded contexts.

- **Q12.15.1:** What policies would you set?
- **Q12.15.2:** How would you audit adherence?

---

## 13. Long-Running Processes & Sagas

**Q13.1 [S]** What is a Process Manager, and what is a Saga?

**Q13.2 [S]** What is workflow state, and how would you model it?

**Q13.3 [S]** What are timeouts, and how would you handle them?

**Q13.4 [S]** What is compensation, and when would you use it?

**Q13.5 [S]** What is the difference between business failure and technical failure, and how would you handle each?

**Q13.6 [S] (Scenario)** A long-running Saga remains stuck after one service becomes unavailable.

- **Q13.6.1:** What state, timeout, retry, and recovery information is required?
- **Q13.6.2:** How would you diagnose and recover it?

**Q13.7 [S] (Scenario)** A Saga needs to compensate for a partial success.

- **Q13.7.1:** How would you design the compensation?
- **Q13.7.2:** How would you test it?

**Q13.8 [L] (Scenario)** You are designing a long-running business process across several services.

- **Q13.8.1:** How would you model workflow state and failure paths?
- **Q13.8.2:** How would you handle partial failures and retries?

**Q13.9 [A] (Scenario)** You are governing Sagas across a platform.

- **Q13.9.1:** What conventions would you standardize?
- **Q13.9.2:** How would you measure operational health?

---

## 14. CQRS & Event Sourcing

**Q14.1 [S]** What is CQRS, and what problem does it solve?

**Q14.2 [S]** What are separate command and query models, and why separate them?

**Q14.3 [S]** What are read models outside Aggregate Repositories, and how would you build one?

**Q14.4 [S]** When is CQRS useful, and when is it not?

**Q14.5 [S]** What are the operational and consistency costs, and how would you manage them?

**Q14.6 [S]** Can you do DDD without CQRS, and how?

**Q14.7 [S] (Scenario)** A reporting screen joins data from five bounded contexts.

- **Q14.7.1:** Should it call every service synchronously, share a database, or build a read model?
- **Q14.7.2:** What would you choose, and why?

**Q14.8 [S]** What is Event Sourcing, and how does it differ from state storage?

**Q14.9 [S]** How does Aggregate rehydration work, and what is a snapshot?

**Q14.10 [S]** What is event schema evolution, and how would you handle it?

**Q14.11 [S]** What is auditability, and what is temporal query?

**Q14.12 [S]** When is Event Sourcing unjustified, and what would you use instead?

**Q14.13 [S]** What is the difference between Event Sourcing and Domain Events, and how do they relate?

**Q14.14 [S] (Scenario)** A core workflow needs complete audit history.

- **Q14.14.1:** How would you choose among audit records, Domain Events, and Event Sourcing?
- **Q14.14.2:** What would you recommend?

**Q14.15 [L] (Scenario)** You are designing a CQRS architecture for a complex domain.

- **Q14.15.1:** How would you separate command and query paths?
- **Q14.15.2:** How would you handle consistency between the two?

**Q14.16 [L] (Scenario)** You are designing an Event Sourcing architecture.

- **Q14.16.1:** How would you handle projections, snapshots, and schema evolution?
- **Q14.16.2:** How would you keep the design operable?

**Q14.17 [A] (Scenario)** You are governing CQRS and Event Sourcing across a platform.

- **Q14.17.1:** Where would you allow them, and where would you discourage them?
- **Q14.17.2:** How would you measure whether they are helping?

---

## 15. Bounded-Context Integration

**Q15.1 [S]** What is synchronous API integration, and what is asynchronous event integration?

**Q15.2 [S]** What is translation at context boundaries, and why does it matter?

**Q15.3 [S]** What is contract ownership, and what is versioning?

**Q15.4 [S]** How do you avoid shared domain models, and what problems do they cause?

**Q15.5 [S]** How would you handle partial failure, and what would you design?

**Q15.6 [S] (Scenario)** Two services share the same domain assembly to avoid duplication.

- **Q15.6.1:** What coupling and deployment problems can result?
- **Q15.6.2:** What would you change?

**Q15.7 [S] (Scenario)** An integration event schema must change while old consumers remain deployed.

- **Q15.7.1:** How would you evolve the contract?
- **Q15.7.2:** How would you test the compatibility across versions?

**Q15.8 [S] (Scenario)** A vendor model leaks into the core domain and changes frequently.

- **Q15.8.1:** Where would you place translation and compatibility logic?
- **Q15.8.2:** What would you change?

**Q15.9 [L] (Scenario)** You are designing bounded-context integration for a platform.

- **Q15.9.1:** How would you choose between synchronous and asynchronous integration for each boundary?
- **Q15.9.2:** How would you keep the contracts stable?

**Q15.10 [A] (Scenario)** You are governing contracts across bounded contexts.

- **Q15.10.1:** What governance would you put in place?
- **Q15.10.2:** How would you detect and handle drift?

---

## 16. Distributed Invariants & Consistency Architecture

**Q16.1 [S]** How would you decide which invariants require immediate consistency, and what factors matter?

**Q16.2 [S]** How would you redesign impossible cross-service transactions, and what alternatives exist?

**Q16.3 [S]** What is a reservation model, a confirmation model, and a compensation model?

**Q16.4 [S] (Scenario)** A business requests zero duplicate processing, zero lost events, and immediate global consistency.

- **Q16.4.1:** How would you explain and design for the real guarantees available?
- **Q16.4.2:** What would you propose instead?

**Q16.5 [S]** What is a local ACID transaction, and what can it cover?

**Q16.6 [S]** What is an Outbox, and what is an idempotent consumer?

**Q16.7 [S]** What is a Saga, and what is compensation?

**Q16.8 [S]** What is business acceptance of eventual consistency, and how would you explain it?

**Q16.9 [L] (Scenario)** You are designing distributed invariants for a system that spans multiple services.

- **Q16.9.1:** How would you decide which invariants require immediate consistency?
- **Q16.9.2:** How would you design for the invariants that can be eventually consistent?

**Q16.10 [A] (Scenario)** You are governing consistency across an enterprise.

- **Q16.10.1:** What policies would you set?
- **Q16.10.2:** How would you measure effectiveness?

---

## 17. EF Core Persistence for DDD

**Q17.1 [S]** What is persistence ignorance, and how practical is it?

**Q17.2 [S]** How would you map private fields and constructors, and what would you do?

**Q17.3 [S]** How would you map Value Objects as owned or complex types, and what are the trade-offs?

**Q17.4 [S]** How would you map Aggregates with navigation control, and what would you configure?

**Q17.5 [S]** How does `DbContext` act as Unit of Work, and what does it provide?

**Q17.6 [S]** What are Repository abstraction trade-offs with EF Core, and when would you use one?

**Q17.7 [S] (Scenario)** EF Core materializes an entity in a state its public API would never allow.

- **Q17.7.1:** How would you protect invariants without preventing persistence?
- **Q17.7.2:** What would you change?

**Q17.8 [S] (Scenario)** Loading one Aggregate produces hundreds of SQL queries.

- **Q17.8.1:** How would you diagnose its boundary and EF Core mapping?
- **Q17.8.2:** What would you change?

**Q17.9 [S]** How would you handle N+1 queries, and what would you change?

**Q17.10 [L] (Scenario)** You are designing EF Core persistence for a rich domain model.

- **Q17.10.1:** How would you structure mapping, tracking, and loading?
- **Q17.10.2:** How would you keep the domain model testable?

**Q17.11 [A] (Scenario)** You are balancing domain purity with EF Core constraints across a platform.

- **Q17.11.1:** Where would you accept compromises, and where would you not?
- **Q17.11.2:** How would you communicate those trade-offs to teams?

---

## 18. Testing DDD Applications

**Q18.1 [S]** How would you test Aggregate invariants, and what would you verify?

**Q18.2 [S]** How would you test Value Object equality, and what would you check?

**Q18.3 [S]** How would you test an Aggregate without infrastructure, and what would you mock?

**Q18.4 [S]** How would you test an Application layer with persistence boundaries, and what would you verify?

**Q18.5 [S]** How would you test Domain Events, and what would you assert?

**Q18.6 [S]** What is the difference between a domain behavior test and an integration test, and when would you use each?

**Q18.7 [S]** What is the difference between a domain behavior test and an integration test, and when would you use each?

**Q18.8 [L] (Scenario)** You are designing a testing strategy for a DDD application.

- **Q18.8.1:** What would you test at each level?
- **Q18.8.2:** How would you keep the tests fast and stable?

**Q18.9 [A] (Scenario)** You are governing testing across a DDD codebase.

- **Q18.9.1:** What would you require, and what would you recommend?
- **Q18.9.2:** How would you measure quality outcomes?

---

## 19. Performance & Persistence Optimization

**Q19.1 [S]** What is an N+1 query, and how would you detect it?

**Q19.2 [S]** What is accidental graph loading, and how would you prevent it?

**Q19.3 [S]** What is command-side optimization, and what is query-side optimization?

**Q19.4 [S]** What is projection-based reads, and when would you use them?

**Q19.5 [S]** What is EF Core tracking, and how does it affect performance?

**Q19.6 [S]** What is transaction scope, and how would you manage it?

**Q19.7 [S]** What is chatty Aggregate persistence, and how would you avoid it?

**Q19.8 [S] (Scenario)** Loading one Aggregate produces hundreds of SQL queries.

- **Q19.8.1:** How would you diagnose its boundary and EF Core mapping?
- **Q19.8.2:** What would you change?

**Q19.9 [L] (Scenario)** You are optimizing a DDD application that has performance issues.

- **Q19.9.1:** How would you decide between changing the model and changing persistence?
- **Q19.9.2:** How would you measure improvement?

**Q19.10 [A] (Scenario)** You are governing performance across a DDD platform.

- **Q19.10.1:** What would you standardize, and what would you leave local?
- **Q19.10.2:** How would you detect regressions?

---

## 20. Security & Tenancy Boundaries

**Q20.1 [S]** What is authorization policy, and what is a business invariant, and how do they differ?

**Q20.2 [S]** How is tenant ownership a domain boundary, and how would you enforce it?

**Q20.3 [S]** How would you prevent state changes outside Aggregate rules?

**Q20.4 [S] (Scenario)** Authorization rules differ by bounded context and include business state.

- **Q20.4.1:** Which checks belong at the edge, application layer, and domain model?
- **Q20.4.2:** How would you design the split?

**Q20.5 [S]** Where should authentication live, and why outside the domain model?

**Q20.6 [S]** Where should authorization happen, and at application and domain boundaries?

**Q20.7 [S]** How would you enforce tenant data ownership, and what would you implement?

**Q20.8 [S]** What are auditable domain decisions, and how would you log them?

**Q20.9 [L] (Scenario)** You are designing security and tenancy boundaries for a DDD system.

- **Q20.9.1:** How would you enforce tenant isolation across bounded contexts?
- **Q20.9.2:** How would you keep the domain model testable while enforcing security?

**Q20.10 [A] (Scenario)** You are governing security across an enterprise DDD platform.

- **Q20.10.1:** What would you standardize?
- **Q20.10.2:** How would you measure compliance?

---

## 21. Collaborative Discovery & Event Storming

**Q21.1 [S]** How would you collaborate with domain experts, and what would you do?

**Q21.2 [S]** What is Event Storming, and how would you run a session?

**Q21.3 [S]** What are commands, events, policies, and hotspots in an Event Storming session?

**Q21.4 [S]** How would you model uncertainty explicitly, and why does it matter?

**Q21.5 [S]** What is a session charter, and how would you write one?

**Q21.6 [S]** How would you focus a session on risk and edge cases, and what would you explore?

**Q21.7 [L] (Scenario)** You are leading a domain discovery effort for a complex system.

- **Q21.7.1:** How would you structure the discovery work?
- **Q21.7.2:** How would you validate the results before committing to a design?

**Q21.8 [A] (Scenario)** You are scaling domain discovery across an organization.

- **Q21.8.1:** What practices would you standardize?
- **Q21.8.2:** How would you keep the discovered language consistent across teams?

---

## 22. Legacy Modernization & Boundary Evolution

**Q22.1 [S]** How would you identify implicit domain boundaries in a legacy system, and what would you look for?

**Q22.2 [S]** What are characterization tests, and when would you use them?

**Q22.3 [S]** What is an Anti-Corruption Layer around a legacy model, and how would you implement it?

**Q22.4 [S]** What is incremental extraction into modules, and how would you sequence it?

**Q22.5 [S]** What is a Strangler migration, and when would you use it?

**Q22.6 [S] (Scenario)** A legacy monolith has one shared database and unclear domain boundaries.

- **Q22.6.1:** What migration sequence would you choose?
- **Q22.6.2:** What would you do first?

**Q22.7 [S]** How would you identify implicit domain boundaries in a legacy system, and what would you look for?

**Q22.8 [L] (Scenario)** You are modernizing a legacy system using DDD.

- **Q22.8.1:** How would you sequence the work without stopping delivery?
- **Q22.8.2:** How would you measure progress?

**Q22.9 [A] (Scenario)** You are governing modernization across an enterprise.

- **Q22.9.1:** What standards would you set?
- **Q22.9.2:** How would you handle teams that cannot move at the same pace?

---

## 23. Core-Domain Strategy & Investment

**Q23.1 [S]** How would you identify differentiating business capability, and what would you look for?

**Q23.2 [S]** How would you concentrate design effort on the core domain, and what would you deprioritize?

**Q23.3 [S]** How would you buy or simplify generic subdomains, and what would you consider?

**Q23.4 [S] (Scenario)** A legacy monolith has one shared database and unclear domain boundaries.

- **Q23.4.1:** What migration sequence would you choose?

**Q23.5 [L] (Scenario)** You are designing a core-domain strategy.

- **Q23.5.1:** How would you decide where to invest modeling effort?
- **Q23.5.2:** How would you communicate the strategy to the business?

**Q23.6 [A] (Scenario)** You are governing core-domain investment across an enterprise.

- **Q23.6.1:** How would you measure return on modeling investment?
- **Q23.6.2:** How would you prevent every team from claiming to own a core domain?

---

## 24. Enterprise Architecture, Data Ownership & Deployment Boundaries

**Q24.1 [S]** What is an enterprise Context Map, and how would you create one?

**Q24.2 [S]** What is bounded-context ownership by teams, and how would you assign it?

**Q24.3 [S]** What is Conway's Law, and how does it relate to boundaries?

**Q24.4 [S]** What is governance of shared language, and what is contract governance?

**Q24.5 [S] (Scenario)** Multiple teams modify a shared `Customer` library and block one another.

- **Q24.5.1:** How would you use context mapping and ownership to reduce coupling?
- **Q24.5.2:** What would you change first?

**Q24.6 [S]** What is the difference between a bounded context and a deployable service, and how would you decide?

**Q24.7 [S]** What is a modular monolith, and what is a microservice, and what are the trade-offs?

**Q24.8 [S]** What is independent deployment, and what is operational cost?

**Q24.9 [S]** What is a distributed monolith, and how would you avoid it?

**Q24.10 [S] (Scenario)** A company wants one microservice per bounded context.

- **Q24.10.1:** What evidence would you require before making each context independently deployable?
- **Q24.10.2:** What would you recommend?

**Q24.11 [S]** What is database ownership per bounded context, and why does it matter?

**Q24.12 [S]** How would you handle cross-context reporting, and what would you build?

**Q24.13 [S]** What is data duplication, and what is eventual consistency?

**Q24.14 [S]** How would you avoid cross-service table access, and what would you do instead?

**Q24.15 [S] (Scenario)** A reporting screen joins data from five bounded contexts.

- **Q24.15.1:** Should it call every service synchronously, share a database, or build a read model?
- **Q24.15.2:** What would you choose?

**Q24.16 [L] (Scenario)** You are designing a strategic architecture across an enterprise.

- **Q24.16.1:** How would you map contexts, assign ownership, and govern contracts?
- **Q24.16.2:** How would you sequence adoption?

**Q24.17 [L] (Scenario)** You are deciding deployment boundaries for a platform.

- **Q24.17.1:** What evidence would justify a microservice?
- **Q24.17.2:** What evidence would justify a modular monolith?

**Q24.18 [L] (Scenario)** You are designing data ownership across bounded contexts.

- **Q24.18.1:** How would you handle cross-context reads and reporting?
- **Q24.18.2:** How would you manage data lifecycle and deletion?

**Q24.19 [A] (Scenario)** You are governing strategic architecture across an enterprise.

- **Q24.19.1:** What governance would you put in place?
- **Q24.19.2:** How would you measure effectiveness?

**Q24.20 [A] (Scenario)** You are governing deployment architecture across an enterprise.

- **Q24.20.1:** What would you standardize, and what would you leave local?
- **Q24.20.2:** How would you handle teams with very different operational capabilities?

---

## 25. Evolution & Governance

**Q25.1 [S]** What is an Architecture Decision Record, and why is it important?

**Q25.2 [S]** What is a boundary test, and what is a dependency test?

**Q25.3 [S]** What is contract testing in CI, and how would you implement it?

**Q25.4 [S]** What is an incremental modernization roadmap, and how would you create one?

**Q25.5 [S]** How would you measure whether DDD reduces change cost, and what metrics would you use?

**Q25.6 [S] (Scenario)** Teams use DDD terminology but still organize code by controllers, services, and repositories across the entire system.

- **Q25.6.1:** What would you change first?
- **Q25.6.2:** How would you sequence the change?

**Q25.7 [S]** What is model usefulness over pattern compliance, and why does it matter?

**Q25.8 [S]** What is a behavior-rich model without artificial complexity, and how would you achieve it?

**Q25.9 [S]** How would you recognize accidental complexity, and what would you simplify?

**Q25.10 [S]** When would you choose transaction scripts over a rich domain model, and what factors matter?

**Q25.11 [L] (Scenario)** You are ensuring domain model quality across a codebase.

- **Q25.11.1:** How would you evaluate quality?
- **Q25.11.2:** How would you intervene when quality degrades?

**Q25.12 [L] (Scenario)** You are governing DDD evolution across an organization.

- **Q25.12.1:** What governance would you put in place?
- **Q25.12.2:** How would you handle teams that resist?

**Q25.13 [A] (Scenario)** You are measuring whether DDD is succeeding across an enterprise.

- **Q25.13.1:** What outcomes would you measure?
- **Q25.13.2:** How would you avoid vanity metrics?

---

## 26. Code Reading & Debugging

For each snippet: state what the code does, identify what is wrong or risky, and propose the fix.

**Q26.1 [S] (Code)** What is wrong with this model?

```csharp
public class Order
{
    public Guid Id { get; set; }
    public List<OrderLine> Lines { get; set; }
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

- **Q26.1.1:** Where should the behavior live?

**Q26.2 [S] (Code)** What is wrong with this design?

```csharp
public class Customer
{
    public string Name { get; set; }
    public string Email { get; set; }
    public CustomerStatus Status { get; set; }
}
```

- **Q26.2.1:** What invariants are unprotected?

**Q26.3 [S] (Code)** What is wrong with this model?

```csharp
public class Order
{
    public string Currency { get; set; }
    public decimal Amount { get; set; }
}
```

- **Q26.3.1:** What primitive obsession does it represent?

**Q26.4 [S] (Code)** What is wrong with this Value Object?

```csharp
public class Money
{
    public decimal Amount { get; set; }
    public string Currency { get; set; }
}
```

- **Q26.4.1:** How would you make it a proper Value Object?

**Q26.5 [S] (Code)** What is wrong with this Aggregate?

```csharp
public class Order
{
    public List<OrderLine> Lines { get; set; }
    public List<Payment> Payments { get; set; }
    public List<Shipment> Shipments { get; set; }
    public Customer Customer { get; set; }
    public List<Discount> Discounts { get; set; }
    // 50+ properties and methods
}
```

- **Q26.5.1:** What concepts should be separate?

**Q26.6 [S] (Code)** What is wrong with this reference?

```csharp
public class Order
{
    public Customer Customer { get; set; }
}
```

- **Q26.6.1:** What problem does a direct reference create?

**Q26.7 [S] (Code)** What is wrong with this repository?

```csharp
public interface IOrderLineRepository
{
    Task<OrderLine> GetByIdAsync(Guid id);
    Task AddAsync(OrderLine line);
}
```

- **Q26.7.1:** What is the correct level of abstraction?

**Q26.8 [S] (Code)** What is wrong with this event dispatch?

```csharp
public async Task Handle(CreateOrderCommand command)
{
    var order = new Order(command.Items);
    _eventDispatcher.Dispatch(order.DomainEvents);
    await _repository.SaveAsync(order);
}
```

- **Q26.8.1:** What failure does this create?

**Q26.9 [S] (Code)** What is wrong with this placement of business rules?

```csharp
[HttpPost]
public IActionResult PlaceOrder(OrderRequest request)
{
    if (request.Total > 10000)
        return BadRequest("Order exceeds limit");
    // ...
}
```

- **Q26.9.1:** Where should the rule live?

**Q26.10 [S] (Code)** What is wrong with this abstraction?

```csharp
public interface IRepository<T>
{
    IQueryable<T> Query();
    Task<T> GetByIdAsync(Guid id);
    Task AddAsync(T entity);
    Task UpdateAsync(T entity);
    Task DeleteAsync(T entity);
}
```

- **Q26.10.1:** What leaks through the interface?

**Q26.11 [S] (Code)** What invariant is unprotected?

```csharp
public class Account
{
    public decimal Balance { get; set; }
    public void Withdraw(decimal amount)
    {
        Balance -= amount;
    }
}
```

- **Q26.11.1:** What rule is missing?

**Q26.12 [S] (Code)** What problem does this pattern introduce?

```csharp
public class Order
{
    public void Submit()
    {
        Status = OrderStatus.Submitted;
        DomainEvents.Add(new OrderSubmittedEvent(this));
    }
}
```

- **Q26.12.1:** When could this be problematic?

**Q26.13 [S] (Code)** What is wrong with this construction?

```csharp
var order = new Order();
order.Id = Guid.NewGuid();
order.Status = OrderStatus.Draft;
order.Lines = new List<OrderLine>();
```

- **Q26.13.1:** What would you do instead?

**Q26.14 [S] (Code)** What is wrong with this transaction?

```csharp
public async Task Handle(PlaceOrderCommand command)
{
    using var transaction = await _db.Database.BeginTransactionAsync();
    var order = new Order(command.Items);
    await _orderRepository.SaveAsync(order);
    await _inventoryService.ReserveAsync(command.Items);
    await transaction.CommitAsync();
}
```

- **Q26.14.1:** What consistency and coupling issues does it introduce?

**Q26.15 [S] (Code)** What is missing here?

```csharp
public async Task Handle(PaymentReceivedEvent evt)
{
    var order = await _repository.GetByIdAsync(evt.OrderId);
    order.MarkAsPaid();
    await _repository.SaveAsync(order);
}
```

- **Q26.15.1:** What failure path is unprotected?

**Q26.16 [S] (Code)** What is wrong with this shared model?

```csharp
// Shared project referenced by all bounded contexts
public class Customer
{
    public Guid Id { get; set; }
    public string Name { get; set; }
    public string Email { get; set; }
    public Address BillingAddress { get; set; }
    public Address ShippingAddress { get; set; }
    public CustomerType Type { get; set; }
    public List<Order> Orders { get; set; }
}
```

- **Q26.16.1:** What coupling does it create?

**Q26.17 [S] (Code)** What is wrong with this Aggregate during a flash sale?

```csharp
public class Inventory
{
    public Guid ProductId { get; set; }
    public int Available { get; set; }
    public void Reserve(int quantity)
    {
        if (Available < quantity) throw new InvalidOperationException();
        Available -= quantity;
    }
}
```

- **Q26.17.1:** What problem occurs under high contention?

**Q26.18 [S] (Code)** What is wrong with this record?

```csharp
public record Address
{
    public string Street { get; set; }
    public string City { get; set; }
}
```

- **Q26.18.1:** What property of a Value Object does it violate?

**Q26.19 [S] (Code)** What is wrong with this Domain Service?

```csharp
public class OrderService
{
    public async Task PlaceOrderAsync(OrderRequest request)
    {
        // validate
        // calculate discount
        // save to database
        // send email
        // call payment gateway
        // update inventory
    }
}
```

- **Q26.19.1:** What responsibilities should be separated?

**Q26.20 [S] (Code)** What is wrong with this integration event?

```csharp
public class OrderPlacedIntegrationEvent
{
    public Order Order { get; set; }
}
```

- **Q26.20.1:** What coupling does it introduce?

---

## 27. Scenario-Based Interviews

Long-form scenarios for a 20–40 minute interview conversation. Each opens with a realistic situation; follow-ups explore diagnosis, trade-offs, and prevention.

**Q27.1 [S] (Scenario)** A codebase has entities with only getters and setters, and all logic in services.

*Short alternative (optional):* "Tell me how you've handled an anemic domain model."

- **Q27.1.1:** How would you diagnose?
- **Q27.1.2:** What would you change, and how would you migrate?

**Q27.2 [S] (Scenario)** An Aggregate has hundreds of properties and methods.

- **Q27.2.1:** How would you identify boundaries?
- **Q27.2.2:** What would you split?
- **Q27.2.3:** How would you maintain consistency after the split?

**Q27.3 [S] (Scenario)** A payment event is processed twice in production.

- **Q27.3.1:** How would you investigate?
- **Q27.3.2:** What would you fix?
- **Q27.3.3:** How would you prevent recurrence?

**Q27.4 [S] (Scenario)** A long-running process remains in progress indefinitely.

- **Q27.4.1:** How would you diagnose?
- **Q27.4.2:** What would you add?
- **Q27.4.3:** How would you recover?

**Q27.5 [S] (Scenario)** Multiple services access the same database tables.

- **Q27.5.1:** How would you untangle the coupling?
- **Q27.5.2:** What would you change?
- **Q27.5.3:** How would you migrate without downtime?

**Q27.6 [S] (Scenario)** A monolith must be decomposed into bounded contexts.

- **Q27.6.1:** How would you identify boundaries?
- **Q27.6.2:** What would you migrate first?
- **Q27.6.3:** How would you validate the migration?

**Q27.7 [S] (Scenario)** An event change breaks downstream consumers.

- **Q27.7.1:** How would you detect the break?
- **Q27.7.2:** What would you change?
- **Q27.7.3:** How would you prevent recurrence?

**Q27.8 [S] (Scenario)** Aggregate loading causes performance issues under load.

- **Q27.8.1:** How would you diagnose?
- **Q27.8.2:** What would you optimize?
- **Q27.8.3:** How would you redesign if optimization is insufficient?

**Q27.9 [S] (Scenario)** A business rule is violated in production.

- **Q27.9.1:** How would you investigate?
- **Q27.9.2:** What would you fix?
- **Q27.9.3:** How would you prevent recurrence?

**Q27.10 [S] (Scenario)** A report needs data from multiple bounded contexts.

- **Q27.10.1:** How would you design it?
- **Q27.10.2:** What would you build?
- **Q27.10.3:** How would you keep it consistent?

**Q27.11 [S] (Scenario)** An enterprise has many overlapping models.

- **Q27.11.1:** How would you map them?
- **Q27.11.2:** What relationships exist?
- **Q27.11.3:** How would you govern them?

**Q27.12 [S] (Scenario)** A vendor API changes frequently and threatens the core domain.

- **Q27.12.1:** How would you protect the core domain?
- **Q27.12.2:** What would you build?
- **Q27.12.3:** How would you test it?

**Q27.13 [S] (Scenario)** A regulated system needs complete history of every change.

- **Q27.13.1:** How would you design it?
- **Q27.13.2:** Would you use Event Sourcing?
- **Q27.13.3:** What would you choose, and why?

**Q27.14 [S] (Scenario)** A team wants to extract a service from a monolith.

- **Q27.14.1:** What evidence would you require?
- **Q27.14.2:** What would you consider?
- **Q27.14.3:** How would you sequence it?

**Q27.15 [S] (Scenario)** A team wants to adopt DDD but is unsure where to start.

- **Q27.15.1:** How would you introduce it?
- **Q27.15.2:** What would you do first?
- **Q27.15.3:** How would you measure success?

**Q27.16 [S] (Scenario)** The business changes and the domain model must evolve.

- **Q27.16.1:** How would you identify the changes required?
- **Q27.16.2:** What would you refactor?
- **Q27.16.3:** How would you maintain compatibility?

**Q27.17 [L] (Scenario)** A company wants one microservice per bounded context.

- **Q27.17.1:** What evidence would you require before making each context independently deployable?
- **Q27.17.2:** What would you recommend?
- **Q27.17.3:** How would you sequence the extraction if it is justified?

**Q27.18 [L] (Scenario)** A legacy monolith has one shared database and unclear domain boundaries.

- **Q27.18.1:** What migration sequence would you choose?
- **Q27.18.2:** What would you do first?
- **Q27.18.3:** How would you keep the system shippable throughout?

**Q27.19 [L] (Scenario)** Multiple teams modify a shared `Customer` library and block one another.

- **Q27.19.1:** How would you use context mapping and ownership to reduce coupling?
- **Q27.19.2:** What would you change?
- **Q27.19.3:** How would you measure whether the coupling has been reduced?

**Q27.20 [L] (Scenario)** A business requests zero duplicate processing, zero lost events, and immediate global consistency.

- **Q27.20.1:** How would you explain the real guarantees available?
- **Q27.20.2:** What would you design instead?
- **Q27.20.3:** How would you communicate the trade-offs?

**Q27.21 [L] (Scenario)** A core workflow needs complete audit history.

- **Q27.21.1:** How would you choose among audit records, Domain Events, and Event Sourcing?
- **Q27.21.2:** What would you recommend?
- **Q27.21.3:** How would you handle schema evolution over years?

**Q27.22 [L] (Scenario)** A bounded context has only straightforward CRUD behavior, but a team wants a rich domain model.

- **Q27.22.1:** Would you use a rich domain model there?
- **Q27.22.2:** What would you recommend, and why?

**Q27.23 [L] (Scenario)** Teams use DDD terminology but still organize code by controllers, services, and repositories across the entire system.

- **Q27.23.1:** What would you change first?
- **Q27.23.2:** How would you sequence the change?
- **Q27.23.3:** How would you measure whether the change is happening?

**Q27.24 [L] (Scenario)** Authorization rules differ by bounded context and include business state.

- **Q27.24.1:** Which checks belong at the edge, application layer, and domain model?
- **Q27.24.2:** How would you design the split?
- **Q27.24.3:** How would you keep the checks consistent?

**Q27.25 [A] (Scenario)** You are designing a strategic architecture across an enterprise with many teams, legacy systems, and regulatory obligations.

- **Q27.25.1:** How would you map contexts, assign ownership, and govern contracts?
- **Q27.25.2:** How would you sequence adoption?
- **Q27.25.3:** How would you handle regulated systems with stricter requirements?
- **Q27.25.4:** How would you measure whether the architecture is succeeding?

---

*End of question bank.*