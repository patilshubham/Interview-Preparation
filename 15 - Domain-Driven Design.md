# Domain-Driven Design (DDD) — Complete Interview Questions

Practical questions only. No repetition. Levels: **J** Junior · **M** Mid · **S** Senior · **L** Lead · **A** Architect. Follow-ups indented where they naturally occur in a real interview.

---

## 1. Prerequisites & OOP Foundations

- **(J)** What is encapsulation?
  - Why does it matter for domain modeling?
- **(J)** What is composition?
  - How does it differ from inheritance?
- **(J)** What is an interface?
  - When would you use one?
- **(M)** What is dependency inversion?
  - How does it relate to domain modeling?
- **(M)** What is a C# record?
  - How does value equality work?
- **(M)** What is a value type?
  - What is a reference type?
  - How does equality differ?
- **(S)** What is SOLID?
  - How does each principle apply to domain design?
- **(S)** What is the difference between atomicity and consistency?
  - How does isolation affect concurrency?
- **(L)** How would you explain the relationship between OOP and DDD to a junior developer?
  - What misconceptions would you correct?

---

## 2. Purpose & Scope of DDD

- **(J)** What is Domain-Driven Design?
  - What problem does it solve?
- **(J)** Why is DDD useful for complex business domains?
  - What does it align?
- **(M)** When does DDD add value?
  - When is CRUD sufficient?
- **(M)** What is a domain?
  - What is a subdomain?
- **(S)** What are core, supporting, and generic subdomains?
  - How would you identify each?
- **(S)** A simple administration screen uses aggregates, repositories, factories, specifications, and domain events.
  - What would you remove?
- **(S)** A bounded context has only straightforward CRUD behavior.
  - Would you use a rich domain model there?
- **(L)** How would you decide whether DDD is appropriate for a project?
  - What factors matter?
- **(A)** How would you introduce DDD into an organization without over-engineering?

---

## 3. Domain Knowledge & Ubiquitous Language

- **(J)** What is domain knowledge?
  - Why does it matter?
- **(J)** What is Ubiquitous Language?
  - Who shares it?
- **(M)** How is Ubiquitous Language reflected in code?
  - In tests?
- **(M)** What are business rules?
  - What are invariants?
- **(S)** How would you resolve ambiguous or conflicting terms?
  - What would you do?
- **(S)** Sales and Support use the word `Customer` differently.
  - Should they share one model, and how would you define the boundary?
- **(S)** How would you discover the Ubiquitous Language?
  - What techniques would you use?
- **(L)** How would you maintain a Ubiquitous Language across teams?
  - What governance would you apply?
- **(A)** How would you handle language evolution as the business changes?

---

## 4. Domain Model

- **(J)** What is a domain model?
  - What does it contain?
- **(M)** Why is behavior more important than data in a domain model?
  - What happens when the model is data-only?
- **(M)** What is a valid state?
  - What is a controlled state transition?
- **(S)** How does a domain model evolve as understanding improves?
  - What would you refactor?
- **(S)** A domain service contains most business logic while entities expose only getters and setters.
  - How would you decide whether the model is anemic?
- **(S)** What is an anemic domain model?
  - Is it always wrong?
- **(L)** How would you improve a domain model?
  - What would you look for first?
- **(A)** How would you balance domain model richness against simplicity?

---

## 5. Bounded Context

- **(J)** What is a Bounded Context?
  - Why is it important?
- **(M)** What is an explicit model boundary?
  - Why does it matter?
- **(M)** How can one term have different meanings in different contexts?
  - Give an example.
- **(S)** Who owns a model and its data?
  - How would you enforce ownership?
- **(S)** How would you discover a Bounded Context?
  - What would you look for?
- **(S)** What is the difference between a subdomain and a Bounded Context?
  - How do they relate?
- **(S)** A team creates one aggregate per database table.
  - What questions would you ask to find the real consistency boundaries?
- **(L)** How would you design Bounded Context boundaries?
  - What factors matter?
- **(A)** How would you evolve Bounded Contexts over time?

---

## 6. Entity

- **(J)** What is an Entity?
  - What is identity?
- **(M)** How does an Entity have a lifecycle?
  - What does that mean?
- **(M)** What is equality by identity?
  - How does it differ from value equality?
- **(S)** How does an Entity protect invariants?
  - What would you encapsulate?
- **(S)** What is stable identity?
  - How would you generate it?
- **(S)** How would you design a Factory method for valid construction?
  - What would you validate?
- **(L)** How would you design an Entity's lifecycle?
  - What states would you model?
- **(A)** How would you handle identity across systems?

---

## 7. Value Object

- **(J)** What is a Value Object?
  - What is equality by value?
- **(M)** Why should Value Objects be immutable?
  - How would you enforce immutability?
- **(M)** What is validation at creation?
  - Why does it matter?
- **(S)** What is primitive obsession?
  - How would you replace it with Value Objects?
- **(S)** How would you model `Money` in C#?
  - What would you consider for currency, rounding, equality, and validation?
- **(S)** When would you use a C# record for a Value Object?
  - When would you use a class or struct?
- **(S)** A `Money` type is represented by decimal values throughout the codebase.
  - How would you model currency, rounding, equality, and validation?
- **(S)** What is defensive copying?
  - When is it needed?
- **(L)** How would you design a Value Object library?
  - What principles would you follow?
- **(A)** How would you govern Value Object usage across a codebase?

---

