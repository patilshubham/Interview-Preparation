# Microservices — Interview Question Bank

**Purpose:** A curated, interview-ready question bank covering distributed-system fundamentals, microservice definition, boundaries, communication, data ownership, resilience, observability, deployment, security, and enterprise governance for software engineers, senior engineers, technical leads, and software architects. Questions are organized by topic, progress from fundamentals to architect-level reasoning, and include realistic scenario-based questions with structured follow-ups. Main questions are independently understandable; follow-ups explore depth, trade-offs, failure modes, and production implications.

**How to use:** Levels indicate the depth of reasoning expected — [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Questions marked **(Scenario)** describe a realistic engineering situation. Questions marked **(Code)** include a snippet to read and critique. Short alternatives are optional, more conversational ways to open the same topic. This bank focuses on microservices as an architectural style; DDD, messaging, observability, and .NET/ASP.NET Core topics have separate banks, though cross-references are noted where useful.

---

## Table of Contents

1. [Distributed-System Fundamentals](#1-distributed-system-fundamentals)
2. [Microservice Definition & Characteristics](#2-microservice-definition--characteristics)
3. [Reasons to Use Microservices](#3-reasons-to-use-microservices)
4. [Costs of Microservices](#4-costs-of-microservices)
5. [Microservices vs Alternatives](#5-microservices-vs-alternatives)
6. [Choosing Service Boundaries](#6-choosing-service-boundaries)
7. [Service Ownership](#7-service-ownership)
8. [Communication Basics](#8-communication-basics)
9. [Data Ownership](#9-data-ownership)
10. [Basic Operational Needs](#10-basic-operational-needs)
11. [Basic Deployment Model](#11-basic-deployment-model)
12. [Service Decomposition](#12-service-decomposition)
13. [Synchronous Communication](#13-synchronous-communication)
14. [Asynchronous Communication](#14-asynchronous-communication)
15. [Data Consistency & Sagas](#15-data-consistency--sagas)
16. [Resilience Patterns](#16-resilience-patterns)
17. [Service Discovery & Traffic Management](#17-service-discovery--traffic-management)
18. [Security](#18-security)
19. [Observability](#19-observability)
20. [Testing Strategy](#20-testing-strategy)
21. [ASP.NET Core Implementation](#21-aspnet-core-implementation)
22. [Container Orchestration Essentials](#22-container-orchestration-essentials)
23. [Distributed-System Guarantees](#23-distributed-system-guarantees)
24. [Message Delivery Semantics](#24-message-delivery-semantics)
25. [Distributed Transactions](#25-distributed-transactions)
26. [Cascading-Failure Prevention](#26-cascading-failure-prevention)
27. [API & Event Evolution](#27-api--event-evolution)
28. [Performance & Scalability](#28-performance--scalability)
29. [Production Networking](#29-production-networking)
30. [Deployment Reliability](#30-deployment-reliability)
31. [Advanced Observability](#31-advanced-observability)
32. [Security Hardening](#32-security-hardening)
33. [Production Troubleshooting](#33-production-troubleshooting)
34. [Service-Boundary Quality](#34-service-boundary-quality)
35. [Consistency & Business Workflow Design](#35-consistency--business-workflow-design)
36. [Data Architecture](#36-data-architecture)
37. [Reliability Engineering](#37-reliability-engineering)
38. [Operational Ownership](#38-operational-ownership)
39. [Platform Engineering](#39-platform-engineering)
40. [Cost & Complexity Management](#40-cost--complexity-management)
41. [Evolutionary Architecture](#41-evolutionary-architecture)
42. [.NET Production Concerns](#42-net-production-concerns)
43. [Deciding Whether Microservices Are Justified](#43-deciding-whether-microservices-are-justified)
44. [Enterprise Service Landscape](#44-enterprise-service-landscape)
45. [Integration Architecture](#45-integration-architecture)
46. [Data & Consistency Architecture](#46-data--consistency-architecture)
47. [Security Architecture](#47-security-architecture)
48. [Platform & Deployment Architecture](#48-platform--deployment-architecture)
49. [Migration Architecture](#49-migration-architecture)
50. [Governance Without Blocking Autonomy](#50-governance-without-blocking-autonomy)
51. [Code Reading & Debugging](#51-code-reading--debugging)
52. [Scenario-Based Interviews](#52-scenario-based-interviews)

---

## 1. Distributed-System Fundamentals

**Q1.1 [J]** What is a distributed system, and how does it differ from a single-process application?

**Q1.2 [J]** What is network latency, and why does it matter?

**Q1.3 [J]** What is partial failure? Give an example.

**Q1.4 [M]** What is concurrency in a distributed system, and how does it differ from single-machine concurrency?

**Q1.5 [M]** What is data consistency, and why is it harder across services?

**Q1.6 [S] (Scenario)** You need to explain partial failure to a developer who is new to distributed systems.

- **Q1.6.1:** What assumptions would you correct first?
- **Q1.6.2:** Which example would you use to make it concrete?

**Q1.7 [S]** What are the fallacies of distributed computing, and which one causes the most production incidents in your experience?

**Q1.8 [L] (Scenario)** You need to prepare a team that is new to distributed systems for the complexity that microservices will introduce.

- **Q1.8.1:** What would you teach first?
- **Q1.8.2:** How would you sequence exposure to the harder concepts?

---

## 2. Microservice Definition & Characteristics

**Q2.1 [J]** What is a microservice, and what makes it "micro"?

**Q2.2 [J]** What is business capability ownership, and why does it matter?

**Q2.3 [M]** What is independent deployment, and why is it important?

**Q2.4 [M]** What is autonomous change, and how does it differ from independent deployment?

**Q2.5 [S]** What is an explicit service contract, and why is it necessary?

**Q2.6 [S]** What is independent data ownership, and what problems does shared data cause?

**Q2.7 [S]** What characteristics distinguish microservices from a distributed monolith, and how would you recognize one?

**Q2.8 [L] (Scenario)** You are defining what a "microservice" means for your organization.

- **Q2.8.1:** What criteria would you set?
- **Q2.8.2:** How would you handle teams that interpret the definition loosely?

**Q2.9 [A] (Scenario)** You are governing microservice definition across many teams.

- **Q2.9.1:** What standards would you enforce, and what would you leave to teams?
- **Q2.9.2:** How would you detect drift from the definition?

---

## 3. Reasons to Use Microservices

**Q3.1 [J]** Why would a team choose microservices?

**Q3.2 [M]** How do microservices enable independent team delivery?

**Q3.3 [M]** What is targeted scaling, and how does it differ from scaling a monolith?

**Q3.4 [S]** What is fault isolation, and how does it work?

**Q3.5 [S]** What is technology autonomy, and what are the trade-offs?

**Q3.6 [S]** What is release autonomy, and what does it require?

**Q3.7 [S] (Scenario)** A team proposes splitting a CRUD application into 30 services.

- **Q3.7.1:** What evidence would you require before approving the split?
- **Q3.7.2:** What alternative would you propose if the evidence is not there?

**Q3.8 [L] (Scenario)** You are evaluating whether microservices are justified for a specific system.

- **Q3.8.1:** What factors matter beyond the code?
- **Q3.8.2:** How would you document the decision?

**Q3.9 [A] (Scenario)** You are deciding between microservices and a modular monolith at enterprise level.

- **Q3.9.1:** What evidence would drive the choice?
- **Q3.9.2:** How would you support teams that reach different conclusions?

---

## 4. Costs of Microservices

**Q4.1 [J]** What is network complexity, and why does it increase?

**Q4.2 [M]** What is operational complexity, and how does it grow with service count?

**Q4.3 [M]** What is eventual consistency, and why does it complicate business logic?

**Q4.4 [S]** Why is testing harder with microservices, and what makes debugging harder?

**Q4.5 [S]** What is deployment overhead, and what is observability overhead?

**Q4.6 [S] (Scenario)** Hundreds of small services create excessive operational cost.

- **Q4.6.1:** How would you identify candidates to consolidate?
- **Q4.6.2:** What evidence would justify a merge?

**Q4.7 [L] (Scenario)** You are managing the costs of microservices across a team or platform.

- **Q4.7.1:** What would you standardize to reduce cost?
- **Q4.7.2:** How would you measure whether the costs are being managed?

**Q4.8 [A] (Scenario)** You are balancing microservice benefits against organizational cost across an enterprise.

- **Q4.8.1:** Where would you accept higher cost for stronger autonomy?
- **Q4.8.2:** Where would you push back on further service growth?

---

## 5. Microservices vs Alternatives

**Q5.1 [J]** What is a monolith, and what is a modular monolith?

**Q5.2 [M]** What is service-oriented architecture, and how does it differ from microservices?

**Q5.3 [S]** When should you choose a modular monolith instead of microservices, and what factors matter?

**Q5.4 [S]** When would you choose SOA over microservices, and what are the trade-offs?

**Q5.5 [S] (Scenario)** A company wants microservices to make teams faster, but all releases still require a central coordination meeting.

- **Q5.5.1:** What organizational and technical coupling would you address?
- **Q5.5.2:** What would you change first?

**Q5.6 [L] (Scenario)** You are choosing between monolith, modular monolith, and microservices for a new system.

- **Q5.6.1:** What factors would drive the decision?
- **Q5.6.2:** How would you sequence adoption if the choice is not clear?

**Q5.7 [A] (Scenario)** You are governing architecture choice across an enterprise.

- **Q5.7.1:** What governance would you put in place?
- **Q5.7.2:** How would you handle teams that resist the standard?

---

## 6. Choosing Service Boundaries

**Q6.1 [J]** What is a business capability, and how would you identify one?

**Q6.2 [M]** What is a bounded context, and how does it help define boundaries?

**Q6.3 [M]** What is high cohesion, and what is loose coupling?

**Q6.4 [S]** How do you avoid service-per-table designs, and what problems do they cause?

**Q6.5 [S]** How do you avoid service-per-entity designs, and what would you do instead?

**Q6.6 [S]** How do you find transactional boundaries, and what would you look for?

**Q6.7 [S] (Scenario)** Two services frequently require the same transaction and are always deployed together.

- **Q6.7.1:** Would you merge them or change their interaction?
- **Q6.7.2:** What would you do first?

**Q6.8 [S] (Scenario)** A modular monolith must support independently scaling one business capability.

- **Q6.8.1:** Would you extract a service, and what boundary and migration plan would you use?
- **Q6.8.2:** What would you do first?

**Q6.9 [L] (Scenario)** You are discovering service boundaries for a complex domain.

- **Q6.9.1:** What techniques would you use?
- **Q6.9.2:** How would you validate the boundaries before committing?

**Q6.10 [A] (Scenario)** You are governing service boundaries across an enterprise.

- **Q6.10.1:** What governance would you put in place?
- **Q6.10.2:** How would you handle boundary drift over time?

---

## 7. Service Ownership

**Q7.1 [J]** Who owns a service, and what does ownership include?

**Q7.2 [M]** What is code ownership, and what is data ownership?

**Q7.3 [M]** What is deployment ownership, and what is production ownership?

**Q7.4 [S]** What is an independent release lifecycle, and what enables it?

**Q7.5 [S]** What is build-it-run-it responsibility, and why does it matter?

**Q7.6 [S] (Scenario)** A company wants microservices to make teams faster, but all releases still require a central coordination meeting.

- **Q7.6.1:** What organizational and technical coupling would you address?
- **Q7.6.2:** How would you measure progress?

**Q7.7 [S] (Scenario)** Teams can choose any language and infrastructure, but incidents are difficult to support.

- **Q7.7.1:** Where would you standardize and where would you preserve autonomy?
- **Q7.7.2:** What would you change first?

**Q7.8 [L] (Scenario)** You are defining service ownership for an organization.

- **Q7.8.1:** What would you require of each owning team?
- **Q7.8.2:** How would you handle ownership that is ambiguous or shared?

**Q7.9 [A] (Scenario)** You are governing ownership across an enterprise.

- **Q7.9.1:** What governance would you put in place?
- **Q7.9.2:** How would you handle teams that resist ownership responsibilities?

---

## 8. Communication Basics

**Q8.1 [J]** What is synchronous request-response, and what is asynchronous messaging?

**Q8.2 [M]** What is an API contract, and why is it important?

**Q8.3 [S]** When should services communicate synchronously, and when should they communicate asynchronously?

**Q8.4 [S]** What is the difference between a command and an event, and when would you use each?

**Q8.5 [S]** How would you decide between REST and gRPC for service-to-service communication, and what factors matter?

**Q8.6 [S] (Scenario)** A team wants gRPC for every interaction.

- **Q8.6.1:** Which browser, compatibility, debugging, latency, and coupling factors would you evaluate?
- **Q8.6.2:** What would you recommend?

**Q8.7 [S] (Scenario)** Checkout calls five services synchronously, and latency rises sharply during peak traffic.

- **Q8.7.1:** How would you find and remove the main sources of latency and availability coupling?
- **Q8.7.2:** What would you change?

**Q8.8 [L] (Scenario)** You are designing a communication architecture across a system.

- **Q8.8.1:** What standards would you set?
- **Q8.8.2:** How would you keep teams consistent?

**Q8.9 [A] (Scenario)** You are governing communication patterns across an enterprise.

- **Q8.9.1:** What would you enforce, and what would you leave to teams?
- **Q8.9.2:** How would you detect drift?

---

## 9. Data Ownership

**Q9.1 [J]** What is database-per-service, and why does it matter?

**Q9.2 [M]** Why should services not directly access another service's tables, and what problems does it cause?

**Q9.3 [S]** When is data duplication appropriate, and how would you manage it?

**Q9.4 [S]** How do you decide which service owns a piece of data, and what factors matter?

**Q9.5 [S] (Scenario)** Multiple services need customer data.

- **Q9.5.1:** Would you use synchronous calls, replicated data, events, or a shared database?
- **Q9.5.2:** What would you choose, and why?

**Q9.6 [S] (Scenario)** A shared database prevents independent deployments.

- **Q9.6.1:** How would you separate ownership without a high-risk big-bang migration?
- **Q9.6.2:** How would you sequence the change?

**Q9.7 [S] (Scenario)** A reporting endpoint needs data owned by ten services.

- **Q9.7.1:** How would you design the query path without runtime fan-out?
- **Q9.7.2:** What would you build?

**Q9.8 [L] (Scenario)** You are designing a data ownership architecture across a system.

- **Q9.8.1:** How would you assign ownership, and how would you handle cross-service reads?
- **Q9.8.2:** How would you manage data lifecycle and deletion?

**Q9.9 [A] (Scenario)** You are governing data across an enterprise with many services and teams.

- **Q9.9.1:** What standards would you set?
- **Q9.9.2:** How would you handle teams that share data in ways that violate the standards?

---

## 10. Basic Operational Needs

**Q10.1 [J]** What is externalized configuration, and why is it important?

**Q10.2 [J]** What is a health check, and what is structured logging?

**Q10.3 [M]** What is a metric, and what is tracing?

**Q10.4 [S]** What should an effective microservice alert measure, and how would you avoid alert fatigue?

**Q10.5 [S]** What are logs, metrics, and distributed traces each best suited for?

**Q10.6 [S] (Scenario)** A service is healthy according to its liveness probe but cannot reach its database.

- **Q10.6.1:** How should liveness and readiness differ?
- **Q10.6.2:** What would you change?

**Q10.7 [S] (Scenario)** Distributed traces stop at the message broker.

- **Q10.7.1:** How would you preserve trace context through asynchronous processing?
- **Q10.7.2:** What would you change?

**Q10.8 [L] (Scenario)** You are designing observability for a single microservice.

- **Q10.8.1:** What would you standardize across logs, metrics, and traces?
- **Q10.8.2:** How would you keep the design consistent across services?

**Q10.9 [A] (Scenario)** You are building a platform observability strategy.

- **Q10.9.1:** What would you provide, and what would you require?
- **Q10.9.2:** How would you balance cost against diagnostic value?

---

## 11. Basic Deployment Model

**Q11.1 [J]** What is a container image, and why are immutable deployments preferred?

**Q11.2 [M]** What is environment-specific configuration, and how would you manage it?

**Q11.3 [M]** What is horizontal scaling, and how does it work?

**Q11.4 [S]** What is a rolling deployment, and how does it work?

**Q11.5 [S]** What are readiness, liveness, and startup probes, and how do they differ?

**Q11.6 [S] (Scenario)** Pods repeatedly restart during traffic spikes even though CPU is low.

- **Q11.6.1:** How would you investigate memory limits, probes, thread pools, and downstream waits?
- **Q11.6.2:** What would you fix?

**Q11.7 [L] (Scenario)** You are designing a deployment pipeline for microservices.

- **Q11.7.1:** What stages would you include?
- **Q11.7.2:** How would you balance speed against safety?

**Q11.8 [A] (Scenario)** You are governing deployment across an enterprise.

- **Q11.8.1:** What would you standardize, and what would you leave to teams?
- **Q11.8.2:** How would you handle teams with different operational capabilities?

---

## 12. Service Decomposition

**Q12.1 [S]** What is decomposition by business capability, and how would you do it?

**Q12.2 [S]** What is a bounded context, and how does it guide decomposition?

**Q12.3 [S]** What is team ownership, and how does it influence boundaries?

**Q12.4 [S]** What is the Strangler pattern, and when would you use it?

**Q12.5 [S]** What is a nanoservice, and why is it a problem?

**Q12.6 [S]** What is a distributed monolith, and how would you recognize one?

**Q12.7 [S]** How would you avoid creating a distributed monolith, and what would you check?

**Q12.8 [S] (Scenario)** A large monolith must migrate to microservices.

- **Q12.8.1:** How would you sequence decomposition?
- **Q12.8.2:** What would you do first?

**Q12.9 [L] (Scenario)** You are leading a service decomposition effort.

- **Q12.9.1:** How would you identify boundaries and sequence extraction?
- **Q12.9.2:** How would you keep the system shippable throughout?

**Q12.10 [A] (Scenario)** You are governing decomposition across an enterprise.

- **Q12.10.1:** What standards would you set?
- **Q12.10.2:** How would you detect decomposition that has gone too far?

---

## 13. Synchronous Communication

**Q13.1 [S]** What is REST, and what is gRPC?

**Q13.2 [S]** What is request-response latency, and how does it cause availability coupling?

**Q13.3 [S]** What is API versioning, and what is backward compatibility?

**Q13.4 [S]** What is a timeout, and what is cancellation propagation?

**Q13.5 [S]** What is idempotency, and how would you implement it?

**Q13.6 [S]** What is a standard error contract, and why is it important?

**Q13.7 [S] (Scenario)** A public operation may be retried by clients and gateways.

- **Q13.7.1:** How would you design idempotency and response replay?
- **Q13.7.2:** What would you implement?

**Q13.8 [S] (Scenario)** A service continues calling an old IP after another service is redeployed.

- **Q13.8.1:** How would you investigate DNS caching and connection lifetime?
- **Q13.8.2:** What would you fix?

**Q13.9 [S] (Scenario)** An ASP.NET Core service develops socket exhaustion under load.

- **Q13.9.1:** What `HttpClient` usage and connection settings would you inspect?
- **Q13.9.2:** What would you change?

**Q13.10 [L] (Scenario)** You are designing synchronous communication across a system.

- **Q13.10.1:** What patterns and standards would you set?
- **Q13.10.2:** How would you balance latency against consistency?

**Q13.11 [A] (Scenario)** You are governing API contracts across an enterprise.

- **Q13.11.1:** What governance would you put in place?
- **Q13.11.2:** How would you handle teams that resist?

---

## 14. Asynchronous Communication

**Q14.1 [S]** What is a command, and what is an event?

**Q14.2 [S]** What is a queue, and what is publish-subscribe?

**Q14.3 [S]** What is event-driven integration, and how does it work?

**Q14.4 [S]** What is a message schema, and how would you version it?

**Q14.5 [S]** What is consumer independence, and why does it matter?

**Q14.6 [S] (Scenario)** A service emits very detailed internal events consumed by many teams.

- **Q14.6.1:** How would you redesign event ownership and contracts?
- **Q14.6.2:** What would you change?

**Q14.7 [S] (Scenario)** A queue backlog grows for hours while consumers appear healthy.

- **Q14.7.1:** Which throughput, partitioning, poison-message, and dependency metrics would you inspect?
- **Q14.7.2:** What would you fix?

**Q14.8 [S] (Scenario)** An outbox publisher cannot keep up with writes.

- **Q14.8.1:** How would you scale publication while preserving required ordering?
- **Q14.8.2:** What would you change?

**Q14.9 [L] (Scenario)** You are designing asynchronous communication across a system.

- **Q14.9.1:** What patterns and standards would you set?
- **Q14.9.2:** How would you handle ordering, delivery, and schema evolution?

**Q14.10 [A] (Scenario)** You are governing event contracts across an enterprise.

- **Q14.10.1:** What governance would you put in place?
- **Q14.10.2:** How would you measure compliance?

---

## 15. Data Consistency & Sagas

**Q15.1 [S]** What is a local ACID transaction, and what can it cover?

**Q15.2 [S]** What is eventual consistency, and when is it acceptable?

**Q15.3 [S]** What is the Saga pattern, and how does it work?

**Q15.4 [S]** What is choreography, and what is orchestration, and how do they differ?

**Q15.5 [S]** What is the Transactional Outbox, and how would you implement it?

**Q15.6 [S]** What is an idempotent consumer, and what is the Inbox pattern?

**Q15.7 [S]** What is a read model, and when would you use one?

**Q15.8 [S] (Scenario)** The business asks for exactly-once processing across services.

- **Q15.8.1:** How would you translate that request into achievable guarantees?
- **Q15.8.2:** How would you explain the trade-off to stakeholders?

**Q15.9 [S] (Scenario)** A retry policy causes some customers to be charged twice.

- **Q15.9.1:** What failed in the API and client design?
- **Q15.9.2:** How would you make retries safe?

**Q15.10 [L] (Scenario)** You are designing consistency across services.

- **Q15.10.1:** How would you choose between immediate and eventual consistency?
- **Q15.10.2:** How would you design the failure paths?

**Q15.11 [A] (Scenario)** You are governing data consistency across an enterprise.

- **Q15.11.1:** What standards would you set?
- **Q15.11.2:** How would you audit adherence?

---

## 16. Resilience Patterns

**Q16.1 [S]** What is a timeout, and why must every remote call have one?

**Q16.2 [S]** What is a retry with exponential backoff, what is jitter, and why is jitter important?

**Q16.3 [S]** What is a circuit breaker, and how does it work?

**Q16.4 [S]** What is a bulkhead, and when would you use one?

**Q16.5 [S]** What is rate limiting, what is fallback, and what is graceful degradation?

**Q16.6 [S]** When should a request be retried, and when should it not be?

**Q16.7 [S] (Scenario)** One slow dependency exhausts request threads and connections across several services.

- **Q16.7.1:** Which timeout, bulkhead, and load-shedding changes would you make?
- **Q16.7.2:** What would you implement?

**Q16.8 [S] (Scenario)** A retry policy causes some customers to be charged twice.

- **Q16.8.1:** What failed in the API and client design?
- **Q16.8.2:** How would you make retries safe?

**Q16.9 [L] (Scenario)** You are designing a resilience strategy across a system.

- **Q16.9.1:** What patterns would you standardize?
- **Q16.9.2:** How would you test them?

**Q16.10 [A] (Scenario)** You are governing resilience across an enterprise.

- **Q16.10.1:** What would you enforce, and what would you recommend?
- **Q16.10.2:** How would you measure resilience?

---

## 17. Service Discovery & Traffic Management

**Q17.1 [S]** What is client-side service discovery, and what is server-side service discovery?

**Q17.2 [S]** What is load balancing, and how does it work?

**Q17.3 [S]** What is an API gateway, and what responsibilities does it have?

**Q17.4 [S]** What is a reverse proxy, and how does it differ from a gateway?

**Q17.5 [S]** What is the difference between an API gateway and a service mesh, and when would you use each?

**Q17.6 [S] (Scenario)** A service continues calling an old IP after another service is redeployed.

- **Q17.6.1:** How would you investigate DNS caching and connection lifetime?
- **Q17.6.2:** What would you change?

**Q17.7 [L] (Scenario)** You are designing service discovery and traffic management.

- **Q17.7.1:** What would you standardize across the platform?
- **Q17.7.2:** How would you handle teams that need unusual traffic patterns?

**Q17.8 [A] (Scenario)** You are governing traffic management across an enterprise.

- **Q17.8.1:** What standards would you set?
- **Q17.8.2:** How would you handle teams that resist?

---

## 18. Security

**Q18.1 [S]** What is OAuth 2.0, and what is OpenID Connect?

**Q18.2 [S]** What is a JWT, and how would you validate it?

**Q18.3 [S]** What is service-to-service identity, and how would you implement it?

**Q18.4 [S]** What is least privilege, and how would you apply it?

**Q18.5 [S]** What is secret management, and what is certificate management?

**Q18.6 [S]** What is authorization at each service boundary, and why is it important?

**Q18.7 [S] (Scenario)** Security requires browser tokens never to reach internal services.

- **Q18.7.1:** How would you design gateway, BFF, and service identity flows?
- **Q18.7.2:** What would you change?

**Q18.8 [S]** How would you secure service-to-service communication, and what would you use?

**Q18.9 [L] (Scenario)** You are designing security for microservices across a system.

- **Q18.9.1:** What identity, transport, and authorization controls would you standardize?
- **Q18.9.2:** How would you handle legacy services that cannot adopt them?

**Q18.10 [A] (Scenario)** You are governing security across an enterprise.

- **Q18.10.1:** What governance would you put in place?
- **Q18.10.2:** How would you measure compliance?

---

## 19. Observability

**Q19.1 [S]** What is structured logging, and what is centralized logging?

**Q19.2 [S]** What is a metric, and what is a dashboard?

**Q19.3 [S]** What is distributed tracing, and how does it work?

**Q19.4 [S]** What is a correlation ID, and what is a trace ID?

**Q19.5 [S]** What is OpenTelemetry, and what does it provide?

**Q19.6 [S]** What is a service-level indicator, and what is a service-level objective?

**Q19.7 [S] (Scenario)** Distributed traces stop at the message broker.

- **Q19.7.1:** How would you preserve trace context through asynchronous processing?
- **Q19.7.2:** What would you change?

**Q19.8 [S] (Scenario)** A service is healthy according to its liveness probe but cannot reach its database.

- **Q19.8.1:** How should liveness and readiness differ?
- **Q19.8.2:** What would you change?

**Q19.9 [L] (Scenario)** You are designing observability for microservices across a platform.

- **Q19.9.1:** What would you standardize across logs, metrics, and traces?
- **Q19.9.2:** How would you balance cost against diagnostic value?

**Q19.10 [A] (Scenario)** You are governing observability across an enterprise.

- **Q19.10.1:** What would you enforce, and what would you recommend?
- **Q19.10.2:** How would you measure effectiveness?

---

## 20. Testing Strategy

**Q20.1 [S]** What is a unit test, and what is an integration test?

**Q20.2 [S]** What is a component test, and what is a contract test?

**Q20.3 [S]** What is a consumer-driven contract test, and how does it reduce integration risk?

**Q20.4 [S]** What is an end-to-end test, and when would you use one?

**Q20.5 [S]** What is a test environment, and how would you isolate dependencies?

**Q20.6 [S]** How would you test eventual consistency, and how would you test message redelivery?

**Q20.7 [S] (Scenario)** How do consumer-driven contract tests reduce integration risk, and what would you cover?

- **Q20.7.1:** What would you test at each level, and what would you leave to end-to-end tests?

**Q20.8 [L] (Scenario)** You are designing a testing strategy for a microservice system.

- **Q20.8.1:** How would you balance speed, coverage, and stability?
- **Q20.8.2:** How would you handle teams that cannot meet the standards?

**Q20.9 [A] (Scenario)** You are governing testing across an enterprise.

- **Q20.9.1:** What would you require, and what would you recommend?
- **Q20.9.2:** How would you measure quality outcomes?

---

## 21. ASP.NET Core Implementation

**Q21.1 [S]** What is a controller, and what is a Minimal API?

**Q21.2 [S]** What is `ProblemDetails`, and why is it important?

**Q21.3 [S]** What is `IHttpClientFactory`, and why should you use it?

**Q21.4 [S]** What is a resilience handler, and how would you implement one?

**Q21.5 [S]** What is a health check, and how does it support orchestration?

**Q21.6 [S]** What is a background service, and how should it handle graceful shutdown?

**Q21.7 [S]** How should cancellation tokens propagate, and what would you check?

**Q21.8 [S]** How would you diagnose thread-pool starvation, and what would you look for?

**Q21.9 [S] (Scenario)** An ASP.NET Core service develops socket exhaustion under load.

- **Q21.9.1:** What `HttpClient` usage and connection settings would you inspect?
- **Q21.9.2:** What would you change?

**Q21.10 [L] (Scenario)** You are implementing a microservice in ASP.NET Core.

- **Q21.10.1:** What patterns would you standardize for HTTP clients, health checks, and resilience?
- **Q21.10.2:** How would you keep the implementation consistent across services?

**Q21.11 [A] (Scenario)** You are standardizing ASP.NET Core microservice implementation across a platform.

- **Q21.11.1:** What would you enforce, and what would you recommend?
- **Q21.11.2:** How would you handle teams that need to deviate?

---

## 22. Container Orchestration Essentials

**Q22.1 [S]** What is a readiness probe, what is a liveness probe, and what is a startup probe?

**Q22.2 [S]** What is a resource request, and what is a resource limit?

**Q22.3 [S]** What is a rolling deployment, and how does it work?

**Q22.4 [S]** What is autoscaling, and how does it work?

**Q22.5 [S] (Scenario)** Pods repeatedly restart during traffic spikes even though CPU is low.

- **Q22.5.1:** How would you investigate memory limits, probes, thread pools, and downstream waits?
- **Q22.5.2:** What would you fix?

**Q22.6 [S] (Scenario)** A service is healthy according to its liveness probe but cannot reach its database.

- **Q22.6.1:** How should liveness and readiness differ?
- **Q22.6.2:** What would you change?

**Q22.7 [L] (Scenario)** You are designing orchestration for microservices.

- **Q22.7.1:** What would you standardize across workloads?
- **Q22.7.2:** How would you handle teams with different operational needs?

**Q22.8 [A] (Scenario)** You are governing orchestration across an enterprise.

- **Q22.8.1:** What governance would you put in place?
- **Q22.8.2:** How would you measure effectiveness?

---

## 23. Distributed-System Guarantees

**Q23.1 [S]** What is strong consistency, and what is eventual consistency?

**Q23.2 [S]** What is CAP theorem, and what is PACELC?

**Q23.3 [S]** What is availability during network partitions?

**Q23.4 [S]** What are clock limitations, and what are ordering limitations?

**Q23.5 [S] (Scenario)** The business asks for exactly-once processing across services.

- **Q23.5.1:** How would you translate that request into achievable guarantees?
- **Q23.5.2:** What would you recommend?

**Q23.6 [S] (Scenario)** A process requires immediate consistency across geographically distributed services.

- **Q23.6.1:** How would you challenge or reshape the requirement?
- **Q23.6.2:** What design would you propose?

**Q23.7 [L] (Scenario)** You are reasoning about distributed-system guarantees for a system.

- **Q23.7.1:** How would you decide between consistency, availability, and partition tolerance for each interaction?
- **Q23.7.2:** How would you document the trade-offs?

**Q23.8 [A] (Scenario)** You are governing consistency trade-offs across an enterprise.

- **Q23.8.1:** What policies would you set?
- **Q23.8.2:** How would you handle teams that request stronger guarantees than are practical?

---

## 24. Message Delivery Semantics

**Q24.1 [S]** What is at-most-once delivery, and what is at-least-once delivery?

**Q24.2 [S]** What are the practical limits of exactly-once, and why is it difficult?

**Q24.3 [S]** What is an idempotency key, and how would you use one?

**Q24.4 [S]** What is deduplication, and how would you implement it?

**Q24.5 [S]** What is message ordering, and what is partitioning?

**Q24.6 [S]** What is a poison message, and what is a dead-letter queue?

**Q24.7 [S] (Scenario)** A queue backlog grows for hours while consumers appear healthy.

- **Q24.7.1:** Which throughput, partitioning, poison-message, and dependency metrics would you inspect?
- **Q24.7.2:** What would you change?

**Q24.8 [S] (Scenario)** A message broker redelivers a payment event, and the customer is charged twice.

- **Q24.8.1:** How would you make processing safe?
- **Q24.8.2:** How would you audit for prior duplicate processing?

**Q24.9 [L] (Scenario)** You are designing message delivery across a system.

- **Q24.9.1:** What delivery guarantees would you require for each message type?
- **Q24.9.2:** How would you design for idempotency and deduplication?

**Q24.10 [A] (Scenario)** You are governing message delivery across an enterprise.

- **Q24.10.1:** What standards would you set?
- **Q24.10.2:** How would you measure compliance?

---

## 25. Distributed Transactions

**Q25.1 [S]** Why is two-phase commit usually avoided, and what problems does it cause?

**Q25.2 [S]** What is Saga state, and what is compensation?

**Q25.3 [S]** What is an outbox relay, and how would you handle failure?

**Q25.4 [S]** What are retry-safe side effects, and how would you design them?

**Q25.5 [S]** What is business rollback, and what is technical rollback?

**Q25.6 [S] (Scenario)** A checkout process spans five services.

- **Q25.6.1:** How would you design consistency?
- **Q25.6.2:** What patterns would you use?

**Q25.7 [S] (Scenario)** A retry policy causes some customers to be charged twice.

- **Q25.7.1:** What failed in the API and client design?
- **Q25.7.2:** How would you make retries safe?

**Q25.8 [L] (Scenario)** You are designing distributed transactions across a system.

- **Q25.8.1:** How would you decide between orchestration and choreography?
- **Q25.8.2:** How would you design compensation and recovery?

**Q25.9 [A] (Scenario)** You are governing transactional consistency across an enterprise.

- **Q25.9.1:** What standards would you set?
- **Q25.9.2:** How would you audit adherence?

---

## 26. Cascading-Failure Prevention

**Q26.1 [S]** What is an end-to-end latency budget, and why does it matter?

**Q26.2 [S]** What is retry amplification, and how would you prevent it?

**Q26.3 [S]** What is backpressure, and what is load shedding?

**Q26.4 [S]** What is queue-based load leveling?

**Q26.5 [S]** What is a thundering herd, and how would you prevent it?

**Q26.6 [S]** What is dependency isolation, and how would you implement it?

**Q26.7 [S] (Scenario)** One slow dependency exhausts request threads and connections across several services.

- **Q26.7.1:** Which timeout, bulkhead, and load-shedding changes would you make?
- **Q26.7.2:** What would you implement?

**Q26.8 [S] (Scenario)** A retry policy causes some customers to be charged twice.

- **Q26.8.1:** What failed in the API and client design?
- **Q26.8.2:** How would you make retries safe?

**Q26.9 [L] (Scenario)** You are designing to prevent cascading failures.

- **Q26.9.1:** What patterns would you standardize across services?
- **Q26.9.2:** How would you test the design?

**Q26.10 [A] (Scenario)** You are governing cascading-failure prevention across an enterprise.

- **Q26.10.1:** What would you enforce, and what would you recommend?
- **Q26.10.2:** How would you measure effectiveness?

---

## 27. API & Event Evolution

**Q27.1 [S]** What is an additive contract change, and why is it safer?

**Q27.2 [S]** What is a tolerant reader, and why is it important?

**Q27.3 [S]** What is consumer compatibility testing?

**Q27.4 [S]** What is expand-and-contract, and how would you apply it to events?

**Q27.5 [S]** What is event schema versioning?

**Q27.6 [S]** What is a deprecation window, and how would you manage it?

**Q27.7 [S] (Scenario)** A canary deployment works until it publishes an event old consumers cannot parse.

- **Q27.7.1:** How would you make deployments contract-safe?
- **Q27.7.2:** What would you change?

**Q27.8 [S] (Scenario)** An integration event schema must change while old consumers remain deployed.

- **Q27.8.1:** How would you evolve the contract?
- **Q27.8.2:** How would you test compatibility across versions?

**Q27.9 [L] (Scenario)** You are designing API and event evolution across a platform.

- **Q27.9.1:** What governance would you put in place?
- **Q27.9.2:** How would you handle contracts that must be deprecated?

**Q27.10 [A] (Scenario)** You are governing contract evolution across an enterprise.

- **Q27.10.1:** What standards would you set?
- **Q27.10.2:** How would you detect drift from the standards?

---

## 28. Performance & Scalability

**Q28.1 [S]** What are chatty service calls, and how would you reduce them?

**Q28.2 [S]** What is batching, and what is aggregation?

**Q28.3 [S]** What is caching, and what is invalidation?

**Q28.4 [S]** What is connection pooling, and what is socket exhaustion?

**Q28.5 [S]** What is queue lag, and what is consumer throughput?

**Q28.6 [S]** What is a hot partition, and how would you handle one?

**Q28.7 [S]** What is serialization cost, and what is payload size?

**Q28.8 [S]** What is horizontal scaling, and what is statelessness?

**Q28.9 [S] (Scenario)** A flash sale overloads one inventory key while the rest of the system is underused.

- **Q28.9.1:** How would you handle contention and hot partitioning?
- **Q28.9.2:** What would you change?

**Q28.10 [S] (Scenario)** Autoscaling adds pods, but throughput does not improve because all instances share one constrained database.

- **Q28.10.1:** What would you change?
- **Q28.10.2:** What would you measure?

**Q28.11 [S] (Scenario)** A cache reduces latency but occasionally serves invalid business data.

- **Q28.11.1:** How would you define ownership, freshness, and invalidation?
- **Q28.11.2:** What would you change?

**Q28.12 [L] (Scenario)** You are optimizing performance across microservices.

- **Q28.12.1:** How would you identify the biggest bottlenecks?
- **Q28.12.2:** How would you sequence the optimizations?

**Q28.13 [A] (Scenario)** You are governing performance across an enterprise.

- **Q28.13.1:** What standards would you set?
- **Q28.13.2:** How would you measure effectiveness?

---

## 29. Production Networking

**Q29.1 [S]** What is a DNS change, and how can it cause stale connections?

**Q29.2 [S]** What is TLS termination, and how does it work?

**Q29.3 [S]** What is connection reuse, and why does it matter?

**Q29.4 [S]** What is HTTP/2, what is gRPC, and how do they differ?

**Q29.5 [S]** What are transient network failures, and how would you handle them?

**Q29.6 [S] (Scenario)** A service continues calling an old IP after another service is redeployed.

- **Q29.6.1:** How would you investigate DNS caching and connection lifetime?
- **Q29.6.2:** What would you change?

**Q29.7 [S] (Scenario)** An ASP.NET Core service develops socket exhaustion under load.

- **Q29.7.1:** What `HttpClient` usage and connection settings would you inspect?
- **Q29.7.2:** What would you change?

**Q29.8 [L] (Scenario)** You are designing production networking across a platform.

- **Q29.8.1:** What standards would you set for DNS, TLS, and connection reuse?
- **Q29.8.2:** How would you handle teams with unusual networking needs?

**Q29.9 [A] (Scenario)** You are governing networking across an enterprise.

- **Q29.9.1:** What governance would you put in place?
- **Q29.9.2:** How would you measure compliance?

---

## 30. Deployment Reliability

**Q30.1 [S]** What is a rolling release, what is a blue-green release, and what is a canary release?

**Q30.2 [S]** What is graceful shutdown, and what is request draining?

**Q30.3 [S]** What is a backward-compatible database deployment?

**Q30.4 [S]** What is a feature flag, and how would you use one?

**Q30.5 [S]** What are rollback constraints?

**Q30.6 [S] (Scenario)** A canary deployment works until it publishes an event old consumers cannot parse.

- **Q30.6.1:** How would you make deployments contract-safe?
- **Q30.6.2:** What would you change?

**Q30.7 [S] (Scenario)** A critical service needs regional failover with minimal data loss.

- **Q30.7.1:** How would RTO, RPO, consistency, and traffic routing shape the design?
- **Q30.7.2:** What would you design?

**Q30.8 [L] (Scenario)** You are designing deployment reliability across a platform.

- **Q30.8.1:** What patterns would you standardize?
- **Q30.8.2:** How would you test the design?

**Q30.9 [A] (Scenario)** You are governing deployment across an enterprise.

- **Q30.9.1:** What standards would you set?
- **Q30.9.2:** How would you handle teams that cannot meet them?

---

## 31. Advanced Observability

**Q31.1 [S]** What is trace context propagation, and how does it work through HTTP and messaging?

**Q31.2 [S]** What is sampling, and what are the trade-offs?

**Q31.3 [S]** What is a high-cardinality metric, and why is it risky?

**Q31.4 [S]** What is the RED method, and what is the USE method?

**Q31.5 [S]** What is queue telemetry, and what is dependency telemetry?

**Q31.6 [S]** What is log, metric, and trace correlation?

**Q31.7 [S] (Scenario)** Distributed traces stop at the message broker.

- **Q31.7.1:** How would you preserve trace context through asynchronous processing?
- **Q31.7.2:** What would you change?

**Q31.8 [L] (Scenario)** You are designing advanced observability across a platform.

- **Q31.8.1:** What would you standardize across services?
- **Q31.8.2:** How would you balance cost against diagnostic value?

**Q31.9 [A] (Scenario)** You are governing observability across an enterprise.

- **Q31.9.1:** What would you enforce, and what would you recommend?
- **Q31.9.2:** How would you measure effectiveness?

---

## 32. Security Hardening

**Q32.1 [S]** What is zero-trust service communication, and how would you implement it?

**Q32.2 [S]** What is mutual TLS, and when would you use it?

**Q32.3 [S]** What is token audience validation, and what is scope validation?

**Q32.4 [S]** What is key rotation, and what is certificate rotation?

**Q32.5 [S]** What is SSRF, and how would you prevent it?

**Q32.6 [S]** What is supply-chain security, and what is container-image security?

**Q32.7 [S] (Scenario)** Security requires browser tokens never to reach internal services.

- **Q32.7.1:** How would you design gateway, BFF, and service identity flows?
- **Q32.7.2:** What would you change?

**Q32.8 [S] (Scenario)** A service can be tricked into calling internal metadata endpoints.

- **Q32.8.1:** How would you mitigate SSRF?
- **Q32.8.2:** How would you verify the mitigation?

**Q32.9 [L] (Scenario)** You are hardening microservice security across a system.

- **Q32.9.1:** What controls would you require across identity, transport, and authorization?
- **Q32.9.2:** How would you sequence adoption?

**Q32.10 [A] (Scenario)** You are governing security across an enterprise.

- **Q32.10.1:** What governance would you put in place?
- **Q32.10.2:** How would you handle teams that resist?

---

## 33. Production Troubleshooting

**Q33.1 [S]** How would you decompose latency across dependencies?

**Q33.2 [S]** How would you diagnose a cascading timeout?

**Q33.3 [S]** How would you diagnose memory exhaustion, CPU exhaustion, thread-pool exhaustion, and connection-pool exhaustion?

**Q33.4 [S]** How would you diagnose a message backlog, and what about consumer failure?

**Q33.5 [S]** How would you diagnose configuration drift?

**Q33.6 [S]** How would you analyze an intermittent failure?

**Q33.7 [S] (Scenario)** Checkout calls five services synchronously, and latency rises sharply during peak traffic.

- **Q33.7.1:** How would you find and remove the main sources of latency and availability coupling?
- **Q33.7.2:** What would you change?

**Q33.8 [S] (Scenario)** One slow dependency exhausts request threads and connections across several services.

- **Q33.8.1:** Which timeout, bulkhead, and load-shedding changes would you make?
- **Q33.8.2:** What would you implement?

**Q33.9 [L] (Scenario)** You are leading a production troubleshooting effort across a system.

- **Q33.9.1:** How would you organize the investigation?
- **Q33.9.2:** How would you communicate progress to stakeholders?

**Q33.10 [A] (Scenario)** You are building a production troubleshooting capability.

- **Q33.10.1:** What would you standardize across teams?
- **Q33.10.2:** How would you measure effectiveness?

---

## 34. Service-Boundary Quality

**Q34.1 [S]** What is business capability ownership, data ownership, team ownership, and change ownership?

**Q34.2 [S]** What is temporal coupling, and what is transactional coupling?

**Q34.3 [S]** What are signs that services should merge, and what are signs they should split?

**Q34.4 [S]** What is a shared library that couples domain models, and why is it problematic?

**Q34.5 [S] (Scenario)** Two services frequently require the same transaction and are always deployed together.

- **Q34.5.1:** Would you merge them or change their interaction?
- **Q34.5.2:** What would you do first?

**Q34.6 [S] (Scenario)** One user request traverses twelve services.

- **Q34.6.1:** How would you decide whether the issue is boundary design, orchestration, or query architecture?
- **Q34.6.2:** What would you change?

**Q34.7 [L] (Scenario)** You are assessing service-boundary quality across a system.

- **Q34.7.1:** What would you look for?
- **Q34.7.2:** How would you intervene when boundaries are poor?

**Q34.8 [A] (Scenario)** You are governing service boundaries across an enterprise.

- **Q34.8.1:** What governance would you put in place?
- **Q34.8.2:** How would you measure effectiveness?

---

## 35. Consistency & Business Workflow Design

**Q35.1 [S]** What is a true business invariant, and how would you identify one?

**Q35.2 [S]** What is a reservation model, and what is a confirmation model?

**Q35.3 [S]** What is compensation, and what is manual recovery?

**Q35.4 [S]** How would you design for duplicate messages, and what about out-of-order messages?

**Q35.5 [S] (Scenario)** The business asks for exactly-once processing across services.

- **Q35.5.1:** How would you translate that request into achievable guarantees?
- **Q35.5.2:** What would you recommend?

**Q35.6 [L] (Scenario)** You are designing business workflows across a system.

- **Q35.6.1:** How would you balance immediate and eventual consistency?
- **Q35.6.2:** How would you design compensation and recovery?

**Q35.7 [A] (Scenario)** You are governing workflow design across an enterprise.

- **Q35.7.1:** What standards would you set?
- **Q35.7.2:** How would you detect drift?

---

## 36. Data Architecture

**Q36.1 [S]** What is cross-service reporting, and how would you design it?

**Q36.2 [S]** What is Change Data Capture, and how does it work?

**Q36.3 [S]** What is a materialized view, and when would you use one?

**Q36.4 [S]** What is cache ownership, and what is invalidation?

**Q36.5 [S]** What is data retention, and what is deletion across services?

**Q36.6 [S] (Scenario)** A reporting endpoint needs data owned by ten services.

- **Q36.6.1:** How would you design the query path without runtime fan-out?
- **Q36.6.2:** What would you build?

**Q36.7 [L] (Scenario)** You are designing data architecture across a system.

- **Q36.7.1:** How would you handle cross-service reads and reporting?
- **Q36.7.2:** How would you manage data lifecycle and deletion?

**Q36.8 [A] (Scenario)** You are governing data across an enterprise.

- **Q36.8.1:** What standards would you set?
- **Q36.8.2:** How would you handle teams that share data in ways that violate the standards?

---

## 37. Reliability Engineering

**Q37.1 [S]** What is an SLO, and what is an error budget?

**Q37.2 [S]** What is capacity planning, and how would you do it?

**Q37.3 [S]** What is dependency criticality, and how would you map it?

**Q37.4 [S]** What is failure-mode analysis?

**Q37.5 [S]** What is chaos testing, and what is resilience testing?

**Q37.6 [S]** What are disaster-recovery objectives, RTO, and RPO?

**Q37.7 [S] (Scenario)** A critical service needs regional failover with minimal data loss.

- **Q37.7.1:** How would RTO, RPO, consistency, and traffic routing shape the design?
- **Q37.7.2:** What would you design?

**Q37.8 [L] (Scenario)** You are building reliability engineering across a platform.

- **Q37.8.1:** What practices would you standardize?
- **Q37.8.2:** How would you measure effectiveness?

**Q37.9 [A] (Scenario)** You are governing reliability across an enterprise.

- **Q37.9.1:** What governance would you put in place?
- **Q37.9.2:** How would you handle teams that resist?

---

## 38. Operational Ownership

**Q38.1 [S]** What is build-it-run-it responsibility, and how would you implement it?

**Q38.2 [S]** What is a runbook, and why is it important?

**Q38.3 [S]** What is incident response, and how would you structure it?

**Q38.4 [S]** What are safe production diagnostics, and what would you avoid?

**Q38.5 [S]** What is post-incident learning, and how would you run a blameless review?

**Q38.6 [S] (Scenario)** Teams can choose any language and infrastructure, but incidents are difficult to support.

- **Q38.6.1:** Where would you standardize and where would you preserve autonomy?
- **Q38.6.2:** What would you change?

**Q38.7 [L] (Scenario)** You are building operational ownership across an organization.

- **Q38.7.1:** What would you require of owning teams?
- **Q38.7.2:** How would you handle teams that resist ownership?

**Q38.8 [A] (Scenario)** You are governing operations across an enterprise.

- **Q38.8.1:** What governance would you put in place?
- **Q38.8.2:** How would you measure effectiveness?

---

## 39. Platform Engineering

**Q39.1 [S]** What is a service template, and what is a paved road?

**Q39.2 [S]** What are central capabilities without runtime coupling?

**Q39.3 [S]** What are deployment standards, identity standards, telemetry standards, and secret-management standards?

**Q39.4 [S]** What is a self-service environment, and how would you build one?

**Q39.5 [S] (Scenario)** Teams can choose any language and infrastructure, but incidents are difficult to support.

- **Q39.5.1:** Where would you standardize and where would you preserve autonomy?
- **Q39.5.2:** What would you change?

**Q39.6 [L] (Scenario)** You are building a platform for microservice teams.

- **Q39.6.1:** What would the platform provide, and what would it require?
- **Q39.6.2:** How would you balance reuse against team autonomy?

**Q39.7 [A] (Scenario)** You are governing platform engineering across an enterprise.

- **Q39.7.1:** What would you standardize?
- **Q39.7.2:** How would you measure the platform's value?

---

## 40. Cost & Complexity Management

**Q40.1 [S]** What is infrastructure cost, and what is observability cost?

**Q40.2 [S]** What is network cost, and what is data-transfer cost?

**Q40.3 [S]** What is operational burden per service?

**Q40.4 [S]** What is FinOps, and how would you apply it?

**Q40.5 [S] (Scenario)** Hundreds of small services create excessive operational cost.

- **Q40.5.1:** How would you identify candidates to consolidate?
- **Q40.5.2:** What would you do?

**Q40.6 [L] (Scenario)** You are managing cost and complexity across a platform.

- **Q40.6.1:** What practices would you standardize?
- **Q40.6.2:** How would you measure effectiveness?

**Q40.7 [A] (Scenario)** You are governing cost across an enterprise.

- **Q40.7.1:** What governance would you put in place?
- **Q40.7.2:** How would you handle teams that resist?

---

## 41. Evolutionary Architecture

**Q41.1 [S]** What is an architecture fitness function, and how would you implement one?

**Q41.2 [S]** What is dependency governance, and what is contract governance?

**Q41.3 [S]** What is incremental service extraction?

**Q41.4 [S]** How would you recombine incorrectly split services?

**Q41.5 [S] (Scenario)** A shared database prevents independent deployments.

- **Q41.5.1:** How would you separate ownership without a high-risk big-bang migration?
- **Q41.5.2:** What would you do?

**Q41.6 [L] (Scenario)** You are designing for evolutionary architecture across a system.

- **Q41.6.1:** How would you support incremental change while keeping the system shippable?
- **Q41.6.2:** How would you measure whether the architecture is evolving well?

**Q41.7 [A] (Scenario)** You are governing architecture evolution across an enterprise.

- **Q41.7.1:** What governance would you put in place?
- **Q41.7.2:** How would you handle teams that resist?

---

## 42. .NET Production Concerns

**Q42.1 [S]** What is thread-pool starvation, and how would you diagnose it?

**Q42.2 [S]** What is a blocking call, and why is it dangerous?

**Q42.3 [S]** What is `HttpClient` lifetime, and how does it affect connection management?

**Q42.4 [S]** What is async propagation, and what is cancellation propagation?

**Q42.5 [S]** What is a hosted-service lifecycle, and how should it handle shutdown?

**Q42.6 [S]** What is memory profiling, and what is allocation profiling?

**Q42.7 [S]** What is OpenTelemetry instrumentation, and how would you use it?

**Q42.8 [S]** What is runtime diagnostics, and what tools would you use?

**Q42.9 [S] (Scenario)** An ASP.NET Core service develops socket exhaustion under load.

- **Q42.9.1:** What `HttpClient` usage and connection settings would you inspect?
- **Q42.9.2:** What would you change?

**Q42.10 [S] (Scenario)** How would you diagnose thread-pool starvation, and what would you look for?

- **Q42.10.1:** What tools would you use?
- **Q42.10.2:** What would you change?

**Q42.11 [L] (Scenario)** You are optimizing a .NET microservice.

- **Q42.11.1:** How would you identify the bottleneck?
- **Q42.11.2:** How would you sequence the optimizations?

**Q42.12 [A] (Scenario)** You are governing .NET production concerns across an enterprise.

- **Q42.12.1:** What would you standardize, and what would you leave local?
- **Q42.12.2:** How would you measure effectiveness?

---

## 43. Deciding Whether Microservices Are Justified

**Q43.1 [S]** What is domain complexity, and how does it influence the decision?

**Q43.2 [S]** What is organizational complexity, and how does it influence the decision?

**Q43.3 [S]** What is team autonomy, and how does it influence the decision?

**Q43.4 [S]** What is independent scaling, and what is independent release?

**Q43.5 [S]** What is operational maturity, and how does it influence the decision?

**Q43.6 [S]** When is a modular monolith the default alternative?

**Q43.7 [S] (Scenario)** A team proposes splitting a CRUD application into 30 services.

- **Q43.7.1:** What evidence would you require before approving the split?
- **Q43.7.2:** What would you recommend?

**Q43.8 [S] (Scenario)** A company wants microservices to make teams faster, but all releases still require a central coordination meeting.

- **Q43.8.1:** What organizational and technical coupling would you address?
- **Q43.8.2:** What would you change?

**Q43.9 [L] (Scenario)** You are deciding whether microservices are justified for a system.

- **Q43.9.1:** What evidence would you require?
- **Q43.9.2:** How would you document the decision?

**Q43.10 [A] (Scenario)** You are governing the decision across an enterprise.

- **Q43.10.1:** What governance would you put in place?
- **Q43.10.2:** How would you handle teams that resist the guidance?

---

## 44. Enterprise Service Landscape

**Q44.1 [S]** What is a domain map, and what is a bounded-context map?

**Q44.2 [S]** What is team ownership, and how does Conway's Law apply?

**Q44.3 [S]** What is a service catalog, and what is dependency visibility?

**Q44.4 [S]** How would you avoid uncontrolled service proliferation?

**Q44.5 [S] (Scenario)** Hundreds of small services create excessive operational cost.

- **Q44.5.1:** How would you identify candidates to consolidate?
- **Q44.5.2:** What would you do?

**Q44.6 [L] (Scenario)** You are designing an enterprise service landscape.

- **Q44.6.1:** How would you map domains and services?
- **Q44.6.2:** How would you sequence adoption?

**Q44.7 [A] (Scenario)** You are governing the landscape across an enterprise.

- **Q44.7.1:** What governance would you put in place?
- **Q44.7.2:** How would you measure effectiveness?

---

## 45. Integration Architecture

**Q45.1 [S]** What is synchronous interaction, and what is asynchronous interaction, and when would you use each?

**Q45.2 [S]** What is an API gateway, what is a service mesh, and how do they differ?

**Q45.3 [S]** What is an event backbone, and what is schema governance?

**Q45.4 [S]** What is workflow orchestration?

**Q45.5 [S]** What is external partner integration?

**Q45.6 [S] (Scenario)** One user request traverses twelve services.

- **Q45.6.1:** How would you decide whether the issue is boundary design, orchestration, or query architecture?
- **Q45.6.2:** What would you change?

**Q45.7 [L] (Scenario)** You are designing integration architecture across a system.

- **Q45.7.1:** What patterns would you standardize?
- **Q45.7.2:** How would you handle teams that need unusual integration patterns?

**Q45.8 [A] (Scenario)** You are governing integration across an enterprise.

- **Q45.8.1:** What governance would you put in place?
- **Q45.8.2:** How would you measure compliance?

---

## 46. Data & Consistency Architecture

**Q46.1 [S]** What is service-owned operational data, and why does it matter?

**Q46.2 [S]** What is enterprise reporting, and how would you design it?

**Q46.3 [S]** What is data replication, and what is data lineage?

**Q46.4 [S]** What are consistency requirements by business capability, and how would you map them?

**Q46.5 [S]** What is privacy, what is retention, and what is deletion?

**Q46.6 [S] (Scenario)** A reporting endpoint needs data owned by ten services.

- **Q46.6.1:** How would you design the query path without runtime fan-out?
- **Q46.6.2:** What would you build?

**Q46.7 [L] (Scenario)** You are designing data and consistency architecture across a system.

- **Q46.7.1:** How would you assign ownership and consistency requirements?
- **Q46.7.2:** How would you handle cross-service reporting?

**Q46.8 [A] (Scenario)** You are governing data across an enterprise.

- **Q46.8.1:** What governance would you put in place?
- **Q46.8.2:** How would you handle regulated data?

---

## 47. Security Architecture

**Q47.1 [S]** What is an identity provider, and what is a trust boundary?

**Q47.2 [S]** What is user delegation, and what is service identity?

**Q47.3 [S]** What is zero-trust networking?

**Q47.4 [S]** What is central policy, and what is local enforcement?

**Q47.5 [S]** What is tenant isolation?

**Q47.6 [S]** What is auditability, and what is incident containment?

**Q47.7 [S] (Scenario)** Security requires browser tokens never to reach internal services.

- **Q47.7.1:** How would you design gateway, BFF, and service identity flows?
- **Q47.7.2:** What would you change?

**Q47.8 [L] (Scenario)** You are designing security architecture across a system.

- **Q47.8.1:** How would you balance central policy against domain-owned authorization?
- **Q47.8.2:** How would you design incident containment?

**Q47.9 [A] (Scenario)** You are governing security across an enterprise.

- **Q47.9.1:** What governance would you put in place?
- **Q47.9.2:** How would you measure effectiveness?

---

## 48. Platform & Deployment Architecture

**Q48.1 [S]** What is container orchestration, and what are workload standards?

**Q48.2 [S]** What is multi-region strategy, and what is disaster recovery?

**Q48.3 [S]** What is progressive delivery?

**Q48.4 [S]** What is central observability?

**Q48.5 [S]** What is configuration distribution, and what is secret distribution?

**Q48.6 [S] (Scenario)** A critical service needs regional failover with minimal data loss.

- **Q48.6.1:** How would RTO, RPO, consistency, and traffic routing shape the design?
- **Q48.6.2:** What would you design?

**Q48.7 [L] (Scenario)** You are designing platform and deployment architecture.

- **Q48.7.1:** What would you standardize?
- **Q48.7.2:** How would you balance platform capabilities against team autonomy?

**Q48.8 [A] (Scenario)** You are governing platform architecture across an enterprise.

- **Q48.8.1:** What governance would you put in place?
- **Q48.8.2:** How would you measure effectiveness?

---

## 49. Migration Architecture

**Q49.1 [S]** What is a Strangler migration, and how would you apply it?

**Q49.2 [S]** How would you extract by business capability?

**Q49.3 [S]** What is an Anti-Corruption Layer, and when would you use one?

**Q49.4 [S]** What is data migration, and what is synchronization?

**Q49.5 [S]** What is rollback, and what is coexistence?

**Q49.6 [S] (Scenario)** You are migrating a monolith while features continue shipping weekly.

- **Q49.6.1:** How would you sequence boundaries, data movement, contracts, and rollback?
- **Q49.6.2:** What would you do?

**Q49.7 [L] (Scenario)** You are designing a migration architecture.

- **Q49.7.1:** How would you sequence the phases?
- **Q49.7.2:** How would you measure progress and risk?

**Q49.8 [A] (Scenario)** You are governing migration across an enterprise.

- **Q49.8.1:** What governance would you put in place?
- **Q49.8.2:** How would you handle teams that cannot move at the same pace?

---

## 50. Governance Without Blocking Autonomy

**Q50.1 [S]** What is a contract policy, and what is a compatibility policy?

**Q50.2 [S]** What is an SLO baseline, and what is a security baseline?

**Q50.3 [S]** What are technology standardization boundaries?

**Q50.4 [S]** What is an architecture decision record?

**Q50.5 [S]** What is a cost review, and what is a service-lifecycle review?

**Q50.6 [S] (Scenario)** Teams can choose any language and infrastructure, but incidents are difficult to support.

- **Q50.6.1:** Where would you standardize and where would you preserve autonomy?
- **Q50.6.2:** What would you recommend?

**Q50.7 [L] (Scenario)** You are governing without blocking autonomy across an organization.

- **Q50.7.1:** What governance would you put in place?
- **Q50.7.2:** How would you measure whether teams are still able to move quickly?

**Q50.8 [A] (Scenario)** You are building a governance model across an enterprise.

- **Q50.8.1:** What would you standardize, and what would you leave to teams?
- **Q50.8.2:** How would you evolve the governance over time?

---

## 51. Code Reading & Debugging

For each snippet: state what the code does, identify what is wrong or risky, and propose the fix.

**Q51.1 [S] (Code)** What is wrong with this HTTP client usage?

```csharp
public async Task<Order> GetOrderAsync(Guid id)
{
    using var client = new HttpClient();
    return await client.GetFromJsonAsync<Order>($"http://orders/{id}");
}
```

- **Q51.1.1:** What two failure modes does this cause?

**Q51.2 [S] (Code)** What is missing from this call?

```csharp
var response = await _httpClient.GetAsync(url);
```

- **Q51.2.1:** Why does it matter?

**Q51.3 [S] (Code)** What is wrong with this retry pattern?

```csharp
for (int i = 0; i < 3; i++)
{
    try { return await _httpClient.PostAsJsonAsync("/payments", request); }
    catch { /* retry */ }
}
```

- **Q51.3.1:** What idempotency mechanism is missing?

**Q51.4 [S] (Code)** What is missing from this endpoint?

```csharp
[HttpGet]
public async Task<IActionResult> Get()
{
    var data = await _service.GetDataAsync();
    return Ok(data);
}
```

- **Q51.4.1:** What does the missing piece protect against?

**Q51.5 [S] (Code)** What is wrong with this shared database access?

```csharp
public class OrderService
{
    public async Task<Order> GetOrderAsync(Guid id)
    {
        return await _dbContext.Orders
            .FromSqlRaw($"SELECT * FROM Orders WHERE Id = '{id}'")
            .FirstOrDefaultAsync();
    }
}
```

- **Q51.5.1:** What coupling and security issues does this introduce?

**Q51.6 [S] (Code)** What is wrong with this liveness probe?

```csharp
app.MapHealthChecks("/health/live", new HealthCheckOptions
{
    Predicate = check => check.Tags.Contains("db")
});
```

- **Q51.6.1:** Why is this dangerous?

**Q51.7 [S] (Code)** What is wrong with this event publication?

```csharp
public async Task Handle(PlaceOrderCommand command)
{
    var order = new Order(command.Items);
    _dbContext.Orders.Add(order);
    await _eventPublisher.PublishAsync(new OrderPlacedEvent(order.Id));
    await _dbContext.SaveChangesAsync();
}
```

- **Q51.7.1:** What is the failure window?

**Q51.8 [S] (Code)** What is wrong with this consumer?

```csharp
public async Task Handle(PaymentReceivedEvent evt)
{
    var order = await _repository.GetByIdAsync(evt.OrderId);
    order.MarkAsPaid();
    await _repository.SaveAsync(order);
}
```

- **Q51.8.1:** What happens if the message is redelivered?

**Q51.9 [S] (Code)** What is wrong with this interaction pattern?

```csharp
var customer = await _customerService.GetAsync(id);
var orders = await _orderService.GetAsync(id);
var payments = await _paymentService.GetAsync(id);
var shipments = await _shipmentService.GetAsync(id);
```

- **Q51.9.1:** What availability coupling does this create?

**Q51.10 [S] (Code)** What is wrong with this call?

```csharp
public IActionResult Get()
{
    var result = _service.GetDataAsync().Result;
    return Ok(result);
}
```

- **Q51.10.1:** What failure mode is possible?

**Q51.11 [S] (Code)** What is missing from this call?

```csharp
var response = await _httpClient.GetAsync(url);
response.EnsureSuccessStatusCode();
```

- **Q51.11.1:** What resilience pattern is absent?

**Q51.12 [S] (Code)** What is wrong with this shared library?

```csharp
// Shared project referenced by all services
public class Customer
{
    public Guid Id { get; set; }
    public string Name { get; set; }
    public List<Order> Orders { get; set; }
}
```

- **Q51.12.1:** What coupling does this create?

**Q51.13 [S] (Code)** What is wrong with this log?

```csharp
_logger.LogInformation("Processing order {OrderId}", orderId);
```

- **Q51.13.1:** What information is missing?

**Q51.14 [S] (Code)** What is wrong with this background service?

```csharp
public class Worker : BackgroundService
{
    protected override async Task ExecuteAsync(CancellationToken stoppingToken)
    {
        while (true)
        {
            await ProcessAsync();
        }
    }
}
```

- **Q51.14.1:** What happens on shutdown?

**Q51.15 [S] (Code)** What is wrong with this message handler?

```csharp
public async Task Handle(OrderPlacedEvent evt)
{
    var inventory = await _inventoryService.GetAsync(evt.ProductId);
    // ...
}
```

- **Q51.15.1:** What coupling does this create?

**Q51.16 [S] (Code)** What is missing from this message handler?

```csharp
public async Task Handle(Message message)
{
    await _processor.ProcessAsync(message);
}
```

- **Q51.16.1:** What happens if `ProcessAsync` throws?

**Q51.17 [S] (Code)** What is wrong with this configuration?

```csharp
var connectionString = "Server=prod;Database=Orders;User=sa;Password=pass123";
```

- **Q51.17.1:** What should replace this?

**Q51.18 [S] (Code)** What is missing from this health check?

```csharp
app.MapHealthChecks("/health");
```

- **Q51.18.1:** What is not verified?

**Q51.19 [S] (Code)** What is wrong with this retry?

```csharp
for (int i = 0; i < 10; i++)
{
    try { await _client.GetAsync(url); break; }
    catch { }
}
```

- **Q51.19.1:** What amplification risk does this create?

**Q51.20 [S] (Code)** What is wrong with this transaction?

```csharp
using var transaction = await _db.Database.BeginTransactionAsync();
await _orderRepository.SaveAsync(order);
await _inventoryService.ReserveAsync(order.Items);
await transaction.CommitAsync();
```

- **Q51.20.1:** What consistency problems does this create?

---

## 52. Scenario-Based Interviews

Long-form scenarios for a 20–40 minute interview conversation. Each opens with a realistic situation; follow-ups explore diagnosis, trade-offs, and prevention.

**Q52.1 [S] (Scenario)** Checkout calls five services synchronously, and latency rises sharply during peak traffic.

*Short alternative (optional):* "Tell me how you've reduced latency in a distributed checkout."

- **Q52.1.1:** How would you find the main sources of latency and availability coupling?
- **Q52.1.2:** What would you change?
- **Q52.1.3:** How would you measure improvement?

**Q52.2 [S] (Scenario)** A retry policy causes some customers to be charged twice.

- **Q52.2.1:** What failed in the API and client design?
- **Q52.2.2:** How would you make retries safe?
- **Q52.2.3:** How would you audit for prior duplicate processing?

**Q52.3 [S] (Scenario)** One slow dependency exhausts request threads and connections across several services.

- **Q52.3.1:** Which timeout, bulkhead, and load-shedding changes would you make?
- **Q52.3.2:** What would you implement?
- **Q52.3.3:** How would you test the fix?

**Q52.4 [S] (Scenario)** A service is healthy according to its liveness probe but cannot reach its database.

- **Q52.4.1:** How should liveness and readiness differ?
- **Q52.4.2:** What would you change?

**Q52.5 [S] (Scenario)** Pods repeatedly restart during traffic spikes even though CPU is low.

- **Q52.5.1:** How would you investigate memory limits, probes, thread pools, and downstream waits?
- **Q52.5.2:** What would you fix?

**Q52.6 [S] (Scenario)** An ASP.NET Core service develops socket exhaustion under load.

- **Q52.6.1:** What `HttpClient` usage and connection settings would you inspect?
- **Q52.6.2:** What would you change?

**Q52.7 [S] (Scenario)** A service continues calling an old IP after another service is redeployed.

- **Q52.7.1:** How would you investigate DNS caching and connection lifetime?
- **Q52.7.2:** What would you fix?

**Q52.8 [S] (Scenario)** A queue backlog grows for hours while consumers appear healthy.

- **Q52.8.1:** Which throughput, partitioning, poison-message, and dependency metrics would you inspect?
- **Q52.8.2:** What would you fix?
- **Q52.8.3:** How would you prevent recurrence?

**Q52.9 [S] (Scenario)** Distributed traces stop at the message broker.

- **Q52.9.1:** How would you preserve trace context through asynchronous processing?
- **Q52.9.2:** What would you change?

**Q52.10 [S] (Scenario)** A team proposes splitting a CRUD application into 30 services.

- **Q52.10.1:** What evidence would you require before approving the split?
- **Q52.10.2:** What would you recommend?

**Q52.11 [S] (Scenario)** Two services frequently require the same transaction and are always deployed together.

- **Q52.11.1:** Would you merge them or change their interaction?
- **Q52.11.2:** What would you choose?

**Q52.12 [S] (Scenario)** Multiple services need customer data.

- **Q52.12.1:** Would you use synchronous calls, replicated data, events, or a shared database?
- **Q52.12.2:** What would you design?

**Q52.13 [S] (Scenario)** A public operation may be retried by clients and gateways.

- **Q52.13.1:** How would you design idempotency and response replay?
- **Q52.13.2:** What would you implement?

**Q52.14 [S] (Scenario)** A reporting endpoint needs data owned by ten services.

- **Q52.14.1:** How would you design the query path without runtime fan-out?
- **Q52.14.2:** What would you build?

**Q52.15 [S] (Scenario)** A team wants gRPC for every interaction.

- **Q52.15.1:** Which browser, compatibility, debugging, latency, and coupling factors would you evaluate?
- **Q52.15.2:** What would you recommend?

**Q52.16 [S] (Scenario)** A service emits very detailed internal events consumed by many teams.

- **Q52.16.1:** How would you redesign event ownership and contracts?
- **Q52.16.2:** What would you change?

**Q52.17 [S] (Scenario)** A flash sale overloads one inventory key while the rest of the system is underused.

- **Q52.17.1:** How would you handle contention and hot partitioning?
- **Q52.17.2:** What would you change?

**Q52.18 [S] (Scenario)** Autoscaling adds pods, but throughput does not improve because all instances share one constrained database.

- **Q52.18.1:** What would you change?
- **Q52.18.2:** What would you measure?

**Q52.19 [S] (Scenario)** A cache reduces latency but occasionally serves invalid business data.

- **Q52.19.1:** How would you define ownership, freshness, and invalidation?
- **Q52.19.2:** What would you change?

**Q52.20 [S] (Scenario)** A canary deployment works until it publishes an event old consumers cannot parse.

- **Q52.20.1:** How would you make deployments contract-safe?
- **Q52.20.2:** What would you change?

**Q52.21 [S] (Scenario)** An outbox publisher cannot keep up with writes.

- **Q52.21.1:** How would you scale publication while preserving required ordering?
- **Q52.21.2:** What would you change?

**Q52.22 [S] (Scenario)** A modular monolith must support independently scaling one business capability.

- **Q52.22.1:** Would you extract a service, and what boundary and migration plan would you use?
- **Q52.22.2:** What would you do first?

**Q52.23 [S] (Scenario)** A company wants microservices to make teams faster, but all releases still require a central coordination meeting.

- **Q52.23.1:** What organizational and technical coupling would you address?
- **Q52.23.2:** What would you change?

**Q52.24 [S] (Scenario)** A shared database prevents independent deployments.

- **Q52.24.1:** How would you separate ownership without a high-risk big-bang migration?
- **Q52.24.2:** What would you do?

**Q52.25 [S] (Scenario)** One user request traverses twelve services.

- **Q52.25.1:** How would you decide whether the issue is boundary design, orchestration, or query architecture?
- **Q52.25.2:** What would you change?

**Q52.26 [S] (Scenario)** Security requires browser tokens never to reach internal services.

- **Q52.26.1:** How would you design gateway, BFF, and service identity flows?
- **Q52.26.2:** What would you change?

**Q52.27 [S] (Scenario)** The business asks for exactly-once processing across services.

- **Q52.27.1:** How would you translate that request into achievable guarantees?
- **Q52.27.2:** What would you recommend?

**Q52.28 [S] (Scenario)** Hundreds of small services create excessive operational cost.

- **Q52.28.1:** How would you identify candidates to consolidate?
- **Q52.28.2:** What would you do?

**Q52.29 [S] (Scenario)** A critical service needs regional failover with minimal data loss.

- **Q52.29.1:** How would RTO, RPO, consistency, and traffic routing shape the design?
- **Q52.29.2:** What would you design?

**Q52.30 [S] (Scenario)** You are migrating a monolith while features continue shipping weekly.

- **Q52.30.1:** How would you sequence boundaries, data movement, contracts, and rollback?
- **Q52.30.2:** What would you do?

**Q52.31 [S] (Scenario)** Teams can choose any language and infrastructure, but incidents are difficult to support.

- **Q52.31.1:** Where would you standardize and where would you preserve autonomy?
- **Q52.31.2:** What would you recommend?

**Q52.32 [L] (Scenario)** You are migrating a large monolith to microservices across several teams and business units.

- **Q52.32.1:** How would you sequence decomposition, data movement, contracts, and rollback?
- **Q52.32.2:** How would you keep the system shippable throughout?
- **Q52.32.3:** How would you measure progress and risk?

**Q52.33 [L] (Scenario)** You are designing a platform for microservice teams across an enterprise.

- **Q52.33.1:** What would the platform provide, and what would it require?
- **Q52.33.2:** How would you balance standardization against team autonomy?
- **Q52.33.3:** How would you measure the platform's value?

**Q52.34 [L] (Scenario)** You are governing microservices across an enterprise with many teams, legacy systems, and regulatory obligations.

- **Q52.34.1:** What governance would you put in place?
- **Q52.34.2:** How would you handle teams that resist?
- **Q52.34.3:** How would you measure whether the governance is effective?

**Q52.35 [A] (Scenario)** You are deciding whether microservices are the right architecture for a new platform.

- **Q52.35.1:** What evidence would you require?
- **Q52.35.2:** What alternatives would you evaluate?
- **Q52.35.3:** How would you sequence adoption if microservices are chosen?

**Q52.36 [A] (Scenario)** You are designing a microservices architecture across multiple regions and regulatory boundaries.

- **Q52.36.1:** How would you handle data residency, consistency, and failover?
- **Q52.36.2:** What would you standardize, and what would you leave local?
- **Q52.36.3:** How would you measure whether the architecture is succeeding?

---

*End of question bank.*