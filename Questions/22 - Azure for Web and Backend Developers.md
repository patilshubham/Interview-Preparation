# Azure for Web and Backend Developers — Interview Question Bank

**Purpose:** A curated, interview-ready question bank covering Azure fundamentals, identity and governance, compute options, data services, networking, messaging, observability, security, cost, deployment, and enterprise architecture for software engineers, senior engineers, technical leads, and software architects. Questions are organized by topic, progress from fundamentals to architect-level reasoning, and include realistic scenario-based questions with structured follow-ups. Main questions are independently understandable; follow-ups explore depth, trade-offs, failure modes, and production implications.

**How to use:** Levels indicate the depth of reasoning expected — [J] Junior · [M] Mid · [S] Senior · [L] Lead · [A] Architect. Questions marked **(Scenario)** describe a realistic engineering situation. Questions marked **(Code)** include a snippet to read and critique. Short alternatives are optional, more conversational ways to open the same topic. This bank focuses on Azure for web and backend workloads; Docker, Kubernetes internals, CI/CD, and OS fundamentals have separate banks, though cross-references are noted where useful.

---

## Table of Contents

1. [Cloud & Azure Fundamentals](#1-cloud--azure-fundamentals)
2. [Azure Global Infrastructure](#2-azure-global-infrastructure)
3. [Resource Hierarchy & Governance](#3-resource-hierarchy--governance)
4. [Identity & Access Fundamentals](#4-identity--access-fundamentals)
5. [Compute Options & Selection](#5-compute-options--selection)
6. [App Service](#6-app-service)
7. [Azure Functions](#7-azure-functions)
8. [Containers on Azure](#8-containers-on-azure)
9. [Azure Kubernetes Service](#9-azure-kubernetes-service)
10. [Storage Services](#10-storage-services)
11. [Blob Storage](#11-blob-storage)
12. [Database Options & Selection](#12-database-options--selection)
13. [Azure SQL Database](#13-azure-sql-database)
14. [Azure Database for PostgreSQL](#14-azure-database-for-postgresql)
15. [Azure Cosmos DB](#15-azure-cosmos-db)
16. [Azure Managed Redis & Caching](#16-azure-managed-redis--caching)
17. [Networking Fundamentals](#17-networking-fundamentals)
18. [Traffic & Edge Services](#18-traffic--edge-services)
19. [API Management](#19-api-management)
20. [Messaging & Events](#20-messaging--events)
21. [Service Bus](#21-service-bus)
22. [Event Grid & Event Hubs](#22-event-grid--event-hubs)
23. [Configuration & Secrets](#23-configuration--secrets)
24. [Monitoring & Observability](#24-monitoring--observability)
25. [Deployment & Infrastructure as Code](#25-deployment--infrastructure-as-code)
26. [.NET on Azure](#26-net-on-azure)
27. [Resilience & Multi-Region Architecture](#27-resilience--multi-region-architecture)
28. [Security Architecture](#28-security-architecture)
29. [Cost & Performance Optimization](#29-cost--performance-optimization)
30. [Troubleshooting & Diagnostics](#30-troubleshooting--diagnostics)
31. [Advanced Networking & Platform Services](#31-advanced-networking--platform-services)
32. [Platform Engineering & Landing Zones](#32-platform-engineering--landing-zones)
33. [Modernization & Enterprise Architecture](#33-modernization--enterprise-architecture)
34. [Code Reading & Debugging](#34-code-reading--debugging)
35. [Scenario-Based Interviews](#35-scenario-based-interviews)

---

## 1. Cloud & Azure Fundamentals

**Q1.1 [J]** What is HTTP, and what is HTTPS?

**Q1.2 [J]** What is DNS, and how does DNS resolution work?

**Q1.3 [J]** What is TLS, and why does it matter?

**Q1.4 [J]** What is an IP address, and what is CIDR notation?

**Q1.5 [M]** What is a REST API, and what makes an API RESTful?

**Q1.6 [M]** What is a relational database, and what is a NoSQL database?

**Q1.7 [M]** What is a container, and how does it differ from a virtual machine?

**Q1.8 [S]** What is OAuth 2.0, and what is OpenID Connect?

**Q1.9 [S]** What is infrastructure as code, and why is it important?

**Q1.10 [S]** What is observability, and what are logs, metrics, and traces?

**Q1.11 [J]** What is elasticity, and what is scalability?

**Q1.12 [J]** What is high availability, and what is fault tolerance?

**Q1.13 [M]** What is a managed service, and what trade-offs does it introduce?

**Q1.14 [M]** What is consumption-based pricing, and how does it differ from reserved capacity?

**Q1.15 [S]** What is the Shared Responsibility Model, and how does it apply to different service types?

**Q1.16 [S] (Scenario)** A team expects Azure to handle all security automatically.

- **Q1.16.1:** What misunderstanding exists?
- **Q1.16.2:** How would you clarify responsibility boundaries between Azure and the application team?

**Q1.17 [L] (Scenario)** You are evaluating managed versus self-managed services for a workload.

- **Q1.17.1:** What factors drive the choice?
- **Q1.17.2:** How would you sequence migration to a managed service if the choice is correct?

**Q1.18 [A] (Scenario)** You are governing cloud adoption across an enterprise.

- **Q1.18.1:** What governance would you put in place?
- **Q1.18.2:** How would you balance standardization against team autonomy?

---

## 2. Azure Global Infrastructure

**Q2.1 [J]** What is an Azure region, and what is a geography?

**Q2.2 [J]** What is an Availability Zone, and why does it matter?

**Q2.3 [M]** What is a region pair, and how does it affect disaster recovery?

**Q2.4 [M]** What is a regional service, and what is a global service?

**Q2.5 [S]** How do service limits and quotas affect architecture, and how would you plan for them?

**Q2.6 [S] (Scenario)** A workload requires 99.99% availability.

- **Q2.6.1:** Which regional and zonal capabilities must exist?
- **Q2.6.2:** How would you verify the target is achievable?

**Q2.7 [L] (Scenario)** You are choosing regions for a multi-region deployment.

- **Q2.7.1:** What factors matter beyond latency?
- **Q2.7.2:** How would you handle data residency?

**Q2.8 [A] (Scenario)** You are governing regional strategy across an enterprise.

- **Q2.8.1:** What would you standardize?
- **Q2.8.2:** How would you handle teams that need unapproved regions?

---

## 3. Resource Hierarchy & Governance

**Q3.1 [J]** What is a Microsoft Entra tenant, and what is a subscription?

**Q3.2 [J]** What is a resource group, and what is a resource?

**Q3.3 [M]** What is a management group, and how does policy inheritance work?

**Q3.4 [M]** What are tags, and how would you use them?

**Q3.5 [S] (Scenario)** A company has one subscription for everything.

- **Q3.5.1:** What risks exist?
- **Q3.5.2:** How would you restructure subscriptions?

**Q3.6 [S] (Scenario)** A team cannot identify who owns a resource.

- **Q3.6.1:** How would tagging and naming standards help?
- **Q3.6.2:** How would you enforce them?

**Q3.7 [S]** How do you organize subscriptions for a workload, and what factors matter?

**Q3.8 [L] (Scenario)** You are designing resource hierarchy for an enterprise.

- **Q3.8.1:** How would you structure tenants, management groups, and subscriptions?
- **Q3.8.2:** How would you handle acquisitions?

**Q3.9 [A] (Scenario)** You are governing resource organization across an enterprise.

- **Q3.9.1:** What governance would you put in place?
- **Q3.9.2:** How would you measure compliance?

---

## 4. Identity & Access Fundamentals

**Q4.1 [J]** What is Microsoft Entra ID, and how does it differ from on-premises Active Directory?

**Q4.2 [J]** What is a user, and what is a group?

**Q4.3 [J]** What is a service principal, and what is a managed identity?

**Q4.4 [M]** What is Azure RBAC, and what is a role assignment?

**Q4.5 [M]** What is a scope, and how does inheritance work?

**Q4.6 [M]** What is least privilege, and why is it important?

**Q4.7 [S]** How do system-assigned and user-assigned managed identities differ, and when would you use each?

**Q4.8 [S]** What is multi-factor authentication, and how would you enforce it?

**Q4.9 [S] (Scenario)** An application uses a client secret to access Azure resources.

- **Q4.9.1:** How would you migrate to managed identity?
- **Q4.9.2:** What would you change about the deployment pipeline?

**Q4.10 [S]** What is workforce federation, customer identity, managed workload identity, cross-tenant access, Privileged Identity Management, and break-glass access?

**Q4.11 [S] (Scenario)** Security wants centralized controls while teams need deployment autonomy.

- **Q4.11.1:** Which tenant, subscription, policy, identity, and platform boundaries provide both?
- **Q4.11.2:** How would you design the model?

**Q4.12 [L] (Scenario)** You are designing identity architecture for a workload.

- **Q4.12.1:** How would you handle user identity, service identity, and workload identity separately?
- **Q4.12.2:** How would you sequence adoption?

**Q4.13 [L] (Scenario)** You are designing identity architecture across a platform.

- **Q4.13.1:** What would you standardize across workforce, customer, and workload identity?
- **Q4.13.2:** How would you handle multi-tenant requirements?

**Q4.14 [A] (Scenario)** You are governing identity across an enterprise.

- **Q4.14.1:** What governance would you put in place?
- **Q4.14.2:** How would you measure effectiveness?

---

## 5. Compute Options & Selection

**Q5.1 [J]** What is Azure App Service, and what is Azure Functions?

**Q5.2 [J]** What is Azure Container Apps, and what is Azure Kubernetes Service?

**Q5.3 [J]** What is a virtual machine, and when would you use one?

**Q5.4 [M]** How do you choose between App Service and Container Apps, and what factors matter?

**Q5.5 [M]** How do you choose between Functions and Container Apps, and what workload characteristics matter?

**Q5.6 [S]** What requirements justify AKS, and what operational complexity does it introduce?

**Q5.7 [S] (Scenario)** A small API team is considering AKS.

- **Q5.7.1:** What alternatives should be evaluated first?
- **Q5.7.2:** What evidence would justify AKS?

**Q5.8 [S] (Scenario)** A workload has unpredictable traffic spikes.

- **Q5.8.1:** Which compute options scale most efficiently?
- **Q5.8.2:** What would you measure to compare them?

**Q5.9 [S] (Scenario)** A team wants AKS mainly because it is considered the enterprise standard.

- **Q5.9.1:** Which requirements justify its operational complexity?
- **Q5.9.2:** What would you recommend?

**Q5.10 [L] (Scenario)** You are designing a compute strategy for a product.

- **Q5.10.1:** How would you balance operational cost against capability?
- **Q5.10.2:** How would you handle workloads that span multiple compute models?

**Q5.11 [A] (Scenario)** You are governing compute choices across an enterprise.

- **Q5.11.1:** What standards would you set?
- **Q5.11.2:** How would you handle teams that resist?

---

## 6. App Service

**Q6.1 [J]** What is an App Service plan, and what is a Web App?

**Q6.2 [J]** What is a runtime stack, and what is an application setting?

**Q6.3 [M]** What is a deployment slot, and how does a slot swap work?

**Q6.4 [M]** What is scale up, and what is scale out?

**Q6.5 [S]** What is Always On, and why does it matter?

**Q6.6 [S]** What is a Health Check, and how does it work?

**Q6.7 [S] (Scenario)** An ASP.NET Core API on App Service returns intermittent 503 responses during traffic spikes.

- **Q6.7.1:** How would you inspect plan capacity, autoscale, health, and downstream limits?
- **Q6.7.2:** What would you change?

**Q6.8 [S] (Scenario)** A deployment-slot swap moves a production connection string into staging.

- **Q6.8.1:** Which slot-setting and release controls were missing?
- **Q6.8.2:** What would you fix?

**Q6.9 [S]** What is instance warm-up, and why does it matter?

**Q6.10 [S]** How do you choose an autoscale signal, and what factors matter?

**Q6.11 [S]** What is per-app scaling, and how does it differ from plan-level scaling?

**Q6.12 [S]** What is zone-redundant hosting, and how does it work?

**Q6.13 [L] (Scenario)** You are designing App Service for a production workload.

- **Q6.13.1:** What plan, slots, scaling, and health settings would you standardize?
- **Q6.13.2:** How would you handle release strategy?

**Q6.14 [A] (Scenario)** You are standardizing App Service across an enterprise.

- **Q6.14.1:** What would you enforce, and what would you recommend?
- **Q6.14.2:** How would you handle teams with unusual needs?

---

## 7. Azure Functions

**Q7.1 [J]** What is a trigger, and what is a binding?

**Q7.2 [J]** What is a Function App, and what is a hosting plan?

**Q7.3 [M]** What is stateless execution, and why does it matter?

**Q7.4 [M]** What is an execution timeout, and how would you handle long-running work?

**Q7.5 [S]** What is a cold start, and how would you mitigate it?

**Q7.6 [S]** How does scaling work for Functions, and what limits exist?

**Q7.7 [S] (Scenario)** A Function times out even though its own computation is quick.

- **Q7.7.1:** How would you investigate trigger behavior, dependencies, networking, and connection reuse?
- **Q7.7.2:** What would you fix?

**Q7.8 [S] (Scenario)** Function scaling opens too many Azure SQL connections.

- **Q7.8.1:** Which host concurrency, pooling, and architectural controls would you apply?
- **Q7.8.2:** What would you change?

**Q7.9 [S]** What are trigger-specific delivery semantics, host instance scaling, concurrency controls, and batch processing?

**Q7.10 [S]** What is partial-failure behavior, duplicate invocation, Durable Functions orchestration determinism, storage-provider dependencies, and idempotent activity design?

**Q7.11 [S] (Scenario)** A Durable Functions orchestration behaves differently during replay.

- **Q7.11.1:** Which nondeterministic code should move into activities?
- **Q7.11.2:** What would you fix?

**Q7.12 [L] (Scenario)** You are designing a Function App for production.

- **Q7.12.1:** What hosting plan, concurrency, networking, and connection settings would you standardize?
- **Q7.12.2:** How would you handle long-running work?

**Q7.13 [L] (Scenario)** You are designing reliable event-driven processing.

- **Q7.13.1:** What patterns would you standardize for idempotency and retries?
- **Q7.13.2:** How would you test reliability?

**Q7.14 [A] (Scenario)** You are governing Functions across an enterprise.

- **Q7.14.1:** What governance would you put in place?
- **Q7.14.2:** How would you measure effectiveness?

**Q7.15 [A] (Scenario)** You are governing event-driven architecture across an enterprise.

- **Q7.15.1:** What standards would you set?
- **Q7.15.2:** How would you handle teams that resist?

---

## 8. Containers on Azure

**Q8.1 [J]** What is Azure Container Registry, and what is a container image?

**Q8.2 [J]** What is a Container App, and what is a revision?

**Q8.3 [M]** What is a Container Apps environment, and what is ingress?

**Q8.4 [M]** What is a scale rule, and how does scale to zero work?

**Q8.5 [S]** What is the difference between a revision and a deployment slot?

**Q8.6 [S]** How does traffic splitting work in Container Apps?

**Q8.7 [S] (Scenario)** A Container App revision starts successfully but receives no traffic.

- **Q8.7.1:** Which ingress, target port, health probe, and traffic-weight settings would you inspect?
- **Q8.7.2:** What would you change?

**Q8.8 [S] (Scenario)** A Container App scales to zero and its first request violates the latency target.

- **Q8.8.1:** Would minimum replicas, prewarming, or another hosting model fit better?
- **Q8.8.2:** What would you recommend?

**Q8.9 [S]** What is KEDA-based scaling in Container Apps, and how does it work?

**Q8.10 [S]** How does revision traffic and rollback work?

**Q8.11 [S]** How would you protect downstream capacity?

**Q8.12 [L] (Scenario)** You are designing container hosting for a workload.

- **Q8.12.1:** Which host, scaling, and ingress settings would you standardize?
- **Q8.12.2:** How would you handle cold start?

**Q8.13 [A] (Scenario)** You are governing container platforms across an enterprise.

- **Q8.13.1:** What would you standardize?
- **Q8.13.2:** How would you handle teams with different container needs?

---

## 9. Azure Kubernetes Service

**Q9.1 [J]** What is Kubernetes, and what is a pod?

**Q9.2 [M]** What is a node pool, and what is a cluster?

**Q9.3 [M]** What is a deployment in Kubernetes, and what is a service?

**Q9.4 [S]** What is ingress, and how does it work in AKS?

**Q9.5 [S]** What is a namespace, and how would you use them?

**Q9.6 [S] (Scenario)** An AKS proposal adds substantial operational work for a small API estate.

- **Q9.6.1:** Which App Service or Container Apps requirements should be evaluated first?
- **Q9.6.2:** What would you recommend?

**Q9.7 [L] (Scenario)** You are deciding when to recommend AKS over managed alternatives.

- **Q9.7.1:** What requirements justify AKS?
- **Q9.7.2:** How would you sequence adoption?

**Q9.8 [A] (Scenario)** You are governing Kubernetes adoption across an enterprise.

- **Q9.8.1:** What governance would you put in place?
- **Q9.8.2:** How would you handle teams that resist?

---

## 10. Storage Services

**Q10.1 [J]** What is a storage account, and what is Blob Storage?

**Q10.2 [J]** What is Azure Files, and what is Queue Storage?

**Q10.3 [M]** What is Table Storage, and what is a managed disk?

**Q10.4 [M]** How do you choose between Blob, Files, and Disks, and what access patterns matter?

**Q10.5 [S]** What are block blobs, append blobs, and page blobs?

**Q10.6 [S] (Scenario)** A workload needs shared file access across multiple VMs.

- **Q10.6.1:** Which storage service would you choose?
- **Q10.6.2:** What would you consider about protocol, performance, and cost?

**Q10.7 [L] (Scenario)** You are designing storage for a web application.

- **Q10.7.1:** How would you choose between services for different data types?
- **Q10.7.2:** How would you handle lifecycle and access control?

**Q10.8 [A] (Scenario)** You are governing storage across an enterprise.

- **Q10.8.1:** What governance would you put in place?
- **Q10.8.2:** How would you measure compliance?

---

## 11. Blob Storage

**Q11.1 [J]** What is a container, and what is a blob?

**Q11.2 [J]** What is a virtual directory, and how does it differ from a real directory?

**Q11.3 [M]** What is an access tier, and what is lifecycle management?

**Q11.4 [M]** What is versioning, and what is soft delete?

**Q11.5 [S]** What is a Shared Access Signature, and how does it work?

**Q11.6 [S]** What is a User Delegation SAS, and how does it differ from an account SAS?

**Q11.7 [S]** What is public-access prevention, and why is it important?

**Q11.8 [S] (Scenario)** Users can download private blobs after a long-lived SAS leaks.

- **Q11.8.1:** How would user-delegation SAS, short expiry, scope, and revocation improve the design?
- **Q11.8.2:** What would you change?

**Q11.9 [S] (Scenario)** Large browser uploads overwhelm the web application.

- **Q11.9.1:** How would direct block-blob upload change the request path?
- **Q11.9.2:** What would you implement?

**Q11.10 [L] (Scenario)** You are designing Blob Storage for a web application.

- **Q11.10.1:** What would you standardize for access, lifecycle, and upload patterns?
- **Q11.10.2:** How would you handle sensitive data?

**Q11.11 [A] (Scenario)** You are governing Blob Storage across an enterprise.

- **Q11.11.1:** What standards would you set?
- **Q11.11.2:** How would you handle teams that resist?

---

## 12. Database Options & Selection

**Q12.1 [J]** What is Azure SQL Database, and what is Azure Database for PostgreSQL?

**Q12.2 [J]** What is Azure Cosmos DB, and what is Azure Managed Redis?

**Q12.3 [M]** When would you choose a relational database, and when would you choose a document database?

**Q12.4 [M]** What is a key-value store, and when would you use one?

**Q12.5 [S]** How do you choose between Azure SQL and Cosmos DB, and what workload characteristics matter?

**Q12.6 [S] (Scenario)** A workload needs global distribution with low latency.

- **Q12.6.1:** Which database options would you evaluate?
- **Q12.6.2:** What trade-offs would you explain?

**Q12.7 [L] (Scenario)** You are designing a data strategy for a web application.

- **Q12.7.1:** How would you assign data to the right store?
- **Q12.7.2:** How would you handle consistency and operational concerns?

**Q12.8 [A] (Scenario)** You are governing database choices across an enterprise.

- **Q12.8.1:** What governance would you put in place?
- **Q12.8.2:** How would you handle teams that resist?

---

## 13. Azure SQL Database

**Q13.1 [J]** What is a service tier, and what is a compute tier?

**Q13.2 [M]** What is zone redundancy, and why does it matter?

**Q13.3 [M]** What is point-in-time restore, and how does it work?

**Q13.4 [S]** What is geo-replication, and what is a failover group?

**Q13.5 [S]** What is connection pooling, and why is it important?

**Q13.6 [S] (Scenario)** Azure SQL CPU is low, but requests fail because the connection pool is exhausted.

- **Q13.6.1:** Which transaction, pooling, and application patterns would you inspect?
- **Q13.6.2:** What would you change?

**Q13.7 [S] (Scenario)** A geo-replicated Azure SQL secondary returns stale data after a write.

- **Q13.7.1:** Which consistency requirement should determine the read endpoint?
- **Q13.7.2:** What would you change?

**Q13.8 [S] (Scenario)** A failover group switches regions, but application errors continue.

- **Q13.8.1:** How should DNS, retries, pools, and idempotency behave?
- **Q13.8.2:** What would you fix?

**Q13.9 [S] (Scenario)** A schema migration locks a large production table.

- **Q13.9.1:** How would expand-and-contract deployment reduce the risk?
- **Q13.9.2:** What would you change?

**Q13.10 [S]** What is a connection limit, a worker limit, Query Store, an execution plan, and read scale-out?

**Q13.11 [S]** What is an elastic pool, and when would you use one?

**Q13.12 [S]** What is geo-replication lag, and how would you monitor it?

**Q13.13 [S]** What is online schema evolution, retry and transaction boundaries, and restore testing?

**Q13.14 [L] (Scenario)** You are designing Azure SQL for a production workload.

- **Q13.14.1:** What tier, HA, and scaling settings would you standardize?
- **Q13.14.2:** How would you handle schema migration?

**Q13.15 [L] (Scenario)** You are designing Azure SQL for high performance.

- **Q13.15.1:** How would you identify and remove bottlenecks?
- **Q13.15.2:** How would you test performance?

**Q13.16 [A] (Scenario)** You are governing Azure SQL across an enterprise.

- **Q13.16.1:** What governance would you put in place?
- **Q13.16.2:** How would you measure compliance?

**Q13.17 [A] (Scenario)** You are governing database performance across an enterprise.

- **Q13.17.1:** What standards would you set?
- **Q13.17.2:** How would you handle teams that resist?

---

## 14. Azure Database for PostgreSQL

**Q14.1 [J]** What is a flexible server, and what is a single server?

**Q14.2 [M]** What is high availability, and how does it work?

**Q14.3 [M]** What is a read replica, and when would you use one?

**Q14.4 [S]** What is connection pooling, and how does PgBouncer help?

**Q14.5 [S] (Scenario)** A PostgreSQL workload has high read traffic.

- **Q14.5.1:** How would you scale reads?
- **Q14.5.2:** What consistency trade-offs arise?

**Q14.6 [S] (Scenario)** A migration from on-premises PostgreSQL is planned.

- **Q14.6.1:** What compatibility and operational factors matter?
- **Q14.6.2:** How would you sequence the migration?

**Q14.7 [L] (Scenario)** You are designing PostgreSQL for a production workload.

- **Q14.7.1:** What HA, scaling, and pooling settings would you standardize?
- **Q14.7.2:** How would you test the design?

**Q14.8 [A] (Scenario)** You are governing PostgreSQL across an enterprise.

- **Q14.8.1:** What governance would you put in place?
- **Q14.8.2:** How would you handle teams that resist?

---

## 15. Azure Cosmos DB

**Q15.1 [J]** What is a container, and what is an item?

**Q15.2 [J]** What is a partition key, and why is it important?

**Q15.3 [M]** What is a Request Unit, and how is it consumed?

**Q15.4 [M]** What is a consistency level, and how do they differ?

**Q15.5 [S]** What is a logical partition, and what is a physical partition?

**Q15.6 [S]** What is a point read, and why is it more efficient than a query?

**Q15.7 [S]** What is an indexing policy, and how would you customize it?

**Q15.8 [S]** What is optimistic concurrency, and how do ETags support it?

**Q15.9 [S] (Scenario)** Cosmos DB returns frequent 429 responses despite low average usage.

- **Q15.9.1:** How would partition keys, hot partitions, and Request Units explain it?
- **Q15.9.2:** What would you fix?

**Q15.10 [S] (Scenario)** A Cosmos DB cross-partition query works in testing but becomes expensive in production.

- **Q15.10.1:** How would access patterns and partition design change?
- **Q15.10.2:** What would you change?

**Q15.11 [S] (Scenario)** Concurrent Cosmos DB updates overwrite each other.

- **Q15.11.1:** How would ETags and conditional writes prevent lost updates?
- **Q15.11.2:** What would you implement?

**Q15.12 [S]** What are hierarchical partition keys, synthetic partition keys, autoscale throughput, query fan-out, global secondary indexing alternatives, multi-region writes, conflict resolution, session-token propagation, Change Feed Processor, and integrated cache?

**Q15.13 [L] (Scenario)** You are designing Cosmos DB for a production workload.

- **Q15.13.1:** How would you choose partition keys and consistency?
- **Q15.13.2:** How would you handle hot partitions and cost?

**Q15.14 [L] (Scenario)** You are designing Cosmos DB for global scale.

- **Q15.14.1:** How would you handle multi-region writes and conflicts?
- **Q15.14.2:** How would you test the design?

**Q15.15 [A] (Scenario)** You are governing Cosmos DB across an enterprise.

- **Q15.15.1:** What governance would you put in place?
- **Q15.15.2:** How would you measure compliance?

---

## 16. Azure Managed Redis & Caching

**Q16.1 [J]** What is a cache, and why is caching important?

**Q16.2 [M]** What is the cache-aside pattern, and how does it work?

**Q16.3 [M]** What is expiration, and what is invalidation?

**Q16.4 [S]** What is a cache stampede, and how would you prevent it?

**Q16.5 [S]** What is session state, and what are the trade-offs of storing it in cache?

**Q16.6 [S] (Scenario)** A cache is used for session state but sessions are lost during failover.

- **Q16.6.1:** How would you redesign session management?
- **Q16.6.2:** What would you change?

**Q16.7 [L] (Scenario)** You are designing caching for a web application.

- **Q16.7.1:** What would you cache, and what would you keep out of cache?
- **Q16.7.2:** How would you handle invalidation?

**Q16.8 [A] (Scenario)** You are governing caching across an enterprise.

- **Q16.8.1:** What standards would you set?
- **Q16.8.2:** How would you handle teams that resist?

---

## 17. Networking Fundamentals

**Q17.1 [J]** What is a Virtual Network, and what is a subnet?

**Q17.2 [J]** What is a Network Security Group, and what is a route table?

**Q17.3 [M]** What is a public IP address, and what is a NAT Gateway?

**Q17.4 [M]** What is a Private Endpoint, and how does it differ from a Service Endpoint?

**Q17.5 [S]** What is VNet peering, and how does it work?

**Q17.6 [S]** What is a Private DNS zone, and why is it important?

**Q17.7 [S] (Scenario)** An App Service with VNet Integration cannot be reached privately from the VNet.

- **Q17.7.1:** What misunderstanding exists between outbound integration and inbound Private Endpoint?
- **Q17.7.2:** What would you change?

**Q17.8 [S] (Scenario)** A service resolves a Private Endpoint to its public address.

- **Q17.8.1:** Which Private DNS link and name-resolution path would you inspect?
- **Q17.8.2:** What would you fix?

**Q17.9 [S] (Scenario)** An application in a subnet cannot reach the internet after forced tunneling.

- **Q17.9.1:** How would routes, firewall policy, NAT, and DNS explain it?
- **Q17.9.2:** What would you change?

**Q17.10 [S] (Scenario)** Cloud clients intermittently exhaust outbound connections.

- **Q17.10.1:** How would SNAT ports, connection reuse, NAT Gateway, and private endpoints affect the diagnosis?
- **Q17.10.2:** What would you change?

**Q17.11 [L] (Scenario)** You are designing networking for a web application.

- **Q17.11.1:** What topology, security, and DNS design would you standardize?
- **Q17.11.2:** How would you handle on-premises connectivity?

**Q17.12 [A] (Scenario)** You are governing networking across an enterprise.

- **Q17.12.1:** What governance would you put in place?
- **Q17.12.2:** How would you handle teams with unusual networking needs?

---

## 18. Traffic & Edge Services

**Q18.1 [J]** What is Azure Front Door, and what is Application Gateway?

**Q18.2 [J]** What is Azure Load Balancer, and what is API Management?

**Q18.3 [M]** What is Azure DNS, and how does it work?

**Q18.4 [M]** How do you choose between Front Door and Application Gateway, and what factors matter?

**Q18.5 [S]** What is a Web Application Firewall, and when is it needed?

**Q18.6 [S]** What is TLS termination, and where should it occur?

**Q18.7 [S] (Scenario)** Front Door marks an origin unhealthy while direct requests succeed.

- **Q18.7.1:** Which host header, certificate, path, and probe behavior would you verify?
- **Q18.7.2:** What would you fix?

**Q18.8 [S] (Scenario)** Application Gateway returns 502 for healthy application instances.

- **Q18.8.1:** Which backend protocol, probe, DNS, and timeout evidence would you inspect?
- **Q18.8.2:** What would you change?

**Q18.9 [S] (Scenario)** Front Door serves stale static assets after deployment.

- **Q18.9.1:** How would immutable asset names and cache policy change the release model?
- **Q18.9.2:** What would you change?

**Q18.10 [L] (Scenario)** You are designing traffic routing for a web application.

- **Q18.10.1:** How would you choose between Front Door, Application Gateway, and Load Balancer?
- **Q18.10.2:** How would you handle multi-region routing?

**Q18.11 [A] (Scenario)** You are governing edge services across an enterprise.

- **Q18.11.1:** What standards would you set?
- **Q18.11.2:** How would you handle teams that resist?

---

## 19. API Management

**Q19.1 [J]** What is an API, and what is an operation?

**Q19.2 [M]** What is a product, and what is a subscription?

**Q19.3 [M]** What is a policy, and how does it work?

**Q19.4 [S]** What is JWT validation, and how would you configure it?

**Q19.5 [S]** What is rate limiting, and what is a quota?

**Q19.6 [S]** What is request transformation, and when would you use it?

**Q19.7 [S]** What is caching in API Management, and how does it work?

**Q19.8 [S] (Scenario)** An API Management subscription key is treated as end-user authentication.

- **Q19.8.1:** What security boundary is missing?
- **Q19.8.2:** What would you change?

**Q19.9 [L] (Scenario)** You are designing API Management for a platform.

- **Q19.9.1:** What policies, products, and security settings would you standardize?
- **Q19.9.2:** How would you handle teams that need different policies?

**Q19.10 [A] (Scenario)** You are governing APIs across an enterprise.

- **Q19.10.1:** What governance would you put in place?
- **Q19.10.2:** How would you measure compliance?

---

## 20. Messaging & Events

**Q20.1 [J]** What is Service Bus, and what is Event Grid?

**Q20.2 [J]** What is Event Hubs, and what is Queue Storage?

**Q20.3 [M]** What is a queue, and what is publish-subscribe?

**Q20.4 [M]** What is an event stream, and how does it differ from a queue?

**Q20.5 [S]** How do you choose between Service Bus, Event Grid, Event Hubs, and Queue Storage, and what delivery, ordering, and replay needs matter?

**Q20.6 [S] (Scenario)** A workload needs ordered message processing.

- **Q20.6.1:** Which service and features would you use?
- **Q20.6.2:** What trade-offs would you explain?

**Q20.7 [L] (Scenario)** You are designing messaging for a distributed application.

- **Q20.7.1:** How would you choose services and patterns?
- **Q20.7.2:** How would you handle reliability?

**Q20.8 [A] (Scenario)** You are governing messaging across an enterprise.

- **Q20.8.1:** What standards would you set?
- **Q20.8.2:** How would you handle teams that resist?

---

## 21. Service Bus

**Q21.1 [J]** What is a queue, and what is a topic?

**Q21.2 [J]** What is a subscription, and how does it differ from a queue?

**Q21.3 [M]** What is peek-lock receive mode, and how does it work?

**Q21.4 [M]** What is a dead-letter queue, and when does a message go there?

**Q21.5 [S]** What is lock duration, and what happens when a lock expires?

**Q21.6 [S]** What is duplicate detection, and how does it differ from consumer idempotency?

**Q21.7 [S]** What are sessions, and when would you use them?

**Q21.8 [S] (Scenario)** A Service Bus consumer processes the same payment message twice.

- **Q21.8.1:** How would idempotency and lock duration address different causes?
- **Q21.8.2:** What would you fix?

**Q21.9 [S] (Scenario)** A message lock expires during slow processing and another instance receives the message.

- **Q21.9.1:** How should renewal and handler duration be designed?
- **Q21.9.2:** What would you change?

**Q21.10 [S] (Scenario)** A dead-letter queue grows for hours without an alert.

- **Q21.10.1:** What telemetry, replay, and operator workflow should exist?
- **Q21.10.2:** What would you implement?

**Q21.11 [L] (Scenario)** You are designing Service Bus for a production workload.

- **Q21.11.1:** What queue, topic, session, and error-handling patterns would you standardize?
- **Q21.11.2:** How would you handle poison messages?

**Q21.12 [A] (Scenario)** You are governing Service Bus across an enterprise.

- **Q21.12.1:** What governance would you put in place?
- **Q21.12.2:** How would you measure effectiveness?

---

## 22. Event Grid & Event Hubs

**Q22.1 [J]** What is an event, a publisher, and a subscriber?

**Q22.2 [M]** What is an event subscription, and what is filtering?

**Q22.3 [M]** What is a partition, and what is a consumer group?

**Q22.4 [S]** What is checkpointing, and how does it work?

**Q22.5 [S]** What is Capture, and when would you use it?

**Q22.6 [S] (Scenario)** Event Grid delivers duplicate or out-of-order notifications.

- **Q22.6.1:** What assumptions must the handler avoid?
- **Q22.6.2:** What would you change?

**Q22.7 [S] (Scenario)** One Event Hubs partition is overloaded because a single customer produces most events.

- **Q22.7.1:** How would partition-key design change?
- **Q22.7.2:** What would you fix?

**Q22.8 [L] (Scenario)** You are designing event-driven architecture.

- **Q22.8.1:** How would you choose between Event Grid and Event Hubs?
- **Q22.8.2:** How would you handle reliability and ordering?

**Q22.9 [A] (Scenario)** You are governing events across an enterprise.

- **Q22.9.1:** What standards would you set?
- **Q22.9.2:** How would you handle teams that resist?

---

## 23. Configuration & Secrets

**Q23.1 [J]** What is an application setting, and what is a connection string?

**Q23.2 [J]** What is Azure Key Vault, and what is Azure App Configuration?

**Q23.3 [M]** What is a secret, a key, and a certificate?

**Q23.4 [M]** What is a Key Vault reference, and how does it work?

**Q23.5 [S]** What is a managed identity, and how does it access Key Vault?

**Q23.6 [S]** What is secret rotation, and how would you automate it?

**Q23.7 [S] (Scenario)** An application has secrets in source code.

- **Q23.7.1:** How would you remediate?
- **Q23.7.2:** How would you prevent recurrence?

**Q23.8 [S] (Scenario)** A Key Vault firewall change blocks production during secret refresh.

- **Q23.8.1:** How would caching, private access, and rollout controls reduce impact?
- **Q23.8.2:** What would you fix?

**Q23.9 [L] (Scenario)** You are designing configuration and secret management.

- **Q23.9.1:** What would you standardize for configuration, secrets, and rotation?
- **Q23.9.2:** How would you handle teams with different approaches?

**Q23.10 [A] (Scenario)** You are governing secrets across an enterprise.

- **Q23.10.1:** What governance would you put in place?
- **Q23.10.2:** How would you handle regulated workloads?

---

## 24. Monitoring & Observability

**Q24.1 [J]** What is Azure Monitor, and what is Application Insights?

**Q24.2 [J]** What is a Log Analytics workspace, and what is an alert?

**Q24.3 [M]** What is the Activity Log, and how does it differ from application logs?

**Q24.4 [M]** What is a metric, and what is a trace?

**Q24.5 [S]** What is distributed tracing, and how does it work?

**Q24.6 [S]** What is KQL, and how would you use it?

**Q24.7 [S]** What is sampling, and how does adaptive sampling work?

**Q24.8 [S] (Scenario)** API latency rises, but average response time remains normal.

- **Q24.8.1:** How would Application Insights percentiles and dependency traces reveal tail latency?
- **Q24.8.2:** What would you investigate?

**Q24.9 [S] (Scenario)** Adaptive sampling hides rare critical failures.

- **Q24.9.1:** Which telemetry should remain unsampled or use separate metrics?
- **Q24.9.2:** What would you change?

**Q24.10 [S] (Scenario)** Log Analytics cost doubles after a release.

- **Q24.10.1:** How would table volume, verbosity, retention, and data-collection rules identify the cause?
- **Q24.10.2:** What would you change?

**Q24.11 [S] (Scenario)** An alert fires during every deployment and responders ignore it.

- **Q24.11.1:** How would thresholds, deployment annotations, and runbooks improve it?
- **Q24.11.2:** What would you change?

**Q24.12 [S]** What is a service-level indicator, a service-level objective, high-cardinality controls, Log Analytics table plans, retention, workspace topology, cross-resource correlation, and deployment markers?

**Q24.13 [L] (Scenario)** You are designing observability for a web application.

- **Q24.13.1:** What telemetry, sampling, and alerting would you standardize?
- **Q24.13.2:** How would you balance cost against diagnostic value?

**Q24.14 [L] (Scenario)** You are designing observability at scale.

- **Q24.14.1:** How would you handle workspace topology, sampling, and cost?
- **Q24.14.2:** How would you avoid alert fatigue?

**Q24.15 [A] (Scenario)** You are governing observability across an enterprise.

- **Q24.15.1:** What governance would you put in place?
- **Q24.15.2:** How would you handle regulated workloads?

---

## 25. Deployment & Infrastructure as Code

**Q25.1 [J]** What is an immutable artifact, and why is immutability important?

**Q25.2 [J]** What is a container image, and how is it versioned?

**Q25.3 [M]** What is a deployment slot, and what is a revision?

**Q25.4 [M]** What is infrastructure as code, and why is it important?

**Q25.5 [S]** What is Bicep, what is an ARM template, and what is Terraform?

**Q25.6 [S]** What is a what-if deployment, and how does it work?

**Q25.7 [S]** What is blue-green deployment, and what is canary deployment?

**Q25.8 [S]** How do application and database deployments remain backward compatible?

**Q25.9 [S]** What is a slot swap, and what is warm-up?

**Q25.10 [S]** What is Container Apps revision traffic, and what are Front Door weighted origins?

**Q25.11 [S]** What are feature flags, backward-compatible API changes, backward-compatible schema changes, automated health evaluation, infrastructure rollback limits, and disaster-recovery deployment parity?

**Q25.12 [S] (Scenario)** A deployment-slot swap moves a production connection string into staging.

- **Q25.12.1:** Which slot-setting and release controls were missing?
- **Q25.12.2:** What would you fix?

**Q25.13 [L] (Scenario)** You are designing a deployment strategy.

- **Q25.13.1:** What would you standardize for artifacts, slots, IaC, and health gates?
- **Q25.13.2:** How would you handle regulated workloads?

**Q25.14 [L] (Scenario)** You are designing advanced deployment for a workload.

- **Q25.14.1:** How would you handle slot swap, warm-up, feature flags, and health evaluation?
- **Q25.14.2:** How would you test the design?

**Q25.15 [A] (Scenario)** You are governing deployments across an enterprise.

- **Q25.15.1:** What governance would you put in place?
- **Q25.15.2:** How would you measure effectiveness?

---

## 26. .NET on Azure

**Q26.1 [J]** What is the Azure SDK for .NET, and what is `Azure.Identity`?

**Q26.2 [M]** What is `DefaultAzureCredential`, and how does it find a credential?

**Q26.3 [M]** How do you deploy ASP.NET Core to App Service, and how do you deploy to Container Apps?

**Q26.4 [S]** How should Azure SDK clients be reused, and why does it matter?

**Q26.5 [S]** How should EF Core connection pooling interact with Azure SQL limits?

**Q26.6 [S]** How should a .NET Service Bus consumer handle duplicate delivery?

**Q26.7 [S] (Scenario)** An ASP.NET Core service creates a new `BlobServiceClient` for every request.

- **Q26.7.1:** What connection and resource issues can client reuse prevent?
- **Q26.7.2:** What would you change?

**Q26.8 [S] (Scenario)** `DefaultAzureCredential` selects an unexpected developer credential locally.

- **Q26.8.1:** How would you make local identity behavior explicit without changing production code?
- **Q26.8.2:** What would you change?

**Q26.9 [S] (Scenario)** EF Core transient retries repeat an operation that also sends a Service Bus message.

- **Q26.9.1:** How would transaction and idempotency boundaries change?
- **Q26.9.2:** What would you fix?

**Q26.10 [S] (Scenario)** A .NET isolated Function stores database and SDK clients in reusable services.

- **Q26.10.1:** Which state is safe across invocations?
- **Q26.10.2:** What would you change?

**Q26.11 [S] (Scenario)** A Container App ignores its termination signal and drops requests during revision rollout.

- **Q26.11.1:** How should ASP.NET Core graceful shutdown work?
- **Q26.11.2:** What would you fix?

**Q26.12 [S] (Scenario)** A Service Bus processor abandons messages after cancellation and repeatedly redelivers them.

- **Q26.12.1:** How should settlement, lock renewal, and shutdown coordinate?
- **Q26.12.2:** What would you change?

**Q26.13 [S] (Scenario)** App Configuration refresh causes a burst of Key Vault requests.

- **Q26.13.1:** How should caching and refresh intervals be designed?
- **Q26.13.2:** What would you change?

**Q26.14 [S] (Scenario)** An ASP.NET Core API must choose between App Service, Container Apps, and Functions.

- **Q26.14.1:** Which workload and operational characteristics decide?
- **Q26.14.2:** What would you recommend?

**Q26.15 [L] (Scenario)** You are designing a .NET application for Azure.

- **Q26.15.1:** What SDK, identity, resilience, and telemetry patterns would you standardize?
- **Q26.15.2:** How would you handle the mix of App Service, Container Apps, and Functions?

**Q26.16 [A] (Scenario)** You are standardizing .NET on Azure across an enterprise.

- **Q26.16.1:** What would you enforce, and what would you recommend?
- **Q26.16.2:** How would you handle teams that resist?

---

## 27. Resilience & Multi-Region Architecture

**Q27.1 [J]** What is a retry, and why is it important?

**Q27.2 [M]** What is exponential backoff, and what is jitter?

**Q27.3 [M]** What is a circuit breaker, and how does it work?

**Q27.4 [S]** What is a timeout, and how would you set one?

**Q27.5 [S]** What is bulkhead isolation, and when would you use it?

**Q27.6 [S]** What is rate limiting, and what is load shedding?

**Q27.7 [S] (Scenario)** A downstream service is slow but not failing.

- **Q27.7.1:** How would timeout, retry, and circuit breaker policies interact?
- **Q27.7.2:** What would you change?

**Q27.8 [S] (Scenario)** Retries make an outage worse.

- **Q27.8.1:** How would you prevent retry storms?
- **Q27.8.2:** What would you change?

**Q27.9 [S]** What is a timeout budget, retry with exponential backoff and jitter, bulkhead isolation, queue-based load leveling, graceful degradation, and zone-redundant design?

**Q27.10 [S] (Scenario)** A zone-redundant application still fails because every request depends on one non-zonal component.

- **Q27.10.1:** How would you find the hidden failure domain?
- **Q27.10.2:** What would you fix?

**Q27.11 [S] (Scenario)** A queue buffers an outage but creates a massive recovery backlog.

- **Q27.11.1:** How would consumer scaling and downstream protection balance recovery speed?
- **Q27.11.2:** What would you change?

**Q27.12 [J]** What is a multi-region deployment, and why would you use one?

**Q27.13 [M]** What is active-passive, and what is active-active?

**Q27.14 [M]** What is RTO, and what is RPO?

**Q27.15 [S]** What is data replication, and how does it work?

**Q27.16 [S]** What is conflict resolution, and when is it needed?

**Q27.17 [S] (Scenario)** A workload requires 99.99% availability, but its data tier is single-region.

- **Q27.17.1:** Which failure modes and costs must be addressed?
- **Q27.17.2:** What would you recommend?

**Q27.18 [S] (Scenario)** An organization wants active-active multi-region writes for every service.

- **Q27.18.1:** Which workloads justify the conflict and operational complexity?
- **Q27.18.2:** What would you recommend?

**Q27.19 [S] (Scenario)** A regional outage affects a critical API.

- **Q27.19.1:** How would RTO, RPO, data replication, and Front Door failover determine the response?
- **Q27.19.2:** What would you do?

**Q27.20 [L] (Scenario)** You are designing a multi-region architecture.

- **Q27.20.1:** How would you balance availability, consistency, and cost?
- **Q27.20.2:** How would you handle data replication and conflict?

**Q27.21 [L] (Scenario)** You are designing resilient distributed systems across a platform.

- **Q27.21.1:** What resilience patterns would you standardize?
- **Q27.21.2:** How would you test them?

**Q27.22 [L] (Scenario)** You are designing multi-region architecture across a platform.

- **Q27.22.1:** How would you handle failover, failback, and data replication?
- **Q27.22.2:** How would you test the design?

**Q27.23 [A] (Scenario)** You are governing resilience across an enterprise.

- **Q27.23.1:** What governance would you put in place?
- **Q27.23.2:** How would you measure effectiveness?

**Q27.24 [A] (Scenario)** You are governing multi-region strategy across an enterprise.

- **Q27.24.1:** What standards would you set?
- **Q27.24.2:** How would you handle teams that resist?

**Q27.25 [A] (Scenario)** You are governing multi-region architecture across an enterprise.

- **Q27.25.1:** What would you standardize?
- **Q27.25.2:** How would you handle regulated workloads?

---

## 28. Security Architecture

**Q28.1 [J]** What is a firewall, and what is a Web Application Firewall?

**Q28.2 [M]** What is DDoS Protection, and how does it work?

**Q28.3 [M]** What is Defender for Cloud, and what does it provide?

**Q28.4 [S]** What is Microsoft Sentinel, and how does it integrate?

**Q28.5 [S]** What is a private endpoint, and why is it more secure than a public endpoint?

**Q28.6 [S]** What is egress restriction, and why is it important?

**Q28.7 [S] (Scenario)** A storage account is reachable publicly despite Private Endpoints.

- **Q28.7.1:** Which public network and firewall settings remain relevant?
- **Q28.7.2:** What would you fix?

**Q28.8 [S] (Scenario)** A leaked service-principal secret is used from an unexpected location.

- **Q28.8.1:** How would you contain it and migrate to workload federation?
- **Q28.8.2:** What would you do?

**Q28.9 [S] (Scenario)** A CI pipeline can assign itself broader Azure roles.

- **Q28.9.1:** Which deployment identity and role-assignment permissions should be restricted?
- **Q28.9.2:** What would you change?

**Q28.10 [S]** What is a managed identity, workload federation, Key Vault key and secret lifecycle, customer-managed keys, Private Link, WAF policies, Defender for Cloud, Microsoft Sentinel, egress restrictions, and just-in-time privileged access?

**Q28.11 [S] (Scenario)** A regulated system requires approvals, but releases must remain frequent.

- **Q28.11.1:** How would you automate evidence and use risk-based gates?
- **Q28.11.2:** What would you recommend?

**Q28.12 [S]** What is container registry scanning, dependency scanning, signed images, federated CI/CD identity, protected deployment environments, immutable artifact promotion, and a Software Bill of Materials?

**Q28.13 [S] (Scenario)** A popular third-party pipeline action is compromised.

- **Q28.13.1:** How would version pinning, provenance, and runner isolation reduce exposure?
- **Q28.13.2:** What would you change?

**Q28.14 [L] (Scenario)** You are designing security architecture for a web application.

- **Q28.14.1:** What network, identity, and platform controls would you standardize?
- **Q28.14.2:** How would you test them?

**Q28.15 [L] (Scenario)** You are designing security architecture for a regulated workload.

- **Q28.15.1:** How would you handle approvals, evidence, and encryption?
- **Q28.15.2:** How would you sequence adoption?

**Q28.16 [L] (Scenario)** You are designing supply-chain security.

- **Q28.16.1:** What controls would you standardize?
- **Q28.16.2:** How would you measure effectiveness?

**Q28.17 [A] (Scenario)** You are governing security across an enterprise.

- **Q28.17.1:** What governance would you put in place?
- **Q28.17.2:** How would you handle regulated workloads?

**Q28.18 [A] (Scenario)** You are governing supply-chain security across an enterprise.

- **Q28.18.1:** What standards would you set?
- **Q28.18.2:** How would you handle teams that resist?

**Q28.19 [A] (Scenario)** You are governing security architecture across an enterprise.

- **Q28.19.1:** What would you enforce, and what would you recommend?
- **Q28.19.2:** How would you measure effectiveness?

---

## 29. Cost & Performance Optimization

**Q29.1 [J]** What is consumption-based pricing, and what is a reservation?

**Q29.2 [M]** What is Azure Savings Plan, and how does it differ from a reservation?

**Q29.3 [M]** What is Cost Management, and how would you use it?

**Q29.4 [S]** What are common cost drivers for web applications, and how would you optimize them?

**Q29.5 [S]** What is data egress, and how can it become expensive?

**Q29.6 [S]** What is Log Analytics ingestion cost, and how would you control it?

**Q29.7 [S] (Scenario)** Cosmos DB and Application Insights dominate the monthly bill.

- **Q29.7.1:** Which usage and unit-cost metrics would you inspect first?
- **Q29.7.2:** What would you optimize?

**Q29.8 [S] (Scenario)** A workload is over-provisioned but under-utilized.

- **Q29.8.1:** How would you rightsize it?
- **Q29.8.2:** What would you measure?

**Q29.9 [J]** What is latency, and what is throughput?

**Q29.10 [M]** What is a latency budget, and how would you use one?

**Q29.11 [M]** What is compression, and when would you use it?

**Q29.12 [S]** What is connection reuse, and why is it important?

**Q29.13 [S]** What is asynchronous offloading, and when would you use it?

**Q29.14 [S]** What is data locality, and how does it affect performance?

**Q29.15 [S] (Scenario)** A web application has high tail latency.

- **Q29.15.1:** How would you investigate?
- **Q29.15.2:** What would you change?

**Q29.16 [S]** What is unit economics, cost attribution, architecture cost drivers, commitment utilization, waste elimination, performance-cost trade-offs, and cost anomaly response?

**Q29.17 [L] (Scenario)** You are designing cost optimization for a workload.

- **Q29.17.1:** How would you identify the biggest cost drivers?
- **Q29.17.2:** What would you change?

**Q29.18 [L] (Scenario)** You are designing for performance.

- **Q29.18.1:** How would you identify and remove bottlenecks?
- **Q29.18.2:** How would you measure improvement?

**Q29.19 [L] (Scenario)** You are collaborating with FinOps.

- **Q29.19.1:** How would you use unit economics and cost attribution?
- **Q29.19.2:** How would you measure effectiveness?

**Q29.20 [A] (Scenario)** You are governing cost across an enterprise.

- **Q29.20.1:** What governance would you put in place?
- **Q29.20.2:** How would you handle teams that resist?

**Q29.21 [A] (Scenario)** You are governing performance across an enterprise.

- **Q29.21.1:** What standards would you set?
- **Q29.21.2:** How would you measure effectiveness?

**Q29.22 [A] (Scenario)** You are governing cost across an enterprise.

- **Q29.22.1:** What would you standardize?
- **Q29.22.2:** How would you handle teams that resist?

---

## 30. Troubleshooting & Diagnostics

**Q30.1 [S]** How would you trace a request from DNS to application?

**Q30.2 [S]** What is the Activity Log used for?

**Q30.3 [S]** How would you use Application Insights to diagnose an issue?

**Q30.4 [S]** What is Network Watcher, and how would you use it?

**Q30.5 [S]** What is Resource Health, and what is Service Health?

**Q30.6 [S]** How would you diagnose a 403 response?

**Q30.7 [S]** How would you diagnose a 503 response?

**Q30.8 [S]** How would you diagnose a timeout?

**Q30.9 [S] (Scenario)** A deployment succeeds but users report errors.

- **Q30.9.1:** How would you investigate?
- **Q30.9.2:** What would you change?

**Q30.10 [S]** What is containment, evidence preservation, cross-service correlation, Azure support escalation, customer communication, post-incident corrective actions, and systemic prevention?

**Q30.11 [S] (Scenario)** A production incident affects multiple services.

- **Q30.11.1:** How would you lead the response?
- **Q30.11.2:** How would you prevent recurrence?

**Q30.12 [L] (Scenario)** You are troubleshooting a complex Azure issue.

- **Q30.12.1:** How would you organize the investigation?
- **Q30.12.2:** How would you prevent recurrence?

**Q30.13 [L] (Scenario)** You are leading an incident.

- **Q30.13.1:** How would you handle containment, communication, and root cause?
- **Q30.13.2:** How would you improve the response for next time?

**Q30.14 [A] (Scenario)** You are governing troubleshooting across an enterprise.

- **Q30.14.1:** What governance would you put in place?
- **Q30.14.2:** How would you measure effectiveness?

**Q30.15 [A] (Scenario)** You are governing incident response across an enterprise.

- **Q30.15.1:** What standards would you set?
- **Q30.15.2:** How would you handle teams that resist?

---

## 31. Advanced Networking & Platform Services

**Q31.1 [S]** What is hub-and-spoke topology, and why is it used?

**Q31.2 [S]** What is Virtual WAN, and how does it differ from hub-and-spoke?

**Q31.3 [S]** What is centralized egress, and why is it important?

**Q31.4 [S]** What is Azure Firewall, and how does it work?

**Q31.5 [S]** What is Private Link, and how does it work?

**Q31.6 [S]** What is Private DNS resolution, and how does it work across VNets?

**Q31.7 [S]** What is NSG flow logging, and how would you use it?

**Q31.8 [S]** What is hybrid connectivity, and how would you design it?

**Q31.9 [S] (Scenario)** What causes SNAT port exhaustion?

- **Q31.9.1:** How would you prevent it?
- **Q31.9.2:** What would you measure?

**Q31.10 [S]** What is a hub-and-spoke vs Virtual WAN decision, Private Link service exposure, centralized vs distributed egress, Azure Firewall and WAF boundaries, Private DNS architecture, hybrid connectivity, network segmentation, and DDoS protection?

**Q31.11 [L] (Scenario)** You are designing network architecture for a web application.

- **Q31.11.1:** What topology, security, and DNS design would you standardize?
- **Q31.11.2:** How would you handle hybrid connectivity?

**Q31.12 [L] (Scenario)** You are designing network architecture across a platform.

- **Q31.12.1:** How would you handle hub-and-spoke or Virtual WAN, Private Link, and egress?
- **Q31.12.2:** How would you test the design?

**Q31.13 [A] (Scenario)** You are governing network architecture across an enterprise.

- **Q31.13.1:** What governance would you put in place?
- **Q31.13.2:** How would you measure compliance?

**Q31.14 [A] (Scenario)** You are governing network architecture across an enterprise.

- **Q31.14.1:** What would you standardize?
- **Q31.14.2:** How would you handle teams that resist?

---

## 32. Platform Engineering & Landing Zones

**Q32.1 [S]** What is an internal developer platform?

**Q32.2 [S]** What is a landing zone, and what is subscription vending?

**Q32.3 [S]** What are approved Bicep or Terraform modules?

**Q32.4 [S]** What are deployment templates?

**Q32.5 [S]** What are observability defaults?

**Q32.6 [S]** What are security and cost guardrails?

**Q32.7 [S]** What is developer self-service, and what are escape hatches?

**Q32.8 [S] (Scenario)** Teams create separate networks, gateways, identities, and logging without common controls.

- **Q32.8.1:** What should a landing zone and platform standardize?
- **Q32.8.2:** What would you change?

**Q32.9 [S] (Scenario)** A central platform team is a bottleneck for all deployments.

- **Q32.9.1:** How would you redesign ownership and self-service?
- **Q32.9.2:** What would you change?

**Q32.10 [L] (Scenario)** You are building a platform on Azure.

- **Q32.10.1:** What would the platform provide, and what would it require?
- **Q32.10.2:** How would you balance standardization against team autonomy?

**Q32.11 [L] (Scenario)** You are designing a landing zone across a platform.

- **Q32.11.1:** How would you handle hierarchy, network, identity, and logging?
- **Q32.11.2:** How would you sequence adoption?

**Q32.12 [A] (Scenario)** You are governing platform engineering across an enterprise.

- **Q32.12.1:** What governance would you put in place?
- **Q32.12.2:** How would you measure effectiveness?

---

## 33. Modernization & Enterprise Architecture

**Q33.1 [S]** What is rehost, refactor, rearchitect, rebuild, and replace?

**Q33.2 [S]** What is a strangler migration?

**Q33.3 [S]** What is Azure Migrate?

**Q33.4 [S]** What is database migration?

**Q33.5 [S]** What is dual-run, rollback, and managed-service adoption?

**Q33.6 [S] (Scenario)** A legacy application must move to Azure without a long outage.

- **Q33.6.1:** How would rehost, managed-service adoption, and incremental refactoring be sequenced?
- **Q33.6.2:** What would you do?

**Q33.7 [S]** What is an Entra tenant strategy, management groups, subscriptions by workload and environment, resource-group ownership, Azure Policy inheritance, central platform subscriptions, and security and log-archive boundaries?

**Q33.8 [S] (Scenario)** A company has no landing zone.

- **Q33.8.1:** How would you design one?
- **Q33.8.2:** How would you sequence adoption?

**Q33.9 [S]** What are preventive, detective, and responsive controls?

**Q33.10 [S]** What are organization-wide activity and diagnostic logs, Defender for Cloud, Sentinel, Key Vault ownership, data perimeter, workload and tenant isolation, supply-chain trust, and incident-response access?

**Q33.11 [S] (Scenario)** A regulated system requires approvals, but releases must remain frequent.

- **Q33.11.1:** How would you automate evidence and use risk-based gates?
- **Q33.11.2:** What would you recommend?

**Q33.12 [S]** What are operational workloads and analytical workloads, data ownership, data sharing, streaming and batch ingestion, governance, cataloging, encryption, retention, data residency, and backup isolation?

**Q33.13 [S] (Scenario)** A company needs real-time analytics on operational data.

- **Q33.13.1:** How would you design the data platform?
- **Q33.13.2:** How would you handle governance?

**Q33.14 [L] (Scenario)** You are planning a modernization for a large enterprise.

- **Q33.14.1:** How would you sequence the phases?
- **Q33.14.2:** How would you keep the system shippable throughout?

**Q33.15 [L] (Scenario)** You are designing enterprise hierarchy.

- **Q33.15.1:** How would you handle tenants, management groups, subscriptions, and resource groups?
- **Q33.15.2:** How would you handle acquisitions?

**Q33.16 [L] (Scenario)** You are designing a data platform.

- **Q33.16.1:** How would you handle operational, analytical, and streaming data?
- **Q33.16.2:** How would you measure effectiveness?

**Q33.17 [L] (Scenario)** You are designing reliability architecture.

- **Q33.17.1:** How would you handle availability targets, failure domains, and disaster recovery?
- **Q33.17.2:** How would you test the design?

**Q33.18 [L] (Scenario)** You are designing governance.

- **Q33.18.1:** What guardrails, policy, and exception ownership would you standardize?
- **Q33.18.2:** How would you move from manual gates to guardrails?

**Q33.19 [L] (Scenario)** You are designing for architecture outcomes.

- **Q33.19.1:** How would you measure availability, security, performance, and cost?
- **Q33.19.2:** How would you handle teams that resist?

**Q33.20 [A] (Scenario)** You are governing modernization across an enterprise.

- **Q33.20.1:** What governance would you put in place?
- **Q33.20.2:** How would you measure effectiveness?

**Q33.21 [A] (Scenario)** You are governing enterprise hierarchy across an organization.

- **Q33.21.1:** What governance would you put in place?
- **Q33.21.2:** How would you handle teams that resist?

**Q33.22 [A] (Scenario)** You are governing data architecture across an enterprise.

- **Q33.22.1:** What standards would you set?
- **Q33.22.2:** How would you handle regulated workloads?

**Q33.23 [A] (Scenario)** You are governing reliability across an enterprise.

- **Q33.23.1:** What would you standardize?
- **Q33.23.2:** How would you handle teams that resist?

**Q33.24 [A] (Scenario)** You are governing across an enterprise.

- **Q33.24.1:** What governance would you put in place?
- **Q33.24.2:** How would you measure effectiveness?

**Q33.25 [A] (Scenario)** You are governing architecture outcomes across an enterprise.

- **Q33.25.1:** What would you standardize, and what would you leave to teams?
- **Q33.25.2:** How would you handle regulated workloads?

---

## 34. Code Reading & Debugging

For each snippet: state what the code does, identify what is wrong or risky, and propose the fix.

**Q34.1 [S] (Code)** What is wrong with this credential usage?

```csharp
var credential = new ClientSecretCredential(tenantId, clientId, clientSecret);
```

- **Q34.1.1:** What would you use instead in Azure?

**Q34.2 [S] (Code)** What is wrong with this blob client usage?

```csharp
public async Task<BlobClient> GetBlobAsync(string name)
{
    var client = new BlobServiceClient(connectionString);
    return client.GetBlobContainerClient("data").GetBlobClient(name);
}
```

- **Q34.2.1:** What resource issue does this cause?

**Q34.3 [S] (Code)** What is wrong with this configuration?

```json
{
  "ConnectionStrings": {
    "Sql": "Server=...;Password=secret123;"
  }
}
```

- **Q34.3.1:** What would you use instead?

**Q34.4 [S] (Code)** What is wrong with this call?

```csharp
var response = await httpClient.GetAsync(url);
response.EnsureSuccessStatusCode();
```

- **Q34.4.1:** What resilience pattern is missing?

**Q34.5 [S] (Code)** What is wrong with this method?

```csharp
public async Task<Data> GetDataAsync()
{
    return await _httpClient.GetFromJsonAsync<Data>(url);
}
```

- **Q34.5.1:** What is missing?

**Q34.6 [S] (Code)** What is wrong with this handler?

```csharp
public async Task ProcessMessageAsync(ServiceBusReceivedMessage message)
{
    await _db.SaveAsync(message.Body);
    await _serviceBus.SendAsync(newEvent);
}
```

- **Q34.6.1:** What failure window exists?

**Q34.7 [S] (Code)** What is wrong with this startup?

```csharp
public static void Main(string[] args)
{
    var host = Host.CreateDefaultBuilder(args).Build();
    host.Run();
}
```

- **Q34.7.1:** What is missing for graceful shutdown?

**Q34.8 [S] (Code)** What is wrong with this HTTP client usage?

```csharp
public class MyService
{
    public async Task CallAsync()
    {
        using var client = new HttpClient();
        await client.GetAsync(url);
    }
}
```

- **Q34.8.1:** What failure mode does this cause?

**Q34.9 [S] (Code)** What is wrong with this connection handling?

```csharp
public SqlConnection GetConnection()
{
    return new SqlConnection(connectionString);
}
```

- **Q34.9.1:** What Azure SQL risk exists?

**Q34.10 [S] (Code)** What is wrong with this configuration retrieval?

```csharp
public async Task<Config> GetConfigAsync()
{
    return await _keyVault.GetSecretAsync("config");
}
```

- **Q34.10.1:** What is missing?

**Q34.11 [S] (Code)** What is missing from this application?

```csharp
app.MapGet("/", () => "Hello");
// No health endpoint
```

- **Q34.11.1:** What operational risk exists?

**Q34.12 [S] (Code)** What is wrong with this operation?

```csharp
public async Task<Order> GetOrderAsync(int id)
{
    return await _db.Orders.FindAsync(id);
}
```

- **Q34.12.1:** What observability is missing?

**Q34.13 [S] (Code)** What is wrong with this call?

```csharp
public Order GetOrder(int id)
{
    return _db.Orders.FindAsync(id).Result;
}
```

- **Q34.13.1:** What risk does this introduce?

**Q34.14 [S] (Code)** What is missing from this call?

```csharp
var response = await _httpClient.GetAsync(url);
```

- **Q34.14.1:** What resilience pattern is missing?

**Q34.15 [S] (Code)** What is wrong with this retry loop?

```csharp
for (int i = 0; i < 10; i++)
{
    try { return await _client.CallAsync(); }
    catch { }
}
```

- **Q34.15.1:** What amplification risk does this create?

**Q34.16 [S] (Code)** What is wrong with this connection string?

```csharp
var connectionString = "Server=tcp:myserver.database.windows.net;...";
```

- **Q34.16.1:** What would you use instead?

**Q34.17 [S] (Code)** What is wrong with this Cosmos DB update?

```csharp
var item = await container.ReadItemAsync<Item>(id, partitionKey);
item.Resource.Name = "updated";
await container.ReplaceItemAsync(item.Resource, id, partitionKey);
```

- **Q34.17.1:** What concurrency problem is present?

**Q34.18 [S] (Code)** What is wrong with this Cosmos DB insert?

```csharp
await container.CreateItemAsync(new Item { Id = Guid.NewGuid().ToString() });
```

- **Q34.18.1:** What is missing from the design?

**Q34.19 [S] (Code)** What is wrong with this session handling?

```csharp
public class CartService
{
    private static Dictionary<string, Cart> _carts = new();
}
```

- **Q34.19.1:** What risk exists in scaled-out hosting?

**Q34.20 [S] (Code)** What is wrong with this configuration?

```xml
<appSettings>
    <add key="Secret" value="hardcoded-secret" />
</appSettings>
```

- **Q34.20.1:** What should be used instead?

**Q34.21 [S] (Code)** What is wrong with this SQL connection?

```csharp
var connectionString = "Server=...;User Id=admin;Password=secret123;";
```

- **Q34.21.1:** What would you use instead?

**Q34.22 [S] (Code)** What is wrong with this logging?

```csharp
_logger.LogInformation("Processing order");
// No correlation ID
```

- **Q34.22.1:** What observability is missing?

**Q34.23 [S] (Code)** What is missing from this SQL call?

```csharp
var result = await _sqlClient.ExecuteAsync(query);
```

- **Q34.23.1:** What resilience pattern is missing?

**Q34.24 [S] (Code)** What is missing from this external call?

```csharp
public async Task CallExternalAsync()
{
    await _httpClient.GetAsync(externalUrl);
}
```

- **Q34.24.1:** What isolation pattern is missing?

---

## 35. Scenario-Based Interviews

Long-form scenarios for a 20–40 minute interview conversation. Each opens with a realistic situation; follow-ups explore diagnosis, trade-offs, and prevention.

**Q35.1 [S] (Scenario)** An App Service API returns 503 during traffic spikes.

*Short alternative (optional):* "Tell me how you've debugged intermittent 503s on App Service."

- **Q35.1.1:** How would you investigate?
- **Q35.1.2:** What would you fix?
- **Q35.1.3:** How would you prevent recurrence?

**Q35.2 [S] (Scenario)** A slot swap moves a production connection string into staging.

- **Q35.2.1:** How would you recover?
- **Q35.2.2:** What would you change?
- **Q35.2.3:** How would you prevent recurrence?

**Q35.3 [S] (Scenario)** A Container App revision starts but receives no traffic.

- **Q35.3.1:** How would you diagnose?
- **Q35.3.2:** What would you fix?
- **Q35.3.3:** How would you prevent recurrence?

**Q35.4 [S] (Scenario)** A Container App scales to zero and the first request is too slow.

- **Q35.4.1:** How would you investigate?
- **Q35.4.2:** What would you change?
- **Q35.4.3:** How would you measure improvement?

**Q35.5 [S] (Scenario)** A Function times out even though its computation is quick.

- **Q35.5.1:** How would you diagnose?
- **Q35.5.2:** What would you fix?
- **Q35.5.3:** How would you prevent recurrence?

**Q35.6 [S] (Scenario)** Function scaling exhausts Azure SQL connections.

- **Q35.6.1:** How would you investigate?
- **Q35.6.2:** What would you change?
- **Q35.6.3:** How would you prevent recurrence?

**Q35.7 [S] (Scenario)** A service resolves a Private Endpoint to its public address.

- **Q35.7.1:** How would you diagnose?
- **Q35.7.2:** What would you fix?
- **Q35.7.3:** How would you prevent recurrence?

**Q35.8 [S] (Scenario)** Cloud clients intermittently exhaust outbound connections.

- **Q35.8.1:** How would you investigate?
- **Q35.8.2:** What would you change?
- **Q35.8.3:** How would you prevent recurrence?

**Q35.9 [S] (Scenario)** Cosmos DB returns frequent 429 responses despite low usage.

- **Q35.9.1:** How would you diagnose?
- **Q35.9.2:** What would you fix?
- **Q35.9.3:** How would you prevent recurrence?

**Q35.10 [S] (Scenario)** Concurrent Cosmos DB updates overwrite each other.

- **Q35.10.1:** How would you diagnose?
- **Q35.10.2:** What would you fix?
- **Q35.10.3:** How would you prevent recurrence?

**Q35.11 [S] (Scenario)** A long-lived SAS leaks and private blobs are downloaded.

- **Q35.11.1:** How would you contain?
- **Q35.11.2:** What would you rotate?
- **Q35.11.3:** How would you prevent recurrence?

**Q35.12 [S] (Scenario)** A Service Bus consumer processes the same payment twice.

- **Q35.12.1:** How would you diagnose?
- **Q35.12.2:** What would you fix?
- **Q35.12.3:** How would you prevent recurrence?

**Q35.13 [S] (Scenario)** A dead-letter queue grows for hours without an alert.

- **Q35.13.1:** How would you detect?
- **Q35.13.2:** What would you implement?
- **Q35.13.3:** How would you prevent recurrence?

**Q35.14 [S] (Scenario)** A database commits but its Service Bus event is never sent.

- **Q35.14.1:** How would you diagnose?
- **Q35.14.2:** What would you implement?
- **Q35.14.3:** How would you prevent recurrence?

**Q35.15 [S] (Scenario)** Local development works but production receives 403.

- **Q35.15.1:** How would you diagnose?
- **Q35.15.2:** What would you fix?
- **Q35.15.3:** How would you prevent recurrence?

**Q35.16 [S] (Scenario)** A service-principal secret is leaked and used from an unexpected location.

- **Q35.16.1:** How would you contain?
- **Q35.16.2:** What would you rotate?
- **Q35.16.3:** How would you prevent recurrence?

**Q35.17 [S] (Scenario)** A storage account is publicly reachable despite Private Endpoints.

- **Q35.17.1:** How would you diagnose?
- **Q35.17.2:** What would you fix?
- **Q35.17.3:** How would you prevent recurrence?

**Q35.18 [S] (Scenario)** Log Analytics cost doubles after a release.

- **Q35.18.1:** How would you investigate?
- **Q35.18.2:** What would you optimize?
- **Q35.18.3:** How would you prevent recurrence?

**Q35.19 [S] (Scenario)** A zone-redundant application fails because of a non-zonal dependency.

- **Q35.19.1:** How would you diagnose?
- **Q35.19.2:** What would you fix?
- **Q35.19.3:** How would you prevent recurrence?

**Q35.20 [S] (Scenario)** A regional outage affects a critical API.

- **Q35.20.1:** How would you respond?
- **Q35.20.2:** What would you change?
- **Q35.20.3:** How would you prepare for next time?

**Q35.21 [S] (Scenario)** An ASP.NET Core service creates a new `BlobServiceClient` per request.

- **Q35.21.1:** How would you diagnose?
- **Q35.21.2:** What would you fix?
- **Q35.21.3:** How would you prevent recurrence?

**Q35.22 [S] (Scenario)** A Container App drops requests during revision rollout.

- **Q35.22.1:** How would you diagnose?
- **Q35.22.2:** What would you fix?
- **Q35.22.3:** How would you prevent recurrence?

**Q35.23 [S] (Scenario)** A team wants AKS for a small API estate.

- **Q35.23.1:** How would you evaluate?
- **Q35.23.2:** What would you recommend?
- **Q35.23.3:** What would you consider?

**Q35.24 [S] (Scenario)** An organization wants active-active multi-region writes for every service.

- **Q35.24.1:** How would you evaluate?
- **Q35.24.2:** What would you recommend?
- **Q35.24.3:** What would you consider?

**Q35.25 [S] (Scenario)** A legacy application must move to Azure without a long outage.

- **Q35.25.1:** How would you plan?
- **Q35.25.2:** What would you do first?
- **Q35.25.3:** How would you measure success?

**Q35.26 [S] (Scenario)** An ASP.NET Core API must choose between App Service, Container Apps, and Functions.

- **Q35.26.1:** Which workload and operational characteristics decide?
- **Q35.26.2:** What would you recommend?
- **Q35.26.3:** What would you consider for the long term?

**Q35.27 [S] (Scenario)** A company requires cloud portability across providers.

- **Q35.27.1:** Which Azure managed-service benefits and migration costs would you make explicit?
- **Q35.27.2:** What would you recommend?
- **Q35.27.3:** How would you sequence the choice?

**Q35.28 [S] (Scenario)** A SaaS platform has a few very large tenants and thousands of small tenants.

- **Q35.28.1:** How would subscriptions, compute cells, data partitions, and queues limit noisy neighbors?
- **Q35.28.2:** What would you design?
- **Q35.28.3:** How would you handle onboarding and offboarding tenants?

**Q35.29 [L] (Scenario)** A workload requires 99.99% availability, but its data tier is single-region.

- **Q35.29.1:** Which failure modes and costs must be addressed?
- **Q35.29.2:** What would you recommend?
- **Q35.29.3:** How would you sequence the change?

**Q35.30 [L] (Scenario)** Teams create separate networks, gateways, identities, and logging without common controls.

- **Q35.30.1:** What should a landing zone and platform standardize?
- **Q35.30.2:** What would you change?
- **Q35.30.3:** How would you sequence adoption?

**Q35.31 [L] (Scenario)** A central platform team is a bottleneck for all deployments.

- **Q35.31.1:** How would you redesign ownership and self-service?
- **Q35.31.2:** What would you change?
- **Q35.31.3:** How would you measure progress?

**Q35.32 [L] (Scenario)** Security wants centralized controls while teams need deployment autonomy.

- **Q35.32.1:** Which tenant, subscription, policy, identity, and platform boundaries provide both?
- **Q35.32.2:** What would you design?
- **Q35.32.3:** How would you measure whether the balance is working?

**Q35.33 [A] (Scenario)** You are governing Azure for web and backend workloads across an enterprise with many teams, legacy systems, and regulatory obligations.

- **Q35.33.1:** What would you standardize, and what would you leave to teams?
- **Q35.33.2:** How would you handle regulated workloads?
- **Q35.33.3:** How would you measure whether the standards are succeeding?
- **Q35.33.4:** How would you evolve the standards over time without breaking teams?

**Q35.34 [A] (Scenario)** You are choosing between Azure-native managed services and self-managed platforms for a new workload.

- **Q35.34.1:** What evidence would you require?
- **Q35.34.2:** What alternatives would you evaluate?
- **Q35.34.3:** How would you sequence adoption if managed services are chosen?
- **Q35.34.4:** How would you measure whether the choice was right?

---

*End of question bank.*