## 8. Aggregate & Aggregate Root

- **(J)** What is an Aggregate?
  - What is an Aggregate Root?
- **(M)** What is a consistency boundary?
  - Why does it matter?
- **(M)** Why is the Aggregate Root the entry point for state changes?
  - What happens if you bypass it?
- **(S)** How are invariants enforced inside an aggregate?
  - What would you check?
- **(S)** Why should aggregates reference other aggregates by identity?
  - What problems does direct reference cause?
- **(S)** An `Order` contains lines, discounts, payment status, shipment state, and customer details.
  - Which concepts belong in the aggregate, and which should be separate?
- **(S)** A business rule spans two candidate aggregate roots.
  - Would you merge them, use eventual consistency, or redesign the invariant?
- **(S)** A team creates one aggregate per database table.
  - What questions would you ask to find the real consistency boundaries?
- **(S)** What is a God aggregate?
  - How would you recognize and fix one?
- **(S)** How would you split an oversized aggregate?
  - What would you consider?
- **(L)** How would you design aggregate boundaries?
  - What trade-offs exist?
- **(A)** How would you balance invariants against transaction size and contention?

---

## 9. Domain Service

- **(J)** What is a Domain Service?
  - When would you use one?
- **(M)** When does domain behavior not naturally belong to one entity or value object?
  - Give an example.
- **(S)** What is the difference between a Domain Service and an Entity behavior?
  - How would you decide?
- **(S)** What is the difference between a Domain Service and an Application Service?
  - Where should business decisions live?
- **(S)** A business rule requires data from an external credit service before an order can be approved.
  - Where should the rule and external call live?
- **(S)** What is a Policy?
  - What is a Specification?
- **(L)** How would you design a Domain Service?
  - What responsibilities would it have?
- **(A)** How would you govern Domain Service usage?

---

## 10. Repository

- **(J)** What is a Repository?
  - What does it provide?
- **(M)** Why should repositories provide collection-like access to aggregate roots?
  - What does that mean?
- **(S)** What is persistence abstraction?
  - Why is it important?
- **(S)** Should you have a Repository per aggregate root?
  - Why or why not?
- **(S)** What is a generic repository?
  - What are its limitations?
- **(S)** Is a repository abstraction always necessary when using EF Core?
  - What are the trade-offs?
- **(S)** How does `DbContext` relate to Repository and Unit of Work patterns?
  - What would you use?
- **(S)** What is a query need outside aggregate repositories?
  - How would you address it?
- **(S)** A repository returns partially initialized aggregates for performance.
  - What correctness risks does this create, and what alternatives would you consider?
- **(L)** How would you design a persistence architecture?
  - What would you abstract?
- **(A)** How would you govern repository usage across a platform?

---

## 11. Domain Event

- **(J)** What is a Domain Event?
  - What does it represent?
- **(M)** Why use past-tense domain language?
  - What does it communicate?
- **(M)** What is a meaningful fact?
  - How would you identify one?
- **(S)** What is an in-process domain event?
  - What is a cross-boundary integration event?
  - How do they differ?
- **(S)** What are side effects outside aggregates?
  - How would you handle them?
- **(S)** The database transaction commits, but the integration event is never published.
  - How would you close the failure window?
- **(S)** A domain event handler changes another aggregate inside the original transaction and creates deadlocks.
  - What would you reconsider?
- **(S)** Domain Events used as hidden control flow.
  - What problems does this cause?
- **(L)** How would you design a domain event architecture?
- **(A)** How would you evolve event schemas across bounded contexts?

---

## 12. Application, Domain & Infrastructure Responsibilities

- **(J)** What is the Application layer?
  - What is the Domain layer?
  - What is the Infrastructure layer?
- **(M)** What is use-case orchestration?
  - Where does it live?
- **(M)** What are transaction boundaries?
  - Where should they be?
- **(S)** How would you call external systems through abstractions?
  - What would you abstract?
- **(S)** How would you keep business decisions in the domain model?
  - What would you avoid in the application layer?
- **(S)** A team puts business rules in controllers.
  - What would you change?
- **(L)** How would you design layer responsibilities?
  - What dependencies are allowed?
- **(A)** How would you enforce layer boundaries across a codebase?

---

## 13. Strategic Design

- **(M)** What is the problem space?
  - What is the solution space?
- **(M)** How do you discover boundaries through language?
  - Through business capability?
- **(S)** What is a Context Map?
  - How would you create one?
- **(S)** What is an upstream relationship?
  - What is a downstream relationship?
- **(S)** What is an Anti-Corruption Layer?
  - When would you use one?
- **(S)** What is a Shared Kernel?
  - What are the trade-offs?
- **(S)** What is a Published Language?
  - What is an Open Host Service?
- **(S)** A vendor model leaks into the core domain and changes frequently.
  - Where would you place translation and compatibility logic?
- **(L)** How would you design a strategic architecture?
  - What would you consider?
- **(A)** How would you govern strategic design across an enterprise?

---

## 14. Entity Design

- **(S)** What is stable identity?
  - How would you generate it?
- **(S)** What is encapsulated state change?
  - How would you enforce it?
- **(S)** What is a Factory method?
  - What would it validate?
- **(S)** What is a lifecycle transition?
  - How would you model it?
- **(S)** How would you prevent invalid state?
  - What would you check?
- **(S)** A domain service contains most business logic while entities expose only getters and setters.
  - How would you decide whether the model is anemic?
- **(L)** How would you design an Entity?
  - What principles would you follow?
- **(A)** How would you govern Entity design across a codebase?

---

## 15. Value Object Design in C#

- **(S)** What is a record?
  - How does it provide structural equality?
- **(S)** What is immutability?
  - How would you enforce it?
- **(S)** What is defensive copying?
  - When is it needed?
- **(S)** What is Value Object validation?
  - Where would you validate?
- **(S)** When would you use a struct?
  - When would you use a class?
- **(S)** A `Money` type is represented by decimal values throughout the codebase.
  - How would you model currency, rounding, equality, and validation?
- **(L)** How would you design a Value Object?
  - What principles would you follow?
- **(A)** How would you govern Value Object design?

---

## 16. Aggregate Design

- **(S)** How do you choose the aggregate root?
  - What factors matter?
- **(S)** What are transactional invariants?
  - How would you enforce them?
- **(S)** Why should aggregates be small?
  - What happens if they are large?
- **(S)** How do you avoid direct modification of child entities?
  - What would you do instead?
- **(S)** Why should aggregates reference other aggregates by ID?
  - What problems does direct reference cause?
- **(S)** A large aggregate takes seconds to load for every command.
  - How would you decide whether to split it or optimize persistence?
- **(S)** Inventory becomes a highly contended aggregate during a flash sale.
  - How would you reduce contention without allowing overselling?
- **(S)** What is aggregate boundary trade-off?
  - How would you decide?
- **(L)** How would you design an aggregate?
  - What trade-offs exist?
- **(A)** How would you balance consistency, availability, and contention?

---

## 17. Domain Behavior

- **(S)** What is a rich domain model?
  - What is an anemic domain model?
- **(S)** What is the difference between a Domain Service and Entity behavior?
- **(S)** What is a Policy?
  - What is a Specification?
- **(S)** How would you reuse business rules?
  - What patterns would you use?
- **(S)** A rule spans two candidate aggregate roots.
  - Would you merge them, use eventual consistency, or redesign the invariant?
- **(S)** How would you recognize accidental complexity?
  - What would you simplify?
- **(L)** How would you design domain behavior?
  - What principles would you follow?
- **(A)** How would you govern domain behavior across a codebase?

---

## 18. Application Layer

- **(S)** What is use-case orchestration?
  - What does it coordinate?
- **(S)** How would you load and save aggregates?
  - What would you avoid?
- **(S)** Where should transaction boundaries be?
  - Why?
- **(S)** How would you call external systems through abstractions?
  - What would you abstract?
- **(S)** How would you keep business decisions in the domain model?
  - What would you avoid in the application layer?
- **(S)** A team puts business rules in controllers.
  - What would you change?
- **(S)** One request makes synchronous calls through six bounded contexts.
  - How would you redesign the interaction and failure handling?
- **(L)** How would you design an application layer?
  - What responsibilities would it have?
- **(A)** How would you govern application layer design?

---

## 19. Repository & Unit of Work

- **(S)** What is a Repository?
  - What is a Unit of Work?
- **(S)** Why should repositories operate on aggregate roots?
  - What happens if they don't?
- **(S)** What is a specific repository?
  - What is a generic repository?
- **(S)** What are query needs outside aggregate repositories?
  - How would you address them?
- **(S)** What is the Unit of Work responsibility?
  - How does `DbContext` relate?
- **(S)** Is a repository abstraction always necessary?
  - What are the trade-offs?
- **(S)** A repository returns partially initialized aggregates for performance.
  - What correctness risks does this create, and what alternatives would you consider?
- **(L)** How would you design persistence?
  - What would you abstract?
- **(A)** How would you govern persistence across a platform?

---

## 20. Domain Events & Integration Events

- **(S)** What is an in-process domain event?
  - What is a cross-boundary integration event?
- **(S)** What is the difference?
  - Why does it matter?
- **(S)** What are side effects outside aggregates?
  - How would you handle them?
- **(S)** The database transaction commits, but the integration event is never published.
  - How would you close the failure window?
- **(S)** What is an Outbox?
  - How would you implement it?
- **(S)** A message broker redelivers a payment event and the customer is charged twice.
  - How would you make processing safe?
- **(S)** An event handler fails after completing one of several side effects.
  - How would you design retries and compensation?
- **(L)** How would you design event-driven architecture?
- **(A)** How would you govern event contracts across a platform?

---

## 21. Persistence with EF Core

- **(S)** What is persistence ignorance?
  - How practical is it?
- **(S)** How would you map private fields and constructors?
  - What would you do?
- **(S)** How would you map Value Objects as owned or complex types?
  - What are the trade-offs?
- **(S)** How would you map aggregates with navigation control?
  - What would you configure?
- **(S)** How does `DbContext` act as Unit of Work?
  - What does it provide?
- **(S)** What are repository abstraction trade-offs with EF Core?
  - When would you use one?
- **(S)** EF Core materializes an entity in a state its public API would never allow.
  - How would you protect invariants without preventing persistence?
- **(S)** Loading one aggregate produces hundreds of SQL queries.
  - How would you diagnose its boundary and EF Core mapping?
- **(S)** How would you handle N+1 queries?
  - What would you change?
- **(L)** How would you design EF Core persistence for a domain model?
- **(A)** How would you balance domain purity with EF Core constraints?

---

## 22. Testing Domain Models

- **(S)** How would you test aggregate invariants?
  - What would you verify?
- **(S)** How would you test Value Object equality?
  - What would you check?
- **(S)** How would you test an aggregate without infrastructure?
  - What would you mock?
- **(S)** How would you test an application layer with persistence boundaries?
  - What would you verify?
- **(S)** How would you test domain events?
  - What would you assert?
- **(S)** What is the difference between a domain behavior test and an integration test?
  - When would you use each?
- **(L)** How would you design a testing strategy for a DDD application?
- **(A)** How would you govern testing across a DDD codebase?

---

## 23. Aggregate Boundary Trade-offs

- **(S)** What is the trade-off between invariants and transaction size?
  - How would you decide?
- **(S)** What is the trade-off between consistency and availability?
  - How would you decide?
- **(S)** What is contention?
  - How do hot aggregates cause it?
- **(S)** What are large aggregate loading costs?
  - How would you reduce them?
- **(S)** How would you split aggregates safely?
  - What would you consider?
- **(S)** A simple administration screen uses aggregates, repositories, factories, specifications, and domain events.
  - What would you remove?
- **(S)** Inventory becomes a highly contended aggregate during a flash sale.
  - How would you reduce contention without allowing overselling?
- **(L)** How would you design aggregate boundaries?
  - What trade-offs matter?
- **(A)** How would you govern aggregate design across a platform?

---

## 24. Consistency Across Aggregates

- **(S)** What is eventual consistency?
  - When is it acceptable?
- **(S)** What is optimistic concurrency?
  - How would you implement it?
- **(S)** What is a version token?
  - How would you use it?
- **(S)** What is conflict handling?
  - How would you resolve conflicts?
- **(S)** What is a compensating business action?
  - When would you use one?
- **(S)** Two users update the same aggregate and one silently overwrites the other.
  - How would you detect and handle the conflict?
- **(S)** A process requires immediate consistency across geographically distributed services.
  - How would you challenge or reshape the requirement?
- **(L)** How would you design for cross-aggregate consistency?
- **(A)** How would you govern consistency across bounded contexts?

---

## 25. Reliable Event Publication

- **(S)** What is the failure window between database commit and message publication?
  - How would you close it?
- **(S)** What is a Transactional Outbox?
  - How would you implement it?
- **(S)** What is an Inbox?
  - What is deduplication?
- **(S)** What is an idempotent consumer?
  - How would you implement one?
- **(S)** An outbox table grows quickly and publishing falls behind.
  - How would you investigate throughput, ordering, retention, and retries?
- **(S)** A message broker redelivers a payment event and the customer is charged twice.
  - How would you make processing safe?
- **(L)** How would you design reliable event publication?
- **(A)** How would you govern event delivery across a platform?

---

## 26. Long-Running Business Processes

- **(S)** What is a Process Manager?
  - What is a Saga?
- **(S)** What is workflow state?
  - How would you model it?
- **(S)** What are timeouts?
  - How would you handle them?
- **(S)** What is compensation?
  - When would you use it?
- **(S)** What is the difference between business failure and technical failure?
  - How would you handle each?
- **(S)** A long-running saga remains stuck after one service becomes unavailable.
  - What state, timeout, retry, and recovery information is required?
- **(L)** How would you design a long-running business process?
- **(A)** How would you govern Sagas across a platform?

---

## 27. CQRS

- **(S)** What is CQRS?
  - What problem does it solve?
- **(S)** What are separate command and query models?
  - Why separate them?
- **(S)** What are read models outside aggregate repositories?
  - How would you build one?
- **(S)** When is CQRS useful?
  - When is it not?
- **(S)** What are the operational and consistency costs?
  - How would you manage them?
- **(S)** Can you do DDD without CQRS?
  - How?
- **(S)** A reporting screen joins data from five bounded contexts.
  - Should it call every service synchronously, share a database, or build a read model?
- **(L)** How would you design a CQRS architecture?
- **(A)** How would you govern CQRS across a platform?

---

## 28. Event Sourcing

- **(S)** What is Event Sourcing?
  - How does it differ from state storage?
- **(S)** How does aggregate rehydration work?
  - What is a snapshot?
- **(S)** What is event schema evolution?
  - How would you handle it?
- **(S)** What is auditability?
  - What is temporal query?
- **(S)** When is Event Sourcing unjustified?
  - What would you use instead?
- **(S)** What is the difference between Event Sourcing and Domain Events?
  - How do they relate?
- **(S)** A core workflow needs complete audit history.
  - How would you choose among audit records, domain events, and event sourcing?
- **(L)** How would you design an Event Sourcing architecture?
- **(A)** How would you govern Event Sourcing across a platform?

---

## 29. Bounded-Context Integration

- **(S)** What is synchronous API integration?
  - What is asynchronous event integration?
- **(S)** What is translation at context boundaries?
  - Why does it matter?
- **(S)** What is contract ownership?
  - What is versioning?
- **(S)** How do you avoid shared domain models?
  - What problems do they cause?
- **(S)** How would you handle partial failure?
  - What would you design?
- **(S)** Two services share the same domain assembly to avoid duplication.
  - What coupling and deployment problems can result?
- **(S)** An integration event schema must change while old consumers remain deployed.
  - How would you evolve the contract?
- **(L)** How would you design bounded-context integration?
- **(A)** How would you govern contracts across bounded contexts?

---

## 30. Performance & Persistence

- **(S)** What is an N+1 query?
  - How would you detect it?
- **(S)** What is accidental graph loading?
  - How would you prevent it?
- **(S)** What is command-side optimization?
  - What is query-side optimization?
- **(S)** What is projection-based reads?
  - When would you use them?
- **(S)** What is EF Core tracking?
  - How does it affect performance?
- **(S)** What is transaction scope?
  - How would you manage it?
- **(S)** What is chatty aggregate persistence?
  - How would you avoid it?
- **(S)** Loading one aggregate produces hundreds of SQL queries.
  - How would you diagnose its boundary and EF Core mapping?
- **(L)** How would you optimize a DDD application?
- **(A)** How would you govern performance across a DDD platform?

---

## 31. Domain Model Troubleshooting

- **(S)** What are invariants enforced only in controllers?
  - Why is that a problem?
- **(S)** What are public setters?
  - What is persistence leakage?
- **(S)** What is a God aggregate?
  - How would you recognize and fix one?
- **(S)** What are generic repository limitations?
- **(S)** What are domain events used as hidden control flow?
  - What problems does this cause?
- **(S)** What is excessive abstraction around simple rules?
  - How would you simplify?
- **(S)** EF Core materializes an entity in a state its public API would never allow.
  - How would you protect invariants without preventing persistence?
- **(L)** How would you troubleshoot a domain model?
- **(A)** How would you govern domain model quality?

---

## 32. Security-Relevant Domain Rules

- **(S)** What is authorization policy?
  - What is a business invariant?
  - How do they differ?
- **(S)** How is tenant ownership a domain boundary?
  - How would you enforce it?
- **(S)** How would you prevent state changes outside aggregate rules?
- **(S)** Authorization rules differ by bounded context and include business state.
  - Which checks belong at the edge, application layer, and domain model?
- **(L)** How would you design security-relevant domain rules?
- **(A)** How would you govern security across a DDD application?

---

## 33. Collaborative Domain Discovery

- **(S)** How would you collaborate with domain experts?
  - What would you do?
- **(S)** What is Event Storming?
  - How would you run a session?
- **(S)** What are commands?
  - What are events?
  - What are policies?
  - What are hotspots?
- **(S)** How would you model uncertainty explicitly?
  - Why does it matter?
- **(L)** How would you lead domain discovery?
- **(A)** How would you scale domain discovery across an organization?

---

## 34. Boundary Design

- **(S)** What factors influence boundary design?
  - Language, ownership, change cadence, consistency?
- **(S)** What is a business capability boundary?
  - How would you identify one?
- **(S)** Why avoid boundaries based only on tables or technical layers?
  - What would you do instead?
- **(S)** How do bounded contexts evolve?
  - What would trigger a change?
- **(S)** Multiple teams modify a shared `Customer` library and block one another.
  - How would you use context mapping and ownership to reduce coupling?
- **(L)** How would you design boundaries?
  - What trade-offs matter?
- **(A)** How would you govern boundaries across an enterprise?

---

## 35. Core-Domain Strategy

- **(S)** How would you identify differentiating business capability?
  - What would you look for?
- **(S)** How would you concentrate design effort on the core domain?
  - What would you deprioritize?
- **(S)** How would you buy or simplify generic subdomains?
  - What would you consider?
- **(S)** A legacy monolith has one shared database and unclear domain boundaries.
  - What migration sequence would you choose?
- **(L)** How would you design a core-domain strategy?
- **(A)** How would you govern core-domain investment?

---

## 36. Distributed Business Invariants

- **(S)** How would you decide which invariants require immediate consistency?
  - What factors matter?
- **(S)** How would you redesign impossible cross-service transactions?
  - What alternatives exist?
- **(S)** What is a reservation model?
  - What is a confirmation model?
  - What is a compensation model?
- **(S)** A business requests zero duplicate processing, zero lost events, and immediate global consistency.
  - How would you explain and design for the real guarantees available?
- **(L)** How would you design distributed invariants?
- **(A)** How would you govern consistency across an enterprise?

---

## 37. Integration Contract Evolution

- **(S)** What is a backward-compatible API?
  - What is a backward-compatible event?
- **(S)** What is a tolerant consumer?
  - Why is it important?
- **(S)** What is event versioning?
  - How would you implement it?
- **(S)** What is replay?
  - What are migration implications?
- **(S)** An integration event schema must change while old consumers remain deployed.
  - How would you evolve the contract?
- **(L)** How would you design contract evolution?
- **(A)** How would you govern contracts across a platform?

---

## 38. Legacy Modernization

- **(S)** How would you identify implicit domain boundaries?
  - What would you look for?
- **(S)** What are characterization tests?
  - When would you use them?
- **(S)** What is an Anti-Corruption Layer around a legacy model?
  - How would you implement it?
- **(S)** What is incremental extraction into modules?
  - How would you sequence it?
- **(S)** What is a Strangler migration?
  - When would you use it?
- **(S)** A legacy monolith has one shared database and unclear domain boundaries.
  - What migration sequence would you choose?
- **(L)** How would you modernize a legacy system with DDD?
- **(A)** How would you govern modernization across an enterprise?

---

## 39. Domain Model Quality

- **(S)** What is model usefulness over pattern compliance?
  - Why does it matter?
- **(S)** What is a behavior-rich model without artificial complexity?
  - How would you achieve it?
- **(S)** How would you recognize accidental complexity?
  - What would you simplify?
- **(S)** When would you choose transaction scripts over a rich domain model?
  - What factors matter?
- **(S)** A simple administration screen uses aggregates, repositories, factories, specifications, and domain events.
  - What would you remove?
- **(L)** How would you ensure domain model quality?
- **(A)** How would you govern domain model quality across a platform?

---

## 40. Testing Strategy

- **(S)** How would you test domain behavior?
  - What would you cover?
- **(S)** How would you test application and persistence integration?
  - What would you verify?
- **(S)** What are contract tests between contexts?
  - When would you use them?
- **(S)** How would you test message idempotency?
  - How would you test failure paths?
- **(S)** What is the difference between a domain behavior test and an integration test?
  - When would you use each?
- **(L)** How would you design a testing strategy?
- **(A)** How would you govern testing across a DDD platform?

---

## 41. Production Operability

- **(S)** What is correlation across domain events?
  - What is causation?
- **(S)** How would you observe a long-running process?
  - What would you monitor?
- **(S)** What are safe retries?
  - What is poison-message handling?
- **(S)** How would you diagnose concurrency conflicts?
  - What would you look for?
- **(S)** A long-running saga remains stuck after one service becomes unavailable.
  - What state, timeout, retry, and recovery information is required?
- **(L)** How would you design production operability for a DDD application?
- **(A)** How would you govern operability across a platform?

---

## 42. Strategic Architecture

- **(S)** What is an enterprise context map?
  - How would you create one?
- **(S)** What is bounded-context ownership by teams?
  - How would you assign it?
- **(S)** What is Conway's Law?
  - How does it relate to boundaries?
- **(S)** What is governance of shared language?
  - What is contract governance?
- **(S)** Multiple teams modify a shared `Customer` library and block one another.
  - How would you use context mapping and ownership to reduce coupling?
- **(L)** How would you design a strategic architecture?
- **(A)** How would you govern strategic architecture across an enterprise?

---

## 43. Deployment-Boundary Decisions

- **(S)** What is the difference between a bounded context and a deployable service?
  - How would you decide?
- **(S)** What is a modular monolith?
  - What is a microservice?
  - What are the trade-offs?
- **(S)** What is independent deployment?
  - What is operational cost?
- **(S)** What is a distributed monolith?
  - How would you avoid it?
- **(S)** A company wants one microservice per bounded context.
  - What evidence would you require before making each context independently deployable?
- **(L)** How would you decide deployment boundaries?
- **(A)** How would you govern deployment architecture?

---

## 44. Data Ownership

- **(S)** What is database ownership per bounded context?
  - Why does it matter?
- **(S)** How would you handle cross-context reporting?
  - What would you build?
- **(S)** What is data duplication?
  - What is eventual consistency?
- **(S)** How would you avoid cross-service table access?
  - What would you do instead?
- **(S)** A reporting screen joins data from five bounded contexts.
  - Should it call every service synchronously, share a database, or build a read model?
- **(L)** How would you design data ownership?
- **(A)** How would you govern data across an enterprise?

---

## 45. Integration Architecture

- **(S)** What is API integration?
  - What is event integration?
  - What is batch integration?
- **(S)** What is an Anti-Corruption Layer at an external boundary?
  - How would you implement it?
- **(S)** What are message ordering, duplication, and delivery guarantees?
  - How would you handle each?
- **(S)** What is contract schema compatibility governance?
  - How would you implement it?
- **(S)** One request makes synchronous calls through six bounded contexts.
  - How would you redesign the interaction and failure handling?
- **(L)** How would you design an integration architecture?
- **(A)** How would you govern integration across a platform?

---

## 46. Consistency Architecture

- **(S)** What is a local ACID transaction?
  - What can it cover?
- **(S)** What is an Outbox?
  - What is an idempotent consumer?
- **(S)** What is a Saga?
  - What is compensation?
- **(S)** What is business acceptance of eventual consistency?
  - How would you explain it?
- **(S)** A business requests zero duplicate processing, zero lost events, and immediate global consistency.
  - How would you explain and design for the real guarantees available?
- **(L)** How would you design a consistency architecture?
- **(A)** How would you govern consistency across an enterprise?

---

## 47. DDD with .NET Architecture

- **(S)** How would you structure ASP.NET Core endpoints and application use cases?
  - What would you avoid?
- **(S)** How would you keep the domain model independent of web and persistence frameworks?
  - What would you abstract?
- **(S)** How would you persist aggregates with EF Core?
  - What would you configure?
- **(S)** How would you implement background workers and message handlers?
  - What would you consider?
- **(S)** What is Vertical Slice Architecture?
  - How does it relate to domain boundaries?
- **(S)** A team organizes code by controllers, services, and repositories across the entire system.
  - What would you change?
- **(L)** How would you design a .NET DDD architecture?
- **(A)** How would you govern .NET DDD architecture across a platform?

---

## 48. Security & Tenancy Boundaries

- **(S)** Where should authentication live?
  - Why outside the domain model?
- **(S)** Where should authorization happen?
  - At application and domain boundaries?
- **(S)** How would you enforce tenant data ownership?
  - What would you implement?
- **(S)** What are auditable domain decisions?
  - How would you log them?
- **(S)** Authorization rules differ by bounded context and include business state.
  - Which checks belong at the edge, application layer, and domain model?
- **(L)** How would you design security and tenancy boundaries?
- **(A)** How would you govern security across an enterprise?

---

## 49. Evolution & Governance

- **(S)** What is an Architecture Decision Record?
  - Why is it important?
- **(S)** What is a boundary test?
  - What is a dependency test?
- **(S)** What is contract testing in CI?
  - How would you implement it?
- **(S)** What is an incremental modernization roadmap?
  - How would you create one?
- **(S)** How would you measure whether DDD reduces change cost?
  - What metrics would you use?
- **(S)** Teams use DDD terminology but still organize code by controllers, services, and repositories across the entire system.
  - What would you change first?
- **(L)** How would you govern DDD evolution?
- **(A)** How would you measure DDD success across an enterprise?

---

## 50. Scenario-Based Questions — Modeling & Design Decisions

**S1. Order Aggregate Boundary**
An `Order` contains lines, discounts, payment status, shipment state, and customer details.
- Which concepts belong in the aggregate, and which should be separate?
- What would you change?

**S2. Customer Meaning Across Contexts**
Sales and Support use the word `Customer` differently.
- Should they share one model, and how would you define the boundary?
- What would you do?

**S3. Money Value Object**
A `Money` type is represented by decimal values throughout the codebase.
- How would you model currency, rounding, equality, and validation?
- What would you change?

**S4. External Credit Service**
A business rule requires data from an external credit service before an order can be approved.
- Where should the rule and external call live?
- What would you change?

**S5. Anemic Domain Model**
A domain service contains most business logic while entities expose only getters and setters.
- How would you decide whether the model is anemic?
- What would you change?

**S6. One Aggregate Per Table**
A team creates one aggregate per database table.
- What questions would you ask to find the real consistency boundaries?
- What would you change?

**S7. Over-Engineered Admin Screen**
A simple administration screen uses aggregates, repositories, factories, specifications, and domain events.
- What would you remove?
- What would you keep?

**S8. Invariant Spanning Aggregates**
A rule spans two candidate aggregate roots.
- Would you merge them, use eventual consistency, or redesign the invariant?
- What would you choose?

---

## 51. Scenario-Based Questions — Debugging & Production Failures

**S9. Silent Overwrite**
Two users update the same aggregate and one silently overwrites the other.
- How would you detect and handle the conflict?
- What would you change?

**S10. Missing Integration Event**
The database transaction commits, but the integration event is never published.
- How would you close the failure window?
- What would you implement?

**S11. Duplicate Payment**
A message broker redelivers a payment event and the customer is charged twice.
- How would you make processing safe?
- What would you change?

**S12. Partial Side Effects**
An event handler fails after completing one of several side effects.
- How would you design retries and compensation?
- What would you change?

**S13. Hundreds of SQL Queries**
Loading one aggregate produces hundreds of SQL queries.
- How would you diagnose its boundary and EF Core mapping?
- What would you fix?

**S14. Deadlocks from Event Handler**
A domain event handler changes another aggregate inside the original transaction and creates deadlocks.
- What would you reconsider?
- What would you change?

**S15. Invalid Entity Materialization**
EF Core materializes an entity in a state its public API would never allow.
- How would you protect invariants without preventing persistence?
- What would you change?

**S16. Partial Aggregate Loading**
A repository returns partially initialized aggregates for performance.
- What correctness risks does this create, and what alternatives would you consider?
- What would you change?

**S17. Stuck Saga**
A long-running saga remains stuck after one service becomes unavailable.
- What state, timeout, retry, and recovery information is required?
- What would you change?

---

## 52. Scenario-Based Questions — Integration, Performance & Scalability

**S18. Flash Sale Contention**
Inventory becomes a highly contended aggregate during a flash sale.
- How would you reduce contention without allowing overselling?
- What would you change?

**S19. Large Aggregate Load**
A large aggregate takes seconds to load for every command.
- How would you decide whether to split it or optimize persistence?
- What would you change?

**S20. Cross-Context Reporting**
A reporting screen joins data from five bounded contexts.
- Should it call every service synchronously, share a database, or build a read model?
- What would you choose?

**S21. Shared Domain Assembly**
Two services share the same domain assembly to avoid duplication.
- What coupling and deployment problems can result?
- What would you change?

**S22. Six Synchronous Calls**
One request makes synchronous calls through six bounded contexts.
- How would you redesign the interaction and failure handling?
- What would you change?

**S23. Event Schema Evolution**
An integration event schema must change while old consumers remain deployed.
- How would you evolve the contract?
- What would you change?

**S24. Outbox Backlog**
An outbox table grows quickly and publishing falls behind.
- How would you investigate throughput, ordering, retention, and retries?
- What would you change?

**S25. Distributed Immediate Consistency**
A process requires immediate consistency across geographically distributed services.
- How would you challenge or reshape the requirement?
- What would you design?

---

## 53. Scenario-Based Questions — Senior & Architect Decisions

**S26. One Microservice Per Context**
A company wants one microservice per bounded context.
- What evidence would you require before making each context independently deployable?
- What would you recommend?

**S27. Legacy Monolith Migration**
A legacy monolith has one shared database and unclear domain boundaries.
- What migration sequence would you choose?
- What would you do first?

**S28. Shared Customer Library**
Multiple teams modify a shared `Customer` library and block one another.
- How would you use context mapping and ownership to reduce coupling?
- What would you change?

**S29. Vendor Model Leakage**
A vendor model leaks into the core domain and changes frequently.
- Where would you place translation and compatibility logic?
- What would you change?

**S30. Complete Audit History**
A core workflow needs complete audit history.
- How would you choose among audit records, domain events, and event sourcing?
- What would you recommend?

**S31. Impossible Guarantees**
A business requests zero duplicate processing, zero lost events, and immediate global consistency.
- How would you explain and design for the real guarantees available?
- What would you recommend?

**S32. CRUD Bounded Context**
A bounded context has only straightforward CRUD behavior.
- Would you use a rich domain model there?
- What would you recommend?

**S33. DDD Terminology Without Boundaries**
Teams use DDD terminology but still organize code by controllers, services, and repositories across the entire system.
- What would you change first?
- What would you do?

**S34. Authorization Across Boundaries**
Authorization rules differ by bounded context and include business state.
- Which checks belong at the edge, application layer, and domain model?
- What would you design?

---

## 54. Code Reading & Debugging

Read each snippet. What is wrong, and how would you fix it?

**(S)** Anemic domain model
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

**(S)** Public setters everywhere
```csharp
public class Customer
{
    public string Name { get; set; }
    public string Email { get; set; }
    public CustomerStatus Status { get; set; }
}
```

**(S)** Primitive obsession
```csharp
public class Order
{
    public string Currency { get; set; }
    public decimal Amount { get; set; }
}
```

**(S)** Mutable value object
```csharp
public class Money
{
    public decimal Amount { get; set; }
    public string Currency { get; set; }
}
```

**(S)** God aggregate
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

**(S)** Direct reference to another aggregate
```csharp
public class Order
{
    public Customer Customer { get; set; }
}
```

**(S)** Repository per table
```csharp
public interface IOrderLineRepository
{
    Task<OrderLine> GetByIdAsync(Guid id);
    Task AddAsync(OrderLine line);
}
```

**(S)** Domain event before persistence
```csharp
public async Task Handle(CreateOrderCommand command)
{
    var order = new Order(command.Items);
    _eventDispatcher.Dispatch(order.DomainEvents);
    await _repository.SaveAsync(order);
}
```

**(S)** Business rule in controller
```csharp
[HttpPost]
public IActionResult PlaceOrder(OrderRequest request)
{
    if (request.Total > 10000)
        return BadRequest("Order exceeds limit");
    // ...
}
```

**(S)** Generic repository with leaky abstraction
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

**(S)** Invariant not enforced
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

**(S)** Domain event as hidden control flow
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

**(S)** No factory method
```csharp
var order = new Order();
order.Id = Guid.NewGuid();
order.Status = OrderStatus.Draft;
order.Lines = new List<OrderLine>();
```

**(S)** Cross-aggregate transaction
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

**(S)** Missing idempotency
```csharp
public async Task Handle(PaymentReceivedEvent evt)
{
    var order = await _repository.GetByIdAsync(evt.OrderId);
    order.MarkAsPaid();
    await _repository.SaveAsync(order);
}
```

**(S)** Shared kernel coupling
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

**(S)** Large aggregate with contention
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

**(S)** Value object with public setters
```csharp
public record Address
{
    public string Street { get; set; }
    public string City { get; set; }
}
```

**(S)** Domain service doing too much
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

**(S)** Integration event with internal domain types
```csharp
public class OrderPlacedIntegrationEvent
{
    public Order Order { get; set; }
}
```

---

## 55. Real-World Scenario Scripts

**S35. The Anemic Model**
A codebase has entities with only getters and setters, and all logic in services.
- How would you diagnose?
- What would you change?
- How would you migrate?

**S36. The God Aggregate**
An aggregate has hundreds of properties and methods.
- How would you identify boundaries?
- What would you split?
- How would you maintain consistency?

**S37. The Duplicate Payment**
A payment event is processed twice.
- How would you investigate?
- What would you fix?
- How would you prevent?

**S38. The Stuck Saga**
A long-running process remains in progress indefinitely.
- How would you diagnose?
- What would you add?
- How would you recover?

**S39. The Shared Database**
Multiple services access the same tables.
- How would you untangle?
- What would you change?
- How would you migrate?

**S40. The Legacy Migration**
A monolith must be decomposed into bounded contexts.
- How would you identify boundaries?
- What would you migrate first?
- How would you validate?

**S41. The Event Schema Break**
An event change breaks downstream consumers.
- How would you detect?
- What would you change?
- How would you prevent?

**S42. The Performance Problem**
Aggregate loading causes performance issues.
- How would you diagnose?
- What would you optimize?
- How would you redesign?

**S43. The Missing Invariant**
A business rule is violated in production.
- How would you investigate?
- What would you fix?
- How would you prevent?

**S44. The Cross-Context Report**
A report needs data from multiple bounded contexts.
- How would you design it?
- What would you build?
- How would you keep it consistent?

**S45. The Context Map**
An enterprise has many overlapping models.
- How would you map them?
- What relationships exist?
- How would you govern them?

**S46. The Vendor Integration**
A vendor API changes frequently.
- How would you protect the core domain?
- What would you build?
- How would you test?

**S47. The Audit Requirement**
A regulated system needs complete history.
- How would you design it?
- Would you use event sourcing?
- What would you choose?

**S48. The Microservice Decision**
A team wants to extract a service from a monolith.
- What evidence would you require?
- What would you consider?
- How would you sequence it?

**S49. The DDD Adoption**
A team wants to adopt DDD.
- How would you introduce it?
- What would you do first?
- How would you measure success?

**S50. The Model Evolution**
The business changes and the model must evolve.
- How would you identify changes?
- What would you refactor?
- How would you maintain compatibility?

---